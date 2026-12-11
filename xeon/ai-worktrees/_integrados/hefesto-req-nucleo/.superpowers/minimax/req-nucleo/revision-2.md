Revisé esta ronda: el diff incremental, cada punto de la revisión anterior y `verificacion.txt` contra el plan. Los cuatro puntos de la ronda 1 quedaron corregidos y no hay cambios pendientes.

**Los cuatro puntos de la ronda 1:**

1. **Avisos en Pest:** corregido. El último bloque de verificaciones (`verificacion.txt:1270-1355` y `1387-1461`) corre sin avisos y da `Tests: N passed` en cada tarea: 4, 8, 5, 8, 9 y 4, y 38 en la suite completa del módulo.
   - El plan pedía 36 en la final. Los dos de más son los tests que pidió la revisión anterior, así que la diferencia está justificada.
   - La causa era que el worktree no tiene `.env`. Se resolvió en el script de pruebas (`pest.sh`), según dice `anexo-coordinador.md`, y no aparece `.env` en los archivos versionados.
2. **`MigracionesPortablesTest` que fallaba al azar:** diagnosticado, sin culpa del módulo. El fallo se reprodujo dos veces seguidas (`verificacion.txt:1359-1386`). Una prueba de control con `EscritorioTest`, un test que ya existía y no tiene nada que ver con el módulo, da el mismo fallo. Con `sistema_test` vacía, el test pasa solo.
   - O sea, el test depende del orden en que corre, y eso ya pasaba antes de este cambio.
   - La verificación final vacía `sistema_test` antes de correr, por indicación de `anexo-coordinador.md`, y queda en verde (`:1443-1461`). La causa probable está explicada en `reporte.md`.
3. **La regla de edición sin test:** corregido. El test nuevo en `tests/Generador/Modulos/Requerimientos/PolicyTest.php:63-72` cubre los dos casos pedidos. Su rojo está registrado con la regla revertida (`verificacion.txt:1167-1195`, `true is false` en la línea 68) y el verde con el código actual. `RequerimientoPolicy` no cambió en esta ronda.
4. **El comando de vencimiento podía saltarse emergencias:** corregido. `VencerEmergencias.php` ahora recorre con `->lazyById($this->lote())`, se quitó el `orderBy`, y el tamaño del lote es configurable con `requerimientos.vencer_lote` (mínimo 1).
   - El test nuevo en `TransicionesTest.php:153-169` usa un lote de 2 con 3 emergencias vencidas. Comprueba `Vencidas: 3` y que las tres terminan en `RegularizacionVencida`.
   - Su rojo está registrado (`verificacion.txt:1208-1244`, donde salía `Vencidas: 2`, que es justo el salto de filas) y luego el verde.

**Además:**
- PHPStan dice `[OK] No errors` y Pint pasa.
- `red-team-fuzzer` no encontró hallazgos altos ni medios. `universal-pattern-detector` marca 5 bajos, sobre el largo de algunos métodos; no bloquean.
- El alcance sigue dentro de `presets/modulos/requerimientos/` y de los tests del módulo, salvo un cambio de una línea en el archivo de configuración del módulo, que el arreglo necesita.

**Una observación que no bloquea:** `verificacion.txt:1443` y `anexo-coordinador.md:5` registran en texto plano la clave de root del MariaDB de prueba, porque va escrita dentro del comando. Son archivos locales que no aparecen en `archivos.txt`, así que no parecen estar versionados, y el contenedor es desechable. Aun así, conviene pasarla por variable de entorno en próximas corridas. Si esa clave se usa en otro lado, hay que cambiarla.

VEREDICTO: APROBADO
