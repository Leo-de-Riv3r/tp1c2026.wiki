Endpoints administrativos: **dashboard de estadísticas**, **parametría** del sistema y **broadcast** de notificaciones. Todo bajo el namespace `/api/admin/*` y **todo `@RequiresRole("ADMIN")`** (un USER recibe `403`).

## Stats — `/api/admin/stats`

El dashboard se organiza en **3 capas según la naturaleza del dato**:

| Capa | Endpoint | Query | Devuelve | Cómo se calcula |
|---|---|---|---|---|
| **1 — live** | `GET /overview` | — | `OverviewDto` (`totalUsers`, `activeAuctions`, `activePublications`, `totalExchanges`) | Cuatro `count()` con índice, en vivo. |
| **2 — período** | `GET /auctions` · `/proposals` · `/exchanges` | `period=day\|week\|month` (def `week`) | `TimeseriesDto` (serie de puntos por día) | Snapshot diario + delta del día en curso (ver abajo). `period` inválido → `400`. |
| **3 — top-N** | `GET /most-wanted-cards` · `/top-exchanged-cards` | `days` (def 7) | `MostWantedCardEntry[]` / `TopExchangedCardEntry[]` | Aggregation en vivo, **cacheada 5 min**. |
| **3 — top-N** | `GET /top-auction-by-offers` | — | `TopAuctionByOffersEntry` | Subasta activa con más ofertas `PENDING`. **`204`** si no hay ninguna. Cacheada 5 min. |

> `most-wanted-cards` cuenta las cards marcadas como **faltantes** (`missingCards`) en los últimos `days` días — no búsquedas del buscador. El FE lo titula "Más buscadas en faltantes" para no confundir.

### Capa 2 — por qué snapshot + delta

Las series por período no se calculan agregando toda la historia en cada carga del dashboard. En su lugar:

- El cron **`StatsSnapshotGenerator`** corre a las **00:05** y persiste un `StatsSnapshot` con los counts del **día cerrado** (upsert por fecha → idempotente si corre dos veces). Hay un backfill on-startup para cubrir días faltantes.
- El endpoint combina los **N snapshots** del período + el **delta en vivo** del día en curso.

Solo guarda conteos de **creación** (`auctionsCreated`, `proposalsCreated`, `exchangesCompleted`), que son *snapshot-safe*: el `creationDate` no muta retroactivamente, así que una cancelación posterior no rompe el histórico.

## Settings — `/api/admin/settings`

Parametría global editable por el admin (los caps de [Proposals](Proposals) y [Auctions](Auctions)).

| Método | Path | Body | Devuelve | Notas |
|---|---|---|---|---|
| `GET` | `/` | — | `SettingsDto` (`maxPendingProposals`, `maxOffersPerAuction`) | Configuración actual. |
| `PUT` | `/` | `{ maxPendingProposals, maxOffersPerAuction }` | `SettingsDto` | **Full-replace**: el body debe traer ambos campos. Cada uno valida `≥ 1` y `≤ 100` (hard cap) → `400` fuera de rango. |

## Broadcast — `/api/admin/broadcast`

| Método | Path | Body | Devuelve | Notas |
|---|---|---|---|---|
| `POST` | `/` | `{ type, message, referenceId?, link?, validUntil? }` | `GlobalNotification` (201) | Envía un aviso a **todos los users** `role=USER`. `message` `@NotBlank`, máx 2000 chars. `type` típicamente `GLOBAL_ANNOUNCEMENT`. `validUntil` opcional (sin él, no caduca). |

## Persistencia

### `settings` (singleton)

Documento único (`_id: "app"`) con los caps. Si no existe, se usan los defaults.

```json
{
  "_id": "app",
  "maxPendingProposals": 50,
  "maxOffersPerAuction": 100
}
```

Defaults: `maxPendingProposals` 50, `maxOffersPerAuction` 100. Hard cap de ambos: 100 (los setters lo validan). El detalle de para qué sirve cada uno está en [Proposals](Proposals#tope-de-propuestas-pendientes-marketplace) y [Auctions](Auctions#tope-de-ofertas-pendientes).

### `stats_snapshots`

Un documento por día cerrado. TTL nativo de Mongo (`@Indexed(expireAfter = "30d")`) borra los > 30 días sin intervención.

```json
{
  "_id": "...",
  "date": "2026-06-14T00:00:00",
  "auctionsCreated": 12,
  "proposalsCreated": 31,
  "exchangesCompleted": 8
}
```

### `global_notifications`

La notification de broadcast se guarda **una sola vez** acá (stateless) y se distribuye **por referencia** a la cola de cada user: el `NotificationService` agrega un `UserNotification` tipo `globalRef` (solo el `globalId`) a cada usuario vía **`updateMulti` server-side** (sin loop en memoria). El **estado de lectura vive por usuario** en ese `UserNotification`, no acá (ver [Users](Users#usernotification-embebida)). Caduca sola vía `validUntil`.

```json
{
  "_id": "glob_001",
  "data": {
    "type": "GLOBAL_ANNOUNCEMENT",
    "message": "Mantenimiento programado el domingo",
    "referenceId": null,
    "link": null
  },
  "createdAt": "2026-06-19T12:00:00",
  "validUntil": "2026-06-22T00:00:00"
}
```

## Cache (Capa 3)

Los highlights de la Capa 3 son aggregations caras y *one-shot*. `CacheConfig` las cachea con **Caffeine** (`@Cacheable` sobre `ADMIN_STATS_CACHE`): TTL **5 min** por entrada (`expireAfterWrite`), tope de **100 entradas**. Así, si varios admins refrescan el dashboard dentro de la misma ventana, solo **una** query golpea Mongo por clave — cada endpoint de Capa 3 cachea por su parámetro (ej: `most-wanted:7`, `top-exchanged:7`, `top-auction-offers`). El TTL es por entrada — no hay invalidación masiva sincronizada. Es la única cache del BE (el catálogo **no** se cachea).
