# Stack tecnológico

| Tecnología | Versión | Por qué |
| -- | -- | -- |
| Java | 21 | Runtime y target de compilación del proyecto Maven |
| Spring Boot | 4.0.5 | Framework principal: arranque, controladores REST, DI, scheduling, transacciones |
| Spring WebMVC | (starter) | API HTTP con `@RestController`, `ResponseEntity`, `@RequestMapping` |
| Spring Data MongoDB | (starter) | Persistencia declarativa sobre MongoDB con `MongoRepository` + `MongoTemplate` para queries custom |
| MongoDB | 7 | Base NoSQL principal. Corre como **replica set** (`--replSet rs0`) para soportar transacciones multi-documento. Conexión vía `?directConnection=true` |
| spring-retry | 2.0.11 | `@Retryable` en operaciones críticas para mitigar conflictos de optimistic locking (`OptimisticLockingFailureException` + `DataIntegrityViolationException` por WriteConflicts de Mongo) |
| spring-aspects | (starter) | Soporte AOP requerido por `spring-retry` |
| jjwt | 0.12.6 | Generación y validación de JWTs (`jjwt-api`, `jjwt-impl`, `jjwt-jackson`) |
| spring-security-crypto | (starter) | BCrypt para hashear passwords |
| Hibernate Validator (Jakarta Validation) | (via `spring-boot-starter-validation`) | `@Valid`, `@NotBlank`, `@Min`, `@Max`, `@Size` en DTOs |
| Lombok | (optional) | Reduce boilerplate en entidades y DTOs (`@Getter`, `@AllArgsConstructor`, `@Builder`) |
| Spring Boot Test + MockMvc | test | Tests de integración con `@SpringBootTest` + `@AutoConfigureMockMvc` apuntando a una base Mongo aparte (`tacs_test_db`) |
| Documentación de API | manual | No hay Swagger/OpenAPI. La doc viva está en la wiki ([api.md](api.md)) |

# Estructura general

- `controllers` — controladores REST por dominio: `AuthController`, `UsersController`, `CardsController`, `PublicationsController`, `ProposalsController`, `AuctionsController`, `ExchangesController`, `StatisticsController`. Reciben HTTP, delegan a servicios.
- `services` — lógica de negocio y reglas de dominio. Cada servicio encapsula un flujo de uso: `AuthService`, `UserService`, `CardService`, `PublicationService`, `ProposalService`, `AuctionService`, `ExchangeService`, `NotificationService`, `StatisticsService`, `ProfileService`.
- `repositories` — interfaces Spring Data MongoDB que representan la frontera de persistencia, más implementaciones custom en `repositories/impl` para queries con `MongoTemplate`.
- `entities` — documentos Mongo del modelo del dominio (`User`, `Card`, `TradePublication`, `TradeProposal`, `Auction`, `Exchange`, `Notification`) con subdocumentos embebidos (`CollectionCard`, `MissingCard`, `AuctionOffer`, `Feedback`, `Suggestion`), además de DTOs de entrada/salida bajo `entities/dto`.
- `exceptions` — errores de dominio (`CustomException` + subclases) y `GlobalExceptionAdvice` que normaliza respuestas HTTP a `ApiError`.
- `config` — infraestructura cross-cutting:
  - `JwtAuthenticationFilter` valida el header `Authorization: Bearer <token>` e inyecta `userId` y `role` como request attributes.
  - `RequiresRole` — anotación de método para gatear endpoints por rol.
  - `RoleInterceptor` — interceptor Spring que aplica `@RequiresRole` y bloquea con `403` si no se cumple.
  - `WebConfig` — aplica el prefijo `/api` globalmente a todos los `@RestController` (en lugar de repetir `@RequestMapping("/api/...")` en cada controller) y registra el `RoleInterceptor`.
- `scheduled` — tareas periódicas:
  - `SuggestionGenerator` — regenera sugerencias de intercambio para todos los users.
  - `AuctionCloser` — cierra subastas vencidas (acepta `bestOffer` o cancela si no hay ofertas).
  - `AuctionNotificationGenerator` — genera notifications a usuarios `interestedUsers` de subastas que cierran en las próximas 2hs.
- `seed` — `seed.js` con catálogo de 500 figuritas + usuarios de prueba (Pepe, Moni, admin, Dardo), idempotente. Lo corre el servicio `mongo-seed` del compose.
- `resources` — `application.properties` con conexión a MongoDB y JWT.

La organización está orientada al dominio: cada carpeta agrupa una capa relevante para el flujo de negocio, no filtros por tipo de archivo aislados del dominio.

# Capas principales

| Capa | Responsabilidad |
| -- | -- |
| Routes | Exponer rutas HTTP y mapear parámetros, query y body hacia controladores. |
| Controllers | Transformar la entrada HTTP a llamadas de servicio, devolver DTOs y mensajes planos; no contienen reglas de negocio. |
| Services | Implementar reglas de negocio, validaciones de dominio y orquestar repositorios/entidades. |
| Repositories / Persistence | Gestionar acceso a MongoDB vía Spring Data; queries custom con `MongoTemplate` cuando hace falta. |
| Middlewares | Filter de JWT (`JwtAuthenticationFilter`) + handler global de errores (`GlobalExceptionAdvice`). |
| Validation | Bean Validation (`@Valid` en controllers, `@NotBlank`, `@Min`, `@Max` en DTOs) + validaciones de invariantes de dominio dentro de entities/services. |
| Authentication / Authorization | JWT stateless: el filter valida el header `Authorization: Bearer <token>` e inyecta `userId` y `role` como request attributes para que los controladores los lean con `@RequestAttribute`. |

# Autenticación y autorización

**Login único** en `POST /api/auth/login` (`AuthController` → `AuthService`): valida credenciales contra Mongo, emite un JWT con `subject=userId` y claims `email` + `role`. El shape del response (`LoginResponseDto`) es idéntico tanto para usuarios USER como ADMIN — la diferencia está en el claim `role` del token. Los tokens se firman con `jwt.secret` y expiran según `jwt.expiration`.

**No existe** un endpoint `/auth/admin/login` separado. El admin es un `User` más en Mongo con `role: ADMIN` (se siembra en `seed.js`). Esto elimina la necesidad de almacenar dos tokens distintos del lado del cliente.

**Filtro `JwtAuthenticationFilter`** intercepta toda request, valida el header `Authorization: Bearer <token>` (omite `OPTIONS` y rutas públicas) y, si el token es válido, coloca `request.setAttribute("userId", ...)` y `request.setAttribute("role", ...)` para que los controladores los lean con `@RequestAttribute("userId")`.

**Autorización por rol**: anotación `@RequiresRole("ADMIN")` aplicable a métodos de controller; el `RoleInterceptor` la verifica contra el claim `role` del JWT y devuelve `403 Forbidden` si no se cumple. Hoy se aplica en `GET /api/users` y `GET /api/statistics/most-wanted-cards`.

**Endpoints públicos** (no requieren JWT): `POST /api/auth/login`, `POST /api/auth/register`, `POST /api/auth/logout`.

TODOs:

- Guardar `jwt.secret` en un secret manager o variables de entorno seguras (hoy hay un default de dev que no debería ir a producción).
- Implementar revocación de tokens o lista negra si se requiere logout efectivo (hoy es no-op del lado del server por ser JWT stateless).
- Considerar `refresh tokens` si se quiere reducir la expiración del access token sin obligar a re-login frecuente.

# Manejo de errores

Todos los errores devuelven un body `ApiError` con shape uniforme `{ status, error, message, timestamp }`.

- **`CustomException`** es la superclase del dominio. Cada subclase fija su `HttpStatus` en el constructor.
- **Subclases concretas en uso**: `BadInputException` (400), `ConflictException` (409), `NotFoundException` (404), `ForbiddenException` (403), `UnprocessableException` (422), `UserNotFoundException` (404), `MissingCardException` (404), `InsufficientCardException` (409), `NoAvailableSlotsException` (409, extiende `ConflictException`), `AuctionClosedException` (409), `OfferNotFoundException` (404), `OfferAlreadyProcessedException` (409), `OfferAlreadyRejectedException` (409), `ProposalNotInPublicationException` (400, extiende `BadInputException`).
- **`GlobalExceptionAdvice`** (4 handlers, todos devuelven `ApiError`):
  1. `CustomException` → status del subtipo + mensaje original.
  2. `MethodArgumentNotValidException` (fallos de `@Valid` en DTOs) → `400` con `message` concatenado tipo `"Datos inválidos: email: must not be blank, password: must not be blank"`. La UX detallada de validación vive en el FE; esto es defensa en profundidad para clientes no-FE (curl, Postman) o bugs del FE.
  3. `OptimisticLockingFailureException` → `409` con `"El recurso fue modificado por otra operación. Por favor reintentá."`. Se dispara cuando dos transacciones concurrentes chocan y los `@Retryable` (3 intentos con backoff exponencial) ya agotaron sus reintentos.
  4. Catch-all `Exception` → `500` con `"An unexpected error occurred"`. Se loguea como `error` con stacktrace; el cliente nunca ve el detalle.

La capa de controller no maneja errores específicos: confía en el `RestControllerAdvice` global y se limita a propagar las excepciones declaradas en su signature.

# Configuración e infraestructura

La configuración está centralizada en `application.properties` y se sobreescribe vía variables de entorno:

- `spring.data.mongodb.uri=${SPRING_DATA_MONGODB_URI:mongodb://localhost:27018/?directConnection=true}` — URI de conexión. El `?directConnection=true` es necesario para conectar a un nodo de replica set sin que el driver intente descubrir el resto del cluster.
- `spring.data.mongodb.database=${MONGO_DATABASE:tacs_db}` — base por defecto.
- `spring.data.mongodb.auto-index-creation=true` — crea índices automáticamente al arranque a partir de las anotaciones `@Indexed` / `@CompoundIndex` en las entities.
- `jwt.secret=${JWT_SECRET:...}` — secret para firmar JWTs. El default es de dev; hay TODO de moverlo a secret manager.
- `jwt.expiration=${JWT_EXPIRATION:31536000000}` — vida útil del token en ms.
- `server.error.include-message=always` — permite que el `message` de las excepciones llegue al cliente.

> No hay propiedades `admin.email` / `admin.password`. Desde la unificación del login, el admin es un `User` más en Mongo con `role: ADMIN` (ver `seed.js`).

## MongoDB en modo replica set

El BE requiere que Mongo corra como replica set (`--replSet rs0`) porque usa `@Transactional` para garantizar atomicidad en operaciones multi-documento (aceptar propuesta = transferir cards + actualizar publication + crear Exchange).

El `docker-compose.yml` levanta el cluster con tres servicios:
1. `mongo` — `mongod --replSet rs0 --bind_ip_all` con healthcheck via `mongosh ping`.
2. `mongo-init` — corre `rs.initiate(...)` una vez al arranque y espera a que el nodo sea primary.
3. `mongo-seed` — corre `seed/seed.js` con el catálogo de figuritas + usuarios de prueba.

Para correr local sin Docker hay instrucciones equivalentes en el README (bash y PowerShell).

## Concurrencia: optimistic locking + retry

Las entidades `User`, `TradePublication` y `Auction` tienen un campo `@Version private Long version` que Spring Data Mongo usa para detectar escrituras concurrentes. Si dos transacciones intentan actualizar el mismo documento, la segunda recibe `OptimisticLockingFailureException`.

Para tolerar el caso típico (dos usuarios ofertando al mismo tiempo en la misma subasta, por ejemplo), los 15 métodos críticos de los services llevan `@Retryable(retryFor = {OptimisticLockingFailureException.class, DataIntegrityViolationException.class}, maxAttempts = 3, backoff = @Backoff(delay = 50, multiplier = 2))`. Si después de 3 intentos sigue chocando, el handler del `GlobalExceptionAdvice` devuelve `409` al cliente.

> **Migración para datos pre-existentes**: documentos creados antes del agregado de `@Version` se hidratan con `version = null` y Spring Data los trata como entities nuevas en el siguiente `save()`, disparando `DuplicateKeyException`. El `seed.js` corre un backfill idempotente al final que setea `version = 0` en `users`, `publications` y `auctions` faltantes.

## Logging

Configuración estándar de Spring Boot. `org.springframework.data.mongodb` en `DEBUG` para facilitar la depuración de queries.

# Testing

Suite de integración con `@SpringBootTest` + `@AutoConfigureMockMvc` apuntando a una base Mongo separada (`tacs_test_db` en `localhost:27018`, mismo nodo que dev pero base distinta para aislamiento). El catálogo de figuritas se siembra desde `src/test/resources/catalog.json` en el `@BeforeEach` y se limpian todas las colecciones entre tests.

`IntegrationTestBase` provee helpers comunes (registro/login, agregar a la colección, publicar, proponer, aceptar, etc.) para evitar duplicación entre suites.

**Snapshot al tag actual**: **107 casos `@Test` en 14 clases** (sube desde ~36 de Entrega 2). Detalle del foco de cada suite en [api.md → Cobertura de tests](api.md#cobertura-de-tests).

Tests destacados:
- `ConcurrencyTests` — dos placeBid y dos acceptProposal simultáneos sobre el mismo recurso, validan que el optimistic locking + retry resuelve sin perder operaciones.
- `ValidationErrorShapeTests` — confirma que los errores de validación de `@Valid` devuelven `ApiError` (no `Map<String, String>` como antes).
- `AuthMongoTests` — login de user y admin, verifica claim `role` en el JWT.

# Rutas de la API

El detalle completo del contrato HTTP (paths, métodos, bodies, status codes, notas) vive en [api.md](api.md). Esta página de arquitectura se mantiene enfocada en decisiones de diseño y estructura — el contrato es la fuente de verdad de los endpoints y se actualiza con cada cambio del BE.

Controllers actuales (`src/main/java/com/tacs/tp1c2026/controllers/`):

- `AuthController` (`/api/auth`) — login unificado, register, logout
- `UsersController` (`/api/users`) — perfil, colección, faltantes, sugerencias, notifications
- `CardsController` (`/api/cards`) — catálogo y búsqueda
- `PublicationsController` (`/api/publications`) — publicaciones de intercambio
- `ProposalsController` (`/api/proposals`) — propuestas sobre publicaciones
- `AuctionsController` (`/api/auctions`) — subastas, ofertas, accept manual
- `ExchangesController` (`/api/exchanges`) — histórico inmutable + feedback
- `StatisticsController` (`/api/statistics`) — métricas admin

