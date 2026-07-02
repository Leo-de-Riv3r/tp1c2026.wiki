# TACS 2026 C1 — Backend · Intercambio de Figuritas Mundial 2026

Backend (Spring Boot + MongoDB) de la plataforma de intercambio de figuritas del Mundial 2026. Los usuarios publican figuritas repetidas, registran las que les faltan, buscan coincidencias con otros usuarios, hacen propuestas de intercambio y participan en subastas. La plataforma suma sugerencias automáticas de intercambio, un sistema de reputación y un panel de administración con estadísticas de uso.

---

## Acceso al deploy

La app corre en cloud sobre **tier free** (Atlas M0 + Render free + Netlify free):

| Componente | URL |
|---|---|
| Frontend (Netlify) | https://tacs-2026.netlify.app |
| Backend (Render) | https://tacs-backend-2026.onrender.com |
| Database (Atlas M0) | acceso interno desde el BE — no expuesto |

Se prueba desde el FE. El BE solo acepta tráfico desde ese origen vía CORS. El BE de Render free se duerme tras 15 min sin tráfico y el primer request tarda ~30s en despertarlo — detalle y workaround en [Deploy en cloud](Deploy-en-cloud).

### Usuarios de prueba

Todos comparten password **`123456`**.

| Email | Rol | Estado inicial |
|---|---|---|
| `peperacing@gmail.com` | USER | Con colección |
| `moniargento@gmail.com` | USER | Con colección |
| `dfuseneco@outlook.com` | USER | Vacío — para probar empty states |
| `admin@mail.com` | ADMIN | Panel `/admin` |
| `johndoe@gmail.com` | USER | Password `Password1` |
| `janedoe@gmail.com` | USER | Password `Password1` |

---

## Índice de la Wiki

### Transversal
- **[Arquitectura](Arquitectura)** — stack, organización por capas, autenticación con sesiones, autorización, manejo de errores, concurrencia, configuración y testing.
- **[Modelo de datos](Modelo-de-datos)** — mapa de colecciones de Mongo y criterios de embedding vs referencia. El detalle de cada documento vive en la página de su recurso.
- **[Convenciones de la API](API-Convenciones)** — base path, wrappers de response, status codes, mapa excepción → status.
- **[User Stories](User-Stories)** — las 12 US del enunciado vistas desde el backend (endpoint + service + entidad de cada una).

### Recursos
Cada página combina **el contrato HTTP** (con qué endpoints se obtiene/muta) **y la persistencia** (cómo se guarda en Mongo):
- **[Auth](Auth)** — login/register/logout + colección `sessions`.
- **[Users](Users)** — perfil, colección, faltantes, sugerencias y notifications (embebidas en el user).
- **[Cards](Cards)** — catálogo y búsqueda.
- **[Publications](Publications)** — publicaciones de intercambio.
- **[Proposals](Proposals)** — propuestas sobre publicaciones.
- **[Auctions](Auctions)** — subastas y ofertas.
- **[Exchanges](Exchanges)** — histórico de intercambios + feedback.
- **[Admin](Admin)** — estadísticas, settings y broadcast (admin-only).

### Operación
- **[Correr el proyecto](Correr-el-proyecto)** — Docker (stack completo), Mongo nativo, seed, visualizar la base.
- **[Deploy en cloud](Deploy-en-cloud)** — Render + Atlas M0 + Netlify, gotchas y variables.
- **[Load test](Load-test)** — Locust: cómo correrlo, qué simula, resultados y el race condition que detectó.

### Proceso y entregas
- **[Uso de IA](Uso-de-IA)**
- **[Entrega Final](Entrega-Final)** — decisiones de BE y changelog de la entrega final.
