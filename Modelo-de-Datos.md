# Modelo de Datos

Identificamos como documentos de MongoDB las siguientes entidades:

- **`users`** — usuarios registrados en la plataforma.
- **`cards`** — catálogo de figuritas (inmutable, cargado por seed).
- **`auctions`** — subastas activas e históricas.
- **`publications`** — publicaciones de figuritas para intercambio.
- **`proposals`** — propuestas de intercambio sobre publicaciones.
- **`exchanges`** — registro histórico de intercambios concretados.

Adicionalmente identificamos otras entidades como **alerts**, **suscriptions** y **estadísticas** que **todavía están pendientes de definición** — no decidimos aún cómo se van a modelar en MongoDB (qué se embebe en otros documentos, qué va como colección propia, qué TTL aplicaría a las alertas, etc.). Las vamos a documentar en sus propias secciones a medida que cerremos cada modelo.

## `users`

Cada usuario es un documento con sus datos básicos (nombre, email, etc.) más dos arrays embebidos: `collection` y `missingCards`.

```json
{
  "_id": "68abc123def456",
  "name": "Pepe Argento",
  "email": "pepe@test.com",
  "passwordHash": "$2a$10$...",
  "avatarId": "avatar_1",
  "rating": 4.2,
  "exchangesCount": 3,
  "lastLogin": "2026-04-20T10:00:00",
  "creationDate": "2026-01-01T00:00:00",
  "collection": [
    {
      "cardId": "card_042",
      "number": 42,
      "description": "Lionel Messi - Argentina",
      "country": "Argentina",
      "team": "Inter Miami",
      "category": "LEGENDARIO",
      "quantity": 3,
      "compromisedCount": 1,
      "adquisitionDate": "2026-03-15",
      "adquisitionOrigin": "MANUAL"
    }
  ],
  "missingCards": [
    {
      "cardId": "card_088",
      "number": 88,
      "description": "Kylian Mbappé - Francia",
      "country": "Francia",
      "team": "Real Madrid",
      "category": "LEGENDARIO",
      "addedAt": "2026-04-01"
    }
  ],
  "suggestionsIds": ["pub_001", "pub_007"]
}
```

#### Por qué embeber `collection` y `missingCards`

Las figuritas que un usuario tiene en su colección y las que registra como faltantes:

- **No tienen identidad fuera del usuario.** Nunca se consultan sin saber a qué usuario pertenecen, a diferencia de las subastas, que sí se buscan por estado, por categoría, etc.
- **Tamaño acotado.** Entre las dos, una figurita ocupa exactamente un slot — no puede estar en la colección y como faltante a la vez. El tope total está dado por el catálogo (~500 figuritas), muy por debajo del límite de 16 MB de un documento de Mongo.
- **Se leen siempre con el usuario.** El uso es desde el perfil. Querer leer la colección sin leer el usuario no tiene sentido en nuestro caso de uso, y como en Mongo no hay `JOIN`, separarlas en otra colección obligaría a hacer múltiples queries por cada visita al perfil.

#### Por qué NO embeber publicaciones, intercambios, subastas ni propuestas

Hay relaciones que en relacional pertenecerían "naturalmente" al usuario, pero que en MongoDB elegimos sacar afuera:

- **Intercambios y publicaciones.** Un usuario puede hacer cientos a lo largo del tiempo y no tenemos forma de limitar la cantidad. Embeberlos abre el riesgo de exceder el tamaño máximo del documento. Viven en sus propias colecciones.
- **Subastas y propuestas.** Además del problema de tamaño, no son del usuario solo — involucran a quien publica y a quien oferta o propone. Tienen estados propios y se consultan por filtros que no dependen del usuario (subastas activas, propuestas pendientes, etc.).

#### Por qué `collection` y `missingCards` no son colecciones aparte

Aun siendo subdocumentos, podríamos haberlas modelado como colecciones independientes. Decidimos no hacerlo: estas figuritas no tienen identidad propia. Solo desnormalizan información del catálogo (`number`, `description`, `country`, `team`, `category`) y agregan unos pocos campos contextuales (`quantity`, `compromisedCount`, `adquisitionDate`, `adquisitionOrigin`).

La fuente de verdad sigue siendo la colección `cards`; cada subdocumento copia solo lo necesario para renderizar el perfil. Como durante el Mundial los atributos de un jugador no cambian, la desnormalización es segura: no hay inconsistencia posible entre el snapshot y la fuente.

Por la misma lógica decidimos mantener algunos campos derivados directamente en el documento del usuario:

- `rating` se actualiza al recibir un nuevo feedback en la colección `feedbacks`.
- `exchangesCount` se incrementa al concretarse un intercambio.

Calcularlos en lectura requeriría correr aggregations sobre `feedbacks` y `exchanges` en cada visita al perfil — lo evitamos manteniéndolos precalculados. La contracara, como nos hizo notar el profe, es el riesgo de olvidarse de actualizar el campo en algún flujo nuevo. Lo asumimos como trade-off válido para el alcance del proyecto, con la salvedad de prestar atención al agregar una operación que los afecte.

#### Tipo de participación no es atributo de la figurita en colección

Una figurita en la colección no tiene un campo "tipo de participación". Si un usuario tiene a Messi pero no quiere recibir propuestas, simplemente no la publica ni la subasta. Si decide subastarla, crea una subasta. Si decide aceptar propuestas, la publica. **El tipo de participación es consecuencia de la acción del usuario, no una propiedad intrínseca de la carta en su colección.** Esto le da flexibilidad: la misma figurita puede no estar en juego, estar en una subasta, o estar publicada — según lo que el usuario haga.

Una versión anterior del modelo tenía `tipoParticipacion` como atributo de cada figurita en la colección, lo cual hacía imposible exactamente este caso (tener una figurita sin disponibilizarla). Reorganizar esto fue una corrección importante en el diseño.

#### `passwordHash` no se expone

El `passwordHash` se persiste pero el DTO de respuesta (`UserDto`) lo excluye explícitamente. Las contraseñas no salen del backend.

#### Fecha en `missingCards`: `addedAt`

Cada subdocumento de `missingCards` incluye un campo `addedAt` con la fecha en que el usuario marcó esa figurita como faltante. Surgió a partir de una sugerencia del profe (Juani) en las correcciones para habilitar varios casos de uso:

- **US4**: priorizar sugerencias por antigüedad — mostrar primero las que hace más tiempo se vienen buscando.
- **US11**: alertas más descriptivas ("apareció una figurita que buscás hace X semanas").
- **US12**: ranking de figuritas más buscadas en los últimos N días.

#### Campos en evolución

`suggestions`, `alerts` y `vectorProfile` aparecen como parte del documento pero su modelo definitivo todavía se está discutiendo. **El código puede no reflejar exactamente lo que se documenta acá** mientras estemos en esa etapa. A medida que cerremos cada uno los vamos a documentar en sus propias secciones.

## `cards`

El catálogo de figuritas. Es la fuente de verdad de todo lo relacionado a figuritas en la app: cada entidad que referencia una figurita (la colección del usuario, sus faltantes, las cartas en una publicación, en una propuesta, en una subasta o en una oferta) apunta a una entrada del catálogo y desnormaliza los campos que necesita exponer. Esos campos son inmutables (un jugador no cambia de equipo durante el Mundial), así que la copia es segura.

```json
{
  "_id": "card_042",
  "number": 42,
  "type": "JUGADOR",
  "description": "Lionel Messi - Argentina",
  "country": "Argentina",
  "team": "Inter Miami",
  "category": "LEGENDARIO"
}
```

#### Por qué es una colección de Mongo y no un JSON estático

El TP sugiere obtener las figuritas desde una API externa. Como aún no encontramos una que devuelva el listado del Mundial 2026, generamos un catálogo propio de 500 figuritas para tener una base con la que probar mientras tanto.

La decisión de modelarlo como colección de Mongo, y no como un JSON bundleado con la app, apunta a que **el origen del dato sea intercambiable** sin tocar el resto del sistema. Hoy es un seed; cuando aparezca la API, va a ser un job de ingesta hacia esa misma colección; en el medio podríamos cargar entradas manualmente. En cualquiera de los tres escenarios, el resto de la app sigue leyendo de `cards` igual que siempre.

Si en cambio lo tuviéramos como archivo, sería código en lugar de datos: cambiar el catálogo requeriría un deploy, y necesitaríamos un camino de lectura específico distinto al del resto de las entidades.

#### ID con formato `card_NNN`

Los IDs del catálogo son strings tipo `card_001`, `card_042`, etc., en lugar de `ObjectId` autogenerados. Como `ObjectId` también se mapea a `String` en Java, no hay impacto técnico — la diferencia es de legibilidad. Para una entidad acotada (~500 entradas) y referenciada por todas las demás, tener un ID legible facilita debug, queries manuales en mongosh y revisión de documentos. Para entidades dinámicas como `users` mantenemos `ObjectId` autogenerado, donde sí tiene sentido.

#### Inmutabilidad y actualizaciones

El catálogo no se modifica desde la aplicación. Si en el futuro hubiera que agregar figuritas (por ejemplo, expansiones del álbum, equivalente a un DLC en un juego), la actualización se haría desde el seed o directamente sobre la base en la nube — fuera del flujo de uso normal.

### `auctions`

Cada subasta es una entidad propia porque vive más allá del usuario que la crea: tiene reglas, recibe ofertas de otros usuarios y avanza por estados independientes del subastante. Adentro de la subasta viven también las ofertas (`bids`) que se hacen sobre ella.

```json
{
  "_id": "sub_001",
  "cardId": "card_042",
  "number": 42,
  "description": "Lionel Messi - Argentina",
  "category": "LEGENDARIO",
  "publisher": {
    "userId": "68abc123def456",
    "name": "Pepe Argento",
    "rating": 4.2,
    "avatarId": "avatar_1"
  },
  "status": "ACTIVA",
  "createdAt": "2026-04-01T10:00:00",
  "endDate": "2026-04-02T10:00:00",
  "rules": [
    { "type": "REPUTACION_MINIMA", "value": "4" },
    { "type": "CANTIDAD_MINIMA_FIGURITAS", "value": "2" }
  ],
  "bids": [
    {
      "bidId": "bid_001",
      "postor": {
        "userId": "68def456abc123",
        "name": "Moni Argento",
        "rating": 3.8,
        "avatarId": "avatar_2"
      },
      "offeredFiguritas": [
        { "cardId": "card_088", "number": 88, "description": "Kylian Mbappé - Francia", "category": "LEGENDARIO" }
      ],
      "status": "ACTIVA",
      "bidDate": "2026-04-01T15:00:00"
    }
  ],
  "lastBidId": "bid_001"
}
```

#### Por qué embebemos las ofertas (`bids`) dentro de la subasta

Las ofertas no tienen vida propia: solo se consultan en el contexto de su subasta. Sin la subasta no significan nada. Por eso van como subdocumentos en lugar de una colección separada.

La contracara es que listar "las ofertas que hice yo en cualquier subasta" requiere recorrer todas las subastas y filtrar por `bids.postor.userId` — en Mongo se resuelve con una aggregation con `$unwind`, no con un query name de Spring Data. Lo asumimos como trade-off válido: el caso "mis ofertas" se cubre con un endpoint específico que use `MongoTemplate`.

#### Datos desnormalizados del publisher y postores

Tanto el `publisher` de la subasta como cada `postor` dentro de un bid guardan un snapshot mínimo (`name`, `rating`, `avatarId`). Mismo patrón que el de la sección de `users`: evita hacer un lookup al usuario en cada listado de subastas u ofertas.

#### Reglas (`rules`)

Las reglas son condiciones opcionales que el subastante define al crear la subasta para acotar quién puede ofertar. Una subasta puede no tener ninguna regla o tener varias. Tipos identificados:

- `REPUTACION_MINIMA`: rating mínimo del postor.
- `INTERCAMBIOS_MINIMOS`: cantidad mínima de intercambios concretados que tiene que tener el postor.
- `CANTIDAD_MINIMA_FIGURITAS`: cantidad mínima de figuritas en la oferta.
- `CATEGORIA_MINIMA`: categoría mínima de las figuritas ofrecidas.

Las modelamos como un **array de subdocumentos con un campo discriminador `type`** en lugar de tener un campo opcional por cada tipo de regla en el documento de la subasta. Esto cumple dos objetivos:

- Permite agregar nuevos tipos de reglas sin modificar el schema del documento.
- Mantiene cohesión con el patrón Strategy que tenemos del lado del backend, donde cada tipo de regla resuelve su validación en su propia clase.

#### Estados

**Subasta**: `ACTIVA` / `FINALIZADA` / `CANCELADA`.

- `ACTIVA`: aún recibe ofertas.
- `FINALIZADA`: el subastante eligió una oferta como ganadora, o la subasta llegó a su `endDate` y se adjudicó automáticamente la mejor oferta.
- `CANCELADA`: el subastante decidió no continuarla.

**Oferta** (`bid.status`): `ACTIVA` / `RECHAZADA` / `CANCELADA`.

- `ACTIVA`: vigente. La oferta ganadora también queda en este estado — cuál ganó se deduce del `bestBidId` de la subasta.
- `RECHAZADA`: el subastante la rechazó.
- `CANCELADA`: el postor la retiró antes del cierre.

#### Cierre: manual o automático

Una subasta llega a `FINALIZADA` por dos caminos:

1. **Manual**: el subastante elige una oferta ganadora antes del `endDate`.
2. **Automático**: al cumplirse el `endDate`, un cron la cierra y se adjudica la mejor oferta vigente.

#### `bestBidId` (hoy `lastBidId`)

La idea es que la subasta apunte a la "mejor oferta" según un algoritmo todavía a definir — ponderando rating del ofertante, rango de las figuritas, cantidad ofrecida, etc. Como ese algoritmo todavía no está cerrado, por ahora referenciamos la **última oferta recibida** (`lastBidId`). Cuando se defina el algoritmo, se renombra a `bestBidId` y se actualiza la lógica de adjudicación automática.

### `publications`

Una publicación es un "posteo" abierto del usuario diciendo "disponibilizo esta figurita y quiero recibir propuestas". A diferencia de una subasta, no tiene fecha de cierre ni puja entre ofertantes — el publicante recibe propuestas individuales y las acepta o rechaza una a una.

```json
{
  "_id": "pub_001",
  "cardId": "card_042",
  "number": 42,
  "description": "Lionel Messi - Argentina",
  "country": "Argentina",
  "category": "LEGENDARIO",
  "publisher": {
    "userId": "68abc123def456",
    "name": "Pepe Argento",
    "rating": 4.2,
    "avatarId": "avatar_1"
  },
  "quantity": 3,
  "remaining": 3,
  "status": "ACTIVA",
  "createdAt": "2026-04-01T10:00:00",
  "updatedAt": "2026-04-01T10:00:00"
}
```

#### Por qué `proposals` es una colección aparte

A diferencia de `bids` en una subasta — que embebimos dentro de la subasta porque solo se consultan en ese contexto — las propuestas viven en su propia colección `proposals`. Las razones:

- **Doble pertenencia**: cada propuesta involucra al publicante y al proponente. Tiene un caso de uso explícito desde ambos lados ("propuestas que recibí" / "propuestas que envié"). Por eso conviene tenerla como entidad de primera clase.
- **Volumen no acotado**: una publicación puede recibir muchas propuestas, y embeberlas haría que la publicación crezca sin tope.

En las subastas, por contraste, el array de `bids` queda acotado por la duración del evento y solo se consulta en su contexto, así que el embedding compensa.

#### `quantity` y `remaining`: múltiples unidades por publicación

La publicación admite **N unidades** (siguiendo la US1 del TP que pide "cantidad disponible"). Si un usuario tiene 5 Messi y crea una publicación con `quantity: 3`, está disponibilizando 3 unidades para intercambio en esa publicación.

`remaining` lleva el contador de cuántas unidades de las publicadas todavía no se intercambiaron. Cada propuesta aceptada decrementa `remaining` en 1; cuando llega a 0, la publicación pasa a `FINALIZADA`.

#### Mecanismo de `compromisedCount` en la colección del usuario

Crear una publicación o una subasta **no toca el `quantity`** de la figurita en la colección, sino que **incrementa el `compromisedCount`** por la cantidad disponibilizada. La cantidad efectivamente disponible para nuevas operaciones es siempre:

```
disponible = quantity - compromisedCount
```

Ejemplo: el usuario tiene `quantity: 5` y `compromisedCount: 0` para Messi. Crea una publicación con `quantity: 3` → `compromisedCount` pasa a 3. Le quedan 2 unidades libres para repartir como quiera: dos publicaciones de 1, una subasta de 1 + una publicación de 1, una publicación de 2, etc. No puede iniciar una operación que requiera más de las que tiene libres.

Cuando una propuesta se acepta, se libera la unidad correspondiente: `compromisedCount` baja en 1 y `quantity` también (la figurita se cedió al proponente). Si la publicación se cancela con propuestas pendientes, se libera `compromisedCount` por todas las unidades que quedaban (`remaining`).

#### Estados

`ACTIVA` / `FINALIZADA` / `CANCELADA`.

- `ACTIVA`: recibiendo propuestas. Quedan unidades disponibles (`remaining > 0`).
- `FINALIZADA`: se aceptaron tantas propuestas como `quantity` (es decir, `remaining` llegó a 0). Se generaron los intercambios correspondientes.
- `CANCELADA`: el publicante decidió retirarla. Todas las propuestas pendientes asociadas se cancelan automáticamente y se libera el `compromisedCount` correspondiente al `remaining` de la publicación.

#### Datos desnormalizados del publisher

Igual que en `auctions` — snapshot mínimo (`name`, `rating`, `avatarId`) para mostrar la publicación en listados sin hacer lookups al usuario.
### `proposals`

Una propuesta es lo que un usuario genera para obtener una unidad de algo publicado. Encuentra una publicación que le interesa, ofrece **N figuritas de su propia colección** a cambio, y queda a la espera de que el publicante la acepte, la rechace, o de que la publicación finalice por otra razón.

```json
{
  "_id": "prop_007",
  "publicationId": "pub_001",
  "targetCard": {
    "cardId": "card_042",
    "number": 42,
    "description": "Lionel Messi - Argentina",
    "category": "LEGENDARIO"
  },
  "publisher": {
    "userId": "68abc123def456",
    "name": "Pepe Argento",
    "avatarId": "avatar_1"
  },
  "postor": {
    "userId": "68def456abc123",
    "name": "Moni Argento",
    "rating": 3.8,
    "avatarId": "avatar_2"
  },
  "offeredFiguritas": [
    { "cardId": "card_088", "number": 88, "description": "Kylian Mbappé - Francia", "category": "LEGENDARIO" }
  ],
  "status": "PENDIENTE",
  "createdAt": "2026-04-10T14:00:00",
  "updatedAt": "2026-04-10T14:00:00"
}
```

#### Por qué colección aparte (recap)

Ya quedó argumentado en la sección de `publications`: las propuestas tienen doble pertenencia (proponente + publicante) y volumen no acotado por publicación. Por eso viven como entidad de primera clase, no como subdocs.

#### Una propuesta apunta a una unidad

Cada propuesta apunta a **una unidad** de la publicación. Si la publicación tiene `quantity: 3`, esa publicación puede recibir 3 propuestas aceptadas (cada una consume 1 unidad). Una misma persona puede mandar más de una propuesta sobre la misma publicación si quiere intentar quedarse con más de una unidad — pero cada propuesta se evalúa en forma individual.

> **Nota a futuro**: una iteración posterior podría incorporar un campo en la propuesta que distinga entre "quiero una unidad" y "quiero todas las unidades disponibles", para que el publicante lo vea destacado al momento de decidir. Por ahora queda fuera del alcance.

#### Cómo se comprometen las figuritas ofrecidas

Crear una propuesta funciona igual que crear una publicación o subasta desde el lado del que ofrece figuritas: cada figurita en `offeredFiguritas` incrementa el `compromisedCount` del proponente en su colección por 1. Mientras la propuesta esté `PENDIENTE`, esas figuritas no se pueden ofrecer en otra propuesta ni publicar/subastar. La mecánica detallada está descrita en la sección de `publications`.

#### Estados y transiciones

`PENDIENTE` / `ACEPTADA` / `RECHAZADA` / `CANCELADA`.

| Transición | Qué la dispara | Efecto sobre `compromisedCount` del proponente |
|---|---|---|
| `PENDIENTE` → `ACEPTADA` | El publicante acepta esta propuesta. | Las unidades comprometidas se transfieren al publicante (se descontaron del `quantity` y se libera el `compromisedCount`). |
| `PENDIENTE` → `RECHAZADA` | El publicante la rechaza explícitamente, o la publicación llegó a `remaining: 0` por otras propuestas aceptadas. | Se libera el `compromisedCount`. |
| `PENDIENTE` → `CANCELADA` | El proponente la retira, o la publicación fue cancelada por el publicante (cascada). | Se libera el `compromisedCount`. |

La diferencia entre `RECHAZADA` y `CANCELADA` queda como un audit trail útil: `RECHAZADA` implica que el publicante (o la dinámica de la publicación) descartó la propuesta; `CANCELADA` implica que la decisión vino del lado del proponente o que el flujo entero fue cancelado.

#### Datos desnormalizados

La propuesta guarda snapshots mínimos del `publisher`, del `postor` y de las `offeredFiguritas`. Permite que las vistas de "propuestas recibidas" y "propuestas enviadas" se rendericen sin hacer lookups adicionales a `users` ni a `cards`.

## `exchanges`

Cada intercambio es el registro histórico de una operación concretada entre dos usuarios. Es la prueba persistente de qué se intercambió, con quién y cuándo, y la base para las estadísticas de actividad de cada usuario.

```json
{
  "_id": "int_001",
  "origin": {
    "type": "PROPUESTA",
    "id": "prop_007"
  },
  "userA": {
    "userId": "68abc123def456",
    "name": "Pepe Argento",
    "avatarId": "avatar_1"
  },
  "userB": {
    "userId": "68def456abc123",
    "name": "Moni Argento",
    "avatarId": "avatar_2"
  },
  "figuritasDeA": [
    { "cardId": "card_042", "number": 42, "description": "Lionel Messi - Argentina" }
  ],
  "figuritasDeB": [
    { "cardId": "card_088", "number": 88, "description": "Kylian Mbappé - Francia" }
  ],
  "status": "CONCRETADO",
  "createdAt": "2026-04-15T10:00:00",
  "feedbackFromA": {
    "score": 5,
    "comment": "Excelente intercambio",
    "date": "2026-04-16T10:00:00"
  },
  "feedbackFromB": null
}
```

#### Por qué entidad propia

Aunque conceptualmente cada intercambio "pertenece" a los dos usuarios involucrados, no podemos embeberlo en sus documentos: un usuario podría hacer cientos de intercambios a lo largo del tiempo, y embeberlos abriría el riesgo de exceder el tamaño máximo del documento de Mongo (16 MB). Por eso `exchanges` vive como colección propia. La consulta natural sigue siendo "los intercambios de Pepe", pero se resuelve filtrando por `userA.userId` o `userB.userId` en la colección.

#### `origin` — link a la operación que lo generó

Cada intercambio nace de una propuesta aceptada o de una subasta adjudicada. El campo `origin` es un objeto con `type` (`"PROPUESTA"` o `"SUBASTA"`) y el `id` del documento que lo originó. Permite reconstruir el contexto sin duplicar información: si queremos ver las reglas que tenía la subasta, vamos al documento de subasta; si queremos ver cuándo se hizo la propuesta original, vamos al documento de propuesta.

#### Snapshot para autocontención

Aun siendo un registro histórico, el intercambio guarda copia desnormalizada de los datos mínimos para que sea legible sin joins:

- `userA` y `userB`: snapshot con `name` y `avatarId`. **No incluimos `rating`** porque cambia con el tiempo y queremos que el snapshot histórico no se desactualice — el rating se busca del documento de usuario actual si hace falta.
- `figuritasDeA` y `figuritasDeB`: lo que cada parte cedió, con los campos del catálogo desnormalizados (`number`, `description`, etc.).

Con esto, listar los intercambios de un usuario se hace con una sola query a `exchanges` — no hace falta ir a `users` ni a `cards` para renderizar la vista.

#### Estados

`CONCRETADO` (también puede aparecer como `REALIZADO` en el código). Por ahora es el único estado: un intercambio se crea ya en estado terminal — si el documento existe, la operación se ejecutó. `DISPUTADO` queda como posible estado futuro si se incorpora un flujo de reclamo, pero hoy está fuera del alcance.

#### Feedback embebido

Cada intercambio tiene dos slots fijos para feedback: `feedbackFromA` (lo que A dejó sobre B) y `feedbackFromB` (lo que B dejó sobre A). Mientras un slot esté en `null`, esa parte todavía no calificó.

Cada feedback contiene:

```json
{ "score": 5, "comment": "...", "date": "..." }
```

Decidimos embeberlos en lugar de tener una colección `feedbacks` aparte:

- Son exactamente dos por intercambio (acotado, sin riesgo de crecimiento).
- Siempre se leen junto al intercambio — la vista de histórico muestra ambos lados.
- No tenemos un caso de uso donde haga falta consultar feedbacks fuera del contexto del intercambio.

El `rating` precalculado en el documento del usuario (descrito en la sección `users`) se actualiza al insertarse cada feedback nuevo. Esto permite mostrar el rating en el perfil sin correr una aggregation sobre todos los intercambios del usuario en cada visita.