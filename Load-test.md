Cumple el RNF-7 del TP (*"la aplicación debe soportar un load test; se usará alguna tool como Vegeta, Wrk, etc."*). Lo abordamos con **dos enfoques complementarios** en `backend/load-test/`: **Locust** —el principal, con UI en vivo y evidencia commiteada, y el que destapó un race condition real (ver abajo)— y un **runner en Node/TypeScript** que modela journeys de usuario realistas (state machine con lecturas **y** escrituras) y resume métricas por endpoint. Ambos corren **aislados** sobre su propia base (`tacs_loadtest_db`), sin tocar la de la app.

## Por qué Locust

- Está entre las tools que los profes nombraron como válidas.
- Scripts en **Python** (el equipo ya maneja el lenguaje).
- **UI web en vivo** (`http://localhost:8089`) con RPS, percentiles y errores.
- Setup mínimo: `pip install locust`.

## Cómo correr Locust

**Pre-requisito**: tener el BE arriba. Podés usar el stack normal (`docker compose up -d --build`, en `:8080`) o —para dejarlo 100% aislado— el backend dedicado del profile de carga (`:8081`, ver *Runner Node y aislamiento* abajo). Ver [Correr el proyecto](Correr-el-proyecto).

```bash
cd backend
pip install locust   # Python 3.10+
```

**Interactivo (UI):**

```bash
locust -f load-test/locustfile.py --host http://localhost:8080
```

Abrir `http://localhost:8089` y configurar (ej.): `users = 20`, `spawn-rate = 2`, `run-time = 1m`.

**Headless (exporta CSV + HTML):**

```bash
locust -f load-test/locustfile.py --host http://localhost:8080 \
       --users 20 --spawn-rate 2 --run-time 1m --headless \
       --csv results --html results.html
```

## Qué simula

Cada usuario virtual **loguea** con uno de los 3 users seedeados (Pepe / Moni / Dardo, password `123456`) en `on_start`, guarda el `sessionId` y entra en un loop con pausa de 1–3 s entre acciones. El mix de tasks refleja el patrón real (GET >>> POST):

| Task | Peso | Endpoint |
|---|---|---|
| Listar publicaciones | 4 | `GET /api/publications?page=1` |
| Listar subastas | 3 | `GET /api/auctions?page=1` |
| Buscar cartas | 2 | `GET /api/cards/search?...` |
| GET del user propio | 1 | `GET /api/users/{id}` (ejercita el sliding TTL de la sesión) |

Si un login falla, ese usuario virtual queda inactivo (sus tasks pegarían `401`) pero **no aborta la corrida** — así un login lento no mata el test.

**Gate para CI**: un listener `@events.quitting` hace `exit != 0` si el **error rate > 1%** o el **p95 > 3 s**, para poder integrarlo a un workflow que decida pasar/fallar.

## Runner Node y aislamiento

Además de Locust, un **runner en Node/TypeScript** (`load-test/src/`) modela journeys completos de usuario con una state machine (lecturas **y** escrituras) e imprime un resumen de métricas por endpoint al terminar. Se corre turnkey, desde `backend/`:

```bash
docker compose --profile load-test up --build load-test
```

Ese profile levanta **solo la cadena de carga, aislada**: siembra una base propia `tacs_loadtest_db` (catálogo + 50 users de carga), un backend dedicado `backend-loadtest` en `:8081`, y el runner — **sin tocar `tacs_db`** ni levantar el frontend. `docker compose up` (sin profile) no dispara nada de esto. Para dejar también a Locust aislado, apuntalo a `:8081`.

El detalle completo (parámetros por env `LOAD_TEST_*`, mongo compartido vs dedicado, correr contra un BE externo) está en [`load-test/LOAD_TESTING.md`](https://github.com/Leo-de-Riv3r/tp1c2026/blob/master/backend/load-test/LOAD_TESTING.md).

## Resultados

Evidencia commiteada en [`backend/load-test/results-sample.html`](https://github.com/Leo-de-Riv3r/tp1c2026/blob/master/backend/load-test/results-sample.html): corrida headless de 1 min — **566 requests, 0 failures, p95 130 ms**.

> Los logins rondan ~150 ms: es esperable, BCrypt (cost 10) es CPU-bound a propósito (defensa anti fuerza bruta).

## Lo que encontró: un race condition real en el login

El valor del load test no fue el número, sino un **bug que destapó**. Con varios usuarios virtuales logueando en paralelo, el `AuthService.login()` hacía `setLastLogin(...)` + `save(user)` en cada login. Como el `User` tiene `@Version` (optimistic locking), **dos logins concurrentes del mismo usuario** chocaban en la versión, agotaban los 3 reintentos del `@Retryable` y devolvían `409 Conflict`.

El campo `lastLogin` no se usaba en ningún endpoint, así que el fix más limpio fue **eliminarlo** (de `User.java` y del `seed.js`). Detalle en [Entrega Final](Entrega-Final) y [Arquitectura → Concurrencia](Arquitectura#concurrencia-replica-set--optimistic-locking--retry).
