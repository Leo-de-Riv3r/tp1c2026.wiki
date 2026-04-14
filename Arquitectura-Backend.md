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

- `controllers` — controladores REST por dominio (`UsuariosController`, `FiguritasController`, `PublicacionesController`, `FeedbackController`) que reciben HTTP y delegan casos de uso.
- `services` — lógica de negocio y reglas de dominio; cada servicio encapsula un flujo de uso (figuritas, publicaciones, feedback, bucket suggestion).
- `repositories` — interfaces JPA que representan la frontera de persistencia y consultas específicas por agregado.
- `entities` — entidades JPA del modelo del dominio, colecciones de stickers, usuarios y propuestas, además de DTOs de entrada/salida.
- `exceptions` — errores de dominio y handler global que normaliza respuestas HTTP.
- `properties` — configuración centralizada con `BucketProperties` mapeada desde `application.properties`.
- `scheduled` — tareas periódicas de backend (`GeneradorSugerencias`) que actualizan buckets y sugerencias.
- `resources` — configuración de datasource H2, JPA/Hibernate y consola H2.
- `tp1c2026` — pruebas de integración que ejercitan rutas REST y flujo de persistencia con H2.

La organización está orientada al dominio: cada carpeta agrupa una capa relevante para el flujo de negocio, no filtros por tipo de archivo aislados del dominio.

# Capas principales

| Capa | Responsabilidad |
| -- | -- |
| Routes | Exponer rutas HTTP y mapear parámetros, query y body hacia controladores. |
| Controllers | Transformar la entrada HTTP a llamadas de servicio, devolver DTOs y mensajes planos; no contienen reglas de negocio. |
| Services | Implementar reglas de negocio, validaciones de dominio y orquestar repositorios/entidades. |
| Repositories / Persistence | Gestionar acceso a la base de datos, consultas y transacciones JPA. |
| Middlewares | Centralizar errores y respuestas de excepción; hoy se basa en `GlobalExceptionAdvice`. |
| Validation | Se realiza en servicios y excepciones de dominio; no hay capa de validación con anotaciones externas. |
| Authentication / Authorization | No existe un middleware de seguridad HTTP; el backend actual utiliza `userId` como identificador implícito en query params. |

# Patrón de acceso a datos y servicios

El flujo de una petición en este backend es:

```text
request HTTP
route
controller
service
repository
database
```

Dentro de ese flujo:

- La validación de entrada ocurre mayormente en servicios.
- Las reglas de negocio residen en los servicios (`FiguritasService`, `PublicacionesService`, `FeedbackService`, `BucketService`).
- Los controladores dejan de conocer la lógica de negocio cuando delegan a servicios.
- Los repositorios comienzan las preocupaciones de persistencia y no contienen reglas de negocio complejas.

Ejemplo de patrón en TypeScript para ilustrar la separación:

```ts
export const createProposal = async (
  publicationId: number,
  userId: number,
  payload: ProposalDto
): Promise<void> => {
  const publication = await publicationRepository.findById(publicationId);

  if (!publication) {
    throw new NotFoundError("Publicación inexistente");
  }

  if (publication.ownerId === userId) {
    throw new ConflictError("No se puede ofertar sobre una publicación propia");
  }

  await proposalRepository.save({
    publicationId,
    userId,
    offeredStickerId: payload.offeredStickerId,
    requestedStickerId: payload.requestedStickerId,
  });
};
```

# Autenticación y autorización

En el backend actual no existe un mecanismo de autenticación ni autorización basado en tokens, sesiones o roles.

- No hay rutas de login o registro implementadas.
- No existe JWT, OAuth, ni manejo de sesión.
- La identificación del actor se realiza con `userId` pasado como query parameter en los endpoints que lo requieren.
- No hay protección de ruta explícita: cualquier petición a un endpoint con `userId` válido es aceptada.
- No hay distinción real entre usuario y admin en la capa actual.

Esto implica que el modelo de seguridad actual es mínimo y debe reforzarse en futuras iteraciones con un middleware de autenticación y roles que reemplace el uso directo de `userId` en query params.

# Manejo de errores

La estrategia de errores es:

- `CustomException` es la superclase del dominio.
- Hay subclases concretas como `BadInputException`, `ConflictException`, `NotFoundException`, `UnauthorizedException`, `UserNotFoundException`.
- `GlobalExceptionAdvice` intercepta `CustomException` y devuelve el mensaje con el `HttpStatus` específico.
- Cualquier excepción no controlada cae en el handler genérico y devuelve `500 Error inesperado`.

Las validaciones de negocio devuelven:

- `ConflictException` para reglas de unicidad o estado inválido.
- `NotFoundException` para recursos inexistentes.
- `UnauthorizedException` para acciones sobre recursos de otros usuarios.
- `BadInputException` para datos de entrada inconsistentes.

La capa de controller no maneja errores específicos; confía en el `RestControllerAdvice` global.

# Configuración e infraestructura

La configuración está centralizada en `application.properties`.

- `spring.datasource.url=jdbc:h2:mem:coleccionista_db` — base de datos en memoria para desarrollo y pruebas.
- `spring.h2.console.path=/h2-console` — consola de H2 habilitada.
- `spring.jpa.hibernate.ddl-auto=update` — esquema ajustado automáticamente.
- `spring.jpa.show-sql=true` — SQL impreso en logs para depuración.

No hay variables de secreto externas definidas en el proyecto actual.

No hay configuración CORS en el backend actual.

Logging se maneja con la configuración estándar de Spring Boot.

`BucketProperties` mapea `app.bucket.*` para controlar el número de buckets y parámetros de sugerencia.

`GeneradorSugerencias` usa `@Scheduled(cron = "${app.scheduled.example.cron:0 0 * * * *}")` para ejecutar la recomputación de sugerencias periódicamente.

# Testing

La estrategia de pruebas del backend es principalmente de integración:

- `@SpringBootTest` levanta contexto completo de Spring.
- `@AutoConfigureMockMvc` habilita pruebas de rutas HTTP con MockMvc.
- La base de datos es H2 en memoria durante los tests.
- Se usan repositorios reales para verificar cambios persistidos.

Las pruebas existentes cubren:

- registro de figuritas repetidas
- registro de figuritas faltantes
- publicación de intercambio
- oferta de propuesta
- aceptación de propuesta

No hay pruebas unitarias explícitas de servicios aislados ni mocks de repositorios.

No hay pruebas automatizadas de error 404/401 más allá de la lógica de servicio.

No hay fixtures externos; los tests construyen los datos de usuario en el `@BeforeEach`.

# Rutas de la API

## Auth

| Método | Ruta | Descripción | Auth requerida | Roles permitidos | Body / Params / Query | Respuesta |
| -- | -- | -- | -- | -- | -- | -- |
| N/A | N/A | No hay endpoints de autenticación implementados. La aplicación actual usa `userId` para identificar al actor. | No | N/A | N/A | N/A |

## Usuarios

| Método | Ruta | Descripción | Auth requerida | Roles permitidos | Body / Params / Query | Respuesta |
| -- | -- | -- | -- | -- | -- | -- |
| GET | `/usuario/{id}/sugerencias` | Devuelve sugerencias de intercambio para el usuario identificado por `id`, basadas en vecinos de buckets. | No | User-scoped (sin auth) | Path: `id` | `SugerenciasResponseDto` con lista de `SugerenciaIntercambioDto` |

## Figuritas

| Método | Ruta | Descripción | Auth requerida | Roles permitidos | Body / Params / Query | Respuesta |
| -- | -- | -- | -- | -- | -- | -- |
| POST | `/api/figuritas/registrar-repetida` | Agrega una figurita repetida al usuario, crea la figurita si no existe y actualiza los buckets de sugerencias. | No | User-scoped (sin auth) | Body: `FiguritaRepetidaDto`<br>Query: `userId` | Texto plano: `Figurita repetida agregada` |
| POST | `/api/figuritas/registrar-faltante` | Registra una figurita faltante para el usuario y actualiza buckets. | No | User-scoped (sin auth) | Body: `FiguritaFaltanteDto`<br>Query: `userId` | Texto plano: `Figurita faltante registrada` |

## Intercambios

| Método | Ruta | Descripción | Auth requerida | Roles permitidos | Body / Params / Query | Respuesta |
| -- | -- | -- | -- | -- | -- | -- |
| POST | `/api/publicaciones/intercambios` | Publica una figurita repetida para intercambio en nombre del usuario. | No | User-scoped (sin auth) | Query: `userId`, `numFigurita` | Texto plano: `Publicacion de intercambio realizada` |
| GET | `/api/publicaciones` | Busca publicaciones activas filtrando por selección, nombre de jugador, equipo, categoría y página. | No | Público | Query: `seleccion`, `nombreJugador`, `equipo`, `categoria`, `page`, `per_page` | `PaginacionDto<PublicacionDto>` |
| GET | `/api/publicaciones/propuestas` | Lista las propuestas recibidas para el usuario dueño de publicaciones. | No | User-scoped (sin auth) | Query: `userId` | `List<PropuestaRecibidaDto>` |

## Propuestas

| Método | Ruta | Descripción | Auth requerida | Roles permitidos | Body / Params / Query | Respuesta |
| -- | -- | -- | -- | -- | -- | -- |
| POST | `/api/publicaciones/intercambios/{publicacionId}/propuestas` | Ofrece una propuesta de intercambio sobre una publicación existente. | No | User-scoped (sin auth) | Path: `publicacionId`<br>Query: `userId`<br>Body: `PropuestaIntercambioDto` | Texto plano: `Propuesta de intercambio realizada` |
| PUT | `/api/publicaciones/intercambios/{publicacionId}/propuestas/{propuestaId}/rechazar` | Rechaza una propuesta enviada por el usuario dueño de la propuesta. | No | User-scoped (sin auth) | Path: `publicacionId`, `propuestaId`<br>Query: `userId` | Texto plano: `Propuesta de intercambio rechazada` |
| PUT | `/api/publicaciones/intercambios/{publicacionId}/propuestas/{propuestaId}/aceptar` | Acepta una propuesta; actualiza estado de publicación, cantidad de figurita y rechaza propuestas alternativas. | No | User-scoped (sin auth) | Path: `publicacionId`, `propuestaId`<br>Query: `userId` | Texto plano: `Propuesta de intercambio rechazada` (respuesta textual actual en código) |

## Feedback

| Método | Ruta | Descripción | Auth requerida | Roles permitidos | Body / Params / Query | Respuesta |
| -- | -- | -- | -- | -- | -- | -- |
| POST | `/api/feedback/` | Publica feedback sobre una publicación de intercambio finalizada; sólo el calificador puede dejar feedback. | No | User-scoped (sin auth) | Query: `userId`<br>Body: `NuevoFeedbackDto` | Texto plano: `Feedback created successfully` |

# Notas de integración

- El backend actual no expone un endpoint de login; los clientes deben proveer `userId` explícitamente.
- No hay rutas de administrador ni separación de flujo admin/user en la API actual.
- El endpoint de sugerencias utiliza datos de `Usuario` y `FiguritaColeccion` para construir la recomendación sin una capa REST adicional de sugerencias.