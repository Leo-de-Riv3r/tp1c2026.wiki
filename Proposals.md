Una **propuesta** es lo que un usuario genera para obtener unidades de una [publicación](Publications): ofrece **N figuritas de su colección** a cambio de **M unidades** (`requestedCount`) de la figurita publicada, y queda a la espera de que el publicante la acepte o rechace.

**Base path**: `/api/proposals` · **Lifecycle**: `PENDING → ACCEPTED / REJECTED / CANCELLED`. Aceptarla dispara un [Exchange](Exchanges).

## Endpoints

| Método | Path | Body / Query | Devuelve | Notas |
|---|---|---|---|---|
| `POST` | `/` | `{ publicationId, cardIds[], requestedCount }` | `ApiResponse<TradeProposalDto>` (201) | Compromete **una unidad de cada `cardId`** (los repetidos cuentan cada aparición). `409` si: la publicación no está activa, `requestedCount > remainingCount`, **ya tenés una propuesta pendiente en esa publicación**, la publicación **llegó al tope de pendientes** (ver abajo), o proponés sobre tu propia publicación. `404` si no tenés alguna card. `cardIds` no vacía, `requestedCount ≥ 1`. |
| `GET` | `/` | `userId?`, `role?` (`proposer`\|`publisher`\|`receiver`), `status?`, `publicationId?` | `TradeProposalDto[]` | Por default `role=proposer` (las que enviaste). Restringido por `@RequiresOwnerOrAdmin` sobre `userId`. Con `publicationId` lista las de esa publicación (para vos como participante). |
| `GET` | `/{proposalId}` | — | `TradeProposalDto` | `404` si no existe. |
| `PUT` | `/{proposalId}/accept` | — | `ApiResponse<String>` con el `exchangeId` en `data` | **Solo el publicante.** Transfiere bilateralmente (el publicante cede `requestedCount` de la figurita publicada y recibe las cards ofrecidas), decrementa `remainingCount`, incrementa `exchangesAmount` de ambos y crea el [Exchange](Exchanges). Si `remainingCount` llega a 0 ⇒ la publicación pasa a `FINALIZED` y las pendientes se cancelan en cascada. |
| `PUT` | `/{proposalId}/reject` | — | `ApiResponse<Void>` | **Solo el publicante.** Libera el `compromisedCount` del proponente. |
| `PUT` | `/{proposalId}/cancel` | — | `ApiResponse<Void>` | **Solo el proponente.** Libera su `compromisedCount`. |

## Persistencia — colección `proposals`

```json
{
  "_id": "prop_007",
  "version": 0,
  "publication": "pub_001",
  "proposerUser": "68def456abc123",
  "receiver": "68abc123def456",
  "cards": ["MEX7", "MEX7", "BRA3"],
  "requestedCount": 1,
  "status": "PENDING",
  "creationDate": "2026-04-10T14:00:00"
}
```

- `publication`, `proposerUser`, `receiver` y cada elemento de `cards` son **`@DocumentReference`**. A diferencia de publicaciones y subastas, la propuesta **no guarda snapshots desnormalizados**: el mapper resuelve los lookups al armar el `TradeProposalDto` para las vistas "propuestas recibidas" / "enviadas".
- **Cantidad ofrecida por repetición.** `cards` es una lista plana **sin cantidades**: para ofrecer 2 unidades de una figurita, el `cardId` aparece **dos veces** (en el ejemplo, `2× MEX7 + 1× BRA3`). Cada ocurrencia compromete una unidad. Es asimétrico respecto de las ofertas de subasta, que sí usan `{ cardId, amount }` explícito (ver [Auctions](Auctions)).
- **`requestedCount`** es cuántas unidades de la figurita **publicada** pide el proponente (`1 ≤ requestedCount ≤ publication.remainingCount` al crearse). Permite pedir varias unidades en una sola propuesta.
- `version` para optimistic locking.

### Por qué colección aparte (y no embebida en la publicación)

Las **ofertas de una subasta** se embeben dentro de la subasta porque solo se consultan en ese contexto. Las propuestas, en cambio, son colección de primera clase porque:

- **Doble pertenencia**: cada propuesta involucra al proponente y al publicante, con un caso de uso explícito desde ambos lados ("las que envié" / "las que recibí").
- **Volumen potencialmente grande**: una publicación puede recibir muchas propuestas; embeberlas haría crecer el documento. Como colección aparte el tamaño no es problema, y de todos modos limitamos las pendientes con un tope (abajo).

### Tope de propuestas pendientes (marketplace)

Una publicación admite hasta **N propuestas PENDIENTES** (`maxPendingProposals`, default **50**, editable por el admin hasta un hard cap de 100 — ver [Admin](Admin)). El tope es sobre el **total** de pendientes de la publicación, sumando las de todos los usuarios.

Aparte, el límite es **por usuario**: cada usuario puede tener **a lo sumo una** propuesta pendiente sobre una misma publicación (no puede apilar varias suyas). **Muchos usuarios distintos sí pueden proponer a la vez** sobre la misma publicación — esa competencia es el punto del marketplace; lo que se bloquea es que vos dupliques *tu* propuesta pendiente.

Se permite **sobre-suscripción**: varias propuestas pueden competir por las mismas unidades. La disponibilidad real **no se valida al crear** (el viejo cupo que sumaba `requestedCount` y tiraba `NoAvailableSlotsException` se removió), sino que se resuelve **al aceptar**: `decrementRemaining` baja el `remainingCount` y, al llegar a 0, la cascada cancela las pendientes que ya no entran.

> Es un **soft cap** a propósito (anti-spam, no invariante de escasez): el `count + insert` no está serializado, así que dos creates concurrentes en el borde podrían terminar en N+1. La escasez real sí está serializada, en el accept (`@Version` + `@Retryable`). Hacerlo estricto queda diferido.

### Cómo se comprometen las cards ofrecidas

Crear la propuesta funciona como publicar desde el lado del que ofrece: cada card en `cards` incrementa el `compromisedCount` del proponente por 1 (repeticiones cuentan). Mientras esté `PENDING`, esas figuritas no se pueden ofrecer en otra propuesta ni publicar/subastar. Ver el mecanismo en [Users → CollectionCard](Users#collectioncard-embebida).

### Estados y transiciones (`TradeProposalStatus`)

| Transición | Qué la dispara | Efecto sobre el `compromisedCount` del proponente |
|---|---|---|
| `PENDING → ACCEPTED` | El publicante la acepta. | Las unidades se transfieren al publicante (baja `quantity`, se libera el commit). |
| `PENDING → REJECTED` | El publicante la rechaza, o la publicación llegó a `remainingCount: 0` por otras aceptaciones. | Se libera el commit. |
| `PENDING → CANCELLED` | El proponente la retira, o la publicación fue cancelada (cascada). | Se libera el commit. |

La distinción `REJECTED` vs `CANCELLED` queda como audit trail: `REJECTED` = la descartó el publicante / la dinámica de la publicación; `CANCELLED` = la decisión vino del proponente o se canceló todo el flujo.
