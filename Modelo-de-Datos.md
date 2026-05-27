# Modelo de Datos

Identificamos como documentos de MongoDB las siguientes entidades:

- **`users`** — usuarios registrados en la plataforma.
- **`cards`** — catálogo de figuritas (inmutable, cargado por seed).
- **`auctions`** — subastas activas e históricas.
- **`publications`** — publicaciones de figuritas para intercambio.
- **`proposals`** — propuestas de intercambio sobre publicaciones.
- **`exchanges`** — registro histórico de intercambios concretados.

Adicionalmente:

- **`notifications`** — colección propia desde Entrega 3. Reemplaza a lo que originalmente identificamos como "alerts". Documentada más abajo.
- **`suscriptions`** sigue pendiente — pensábamos centralizar el "me interesa" de subastas/publicaciones/usuarios bajo un único modelo, pero por ahora cada entidad maneja su propio array (ej: `Auction.interestedUsers`).
- **`estadísticas`** no es colección propia — se resuelve con aggregations sobre las colecciones existentes (`exchanges`, `missingCards`, etc.) desde el `StatisticsController`.

## `users`

Cada usuario es un documento con sus datos básicos (nombre, email, etc.) más dos arrays embebidos: `collection` y `missingCards`.

```json
{
  "_id": "68abc123def456",
  "version": 0,
  "name": "Pepe Argento",
  "email": "pepe@test.com",
  "passwordHash": "$2a$10$...",
  "avatarId": "avatar_1",
  "role": "USER",
  "rating": 4.2,
  "exchangesAmount": 3,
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
      "acquisitionDate": "2026-03-15",
      "acquisitionOrigin": "MANUAL"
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
  "suggestions": [
    {
      "sourceType": "PUBLICATION",
      "sourceId": "pub_001",
      "cardId": "card_088",
      "cardNumber": 88,
      "cardDescription": "Kylian Mbappé - Francia",
      "cardCountry": "Francia",
      "cardTeam": "Real Madrid",
      "cardCategory": "LEGENDARIO",
      "publisherUserId": "68def456abc123",
      "publisherName": "Moni Argento",
      "publisherAvatarId": "avatar_2",
      "generatedAt": "2026-04-20T10:00:00"
    }
  ],
  "vectorProfile": {}
}
```

#### Por qué embeber `collection`, `missingCards` y `suggestions`

Las figuritas que un usuario tiene en su colección, las que registra como faltantes y las sugerencias precomputadas que recibe:

- **No tienen identidad fuera del usuario.** Nunca se consultan sin saber a qué usuario pertenecen, a diferencia de las subastas, que sí se buscan por estado, por categoría, etc.
- **Tamaño acotado.**
  - Entre `collection` y `missingCards`: una figurita ocupa exactamente un slot — no puede estar en la colección y como faltante a la vez. El tope total está dado por el catálogo (~500 figuritas), muy por debajo del límite de 16 MB de un documento de Mongo.
  - `suggestions`: la generación está **capeada a 10 por usuario** (`maxSuggestionsPerUser` en `ProfileService`). El cron las recalcula completas en cada corrida, no se acumulan. Crecimiento garantizado.
- **Se leen siempre con el usuario.** El uso es desde el perfil. Querer leer la colección sin leer el usuario no tiene sentido en nuestro caso de uso, y como en Mongo no hay `JOIN`, separarlas en otra colección obligaría a hacer múltiples queries por cada visita al perfil.

#### Por qué NO embeber publicaciones, intercambios, subastas ni propuestas

Hay relaciones que en relacional pertenecerían "naturalmente" al usuario, pero que en MongoDB elegimos sacar afuera:

- **Intercambios y publicaciones.** Un usuario puede hacer cientos a lo largo del tiempo y no tenemos forma de limitar la cantidad. Embeberlos abre el riesgo de exceder el tamaño máximo del documento. Viven en sus propias colecciones.
- **Subastas y propuestas.** Además del problema de tamaño, no son del usuario solo — involucran a quien publica y a quien oferta o propone. Tienen estados propios y se consultan por filtros que no dependen del usuario (subastas activas, propuestas pendientes, etc.).

#### Por qué `collection` y `missingCards` no son colecciones aparte

Aun siendo subdocumentos, podríamos haberlas modelado como colecciones independientes. Decidimos no hacerlo: estas figuritas no tienen identidad propia. Solo desnormalizan información del catálogo (`number`, `description`, `country`, `team`, `category`) y agregan unos pocos campos contextuales (`quantity`, `compromisedCount`, `acquisitionDate`, `acquisitionOrigin`).

La fuente de verdad sigue siendo la colección `cards`; cada subdocumento copia solo lo necesario para renderizar el perfil. Como durante el Mundial los atributos de un jugador no cambian, la desnormalización es segura: no hay inconsistencia posible entre el snapshot y la fuente.

Por la misma lógica decidimos mantener algunos campos derivados directamente en el documento del usuario:

- `rating` se actualiza al recibir un nuevo feedback en la colección `exchanges`.
- `exchangesAmount` se incrementa al concretarse un intercambio.

Calcularlos en lectura requeriría correr aggregations sobre `exchanges` en cada visita al perfil — lo evitamos manteniéndolos precalculados. La contracara, como nos hizo notar el profe, es el riesgo de olvidarse de actualizar el campo en algún flujo nuevo. Lo asumimos como trade-off válido para el alcance del proyecto, con la salvedad de prestar atención al agregar una operación que los afecte.

#### Tipo de participación no es atributo de la figurita en colección

Una figurita en la colección no tiene un campo "tipo de participación". Si un usuario tiene a Messi pero no quiere recibir propuestas, simplemente no la publica ni la subasta. Si decide subastarla, crea una subasta. Si decide aceptar propuestas, la publica. **El tipo de participación es consecuencia de la acción del usuario, no una propiedad intrínseca de la carta en su colección.** Esto le da flexibilidad: la misma figurita puede no estar en juego, estar en una subasta, o estar publicada — según lo que el usuario haga.

Una versión anterior del modelo tenía `tipoParticipacion` como atributo de cada figurita en la colección, lo cual hacía imposible exactamente este caso (tener una figurita sin disponibilizarla). Reorganizar esto fue una corrección importante en el diseño.

#### `passwordHash` no se expone

El `passwordHash` se persiste pero el DTO de respuesta (`UserDto`) lo excluye explícitamente. Las contraseñas no salen del backend.

#### `role` para distinguir usuario y admin

Desde Entrega 3 el admin **es un `User` más en Mongo** con `role: ADMIN` (sembrado en `seed.js`). No hay endpoint de login separado: `POST /api/auth/login` valida cualquier credencial contra la colección `users` y emite un JWT con el claim `role` correspondiente. El FE decodifica el claim para decidir UI.

Esto reemplaza al esquema anterior donde el admin se validaba contra variables `ADMIN_EMAIL`/`ADMIN_PASSWORD` del `.env` con un user sintético sin documento real.

#### `version` para optimistic locking

El campo `@Version private Long version` es necesario porque desde Entrega 3 Mongo corre como **replica set** y la app usa `@Transactional` para operaciones multi-documento (aceptar propuesta, cerrar subasta, etc.).

Sin optimistic locking, dos transacciones concurrentes sobre el mismo `User` (por ejemplo, dos `placeBid` en simultáneo del mismo bidder) podrían pisarse mutuamente. Spring Data Mongo verifica que `version` no haya cambiado al hacer `save()`; si cambió, lanza `OptimisticLockingFailureException` y el `@Retryable` de los services reintenta hasta 3 veces con backoff. Si igual sigue chocando, el handler global devuelve 409 al cliente.

Mismo patrón aplica a `TradePublication` y `Auction` (las otras dos entidades con operaciones concurrentes frecuentes). El `version` arranca en `0` y Mongo lo incrementa automáticamente en cada save exitoso.

> **Migración de datos pre-existentes**: documentos creados antes del agregado de `@Version` se hidratan con `version = null` y Spring los trata como entities nuevas en el siguiente save, disparando `DuplicateKeyException`. El `seed.js` corre al final un backfill idempotente que setea `version = 0` en docs sin el campo.

#### Fecha en `missingCards`: `addedAt`

Cada subdocumento de `missingCards` incluye un campo `addedAt` con la fecha en que el usuario marcó esa figurita como faltante. Surgió a partir de una sugerencia del profe (Juani) en las correcciones para habilitar varios casos de uso:

- **US4**: priorizar sugerencias por antigüedad — mostrar primero las que hace más tiempo se vienen buscando.
- **US11**: alertas más descriptivas ("apareció una figurita que buscás hace X semanas").
- **US12**: ranking de figuritas más buscadas en los últimos N días.

#### Campos en evolución

`vectorProfile` aparece en el documento pero su modelo definitivo todavía se está discutiendo. Hoy es un `Profile` interno que indexa cardIds de `collection` y `missingCards` para acelerar el matching del cron de sugerencias. **El código puede no reflejar exactamente lo que se documenta acá** mientras estemos en esa etapa.

`suggestions` quedó cerrado en Entrega 3 con el shape de `Suggestion` (sourceType + sourceId + snapshot de la card y del publisher). El campo `alerts` que figuraba en versiones previas del modelo se removió: las notifications pasaron a colección propia ([más abajo](#notifications)).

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

Cada subasta es una entidad propia porque vive más allá del usuario que la crea: tiene reglas, recibe ofertas de otros usuarios y avanza por estados independientes del subastante. Adentro de la subasta viven también las ofertas (`offers`) que se hacen sobre ella.

```json
{
  "_id": "sub_001",
  "card": "card_042",
  "cardNumber": 42,
  "cardDescription": "Lionel Messi - Argentina",
  "cardCountry": "Argentina",
  "cardTeam": "Inter Miami",
  "cardCategory": "LEGENDARIO",
  "cardType": "JUGADOR",
  "publisherUser": "68abc123def456",
  "publisherName": "Pepe Argento",
  "publisherAvatarId": "avatar_1",
  "status": "ACTIVE",
  "creationDate": "2026-04-01T10:00:00",
  "closeDate": "2026-04-02T10:00:00",
  "conditions": [
    { "type": "MIN_REPUTATION", "quantity": 4 },
    { "type": "MIN_CARD_COUNT", "quantity": 2 }
  ],
  "offers": [
    {
      "id": "bid_001",
      "bidder": "68def456abc123",
      "bidderId": "68def456abc123",
      "bidderName": "Moni Argento",
      "offeredItems": [
        { "cardId": "card_088", "cardNumber": 88, "cardDescription": "Kylian Mbappé - Francia", "amount": 1 }
      ],
      "status": "PENDING",
      "bidDate": "2026-04-01T15:00:00"
    }
  ],
  "bestOffer": null,
  "interestedUsers": []
}
```

> **Nota sobre referencias**: los campos `card`, `publisherUser` y `bidder` son `@DocumentReference` (apuntan a documentos en `cards` y `users` respectivamente). El resto de los campos `card*` y `publisher*`/`bidder*` son snapshots desnormalizados para evitar lookups.

#### Por qué embebemos las ofertas (`offers`) dentro de la subasta

Las ofertas no tienen vida propia: solo se consultan en el contexto de su subasta. Sin la subasta no significan nada. Por eso van como subdocumentos en lugar de una colección separada.

La contracara es que listar "las ofertas que hice yo en cualquier subasta" requiere recorrer todas las subastas y filtrar por `offers.bidderId` — en Mongo se resuelve con una aggregation con `$unwind`, no con un query name de Spring Data. Lo asumimos como trade-off válido: el caso "mis ofertas" se cubre con un endpoint específico que use `MongoTemplate`. Por eso cada oferta también guarda `bidderId` como snapshot plano además de la referencia `bidder` (la hidratación de `@DocumentReference` dentro de arrays embebidos no funciona bien, y el snapshot resuelve el problema).

#### Datos desnormalizados del publisher y bidders

Tanto el publisher de la subasta como cada bidder dentro de una oferta guardan un snapshot mínimo (`name`, `avatarId`). Mismo patrón que el de la sección de `users`: evita hacer un lookup al usuario en cada listado de subastas u ofertas. El `rating` no se snapshotea porque cambia con el tiempo (cuando se reciben nuevos feedbacks); cuando hace falta mostrarlo se lee del documento de usuario actual.

#### Condiciones (`conditions`)

Las condiciones son requisitos opcionales que el subastante define al crear la subasta para acotar quién puede ofertar. Una subasta puede no tener ninguna o tener varias. Tipos identificados:

- `MIN_REPUTATION`: rating mínimo del bidder.
- `MIN_EXCHANGES`: cantidad mínima de intercambios concretados que tiene que tener el bidder.
- `MIN_CARD_COUNT`: cantidad mínima de figuritas en la oferta.
- `MIN_CATEGORY`: categoría mínima de las figuritas ofrecidas.

Las modelamos como un **array de subdocumentos con un campo discriminador `type`** en lugar de tener un campo opcional por cada tipo de condición en el documento de la subasta. Esto cumple dos objetivos:

- Permite agregar nuevos tipos de condiciones sin modificar el schema del documento.
- Mantiene cohesión con el patrón Strategy que tenemos del lado del backend, donde cada tipo de condición resuelve su validación en su propia clase.

#### Estados

**Subasta** (`AuctionStatus`): `ACTIVE` / `AWARDED` / `CANCELLED`.

- `ACTIVE`: aún recibe ofertas.
- `AWARDED`: la subasta llegó a su `closeDate` y se adjudicó la mejor oferta vigente.
- `CANCELLED`: el subastante decidió no continuarla.

**Oferta** (`AuctionOfferStatus`): `PENDING` / `ACCEPTED` / `REJECTED` / `CANCELLED`.

- `PENDING`: oferta vigente.
- `ACCEPTED`: la oferta ganó la subasta.
- `REJECTED`: el subastante la rechazó.
- `CANCELLED`: el bidder la retiró antes del cierre.

#### Cierre automático por cron

En esta entrega la subasta llega a `AWARDED` por un único camino: al cumplirse el `closeDate`, el job `closeExpiredAuction` la cierra y se adjudica la mejor oferta vigente (`bestOffer`). El subastante puede marcar previamente cuál considera mejor oferta vía `PUT /auctions/{id}/offers/{offerId}/best`, pero esto solo guarda la preferencia — el cierre efectivo lo dispara el cron.

> Post-entrega se agregó un endpoint de **accept manual** que permite al publisher cerrar la subasta en cualquier momento sin esperar al cron. Ver `docs/Entrega_2.md > Cambios post-entrega`.

#### `bestOffer`

La idea es que la subasta apunte a la "mejor oferta" según un algoritmo todavía a definir — ponderando rating del bidder, rango de las figuritas, cantidad ofrecida, etc. Como ese algoritmo todavía no está cerrado, por ahora el `bestOffer` queda como el que el publisher marca explícitamente (o `null` mientras no marcó ninguna). Cuando se defina el algoritmo, se actualiza la lógica de adjudicación automática para que el cron use el resultado del algoritmo en lugar de depender del marcado manual.

### `publications`

Una publicación es un "posteo" abierto del usuario diciendo "disponibilizo esta figurita y quiero recibir propuestas". A diferencia de una subasta, no tiene fecha de cierre ni puja entre ofertantes — el publicante recibe propuestas individuales y las acepta o rechaza una a una.

```json
{
  "_id": "pub_001",
  "card": "card_042",
  "cardNumber": 42,
  "cardDescription": "Lionel Messi - Argentina",
  "cardCountry": "Argentina",
  "cardTeam": "Inter Miami",
  "cardCategory": "LEGENDARIO",
  "publisherUser": "68abc123def456",
  "publisherName": "Pepe Argento",
  "publisherAvatarId": "avatar_1",
  "initialCount": 3,
  "remainingCount": 3,
  "status": "ACTIVE",
  "creationDate": "2026-04-01T10:00:00"
}
```

> **Nota sobre referencias**: `card` y `publisherUser` son `@DocumentReference` a `cards` y `users` respectivamente. Los campos `card*` y `publisher*` desnormalizados son snapshots para evitar lookups en listados.

#### Por qué `proposals` es una colección aparte

A diferencia de `offers` en una subasta — que embebimos dentro de la subasta porque solo se consultan en ese contexto — las propuestas viven en su propia colección `proposals`. Las razones:

- **Doble pertenencia**: cada propuesta involucra al publicante y al proponente. Tiene un caso de uso explícito desde ambos lados ("propuestas que recibí" / "propuestas que envié"). Por eso conviene tenerla como entidad de primera clase.
- **Volumen no acotado**: una publicación puede recibir muchas propuestas, y embeberlas haría que la publicación crezca sin tope.

En las subastas, por contraste, el array de `offers` queda acotado por la duración del evento y solo se consulta en su contexto, así que el embedding compensa.

#### `initialCount` y `remainingCount`: múltiples unidades por publicación

La publicación admite **N unidades** (siguiendo la US1 del TP que pide "cantidad disponible"). Si un usuario tiene 5 Messi y crea una publicación con `initialCount: 3`, está disponibilizando 3 unidades para intercambio en esa publicación.

`remainingCount` lleva el contador de cuántas unidades de las publicadas todavía no se intercambiaron. Cada propuesta aceptada decrementa `remainingCount` por `requestedCount` (la cantidad pedida en esa propuesta); cuando llega a 0, la publicación pasa a `FINALIZED`.

#### Mecanismo de `compromisedCount` en la colección del usuario

Crear una publicación o una subasta **no toca el `quantity`** de la figurita en la colección, sino que **incrementa el `compromisedCount`** por la cantidad disponibilizada. La cantidad efectivamente disponible para nuevas operaciones es siempre:

```
disponible = quantity - compromisedCount
```

Ejemplo: el usuario tiene `quantity: 5` y `compromisedCount: 0` para Messi. Crea una publicación con `initialCount: 3` → `compromisedCount` pasa a 3. Le quedan 2 unidades libres para repartir como quiera: dos publicaciones de 1, una subasta de 1 + una publicación de 1, una publicación de 2, etc. No puede iniciar una operación que requiera más de las que tiene libres.

Cuando una propuesta se acepta, se libera la cantidad correspondiente: `compromisedCount` baja por `requestedCount` y `quantity` también (las figuritas se cedieron al proponente). Si la publicación se cancela con propuestas pendientes, se libera `compromisedCount` por todas las unidades que quedaban (`remainingCount`).

#### Estados

`ACTIVE` / `FINALIZED` / `CANCELLED`.

- `ACTIVE`: recibiendo propuestas. Quedan unidades disponibles (`remainingCount > 0`).
- `FINALIZED`: se aceptaron propuestas hasta que `remainingCount` llegó a 0. Se generaron los intercambios correspondientes.
- `CANCELLED`: el publicante decidió retirarla. Todas las propuestas pendientes asociadas se cancelan automáticamente y se libera el `compromisedCount` correspondiente al `remainingCount` de la publicación.

#### Datos desnormalizados del publisher

Igual que en `auctions` — snapshot mínimo (`publisherName`, `publisherAvatarId`) para mostrar la publicación en listados sin hacer lookups al usuario.

### `proposals`

Una propuesta es lo que un usuario genera para obtener una o más unidades de algo publicado. Encuentra una publicación que le interesa, ofrece **N figuritas de su propia colección** a cambio de **M unidades** de la figurita publicada, y queda a la espera de que el publicante la acepte, la rechace, o de que la publicación finalice por otra razón.

```json
{
  "_id": "prop_007",
  "publication": "pub_001",
  "proposerUser": "68def456abc123",
  "receiver": "68abc123def456",
  "cards": [
    "card_088",
    "card_133"
  ],
  "requestedCount": 1,
  "status": "PENDING",
  "creationDate": "2026-04-10T14:00:00"
}
```

> **Nota sobre referencias**: `publication`, `proposerUser`, `receiver` y cada elemento de `cards` son `@DocumentReference` a las colecciones correspondientes (`publications`, `users`, `cards`). El detalle de la publicación destino, del proponente, del receptor y de las figuritas ofrecidas se obtiene siguiendo esas referencias — el mapper del backend arma el DTO de respuesta con los campos desnormalizados que necesite la vista.

#### Por qué colección aparte (recap)

Ya quedó argumentado en la sección de `publications`: las propuestas tienen doble pertenencia (proponente + publicante) y volumen no acotado por publicación. Por eso viven como entidad de primera clase, no como subdocs.

#### Cuántas unidades pide una propuesta: `requestedCount`

Cada propuesta tiene un campo `requestedCount` que indica cuántas unidades de la figurita publicada quiere el proponente. Puede valer entre `1` y `publication.remainingCount`. Esto permite que un mismo proponente solicite varias unidades en una sola propuesta, en lugar de tener que crear N propuestas separadas.

Si la publicación tiene `initialCount: 3` y un proponente envía una propuesta con `requestedCount: 2`, al aceptarse esa propuesta el `remainingCount` baja en 2. La publicación pasa a `FINALIZED` cuando el `remainingCount` llega a 0 — eso puede ocurrir en una sola aceptación, en varias aceptaciones parciales, o por una combinación.

> **Nota a futuro**: una iteración posterior podría incorporar un campo en la propuesta que distinga "quiero exactamente M unidades" de "quiero todo lo que quede disponible". Por ahora `requestedCount` es siempre un número fijo.

#### Cómo se comprometen las figuritas ofrecidas

Crear una propuesta funciona igual que crear una publicación o subasta desde el lado del que ofrece figuritas: cada figurita en `cards` incrementa el `compromisedCount` del proponente en su colección por 1 (las repeticiones cuentan: si el bidder ofrece dos veces el mismo `cardId`, ese cardId suma 2 al `compromisedCount`). Mientras la propuesta esté `PENDING`, esas figuritas no se pueden ofrecer en otra propuesta ni publicar/subastar. La mecánica detallada está descrita en la sección de `publications`.

#### Estados y transiciones

`PENDING` / `ACCEPTED` / `REJECTED` / `CANCELLED`.

| Transición | Qué la dispara | Efecto sobre `compromisedCount` del proponente |
|---|---|---|
| `PENDING` → `ACCEPTED` | El publicante acepta esta propuesta. | Las unidades comprometidas se transfieren al publicante (se descuentan del `quantity` y se libera el `compromisedCount`). |
| `PENDING` → `REJECTED` | El publicante la rechaza explícitamente, o la publicación llegó a `remainingCount: 0` por otras propuestas aceptadas. | Se libera el `compromisedCount`. |
| `PENDING` → `CANCELLED` | El proponente la retira, o la publicación fue cancelada por el publicante (cascada). | Se libera el `compromisedCount`. |

La diferencia entre `REJECTED` y `CANCELLED` queda como un audit trail útil: `REJECTED` implica que el publicante (o la dinámica de la publicación) descartó la propuesta; `CANCELLED` implica que la decisión vino del lado del proponente o que el flujo entero fue cancelado.

#### Datos desnormalizados

A diferencia de `auctions`, la propuesta no guarda snapshots desnormalizados de `proposerUser`, `receiver` ni de las cards ofrecidas — usa exclusivamente `@DocumentReference`. El mapper del backend resuelve los lookups al armar el DTO de salida para las vistas de "propuestas recibidas" y "propuestas enviadas".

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
  "cardsFromA": [
    { "cardId": "card_042", "number": 42, "description": "Lionel Messi - Argentina", "country": "Argentina", "team": "Inter Miami", "category": "LEGENDARIO" }
  ],
  "cardsFromB": [
    { "cardId": "card_088", "number": 88, "description": "Kylian Mbappé - Francia", "country": "Francia", "team": "Real Madrid", "category": "LEGENDARIO" }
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

- `userA` y `userB`: snapshot con `userId`, `name` y `avatarId`. **No incluimos `rating`** porque cambia con el tiempo y queremos que el snapshot histórico no se desactualice — el rating se busca del documento de usuario actual si hace falta.
- `cardsFromA` y `cardsFromB`: lo que cada parte cedió, con los campos del catálogo desnormalizados (`number`, `description`, `country`, `team`, `category`).

Con esto, listar los intercambios de un usuario se hace con una sola query a `exchanges` — no hace falta ir a `users` ni a `cards` para renderizar la vista.

#### Convención de slots

`userA` es siempre el publisher original (quien cedió la figurita publicada o subastada); `userB` es el otro lado (proposer en propuestas, winner en subastas). Esta convención facilita la lectura del histórico y unifica el modelo entre los dos tipos de origen.

#### Estados

`CONCRETADO`. Por ahora es el único estado: un intercambio se crea ya en estado terminal — si el documento existe, la operación se ejecutó. `DISPUTADO` queda como posible estado futuro si se incorpora un flujo de reclamo, pero hoy está fuera del alcance.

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

### `notifications`

Cada notification es un mensaje persistente dirigido a un usuario, generado por el backend a partir de un evento del sistema (una card que el usuario buscaba apareció en una publicación/subasta, una subasta a la que se suscribió está por cerrar, etc.). Las consume el FE en la pantalla de notificaciones y se marcan como leídas cuando el usuario las abre.

```json
{
  "_id": "notif_001",
  "receiverId": "68abc123def456",
  "type": "AUCTION_ENDING_SOON",
  "status": "UNREAD",
  "referenceId": "sub_001",
  "message": null,
  "creationDate": "2026-04-01T08:00:00"
}
```

#### Por qué colección propia y no embebida en `users`

Las notifications de un usuario podrían modelarse como subdocumentos en `users.notifications`, pero descartamos ese enfoque:

- **Volumen no acotado.** Un usuario activo puede recibir muchas notifications a lo largo del tiempo. Embeberlas crecería sin tope dentro del documento del usuario y abriría el riesgo de exceder los 16 MB de Mongo. Las soluciones típicas (capear por cantidad, TTL, etc.) las terminamos asumiendo igual del lado de la colección propia.
- **Generación por eventos asincrónicos.** Las notifications nacen de eventos disparados por otros services (`CardAvailableEvent` desde `PublicationService` / `AuctionService`) y de un cron (`AuctionNotificationGenerator.checkEndingAuctions`). Tenerlas como entidad de primera clase permite que el `NotificationService` las cree con un simple `notificationRepository.save(...)` sin tener que cargar el documento del usuario receptor.
- **Query natural por receptor + estado.** Las consultas son `notifications del user X en estado UNREAD` o `todas las notifications del user X`. Se resuelven directo con un filtro sobre la colección sin levantar el documento del user.

#### `referenceId` — link al recurso que la disparó

Cada notification apunta al recurso que la originó vía `referenceId`. La interpretación depende del `type`:

- `WANTED_CARD_AVAILABLE_IN_PUBLICATION` / `WANTED_CARD_AVAILABLE_IN_AUCTION` → `referenceId` es el id de la publication/auction donde apareció la card.
- `AUCTION_ENDING_SOON` → `referenceId` es el id de la auction que está por cerrar.

El FE puede usar el `type` + `referenceId` para construir un link clickeable directo al recurso correspondiente.

#### `message` nullable

El backend no genera mensajes pre-armados: hoy `message` queda en `null` para todas las notifications y el FE arma el copy a partir del `type` + `referenceId` (resolver el nombre de la card / publicación / subasta). Dejamos el campo en el modelo por si en el futuro queremos persistir mensajes custom (notifications administrativas, mensajes del sistema, etc.) — esos sí necesitarían texto literal.

#### Estados (`NotificationStatus`)

`UNREAD` / `READ`.

- `UNREAD`: estado inicial al crearse. Cuenta para el badge del header del FE.
- `READ`: marcada como leída por el usuario, vía `PUT /api/users/{userId}/notifications/read` (marca todas las del user a la vez).

No hay estado "borrada": una vez leída se sigue mostrando en el listado completo. Borrado/archivado queda como decisión futura si el volumen lo justifica.

#### Cómo se generan

Dos caminos:

- **`NotificationService.handleCardAvailableEvent`** (event listener `@Async`): se dispara cuando se crea una publication o auction nueva. Levanta los users que tienen la card como missing (`userRepository.findUsersSeekingCard`, que ya excluye admin) y crea una notification para cada uno.
- **`AuctionNotificationGenerator.checkEndingAuctions`** (cron): cada cierto intervalo busca auctions activas cuyo `closeDate` cae en las próximas 2 horas y crea una notification por cada user en `auction.interestedUsers`.

#### Tipos (`NotificationType`)

Hoy:

- `WANTED_CARD_AVAILABLE_IN_PUBLICATION` — una card que el user buscaba apareció en una publication.
- `WANTED_CARD_AVAILABLE_IN_AUCTION` — idem en una auction.
- `AUCTION_ENDING_SOON` — una auction a la que el user se suscribió como `interested` está por cerrar.

Sumar nuevos tipos requiere agregar el valor al enum + un trigger (event listener o cron). No hay schema migration necesario.

## Pendiente: modelo de `suscriptions`

Hoy el "me interesa este recurso" del usuario está fragmentado en cada entidad:

- `Auction.interestedUsers` — array embebido de `User` en cada subasta. Lo popula `POST /api/auctions/{id}/interested` y lo consume el cron `AuctionNotificationGenerator` para mandar la notification de "subasta por cerrar".
- Para `publications` y `users` no hay equivalente — si en el futuro el FE quiere "seguir a este publicante" o "avisame si esta publi cambia", no existe el modelo.

**Plan a futuro**: centralizar en una colección `suscriptions` con shape genérico:

```json
{
  "_id": "sub_xxx",
  "userId": "68abc123def456",
  "resourceType": "AUCTION" | "PUBLICATION" | "USER",
  "resourceId": "sub_001",
  "createdAt": "2026-04-01T10:00:00"
}
```

Razones para hacerlo:

- **Modelo único** para "me interesa X" en lugar de duplicar el patrón en cada entidad nueva (cada recurso suscribible requiere agregar su propio array y los endpoints `/interested`).
- **Query natural por usuario**: "todas las suscripciones de Pepe" sale con un filtro sobre la colección. Hoy, para listar "las subastas que Pepe sigue" hay que recorrer todas las subastas filtrando por `interestedUsers`.
- **Habilita nuevos tipos sin schema migration**: para sumar "suscribirse a un user" (recibir notifications cuando publica algo nuevo) solo se agrega un valor al enum `resourceType` — no requiere tocar entities existentes.
- **Centraliza la lógica de notifications**: el `NotificationService` consultaría una sola colección en lugar de levantar `Auction.interestedUsers` (y, eventualmente, `Publication.interestedUsers`, `User.followers`, etc.).

**Por qué no se hizo en Entrega 3**: el único caso de uso vivo (notification de subasta por cerrar) se cubre con `Auction.interestedUsers`. Migrar requiere endpoints nuevos (`POST /api/suscriptions`, `DELETE /api/suscriptions/{id}`, `GET /api/users/{id}/suscriptions`) y tocar el cron. Queda como refactor para cuando aparezca el segundo o tercer caso de uso ("seguir publicación", "seguir usuario").
