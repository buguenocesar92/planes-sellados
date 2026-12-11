# Reporte: proyectos-y-entradas-r3

- Commit local: `e136924` (`fix(contenido): un repositorio de solo espacios se rechaza en vez de quedar vacío`), rama `fix/proyectos-y-entradas-r3`.
- Cambio: `app/Models/Proyecto.php` (solo la cadena vacía significa «sin repositorio») y `tests/Feature/Contenido/ProyectoTest.php` (se agrega `'   '` a los valores malos).
- Verificaciones registradas en `verificacion.txt` (todas salida 0): lint de los dos PHP, `pint --test` de los dos archivos, grep de `trim($repo)` = 0 y `final` (árbol limpio en `app` y `tests`).
- Hook `pre-commit` ejecutado en el commit (gitleaks, Pint, PHPStan sobre lo staged): pasó.
- No corrido aquí, por la regla de carga de la máquina: Pest, PHPStan del repo completo, suite, escáneres. Lo corre el CI del PR.
- No se ejecutó la corrida `--rojo` de Pest: requiere Pest y Postgres, prohibidos en esta máquina. Queda sin evidencia de que el test falla antes del cambio.
- Pendiente fuera de alcance: push, PR y merge.
