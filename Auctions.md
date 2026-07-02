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
| `POST` | `/{auctionId}/interested` | — | `ApiResponse<Void>` | Marca al usuario como interesado (lo usa el aviso de "subasta por cerrar"). El FE lo cablea con el botón "Me interesa" (subastas activas ajenas). |
| `DELETE` | `/{auctionId}` | — | `ApiResponse<Void>` | **Solo el dueño.** Cancela: libera el commit del publicante y de todos los bidders pendientes, y los notifica. `409` si no está activa o ya expiró. |

### Ofertas

| Método | Path | Body | Devuelve | Notas |
|---|---|---|---|---|
| `POST` | `/{auctionId}/offers` | `{ items: [{ cardId, amount }] }` | `ApiResponse<AuctionOfferDto>` (201) | El bidder oferta. Falla si es su propia subasta, si está vencida, si **no cumple las `conditions`** (`422`), o si la subasta **llegó al tope de ofertas pendientes** (`409`, ver abajo). Compromete las cards por `amount`. |
| `DELETE` | `/{auctionId}/offers/{offerId}` | — | `ApiResponse<Void>` | El bidder cancela su oferta. Libera su commit. |
| `PUT` | `/{auctionId}/offers/{offerId}/best` | — | `ApiResponse<Void>` | El publicante **pre-marca** una oferta como `bestOffer` (**no cierra** la subasta). Es opcional: si al vencer no hay ninguna marcada, el cron elige la mejor automáticamente — ver *Cierre*. |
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
    { "_class": "…conditions.MinimalReputation", "reputation": 4 },
    { "_class": "…conditions.MinimalCardCount", "count": 2 }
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

Requisitos opcionales que el publicante define para acotar quién puede ofertar. Modeladas como **subdocumentos polimórficos** (patrón Strategy: cada tipo valida en su clase). Tipos:

| `filterName` | Clase | Valida |
|---|---|---|
| `MIN_REPUTATION` | `MinimalReputation` | Rating mínimo del bidder. |
| `MIN_EXCHANGES` | `MinimalExchanges` | Intercambios concretados mínimos del bidder. |
| `MIN_CARD_COUNT` | `MinimalCardCount` | Cantidad mínima de figuritas en la oferta. |
| `MIN_CATEGORY` | `MinimalCategory` | Categoría mínima de las figuritas ofrecidas. |

El array vacío significa "sin condiciones". Sumar un tipo nuevo no requiere tocar el schema del documento.

**Persistencia vs API.** En Mongo cada condición se guarda polimórficamente: sin `@TypeAlias`, el discriminador es `_class` (el FQN del subtipo) y cada una persiste su propio campo — `reputation`, `count`, `quantity` (`MinimalExchanges`) o `category`. En la **API** el shape es plano: `{ filterName, quantity?, value? }`, donde `filterName` es el tipo (`MIN_REPUTATION`, `MIN_CATEGORY`, …), `quantity` el umbral numérico y `value` la categoría mínima (`MIN_CATEGORY`).

### Estados

- **Subasta** (`AuctionStatus`): `ACTIVE` (recibe ofertas) / `AWARDED` (cerró y se adjudicó la mejor) / `CANCELLED` (la retiró el publicante).
- **Oferta** (`AuctionOfferStatus`): `PENDING` / `ACCEPTED` (ganó) / `REJECTED` (la rechazó el publicante o perdió al cerrar) / `CANCELLED` (la retiró el bidder).

### Cierre: cron + accept manual + `bestOffer`

Una subasta sale de `ACTIVE` por dos caminos:

- **Accept manual** (`PUT .../accept`): el publicante elige la oferta ganadora y cierra la subasta → `AWARDED`. Es el camino que **usa el FE** hoy.
- **Cron `AuctionCloser`** (cada 5 min): al cumplirse el `closeDate`, **adjudica a la mejor oferta**. Toma la `bestOffer` si el publicante la pre-marcó; si no, la **auto-selecciona** entre las pendientes (`selectBestOffer`, ver abajo). Con ganadora → `AWARDED` (transfiere, rechaza las demás, crea el Exchange, incrementa `exchangesAmount`); **solo si no recibió ninguna oferta** → `CANCELLED` y libera los commits.

`bestOffer` puede quedar seteada de tres formas: por `PUT .../best` (el publicante marca su preferida sin cerrar), al adjudicar por accept manual, o auto-seleccionada por el cron al vencer.

> **Selección automática de la mejor oferta.** Cuando el cron cierra una subasta que no tiene `bestOffer` marcada, `selectBestOffer` rankea las ofertas **pendientes** y elige la mejor. El orden de criterios es **rareza → cantidad → rating**: la categoría más alta entre las cartas ofrecidas, luego el total de unidades ofrecidas, luego el rating del oferente; la oferta más temprana desempata. Además, las `conditions` de la subasta **promueven su dimensión asociada al frente del ranking** (una subasta con una condición sobre categoría prioriza la rareza, una sobre cantidad prioriza el volumen, etc.), y las dimensiones restantes siguen en el orden fijo. Así, toda subasta que vence con al menos una oferta se **adjudica** — el accept manual sigue disponible para cerrarla antes de tiempo.

## Interés y aviso de "subasta por cerrar"

`POST /{auctionId}/interested` marca al usuario en `interestedUsers`. Sobre eso se construye la alerta `AUCTION_ENDING_SOON` (US11):

- Al **crear** la subasta, `NotificationService.scheduleAuctionEndingNotifications` agenda una `ScheduledNotification` (colección `scheduled_notifications`) por cada lead-time antes del `closeDate`. Cada una acumula los `userIds` interesados.
- Al marcarse interesado, el usuario se **suma** a las agendadas de esa subasta.
- El cron `AuctionNotificationGenerator` (cada ~5 min) **entrega** las vencidas como [`UserNotification`](Users#usernotification-embebida) a cada interesado (deliver-then-delete, con dedupe por usuario+subasta para no inundar) y las borra. Vive en Mongo para sobrevivir a restarts.

> El botón "Me interesa" del FE llama a `POST /interested` y puebla `interestedUsers`, así que la alerta `AUCTION_ENDING_SOON` ya tiene destinatarios. En la entrega final se cableó este endpoint, que antes había quedado sin conectar del lado del FE.
