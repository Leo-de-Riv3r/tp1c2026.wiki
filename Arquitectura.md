Decisiones de diseño y estructura transversal del backend. El detalle de cada recurso — sus endpoints HTTP **y** cómo se persiste — vive en su propia página ([Auth](Auth), [Users](Users), [Auctions](Auctions), etc.). Las convenciones de API compartidas están en [Convenciones de la API](API-Convenciones) y la visión general del modelo (mapa de colecciones y criterios de embedding) en [Modelo de datos](Modelo-de-datos).

## Stack tecnológico

| Tecnología | Versión | Por qué |
| -- | -- | -- |
| Java | 21 | Runtime y target de compilación del proyecto Maven |
| Spring Boot | 4.0.5 | Framework principal: arranque, controladores REST, DI, scheduling, transacciones, cache |
| Spring WebMVC | (starter) | API HTTP con `@RestController`, `ResponseEntity`, `@RequestMapping` |
| Spring Data MongoDB | (starter) | Persistencia declarativa con `MongoRepository` + `MongoTemplate` para queries custom |
| MongoDB | 7.0 | Base NoSQL principal (imagen `mongo:7.0`). Corre como **replica set** (`--replSet rs0`) para soportar transacciones multi-documento |
| spring-retry | 2.0.11 | `@Retryable` en operaciones críticas para mitigar conflictos de optimistic locking |
| spring-aspects | (starter) | Soporte AOP requerido por `spring-retry` |
| spring-security-crypto | (starter) | BCrypt para hashear passwords |
| Hibernate Validator (Jakarta Validation) | (via `spring-boot-starter-validation`) | `@Valid`, `@NotBlank`, `@Min`, `@Max`, `@Size` en DTOs |
| Lombok | (optional) | Reduce boilerplate en entidades y DTOs |
| Spring Boot Test + MockMvc | test | Tests de integración con `@SpringBootTest` + `@AutoConfigureMockMvc` contra una base Mongo aparte |

No hay Swagger/OpenAPI: la documentación viva del contrato son las páginas de [API](API-Convenciones).

## Organización del código

La estructura está orientada al dominio: cada carpeta agrupa una capa relevante para el flujo de negocio.

- **`controllers`** — controladores REST por dominio: `AuthController`, `UsersController`, `CardsController`, `PublicationsController`, `ProposalsController`, `AuctionsController`, `ExchangesController`, `MatchesController` (bonus: próximos partidos del Mundial) y los controllers admin (`AdminStatsController`, `AdminSettingsController`, `AdminBroadcastController`). Reciben HTTP y delegan a servicios. No hay `SuggestionsController` ni `NotificationsController`: las sugerencias y las notifications son del usuario y se sirven desde `UsersController` (`/users/{id}/suggestions`, `/users/{id}/notifications`).
- **`services`** — lógica de negocio y reglas de dominio. Cada servicio encapsula un flujo: `AuthService`, `SessionService`, `UserService`, `CardService`, `PublicationService`, `ProposalService`, `AuctionService`, `ExchangeService`, `NotificationService`, `StatisticsService`, `ProfileService`, `UpcomingMatchesService` (bonus API-Football).
- **`repositories`** — interfaces Spring Data MongoDB, más implementaciones custom en `repositories/impl` para queries con `MongoTemplate`.
- **`entities`** — documentos Mongo del dominio (`User`, `Card`, `TradePublication`, `TradeProposal`, `Auction`, `Exchange`, `Session`) con subdocumentos embebidos (`CollectionCard`, `MissingCard`, `Suggestion`, `UserNotification`, `AuctionOffer`, `Feedback`), más DTOs bajo `entities/dto`.
- **`exceptions`** — errores de dominio (`CustomException` + subclases) y `GlobalExceptionAdvice` que normaliza respuestas a `ApiError`.
- **`config`** — infraestructura cross-cutting (filtro de auth, interceptors de autorización, registro MVC, cache). Detalle abajo.
- **`scheduled`** — tareas periódicas: `AuctionCloser` (cierra subastas vencidas), `SuggestionGenerator` (regenera sugerencias de intercambio), `AuctionNotificationGenerator` (notifica a los interesados en subastas que cierran pronto), `StatsSnapshotGenerator` (snapshots diarios para las curvas del dashboard admin) y `UpcomingMatchesGenerator` (refresca a diario el cache de próximos partidos del bonus API-Football).
- **`seed`** — `seed.js` (catálogo + usuarios de prueba, idempotente). Lo corre el servicio `mongo-seed` del compose. Los usuarios base quedan solo con figuritas (colección + faltantes); el resto de la actividad se crea a mano desde el FE.

### Capas

| Capa | Responsabilidad |
| -- | -- |
| Controllers | Transformar la entrada HTTP a llamadas de servicio y devolver DTOs; no contienen reglas de negocio. |
| Services | Reglas de negocio, validaciones de dominio, orquestación de repositorios/entidades, transaccionalidad. |
| Repositories | Acceso a MongoDB vía Spring Data; queries custom con `MongoTemplate` cuando hace falta. |
| Infra (`config`) | Filtro de sesión, interceptors de autorización, prefijo `/api`, cache, escritura uniforme de `ApiError`. |
| Validation | Bean Validation en controllers/DTOs + invariantes de dominio dentro de entities/services. |

`WebConfig` aplica el prefijo `/api` globalmente a todos los `@RestController` (vía `configurePathMatch`) en lugar de repetirlo en cada controller, y registra los tres interceptors de autorización.

### Modelo de dominio: entidades ricas

Para mutar el estado de un recurso hay dos enfoques posibles: el **anémico** (la entidad es solo datos y el service hace todas las mutaciones) y el de **dominio rico** (la entidad encapsula sus propias transiciones e invariantes). Los **combinamos**:

- **La entidad es dueña de sus invariantes locales.** Las reglas que solo dependen del estado interno de un documento viven como métodos de la entidad, no del service. Ejemplos en `User`: `addToCollection` (incrementa o crea la entry y limpia la card de `missingCards` para mantener la invariante "una card no está en colección y como faltante a la vez"), `releaseAndDecrement` (libera el `compromisedCount` y descuenta `quantity` tras un trade), `receiveNotification` (encola con tope y desalojo FIFO). El `CollectionCard` maneja su propio `compromise`/`release`/`decrement`.
- **El service orquesta lo cross-entidad.** Lo que toca varios documentos a la vez (aceptar propuesta = transferir cards entre dos users + actualizar la publication + crear el Exchange), la transaccionalidad (`@Transactional`), los retries y la persistencia (`save`) viven en el service.

El criterio: si una regla se puede responder mirando un solo documento, va en la entidad — así no se duplica ni se olvida cuando aparece un flujo nuevo que toca ese recurso. Si necesita coordinar varios, va en el service.

El profe nos había marcado el riesgo simétrico de los campos derivados precalculados (como `rating` o `exchangesAmount`): al estar guardados en vez de calcularse en lectura, hay que acordarse de actualizarlos cada vez que se suma una operación que los afecte. Parte de por qué centralizamos las mutaciones de cada recurso en su entidad es justamente eso — que un olvido no derive en un campo desactualizado. Ver [Users](Users).

## Autenticación — sesiones server-side

La autenticación es por **sesión server-side en Mongo**, no por JWT stateless. El token que guarda el cliente es el **id opaco de una sesión** (un UUID), no un JWT firmado.

- **Login único** en `POST /api/auth/login` (`AuthController` → `AuthService`): valida email + password (BCrypt) contra `users` y crea una sesión vía `SessionService.create(userId, role)`. Devuelve `LoginResponseDto { token, user }`. `register` deja al user logueado con el mismo shape para evitar un segundo round-trip. El flujo es idéntico para USER y ADMIN; la diferencia es el `role` que queda guardado en la sesión.
- **`SessionService`** gestiona la colección `sessions`: cada sesión guarda `userId`, `role` y `expiresAt`. Da expiración (TTL), **sliding** (cada request vigente estira `expiresAt`) y **revocación** (logout borra el documento). El shape de la colección `sessions` y los endpoints de login/logout están en [Auth](Auth).
- **Filtro `SessionAuthenticationFilter`** intercepta toda request salvo `OPTIONS` y rutas públicas. Lee el header `Authorization: Bearer <token>`, llama a `SessionService.validateAndTouch(token)` y, si la sesión es válida, deja `userId` y `role` como request attributes para que los controllers los lean con `@RequestAttribute`. Si la sesión no existe o venció → `401`. Si el usuario de la sesión ya no existe en la base, borra la sesión y → `401`.
- **Endpoints públicos** (sin token): todo bajo `/api/auth` y `/actuator`.
- **Logout** (`POST /api/auth/logout`): revoca la sesión borrando el doc. Idempotente — `204` aunque el token no exista.

> El JWT quedó totalmente fuera: al migrar a sesiones se eliminaron las utilidades JWT de `AuthService`, el filtro pasó a llamarse `SessionAuthenticationFilter` y se quitaron las props `jwt.*`.

## Autorización

Tres interceptors registrados en `WebConfig`, todos guiados por anotaciones a nivel de método de controller y todos escriben `ApiError` ante el rechazo:

| Anotación | Interceptor | Qué verifica | Falla con |
| -- | -- | -- | -- |
| `@RequiresRole("ADMIN")` | `RoleInterceptor` | El `role` de la sesión coincide con el requerido. | `403` |
| `@RequiresOwnerOrAdmin` | `OwnerOrAdminInterceptor` | El `userId` de la sesión coincide con el id del recurso (path variable `id` por default, o query param con `source = QUERY`). ADMIN siempre bypassa. | `403` |
| `@ValidatesPathUser` | `UserValidationInterceptor` | Que el `userId` del path exista en la base antes de ejecutar el handler. | `404` |

Notas de comportamiento:

- **Patrón "los míos o, si sos admin, los de cualquiera"** (`@RequiresOwnerOrAdmin` con `source = QUERY`). Lo usan los listados que scopean datos a un usuario: `GET /exchanges?userId=`, `GET /auctions/offers?userId=`, y los search de auctions/publications/proposals. La regla:
  - Si **omitís** `userId` → el interceptor deja pasar y el controller defaultea al usuario de tu sesión. Ves *lo tuyo*.
  - Si **pasás** tu propio `userId` → igual, ves lo tuyo.
  - Si **pasás** el `userId` de otro y **no sos admin** → `403`.
  - Si sos **ADMIN** → podés pasar cualquier `userId` y ver lo de ese usuario.

  Es decir: los exchanges de un usuario los ve solo ese usuario (o un admin); omitir el param no abre el dato, solo significa "los míos".
- `@RequiresRole("ADMIN")` se usa en `GET /users` y en todos los endpoints de los controllers admin (`AdminStats`, `AdminSettings`, `AdminBroadcast`).
- `@RequiresOwnerOrAdmin` + `@ValidatesPathUser` suelen ir juntas en los endpoints `/users/{id}/...`: primero se valida que el usuario del path exista (`404` si no), luego que seas ese usuario o admin (`403` si no).

## Manejo de errores

Todos los errores devuelven un body `ApiError` con shape uniforme `{ status, error, message, timestamp }`.

- **`CustomException`** es la superclase del dominio; cada subclase fija su `HttpStatus`. Subclases en uso (una por status): `BadInputException` (400), `UnauthorizedException` (401), `ForbiddenException` (403), `NotFoundException` (404), `ConflictException` (409) y `UnprocessableException` (422). El dominio las lanza con un mensaje descriptivo en vez de derivar una clase por caso. El mapa completo está en [API · Convenciones](API-Convenciones).
- **`GlobalExceptionAdvice`** maneja:
  1. `CustomException` → status del subtipo + mensaje.
  2. `MethodArgumentNotValidException` (fallos de `@Valid`) → `400` con los campos inválidos concatenados. Es defensa en profundidad para clientes no-FE; la UX de validación detallada vive en el FE.
  3. `OptimisticLockingFailureException` → `409` (`"El recurso fue modificado por otra operación. Reintentá."`) cuando los `@Retryable` agotaron sus intentos.
  4. Catch-all `Exception` → `500` genérico (se loguea con stacktrace; el cliente nunca ve el detalle).

Los controllers no manejan errores específicos: propagan y confían en el advice global.

> Rechazos de los interceptors de auth (`401`/`403`/`404`) se escriben directamente con `ApiErrorResponseWriter`, no pasan por el advice, pero respetan el mismo shape `ApiError`.

## Concurrencia: replica set + optimistic locking + retry

El BE requiere Mongo como **replica set** (`--replSet rs0`) porque usa `@Transactional` para operaciones multi-documento (aceptar propuesta = transferir cards + actualizar publication + crear Exchange; cerrar subasta; etc.).

Las entidades con escrituras concurrentes frecuentes (`User`, `TradePublication`, `Auction`) tienen `@Version private Long version`. Si dos transacciones tocan el mismo documento, la segunda recibe `OptimisticLockingFailureException`. Para tolerar el caso típico (dos ofertas simultáneas sobre la misma subasta), los métodos críticos de los services llevan `@Retryable(retryFor = {OptimisticLockingFailureException, DataIntegrityViolationException}, maxAttempts = 3, backoff = @Backoff(delay = 50, multiplier = 2))`. Si tras 3 intentos sigue chocando, el advice global devuelve `409`.

> El load test encontró una race condition real en el login (`setLastLogin` + `save` bumpeaba `@Version` y agotaba los retries). Se resolvió **eliminando** `lastLogin` del `User` — el campo no se usaba en ningún endpoint. Ver [Entrega Final](Entrega-Final).

> **Migración de datos pre-`@Version`**: documentos creados antes de agregar el campo se hidratan con `version = null` y Spring los trata como nuevos en el siguiente `save()`, disparando `DuplicateKeyException`. `seed.js` corre un backfill idempotente que setea `version = 0` en docs sin el campo.

## Cache

`CacheConfig` habilita un cache in-memory con **Caffeine** (`@EnableCaching`) para las métricas caras del **dashboard de admin**: los top-N que se calculan con aggregations one-shot sobre varias colecciones (figurita más intercambiada, subasta con más ofertas, cartas más buscadas). TTL de 5 min por entrada (`expireAfterWrite`) y tope de 100 entradas — la primera consulta de la ventana golpea Mongo y las siguientes son instantáneas, así varios admins refrescando el dashboard disparan una sola query por ventana. **No cachea el catálogo.** Detalle en [Admin](Admin).

## Configuración e infraestructura

Centralizada en `application.properties` y sobrescribible por variables de entorno:

- `server.port=${PORT:8080}` — Render asigna el puerto vía `PORT`; local cae al 8080 del compose.
- `spring.mongodb.uri=${SPRING_MONGODB_URI}` — URI de conexión. Es una propiedad **custom** que la app lee vía `@Value` en `MongoConfig` (no el `spring.data.mongodb.uri` del auto-config).
- `spring.data.mongodb.auto-index-creation=false` — los índices **no** se crean solos desde las anotaciones; los que hacen falta se aseguran explícitamente (ej: el índice TTL de `sessions` lo crea `SessionService` en un `@PostConstruct`).
- `session.ttl=${SESSION_TTL:3600000}` — vida de la sesión en ms (default 1h), sliding.
- `server.error.include-message=always` — deja que el `message` de las excepciones llegue al cliente.
- `management.endpoints.web.exposure.include=health` + `management.endpoint.health.show-details=always` — Actuator solo expone health.
- `management.health.mongodb.enabled=false` — el `MongoHealthIndicator` es incompatible con Atlas M0 (intenta `hello` contra el db `local` y da false negative → Render mata el container). La app igual conecta bien para queries reales. Ver [Deploy en cloud](Deploy-en-cloud).
- `footballdata.key=${FOOTBALLDATA_KEY:}` — API key del **bonus** de próximos partidos (football-data.org); vacía por default → el refresh es no-op. La acompañan `footballdata.competition` (`WC`), `footballdata.next` (`5`) y `app.scheduled.upcomingMatches.cron` (04:30). Ver [Entrega Final](Entrega-Final).

El detalle de levantar Mongo como replica set (Docker y nativo) está en [Correr el proyecto](Correr-el-proyecto).

## Testing

Suite de integración con `@SpringBootTest` + `@AutoConfigureMockMvc` contra un **MongoDB efímero levantado con Testcontainers** (`TestcontainersMongoConfig`): cada corrida usa su propio contenedor aislado, sin depender de una Mongo local. El catálogo se siembra en el `@BeforeEach` y se limpian las colecciones entre tests. `IntegrationTestBase` centraliza el setup (registro/login, agregar a colección, publicar, proponer, aceptar) para evitar duplicación.

Tests destacados:
- `ConcurrencyTests` — dos ofertas y dos accept-proposal simultáneos sobre el mismo recurso; valida que optimistic locking + retry resuelve sin perder operaciones.
- `ValidationErrorShapeTests` — confirma que los fallos de `@Valid` devuelven `ApiError`.
- `AuthMongoTests` — login de user y admin, sesión emitida y `role` correcto.
- `AuctionBestOfferTest` — el algoritmo de selección automática de la mejor oferta al cerrar (rareza > cantidad > rating; las `conditions` promueven su dimensión).
