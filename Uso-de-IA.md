## Contexto del equipo

Ningún integrante tenía experiencia previa significativa con bases de datos no relacionales antes de arrancar el TP. Al ver que la Entrega 3 pedía NoSQL, empezamos investigando las diferencias con el modelo relacional, que era el que más conocíamos. Antes de elegir un motor quisimos entender qué encajaba mejor con nuestro dominio (entidades con estructuras anidadas, lecturas predominantes por perfil de usuario, transacciones acotadas pero necesarias en `aceptar propuesta` / `cerrar subasta`): comparamos las categorías de NoSQL (document-store, key-value, column-family, graph) y, en particular, MongoDB (documentos, tamaño, desnormalización controlada, subdocumentos)

Terminamos eligiendo **MongoDB**. Lo que pesó:

- **El modelo de documentos encaja con el dominio**: muchas entidades (`User` con su `collection`, `Auction` con sus `offers`, `Exchange` con sus `feedbacks`) tienen jerarquías anidadas que en relacional serían varios JOIN; en Mongo van embebidas.
- **Integración con Spring Data Mongo**: ya veníamos con Spring Boot, así que `MongoRepository` + `MongoTemplate` mantienen el estilo declarativo conocido.
- **Transacciones multi-documento (vía replica set)**: habilitan el `@Transactional` de los flows críticos sin cambiar de paradigma.
- **Madurez del ecosistema**: para un equipo aprendiendo NoSQL, la cantidad de material disponible nos motivó a elegirlo

## Herramienta y setup

Usamos **Claude Code** (la CLI oficial de Anthropic) como tutor + pair-programmer. La configuración del proyecto para la IA incluye:

- **`CLAUDE.md`** en la raíz del repo con las behavioral guidelines del equipo (*think before coding, simplicity first, surgical changes, define verifiable success criteria*). Es contexto persistente que la IA carga en cada sesión y reduce desviaciones comunes (sobre-diseño, refactors no pedidos, cambios fuera de scope).
- **Subagentes custom dedicados a tests**, con permisos acotados en `.claude/settings.json` (compartido con el equipo) para que la corrida nunca mute código fuente: `tacs-backend-tests` (suite Maven del BE contra un Mongo dedicado) y `tacs-frontend-tests` (`vitest run`). Permiten verificar tests en paralelo al trabajo en otra feature.
- **Memoria persistente del proyecto**: notas que la IA mantiene entre conversaciones sobre la estructura del repo, decisiones tomadas, deudas técnicas y feedback que damos durante las sesiones. Evita re-explicar contexto en cada sesión nueva.

## Metodología de trabajo

1. Le contamos el **objetivo** del cambio y, de ser posible, **compartimos código de ejemplo** (una clase ya escrita, un test que sigue el patrón que queremos, etc) para que mantenga consistencia con el resto del codebase.
2. Planteamos **lo que queremos hacer y cómo lo pensamos**.
3. Le pedimos que **sugiera opciones o señale problemas** en el enfoque.
4. **Evaluamos un par de veces** hasta definir la tarea concreta.
5. Recién ahí implementa, y **revisamos el diff antes de aceptar**.

Estos pasos los iteramos varias veces revisando lo realizado, probando con Docker o de forma local, encontrando así bugs, casos border, u otras consideraciones que no tuvimos en cuenta al principio o no se nos ocurrieron

## Áreas donde aportó

- **Modelado conceptual de Mongo**: cuándo embeber un subdocumento vs extraerlo a otra colección; cómo se traducen foreign keys y joins a `@DocumentReference` y snapshots embebidos; el concepto de desnormalización controlada (por qué duplicar deliberadamente algunos datos conviene, dado el patrón de lectura del dominio). Ver [Modelo de datos](Modelo-de-datos).
- **Trade-offs específicos**: por ejemplo, si `Auction.publisherUser` debía ser referencia o snapshot, y por qué los `bidder` dentro de `offers[]` guardan un `bidderId` snapshot — esto último, de hecho, ayudó después a diagnosticar un bug donde `@DocumentReference` no hidrataba bien dentro de un array embebido.
- **Patterns de Spring Data Mongo**: query derivation, `@Version` para optimistic locking, `@Retryable` para conflictos concurrentes, `@Transactional` requiriendo replica set.
- **Tests**: la mayoría se generaron con asistencia de IA después de que describiéramos los casos límite de cada recurso (caso feliz + bordes + cada excepción del flow). La IA armó el scaffolding y los asserts; nosotros revisamos la cobertura y agregamos los que faltaban.
- **Análisis cross-componentes**: escanear el árbol del FE para detectar patrones repetidos y candidatos a abstraer (de ahí salió, por ejemplo, la partición de `ProfilePage`).
- **Code review y refactors quirúrgicos**: renames consistentes BE↔FE, detección de dead code, sugerencia de tests faltantes.

## En Entrega 4

Lo que más se apoyó en la IA esta entrega:

- **Migración de JWT a sesiones server-side**: discutir el trade-off (revocación, TTL sliding, costo de la lectura a Mongo) y el índice TTL. Ver [Auth](Auth).
- **Catálogo v2**: transformar el listado real de 991 figuritas al shape del repo y mapear los IDs hardcodeados del seed. Ver [Cards](Cards).
- **Dashboard de admin**: el diseño en 3 capas (live counts / timeseries con snapshots + delta / top-N cacheados) y la parametría. Ver [Admin](Admin).
- **Load test**: el análisis del race condition que detectó en el login (`setLastLogin` chocaba con `@Version`) y cómo resolverlo.

## Verificación de las user stories

Con Claude Code manejando **Playwright** sobre la UI en producción, documentamos y **ejecutamos casos de prueba para las 12 user stories** del enunciado. Para cada US partimos de los criterios de aceptación de la consigna, derivamos los casos (happy path + bordes + cada criterio), armamos una matriz de trazabilidad criterio→caso, y **corrimos cada caso contra la app real**, registrando el resultado (PASS/FAIL) y los hallazgos de borde. Cada US quedó documentada en su propio archivo de casos de prueba. El ejercicio confirmó los criterios de aceptación y sacó a la luz detalles finos de UX —validaciones nativas del browser vs. propias, campos que existen pero no se muestran, empty states— que de otra forma no habríamos revisado sistemáticamente.

A modo de ejemplo, así quedó registrada la ejecución de una US (extracto de la evaluación de US1 — Publicar figurita, corrida en prod con Playwright):

| Caso | Resultado | Detalle |
|---|---|---|
| TC-US1.1 | ✅ | Publicación creada (snackbar) y figurita activa en `/publications` |
| TC-US1.3 | ✅ | `max=available`; tipear 5→2, 2→2, 0→1, -3→1 (clamp robusto) |
| TC-US1.8 | ✅ | Selector de subasta lista solo `available > 0` |

> **Ejemplo de hallazgo de borde corregido gracias a esta pasada:** en US11 (notificaciones), el aviso de "figurita que buscás disponible" navegaba a `/publications/{cardId}` en lugar de a la publicación real —el BE guardaba el `cardId` como `referenceId`—. Se corrigió separando los campos: el `referenceId` apunta a la publicación y el `cardId` queda como clave de dedupe. Ver [Users](Users#usernotification-embebida).

## Documentación de esta wiki

Esta wiki la redactamos con asistencia de la IA, recorriendo el código del backend recurso por recurso. El proceso fue iterativo: nosotros marcábamos qué documentar y validábamos cada página contra el código, las correcciones y las comparaciones con entregas anteriores; la IA leía el código, proponía el texto y lo ajustaba con nuestro feedback.

Ese ida y vuelta tuvo un efecto secundario valioso: **trazando el código para documentarlo afinamos un par de detalles** que se nos habían escapado —la alerta de "subasta por cerrar" que todavía no se cableaba desde el FE y el cron de sugerencias que podía borrarlas cuando no había grupos de perfil sembrados—, ambos resueltos para la entrega final. Están detallados en cada página y en [Entrega Final](Entrega-Final).

> **Nota.** Por la cantidad de ida y vuelta entre el código, las correcciones y las comparaciones, **puede haber inconsistencias mínimas** en la wiki (espero que no jaja).
