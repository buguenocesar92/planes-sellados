Reviso el diff, los tests y `verificacion.txt` de seg-e2e-develop-r2 contra el plan. No hay revisión anterior, así que ningún ítem lleva [REPETIDO]. Las dos tareas cumplen el plan y apruebo con dos observaciones menores que no bloquean.

**Tarea 1 (`retry-all-errors` en `/root/.curlrc`)**
- Cumple. Los cuatro pasos «apt y curl robustos» de `ci.yml` agregan `retry-all-errors` solo a la línea de `/root/.curlrc`.
- La escritura de `$HOME/.curlrc` y el `timeout-minutes: 8` de setup-php siguen igual.
- El test busca la línea por su destino `/root/.curlrc`, no por su contenido. Así no lo engañaría un `retry-all-errors` puesto solo en el `.curlrc` de `$HOME`.
- `verificacion.txt` muestra primero un fallo real en la aserción esperada (línea 179) y después verde. Los números de línea calzan con el diff.

**Tarea 2 (jobs livianos a GitHub)**
- Los 7 jobs livianos usan exactamente la forma recomendada, con la expresión anterior intacta entre paréntesis. Los jobs pesados no se tocaron.
- La variable solo puede mandar un job a `ubuntu-latest`. Por eso nunca envía un PR de fork a un runner propio: la condición de fork y la de dependabot se conservan en la parte de respaldo.
- El test tiene cinco candados:
  - la presencia de la variable;
  - la expresión anterior intacta;
  - los jobs pesados sin la variable;
  - un candado sobre todos los workflows (`glob`): exactamente esos 7 jobs miran la variable;
  - una tabla de verdad que evalúa la expresión real del YAML, no una traducción a mano.
- `verificacion.txt` muestra la tarea 2 primero en rojo (4 fallos) y después en verde, con el mismo comando las dos veces.
- El job `tests` declara MariaDB y Redis como `services` y no usa `/var/lib/ci-xeon`, `/dev/vdb` ni variables `XEON_*`. Lo comprobé en `ci.yml:249-475`, y está anotado en `reporte.md`.
- La documentación quedó en `docs/CI-RUNNERS-XEON.md` y explica cómo volver al Xeon ante «spending limit».
- La verificación final pasó en verde, y `red-team-fuzzer` dio 0 hallazgos altos y 0 medios.
- **Seguridad y alcance:** no hay secretos ni cambios fuera de alcance. Los 8 hallazgos bajos de `universal-pattern-detector` son de archivos `.tsx` de commits anteriores.

**Observaciones menores (no bloquean)**
1. **Comando del rojo distinto al del verde.** En `.superpowers/minimax/seg-e2e-develop-r2/verificacion.txt:1`, el rojo de la Tarea 1 usó el candado `/home/cesar/ai-worktrees/_planes/seg-suite.lock` y el verde (línea 33) usó `_plans`. El plan pedía «comando idéntico». La diferencia está solo en la ruta del candado de `flock`, y la salida prueba que el test sí corrió y falló donde debía. En rondas futuras, conviene registrar el rojo con el mismo comando exacto. No pido rehacerlo.
2. **Docblock con un parámetro que no existe.** En `tests/Feature/JobsLivianosEnGitHubTest.php:297-299`, el docblock de `funcionDeGithubDeLosJobsLivianos()` declara `@param array<string, mixed> $contexto`, pero la función no recibe ese parámetro. Corrección: borrar esa línea `@param`. PHPStan no lo ve porque solo analiza `app`.

VEREDICTO: APROBADO
