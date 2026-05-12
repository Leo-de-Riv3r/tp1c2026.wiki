# API Endpoints — Status tag Entrega_2 + actualizaciones post-entrega

En esta página detallamos el estado de los controllers al momento de la Entrega 2 (tag `Entrega_2`)
Al final del documento hay una sección con los cambios post-entrega que ya viven fuera de master (y serán mergeados a la brevedad), para que quede registrado qué se estuvo actualizando/corrigiendo

**Base path**: `/api`  
Todos los endpoints requieren `Authorization: Bearer <token>`, salvo los de `/auth`  

## Status codes esperados
- `2xx` - Operación exitosa
- `400` - Bad Request → Validación fallida en el body o query (Por ejemplo: quantity viene como 0, falta un campo obligatorio, etc)
- `401` - Token inválido (como vencido) o faltante
- `403` - Forbidden → Autenticado pero sin permiso para la operación (Por ejemplo: un usuario no puede cancelar la subasta de otro)
- `404` - Not Found → Recurso inexistente
- `409` - Conflict → El recurso existe pero está en un estado que no permite la operación (Por ejemplo: cancelar una publicación que ya está FINALIZED, o aceptar una propuesta que ya fue rechazada)
- `422` - Unprocessable Entity → El request está bien armado pero rompe alguna regla de dominio (Por ejemplo: querer publicar 5 unidades de una figurita cuando solo tenés 3 disponibles)

---

## Auth — `/api/auth`

| Método | Path | Body | Devuelve | Notas |
|---|---|---|---|---|
| `POST` | `/login` | `{ email, password }` | `{ token, user }` | Login de usuario común |
| `POST` | `/register` | `{ name, email, password, avatarId }` | `UserDto` | Crea user + hashea password |
| `POST` | `/admin/login` | `{ email, password }` | `{ token, user }` | Login de admin con credenciales de config (`admin.email` / `admin.password`) Otros emails → 401 |
| `POST` | `/logout` | — | `204` | No-op del lado del server (JWT stateless) |

---

## Users — `/api/users`

| Método | Path | Body | Devuelve | Notas |
|---|---|---|---|---|
| `GET` | `/` | — | `UserDto[]` | Pensado para admin view (la pantalla y endpoints de estadísticas son WIP) |
| `GET` | `/{id}` | — | `UserDto` | 404 si no existe |
| `GET` | `/{id}/collection` | — | `CollectionCard[]` | Cards en colección con `quantity`, `compromisedCount`, `available` |
| `POST` | `/{id}/collection` | `{ cardId }` | `CollectionCard` | Si la figurita ya está en la colección, `quantity`++ <br/> Limpia la figurita de `missing-cards`. `201` si fue nueva, `200` si fue increment |
| `PATCH` | `/{id}/collection/{cardId}` | — | `204` | `quantity`-- <br/> Si quedaba en 1 → borra la entry. `409 InsufficientCardException` si `available < 1` (por ejemplo, comprometida en una publicación) |
| `GET` | `/{id}/missing-cards` | — | `MissingCard[]` | Lista de faltantes del user |
| `POST` | `/{id}/missing-cards` | `{ cardId }` | `MissingCard` | `409 ConflictException` si la figurita ya está en la colección <br/> Idempotente: agregar dos veces el mismo cardId no duplica |
| `DELETE` | `/{id}/missing-cards/{cardId}` | — | `204` | Saca de missing-cards (no agrega a collection, eso lo hace el POST /collection) |

---

## Cards — `/api/cards`

| Método | Path | Query params | Devuelve | Notas |
|---|---|---|---|---|
| `GET` | `/catalog` | — | `Card[]` | Catálogo completo (500 figuritas del seed por ahora) |
| `GET` | `/catalog/{id}` | — | `Card` | 404 si no existe |
| `GET` | `/search` | `number, description, country, category, type` | `501 Not Implemented` | Quedó pendiente de implementar para esta entrega - ver [notas al final](#pendientesconsideraciones) |

---

## Publications — `/api/publications`

Publicación de intercambio: el usuario ofrece N unidades de **una** figurita, cualquier otro usuario puede proponer un trade al encontrar la figurita como disponible en la búsqueda del Home  
Lifecycle: `ACTIVE → FINALIZED` (cuando `remainingCount=0` por aceptar propuestas) o `ACTIVE → CANCELLED` (cancela la publicación manualmente)

| Método | Path | Body / Query | Devuelve | Notas |
|---|---|---|---|---|
| `POST` | `/` | `{ cardId, quantity }` | `{ publicationId }` | Compromete `quantity` unidades de la figurita de la colección del publisher (`compromisedCount += quantity`) <br/> Falla si no tiene la figurita o si `available < quantity` <br/> Validaciones: `cardId` no blank, `quantity ≥ 1` |
| `GET` | `/` | `userId, name, country, team, category, page, per_page` | `PaginationDtoOutput<TradePublicationDto>` | Si pasás `userId` → publicaciones de ese user (todos los estados por ahora) <br/> Si no → publicaciones activas con filtros |
| `GET` | `/{publicationId}` | — | `TradePublicationDto` | 404 si no existe |
| `DELETE` | `/{publicationId}` | — | `204` | Cancela la publicación <br/> Libera `compromisedCount` por `remainingCount` (lo no intercambiado) <br/>  Cancela en cascada todas las propuestas pendientes y libera el commit del usuario que realizó la publicación <br/> `403` si no sos el dueño, `409` si la publicación no está ACTIVE |

---

## Proposals — `/api/proposals`

Propuesta sobre una publicación: el bidder ofrece N figuritas (`cardIds[]`) pidiendo M unidades (`requestedCount`) de la figurita publicada  
Lifecycle: `PENDING → ACCEPTED/REJECTED/CANCELLED`. La aceptación dispara un Exchange.

| Método | Path | Body / Query | Devuelve | Notas |
|---|---|---|---|---|
| `POST` | `/` | `{ publicationId, cardIds[], requestedCount }` | `{ proposalId }` | Compromete una unidad de cada cardId (con repetidos cuenta cada aparición) <br/> Falla si: la publicación no está activa, requested > remaining, cupos llenos (pendingRequested >= remaining), propones sobre tu propia publicación, no tenés alguna card, available < 1 para alguna <br/> Validaciones: publicationId no blank, cardIds no empty, requestedCount ≥ 1 <br/> El check de cupos actual (pendingRequested >= remaining) limita mucho las publicaciones chicas (Por ej.: una publicación de 1 unidad solo admite 1 propuesta pending a la vez) <br/> Esto aplica solo a la Entrega 2, se corrige para la próxima versión — ver [notas al final](#pendientesconsideraciones) |
| `GET` | `/` | `userId, role=proposer\|publisher\|receiver, status, publicationId` | `TradeProposalDto[]` | Por defecto `role=proposer` (las que enviaste) <br/> Filtros opcionales |
| `GET` | `/{proposalId}` | — | `TradeProposalDto` | 404 si no existe |
| `PUT` | `/{proposalId}/accept` | — | `200` | Solo el publisher de la publicación <br/> Decrementa `publication.remainingCount -= requested` <br/> Transfiere las figuritas bilateralmente (publisher cede `requested` unidades de la figurita publicada y recibe las offered cards, viceversa para el proposer) <br/> Incrementa `exchangesAmount` para ambos <br/> Crea Exchange histórico con origin `PROPUESTA` <br/> Si `remainingCount=0` ⇒ publi pasa a `FINALIZED` y las pendientes se cancelan en cascada |
| `PUT` | `/{proposalId}/reject` | — | `200` | Solo el publisher <br/> Libera el `compromisedCount` del proponente |
| `PUT` | `/{proposalId}/cancel` | — | `200` | Solo el proponente <br/> Libera su `compromisedCount` |

---

## Auctions — `/api/auctions`

Subasta de una figurita: el publisher pone una figurita a subastar, otros usuarios ofertan sus figuritas  
Lifecycle: `ACTIVE → AWARDED/CANCELLED`. Al cerrar (job de `closeExpiredAuction`) se adjudica al mejor postor y se crea Exchange con origin `SUBASTA`

| Método | Path | Body / Query | Devuelve | Notas |
|---|---|---|---|---|
| `POST` | `/` | `{ cardId, auctionDurationHours, conditions[] }` | `{ auctionId }` | Compromete 1 unidad de la figurita <br/> Por el momento, `conditions` puede incluir `MIN_REPUTATION`, `MIN_EXCHANGES`, `MIN_CARD_COUNT`, `MIN_CATEGORY` |
| `GET` | `/` | `name, country, team, category, cardType, page, per_page` | `PaginationDtoOutput<AuctionDto>` | Subastas activas con filtros opcionales <br/> **No acepta `userId`** — para listar las del usuario actual hay un endpoint dedicado (ver `/createdByMe` y [notas al final](#pendientesconsideraciones)) |
| `GET` | `/createdByMe` | `page, per_page` | `PaginationDtoOutput<AuctionDto>` | Subastas creadas por el usuario actual (tomado del token), todos los estados |
| `GET` | `/myOffers` | — | `UserBidDto[]` | Ofertas hechas por el usuario actual (token). Shape plano para la vista "Mis Ofertas". Usa el campo desnormalizado `offers.bidderId` para evitar el problema de hidratación de `@DocumentReference` en arrays embebidos |
| `GET` | `/{auctionId}` | — | `AuctionDto` | Detalle de una subasta |
| `POST` | `/{auctionId}/offers` | `{ auctionId, items: [{ cardId, amount }] }` | `201` | El bidder oferta <br/> Falla si es su propia subasta, si vence, o si no cumple las `conditions` <br/> Compromete las cards por `amount` |
| `POST` | `/{auctionId}/interested` | — | `204` | Marca al usuario como interesado - No se usa (ver [notas al final](#pendientesconsideraciones)) |
| `DELETE` | `/{auctionId}` | — | `204` | Solo el publisher <br/> Cancela la subasta <br/> Libera el compromiso del publisher y de todos los bidders pendientes |
| `DELETE` | `/{auctionId}/offers/{offerId}` | — | `204` | El bidder cancela su oferta <br/> Libera su commit <br/> Falla si la subasta ya está vencida. |
| `PUT` | `/{auctionId}/offers/{offerId}/best` | — | `204` | El publisher marca una oferta como su preferida (`bestOffer`). No cierra la subasta: el cierre lo dispara el job `closeExpiredAuction` al vencer `closeDate`, momento en el que se acepta la `bestOffer` actual. En master no existe accept manual — eso se sumó post-entrega (ver `/accept` abajo). |
| `PUT` | `/{auctionId}/offers/{offerId}/reject` | — | `204` | El publisher rechaza una oferta |

**Cuando `closeExpiredAuction` corre** (job programado o invocación manual):
- Si hay `bestOffer`: la acepta, transfiere las figuritas entre publisher y winner, rechaza las demás (libera sus commits). Lo que aún **NO hace en master** (ver post-entrega): incrementar `exchangesAmount` ni crear el Exchange con origin `SUBASTA`
- Si no hay ofertas: cancela la subasta y libera el commit del publisher

---

## Exchanges — `/api/exchanges`

Histórico inmutable de un intercambio concretado. Se crea automáticamente al aceptar una propuesta o al cerrar una subasta. Va a ser la fuente de verdad para feedback y estadísticas
No hay endpoint POST: el Exchange siempre se crea por origen (propuesta o subasta)

| Método | Path | Body / Query | Devuelve | Notas |
|---|---|---|---|---|
| `GET` | `/` | `userId, page, per_page` | `PaginationDtoOutput<ExchangeDto>` | Si pasás `userId` distinto al actual → `403`. Si no pasás `userId` usa el del token |
| `GET` | `/{exchangeId}` | — | `ExchangeDto` | `403` si no participaste en ese exchange <br/> `404` si no existe |
| `POST` | `/{exchangeId}/feedback` | `{ score: 1-5, comment }` | `201` | Solo para participantes <br/> `403` si no lo son <br/> `409` si ya dejaste feedback en este exchange (un slot por user) <br/> `400` si `score` está fuera de `[1, 5]` (validación del DTO) |

**Convención:** `userA` siempre es el publisher (el que cedió la figurita de la publicación o subasta),`userB` es el otro lado (proposer en propuestas, winner en subastas). El feedback se guarda en `feedbackFromA` o `feedbackFromB` según quién lo deje.

---

## Pendientes/consideraciones

algunas notas sobre decisiones de diseño, deudas técnicas y comportamientos que fueron resueltos post-entrega o están como WIP actualmente:

### `GET /cards/search` quedó sin implementar en la entrega
Para el tag de Entrega_2, el endpoint devuelve `501 Not Implemented`. El FE consume un mock mientras tanto para mostrar el componente. Resuelto post-entrega — ver **Cambios post-entrega > Cards** para la versión completa con filtros enriquecidos y paginación split de publicaciones + subastas

### Cupo de propuestas pendientes (`POST /proposals`)
La regla actual `pendingRequested >= remaining` bloquea nuevas propuestas cuando la suma de `requestedCount` de las pendientes iguala o supera el `remaining` de la publicación. **Esto rompe el caso típico de publicaciones chicas**: si publicás 1 figurita, solo podés tener 1 propuesta pending hasta que la aceptes/rechaces, lo que mata la idea de "elegir entre varias ofertas". Teníamos la idea de embeber las propuestas dentro de la publicación (y ahí tenía sentido limitar cuántas caben, para que su documento no creciese indefinidamente). Ahora vemos que esta decisión fue muy limitante, pero quedó implementado así para la entrega
Por esto, vamos a sacar la regla, pero tenemos las siguientes opciones:
- **Sacar el check directamente**: el control para que no se acepten más propuestas de las que la publicación puede cumplir ya lo tenemos — cuando una propuesta se acepta y `remainingCount` queda en 0, `acceptProposal` cancela en cascada las pendientes. Tener este chequeo de cupos termina duplicando esa misma protección
- **Limitar el cupo a un múltiplo de `remaining`** (por ejemplo: `pendingRequested <= remaining * N` con `N=2`), así no se acumulan un montón de propuestas pendientes que probablemente terminen canceladas, pero al menos varios usuarios pueden competir por la misma publicación (y es mucho menos restrictivo que lo anterior)

### `GET /auctions` sin `userId` en la entrega
En lo que llegamos a entregar, listar las subastas del usuario actual requiere usar `GET /auctions/createdByMe`, mientras que `GET /auctions` solo lista activas con filtros y no acepta el parámetro `userId`. Nos parece más prolijo, ya que devolvemos el mismo Dto, unificar esta consulta con query params y que el FE pueda utilizar el mismo endpoint. Resuelto post-entrega unificando todo en `GET /auctions?userId=<id>` y eliminando `/createdByMe` — ver **Cambios post-entrega > Auctions**

### `POST /auctions/{id}/interested` sin consumidor
Hoy el endpoint solo agrega al usuario al array `interestedUsers` de la subasta y lo persiste. **Todavía no lo usamos**. Quedó pensando en futuras funcionalidades (sugerencias de subastas, notificaciones, "tus subastas seguidas")
Plan: lo más probable es que lo eliminemos en favor de un controller único de **suscripciones** que reciba por body el tipo de recurso de interés y su ID (algo como `POST /subscriptions` con `{ resourceType: "AUCTION" | "PUBLICATION" | ..., resourceId }`), en lugar de que cada controller maneje su propio `/interested`. Con eso podríamos centralizar la lógica de "me interesa X" y dejarla preparada para extender a publicaciones u otros recursos sin duplicar endpoints

### `User.rating` nunca se calcula
El campo `private Double rating = null` existe en `User.java`, pero ningún código lo setea o actualiza. Cuando se agrega feedback en `ExchangeService.addFeedback`, se guarda en `Exchange.feedbackFromA` o `feedbackFromB`, pero el rating del recipient queda en `null`. Por eso el FE muestra "Sin rating" o `0` en todos lados. El fix es WIP!
Plan a futuro:
1. En `addFeedback`, después de `leaveFeedback`, identificar al recipient (el otro lado del exchange), recalcular su rating como promedio de todos los scores recibidos en sus exchanges, y persistir
2. Una vez resuelto, en `AuctionOffer` agregar `bidderRating` como snapshot (mismo patrón que `bidderId`/`bidderName`) para evitar hidratar el `User` al consultar el detalle de la subasta

---

### Cobertura de tests acotada en la entrega

En el tag `Entrega_2` teníamos aprox 36 tests centrados principalmente en los happy paths de cada controller. Post-entrega ampliamos esa cobertura para incluir casos borde, validaciones de input y los flows bilaterales completos (aceptación de propuesta con transferencia, cierre de subasta con/sin ofertas, liberación de commits en cancelaciones, etc.)

Armamos un `IntegrationTestBase` para evitar duplicación entre suites (registrar usuarios, loguear, inicializar el catálogo, helpers de publish/propose/accept). Y con eso sumamos alrededor de 56 tests nuevos, llevando el total a **92 tests** funcionando

- **Clases nuevas**: `CardsTests` (5) y `UsersTests` (15)
- **Crecimiento de existentes**: ProposalTests (+13), PublicationTests (+11), ExchangeTests (+9), AuctionTests (+6)
- **Cobertura de los flows que cambiaron post-entrega**: 6 tests nuevos en `AuctionTests` que verifican el accept manual, el cierre por cron con y sin ofertas, el reject de una oferta, el `/best` que no cierra la subasta, la creación del Exchange con origin `SUBASTA` y el incremento de `exchangesAmount` en publisher y winner

Falta todavía sumar cobertura para el cálculo del `User.rating` (cuando lo implementemos) y para algunos casos borde de validaciones de input

---

## Cambios post-entrega (ya en un branch con PR, en breve en master)

Dejamos la lista de actualizaciones a controllers hechas después de la Entrega 2, a fin de que la corrección no se confunda: lo descripto arriba refleja lo entregado; y esto es lo que se sumó después pero que era necesario:

### Cards
- **`GET /cards/search`** pasó de `501 Not Implemented` a implementación completa
  - Nuevos query params: `team`, `pubPage` (default `1`), `pubPerPage` (default `10`), `aucPage` (default `1`), `aucPerPage` (default `10`)
  - El param `type` fue renombrado a `cardType` para consistencia con el resto de la API
  - Devuelve `SearchCardsResponseDto` con `{ publications: PaginationDtoOutput, auctions: PaginationDtoOutput }`:
    combina publicaciones activas + subastas activas que matchean los filtros, en listas paginadas independientes. Usado por la página de búsqueda del Home

### Auctions
- **`GET /auctions`** ahora acepta query param `userId` opcional. Si se envía, devuelve todas las subastas de ese usuario (cualquier estado, sin filtros de actividad). En caso contrario, conserva el comportamiento de listar subastas activas con filtros
- **`GET /auctions/createdByMe`** se eliminó. Su funcionalidad quedó fusionada en `GET /auctions?userId=<id>` (ítem anterior)
- **`GET /auctions/myOffers`** se renombró a **`GET /auctions/offers`** y ahora acepta query param `userId` opcional (si no se envía, usa el del token) <br/> Sigue devolviendo `UserBidDto[]`

### Auctions — adjudicación y cierre

- **Nuevo `PUT /auctions/{auctionId}/offers/{offerId}/accept`**: complementa al `/best`. Es el **accept manual** que faltaba: el publisher elige ganadora y cierra la subasta en ese momento, sin esperar a que el cron se ejecute en la fecha de cierre. Internamente comparte el flow del cron (mismo método `awardAuctionTo`): acepta la oferta, transfiere bilateralmente las figuritas, rechaza las demás liberando sus commits, crea el Exchange con origin `SUBASTA` e incrementa `exchangesAmount` en publisher y winner. Devuelve `204`. `403` si no sos el dueño
- **Fix: `exchangesAmount` se actualiza al cerrar una subasta**. Faltaba invocar a `incrementExchangesAmount()` en `closeExpiredAuction`, así que los trades vía subasta no contaban en las stats. Ahora se incrementa para publisher y winner tanto en el cierre por cron como en el accept de una oferta de forma manual
- **Fix: `closeExpiredAuction` persiste el Exchange con origin `SUBASTA`**. Para la entrega, cuando el cron cerraba una subasta con ganador, las figuritas se transferían pero la instancia de `Exchange` para guardar como histórico nunca se creaba. Por esto, las subastas cerradas no aparecían en "Mis Intercambios" ni podían recibir feedback. Resuelto vía `exchangeService.createFromAcceptedAuction(...)`
- **Fix: `Auction.validateOwner` ahora tira `ForbiddenException` (`403`)**. Antes tiraba `UnprocessableException` (`422`), inconsistente con el resto del proyecto (publicaciones, exchanges, propuestas ya devolvían `403` para "no sos el dueño"). Afecta a `PUT .../best`, `PUT .../reject` y el nuevo `PUT .../accept`
- **`AuctionOfferDto.ItemDetailDto` ahora incluye `cardDescription`**. La oferta solo devolvía `cardId`, `cardNumber` y `amount`. Como la pantalla de detalle necesita mostrar una breve descripción de las figuritas ofrecidas, se sumó ese campo poblándolo desde `it.getCard().getDescription()` en `AuctionMapper.mapOffer`