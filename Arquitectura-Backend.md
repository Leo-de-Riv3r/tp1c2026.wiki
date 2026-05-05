# Stack tecnológico

| Tecnología | Versión | Por qué |
| -- | -- | -- |
| Java | 21 | Lenguaje del runtime del backend y requisito de compilación del proyecto Maven. |
| Spring Boot | 4.0.5 | Framework principal para arranque rápido, controladores REST, inyección de dependencias y scheduling. |
| Spring WebMVC | 4.0.5 | Exposición de API HTTP con `@RestController`, mapeo de rutas y soporte de `ResponseEntity`. |
| Spring Data JPA | 4.0.5 | Capa de persistencia declarativa sobre JPA para los repositorios del dominio. |
| H2 Database | runtime | Base de datos en memoria para desarrollo y pruebas, con consola habilitada en `/h2-console`. |
| Lombok | opcional | Reduce boilerplate en entidades y DTOs, aunque el proyecto usa explícitamente constructores y setters en varios lugares. |
| Spring Boot Test | test | Pruebas de integración con `@SpringBootTest`, `@AutoConfigureMockMvc` y `MockMvc` sobre H2. |
| Spring Scheduling | 4.0.5 | Tarea programada para regenerar sugerencias de intercambio con `GeneradorSugerencias`. |
| Documentación de API | no implementado | No hay herramienta de documentación automática como Swagger/OpenAPI en la versión actual. |
| Validación | no hay biblioteca dedicada | La validación se implementa manualmente en servicios con excepciones de dominio. |

# Estructura general

- `controllers` — controladores REST por dominio (`UsuariosController`, `FiguritasController`, `PublicacionesController`, `FeedbackController`) que reciben HTTP y delegan casos de uso.
- `services` — lógica de negocio y reglas de dominio; cada servicio encapsula un flujo de uso (figuritas, publicaciones, feedback, bucket suggestion).
- `repositories` — interfaces JPA que representan la frontera de persistencia y consultas específicas por agregado.
- `entities` — entidades JPA del modelo del dominio, colecciones de stickers, usuarios y propuestas, además de DTOs de entrada/salida.
- `exceptions` — errores de dominio y handler global que normaliza respuestas HTTP.
- `properties` — configuración centralizada con `BucketProperties` mapeada desde `application.properties`.
- `scheduled` — tareas periódicas de backend (`GeneradorSugerencias`) que actualizan buckets y sugerencias.
- `resources` — configuración de datasource H2, JPA/Hibernate y consola H2.
- `tp1c2026` — pruebas de integración que ejercitan rutas REST y flujo de persistencia con H2.

La organización está orientada al dominio: cada carpeta agrupa una capa relevante para el flujo de negocio, no filtros por tipo de archivo aislados del dominio.

# Capas principales

| Capa | Responsabilidad |
| -- | -- |
| Routes | Exponer rutas HTTP y mapear parámetros, query y body hacia controladores. |
| Controllers | Transformar la entrada HTTP a llamadas de servicio, devolver DTOs y mensajes planos; no contienen reglas de negocio. |
| Services | Implementar reglas de negocio, validaciones de dominio y orquestar repositorios/entidades. |
| Repositories / Persistence | Gestionar acceso a la base de datos, consultas y transacciones JPA. |
| Middlewares | Centralizar errores y respuestas de excepción; hoy se basa en `GlobalExceptionAdvice`. |
| Validation | Se realiza en servicios y excepciones de dominio; no hay capa de validación con anotaciones externas. |
| Authentication / Authorization | No existe un middleware de seguridad HTTP; el backend actual utiliza `userId` como identificador implícito en query params. |

# Autenticación y autorización

Login y registro se exponen en `POST /auth` (`AuthController`): `AuthService` valida credenciales y emite JWTs cuyo subject es `userId` e incluyen los claims `email` y `role`; los tokens se firman con `jwt.secret` y expiran según `jwt.expiration`.

El filtro `JwtAuthenticationFilter` valida el header `Authorization: Bearer <token>` (omite `OPTIONS` y rutas públicas) y, si el token es válido, coloca `request.setAttribute("userId", ...)` y `request.setAttribute("role", ...)` para que los controladores los lean con `@RequestAttribute`. 

Los endpoints públicos son `POST /auth/login`, `POST /auth/register` y `POST /auth/admin/login`.

TODOs:

- Alinear `isPublicEndpoint` en `JwtAuthenticationFilter` con los mappings reales (`/auth`) o configurar `server.servlet.context-path=/api`.
- Restringir orígenes CORS en `CorsConfig` (eliminar `*` en producción).
- Reemplazar `admin.password` por `admin.password-hash` y documentar cómo generar el hash (BCrypt).
- Implementar revocación de tokens o lista negra si se requiere logout efectivo.
- Añadir comprobaciones de rol en endpoints administrativos (p. ej. `@PreAuthorize` o validaciones explícitas usando `role`).
- Guardar `jwt.secret` en un secret manager o variables de entorno seguras.

# Manejo de errores

La estrategia de errores es:

- `CustomException` es la superclase del dominio.
- Hay subclases concretas como `BadInputException`, `ConflictException`, `NotFoundException`, `UnauthorizedException`, `UserNotFoundException`.
- `GlobalExceptionAdvice` intercepta `CustomException` y devuelve el mensaje con el `HttpStatus` específico.
- Cualquier excepción no controlada cae en el handler genérico y devuelve `500 Error inesperado`.

La capa de controller no maneja errores específicos; confía en el `RestControllerAdvice` global.

# Configuración e infraestructura

La configuración está centralizada en `application.properties`.

- `spring.datasource.url=jdbc:h2:mem:coleccionista_db` — base de datos en memoria para desarrollo y pruebas.
- `spring.h2.console.path=/h2-console` — consola de H2 habilitada.
- `spring.jpa.hibernate.ddl-auto=update` — esquema ajustado automáticamente.
- `spring.jpa.show-sql=true` — SQL impreso en logs para depuración.

No hay variables de secreto externas definidas en el proyecto actual.

No hay configuración CORS en el backend actual.

Logging se maneja con la configuración estándar de Spring Boot.

# Testing

```TODO```

# Rutas de la API (Controladores)

Notas:
- Rutas y comportamientos extraídos de los controladores en `src/main/java/com/tacs/tp1c2026/controllers`.
- "Autenticación requerida" marca endpoints que dependen de un `@RequestAttribute("userId")` (es decir, el controlador espera que esté presente el id de usuario autenticado).
- Los nombres de DTO/clases se muestran tal como aparecen en las firmas de los métodos.

---

## AuthController (`/auth`)

| Ruta | Método | Descripción | Autenticación requerida | Parámetros | Respuestas |
|---|---:|---|---|---|---|
| `/auth/login` | POST | Inicio de sesión de usuario | No | Body: `LoginDTO` (`@Valid`) | `200 OK` → `LoginResponseDto` |
| `/auth/register` | POST | Registrar nuevo usuario | No | Body: `RegisterDTO` (`@Valid`) | `201 Created` → `UserDto` |
| `/auth/admin/login` | POST | Inicio de sesión de admin | No | Body: `LoginDTO` (`@Valid`) | `200 OK` → `LoginResponseDto` |
| `/auth/logout` | POST | Logout (endpoint sin estado) | No aplicado en el controlador | Ninguno | `200 OK` → cuerpo vacío |

---

## AuctionsController (`/auctions`)

| Ruta | Método | Descripción | Autenticación requerida | Parámetros | Respuestas |
|---|---:|---|---|---|---|
| `/auctions` | POST | Crear una subasta sobre una figurita repetida del usuario | Sí (`@RequestAttribute("userId")`) | Body: `CreateAuctionDTO` (`@Valid`) | `201 Created` → `{ timestamp, message, auctionId }` |
| `/auctions` | GET | Buscar subastas activas (paginado + filtros) | No | Query: `page` (por defecto 1), `per_page` (por defecto 10), opcionales `name`, `country`, `team`, `category`, `cardType` | `200 OK` → `PaginationDtoOutput<AuctionDto>` |
| `/auctions/createdByMe` | GET | Obtener subastas creadas por el usuario actual | Sí (`@RequestAttribute("userId")`) | Query: `page`, `per_page` | `200 OK` → `PaginationDtoOutput<AuctionDto>` |
| `/auctions/{auctionId}` | GET | Detalle de una subasta | No | Path: `auctionId` | `200 OK` → `AuctionDto` |
| `/auctions/{auctionId}/offers` | POST | Crear una oferta en una subasta | Sí (`@RequestAttribute("userId")`) | Path: `auctionId`; Body: `CreationAuctionOfferDTO` (`@Valid`) | `201 Created` → `{ timestamp, message }` |
| `/auctions/{auctionId}/interested` | POST | Marcar al usuario como interesado en la subasta | Sí (`@RequestAttribute("userId")`) | Path: `auctionId` | `204 No Content` |
| `/auctions/{auctionId}` | DELETE | Cancelar una subasta del usuario | Sí (`@RequestAttribute("userId")`) | Path: `auctionId` | `204 No Content` |
| `/auctions/{auctionId}/offers/{offerId}` | DELETE | Cancelar una oferta del usuario | Sí (`@RequestAttribute("userId")`) | Path: `auctionId`, `offerId` | `204 No Content` |
| `/auctions/{auctionId}/offers/{offerId}/best` | PUT | Marcar una oferta como "mejor" (acción del dueño) | Sí (`@RequestAttribute("userId")`) | Path: `auctionId`, `offerId` | `204 No Content` |
| `/auctions/{auctionId}/offers/{offerId}/reject` | PUT | Rechazar una oferta (acción del dueño) | Sí (`@RequestAttribute("userId")`) | Path: `auctionId`, `offerId` | `204 No Content` |

---

## CardsController (`/cards`)

| Ruta | Método | Descripción | Autenticación requerida | Parámetros | Respuestas |
|---|---:|---|---|---|---|
| `/cards/catalog` | GET | Retornar el catálogo completo de figuritas (solo lectura) | No | Ninguno | `200 OK` → `List<Card>` |
| `/cards/catalog/{id}` | GET | Obtener una figurita del catálogo por ID | No | Path: `id` | `200 OK` → `Card` |
| `/cards/search` | GET | Buscar figuritas disponibles en publicaciones/subastas activas (placeholder) | No | Query opcionales: `number`, `description`, `country`, `category`, `type` | `501 Not Implemented` |

---

## ExchangesController (`/exchanges`)

| Ruta | Método | Descripción | Autenticación requerida | Parámetros | Respuestas |
|---|---:|---|---|---|---|
| `/exchanges` | POST | Crear una publicación de intercambio | Sí (`@RequestAttribute("userId")`) | Body: `CreateTradePublicationDto` (`@Valid`) | `201 Created` → `{ timestamp, message, publicationId }` |
| `/exchanges` | GET | Buscar publicaciones de intercambio activas (paginado + filtros) | No | Query: `page` (por defecto 1), `per_page` (por defecto 10), opcionales `name`, `country`, `team`, `category`, `cardType` | `200 OK` → `PaginationDtoOutput<TradePublicationDto>` |
| `/exchanges/createdByMe` | GET | Obtener publicaciones creadas por el usuario actual | Sí (`@RequestAttribute("userId")`) | Query: `page`, `per_page` | `200 OK` → `PaginationDtoOutput<TradePublicationDto>` |
| `/exchanges/{publicationId}` | DELETE | Cancelar una publicación del usuario | Sí (`@RequestAttribute("userId")`) | Path: `publicationId` | `204 No Content` |
| `/exchanges/{publicationId}/proposals` | POST | Crear una propuesta para una publicación | Sí (`@RequestAttribute("userId")`) | Path: `publicationId`; Body: `CreateTradeProposalDTO` (`@Valid`) | `201 Created` → `{ timestamp, message }` |
| `/exchanges/{publicationId}/proposals/{proposalId}` | PUT | Aceptar o rechazar una propuesta | Sí (`@RequestAttribute("userId")`) | Path: `publicationId`, `proposalId`; Body: `ReviewProposalDto` (`@Valid`) | `200 OK` → `{ timestamp, message }` |
| `/exchanges/feedback` | POST | Agregar feedback sobre una publicación finalizada | Sí (`@RequestAttribute("userId")`) | Body: `NewFeedbackDto` (`@Valid`) | `201 Created` → `{ timestamp, message }` |

---

## UsersController (`/users`)

| Ruta | Método | Descripción | Autenticación requerida | Parámetros | Respuestas |
|---|---:|---|---|---|---|
| `/users` | GET | Retornar todos los usuarios (pensado para vista de admin) | No aplicado en el controlador (comentario: vista admin) | Ninguno | `200 OK` → `List<UserDto>` |
| `/users/{id}` | GET | Obtener un usuario por ID | No | Path: `id` | `200 OK` → `UserDto` |
| `/users/{id}/collection` | GET | Obtener la colección de figuritas de un usuario | No | Path: `id` | `200 OK` → `List<CollectionCard>` |
| `/users/{id}/collection` | POST | Agregar una figurita a la colección del usuario (crea o incrementa) | Sí (`@RequestAttribute("userId")` usado) | Path: `id` (recibido por el controlador; el servicio usa el `userId` del request); Body: `AddToCollectionRequest` (`@Valid`) | `201 Created` (si se creó) o `200 OK` (si se incrementó) → `CollectionCard` |
| `/users/{id}/collection/{cardId}` | PATCH | Decrementar la cantidad de una figurita en la colección del usuario (elimina si llega a 0) | No (no aplicado en la firma del método) | Path: `id`, `cardId` | `204 No Content` |
| `/users/{id}/missing-cards` | GET | Obtener la lista de figuritas que le faltan al usuario | No | Path: `id` | `200 OK` → `List<MissingCard>` |
| `/users/{id}/missing-cards` | POST | Marcar una figurita como faltante para el usuario | No (no aplicado en la firma del método) | Path: `id`; Body: `AddMissingCardRequest` (`@Valid`) | `201 Created` → `MissingCard` |


# Notas de integración

- El backend actual no expone un endpoint de login; los clientes deben proveer `userId` explícitamente.
- No hay rutas de administrador ni separación de flujo admin/user en la API actual.
- El endpoint de sugerencias utiliza datos de `Usuario` y `FiguritaColeccion` para construir la recomendación sin una capa REST adicional de sugerencias.