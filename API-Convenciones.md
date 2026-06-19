Reglas compartidas por todos los endpoints. El contrato de cada recurso (paths, bodies, status) está en su página: [Auth](Auth), [Users](Users), [Cards](Cards), [Publications](Publications), [Proposals](Proposals), [Auctions](Auctions), [Exchanges](Exchanges), [Admin](Admin).

## Base path y autenticación

- **Base path**: `/api`, aplicado globalmente por `WebConfig.configurePathMatch` a todos los `@RestController` (los controllers no repiten el prefijo en su `@RequestMapping`).
- **Autenticación**: todos los endpoints requieren `Authorization: Bearer <token>`, donde `<token>` es el **id opaco de la sesión** (no un JWT). Lo valida `JwtAuthenticationFilter` en cada request. Detalle en [Arquitectura → Autenticación](Arquitectura#autenticación--sesiones-server-side).
- **Endpoints públicos** (sin token): todo bajo `/api/auth` y `/actuator`.
- **Autorización**: algunos endpoints suman `@RequiresRole("ADMIN")`, `@RequiresOwnerOrAdmin` o `@ValidatesPathUser`. Ver [Arquitectura → Autorización](Arquitectura#autorización).

## Wrappers de response

| Wrapper | Shape | Cuándo |
|---|---|---|
| `ApiResponse<T>` | `{ timestamp, message, data }` | POST/PUT que crean o mutan un recurso. Cuando no hay payload de vuelta, `data: null` (cancelaciones, marcar leídas, etc.). |
| `ApiError` | `{ status, error, message, timestamp }` | Todos los errores (del `GlobalExceptionAdvice` y de los interceptors de auth). Shape único. |
| `PaginationDtoOutput<T>` | `{ data, currentPage, totalPages }` | Respuestas paginadas. `currentPage` viene **1-indexed**. |

- **GET** que devuelve un único recurso o una lista chica → **DTO directo** (sin wrap).
- **DELETE / mutaciones simples** sin payload → `204 No Content` (sin body).

## Status codes

| Código | Significado |
|---|---|
| `2xx` | Éxito (`200`, `201`, `204` según corresponda). |
| `400` | Bad Request — validación de body/query fallida (`@Valid`, `quantity` inválido, campo faltante). |
| `401` | Token de sesión inválido, expirado o ausente. |
| `403` | Autenticado pero sin permiso (cancelar lo ajeno, ver recursos de otro usuario sin ser admin). |
| `404` | Recurso inexistente. |
| `409` | Conflicto — el recurso existe pero su estado no permite la operación (cancelar una publicación ya `FINALIZED`, aceptar una propuesta ya rechazada, conflicto de versioning). |
| `422` | Request bien formado pero rompe una regla de dominio (publicar más unidades de las que tenés disponibles). |

## Excepción → status

Todas las excepciones se serializan como `ApiError`. El mapeo lo hace `GlobalExceptionAdvice` (y, para los rechazos de auth, `ApiErrorResponseWriter` directamente).

| Excepción | Status |
|---|---|
| `BadInputException` | 400 |
| `ProposalNotInPublicationException` (extiende `BadInputException`) | 400 |
| `MethodArgumentNotValidException` (Spring, fallos de `@Valid`) | 400 |
| `UnauthorizedException` | 401 |
| `ForbiddenException` | 403 |
| `NotFoundException` | 404 |
| `UserNotFoundException` / `MissingCardException` / `OfferNotFoundException` (extienden `NotFoundException`) | 404 |
| `ConflictException` | 409 |
| `InsufficientCardException` / `AuctionClosedException` / `OfferAlreadyProcessedException` / `OfferAlreadyRejectedException` (extienden `ConflictException`) | 409 |
| `OptimisticLockingFailureException` (Spring, conflicto de versioning) | 409 |
| `UnprocessableException` | 422 |
| `Exception` (catch-all) | 500 |

El detalle de cuándo dispara cada una está en la página del recurso que la lanza.
