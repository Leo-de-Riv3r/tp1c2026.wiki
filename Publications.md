Una **publicación** es un "posteo" abierto: el usuario disponibiliza N unidades de **una** figurita y queda a la espera de recibir [propuestas](Proposals). A diferencia de una [subasta](Auctions), no tiene fecha de cierre ni puja entre ofertantes — el publicante acepta o rechaza propuestas una a una.

**Base path**: `/api/publications` · **Lifecycle**: `ACTIVE → FINALIZED` (cuando `remainingCount` llega a 0) o `ACTIVE → CANCELLED` (cancela el publicante).

## Endpoints

| Método | Path | Body / Query | Devuelve | Notas |
|---|---|---|---|---|
| `POST` | `/` | `{ cardId, quantity }` | `ApiResponse<TradePublicationDto>` (201) | Compromete `quantity` unidades de la figurita (`compromisedCount += quantity`). Falla si no tenés la figurita o si `available < quantity`. `quantity ≥ 1`. |
| `GET` | `/` | `userId?`, `name?`, `country?`, `team?`, `category?`, `page` (1), `per_page` (10) | `PaginationDtoOutput<TradePublicationDto>` | Con `userId` → publicaciones de ese usuario (**todos** los estados). Sin `userId` → publicaciones **activas** con filtros, excluyendo las propias. Restringido por `@RequiresOwnerOrAdmin` sobre `userId` (ver [Convenciones](API-Convenciones)). |
| `GET` | `/{publicationId}` | — | `TradePublicationDto` | `404` si no existe. |
| `DELETE` | `/{publicationId}` | — | `ApiResponse<Void>` | Cancela la publicación. **Solo el dueño** (`403` si no). `409` si no está `ACTIVE`. Libera el `compromisedCount` por el `remainingCount` (lo no intercambiado) y **cancela en cascada** las propuestas pendientes, liberando el commit de cada proponente. |

## Persistencia — colección `publications`

```json
{
  "_id": "pub_001",
  "version": 0,
  "publisherUser": "68abc123def456",
  "publisherName": "Pepe Argento",
  "publisherAvatarId": "avatar_1",
  "cardId": "ARG1",
  "cardNumber": 1,
  "cardDescription": "Lionel Messi - Argentina",
  "cardCountry": "Argentina",
  "cardTeam": null,
  "cardCategory": "LEGENDARIO",
  "initialCount": 3,
  "remainingCount": 3,
  "status": "ACTIVE",
  "creationDate": "2026-04-01T10:00:00"
}
```

- `publisherUser` y `card` son `@DocumentReference`; los campos `publisher*` y `card*` son **snapshots** desnormalizados para listar sin lookups.
- **`initialCount`** es la cantidad publicada (inmutable post-creación). **`remainingCount`** es lo que queda por intercambiar: cada propuesta aceptada lo decrementa por su `requestedCount`, y al llegar a 0 la publicación pasa a `FINALIZED` (esa transición la maneja la propia entidad; la cascada de cancelar pendientes vive en el service).
- `version` para optimistic locking.

### Múltiples unidades y `compromisedCount`

Publicar admite **N unidades** (US1 "cantidad disponible"). Crear la publicación **no toca el `quantity`** de la figurita en tu colección: incrementa el `compromisedCount` por `initialCount`. Lo disponible para nuevas operaciones es siempre `quantity - compromisedCount` (ver el mecanismo en [Users → CollectionCard](Users#collectioncard-embebida)). Así, con 5 Messi podés repartir: una publi de 3 + una subasta de 1 + 1 libre, etc.

Cuando una propuesta se acepta, las unidades correspondientes se ceden (baja `quantity` y se libera el commit). Si la publicación se cancela con propuestas pendientes, se libera el commit por todo el `remainingCount`.

### Estados (`PublicationStatus`)

- **`ACTIVE`**: recibiendo propuestas (`remainingCount > 0`).
- **`FINALIZED`**: se aceptaron propuestas hasta `remainingCount = 0`. Se generaron los [Exchanges](Exchanges) correspondientes.
- **`CANCELLED`**: el publicante la retiró; las propuestas pendientes se cancelan en cascada.

> Por qué las propuestas viven en una colección aparte (y no embebidas como las ofertas de una subasta): ver [Proposals](Proposals).
