# Load test

Cumple el RNF-7 del TP (*"la aplicación debe soportar un load test; se usará alguna tool como Vegeta, Wrk, etc."*). Es un **primer approach** con **Locust**; vive en `backend/load-test/`.

## Por qué Locust

- Está entre las tools que los profes nombraron como válidas.
- Scripts en **Python** (el equipo ya maneja el lenguaje).
- **UI web en vivo** (`http://localhost:8089`) con RPS, percentiles y errores.
- Setup mínimo: `pip install locust`.

## Cómo correr

**Pre-requisito**: el stack del BE arriba en `localhost:8080` (idealmente con datos demo). Ver [Correr el proyecto](Correr-el-proyecto).

```bash
cd backend
docker compose --profile demo up -d --build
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

## Resultados

Evidencia commiteada en [`backend/load-test/results-sample.html`](https://github.com/Leo-de-Riv3r/tp1c2026/blob/master/backend/load-test/results-sample.html): corrida headless de 1 min — **566 requests, 0 failures, p95 130 ms**.

> Los logins rondan ~150 ms: es esperable, BCrypt (cost 10) es CPU-bound a propósito (defensa anti fuerza bruta).

## Lo que encontró: un race condition real en el login

El valor del load test no fue el número, sino un **bug que destapó**. Con varios usuarios virtuales logueando en paralelo, el `AuthService.login()` hacía `setLastLogin(...)` + `save(user)` en cada login. Como el `User` tiene `@Version` (optimistic locking), **dos logins concurrentes del mismo usuario** chocaban en la versión, agotaban los 3 reintentos del `@Retryable` y devolvían `409 Conflict`.

El campo `lastLogin` no se usaba en ningún endpoint, así que el fix más limpio fue **eliminarlo** (de `User.java` y del `seed.js`). Detalle en [Entrega 4](Entrega-4) y [Arquitectura → Concurrencia](Arquitectura#concurrencia-replica-set--optimistic-locking--retry).

## Próximos pasos

- Portar el escenario a **JMeter** (en paralelo, no como reemplazo).
- Sumar tasks de **escritura** (`POST /publications`, `POST /proposals`, ofertas de subasta).
