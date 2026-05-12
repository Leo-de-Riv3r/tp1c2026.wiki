# Stack tecnológico

| Tecnología | Versión | Por qué |
| -- | -- | -- |
| Java | 21 | Lenguaje del runtime del backend y requisito de compilación del proyecto Maven. |
| Spring Boot | 4.0.5 | Framework principal para arranque rápido, controladores REST, inyección de dependencias y scheduling. |
| Spring WebMVC | 4.0.5 | Exposición de API HTTP con `@RestController`, mapeo de rutas y soporte de `ResponseEntity`. |
| Spring Data JPA | 4.0.5 | Capa de persistencia declarativa sobre JPA para los repositorios del dominio. |
| H2 Database | runtime | Base de datos en memoria para desarrollo y pruebas, con consola habilitada en `/h2-console`. |
| Lombok | opcional | Reduce boilerplate en entidades y DTOs, aunque el proyecto usa explícitamente constructores y setters en varios lugares. |
| Spring Boot Test | test | Pruebas de integración con `@SpringBootTest`, `@AutoConfigureMockMvc` y `MockMvc` sobre H2. |
| Spring Scheduling | 4.0.5 | Tarea programada para regenerar sugerencias de intercambio con `GeneradorSugerencias`. |
| Documentación de API | no implementado | No hay herramienta de documentación automática como Swagger/OpenAPI en la versión actual. |
| Validación | no hay biblioteca dedicada | La validación se implementa manualmente en servicios con excepciones de dominio. |

# Estructura general

- `controllers` — controladores REST por dominio (`AuthController`, `UsersController`, `CardsController`, `PublicationsController`, `ProposalsController`, `AuctionsController`, `ExchangesController`) que reciben HTTP y delegan en servicios.
- `services` — lógica de negocio y reglas de dominio; cada servicio encapsula un flujo de uso (`AuthService`, `UserService`, `CardService`, `PublicationService`, `ProposalService`, `AuctionService`, `ExchangeService`).
- `repositories` — interfaces Spring Data MongoDB que representan la frontera de persistencia, más implementaciones custom en `repositories/impl` para queries con `MongoTemplate`.
- `entities` — documentos Mongo del modelo del dominio (`User`, `Card`, `TradePublication`, `TradeProposal`, `Auction`, `Exchange`) con subdocumentos embebidos (`CollectionCard`, `MissingCard`, `AuctionOffer`, `Feedback`), además de DTOs de entrada/salida bajo `entities/dto`.
- `exceptions` — errores de dominio y `GlobalExceptionAdvice` que normaliza respuestas HTTP.
- `config` — `JwtAuthenticationFilter`, `MongoConfig` y registro del filter en la cadena Spring.
- `scheduled` — tareas periódicas: `AuctionCloser`, `SubastaAlert`, `SuggestionGenerator`.
- `resources` — configuración de la conexión a MongoDB, JWT y admin.
- `CorsConfig` — bean global de CORS (hoy con `*`, ver TODOs).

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

Login y registro se exponen en `POST /auth` (`AuthController`): `AuthService` valida credenciales y emite JWTs cuyo subject es `userId` e incluyen los claims `email` y `role`; los tokens se firman con `jwt.secret` y expiran según `jwt.expiration`.

El filtro `JwtAuthenticationFilter` valida el header `Authorization: Bearer <token>` (omite `OPTIONS` y rutas públicas) y, si el token es válido, coloca `request.setAttribute("userId", ...)` y `request.setAttribute("role", ...)` para que los controladores los lean con `@RequestAttribute`. 

Los endpoints públicos son `POST /auth/login`, `POST /auth/register` y `POST /auth/admin/login`.

TODOs:

- Alinear `isPublicEndpoint` en `JwtAuthenticationFilter` con los mappings reales (`/auth`) o configurar `server.servlet.context-path=/api`.
- Restringir orígenes CORS en `CorsConfig` (eliminar `*` en producción).
- Reemplazar `admin.password` por `admin.password-hash` y documentar cómo generar el hash (BCrypt).
- Implementar revocación de tokens o lista negra si se requiere logout efectivo.
- Añadir comprobaciones de rol en endpoints administrativos (p. ej. validaciones explícitas usando `role`).
- Guardar `jwt.secret` en un secret manager o variables de entorno seguras.

# Manejo de errores

La estrategia de errores es:

- `CustomException` es la superclase del dominio. Cada subclase fija su `HttpStatus`.
- Subclases concretas en uso: `BadInputException`, `ConflictException`, `NotFoundException`, `UnauthorizedException`, `ForbiddenException`, `UnprocessableException`, `UserNotFoundException`, `MissingCardException`, `InsufficientCardException`, `NoAvailableSlotsException`, `AuctionClosedException`, `OfferNotFoundException`, `OfferAlreadyProcessedException`, `OfferAlreadyRejectedException`, `ProposalNotInPublicationException`
- `GlobalExceptionAdvice` intercepta `CustomException` y devuelve el mensaje con el `HttpStatus` específico (envuelto en `ApiError`)
- `MethodArgumentNotValidException` (validaciones de `@Valid` en el body) se mapea a `400` con un mapa de errores por campo
- Cualquier excepción no controlada cae en el handler genérico y devuelve `500 Error inesperado`

La capa de controller no maneja errores específicos; confía en el `RestControllerAdvice` global

# Configuración e infraestructura

La configuración está centralizada en `application.properties` y se sobreescribe vía variables de entorno:

- `spring.data.mongodb.uri=${SPRING_DATA_MONGODB_URI:mongodb://localhost:27018/tacs_db}` — conexión a MongoDB (host externo levantado por Docker Compose)
- `spring.data.mongodb.database=${MONGO_DATABASE:tacs_db}` — base por defecto
- `jwt.secret=${JWT_SECRET:...}` — secret para firmar JWTs (con default de dev, hay TODO de moverlo a secret manager)
- `jwt.expiration=${JWT_EXPIRATION:31536000000}` — tiempo de vida del token en ms
- `admin.email=${ADMIN_EMAIL:admin@tacs.local}` / `admin.password=${ADMIN_PASSWORD:}` — credenciales del admin login
- `server.error.include-message=always` — permite que el mensaje de las excepciones llegue al cliente

CORS está habilitado vía `CorsConfig` con `*` en todos los orígenes/headers/métodos (TODO: restringir en producción)

Logging se maneja con la configuración estándar de Spring Boot. El nivel de `org.springframework.data.mongodb` está en `DEBUG` para facilitar la depuración de queries

# Testing

Suite de integración con `@SpringBootTest` + `@AutoConfigureMockMvc` apuntando a una base Mongo separada (`tacs_test_db` en `localhost:27018`). El catálogo de figuritas se siembra desde `src/test/resources/catalog.json` en el `@BeforeEach` y se limpian todas las colecciones entre tests para garantizar aislamiento

`IntegrationTestBase` provee helpers comunes (registro/login, agregar a la colección, publicar, proponer, aceptar, etc.) para evitar duplicación entre suites

# Rutas de la API (Controladores)

Notas:
- Rutas y comportamientos extraídos de los controladores en `src/main/java/com/tacs/tp1c2026/controllers`.
- "Autenticación requerida" marca endpoints que dependen de un `@RequestAttribute("userId")` (el filter JWT igualmente intercepta TODAS las rutas excepto las `/auth/...` públicas)

---

## AuthController (`/auth`)

| Ruta | Método | Descripción | Autenticación requerida | Parámetros | Respuestas |
|---|---:|---|---|---|---|
| `/auth/login` | POST | Inicio de sesión de usuario | No | Body: `LoginDTO` (`@Valid`) | `200 OK` → `LoginResponseDto` |
| `/auth/register` | POST | Registrar nuevo usuario | No | Body: `RegisterDTO` (`@Valid`) | `201 Created` → `UserDto` |
| `/auth/admin/login` | POST | Inicio de sesión de admin | No | Body: `LoginDTO` (`@Valid`) | `200 OK` → `LoginResponseDto` |
| `/auth/logout` | POST | Logout (no-op del lado del server, JWT stateless) | No aplicado en el controlador | Ninguno | `200 OK` → cuerpo vacío |

---

## AuctionsController (`/auctions`)

| Ruta | Método | Descripción | Autenticación requerida | Parámetros | Respuestas |
|---|---:|---|---|---|---|
| `/auctions` | POST | Crear una subasta sobre una figurita repetida del usuario | Sí (`@RequestAttribute("userId")`) | Body: `CreateAuctionDTO` (`@Valid`) | `201 Created` → `{ timestamp, message, auctionId }` |
| `/auctions` | GET | Buscar subastas activas (paginado + filtros) | No | Query: `page` (por defecto 1), `per_page` (por defecto 10), opcionales `name`, `country`, `team`, `category`, `cardType` | `200 OK` → `PaginationDtoOutput<AuctionDto>` |
| `/auctions/createdByMe` | GET | Obtener subastas creadas por el usuario actual | Sí (`@RequestAttribute("userId")`) | Query: `page`, `per_page` | `200 OK` → `PaginationDtoOutput<AuctionDto>` |
| `/auctions/{auctionId}` | GET | Detalle de una subasta | No | Path: `auctionId` | `200 OK` → `AuctionDto` |
| `/auctions/{auctionId}/offers` | POST | Crear una oferta en una subasta | Sí (`@RequestAttribute("userId")`) | Path: `auctionId`; Body: `CreationAuctionOfferDTO` (`@Valid`) | `201 Created` → `{ timestamp, message }` |
| `/auctions/{auctionId}/interested` | POST | Marcar al usuario como interesado en la subasta | Sí (`@RequestAttribute("userId")`) | Path: `auctionId` | `204 No Content` |
| `/auctions/{auctionId}` | DELETE | Cancelar una subasta del usuario | Sí (`@RequestAttribute("userId")`) | Path: `auctionId` | `204 No Content` |
| `/auctions/{auctionId}/offers/{offerId}` | DELETE | Cancelar una oferta del usuario | Sí (`@RequestAttribute("userId")`) | Path: `auctionId`, `offerId` | `204 No Content` |
| `/auctions/{auctionId}/offers/{offerId}/best` | PUT | Marcar una oferta como "mejor" (acción del dueño) | Sí (`@RequestAttribute("userId")`) | Path: `auctionId`, `offerId` | `204 No Content` |
| `/auctions/{auctionId}/offers/{offerId}/reject` | PUT | Rechazar una oferta (acción del dueño) | Sí (`@RequestAttribute("userId")`) | Path: `auctionId`, `offerId` | `204 No Content` |

---

## CardsController (`/cards`)

| Ruta | Método | Descripción | Autenticación requerida | Parámetros | Respuestas |
|---|---:|---|---|---|---|
| `/cards/catalog` | GET | Retornar el catálogo completo de figuritas (solo lectura) | No | Ninguno | `200 OK` → `List<Card>` |
| `/cards/catalog/{id}` | GET | Obtener una figurita del catálogo por ID | No | Path: `id` | `200 OK` → `Card` |
| `/cards/search` | GET | Buscar figuritas disponibles en publicaciones/subastas activas (placeholder) | No | Query opcionales: `number`, `description`, `country`, `category`, `type` | `501 Not Implemented` |

---

## ExchangesController (`/exchanges`)

| Ruta | Método | Descripción | Autenticación requerida | Parámetros | Respuestas |
|---|---:|---|---|---|---|
| `/exchanges` | POST | Crear una publicación de intercambio | Sí (`@RequestAttribute("userId")`) | Body: `CreateTradePublicationDto` (`@Valid`) | `201 Created` → `{ timestamp, message, publicationId }` |
| `/exchanges` | GET | Buscar publicaciones de intercambio activas (paginado + filtros) | No | Query: `page` (por defecto 1), `per_page` (por defecto 10), opcionales `name`, `country`, `team`, `category`, `cardType` | `200 OK` → `PaginationDtoOutput<TradePublicationDto>` |
| `/exchanges/createdByMe` | GET | Obtener publicaciones creadas por el usuario actual | Sí (`@RequestAttribute("userId")`) | Query: `page`, `per_page` | `200 OK` → `PaginationDtoOutput<TradePublicationDto>` |
| `/exchanges/{publicationId}` | DELETE | Cancelar una publicación del usuario | Sí (`@RequestAttribute("userId")`) | Path: `publicationId` | `204 No Content` |
| `/exchanges/{publicationId}/proposals` | POST | Crear una propuesta para una publicación | Sí (`@RequestAttribute("userId")`) | Path: `publicationId`; Body: `CreateTradeProposalDTO` (`@Valid`) | `201 Created` → `{ timestamp, message }` |
| `/exchanges/{publicationId}/proposals/{proposalId}` | PUT | Aceptar o rechazar una propuesta | Sí (`@RequestAttribute("userId")`) | Path: `publicationId`, `proposalId`; Body: `ReviewProposalDto` (`@Valid`) | `200 OK` → `{ timestamp, message }` |
| `/exchanges/feedback` | POST | Agregar feedback sobre una publicación finalizada | Sí (`@RequestAttribute("userId")`) | Body: `NewFeedbackDto` (`@Valid`) | `201 Created` → `{ timestamp, message }` |

---

## UsersController (`/users`)

| Ruta | Método | Descripción | Autenticación requerida | Parámetros | Respuestas |
|---|---:|---|---|---|---|
| `/users` | GET | Retornar todos los usuarios (pensado para vista de admin) | No aplicado en el controlador (comentario: vista admin) | Ninguno | `200 OK` → `List<UserDto>` |
| `/users/{id}` | GET | Obtener un usuario por ID | No | Path: `id` | `200 OK` → `UserDto` |
| `/users/{id}/collection` | GET | Obtener la colección de figuritas de un usuario | No | Path: `id` | `200 OK` → `List<CollectionCard>` |
| `/users/{id}/collection` | POST | Agregar una figurita a la colección del usuario (crea o incrementa) | Sí (`@RequestAttribute("userId")` usado) | Path: `id` (recibido por el controlador; el servicio usa el `userId` del request); Body: `AddToCollectionRequest` (`@Valid`) | `201 Created` (si se creó) o `200 OK` (si se incrementó) → `CollectionCard` |
| `/users/{id}/collection/{cardId}` | PATCH | Decrementar la cantidad de una figurita en la colección del usuario (elimina si llega a 0) | No (no aplicado en la firma del método) | Path: `id`, `cardId` | `204 No Content` |
| `/users/{id}/missing-cards` | GET | Obtener la lista de figuritas que le faltan al usuario | No | Path: `id` | `200 OK` → `List<MissingCard>` |
| `/users/{id}/missing-cards` | POST | Marcar una figurita como faltante para el usuario | No (no aplicado en la firma del método) | Path: `id`; Body: `AddMissingCardRequest` (`@Valid`) | `201 Created` → `MissingCard` |

