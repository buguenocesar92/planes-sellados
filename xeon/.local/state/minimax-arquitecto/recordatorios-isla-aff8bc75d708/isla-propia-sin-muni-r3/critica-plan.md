La Tarea 2 coincide con el código real y no encontré nada que la bloquee.

**Comprobado contra el repo:**
- **Líneas que se reemplazan.** En `tests/Guardrails/MigracionesNoSeAplicanSolasEnProduccionTest.php:96-98` están `$prefijo`, una línea en blanco y el `shell_exec`. En `tests/Unit/DockerComposeDesarrolloTest.php:136-140` están `$salida = []`, `$estado`, el `exec` y la aserción con `implode`. Los dos rangos coinciden con lo que dice el plan.
- **El fragmento que se ejecuta.** Se ejecuta `$cuerpo` (líneas 92-94), que es lo correcto. Ese fragmento va de `APP_ENV_EFECTIVO=` a `esac`, luego el bloque de migrar y luego el de sembrar (`docker-entrypoint.sh:68-77`, `:99-107`, `:119-125`). No trae `set -e` y termina en un `if/else` con `echo`, así que sale con 0 en los 7 casos. La nueva comprobación de que el código de salida sea 0 no rompe ningún caso válido.
- **`'APP_ENV' => $appEnv ?? false`.** Symfony Process quita la variable cuando recibe `false`, lo que reproduce el `unset` del caso `null`. Con `''` deja `APP_ENV=` vacía, porque `??` solo actúa ante `null`. Si quitar la variable no funcionara, el proceso heredaría el `APP_ENV=testing` de phpunit.xml y el caso `null` saldría con `PUEDE_MIGRAR=1`. Ese caso fallaría a la vista, así que el test detecta el error y no da un falso verde.
- **Disponibilidad de `Process`.** `vendor/symfony/process/Process.php` existe. La firma del constructor acepta el argumento con nombre `env:`.
- **Base de datos.** `tests/Pest.php:16-18` no usa `RefreshDatabase` y `tests/TestCase.php` no toca la base, así que el paso 4 corre sin MariaDB.
- **Árbol limpio en la verificación final.** `.superpowers/` está en `.gitignore:61`, así que `bloqueo.md`, `reporte.md` y el propio plan no ensucian el `git status`.
- **Rojo del paso 1.** `red-team-fuzzer …; test $? -ne 1` solo sale con un código distinto de 0 cuando el escáner sale con 1. Un error de la herramienta (salida 2) no cuenta como rojo. Está bien planteado.

**Sin objeción, pero conviene que el arquitecto lo sepa:**
1. No pude leer el código de `red-team-fuzzer` (no está en `~/.local/bin`, `~/bin` ni `~/Dev/ai-core`, y en esta sesión no hay Bash). No sé si su regla `EXEC_VARIABLE` también marca un `new Process([... $cuerpo])`. Si lo marca, el plan ya lo resuelve: el paso 5 escribe `bloqueo.md` y PARA, sin buscar cómo esquivarlo.
2. La línea 3 del plan dice «Es la r2 de isla-propia-sin-muni» y ya es la r3. Es un detalle de redacción que no afecta la ejecución.

CRITICA: SIN_OBJECIONES
