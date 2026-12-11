# F9: catálogo de calles de seguridad-graneros. Levantamiento y decisiones (24-11)

## Qué hay hoy (develop)

- La tabla `calles` tiene `nombre`, `nombre_norm` (único), `sector` (nulo en las 328 calles de producción), `centro_lat/lng` y `tramos`. Este último es un **entero**: cuenta cuántas líneas OSM se promediaron. No guarda la geometría.
- `calles:importar` corre en cada despliegue (`imagen.yml:1086`) desde `database/data/calles-graneros.geojson` (OSM, ODbL, 18-11, 328 nombres). Hace `updateOrCreate` por nombre y no toca `sector`. Si OSM incorpora una calle cargada a mano, **le pisa las coordenadas**.
- «Los Quinotos» no está en OSM.
- `Muni\Shared\Geocoder` es una clase final y estática, con Nominatim y Photon como hosts fijos. No tiene hook para meter un catálogo previo, así que hay que envolverla en seguridad o cambiar el paquete compartido.
- El autocompletado del panel ya sugiere desde `Calle` (`IncidenteForm.php:211-262`), pero no guarda qué calle se eligió. El público (`/denuncia/calles`) también sugiere desde `Calle`. La consola React no tiene autocompletado.
- Los incidentes no tienen `calle_id` ni `sector`, solo `direccion` como texto. No hay `CalleResource` ni permisos `*_calle`.

## Propuesta (opción A)

1. **Catálogo editable.** Migración nueva con `calles.origen` (`osm`|`manual`) y `editado_en`. El importador ya no pisa una calle `manual` ni una editada en el panel.
2. **`CalleResource`** en Configuración, con nombre, sector y centro elegido en un mapa o con lat/lng, validado dentro de `LimiteComunal`. Lleva permisos Shield y se crea con `origen = manual`. Así se agrega «Los Quinotos».
3. **Envoltura de geocodificación** (`App\Support\Geocodificacion`). Busca primero en el catálogo, sin salir a terceros ni registrar nada. Si no encuentra, usa `Geocoder::buscar` con el modal de cesión y `activity()` de hoy. No se toca el paquete compartido.
4. **Sector en el incidente.** Agrega `incidentes.calle_id` (FK nulable), que se guarda al elegir la calle en el panel o en la denuncia. Opcionalmente, una coincidencia exacta del texto con el catálogo.
   - El filtro por sector usa `whereHas('calle', sector)`.
   - Los incidentes antiguos se completan con un comando, solo si coinciden exacto.
5. **Carga del sector de las 328 calles.** Se hace a mano en el panel o desde un CSV oficial, si la municipalidad lo tiene. **Falta saber de dónde sale.**
6. **Licencia.** El catálogo derivado de OSM queda bajo ODbL y se mantiene la atribución. Las calles manuales deben salir de una fuente municipal propia, nunca de Google. Una «fuente oficial» (SII, MINVU, catastro) requiere revisar su licencia antes de mezclarla.

## Preguntas para César

1. ¿De dónde sale el sector de cada calle? ¿Hay una lista oficial municipal (DOM, SECPLA) o se carga a mano en el panel?
2. Para el filtro por sector, ¿se usa `calle_id` en el incidente (recomendado) o polígonos de sectores dibujados en un mapa (más preciso, pero hay que dibujarlos)?
3. ¿La importación por archivo desde el panel entra en esta fase o queda solo la carga manual más el importador OSM por consola?

## Decisiones de César (24-11)

1. Sector: **a mano en el panel** (CalleResource en Configuración).
2. Filtro: César preguntó si hace falta `calle_id` teniendo la dirección. Respuesta del arquitecto: **sí, `calle_id`**. Se completa desde el autocompletado o por coincidencia exacta de la parte «calle» de la dirección normalizada (sin número), en el alta y con un comando para los antiguos. El sector se lee de la calle, y lo que no coincide queda «Sin calle reconocida».
3. Importar archivo desde el panel: sin preferencia → **fase posterior**.
