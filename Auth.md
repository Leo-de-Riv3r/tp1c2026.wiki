Registro, login y logout. La autenticación es por **sesión server-side**: el login crea una sesión en Mongo y devuelve su id opaco como token; el cliente lo manda en `Authorization: Bearer <token>` en cada request. Ver el flujo completo en [Arquitectura → Autenticación](Arquitectura#autenticación--sesiones-server-side).

**Base path**: `/api/auth` · **Endpoints públicos** (no requieren token).

## Endpoints

| Método | Path | Body | Devuelve | Notas |
|---|---|---|---|---|
| `POST` | `/login` | `{ email, password }` | `LoginResponseDto { token, user }` (200) | Login único (user y admin comparten flujo). Valida credenciales y crea una sesión. `401` si email o password no matchean; `400` si falta alguno. |
| `POST` | `/register` | `{ name, email, password, avatarId }` | `LoginResponseDto { token, user }` (201) | Crea el user (hashea el password con BCrypt) y lo deja **logueado** (devuelve sesión + user, sin segundo round-trip). `409` si el email ya está registrado. |
| `POST` | `/logout` | — (token en el header) | `204` | Revoca la sesión borrando el doc. Idempotente: `204` aunque el token no exista o no venga. |

Todos los campos de los bodies son `@NotBlank`; si falta alguno → `400` con el detalle de los campos.

### `LoginResponseDto`

```json
{
  "token": "8f1c...-uuid-opaco",
  "user": {
    "id": "68abc123def456",
    "name": "Pepe Argento",
    "email": "peperacing@gmail.com",
    "rating": 4.2,
    "exchangesAmount": 3,
    "avatarId": "avatar_1",
    "creationDate": "2026-01-01T00:00:00",
    "role": "USER"
  }
}
```

El `UserDto` excluye campos sensibles (`passwordHash`) y pesados (`collection`, `missingCards`, `notifications`). El shape es idéntico para USER y ADMIN; la diferencia es el claim `role`, que el FE usa para decidir si habilita el panel `/admin`. No hay endpoint de login separado para admin: es un `User` más en Mongo con `role: ADMIN` (sembrado en `seed.js`).

## Persistencia — colección `sessions`

Cada sesión es un documento cuyo `_id` es el token opaco (un UUID) que guarda el cliente.

```json
{
  "_id": "8f1c...-uuid-opaco",
  "userId": "68abc123def456",
  "role": "USER",
  "expiresAt": "2026-06-19T15:30:00Z"
}
```

- **Token opaco, no JWT.** El token no contiene información: es solo la llave para buscar la sesión. `JwtAuthenticationFilter` (nombre heredado) lo resuelve contra esta colección en cada request y deja `userId` + `role` como request attributes.
- **TTL + sliding.** `session.ttl` (default 1h, env `SESSION_TTL`) define la vida. Cada request vigente estira `expiresAt` (`SessionService.validateAndTouch`), así una sesión activa no se corta sola. Un índice TTL sobre `expiresAt` (lo crea `SessionService` en un `@PostConstruct`, porque `auto-index-creation` está en `false`) borra los documentos vencidos. El filtro igual chequea `expiresAt > now` para que la expiración sea exacta aunque el barrido TTL de Mongo tarde hasta ~60s.
- **Revocación.** Logout borra el documento. Si el usuario de una sesión ya no existe en `users`, el filtro borra la sesión y responde `401`.

### Por qué sesiones y no JWT

En Entrega 4 migramos de JWT stateless a sesiones server-side. Las razones: poder **revocar** (con JWT stateless el logout es no-op del lado del server hasta que expira el token), expiración **sliding** real, y no exponer claims en un token que vive en el cliente. El costo (una lectura a Mongo por request) es bajo y no está en un hot-path; si el load test lo mostrara como cuello de botella, la sesión se puede mover a un store más rápido (Redis/Upstash) sin tocar el resto del flujo.

> **JWT legacy.** `AuthService` conserva utilidades de generación/parse de JWT y `jwt.secret` sigue siendo obligatorio al arranque, pero el flujo de auth ya no las usa. Quedan para los tests que las ejercen; es deuda a remover.
