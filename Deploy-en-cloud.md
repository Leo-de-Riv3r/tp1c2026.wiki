La app corre sobre **tier free** de tres proveedores. Acá destacamos los temas en los que encontramos dificultades para resolver, para no repetirlos.

| Componente | Proveedor | URL |
|---|---|---|
| Frontend | Netlify | https://tacs-2026.netlify.app |
| Backend | Render (free) | https://tacs-backend-2026.onrender.com |
| Database | MongoDB Atlas (M0) | acceso interno desde el BE — no expuesto |

Se prueba desde el FE. El BE solo acepta tráfico desde ese origen vía CORS — pegarle directo desde otro origen devuelve `403`.

## Cold start de Render free

El BE se **duerme** tras 15 min sin tráfico; el primer request lo despierta y tarda **~30 s**. La pantalla de login (Netlify, estático) aparece rápido, pero el primer "Iniciar sesión" puede colgar 30 s la primera vez. Para una demo: pegarle a `https://tacs-backend-2026.onrender.com/actuator/health` un minuto antes de empezar.

## Atlas M0

**Connection string.** La que **da Atlas** por default (botón *Connect*) es:

```
mongodb+srv://tacs-db:{PASSWORD}@tacs-db-2026.4rl4y6j.mongodb.net/?appName=tacs-db-2026
```

⚠️ Con esa (sin base y con `?appName=...`) el driver de Spring Boot 4 hace el handshake contra el database interno `local` de Atlas y cae con *"Unauthorized"* aunque el user tenga `atlasAdmin`. La que **funciona** (y quedó en Render) agrega la base `tacs_db` y `retryWrites=true&w=majority`, así el driver infiere el `authSource` correcto:

```
mongodb+srv://tacs-db:{PASSWORD}@tacs-db-2026.4rl4y6j.mongodb.net/tacs_db?retryWrites=true&w=majority
```

(`{PASSWORD}` es un placeholder del password del user `tacs-db`: va **solo** en env vars / password manager, nunca en el repo.)

- **Network Access**: agregar `0.0.0.0/0` porque Render free **no tiene IP estática**. La auth user/password queda como única protección.
- El cluster ya corre como replica set (lo necesita el BE por `@Transactional`).

## Render (backend)

Configuración que hace falta sí o sí:

- **`management.health.mongodb.enabled=false`** — el `MongoHealthIndicator` de Actuator es **incompatible con Atlas M0** (ejecuta `hello` contra el db `local` → falla → `/actuator/health` da `503` → Render mata el container). La app igual conecta bien para queries reales; el health-check verifica disk + status sin tocar Mongo.
- **`server.port=${PORT:8080}`** — Render asigna el puerto vía la env `PORT`. Sin esto, el deploy falla con *"service did not bind to port"*.
- **Health Check Path** en Render: `/actuator/health` (no el default `/healthz`).
- **`FRONTEND_URI`** = el origen **exacto** del FE, sin path ni trailing slash (`https://tacs-2026.netlify.app`, no `.../login` ni `.../`).
- **`spring.mongodb.uri`** es el nombre de la property en Spring Boot 4 (no el legacy `spring.data.mongodb.uri`).

### Variables de entorno en Render

| Variable | Valor |
|---|---|
| `SPRING_MONGODB_URI` | `mongodb+srv://tacs-db:{PASSWORD}@tacs-db-2026.4rl4y6j.mongodb.net/tacs_db?retryWrites=true&w=majority` |
| `FRONTEND_URI` | `https://tacs-2026.netlify.app` |
| `FOOTBALLDATA_KEY` | key de [football-data.org](https://www.football-data.org) para el bonus de próximos partidos (opcional; sin ella el refresh es no-op) |
| `PORT` | lo setea Render automáticamente |

## Netlify (frontend)

- **`VITE_API_BASE_URL` es build-time.** Vite la "hornea" en el bundle al compilar, así que tiene que estar seteada en Netlify **antes** del primer deploy. Si la agregás después, el bundle ya generado tiene el fallback → hay que re-deployar manualmente.

## Seedear Atlas

El catálogo y los usuarios de prueba se cargan corriendo `seed.js` **contra el cluster M0**, apuntando `mongosh` a la connection string de Atlas en lugar de la local (mismo comando en cualquier shell):

```shell
mongosh "mongodb+srv://tacs-db:{PASSWORD}@tacs-db-2026.4rl4y6j.mongodb.net/tacs_db?retryWrites=true&w=majority" --file backend/seed/seed.js
```
