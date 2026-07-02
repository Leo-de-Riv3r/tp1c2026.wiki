Enviada con el tag `Entrega_Final` en los repos de BE y FE. El foco fue **cerrar la devolución de la Entrega 4**, terminar de ajustar features que habían quedado con casos borde sin resolver, y sumar algunas **mejoras por iniciativa propia**. Los cambios de BE se mergearon a `master` vía PRs; acá va el resumen por tema, con causa raíz y cómo se corrigió.

## Correcciones de la devolución de Entrega 4

Los puntos que marcó la devolución, agrupados por tema:

- **Validación de reglas de subasta que no corría.** Las reglas `@AssertTrue` de las condiciones (`MIN_REPUTATION` en rango, `value`/`quantity` presentes) quedaban inertes porque a `CreateAuctionDto.conditions` le faltaba `@Valid`, así que Spring no cascadeaba la validación a los elementos. Ahora una condición inválida devuelve `400`. Ver [Auctions](Auctions#condiciones-conditions).
- **Acoplamiento API ↔ esquema de Mongo.** Los endpoints de colección/faltantes devolvían los entities embebidos crudos (`CollectionCard`, `MissingCard`), atando el contrato de la API al esquema de la base. Se agregaron DTOs de salida; en vez de filtrar `compromisedCount` a secas, el DTO expone **`available` = `quantity − compromisedCount`** (cómputo útil, sin filtrar info) y descarta el ruido (`acquisitionDate`/`acquisitionOrigin`). Ver [Users](Users#colección).
- **Limpieza de JWT tras la migración a sesiones.** Quedaba código muerto de JWT después de pasar a sesiones server-side. Se reescribió `AuthService` sin JWT, se quitaron las props `jwt.*` y la dependencia `jjwt`, y el filtro pasó a llamarse `SessionAuthenticationFilter`. La app ya no requiere `JWT_SECRET` al arranque. Ver [Auth](Auth).
- **Key mal escrita en `application.properties`.** `spring.mongodb.auto-index-creation` (que Spring ignoraba: no-op silencioso) → `spring.data.mongodb.auto-index-creation`. Ver [Arquitectura → Configuración](Arquitectura#configuración-e-infraestructura).
- **Repositorio de grupos de perfil roto.** `ProfileGroupRepository` declaraba `Repository<ProfileGroup, Integer>` cuando el `@Id` es `String` → `findById` roto. Corregido a `<…, String>` (parte del fix de sugerencias, abajo).
- **Idioma unificado.** Se pasó todo el BE a español (mensajes de excepción, Javadocs y comentarios), que estaba mixto. Decisión documentada — no cambia nada funcional. El criterio de por qué los **valores de los enums** quedan en español a propósito está en [Cards](Cards).

## Completado en la entrega final

Features que estaban a medias y bugs que destapamos **probando los flujos y documentando el código** para esta wiki:

- **Sugerencias automáticas (US4).** El feature estaba inerte de punta a punta: nadie creaba grupos de perfil, la asignación user→grupo era código muerto, y el cron —con la colección de grupos vacía en cloud— borraba las sugerencias existentes en cada corrida. Se cableó completo: siembra de grupos al arranque (`seedGroupsIfEmpty`), asignación user→grupo antes de generar (`assignUsersToGroups`) y un guard anti-borrado. Verificado end-to-end en cloud. Ver [Users](Users#suggestion-embebida).
- **Cierre de subastas por vencimiento.** El cron adjudicaba leyendo `bestOffer`, que no se seteaba solo → las subastas vencidas quedaban colgadas. Se sumó `selectBestOffer()` con un **algoritmo de mejor oferta** (rareza → cantidad → rating, y las `conditions` promoviendo su dimensión) más un cierre sin ganador para las que no recibieron ofertas. Ver [Auctions](Auctions).
- **Deserialización de condiciones de subasta.** Un `@TypeAlias` heredado hacía que Mongo resolviera las condiciones a su clase abstracta al releerlas → `500` latente después de cada restart. Se sacó el alias; ahora cada condición persiste con su `_class` (FQN), que resuelve siempre. Ver [Auctions](Auctions#condiciones-conditions).
- **Alerta "subasta por cerrar" (US11).** La maquinaria del BE estaba, pero faltaba cablear el botón **"Me interesa"** en el FE → la alerta `AUCTION_ENDING_SOON` no tenía destinatarios. Cableado, ya llegan los avisos. Ver [Auctions](Auctions#interés-y-aviso-de-subasta-por-cerrar).
- **Navegación de notificaciones (US11).** El aviso de "figurita que buscás disponible" navegaba a `/publications/{cardId}` en vez de a la publicación real. Se separaron los campos: `referenceId` apunta a la publicación (navegación) y `cardId` queda como clave de dedupe. Ver [Users](Users#usernotification-embebida).

Notificaciones de "figurita que buscás disponible" en una subasta y en una publicación  
<img width="210" height="162" alt="notif" src="https://github.com/user-attachments/assets/3988bb83-29af-4c74-bebf-37d3266668f2" />

- **500 en la búsqueda sin filtros.** `AuctionMapper` leía el bidder de `bestOffer` vía un `@DocumentReference` que no hidrata dentro de un subdocumento → NPE. Se pasó a usar el snapshot denormalizado (`bidderName`). Ver [Auctions](Auctions).

## Mejoras por iniciativa propia

Sumadas por cuenta propia en la ventana entre los tags `Entrega_4` y `Entrega_Final`:

- **Bonus: próximos partidos del Mundial (API-Football).** Un widget en el Home lista los próximos partidos con una cuenta regresiva al más cercano. Del lado del BE lo resolvimos con un **cache read-through**: la lectura es barata y el refresh corre en background, sin pegarle a la API en cada request.
  - **Refresh** (`UpcomingMatchesService.refreshFromApi`): pega a football-data.org (`GET /competitions/WC/matches?status=SCHEDULED,TIMED`, `WC` = Mundial), mapea cada partido a la forma que consume el FE (`homeTeam`/`homeCrest`, `awayTeam`/`awayCrest`, `kickoff` normalizado a ISO-8601 UTC, `venue`, `round`), se queda con los próximos `N` (`footballdata.next`, default 5) y los guarda en el cache.
  - **Triggers** (`UpcomingMatchesGenerator`, mismo patrón que los otros crons): uno **diario a las 04:30** (1 call/día, dentro del free tier de football-data.org) más un refresh **al arranque** (async), así el Home ya tiene datos sin esperar al primer cron.
  - **Lectura** (`GET /matches/upcoming` → `MatchesController`): sirve **solo desde el cache** en Mongo; devuelve lista vacía si todavía no se pobló.
  - **Resiliencia**: si falta la key el refresh es no-op; si la API falla o devuelve 0 partidos, **conserva el cache previo** (no lo pisa con vacío) — el widget nunca queda roto.
  - **Persistencia**: un cache **singleton** (`upcoming_matches`, id fijo `current`) que se sobrescribe con `save()` → upsert atómico, sin ventana de lista vacía. Ver [Modelo de datos](Modelo-de-datos).
  - La key viaja en el header `X-Auth-Token`, se inyecta por env (`FOOTBALLDATA_KEY`) y nunca se commitea.

Widget de próximos partidos del Mundial en el Home, con cuenta regresiva
<img width="726" height="345" alt="proximo 2" src="https://github.com/user-attachments/assets/d6a453bd-8f36-4780-9dd7-604209946883" />

- **Telegram Mini App.** Del lado del FE — detalle en la [wiki del FE](https://github.com/salometredici/tacs-2026-c1-FE/wiki).
- **Figuritas apiladas.** Mejora visual de la colección, del lado del FE — detalle en la [wiki del FE](https://github.com/salometredici/tacs-2026-c1-FE/wiki).

## Uso de IA

La declaración del uso de IA en el desarrollo (requerida por el TP) está en su propia página: [Uso de IA](Uso-de-IA).
