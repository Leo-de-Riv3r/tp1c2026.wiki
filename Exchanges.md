Registro **histórico e inmutable** de un intercambio concretado entre dos usuarios. Se crea automáticamente al **aceptar una propuesta** o al **adjudicar una subasta** (cron o accept manual) — **no hay endpoint `POST`** para crearlo. Es la fuente de verdad para el historial, el feedback y las estadísticas.

**Base path**: `/api/exchanges`

## Endpoints

| Método | Path | Body / Query | Devuelve | Notas |
|---|---|---|---|---|
| `GET` | `/` | `userId?`, `page` (1), `per_page` (10) | `PaginationDtoOutput<ExchangeDto>` | Intercambios en los que participó el usuario (como A **o** B). Sin `userId` usa el de la sesión; restringido por `@RequiresOwnerOrAdmin` sobre `userId` (pasar el de otro → `403` salvo admin). |
| `GET` | `/{exchangeId}` | — | `ExchangeDto` | Detalle. `404` si no existe; `403` si **no participaste** en ese intercambio. |
| `POST` | `/{exchangeId}/feedback` | `{ score, comment? }` | `ApiResponse<Void>` (201) | Calificás a la otra parte. `score` entre **1 y 5** (`400` fuera de rango). `403` si no participaste; `409` si **ya dejaste** tu calificación. Al guardarse **recalcula el `rating`** del calificado. |

## Persistencia — colección `exchanges`

```json
{
  "_id": "int_001",
  "origin": {
    "type": "PROPUESTA",
    "id": "prop_007"
  },
  "userA": {
    "userId": "68abc123def456",
    "name": "Pepe Argento",
    "avatarId": "avatar_1"
  },
  "userB": {
    "userId": "68def456abc123",
    "name": "Moni Argento",
    "avatarId": "avatar_2"
  },
  "cardsFromA": [
    {
      "cardId": "ARG1",
      "number": 1,
      "description": "Lionel Messi - Argentina",
      "country": "Argentina",
      "team": null,
      "category": "LEGENDARIO"
    }
  ],
  "cardsFromB": [
    {
      "cardId": "MEX7",
      "number": 7,
      "description": "Hirving Lozano - México",
      "country": "México",
      "team": null,
      "category": "EPICO"
    }
  ],
  "createdAt": "2026-04-15T10:00:00",
  "feedbackFromA": {
    "score": 5,
    "comment": "Excelente intercambio",
    "createdAt": "2026-04-16T10:00:00"
  },
  "feedbackFromB": null
}
```

- **Autocontenido por snapshots.** A diferencia del resto, el Exchange **no usa `@DocumentReference`**: guarda `UserSnapshot` (`userId`, `name`, `avatarId`) y `CardSnapshot` (campos del catálogo) embebidos. Así, listar el historial de un usuario se resuelve con una sola query a `exchanges`, sin ir a `users` ni `cards`. **No** snapshotea el `rating` (cambia con el tiempo; se lee del usuario actual si hace falta).
- **`origin`** liga el intercambio a la operación que lo generó: `type` (`PROPUESTA` | `SUBASTA`) + `id` del documento. Permite reconstruir el contexto sin duplicarlo.
- **No hay campo `status`.** Un Exchange se crea ya en estado terminal: si el documento existe, la operación se ejecutó.
- **No lleva `@Version`**: es append-only, se escribe una vez al concretarse y después solo se le agregan feedbacks.

### Convención de slots A / B

`userA` es **siempre el publicante** (quien cedió la figurita publicada o subastada); `userB` es el otro lado (proponente en propuestas, ganador en subastas). `cardsFromA` / `cardsFromB` son lo que cada uno cedió. Esta convención unifica el modelo entre los dos orígenes y facilita leer el histórico.

### Feedback embebido y recálculo de `rating`

Dos slots fijos: `feedbackFromA` (lo que A dejó sobre B) y `feedbackFromB` (lo que B dejó sobre A). Mientras un slot está en `null`, esa parte no calificó. El **reviewer queda implícito por el slot** (no se guarda explícitamente). Cada `Feedback` es `{ score, comment, createdAt }`.

Se embeben (no son colección aparte) porque son exactamente dos por intercambio, acotados, y siempre se leen junto al intercambio.

Al dejar un feedback, el `ExchangeService` **recalcula el `User.rating`** del calificado como promedio de los **últimos 21 scores** que recibió (los más recientes). Esto mantiene el `rating` precalculado en el documento del usuario (ver [Users](Users)) sin correr una aggregation sobre `exchanges` en cada visita al perfil.
