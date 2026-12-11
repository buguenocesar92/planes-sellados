Revisión ronda 1 — `seg-filtro-sector`: sin ítems de cambio.

**Tarea 1 — filtro «Sector»** (`app/Filament/Resources/Incidentes/Tables/IncidentesTable.php:365` y `:411-451`)
- **Ubicación y forma:** `use App\Models\Calle;` está en orden y `self::filtroDeSector()` va entre `movil` y `TrashedFilter`. El método es `private static`, nativo, sin `->searchable()` ni `->multiple()`.
- **Opciones:** son `[Calle::SIN_SECTOR => 'Sin sector'] + Calle::sectores()`, memoizadas con `$sectores ??=` por referencia, igual que `$moviles`.
- **Consulta:** descarta lo que no es `string`/`int` o es `''`, y convierte a `string`. «Sin sector» es un único `whereDoesntHave` con `whereNotNull` + `!= ''`, sin `OR`. El resto es `whereHas('calle', where('sector', $sector))`.
- **Comentario del método:** cubre los cuatro puntos que pedía el plan.
- **Test:** `tests/Feature/Panel/FiltroDeSectorEnIncidentesTest.php` coincide con el del plan, sin aserciones debilitadas; el literal `select distinct` no hubo que ajustarlo.

**Tarea 2 — CHANGELOG**
- La entrada tiene el texto exacto del plan, al final de `### Agregado` y sin tocar otras entradas.

**Verificación** (`verificacion.txt`, contrastada con el diff)
- **Rojo de la tarea 1:** `exit=1`, 9 fallos por la causa esperada («table filter with name [sector] exists»).
- **Verde de la tarea 1:** `exit=0`, 19 tests.
- **Tarea 2:** `exit=0`.
- **Final:** los cuatro comandos del plan, todos `exit=0`, con cada «inicio» cerrado por su «fin». Pest pasa 78 tests, PHPStan no reporta errores, `red-team-fuzzer` da 0 ALTO / 0 MEDIO y `universal-pattern-detector` da 0 ALTO / 0 MEDIO.
- **Ruido descartado:** los `WARN` de Pest son el `file_get_contents(/app/.env)` del worktree sin `.env`. Los 9 BAJO del detector son olores previos del archivo (tamaño de clase, métodos largos), fuera de alcance.

**Seguridad**
- **Inyección:** el valor viaja como parámetro enlazado; el test con `"Centro' OR '1'='1"` lo cubre.
- **IDOR / alcance:** el filtro solo agrega condiciones sobre la consulta del recurso. El test de gestión de riesgo lo cubre para un sector y para «Sin sector».
- **Fuga por opciones:** salen del catálogo de calles, no de los incidentes.
- **SSRF y secretos:** no hay superficie nueva ni secretos en el diff.

**Alcance**
- El diff toca solo los tres archivos previstos. Son dos commits con `--only`, mensajes en español y sin atribución a la IA. No se modificó ningún test existente, ni `CallesTable`, `Calle`, `Incidente` o migraciones.

**Pendiente declarado por el plan (no es un ítem):** la vista en navegador del `<select>` (claro y oscuro, escritorio y móvil, teclado) queda sin verificar en este carril; la hace el arquitecto sobre develop integrado.

VEREDICTO: APROBADO
