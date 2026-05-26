# API Endpoints — Status tag Entrega_3

Esta página detalla el estado de los controllers al momento de la Entrega 3 (tag `Entrega_3`)

**Base path**: `/api` (aplicado globalmente vía `WebConfig.configurePathMatch` a todos los `@RestController`)
Todos los endpoints requieren `Authorization: Bearer <token>`, salvo los de `/auth`

## Convenciones de response

A partir de Entrega 3 los endpoints siguen un contrato unificado:

- **`ApiResponse<T>`** (record) — wrapping de responses para POST/PUT que crean o mutan recursos: `{ timestamp, message, data }`. Cuando no hay data, `data: null` (ej: cancelaciones, marcar leídas, etc.)
- **`ApiError`** (record) — todos los errores del `GlobalExceptionAdvice` devuelven este shape: `{ status, error, message, timestamp }`. Antes había un mix entre `Map<String, String>` para validaciones y `ApiError` para el resto — ya está unificado
- **`PaginationDtoOutput<T>`** — wrapper de respuestas paginadas: `{ data: T[], currentPage, totalPages }`. `currentPage` viene 1-indexed
- **GET** que devuelve un único recurso o lista chica → DTO directo (sin wrap)
- **DELETE/PATCH** simples → `204 No Content` (sin body)

### Autenticación y autorización

- `@RequestAttribute("userId")` se inyecta vía `RoleInterceptor` desde el JWT. Disponible en cada controller que lo necesita
- `@RequiresRole("ADMIN")` aplicado en endpoints solo accesibles para admin. Otros usuarios → `403 Forbidden`

## Status codes esperados

- `2xx` — Operación exitosa (`200`, `201`, `204` según corresponda)
- `400` — Bad Request → Validación fallida en body o query (`quantity` inválido, campo faltante, etc.)
- `401` — Token inválido o faltante
- `403` — Forbidden → Autenticado pero sin permiso (cancelar subasta ajena, consultar exchanges de otro user, etc.)
- `404` — Not Found → Recurso inexistente
- `409` — Conflict → Recurso existe pero en estado que no permite la operación (cancelar publicación ya `FINALIZED`, aceptar propuesta ya rechazada, etc.)
- `422` — Unprocessable Entity → Request bien armado pero rompe regla de dominio (publicar más unidades de las que tenés disponibles)

---

## Auth — `/api/auth`

| Método | Path | Body | Devuelve | Notas |
|---|---|---|---|---|
| `POST` | `/login` | `{ email, password }` | `LoginResponseDto` con `{ token, user }` | Único endpoint de login. Detecta admin vs user según `role` del User en Mongo y emite JWT con claim `role: "USER" \| "ADMIN"`. El shape del response es idéntico en ambos casos |
| `POST` | `/register` | `{ name, email, password, avatarId }` | `UserDto` (201) | Crea user + hashea password |
| `POST` | `/logout` | — | `200` | No-op del lado del server (JWT stateless) |

> **Cambio vs E2**: `/admin/login` fue eliminado. Ahora el login es único — el FE decodifica el claim `role` del JWT para decidir si redirige a `/admin`

---

## Users — `/api/users`

| Método | Path | Body / Query | Devuelve | Notas |
|---|---|---|---|---|
| `GET` | `/` | — | `UserDto[]` | `@RequiresRole("ADMIN")` — listado completo de users, pensado para admin view |
| `GET` | `/{id}` | — | `UserDto` | 404 si no existe |
| `GET` | `/{id}/collection` | — | `CollectionCard[]` | Cards en colección con `quantity`, `compromisedCount`, `available` |
| `POST` | `/{id}/collection` | `{ cardId }` | `CollectionCard` | Si la figurita ya está en la colección, `quantity++`. Limpia la figurita de `missing-cards`. `201` si fue creación nueva, `200` si fue increment |
| `PATCH` | `/{id}/collection/{cardId}` | — | `204` | `quantity--`. Si quedaba en 1 → borra la entry. `409 InsufficientCardException` si `available < 1` (por ejemplo, comprometida en una publicación) |
| `GET` | `/{id}/missing-cards` | — | `MissingCard[]` | Lista de faltantes del user |
| `POST` | `/{id}/missing-cards` | `{ cardId }` | `MissingCard` (201) | `409 ConflictException` si la figurita ya está en la colección. Idempotente: agregar dos veces el mismo cardId no duplica |
| `DELETE` | `/{id}/missing-cards/{cardId}` | — | `204` | Saca de missing-cards (no agrega a collection, eso lo hace el POST /collection) |
| `GET` | `/{id}/suggestions` | — | `SuggestionResult[]` | Sugerencias precomputadas por el cron `SuggestionGenerator`. Cada item apunta a una publicación o subasta activa de otro user cuya figurita matchea las missing del solicitante |
| `GET` | `/{userId}/notifications` | — | `NotificationDto[]` | Notificaciones del user actual. `@RequestAttribute("userId")` debe coincidir con el path `userId` |
| `PUT` | `/{userId}/notifications/read` | — | `204` | Marca todas las notifications del user como leídas |

---

## Cards — `/api/cards`

| Método | Path | Query params | Devuelve | Notas |
|---|---|---|---|---|
| `GET` | `/catalog` | — | `Card[]` | Catálogo completo (500 figuritas del seed) |
| `GET` | `/catalog/{id}` | — | `Card` | 404 si no existe |
| `GET` | `/search` | `number, description, country, team, category, cardType, pubPage (def=1), pubPerPage (def=10), aucPage (def=1), aucPerPage (def=10)` | `SearchCardsResponseDto` con `{ publications: PaginationDtoOutput, auctions: PaginationDtoOutput }` | Combina publicaciones activas + subastas activas que matchean los filtros, en listas paginadas independientes. Usado por la página de búsqueda del FE |

---

## Publications — `/api/publications`

Publicación de intercambio: el user ofrece N unidades de **una** figurita; cualquier otro user puede proponer un trade al encontrarla en la búsqueda.
**Lifecycle**: `ACTIVE → FINALIZED` (cuando `remainingCount=0` por aceptar propuestas) o `ACTIVE → CANCELLED` (cancela el publisher manualmente).

| Método | Path | Body / Query | Devuelve | Notas |
|---|---|---|---|---|
| `POST` | `/` | `{ cardId, quantity }` | `ApiResponse<TradePublicationDto>` (201) | Compromete `quantity` unidades de la figurita (`compromisedCount += quantity`). Falla si no tiene la figurita o si `available < quantity`. Validaciones: `cardId` no blank, `quantity ≥ 1` |
| `GET` | `/` | `userId, name, country, team, category, page (def=1), per_page (def=10)` | `PaginationDtoOutput<TradePublicationDto>` | Si pasás `userId` → publicaciones de ese user (todos los estados). Si no → publicaciones activas con filtros |
| `GET` | `/{publicationId}` | — | `TradePublicationDto` | 404 si no existe |
| `DELETE` | `/{publicationId}` | — | `ApiResponse<Void>` | Cancela la publicación. Libera `compromisedCount` por `remainingCount` (lo no intercambiado). Cancela en cascada todas las propuestas pendientes y libera los commits de los proponentes. `403` si no sos el dueño, `409` si la publicación no está ACTIVE |

---

## Proposals — `/api/proposals`

Propuesta sobre una publicación: el bidder ofrece N figuritas (`cardIds[]`) pidiendo M unidades (`requestedCount`) de la figurita publicada.
**Lifecycle**: `PENDING → ACCEPTED/REJECTED/CANCELLED`. La aceptación dispara un Exchange.

| Método | Path | Body / Query | Devuelve | Notas |
|---|---|---|---|---|
| `POST` | `/` | `{ publicationId, cardIds[], requestedCount }` | `ApiResponse<TradeProposalDto>` (201) | Compromete una unidad de cada cardId (con repetidos cuenta cada aparición). Falla si: la publicación no está activa, `requestedCount > remainingCount`, cupos llenos (ver [Cupo de propuestas](#cupo-de-propuestas-post-proposals)), propones sobre tu propia publicación, no tenés alguna card, available < 1 para alguna. Validaciones: `publicationId` no blank, `cardIds` no empty, `requestedCount ≥ 1` |
| `GET` | `/` | `userId, role=proposer\|publisher\|receiver, status, publicationId` | `TradeProposalDto[]` | Por defecto `role=proposer` (las que enviaste). Filtros opcionales |
| `GET` | `/{proposalId}` | — | `TradeProposalDto` | 404 si no existe |
| `PUT` | `/{proposalId}/accept` | — | `ApiResponse<String>` con `exchangeId` en `data` | Solo el publisher de la publicación. Decrementa `publication.remainingCount -= requestedCount`. Transfiere las figuritas bilateralmente (publisher cede `requested` de la figurita publicada y recibe las offered cards). Incrementa `exchangesAmount` para ambos. Crea Exchange histórico con origin `PROPUESTA`. Si `remainingCount=0` ⇒ publi pasa a `FINALIZED` y las pendientes se cancelan en cascada |
| `PUT` | `/{proposalId}/reject` | — | `ApiResponse<Void>` | Solo el publisher. Libera el `compromisedCount` del proponente |
| `PUT` | `/{proposalId}/cancel` | — | `ApiResponse<Void>` | Solo el proponente. Libera su `compromisedCount` |

---

## Auctions — `/api/auctions`

Subasta de una figurita: el publisher pone una figurita a subastar, otros users ofertan sus figuritas.
**Lifecycle**: `ACTIVE → AWARDED/CANCELLED`. Al cerrar (job `closeExpiredAuction` o accept manual) se adjudica al mejor postor y se crea un Exchange con origin `SUBASTA`.

| Método | Path | Body / Query | Devuelve | Notas |
|---|---|---|---|---|
| `POST` | `/` | `{ cardId, auctionDurationHours, conditions[] }` | `ApiResponse<AuctionDto>` (201) | Compromete 1 unidad de la figurita. `conditions` admite `MIN_REPUTATION`, `MIN_EXCHANGES`, `MIN_CARD_COUNT`, `MIN_CATEGORY` |
| `GET` | `/` | `userId, name, country, team, category, cardType, page (def=1), per_page (def=10)` | `PaginationDtoOutput<AuctionDto>` | Si pasás `userId` → todas las subastas de ese user (cualquier estado). Si no → subastas activas con filtros |
| `GET` | `/offers` | `userId` (opt) | `UserBidDto[]` | Ofertas hechas por un user. Si no pasás `userId` usa el del token. Shape plano para la vista "Mis Ofertas" |
| `GET` | `/{auctionId}` | — | `AuctionDto` | Detalle de una subasta |
| `POST` | `/{auctionId}/offers` | `{ items: [{ cardId, amount }] }` | `ApiResponse<AuctionOfferDto>` (201) | El bidder oferta. Falla si es su propia subasta, si vence, o si no cumple las `conditions`. Compromete las cards por `amount` |
| `POST` | `/{auctionId}/interested` | — | `ApiResponse<Void>` | Marca al user como interesado en la subasta. Lo usa el cron de notifications: cuando la subasta está por cerrar (próximas 2hs) se notifica a los interesados |
| `DELETE` | `/{auctionId}` | — | `ApiResponse<Void>` | Solo el publisher. Cancela la subasta. Libera el compromiso del publisher y de todos los bidders pendientes |
| `DELETE` | `/{auctionId}/offers/{offerId}` | — | `ApiResponse<Void>` | El bidder cancela su oferta. Libera su commit. Falla si la subasta ya está cerrada |
| `PUT` | `/{auctionId}/offers/{offerId}/best` | — | `ApiResponse<Void>` | El publisher marca una oferta como su preferida (`bestOffer`). **No cierra la subasta** — el cierre lo dispara el job o el accept manual |
| `PUT` | `/{auctionId}/offers/{offerId}/reject` | — | `ApiResponse<Void>` | El publisher rechaza una oferta. Libera el commit del bidder |
| `PUT` | `/{auctionId}/offers/{offerId}/accept` | — | `ApiResponse<Void>` | **Accept manual**: el publisher elige ganadora y cierra la subasta sin esperar al cron. Comparte el flow del cron (`awardAuctionTo`): acepta la oferta, transfiere bilateralmente, rechaza las demás, crea Exchange con origin `SUBASTA`, incrementa `exchangesAmount` en publisher y winner |

**Cuando `closeExpiredAuction` corre** (job programado al vencer `closeDate`):
- Si hay `bestOffer`: la acepta, transfiere las figuritas, rechaza las demás, crea Exchange con origin `SUBASTA`, incrementa `exchangesAmount` en publisher y winner.
- Si no hay ofertas: cancela la subasta y libera el commit del publisher.

---

## Exchanges — `/api/exchanges`

Histórico inmutable de un intercambio concretado. Se crea automáticamente al aceptar una propuesta o al cerrar una subasta (cron o accept manual). Fuente de verdad para feedback y estadísticas.
No hay endpoint POST: el Exchange siempre se crea por origen.

| Método | Path | Body / Query | Devuelve | Notas |
|---|---|---|---|---|
| `GET` | `/` | `userId (opt), page (def=1), per_page (def=10)` | `PaginationDtoOutput<ExchangeDto>` | Si pasás `userId` distinto al del token → `403`. Si no, usa el del token |
| `GET` | `/{exchangeId}` | — | `ExchangeDto` | `403` si no participaste en ese exchange. `404` si no existe |
| `POST` | `/{exchangeId}/feedback` | `{ score: 1-5, comment? }` | `ApiResponse<Void>` (201) | Solo para participantes. `403` si no lo son. `409` si ya dejaste feedback en este exchange (un slot por user). `400` si `score` está fuera de `[1, 5]`. Al guardarse, **recalcula `User.rating`** del receptor como promedio de todos los scores recibidos |

**Convención**: `userA` siempre es el publisher (el que cedió la figurita de la publicación o subasta), `userB` es el otro lado (proposer en propuestas, winner en subastas). El feedback se guarda en `feedbackFromA` o `feedbackFromB` según quién lo deje.

---

## Statistics — `/api/statistics`

Endpoints destinados al panel admin.

| Método | Path | Query params | Devuelve | Notas |
|---|---|---|---|---|
| `GET` | `/most-wanted-cards` | `days (def=7)` | `MostWantedCardEntry[]` | `@RequiresRole("ADMIN")` — Cartas más marcadas como missing en los últimos `days` días |

---

## Exception → Status code (GlobalExceptionAdvice)

Todas las excepciones devuelven un body `ApiError` con shape `{ status, error, message, timestamp }`.

| Excepción | Status | Notas |
|---|---|---|
| `NotFoundException` | 404 | Base para "recurso no existe" |
| `UserNotFoundException` | 404 | Extiende `NotFoundException` |
| `MissingCardException` | 404 | Cuando no tenés la card requerida |
| `OfferNotFoundException` | 404 | |
| `BadInputException` | 400 | Input mal formado |
| `ProposalNotInPublicationException` | 400 | Extiende `BadInputException` |
| `MethodArgumentNotValidException` | 400 | Spring built-in: fallos de `@Valid` en DTOs |
| `ForbiddenException` | 403 | Sin permiso para la operación (cancelar lo ajeno, etc.) |
| `ConflictException` | 409 | Estado del recurso no permite la operación |
| `NoAvailableSlotsException` | 409 | Extiende `ConflictException`. Ver [Cupo de propuestas](#cupo-de-propuestas-post-proposals) |
| `AuctionClosedException` | 409 | Operación sobre subasta ya cerrada |
| `InsufficientCardException` | 409 | No hay stock (la card está comprometida o no tenés copias suficientes) |
| `OfferAlreadyProcessedException` | 409 | Aceptar/rechazar oferta ya finalizada |
| `OfferAlreadyRejectedException` | 409 | |
| `OptimisticLockingFailureException` | 409 | Spring built-in: conflicto de versioning en Mongo |
| `UnprocessableException` | 422 | Regla de dominio rota |
| `Exception` (catch-all) | 500 | Error inesperado |

---

## Pendientes / consideraciones

### Cupo de propuestas (`POST /proposals`) — WIP

**Estado**: 🟡 conocido, pendiente de resolución en una próxima vuelta.

**Comportamiento actual** ([ProposalService.java:77-84](tp1c2026/backend/src/main/java/com/tacs/tp1c2026/services/ProposalService.java#L77-L84)):
```java
int pendingRequested = proposalRepository
    .findByPublicationIdAndStatus(publication.getId(), TradeProposalStatus.PENDING)
    .stream().mapToInt(TradeProposal::getRequestedCount).sum();
if (pendingRequested >= publication.getRemainingCount()) {
    throw new NoAvailableSlotsException("Ya no hay cupos para nuevas propuestas");
}
```

**Por qué hay que tocarlo**: la regla bloquea nuevas propuestas cuando la suma de `requestedCount` de las pendientes iguala o supera el `remainingCount` de la publicación. Esto rompe el caso típico de publicaciones chicas: si publicás 1 figurita, solo podés tener 1 propuesta pending hasta aceptarla o rechazarla, lo que mata la idea de "elegir entre varias ofertas".

**Origen del check**: la intención inicial era embeber las propuestas dentro de la publicación (y ahí tenía sentido limitar cuántas caben para que el documento no creciese indefinidamente). El embedding se descartó pero el check quedó por arrastre.

**Plan — elegir una de las dos opciones**:

- **Opción A — Sacar el check directamente.**
  El control para que no se acepten más propuestas de las que la publicación puede cumplir ya existe en otro lado: cuando una propuesta se acepta y `remainingCount` queda en 0, `acceptProposal` cancela en cascada las pendientes. Este chequeo de cupos termina duplicando esa misma protección. Es la opción más simple y elimina código.

- **Opción B — Limitar a un múltiplo de `remaining`** (ej: `pendingRequested <= remaining * N` con `N=2` o `N=3`).
  Sigue permitiendo competencia entre varios usuarios sobre la misma publicación, pero evita que se acumule un número arbitrario de pending. Más restrictiva que A pero protege contra ruido.

Pendiente decidir cuál tomar y aplicar (con tests de regresión en `ProposalTests`).

### Cobertura de tests

La suite del BE creció considerablemente respecto de la Entrega 2. Snapshot al tag actual: **107 casos `@Test` en 14 clases** (sube desde ~36 de Entrega 2). Un `IntegrationTestBase` centraliza el setup (registrar usuarios, loguear, inicializar el catálogo, helpers de publish/propose/accept) para evitar duplicación entre suites.

**Clases y casos:**

| Suite | Tests | Foco |
|---|---|---|
| `ProposalTests` | 21 | Crear, accept/reject/cancel, cupos, validaciones |
| `PublicationTests` | 16 | Crear, listar con filtros, cancel, transferencia bilateral |
| `UsersTests` | 15 | Collection, missing-cards, suggestions |
| `ExchangeTests` | 14 | Histórico, feedback, recálculo de rating |
| `AuctionTests` | 12 | Ofertar, accept manual, cierre por cron, condiciones |
| `SuggestionTests` | 6 | Generación por cron, matching missing-cards |
| `CardsTests` | 5 | Catálogo, búsqueda con filtros |
| `AuthMongoTests` | 4 | Login user/admin, JWT claim `role`, 401 |
| `NotificationTests` | 4 | Notifications generadas por el cron + endpoints `/users/{}/notifications` |
| `UserFlowsTests` | 3 | Flujos end-to-end |
| `UsersMongoTests` | 3 | Register, role default `USER` |
| `ConcurrencyTests` | 2 | Race conditions en placeBid y acceptProposal simultáneos |
| `ValidationErrorShapeTests` | 1 | Shape `ApiError` en errores de validación |
| `Tp1c2026ApplicationTests` | 1 | Spring context loads |

**Pendientes de cobertura**:
- Endpoints del nuevo `/statistics` (no hay `StatisticsTests` todavía).
- Algunos casos borde de validación de input.

---

## Changelog — Entrega_2 → Entrega_3

Cambios principales respecto del tag anterior

### Estructura de responses

- **`ApiResponse<T>` unificado** en POST/PUT que crean o mutan recursos (`{ timestamp, message, data }`). Antes algunos endpoints devolvían `Map.of(...)` ad-hoc. _(Devolución E2)_
- **`ApiError` unificado** para todas las excepciones (`{ status, error, message, timestamp }`). Antes `MethodArgumentNotValidException` devolvía `Map<String,String>` mientras que el resto usaba `ApiError` — ya está unificado. _(Devolución E2)_
- **Transaccionalidad y concurrencia**: replica set en Mongo + `@Transactional` en los 17 services + optimistic locking con `@Version` + `spring-retry` (`@Retryable` con backoff) en las 15 operaciones críticas. `OptimisticLockingFailureException` → 409 como red de seguridad final. _(Devolución E2)_

### Auth

- `POST /admin/login` **eliminado**. Ahora `POST /login` detecta admin vs user según el `role` del User en Mongo (no más matching de `ADMIN_EMAIL`/`ADMIN_PASSWORD` del config). El JWT lleva un claim `role: "USER" \| "ADMIN"` y el FE decodifica eso para decidir UI. _(Devolución)_
- `@RequiresRole("ADMIN")` aplicado en endpoints admin-only (`GET /users`, `GET /statistics/most-wanted-cards`). _(Devolución E2 — infrastructure de autorización lista)_

### Auctions

- Nuevo `PUT /auctions/{id}/offers/{offerId}/accept` — accept manual del publisher (cierra la subasta sin esperar al cron). Comparte el flow con `closeExpiredAuction` vía `awardAuctionTo`.
- Fix: `exchangesAmount` se incrementa al cerrar una subasta (tanto por cron como por accept manual).
- Fix: `closeExpiredAuction` ahora persiste el Exchange con origin `SUBASTA`. Antes las subastas cerradas no aparecían en "Mis Intercambios" ni podían recibir feedback.
- Fix: `Auction.validateOwner` ahora tira `ForbiddenException` (403) en lugar de `UnprocessableException` (422). Consistente con publicaciones, proposals y exchanges
- `AuctionOfferDto.ItemDetailDto` incluye `cardDescription` (antes solo `cardId`, `cardNumber`, `amount`).

### Users

- Nuevos `GET /users/{userId}/notifications` y `PUT /users/{userId}/notifications/read`. El cron `AuctionNotificationGenerator.checkEndingAuctions` genera notifications para los usuarios marcados como `/interested` en una subasta que cierra en las próximas 2hs. Hoy el FE aún no consume estos endpoints - WIP
- `GET /users` ahora requiere rol ADMIN. _(Devolución E2)_

### Statistics

- Nuevo controller `/api/statistics` con `GET /most-wanted-cards?days=N` (ADMIN-only). Pensado para US12. Es un primer endpoint; hay más métricas pendientes (total intercambios, top categorías, etc.)

### Exchanges

- `POST /exchanges/{id}/feedback` ahora **recalcula `User.rating`** del receptor como promedio de los scores recibidos. Antes el campo existía pero nunca se seteaba — el FE mostraba "Sin rating" / `0` en todos lados. _(Pendiente identificado al revisar la US 10 "Reputación")_

### Otros (idioma y limpieza)

- Renombres de DTOs/entidades para reducir el mix ES/EN: `PaginacionDto` → `PaginationDto`, `UsuarioBasicoDto` → `BasicUserDto`, `RepetidaDto` → `RepeatedDto`, `figuritasDeA/B` → `cardsFromA/B` en `Exchange`, sufijo `DTO` → `Dto`. Dead code removido (`MinimalCardCountDTO`, `OperacionesUsuarioDto`, carpeta `entities/dto/alert/output/` completa). Se mantienen en español los mensajes hacia el user y los enums `Category`/`CardType` (códigos internos no expuestos en UI). _(Devolución E2)_
