Una **subasta** pone una figurita a competencia: el publicante la ofrece y otros usuarios ofertan figuritas de su colección. A diferencia de una [publicación](Publications), tiene fecha de cierre y se adjudica al mejor postor.

**Base path**: `/api/auctions` · **Lifecycle**: `ACTIVE → AWARDED` (al cerrar) o `ACTIVE → CANCELLED` (cancela el publicante). Al adjudicarse se crea un [Exchange](Exchanges).

## Endpoints

### Subasta

| Método | Path | Body / Query | Devuelve | Notas |
|---|---|---|---|---|
| `POST` | `/` | `{ cardId, auctionDurationHours, conditions[]? }` | `ApiResponse<AuctionDto>` (201) | Compromete 1 unidad de la figurita. `closeDate = ahora + auctionDurationHours`. `conditions` opcional (ver abajo). |
| `GET` | `/` | `userId?`, `name?`, `country?`, `team?`, `category?`, `cardType?`, `page`, `per_page` | `PaginationDtoOutput<AuctionDto>` | Con `userId` → subastas de ese usuario (**todos** los estados). Sin `userId` → **activas** con filtros, excluyendo las propias. Restringido por `@RequiresOwnerOrAdmin` sobre `userId`. |
| `GET` | `/offers` | `userId?` | `UserBidDto[]` | Ofertas hechas por un usuario (vista "Mis Ofertas", shape plano). Sin `userId` usa el de la sesión. Restringido por `@RequiresOwnerOrAdmin`. |
| `GET` | `/{auctionId}` | — | `AuctionDto` | Detalle. `404` si no existe. |
| `POST` | `/{auctionId}/interested` | — | `ApiResponse<Void>` | Marca al usuario como interesado (lo usa el aviso de "subasta por cerrar"). 🐛 Bug conocido: el FE no lo consume hoy — ver abajo. |
| `DELETE` | `/{auctionId}` | — | `ApiResponse<Void>` | **Solo el dueño.** Cancela: libera el commit del publicante y de todos los bidders pendientes, y los notifica. `409` si no está activa o ya expiró. |

### Ofertas

| Método | Path | Body | Devuelve | Notas |
|---|---|---|---|---|
| `POST` | `/{auctionId}/offers` | `{ items: [{ cardId, amount }] }` | `ApiResponse<AuctionOfferDto>` (201) | El bidder oferta. Falla si es su propia subasta, si está vencida, si **no cumple las `conditions`** (`422`), o si la subasta **llegó al tope de ofertas pendientes** (`409`, ver abajo). Compromete las cards por `amount`. |
| `DELETE` | `/{auctionId}/offers/{offerId}` | — | `ApiResponse<Void>` | El bidder cancela su oferta. Libera su commit. |
| `PUT` | `/{auctionId}/offers/{offerId}/best` | — | `ApiResponse<Void>` | El publicante marca una oferta como `bestOffer`. **No cierra** la subasta. 🐛 Bug conocido: el FE no lo consume hoy — ver *Cierre*. |
| `PUT` | `/{auctionId}/offers/{offerId}/reject` | — | `ApiResponse<Void>` | El publicante rechaza una oferta. Libera el commit del bidder. |
| `PUT` | `/{auctionId}/offers/{offerId}/accept` | — | `ApiResponse<Void>` | **Accept manual**: el publicante elige ganadora y **cierra** la subasta sin esperar al cron. Transfiere bilateralmente, rechaza las demás, crea el [Exchange](Exchanges), incrementa `exchangesAmount` en publicante y winner. |

## Persistencia — colección `auctions`

```json
{
  "_id": "sub_001",
  "version": 0,
  "cardId": "ARG1",
  "cardNumber": 1,
  "cardDescription": "Lionel Messi - Argentina",
  "cardCountry": "Argentina",
  "cardTeam": null,
  "cardCategory": "LEGENDARIO",
  "cardType": "JUGADOR",
  "publisherUser": "68abc123def456",
  "publisherName": "Pepe Argento",
  "publisherAvatarId": "avatar_1",
  "creationDate": "2026-04-01T10:00:00",
  "closeDate": "2026-04-02T10:00:00",
  "conditions": [
    { "type": "MIN_REPUTATION", "quantity": 4 },
    { "type": "MIN_CARD_COUNT", "quantity": 2 }
  ],
  "status": "ACTIVE",
  "bestOffer": null,
  "offers": [ /* AuctionOffer[] embebidas */ ],
  "interestedUsers": ["68def456abc123"]
}
```

- `card`, `publisherUser` e `interestedUsers` son `@DocumentReference`; los campos `card*` y `publisher*` son snapshots.
- Las **`offers` se embeben** (no tienen vida fuera de su subasta). Listar "mis ofertas en cualquier subasta" requiere recorrer las subastas filtrando por `offers.bidderId` (aggregation con `MongoTemplate`), por eso el endpoint `/offers` aparte.

### `AuctionOffer` (embebida)

```json
{
  "id": "bid_uuid",
  "bidderId": "68def456abc123",
  "bidderName": "Moni Argento",
  "bidderRating": 4.5,
  "bidderAvatarId": "avatar_2",
  "offeredItems": [ { "cardId": "MEX7", "amount": 1 } ],
  "status": "PENDING",
  "bidDate": "2026-04-01T15:00:00"
}
```

Además de la referencia `bidder` (`@DocumentReference`), cada oferta guarda un **snapshot plano** del bidder (`bidderId`, `bidderName`, `bidderRating`, `bidderAvatarId`). El `bidderId` es necesario porque la hidratación de `@DocumentReference` dentro de arrays embebidos no funciona bien — el snapshot lo resuelve.

### Tope de ofertas pendientes

Una subasta admite hasta **N ofertas PENDIENTES** (`maxOffersPerAuction`, default **100**, editable por el admin — ver [Admin](Admin)). Es un **soft cap** análogo al de [propuestas](Proposals#tope-de-propuestas-pendientes-marketplace) (anti-spam, no invariante de escasez; la adjudicación se resuelve al cerrar). La diferencia: acá el tope está **motivado por el tamaño del documento** — las offers son subdocumentos **embebidos** (~1.5 KB c/u), así que 100 ofertas ≈ 150 KB por subasta. Subir el límite pediría sacar las offers a una colección aparte; por eso su hard cap coincide con el default (100).

### Condiciones (`conditions`)

Requisitos opcionales que el publicante define para acotar quién puede ofertar. Modeladas como **array de subdocumentos con discriminador `type`** (patrón Strategy: cada tipo valida en su clase). Tipos:

| `type` | Clase | Valida |
|---|---|---|
| `MIN_REPUTATION` | `MinimalReputation` | Rating mínimo del bidder. |
| `MIN_EXCHANGES` | `MinimalExchanges` | Intercambios concretados mínimos del bidder. |
| `MIN_CARD_COUNT` | `MinimalCardCount` | Cantidad mínima de figuritas en la oferta. |
| `MIN_CATEGORY` | `MinimalCategory` | Categoría mínima de las figuritas ofrecidas. |

El array vacío significa "sin condiciones". Sumar un tipo nuevo no requiere tocar el schema del documento.

### Estados

- **Subasta** (`AuctionStatus`): `ACTIVE` (recibe ofertas) / `AWARDED` (cerró y se adjudicó la mejor) / `CANCELLED` (la retiró el publicante).
- **Oferta** (`AuctionOfferStatus`): `PENDING` / `ACCEPTED` (ganó) / `REJECTED` (la rechazó el publicante o perdió al cerrar) / `CANCELLED` (la retiró el bidder).

### Cierre: cron + accept manual + `bestOffer`

Una subasta sale de `ACTIVE` por dos caminos:

- **Accept manual** (`PUT .../accept`): el publicante elige la oferta ganadora y cierra la subasta → `AWARDED`. Es el camino que **usa el FE** hoy.
- **Cron `AuctionCloser`** (cada 5 min): al cumplirse el `closeDate`, cierra la subasta **leyendo `bestOffer`** — si hay `bestOffer`, la adjudica (`AWARDED`: transfiere, rechaza las demás, crea el Exchange, incrementa `exchangesAmount`); si `bestOffer` es `null`, la **cancela** (`CANCELLED`) y libera los commits.

`bestOffer` se setea con `PUT .../best` (el publicante marca su preferida; **no** cierra la subasta) o queda seteada al adjudicar por accept manual.

> 🐛 **Bug conocido (detectado post-entrega).** Falta el **algoritmo de selección de mejor oferta** que debía setear `bestOffer` automáticamente, y el FE tampoco cablea `PUT /best`. Por eso `bestOffer` está siempre en `null` al vencer y **el cron cancela toda subasta que expira sin accept manual** —aunque tenga ofertas—, en vez de adjudicarla. El único camino de adjudicación que funciona hoy es el **accept manual**. Lo encontramos probando los cierres por vencimiento; queda pendiente implementar el algoritmo (y/o cablear `/best`). Ver [Entrega 4](Entrega-4).

## Interés y aviso de "subasta por cerrar"

`POST /{auctionId}/interested` marca al usuario en `interestedUsers`. Sobre eso se construye la alerta `AUCTION_ENDING_SOON` (US11):

- Al **crear** la subasta, `NotificationService.scheduleAuctionEndingNotifications` agenda una `ScheduledNotification` (colección `scheduled_notifications`) por cada lead-time antes del `closeDate`. Cada una acumula los `userIds` interesados.
- Al marcarse interesado, el usuario se **suma** a las agendadas de esa subasta.
- El cron `AuctionNotificationGenerator` (cada ~5 min) **entrega** las vencidas como [`UserNotification`](Users#usernotification-embebida) a cada interesado (deliver-then-delete, con dedupe por usuario+subasta para no inundar) y las borra. Vive en Mongo para sobrevivir a restarts.

> 🐛 **Bug conocido (detectado post-entrega).** `interestedUsers` solo se puebla vía `POST /interested`, que **se nos escapó cablear en el FE** (el seed lo deja vacío). Así que, aunque toda la maquinaria del backend corre, la alerta `AUCTION_ENDING_SOON` **no tiene destinatarios** en la práctica. Falta cablear el "me interesa" en el FE para que el aviso llegue. Ver [Entrega 4](Entrega-4).
