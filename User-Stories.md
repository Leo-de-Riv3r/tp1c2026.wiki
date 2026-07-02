# Users

Perfil del usuario y todo lo que pertenece a él: su **colección** de figuritas, sus **faltantes**, las **sugerencias** de intercambio que recibe y sus **notifications**. Todo esto se persiste **embebido** en el documento del usuario.

**Base path**: `/api/users`

## Autorización

- `GET /users` es **admin-only** (`@RequiresRole("ADMIN")`).
- El resto de los endpoints son `/users/{id}/...` y llevan `@ValidatesPathUser` + `@RequiresOwnerOrAdmin`: primero validan que el usuario del path exista (`404` si no), luego que seas ese usuario o un admin (`403` si no). Ver [Arquitectura → Autorización](Arquitectura#autorización).

## Endpoints

### Perfil

| Método | Path | Devuelve | Notas |
|---|---|---|---|
| `GET` | `/` | `UserDto[]` | **Admin**. Listado completo de usuarios. Todavía no lo consumimos desde el FE; quedó pensado para una eventual vista de administración. |
| `GET` | `/{id}` | `UserDto` | Perfil público (sin `passwordHash` ni arrays pesados). |

### Colección

| Método | Path | Body | Devuelve | Notas |
|---|---|---|---|---|
| `GET` | `/{id}/collection` | — | `CollectionCardDto[]` | Figuritas en colección con `quantity` y `available` (= `quantity − compromisedCount`). El `compromisedCount` es interno: el DTO **no** lo expone (tampoco `acquisitionDate` ni `acquisitionOrigin`). |
| `POST` | `/{id}/collection` | `{ cardId, quantity? }` | `CollectionCardDto` | Agrega a la colección. `quantity` es opcional (default 1, entre 1 y 100). Si la figurita ya estaba, **incrementa** y limpia la card de faltantes. `201` si fue alta nueva, `200` si fue incremento. |
| `PATCH` | `/{id}/collection/{cardId}` | — | `204` | Decrementa en 1. Si queda en 0, borra la entry. `409` si no hay unidades disponibles para bajar (ej: comprometidas en una operación activa). |

### Faltantes

| Método | Path | Body | Devuelve | Notas |
|---|---|---|---|---|
| `GET` | `/{id}/missing-cards` | — | `MissingCardDto[]` | Figuritas que el usuario busca. |
| `POST` | `/{id}/missing-cards` | `{ cardId }` | `MissingCardDto` (201) | Marca una figurita como faltante. Idempotente: agregar dos veces el mismo `cardId` no duplica. (No se puede marcar como faltante una que ya tenés en colección — la invariante la mantiene el `User`.) |
| `DELETE` | `/{id}/missing-cards/{cardId}` | — | `204` | Saca de faltantes (no la agrega a la colección; eso lo hace `POST /collection`). |

### Sugerencias

| Método | Path | Devuelve | Notas |
|---|---|---|---|
| `GET` | `/{id}/suggestions` | `SuggestionResult[]` | Sugerencias precomputadas por el cron `SuggestionGenerator`. Cada una apunta a una publicación o subasta activa concreta cuya figurita matchea un faltante del usuario. |

### Notifications

| Método | Path | Query / Body | Devuelve | Notas |
|---|---|---|---|---|
| `GET` | `/{id}/notifications` | `status` (**requerido**: `READ`\|`UNREAD`), `page` (def 1), `per_page` (def 20) | `PaginationDtoOutput<NotificationDto>` | Notifications del usuario, paginadas y filtradas por estado. |
| `PUT` | `/{id}/notifications/read` | — | `204` | Marca **todas** como leídas. |
| `PUT` | `/{id}/notifications/{notificationId}/read` | — | `204` | Marca **una** como leída. |

## Persistencia — documento `users`

```json
{
  "_id": "68abc123def456",
  "version": 0,
  "name": "Pepe Argento",
  "email": "peperacing@gmail.com",
  "passwordHash": "$2a$10$...",
  "avatarId": "avatar_1",
  "role": "USER",
  "rating": 4.2,
  "exchangesAmount": 3,
  "creationDate": "2026-01-01T00:00:00",
  "collection": [ /* CollectionCard[] */ ],
  "missingCards": [ /* MissingCard[] */ ],
  "suggestions": [ /* Suggestion[] */ ],
  "notifications": [ /* UserNotification[] */ ]
}
```

- `passwordHash` se persiste pero **nunca** sale en el `UserDto`.
- `role` distingue `USER` / `ADMIN` (el admin es un user más, ver [Auth](Auth)).
- `rating` y `exchangesAmount` son **derivados precalculados** (ver [Exchanges](Exchanges) y la nota de [entidades ricas](Arquitectura#modelo-de-dominio-entidades-ricas)). `rating` arranca en `0.0` y queda `null` si el usuario no recibió ningún feedback.
- `version` es para optimistic locking (ver [Arquitectura → Concurrencia](Arquitectura#concurrencia-replica-set--optimistic-locking--retry)).
- El `vectorProfile` que usa el cron de sugerencias es `@Transient`: se reconstruye en memoria al hidratar, no se persiste.

### `CollectionCard` (embebida)

Snapshot del catálogo + estado de stock del usuario:

```json
{
  "cardId": "FWC1",
  "number": 1,
  "description": "Lionel Messi - Argentina",
  "country": "Argentina",
  "team": null,
  "category": "LEGENDARIO",
  "quantity": 3,
  "compromisedCount": 1,
  "acquisitionDate": "2026-03-15",
  "acquisitionOrigin": "MANUAL"
}
```

El mecanismo clave es **`compromisedCount`**: crear una publicación, subasta o propuesta **no toca `quantity`**, sino que incrementa `compromisedCount`. La cantidad realmente disponible para nuevas operaciones es siempre:

```
available = quantity - compromisedCount
```

`commit(n)` reserva (falla con `409` si `available < n`), `release(n)` libera al cancelar/rechazar, y al concretarse un trade se hace `release` + `decrement` (las unidades se cedieron). Toda esta lógica vive en la entidad `CollectionCard`, no en los services — ver [entidades ricas](Arquitectura#modelo-de-dominio-entidades-ricas). El detalle de cómo lo usan las operaciones está en [Publications](Publications), [Auctions](Auctions) y [Proposals](Proposals).

### `MissingCard` (embebida)

```json
{
  "cardId": "MEX7",
  "number": 7,
  "description": "Hirving Lozano - México",
  "country": "México",
  "team": null,
  "category": "EPICO",
  "addedAt": "2026-04-01"
}
```

`addedAt` (fecha en que se marcó como faltante) habilita priorizar sugerencias por antigüedad, alertas más descriptivas y el ranking de "más buscadas" del admin. Una figurita no puede estar a la vez en `collection` y en `missingCards`: el `User` mantiene esa invariante (agregar a la colección la saca de faltantes).

### `Suggestion` (embebida)

Generada por el cron `SuggestionGenerator` (capeada a 10 por usuario, se recalcula completa en cada corrida). Apunta a una **publicación o subasta concreta** (no a un usuario), con snapshot de la card y del publisher:

```json
{
  "sourceType": "PUBLICATION",
  "sourceId": "pub_001",
  "cardId": "MEX7",
  "cardNumber": 7,
  "cardDescription": "Hirving Lozano - México",
  "cardCountry": "México",
  "cardTeam": null,
  "cardCategory": "EPICO",
  "publisherUserId": "68def456abc123",
  "publisherName": "Moni Argento",
  "publisherAvatarId": "avatar_2",
  "generatedAt": "2026-04-20T10:00:00"
}
```

Solo expone datos públicos (card + publisher); la colección privada del otro usuario no se filtra. El flujo UX desde el FE es navegar a esa publicación/subasta y proponer/ofertar como en la búsqueda.

> **Siembra y asignación de grupos.** El cron arma los candidatos a partir de una colección de **grupos de perfil**. Para que funcione en cualquier entorno —incluido cloud, donde nada la inicializa—, al arranque `SuggestionGenerator` **siembra los grupos si faltan** (`seedGroupsIfEmpty`) y luego, en cada corrida, `updateSuggestionsForUsers` **(re)asigna cada usuario a sus grupos** (`assignUsersToGroups`) antes de generar: sin esa asignación los grupos no tienen vecinos y el pool de candidatos queda vacío. Como refuerzo, un guard `if (groups.isEmpty()) return;` evita el caso en que una corrida sin grupos sobrescribiría las sugerencias existentes con una lista vacía.

### `UserNotification` (embebida)

Las notifications **de un usuario** se embeben en su documento (tope `MAX_NOTIFICATIONS = 20`, con desalojo FIFO que prioriza descartar las ya leídas). Es una **tagged-union**:

- **Propia** (`own`): trae su contenido inline en `data` (`NotificationData` con `type`, `message`, `referenceId` y —en los avisos de carta disponible— `cardId`).
- **Referencia a global** (`globalRef`): solo guarda `globalId`, apuntando a un documento de [`global_notifications`](Admin); el contenido se resuelve desde ahí al armar el DTO.

```json
{
  "id": "a3f1c8e0-7b2d-4e91-9c5a-1f2e3d4c5b6a",
  "status": "UNREAD",
  "createdAt": "2026-04-20T10:00:00",
  "data": {
    "type": "WANTED_CARD_AVAILABLE_IN_PUBLICATION",
    "message": "Apareció una figurita que buscás en una publicación",
    "referenceId": "pub_001",
    "cardId": "MEX7"
  },
  "globalId": null
}
```

El **estado `READ`/`UNREAD` vive siempre acá, por usuario** — incluso para las globales —, así marcar una leída no afecta a nadie más. El `NotificationDto` que ve el FE sale resuelto: `{ id, message, read, type, referenceId }`, donde `type` + `referenceId` permiten armar el deep-link al recurso que la disparó.

> Las notifications de **broadcast** (admin → todos) viven en la colección aparte [`global_notifications`](Admin).

#### Cómo se generan las propias

- Cuando aparece una card que un usuario busca en una publicación/subasta nueva (`WANTED_CARD_AVAILABLE_IN_PUBLICATION` / `..._IN_AUCTION`), con dedupe **por carta** (`hasUnreadNotificationForCard`): no repite si el usuario ya tiene una sin leer de esa figurita, aunque aparezca en otra publicación. El `referenceId` guarda la publicación/subasta concreta —para que el FE arme el deep-link— y el `cardId` es la clave de dedupe (los dos campos son independientes).
- Cuando una subasta a la que el usuario se marcó como interesado está por cerrar (`AUCTION_ENDING_SOON`), vía el cron `AuctionNotificationGenerator`. Ver [Auctions](Auctions).
