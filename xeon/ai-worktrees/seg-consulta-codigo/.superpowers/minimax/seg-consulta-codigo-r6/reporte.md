# Reporte r6

Cuatro commits: tema/monoespaciada/táctil, estado en el canje, docs y la corrección
de la revisión 1 (área táctil 44 × 44 px y recorrido recursivo del 1402).

## Contrastes del tema claro (sobre tarjeta #ffffff, WCAG)
| Par | Contraste |
|---|---|
| texto #0f172a | 17,85:1 |
| gris #475569 | 7,58:1 |
| marca #0b5f73 (enlaces, foco) | 7,24:1 |
| borde de control #5f7c82 (mín. 3:1) | 4,48:1 |
| rojo #b91c1c | 6,47:1 |
| éxito #166534 | 7,13:1 |
| botón blanco sobre #0b5f73 / hover #08495a | 7,24:1 / 9,95:1 |
| texto sobre `.estado` #e7f4f8 | 15,89:1 (gris 6,75:1) |
El oscuro conserva los valores previos (medidos por `tests/js/contraste-de-los-accesos.test.js`, 22/22 verde).

## Notas
- El rojo de la Tarea 2 (c1) quedó registrado bajo la etiqueta de la Tarea 1 (misma corrida Pest, 6 fallos esperados); la Tarea 2 se registró solo en verde.
- Arreglo fuera del plan pero necesario: `tests/Feature/Sitio/TelefonoDeSeguridadEnLasVistasTest.php` seguía enviando folio+RUT a `/consultar` (resto de la fusión de #394) y fallaba; ahora usa `codigoDeConsultaPara()`. `DisenoDeLaConsultaTest` admite la clase `telefono` en el `<a>`.
- `no-store` en `GET /consultar/recuperar` va en `CabecerasDeLaConsulta` (un header puesto en el controlador lo pisa el middleware de sesión: salía `no-cache, private`).
- El estado se extrajo a `App\Support\Publico\EstadoDelAvisoParaLaConsulta` + `consulta/partials/estado.blade.php`, usados por la consulta y el canje.
- El código nuevo del canje ahora se pinta con `.codigo-nuevo` (monoespaciada), no con `.estado`, que es del estado del aviso.
- CHANGELOG decía «fijarla el día de la publicación»: contradecía a DESPLIEGUE; corregido a «día siguiente».
- Escáneres: red-team-fuzzer sin ALTOS (MEDIOS preexistentes, p. ej. `preguntas-frecuentes`); universal-pattern-detector solo avisos de tamaño de clase preexistentes.

## Correcciones de la revisión 1

1. **Área táctil del teléfono.** `.telefono` sólo garantizaba el alto: con el número a
   14 px y `padding-inline:4px` el ancho quedaba en ~40 px. Ahora fija también el ancho
   (`min-width:44px`) y centra el número; el test (d3) lo exige.
2. **Recorrido del 1402.** (d5) miraba sólo `views/consulta/*.blade.php` y no veía
   `partials/estado.blade.php`, que es una vista de la consulta. Ahora recorre el
   directorio de forma recursiva (`File::allFiles`) y exige que ese parcial esté entre
   las vistas, para que un recorrido vacío no pase de mentira.

Un apunte sobre el camino: el primer comentario de la corrección escribía el número del
teléfono de Seguridad Municipal dentro del `<style>` del layout, y
`TelefonoDeSeguridadEnLasVistasTest` (t3) cayó — el HTML de la consulta no puede
contener ese número, ni siquiera en un comentario. Salió en la corrida en verde de la
Tarea 1 (`verificacion.txt`, bloque `rojo=0 exit=1`) y se corrigió; el número no vuelve
a escribirse a mano en las vistas.

## Observación de la revisión 1 (no bloqueante)

En `verificacion.txt` quedó una corrida en rojo de la Tarea 1 registrada sin `--rojo`
(`rojo=0 exit=1`). La corrida en verde siguiente, con el mismo comando, la deja sin
efecto: la compuerta juzga el último bloque de cada par (tarea, comando). No se editó
el bloque histórico: sigue diciendo la verdad.

