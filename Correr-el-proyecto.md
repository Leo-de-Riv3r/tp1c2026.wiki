# Correr el proyecto de forma local

Cómo levantar el BE en local. La forma recomendada es **Docker** (stack completo, sin instalar nada). También están las instrucciones para correr **Mongo nativo** + el BE con Maven si preferís no usar Docker para la app.

> Para correr contra el cloud (Atlas/Render/Netlify), ver [Deploy en cloud](Deploy-en-cloud).

> **Sobre los shells.** Los comandos de **Docker** y **`mongosh`** son iguales en macOS, Linux y Windows. Donde el comando depende del shell —las variables de entorno y el wrapper de Maven— se muestran las dos variantes: **bash/zsh** (macOS/Linux) y **PowerShell** (Windows).

## Docker — stack completo (recomendado)

Apunta a una Mongo **local** (no Atlas), tiene seed propio y no comparte estado con el cloud. Útil para desarrollo y para los [load tests](Entrega-4).

**Requisito:** [Docker Desktop](https://www.docker.com/products/docker-desktop/) corriendo.

**Antes de levantar**, creá un archivo `backend/.env` con las variables de entorno — el compose las inyecta en los `${...}` del `docker-compose.yml`. Para el stack local:

```bash
SPRING_MONGODB_URI=mongodb://mongo:27017/tacs_db?directConnection=true
JWT_SECRET=una-clave-de-al-menos-32-caracteres-aca
JWT_EXPIRATION=31536000000
FRONTEND_URI=http://localhost
```

(`mongo` es el hostname del servicio Mongo en la red de Docker; el FE corre en `http://localhost`.) Detalle de cada variable en [Variables de entorno](#variables-de-entorno).

> ⚠️ **`backend/.env.example` está desactualizado**: trae `SPRING_DATA_MONGODB_URI` (nombre viejo, pre-E4) en vez de `SPRING_MONGODB_URI`. Si lo copiás tal cual, el compose sustituye `${SPRING_MONGODB_URI}` por vacío y el BE arranca sin URI de Mongo. Usá los nombres de arriba hasta que se corrija el example.

Después, desde `backend/`:

```bash
docker compose up -d --build
```

Levanta 5 servicios en orden:

1. **mongo** — `mongod --replSet rs0 --bind_ip_all`, espera healthcheck (`mongosh ping`).
2. **mongo-init** — corre `rs.initiate(...)` una vez y espera a que el nodo sea primary. Termina.
3. **mongo-seed** — corre `seed/seed.js` (catálogo + usuarios de prueba). Termina.
4. **backend** — espera a que el seed termine OK.
5. **frontend** — pullea la imagen publicada en GHCR (no hace falta clonar el FE).

| Servicio | URL |
|---|---|
| Frontend | http://localhost (puerto 80) |
| Backend | http://localhost:8080 |
| MongoDB | localhost:27018 |
| Health | http://localhost:8080/actuator/health |

```bash
docker compose down       # apagar
docker compose down -v     # apagar + borrar la base (resetea el volumen)
```

Para resetear y re-seedear desde cero: `docker compose down -v && docker compose up -d --build`.

### Modo demo (actividad preseedeada)

Para un dashboard admin con curvas, perfiles poblados y todos los flows testeables sin crear datos a mano:

```bash
docker compose --profile demo up -d --build
```

El profile `demo` agrega el servicio `mongo-seed-full` que corre `seed/seed_full.js` **después** del seed base: publicaciones, subastas, propuestas y ofertas en todos sus estados, exchanges con feedbacks, snapshots diarios para las curvas del admin, y missing cards repartidas para el ranking de "más buscadas". El admin **no** participa de intercambios (solo visualiza); los flows usan a Pepe / Moni / Dardo.

### Sobre el build del BE (`Dockerfile`)

- **Multi-stage**: build con `maven:3.9.6-eclipse-temurin-21`, runtime con `eclipse-temurin:21-jre-alpine` (**Java 21** en ambas etapas — el runtime se fijó a 21 como arreglo).
- **`-DskipTests` (solo en el build de la imagen) es intencional**: los tests usan Testcontainers, que necesita un Docker daemon, y este build de imagen no tiene Docker-in-Docker para levantarlo. Para correr los tests, ver [Correr los tests](#correr-los-tests). Además, corren en CI en cada PR a master (`.github/workflows/backend-tests.yml`).
- **`HEALTHCHECK`** contra `/actuator/health` con `curl` (instalado vía `apk add curl`, no viene en alpine). `--start-period=40s` para darle margen al arranque de Spring.
- Corre como usuario **no-root** (`spring`) y con `JAVA_TOOL_OPTIONS=-Dfile.encoding=UTF-8` (tildes y caracteres especiales).

## Mongo nativo (sin Docker)

Si preferís correr la app con Maven y solo Mongo aparte. El BE **requiere replica set** (por `@Transactional`), así que hay que arrancar `mongod` con `--replSet` aunque sea de un solo nodo.

**1. Arrancar `mongod` como replica set de 1 nodo:**

```bash
# macOS / Linux (bash/zsh) — ajustá --dbpath a una carpeta vacía
mongod --replSet rs0 --port 27018 --dbpath /tmp/tacs-db
```

```powershell
# Windows (PowerShell)
mongod --replSet rs0 --port 27018 --dbpath C:\data\tacs-db
```

**2. Inicializar el replica set (una sola vez)** — `mongosh` es el mismo binario en bash, PowerShell y cmd, así que el comando es idéntico en cualquier shell:

```shell
mongosh --port 27018 --eval "rs.initiate()"
```

**3. Seedear** (ver [abajo](#seed)) — idem, mismo comando en cualquier shell:

```shell
mongosh "mongodb://localhost:27018/tacs_db?directConnection=true" --file backend/seed/seed.js
```

**4. Levantar el BE con Maven**, seteando las variables de entorno:

```bash
# macOS / Linux (bash/zsh) — desde backend/
export SPRING_MONGODB_URI="mongodb://localhost:27018/tacs_db?directConnection=true"
export JWT_SECRET="una-clave-de-al-menos-32-caracteres-aca"
export FRONTEND_URI="http://localhost:5173"
./mvnw spring-boot:run
```

```powershell
# Windows (PowerShell) — desde backend\
$env:SPRING_MONGODB_URI = "mongodb://localhost:27018/tacs_db?directConnection=true"
$env:JWT_SECRET = "una-clave-de-al-menos-32-caracteres-aca"
$env:FRONTEND_URI = "http://localhost:5173"
.\mvnw.cmd spring-boot:run
```

### Variables de entorno

Para **Docker** van en `backend/.env` (el compose las sustituye); para el **modo nativo** se exportan en el shell (como en el paso 4). En Docker la URI apunta al host `mongo`; en nativo, a `localhost:27018`.

| Variable | Req. | Ejemplo | Descripción |
|---|---|---|---|
| `SPRING_MONGODB_URI` | ✅ | `mongodb://localhost:27018/tacs_db?directConnection=true` | URI de Mongo. El `?directConnection=true` es para conectar a un nodo de replica set. (En Docker: `mongodb://mongo:27017/tacs_db?directConnection=true`.) |
| `JWT_SECRET` | ✅ | `una-clave-de-al-menos-32-caracteres` | Mínimo 32 chars. Legacy, pero obligatorio al arranque (ver [Auth](Auth)). |
| `FRONTEND_URI` | ✅ | `http://localhost:5173` | Origen(es) CORS permitidos, separados por coma. Exacto, sin trailing slash. |
| `SESSION_TTL` | ❌ | `3600000` (default, 1 h) | Vida de la sesión en ms (sliding). |
| `JWT_EXPIRATION` | ❌ | `31536000000` (default) | Legacy. |
| `PORT` | ❌ | `8080` (default) | Puerto del server (lo usa Render). |

## Seed

- **`seed/seed.js`** — catálogo de figuritas + usuarios de prueba (Pepe, Moni, Dardo, admin). Idempotente. Incluye el backfill de `version = 0` para optimistic locking.
- **`seed/seed_full.js`** — actividad de demo encima del base (publicaciones, subastas, propuestas, exchanges, snapshots). Solo si querés el modo demo.

Se corren con `mongosh "<uri>" --file <archivo>`. En Docker los ejecutan los servicios `mongo-seed` / `mongo-seed-full`.

## Correr los tests

La suite de integración corre localmente con `./mvnw test` (en Windows, `mvnw.cmd test`). `TestcontainersMongoConfig` resuelve la base así:

- **Sin `TEST_MONGODB_URI`** (default): levanta su propio Mongo con **Testcontainers** (`mongo:7.0`). Requiere un Docker daemon accesible desde la JVM de Maven. Es lo que usa el CI.
- **Con `TEST_MONGODB_URI` seteada**: usa ese **Mongo externo** (replica set) y no levanta Testcontainers — útil si Docker no es accesible o para reusar el Mongo del compose. ⚠️ Apuntar a una **base dedicada** (ej. `mongodb://localhost:27019/tacs_test_db?directConnection=true`): los tests **dropean colecciones**, no usar la base de la app.

## Visualizar la base

- **`mongosh`** (CLI): `mongosh "mongodb://localhost:27018/tacs_db?directConnection=true"`. Después, queries normales: `db.users.findOne({email:"peperacing@gmail.com"})`, `db.cards.countDocuments()`, etc.
- **MongoDB Compass** (GUI): conectar con la misma URI. Útil para inspeccionar documentos, índices y las colecciones embebidas (`users.collection`, `auctions.offers`, etc.).
