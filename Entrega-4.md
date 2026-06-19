Enviada el **2026-06-16** con el tag `Entrega_4` en los repos de BE y FE (más el bot de Telegram como bonus). El foco fue **cerrar los bloqueantes de la devolución de Entrega 3** antes que sumar features, más la deuda de infraestructura para correr en cloud.

## Correcciones de la devolución de Entrega 3

Pusimos el foco de Entrega 4 en la devolución de Entrega 3. Lo hecho, agrupado por tema —cada uno reúne varios de los puntos que marcó la devolución—; en *itálica* lo señalado, y después la corrección:

**Backend**
- **Autenticación y autorización** — *un usuario podía acceder a recursos de otro; el JWT vivía un año sin revocación; `jwt.secret` tenía un fallback hardcodeado; algunos errores de auth volvían sin body*. → `@RequiresOwnerOrAdmin` + `@ValidatesPathUser` en los 9 endpoints `/users/{id}/...` y la variante `QUERY` en los 5 search (con tests dedicados); `AuctionOffer.validateCreator` (500→403) y `addToCollection` respetan al dueño / el `@PathVariable id`; **sesiones server-side** (TTL sliding + logout que revoca); `JWT_SECRET` obligatorio validado al arranque; los filtros/interceptors devuelven `ApiError`. Ver [Auth](Auth) y [Arquitectura → Autorización](Arquitectura#autorización).
- **Concurrencia y transaccionalidad** — *race conditions; `Auction.cancel()` no liberaba el `compromisedCount`; `@Async` sin `@EnableAsync`; `setAuctionOfferAsBest` sin transacción; un NPE en `MinimalReputation.canOffer`*. → `Auction.cancel()` libera el compromiso; `@EnableAsync` + `@TransactionalEventListener(AFTER_COMMIT)`; `@Transactional` + `@Retryable` en `setAuctionOfferAsBest`; `@Version` en las entidades concurrentes (incl. `TradeProposal`); guard `rating != null`.
- **Robustez de hidratación** — *el `@PostConstruct` del `User` no reconstruía el profile al leer de Mongo; `/actuator/health` daba 500; `createOffer` recreaba el DTO con un `auctionId` inconsistente*. → rebuild del profile vía `UserAfterConvertCallback`; actuator configurado (con `MongoHealthIndicator` off por Atlas M0); `CreationAuctionOfferDto` lleva solo `items`.
- **Búsquedas traían lo propio** — *los search devolvían también las publicaciones/subastas del usuario que buscaba*. → filtro `excludeUserId` en los repositorios.
- **Infra y portabilidad** — *faltaba `HEALTHCHECK`; el `docker-compose` no era portable a ARM; los tests dependían de un Mongo en `localhost`*. → `HEALTHCHECK` contra `/actuator/health` (+ runtime Java 21, `curl`); `mongo:7.0` (manifest arm64); tests con Testcontainers. Ver [Correr el proyecto](Correr-el-proyecto#correr-los-tests).
- **Limpieza de código y contrato** — *demasiadas excepciones específicas; enums/estados en español; DTOs con `id` inconsistente; idioma mixto; faltaban `@TypeAlias` y Javadocs; dead code*. → 8 excepciones consolidadas por status, `ExchangeStatus.CONCRETADO` y la `UserNotFoundException` duplicada eliminadas; `id` uniformado en los DTOs; `@TypeAlias` en todas las entidades; idioma unificado (salvo los valores de los enums, a propósito — ver [Cards](Cards)); Javadocs en todos los endpoints; validación de reglas de subasta al crear; dead code borrado.

**Frontend** — las correcciones del FE de la devolución E3 se documentan en la **wiki del FE**.

**Decisiones comunicadas (no son bugs)**
- **Verbos en URLs** (`/accept`, `/reject`, `/cancel`) — *la devolución sugería un `PATCH {status}`*. → cada acción dispara un flujo distinto en el BE, así que se mantienen los verbos.
- **"Cupos" de propuestas → modelo marketplace** — *el profe marcó que "5 propuestas para 2 cupos" creaba las 5*. → es ahora comportamiento esperado: sobre-suscripción permitida, la escasez se resuelve al aceptar. Ver [Proposals](Proposals#tope-de-propuestas-pendientes-marketplace).
- **Warnings señalados como riesgo** — *`server.error.include-message=always` y el `-DskipTests` del `Dockerfile`*. → se mantienen, justificados: el primero solo afecta el fallback genérico de Spring (las excepciones del dominio ya pasan por un `ApiError` propio); el segundo porque los tests corren en CI con Testcontainers (no hay Docker-in-Docker en el build de la imagen).

## Novedades E3 → E4

Las decisiones grandes de esta entrega (el detalle y el porqué viven en cada página):

- **Autenticación con sesiones** server-side en Mongo (`sessions`, TTL sliding, revocable). → [Auth](Auth)
- **Dashboard de admin** (US-12): stats en 3 capas (live / timeseries con snapshots / top-N cacheados), parametría editable y broadcast. → [Admin](Admin)
- **Catálogo v2**: 991 figuritas reales del álbum (IDs `FWC1`/`ARG1`/…) reemplazando el catálogo inventado de 500. → [Cards](Cards)
- **Caps configurables por el admin**: `maxPendingProposals` y `maxOffersPerAuction`. → [Proposals](Proposals) · [Auctions](Auctions)
- **Cache** (Caffeine) para los highlights caros del dashboard. → [Arquitectura → Cache](Arquitectura#cache)
- **Notifications híbridas**: por-usuario embebidas (`User.notifications`), broadcast (`global_notifications`) y programadas (`scheduled_notifications`). → [Users](Users) · [Admin](Admin)
- **Deploy en cloud** (Atlas M0 + Render free + Netlify) y **load test** con Locust, que detectó una race condition real en el login (`setLastLogin` chocaba con `@Version`) — se resolvió eliminando `lastLogin`. → [Deploy en cloud](Deploy-en-cloud)

## Bugs conocidos (detectados post-entrega)

Encontrados después de la entrega —probando los flujos de subasta y documentando el código para esta wiki—. Los dejamos asentados con honestidad: el fix de cada uno se deploya en la versión web, mientras que el código del tag `Entrega_4` queda fiel a lo que entregamos.

- 🐛 **El cierre por vencimiento cancela subastas que deberían adjudicarse.** El cron `AuctionCloser` adjudica leyendo `Auction.bestOffer`, pero **se nos pasó sumar el algoritmo de mejor oferta** que debía setearla automáticamente, y el FE no llama a `PUT /best`. Por eso toda subasta que vence sin accept manual tiene `bestOffer == null` y el cron la **cancela** en vez de adjudicarla. La adjudicación funciona vía **accept manual**. → [Auctions → Cierre](Auctions)
- 🐛 **La alerta `AUCTION_ENDING_SOON` no le llega a nadie.** El desarrollo del lado del BE está implementado (`scheduled_notifications` + cron), pero **se nos pasó el cableado en el FE**: `interestedUsers` solo se puebla vía `POST /interested`, que el FE no llama. Esto causa que nunca haya destinatarios para el aviso de "subasta por cerrar". → [Auctions → Interés](Auctions)
- 🐛 **El cron de sugerencias borra las sugerencias cuando no hay grupos de perfil.** `ProfileService.updateSuggestionsForUsers()` (cron horario) arma los candidatos desde la colección de grupos de perfil; si está **vacía** —como en cloud, donde nada la inicializa— genera una lista vacía para cada usuario y, al recalcular completo, **borra las sugerencias existentes**. Lo encontramos documentando este flujo. El fix (guard `if (groups.isEmpty()) return;` + bootstrap de grupos al arranque) va a la versión web. → [Users → Suggestion](Users)

## Uso de IA

La declaración del uso de IA en el desarrollo (requerida por el TP) está en su propia página: [Uso de IA](Uso-de-IA).
