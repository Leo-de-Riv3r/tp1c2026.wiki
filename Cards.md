El **catálogo** de figuritas: la fuente de verdad de todo lo relacionado a figuritas en la app. Cada entidad que referencia una figurita (la colección de un usuario, sus faltantes, las cards de una publicación/subasta/propuesta/oferta/intercambio) apunta a una entrada de `cards` y **desnormaliza** los campos que necesita mostrar. Es **inmutable**: lo copiamos del listado real del álbum del Mundial y lo cargamos **una sola vez** por seed (el porqué, en [Decisiones](#decisiones)).

**Base path**: `/api/cards`

## Endpoints

| Método | Path | Query | Devuelve | Notas |
|---|---|---|---|---|
| `GET` | `/catalog` | — | `Card[]` | Catálogo completo (`findAll`, sin cache). |
| `GET` | `/catalog/{id}` | — | `Card` | Detalle de una figurita. `404` si no existe. |
| `GET` | `/search` | filtros + paginación (abajo) | `SearchCardsResponseDto` | Busca figuritas **disponibles** en publicaciones y subastas **activas** que matchean los filtros. |

### `GET /search`

Filtros (todos opcionales): `number`, `description`, `country`, `team`, `category` (`Category`), `cardType` (`CardType`). Paginación **independiente** para cada lista: `pubPage`/`pubPerPage` y `aucPage`/`aucPerPage` (default `1` / `10`).

Devuelve las dos listas por separado, cada una paginada:

```json
{
  "publications": {
    "data": [ /* TradePublicationDto[] */ ],
    "currentPage": 1,
    "totalPages": 3
  },
  "auctions": {
    "data": [ /* AuctionDto[] */ ],
    "currentPage": 1,
    "totalPages": 1
  }
}
```

**Excluye las publicaciones y subastas del propio usuario** (no tiene sentido intercambiar con uno mismo): el controller toma el `userId` de la sesión y lo pasa como filtro de exclusión. Es la búsqueda que usa el Home / SearchPage del FE para responder "¿dónde consigo esta figurita?" y poder accionar (proponer / ofertar).

## Persistencia — colección `cards`

```json
{
  "_id": "ARG1",
  "number": 1,
  "type": "JUGADOR",
  "description": "Lionel Messi - Argentina",
  "country": "Argentina",
  "team": null,
  "category": "LEGENDARIO"
}
```

- **`type`** (`CardType`): `JUGADOR`, `EQUIPO`, `ESCUDO`, `ESTADIO`, `TROFEO`, `MOMENTO`, `ESTADISTICA`, `ESPECIAL`.
- **`category`** (`Category`): `COMUN`, `EPICO`, `LEGENDARIO`.
- **`team`** es `null` para **todas** las cards (jugadores incluidos). El catálogo que adoptamos no trae el club de cada jugador y no lo enriquecemos desde otra fuente: la consigna pide clasificar por "selección, equipo **o** categoría", así que usamos **`country` (la selección)** como clasificador principal. `team` queda reservado por si en el futuro se suma esa data. Las cards que no son de jugador (emblema, mascota, sedes) usan `country: "FIFA World Cup 2026"`.

> **Por qué los enums se persisten en español.** En el código los identificadores son inglés (`PLAYER`, `LEGENDARY`), por convención; pero cada enum define un `@JsonValue` que hace que lo **serializado a JSON y guardado en Mongo** sea el valor en español (`JUGADOR`, `LEGENDARIO`). No es para mostrárselo al usuario —el FE no muestra el valor crudo, lo mapea a sus propias etiquetas—, sino por **compatibilidad**: ese valor ya estaba seedeado y es el que el contrato con el FE espera.
>
> Pasarlo a inglés end-to-end **se puede**, pero no es gratis: hay que cambiar el `@JsonValue`, **migrar** los valores ya guardados (en `cards` y en cada snapshot que copió `type`/`category`: colección, publicaciones, subastas, sugerencias) y actualizar el FE para que mande/espere los nuevos. La limpieza de idioma de E3 atacó lo que sí valía la pena (identificadores de código, nombres de campos persistidos, mensajes al usuario); estos valores se dejaron en español **a propósito** por ese costo/beneficio, no por olvido.

> **Imágenes — fuera de alcance de esta entrega.** El catálogo reserva un campo `imageUrl` (hoy `null` en todas): no cargamos las imágenes de las figuritas porque no encontramos una API ni una forma de scrapearlas que valiera el esfuerzo para esta entrega (mismo criterio que con el origen del catálogo). Cuando se quieran sumar, hay que poblar `imageUrl` en el catálogo **y** mapearlo en la entidad `Card`, que hoy ni lo declara. (Detalle aparte: la entidad declara un campo `player` que viene del **seed viejo** —el catálogo v1 de figuritas inventadas—; con el catálogo v2 el nombre vive siempre en `description`, que es genérico (nombre del jugador, "Official Emblem", etc.), así que `player` quedó sin uso. Vestigio a limpiar.)

## Decisiones

- **Origen del dato: copiado del álbum real, seedeado una sola vez.** La idea original era consumir una API de figuritas del Mundial, pero no encontramos ninguna que devolviera el listado completo y usable: las disponibles daban información parcial y habría que desarrollar para mergearla en un modelo que nos sirviera. Ese esfuerzo no se justifica para un dato que se carga **una sola vez** y que **no cambia** (las figuritas del álbum son fijas). Así que copiamos el listado real (991 figuritas) con sus datos y lo cargamos por seed.
- **Colección de Mongo, no un JSON bundleado.** Modelar el catálogo como colección hace que el **origen del dato sea intercambiable** sin tocar el resto del sistema: hoy es un seed; si en el futuro conseguimos una API con información más completa de las figuritas del Mundial, sería un job de ingesta hacia esta misma colección. En cualquier caso el resto de la app sigue leyendo de `cards` igual. Si fuera un archivo bundleado, cambiar el catálogo requeriría un deploy.
- **IDs legibles (`FWC1`, `ARG1`, `MEX7`).** En vez de `ObjectId` autogenerado. Para una entidad acotada y referenciada por todas las demás, un ID legible facilita debug y queries manuales. El prefijo agrupa por selección/sección y el sufijo numérico es el `number` dentro de ese grupo.
- **Inmutable.** El catálogo no se edita desde la app. Si en el futuro hubiera que sumar figuritas (una expansión del álbum), se haría desde el seed o sobre la base directamente, fuera del flujo de uso.
