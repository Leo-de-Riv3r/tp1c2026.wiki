Visión general de la persistencia en MongoDB: qué colecciones existen y con qué criterio decidimos **embeber** un dato vs sacarlo a una **colección aparte**. El shape concreto de cada documento y sus reglas viven en la página del recurso correspondiente.

## Mapa de colecciones

### Dominio

| Colección | Entidad | Notas |
|---|---|---|
| `users` | `User` | Usuario registrado. Embebe `collection`, `missingCards`, `suggestions`, `notifications` y el `vectorProfile` (perfil vectorial para el matching de sugerencias). Ver [Users](Users). |
| `cards` | `Card` | Catálogo de figuritas, inmutable, cargado por seed. Ver [Cards](Cards). |
| `publications` | `TradePublication` | Publicaciones de intercambio. Ver [Publications](Publications). |
| `proposals` | `TradeProposal` | Propuestas sobre publicaciones. Ver [Proposals](Proposals). |
| `auctions` | `Auction` | Subastas; embebe las `offers`. Ver [Auctions](Auctions). |
| `exchanges` | `Exchange` | Histórico de intercambios concretados; embebe los `feedbacks`. Ver [Exchanges](Exchanges). |

### Soporte / infraestructura

| Colección | Entidad | Notas |
|---|---|---|
| `sessions` | `Session` | Sesiones server-side de auth (token opaco + TTL). Ver [Auth](Auth). |
| `settings` | `AppSettings` | Configuración de la app editable por admin. Ver [Admin](Admin). |
| `stats_snapshots` | `StatsSnapshot` | Snapshots diarios de actividad para las curvas del dashboard admin. Ver [Admin](Admin). |
| `global_notifications` | `GlobalNotification` | Notifications de broadcast (admin → todos los usuarios). Ver [Admin](Admin). |
| `scheduled_notifications` | `ScheduledNotification` | Cola durable de los avisos de "subasta por cerrar" (`AUCTION_ENDING_SOON`): el cron las entrega como `UserNotification` al vencer. Ver [Auctions](Auctions). |
| `upcoming_matches` | `UpcomingMatchesCache` | Cache **singleton** (id fijo `current`) de los próximos partidos del Mundial (bonus API-Football); el cron `UpcomingMatchesGenerator` la refresca a diario con `save()` sobre el mismo id (upsert atómico). Ver [Entrega Final](Entrega-Final). |

> **Notifications — modelo híbrido.** Las notifications **de un usuario** están embebidas en su documento (`User.notifications`, tope 20, FIFO). Las de **broadcast** y las **programadas** son colecciones aparte porque no pertenecen a un único usuario / aún no tienen destinatario resuelto. El detalle está en [Users](Users) y [Admin](Admin).

## Criterios: embeber vs colección aparte

A continuación detallamos los factores que pesamos en cada caso. El enfoque por defecto fue: *si un subdocumento no tiene identidad fuera de su padre, no le damos colección propia* (lo embebemos). Pero no lo aplicamos de forma mecánica.

**A favor de embeber:**
1. **No tiene identidad fuera de su padre** — nunca (o casi) se consulta sin saber a qué documento pertenece.
2. **Tamaño acotado** — hay un tope natural o impuesto, lejos del límite de 16 MB de Mongo (el catálogo acota `collection`+`missingCards`; `suggestions` capeado; `offers` por el cierre y el cap; `notifications` por el FIFO de 20).
3. **Se lee siempre junto al padre** — el caso de uso natural los trae juntos, y como no hay `JOIN`, separarlos costaría queries extra.

**A favor de colección aparte:**
- **Volumen no acotado** — crecería el documento sin tope.
- **Doble pertenencia** — involucra a más de un usuario y se consulta desde ambos lados.
- **Se consulta por filtros independientes del padre** — "subastas activas", "intercambios de los últimos N días", etc.

### `proposals` vs `offers`: donde nos tomamos una libertad

Las **ofertas de una subasta** y las **propuestas sobre una publicación** son conceptualmente parecidas: las dos son la respuesta de otro usuario a un "listado", y las dos tienen una vista "las mías" que cruza varios listados. Aun así, **embebimos las ofertas y NO las propuestas** — decisión deliberada, no automática:

- **`offers` embebidas**: la subasta tiene fecha de cierre y un cap de ofertas pendientes (`maxOffersPerAuction`), así que el volumen está **acotado**, y casi siempre se leen en el contexto de su subasta. La vista "mis ofertas" —que sí cruza subastas— la resolvimos con una **aggregation** (`MongoTemplate` + `$unwind`) y un `bidderId` snapshot, en vez de promoverlas a colección. Es decir: estiramos a propósito el criterio #1 (tienen una identidad propia *débil*) a cambio de no pagar una colección extra para algo acotado.
- **`proposals` como colección**: una publicación puede recibir muchas propuestas a lo largo del tiempo (**en principio, el volumen no era acotado** — el cap `maxPendingProposals` limita las *pendientes*, pero las ya resueltas se siguen acumulando y el límite podría no estar) y la **doble pertenencia** es de primera clase ("las que envié" / "las que recibí" son dos vistas centrales del FE). Esos dos factores pesaron más que la similitud con las ofertas, así que les dimos colección propia aunque "vivan" sobre una publicación.

El resto de los casos (por qué `notifications` de usuario sí van embebidas pero `global_notifications` no, etc.) están argumentados en cada página de recurso.

## Desnormalización controlada

Como no hay `JOIN`, duplicamos deliberadamente algunos datos para evitar lookups en los listados. Antes de adoptarlo analizamos el costo: repetir las properties seleccionadas (unos pocos strings cortos por documento) pesa **prácticamente nada** en la DB frente al beneficio de no joinear en cada lectura.

- **Snapshots de datos inmutables.** Cada documento que referencia una figurita (colección, faltantes, cards en una publicación/subasta/propuesta/oferta, cards de un intercambio) copia los campos del catálogo que necesita mostrar (`number`, `description`, `country`, `team`, `category`). Como durante el Mundial esos atributos no cambian, la copia es segura: no hay inconsistencia posible entre el snapshot y la fuente (`cards`).
- **Snapshots de usuario.** Publisher y bidders guardan un mínimo (`name`, `avatarId`) para renderizar listados sin ir a `users`. **No se snapshotea el `rating`**, que cambia con el tiempo: se lee del documento de usuario actual cuando hace falta.
- **Campos derivados precalculados.** `User.rating` y `User.exchangesAmount` se mantienen en el documento en vez de calcularse en lectura (evitan aggregations sobre `exchanges` en cada visita al perfil). El trade-off es acordarse de actualizarlos al sumar una operación que los afecte — ver la nota sobre [entidades ricas en Arquitectura](Arquitectura#modelo-de-dominio-entidades-ricas).

## IDs

- **`cards`** usa IDs legibles tipo `FWC1`, `ARG1`, `MEX7` (en vez de `ObjectId` autogenerado). Para una entidad acotada y referenciada por todas las demás, un ID legible facilita debug, queries manuales en `mongosh` y revisión de documentos. Detalle del catálogo en [Cards](Cards).
- El resto de las entidades dinámicas (`users`, `publications`, etc.) usan `ObjectId` autogenerado, que en Java se mapea a `String`.

