Las 12 user stories del enunciado, vistas **desde el backend**: qué endpoint(s), service y entidad implementan cada una. La vista de cara al usuario (rutas y componentes del FE) está en la [wiki del FE](https://github.com/salometredici/tacs-2026-c1-FE/wiki/User-Stories). Cada US se verificó además contra **producción**, con casos de prueba ejecutados por Playwright sobre la UI real — ver [Uso de IA](Uso-de-IA#verificación-de-las-user-stories).

| US | Descripción | Estado |
|----|-------------|--------|
| US1 | Publicar figurita para intercambio | ✅ |
| US2 | Registrar figuritas faltantes | ✅ |
| US3 | Buscar figuritas con filtros | ✅ |
| US4 | Sugerencias automáticas de intercambio | ✅ |
| US5 | Hacer una propuesta de intercambio | ✅ |
| US6 | Publicar figurita en subasta | ✅ |
| US7 | Ofertar por una subasta activa | ✅ |
| US8 | Ver estado de publicaciones, propuestas y subastas | ✅ |
| US9 | Aceptar o rechazar propuestas recibidas | ✅ |
| US10 | Calificar a otro usuario tras un intercambio | ✅ |
| US11 | Recibir alertas / notificaciones | ✅ |
| US12 | Panel de administrador con estadísticas | ✅ |

---

## US1 — Publicar figurita para intercambio

- **Endpoint**: `POST /api/publications` (compromete `quantity` unidades de la figurita).
- **Service / entidad**: `PublicationService` → `TradePublication` (`publications`).
- Ver [Publications](Publications).

## US2 — Registrar figuritas faltantes

- **Endpoint**: `POST` / `DELETE /api/users/{id}/missing-cards`.
- **Service / entidad**: `UserService` → `MissingCard` embebida en `User`.
- Ver [Users](Users).

## US3 — Buscar figuritas con filtros

- **Endpoint**: `GET /api/cards/search` (publicaciones + subastas activas que matchean los filtros, excluyendo las propias).
- **Service**: `CardService` (con `MongoTemplate` para los filtros).
- Ver [Cards](Cards).

## US4 — Sugerencias automáticas de intercambio

- **Endpoint**: `GET /api/users/{id}/suggestions` (precomputadas).
- **Cómo se generan**: el cron `SuggestionGenerator` + `ProfileService.updateSuggestionsForUsers` (matching por vector-similarity de perfiles); se guardan como `Suggestion` embebida en `User`.
- Ver [Users](Users).

## US5 — Hacer una propuesta de intercambio

- **Endpoint**: `POST /api/proposals` (ofrece N cards, pide M unidades).
- **Service / entidad**: `ProposalService` → `TradeProposal` (`proposals`).
- Ver [Proposals](Proposals).

## US6 — Publicar figurita en subasta

- **Endpoint**: `POST /api/auctions` (con `conditions`: `MIN_REPUTATION`, `MIN_CARD_COUNT`, etc.).
- **Service / entidad**: `AuctionService` → `Auction` (`auctions`).
- Ver [Auctions](Auctions).

## US7 — Ofertar por una subasta activa

- **Endpoint**: `POST /api/auctions/{id}/offers` (valida las `conditions`, compromete las cards).
- **Entidad**: `AuctionOffer` embebida en `Auction`.
- Ver [Auctions](Auctions).

## US8 — Ver estado de publicaciones, propuestas y subastas

- **Endpoints**: los listados con `?userId=` en `GET /api/publications`, `/api/proposals`, `/api/auctions` y `/api/exchanges` (gateados por `@RequiresOwnerOrAdmin`).
- Ver [Publications](Publications), [Proposals](Proposals), [Auctions](Auctions), [Exchanges](Exchanges).

## US9 — Aceptar o rechazar propuestas recibidas

- **Endpoint**: `PUT /api/proposals/{id}/accept` | `reject` | `cancel`. Aceptar transfiere las cards bilateralmente y crea el [Exchange](Exchanges).
- **Service**: `ProposalService` (transaccional + retry).
- Ver [Proposals](Proposals).

## US10 — Calificar a otro usuario tras un intercambio

- **Endpoint**: `POST /api/exchanges/{id}/feedback` (score 1–5). **Recalcula** el `User.rating` del calificado.
- **Entidad**: `Feedback` embebida en `Exchange`.
- Ver [Exchanges](Exchanges).

## US11 — Recibir alertas / notificaciones

- **Endpoints**: `GET /api/users/{id}/notifications` + `PUT .../read`.
- **Modelo híbrido**: notifications **personales** embebidas en `User` (`UserNotification`), **broadcast** en `global_notifications`, y **programadas** en `scheduled_notifications`. Se generan por event listeners (`@Async` + `AFTER_COMMIT`) y crons (`AuctionNotificationGenerator`).
- Ver [Users](Users) y [Admin](Admin).

## US12 — Panel de administrador con estadísticas

- **Endpoints**: `GET /api/admin/stats/*` (3 capas: live / timeseries con snapshots / top-N cacheados), `GET`/`PUT /api/admin/settings`, `POST /api/admin/broadcast`. Todos `@RequiresRole("ADMIN")`.
- **Persistencia de soporte**: `stats_snapshots`, `settings`, `global_notifications`.
- Ver [Admin](Admin).

---

> **Bonus (fuera del enunciado).** En la entrega final sumamos los **próximos partidos del Mundial** en el Home, vía integración con API-Football (`GET /api/matches/upcoming`). No es una de las 12 US; el detalle está en [Entrega Final](Entrega-Final).
