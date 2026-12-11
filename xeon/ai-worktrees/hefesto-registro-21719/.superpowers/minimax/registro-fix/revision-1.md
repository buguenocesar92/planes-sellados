**Revisión de `registro-fix`, ronda 1: sin ítems de cambio.**

Contrasté el plan sellado con el diff, el commit, el archivo real del comando y `verificacion.txt`; no ejecuté nada.

- **Alcance:** un solo commit (77f99a4) que toca únicamente `app/Console/Commands/RegistroTratamiento.php` y `tests/Feature/RegistroTratamientoSalidaOcupadaTest.php`. Mensaje en español con el porqué y la aclaración de bcbac3d, sin atribución a IA. `phpstan.neon`, `app/Privacidad/Registro/`, los otros tests y `verificacion.txt`/`reporte.md` no entran en el diff.
- **Contrato 1 (comprobar antes de tocar el disco):** `escribe()` calcula `$rutas` y llama a `destinoOcupado()` antes de `File::ensureDirectoryExists()` (`RegistroTratamiento.php:132-141`). Con destino ocupado sale por `$this->error()` + `false` → `INVALID`, sin crear carpetas ni escribir un formato y el otro no.
- **Contrato 2 y 3 (mensajes):** `is_dir` sobre cada ruta da «ya existe como directorio» (`:212-216`); el recorrido hacia arriba detecta el tramo que existe y no es carpeta (`:206-210`). Seguí a mano los tres casos del dataset (`''`, `/sub`, `/x.json`) y los tres devuelven `«<salida>/ocupado»`.
- **Contrato 4 y 5:** las rutas de los mensajes nuevos son relativas a `base_path()` (`:224-227`); ningún mensaje ni código existente cambia. `escribir()` conserva el rechazo de enlaces simbólicos, y los bloques de escritura producen las mismas rutas y el mismo contenido que antes.
- **Contrato 6:** sin `try/catch` nuevo, sin `@` y sin `@phpstan-ignore`.
- **Test:** el archivo es idéntico al adjunto (lo comparé línea a línea; `cmp` sale 0). Cada caso de rechazo afirma mensaje, código y estado del disco, así que prueba el comportamiento y no solo el código de salida.
- **Seguridad:** el cambio solo añade lecturas (`is_dir`, `file_exists`, `is_link`) sobre rutas que ya pasaron `esFueraDelProyecto()`, y la recomprobación `estaDentroDelProyecto()` tras crear la carpeta sigue en su sitio (`:145`). No introduce inyección, secretos ni escritura fuera del proyecto. Un `x.json` que sea enlace a un directorio externo ahora se rechaza antes, con el mensaje nuevo, sin escribir.
- **`verificacion.txt`:** coincide con lo esperado por el plan y es coherente con el diff.

| Verificación | Resultado registrado |
|---|---|
| Rojo inicial | 8 fallan con las `ErrorException` del diagnóstico, 1 pasa, exit 2 |
| Test nuevo | 9 passed |
| Cuatro tests previos | 31 passed |
| Suite final | 40 passed |
| PHPStan completo (tarea y final) | `[OK] No errors` |
| Pint (tarea y final) | passed |
| `cmp` con el adjunto | exit 0 |
| `test ! -e graduacion && test ! -e docs/legal` | exit 0 |
| `red-team-fuzzer` | 0 alto, 0 medio |
| `universal-pattern-detector` | 0 alto, 0 medio, 2 bajo |

Los dos hallazgos BAJO del detector (`handle` con 51 líneas, constructor de `Tratamiento` con 8 parámetros) son ajenos a este diff y el plan ya decidió que no amerita patrón; no bloquean.

VEREDICTO: APROBADO
