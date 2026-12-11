## Revisión ronda 3: seg-ci-github

La revisión anterior aprobó sin hallazgos, así que no queda ningún ítem pendiente por arrastrar.

**Lo que pide el plan, contra lo que hay en el diff:**
- **El paso nuevo** (`.github/workflows/ci.yml:983-1022`, `id: kernel`): tiene el nombre exacto que pide el plan y el mismo `if: steps.filtro.outputs.redis == 'true'` que los demás. Está antes del paso `verde`.
- **Qué hace el paso:** lee el valor mediante `RUTA_PROTECTED_REGULAR` con valor por defecto. Si vale menos de 1, corre `sudo -n sysctl -w fs.protected_regular=1` y vuelve a leer el valor. Imprime siempre el valor final. Si `sudo` falla, o si el valor sigue menor que 1, deja `::error title=Kernel sin fs.protected_regular::…` y sale con 1.
- **Funciona bajo el bash de Actions** (`-eo pipefail`): el `|| sudo_fallo=1` y el `cat … || echo 0` no cortan el script antes de tiempo.
- **Los pasos verde y rojo no cambian**, y ningún otro job se toca.

**Tests** (`tests/Feature/RedisSobreviveAlReinicioEnElCiTest.php:1102-1150`):
- Leen el YAML y comprueban el `if`, el nombre y que el paso vaya antes del `verde`.
- Revisan el texto del script: termina en `exit 1` y contiene `::error`.
- Ejecutan el script de verdad con `Symfony\Component\Process\Process`, con un `sudo` falso en el PATH. Cubren cuatro casos:

| Kernel | `sudo` | Resultado esperado |
|---|---|---|
| 0 | falla | sale 1, con `::error`, e imprime antes `fs.protected_regular=0` |
| 1 | — | sale 0 y no llama a `sudo` |
| 0 | dice que sí pero no cambia nada | la segunda lectura lo atrapa y sale 1 |
| 0 | funciona | sale 0 con el kernel en 1 |

  Prueban el comportamiento real, no sólo el texto.

**Verificaciones:** `verificacion.txt` cuadra con el diff:
- Hay un rojo real: 2 tests fallan porque el paso no existe.
- Hay un verde de la tarea 1 con 58 tests y 468 aserciones.
- Hay un verde final con el comando exacto del plan, ruta `_planes` incluida.
- `red-team-fuzzer` y `universal-pattern-detector` salen 0, sin hallazgos ALTO ni MEDIO.
- Hay dos bloques en rojo que no cuentan: uno murió por el `vendor/` que faltaba y el otro corrió con la ruta de lock `_plans` en vez de `_planes`. Los verdes posteriores con el comando del plan los sustituyen. Además, `verificacion.txt` es de solo anexar, así que no se pueden borrar.

**Seguridad:** no hay entradas controladas por terceros ni secretos. El único privilegio que se usa es `sudo -n` en el runner efímero, que es justo lo que pide el plan.

**Detalles que no bloquean:**
- Las carpetas temporales del test no se borran al terminar.
- La tabla de `reporte.md` quedó desactualizada: dice 463 aserciones, de una ronda anterior.

VEREDICTO: APROBADO
