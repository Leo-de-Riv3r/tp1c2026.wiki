# Wiki Entrega 3 — Diseño y notas técnicas

> **Fecha:** 2026-05-26
>
> **Hecho:** US 1 a US 10 implementadas (US 10 cerrada en este ciclo: `User.rating` se recalcula con cada feedback). US 11 con flow básico vivo del lado BE (3 caminos de generación de notifications + endpoints REST `/users/{userId}/notifications`). US 12 con primera entrega (`/most-wanted-cards` + dashboard FE con counts reales). Las 5 correcciones BE de la devolución E2 cerradas + 13 de 17 puntos del FE cerrados. Suite BE en 107 passing
>
> **Pendiente:** integrar el `NotificationsContext` del FE contra los endpoints reales (hoy sigue consumiendo `getMockedNotifications`). Modelo unificado de `subscriptions` para US 11 ([propuesta detallada en la sección 3](#3-us-11--alertas--suscripciones)).

## Índice

1. [Uso de IA en el desarrollo](#1-uso-de-ia-en-el-desarrollo)
2. [Correcciones aplicadas tras la devolución de Entrega 2](#2-correcciones-aplicadas-tras-la-devolución-de-entrega-2)
3. [US 11 — Alertas + Suscripciones](#3-us-11--alertas--suscripciones)

---

## 1. Uso de IA en el desarrollo

### Contexto del equipo

Ningún integrante tenía experiencia previa significativa con bases de datos no relacionales antes de arrancar el TP. Al leer el enunciado vimos que la Entrega 3 pedía NoSQL, así que empecé investigando las diferencias con el modelo relacional, que es lo que más conocíamos o en lo que teníamos experiencia en el grupo.
La idea antes de elegir MongoDB fue entender qué motor encajaba mejor con nuestro dominio (entidades con estructuras anidadas, lecturas predominantes por perfil de usuario, transacciones acotadas pero necesarias en `aceptar propuesta` / `cerrar subasta`)
Investigamos y consultamos por la lógica tras el modelado de las tablas, por ejemplo, con foreign keys a otras tablas, índices, joins en relacional, etc; contra las categorías de NoSQL (document-store, key-value, column-family, graph), y en particular el caso de MongoDB, con documentos, su tamaño, la desnormalización controlada, el concepto de subdocumento, entre otros

Como comentamos, elegimos **MongoDB**. Los puntos que pesaron fueron:

- **Modelo de documentos encaja con nuestro dominio**: muchas entidades (`User` con su `collection`, `Auction` con sus `offers`, `Exchange` con sus `feedbacks`) tienen jerarquías anidadas que en relacional serían varios JOIN. En Mongo van como subdocumentos embebidos sin penalty de performance
- **Integración con Spring Data Mongo**: el equipo ya venía con Spring Boot del back, así que `MongoRepository` + `MongoTemplate` mantienen el estilo declarativo que ya conocíamos
- **Soporte de transacciones multi-documento desde 4.0** (vía replica set): habilita el `@Transactional` que necesitamos para los flows críticos sin cambiar de paradigma
- **Madurez del ecosistema y documentación**: para un equipo aprendiendo NoSQL en producción, la cantidad de tutoriales, snippets y respuestas en foros acortó mucho el ramp-up

### Herramienta y setup

Uso **Claude Code** (la CLI oficial de Anthropic) como tutor + pair-programmer. La configuración específica del proyecto para la IA incluye:

- **[`CLAUDE.md`](../../CLAUDE.md)** en la raíz del repo con behavioral guidelines del equipo (*think before coding, simplicity first, surgical changes, define verifiable success criteria*). Sirve como contexto persistente que la IA carga en cada sesión y reduce desviaciones comunes (sobre-diseño, refactors no pedidos, cambios fuera de scope)
- **Subagentes custom dedicados a tests**, con permisos acotados definidos en `.claude/settings.json` del proyecto (compartido con el equipo) para que la corrida nunca mute código fuente:
  - `tacs-backend-tests`: corre la suite Maven del BE contra un Mongo dedicado en el puerto 27019 (replica set para soportar `@Transactional`). Reporta passed/failed.
  - `tacs-frontend-tests`: corre `vitest run` sobre los specs del FE y reporta el resumen

  Permite paralelizar la verificación de tests con el trabajo en otra feature
- **Memoria persistente del proyecto**: notas que la IA mantiene entre conversaciones sobre la estructura del repo, decisiones tomadas, deudas técnicas conocidas y feedback que doy durante las sesiones (correcciones, preferencias de estilo). Evita tener que re-explicar contexto cada vez que arrancamos una sesión nueva

### Metodología de trabajo

1. Le cuento el **objetivo** del cambio o feature, y de ser posible **comparto código de ejemplo** — una clase ya escrita, una estructura base, un test existente que sigue el patrón que quiero — para que use de guía y mantenga consistencia con el resto del codebase
2. Planteo **lo que quiero hacer y cómo lo pensé**
3. Le pido que **sugiera opciones o señale problemas** en mi enfoque
4. **Evaluamos un par de veces** hasta definir la tarea concreta
5. Recién ahí pasa a implementar, y **reviso el diff antes de aceptar**

### Áreas donde aportó mucho

- **Modelado conceptual de Mongo**: la diferencia entre paradigma tablas vs documentos. En particular:
  - Cuándo embeber un subdocumento vs cuándo extraerlo a otra colección con referencia
  - Cómo se traducen las foreign keys y los joins de SQL a referencias (`@DocumentReference`) y a snapshots embebidos
  - El concepto de **desnormalización controlada**: por qué duplicar deliberadamente algunos datos (ej. snapshot de cards en `Exchange`, `UserSnapshot` en proposals) es más conveniente que mantener todo normalizado, dado el patrón de lectura del dominio
- **Trade-offs específicos del proyecto**: por ejemplo, debatir si `Auction.publisherUser` debía ser `@DocumentReference` o `UserSnapshot` embebido (terminamos con reference porque el caso de uso lo necesita "vivo"), y por qué los `bidder` dentro de `Auction.offers[]` también guardan un `bidderId` snapshot — esto último, de hecho, nos ayudó después a diagnosticar un bug donde `@DocumentReference` no hidrataba bien dentro de un array embebido
- **Patterns concretos de Spring Data Mongo**: query derivation (`findByUserAUserIdAndFeedbackFromBNotNull`), `@Version` para optimistic locking, `@Retryable` para resolver conflictos concurrentes, `@Transactional` requiriendo replica set
- **Tests del BE**: la gran mayoría de los 107 tests fueron generados con asistencia de IA después de que yo describiera los casos límite de cada recurso. Por ejemplo, para los tests de proposals planteé: caso feliz + bordes del `remainingCount` + bordes del `availableCount` + cada excepción del flow (`InsufficientCardException`, `NoAvailableSlotsException`, `ProposalNotInPublicationException`, etc.). La IA generó el scaffolding y los asserts; yo revisé que cubrieran lo que pedí y agregué los que faltaban. Mismo patrón para auctions, exchanges, users, concurrencia
- **Análisis cross-componentes**: escanear todo el árbol del FE para identificar patrones que se repetían entre componentes y candidatos a abstraer. Ejemplo concreto: cuando atacamos la corrección sobre componentización, la IA mapeó qué páginas tenían la mayor cantidad de líneas y qué bloques se repetían entre ellas. El caso de las tabs en `ProfilePage` salió obvio de ahí — ya sabíamos que íbamos a tener que separarlas en algún momento, el análisis cuantitativo confirmó por dónde arrancar
- **Entender patrones de React/hooks no triviales**: no tengo experiencia profunda en FE/React como para entender de entrada el potencial de ciertos hooks. Para el caso de `useFetch` (el genérico que reemplazó el patrón triple `useState`), consulté con la IA cómo iba a comportarse el hook ante distintos casos de uso, investigué por mi cuenta lo que me quedaba dudoso, y volví a confirmar antes de adoptarlo. El comentario que dejamos en el código del hook está justamente para documentar esa discusión y que el próximo que lo lea no tenga que rehacer el camino
- **Code review y refactors quirúrgicos**: rename consistente entre BE y FE, detección de código muerto, sugerencia de tests faltantes

---

## 2. Correcciones aplicadas tras la devolución de Entrega 2

> Resumen de las correcciones cerradas en este ciclo. El changelog completo a nivel API (cambios E2 → E3) vive en la página correspondiente a la API de esta misma wiki

### 2.1 Backend (devolución del profe)

| Devolución | Estado | Resumen del fix |
|-----------|--------|-----------------|
| Transaccionalidad, concurrencia, race conditions | 🟢 | Optimistic locking con `@Version` + `@Retryable` (3 intentos con backoff exponencial, capturando `OptimisticLockingFailureException` y `DataIntegrityViolationException`) en todos los services que mutan estado. Handler 409 en `GlobalExceptionAdvice` como red final tras agotar reintentos. Mongo levantado con replica set para soportar `@Transactional`. Los 5 tests rojos quedaron en verde. |
| DRY en responses POST/PUT | 🟢 | `ApiResponse<T>` genérico unificado: recurso completo en 201 con header `Location`, acciones uniformes en 200. Integrado con cambios de un compañero (PR #20 del master) usando enfoque híbrido. |
| Formato de errores no uniforme | 🟢 | `handleValidationExceptions` antes devolvía `Map<String,String>`. Ahora arma el mismo shape `ApiError` que el resto, con campo + mensaje concatenados. |
| Admin login dual + sin infraestructura de autorización | 🟢 | Admin migrado a User normal con campo `role: ADMIN`. JWT emite claim `role` único. Custom annotation `@RequiresRole("ADMIN")` + `RoleInterceptor` que bloquea con 403. Admin sembrado en `seed.js` con backfill idempotente para users existentes. |
| Idioma mixto en código | 🟢 | DTOs visibles (`CreateAuctionDto`, `CreationAuctionOfferDto`, etc.), campos persistidos (`Exchange.cardsFromA/B`) y método interno (`notifyInterestedUsers()`) en EN. Dead code borrado en la pasada: `OperacionesUsuarioDto` (clase comentada entera), `MinimalCardCountDTO` (record sin callers), carpeta `entities/dto/alert/output/` completa (4 DTOs huérfanos del sistema viejo de alertas, reemplazado por `Notification` en un commit anterior). El enum `CardType` quedó en español porque sus valores son códigos internos no visibles al usuario — renombrarlos era 1000+ líneas sin payoff. |

### 2.2 Frontend (devolución del profe)

De las correcciones pedidas por el profe: **13 cerradas, 3 parciales, 1 descartada por no aplicar al código actual**.

Cierres destacados:
- **Admin login unificado** con el flujo regular vía el nuevo JWT con claim `role`. Eliminados los tokens duales (`adminToken` vs `token`).
- **NavBar global** con navegación cross-secciones.
- **Estilos inline migrados a `styled-components`** en todo el FE.
- **Hook genérico `useFetch`** reemplazando el patrón triple `useState (isLoading, isError, data)` que se repetía en cada page.
- **Archivos `.tsx` sin JSX renombrados a `.ts`**; sacados los `import React` innecesarios (React 19 ya no los requiere).
- **Manejo de errores unificado con snackbars**. `Promise.all` con catch silencioso (que mostraba "Mis Ofertas: 0" cuando la request falló) reemplazado por `Promise.allSettled` para no perder datos parciales y por error states explícitos donde corresponde.
- **Removidos los `if (!currentUser) navigate('/login')` antes de hooks** — el chequeo ya lo cubre `UserRoute`.

Parcial — **Componentización**: se atacó por dos frentes.

**(a) Átomos compartidos** en `components/common/`. Identificamos varios componentes chicos que estaban duplicados como styled-components en archivos `.styles.ts` cruzados entre pages (ej: `EmptyMessage` redefinido idéntico en 7 archivos, badge de estado con 5 variantes y algunos colores hardcodeados fuera del theme). Los consolidamos en 5 componentes reutilizables con props:

- `EmptyState` — texto centralizado para estados vacíos / loading / error.
- `StatusBadge` — chip M3 con `tone` (`success | warning | error | neutral | info`), `size` (`sm | md`) e `icon` opcional. Unifica los badges de proposal, publication, auction status, etc.
- `SectionHeader` — header de sección con `title`, `count` opcional y `action` opcional.
- `BackButton` — botón "volver" con 3 variantes (`neutral` / `tonal` / `text`).
- `RatingStars` — picker de estrellas (input controlado para forms de calificación).

Reemplazaron más de 30 duplicaciones en el árbol del FE y eliminaron varios styled-components muertos. Quedan más casos chicos por revisar (algunos modals comparten estructura, hay variantes de `ListItemCard` para propuestas/intercambios/etc.) — los anotamos como deuda menor.

**(b) Partición de `ProfilePage`**, que era el caso más sangrante (467 líneas con 5 tabs adentro). Quedó así:

```
pages/profile/
├── ProfilePage.tsx          ← 214 líneas: orchestrator (fetch + tab state + modals)
├── ProfilePage.styles.ts    ← styled-components (Header, TabNav, OutlinedListItem, etc.)
└── tabs/
    ├── MissingTab.tsx       ← ~73 líneas
    ├── PublicationsTab.tsx  ← ~48
    ├── ProposalsTab.tsx     ← ~71 (recibidas + enviadas juntas)
    ├── AuctionsTab.tsx      ← ~76 (mis subastas + mis ofertas juntas)
    └── ExchangesTab.tsx     ← ~57
```

Reducción 467 → 214 líneas en el orchestrator (54% menos). Decisiones de diseño tomadas durante el refactor:

- **Fetch centralizado en `ProfilePage`**: el `Promise.allSettled` de las 7 secciones quedó arriba. La razón es que la tab nav muestra los counts de TODOS los tabs (Faltantes (3), Propuestas (5), etc.) — si cada tab fetcheaba por su cuenta, los counts no se cargaban hasta abrir el tab
- **Cada tab usa `useNavigate` por su cuenta** en vez de recibirlo por prop — es lo idiomático de React Router y evita prop-drilling
- **Modales y handlers de accept/reject viven en `ProfilePage`** porque el modal es global a la página y el caller manda el callback
- **`MissingTab.handleMarkAcquired` vive adentro del tab** (no se pasa por prop) — la lógica vive donde se usa, y `ProfilePage` solo le pasa `refetch`

No llegamos a hacer la pasada equivalente en las otras pages largas (`AuctionsPage`, `PublicationsPage`, etc.) que siguen con varios cientos de líneas, y sabemos que se puede optimizar aún más lo que hay ahora. Queda como deuda técnica para la siguiente entrega

**Tag fijo en GHCR para la imagen del FE**: apuntamos a la imagen específica de esta entrega en el `docker-compose`, no a `latest`. Además, después de la Entrega 2 ya habíamos modificado el workflow de GitHub Actions para que no genere automáticamente la imagen tras cada merge a `main` y así no pisar la versión que el profe iba a usar para corregir — pero nos olvidamos de documentarlo en su momento, lo dejamos asentado acá. La generación queda manual / atada a tags.

**Tests del FE**: hay 3 specs de utils corriendo (`auctionUtils`, `jwt`, `utils`). Falta sumar tests de hook (`useFetch`), componentes y pages, pero el setup de vitest está vivo.

**Validaciones en forms**: la mayoría ya están cubiertas (login, registro, modals principales). Quedan solo algunos forms secundarios sin validación inline (`CreateAuctionPage`, `PublishCardModal`, feedback modal).

**Unificación de idioma del FE**: creemos que está todo corregido (se nos puede haber escapado algo :P).

Quedan abiertos como deuda técnica para el cierre / próximas iteraciones:
- **Componentización (continuación)**: aplicar el mismo refactor en el resto de pages largas (`AuctionsPage`, `PublicationsPage`, etc.).
- **Constants dispersas en componentes**: hay varios `Record<..., string>` y literales declarados inline en pages/componentes que se repiten entre archivos (ej. los `STATUS_LABEL`, `PUB_STATUS_LABEL`, `AUCTION_STATUS_LABEL` repetidos entre `ProposalsPage`, `ProfilePage`, `PublicationDetailPage`). Mover a un archivo `.ts` en `interfaces/` o `constants/` del componente/dominio correspondiente. Deuda técnica de organización, no bloquea.
- **Pulido de UI**: ajustes de espaciado, jerarquía visual y feedback de estados de carga en varias pantallas — refinamiento que no bloquea funcionalidad pero suma a la experiencia.

### 2.3 Métricas de cierre

- **Suite BE**: 107 tests passing en 14 clases (incluye `ConcurrencyTests`, `ValidationErrorShapeTests` y `AuthMongoTests` agregados en este ciclo, además de los de regresión por los dos bugs descubiertos)
- **FE**: `tsc --noEmit` OK tras cada rename / refactor. Suma de specs propios (3 archivos de utils con ~27 tests) y se incorporó el suite del cherry-pick traído de `fixEntrega2` (incluye `jwt.test.ts`, `AuctionsService.test.ts` y otros)

---

## 3. US 11 — Alertas + Suscripciones — WIP

> Estado: alertas vivas del lado BE; integración FE y modelo unificado de suscripciones pendientes.

El BE genera y persiste notifications desde dos mecanismos automáticos (event listener async + cron) más llamadas directas desde services en 8 puntos clave del flujo (crear/aceptar/rechazar propuesta; recibir/cancelar/rechazar/adjudicar oferta de subasta). Endpoints REST expuestos desde `UsersController` (`GET /api/users/{userId}/notifications`, `PUT .../read`).

Las sugerencias (US 4) son un canal adicional de matching: cron horario en `SuggestionGenerator` + `ProfileService.updateSuggestionsForUsers` con vector-similarity grouping. Caps configurables en `ProfileProperties` para acotar el costo (`maxSuggestionsPerUser` default 10).

Pendiente:
- Integrar `NotificationsContext` del FE contra los endpoints reales (hoy contra mock — UX-8 del tracker FE).
- Modelo unificado de `subscriptions` como colección propia, para reemplazar la fragmentación actual entre `Auction.interestedUsers` y la inferencia desde `missingCards`.
