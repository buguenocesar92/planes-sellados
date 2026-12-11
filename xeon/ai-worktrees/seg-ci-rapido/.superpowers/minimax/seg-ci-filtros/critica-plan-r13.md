Revisé el plan contra el código. Casi todas las referencias que cita son correctas:
- En `ci.yml`: las líneas 83, 121, 256/559/899/936, 1103, 1110, 1142, 1154 y 1158.
- En los tests: `JobsLivianosEnGitHubTest.php:28-31`, `RunnersPropiosDelCiTest.php:141-148`, `tests/Pest.php:46-48` y `VersionDePythonFijadaPorDigestTest.php:61-62`.

Además existe `~/.local/share/arquitecto-carriles/lint-workflows.sh`.

La lógica de fondo se sostiene:
- **Emulador.** Un PR con `pest=false` y `terreno=true` es imposible. Con `--no-renames` el filtro nuevo ve más archivos que `cambios-terreno`, y la regex de `ci.yml:1142` va anclada con `^`.
- **Despliegue.** El push a main corre todo por la regla 1. `imagen.yml` sigue colgando de que la corrida completa termine en `success` (`DespliegueTrasElCiTest.php:53`).
- **`ReleaseSinRepetirLaSuiteTest.php:158-160`.** Solo exige `toContain` sobre el `if`, así que el `if` ampliado no lo rompe.

Quedan estas objeciones:

1. **Un test que pasaría con el código mal: falta el caso positivo de `transcriptor/tests/`.** `EXENTOS_DE_PEST` tiene cuatro prefijos. Tres tienen un caso que da `pest=false`: `vision/app/` (g), `vision/tests/` (p) y `transcriptor/app/` (i). El cuarto no tiene ninguno; el caso z (`transcriptor/tests_extra/`) prueba lo contrario. Si el constructor deja fuera `transcriptor/tests/` del arreglo, la suite sigue verde. El test de estructura lee el arreglo del script pero no lo compara con nada, así que tampoco lo detecta.
   **Corrección:** agregar a los casos fijos `za: transcriptor/tests/test_audio.py → f/f/f/t`. En la parte de estructura, exigir que `EXENTOS_DE_PEST`, leído del script, sea exactamente `['vision/app/', 'vision/tests/', 'transcriptor/app/', 'transcriptor/tests/']`, en ese orden.

2. **El orden de las reglas es ambiguo.** El plan dice «Reglas, en orden (la primera que aplica decide)», pero la regla 2 mezcla tres cosas: la salida siempre en 0, la validación del sha y el fallo abierto de `git diff`. Además, la línea 125 justifica r2, r4 y r5 con «la regla 1 no consulta git», cuando esos casos los decide la validación de `BASE_DEL_PR`. Un constructor literal puede validar el sha antes de mirar `EVENTO` o `BASE_REF`. El resultado sería el mismo, pero emitiría `::warning` en un push, que el plan no espera.
   **Corrección:** escribir el orden explícito:
   - (0) instalar el trap;
   - (1) push o base main da todo `true`, sin git y sin warning;
   - (2) si el sha es inválido, todo `true` con warning y sin git;
   - (3) si el diff falla o sale vacío, todo `true` con warning;
   - (4) si cambió `ci.yml` o algo en `tools/ci/`, todo `true`;
   - (5) si no, aplicar los prefijos.

   En los casos a, b, r y r3, exigir además que la salida **no** contenga `::warning`.

3. **Faltan los casos de control de la parte de `->in(` y de `File::allFiles(` en la regla adicional del candado de deriva.** Solo hay control para `ls-files` y para `RecursiveDirectoryIterator(base_path())`. Un helper que ignore `dirname(__DIR__, N)` sin subcarpeta, o `->in(base_path())`, pasaría igual.
   **Corrección:** agregar como casos que deben detectarse `Finder::create()->in(base_path())` y `File::allFiles(dirname(__DIR__, 2))`. Agregar también un control negativo, que no debe detectarse: `new RecursiveDirectoryIterator(base_path('resources'))`.

4. **Falta el caso que fija que los avisos no se emiten de más.** Como `::warning` es solo texto en stdout, un constructor podría emitirlo siempre «por seguridad» y ningún test lo atraparía.
   **Corrección:** en todos los casos fuera de c, d, r2, r4 y r5, exigir que la salida no contenga `::warning`.

No encontré rutas ni APIs inexistentes ni vectores de inyección:
- `BASE_DEL_PR` se valida con regex antes de llamar a git.
- `toJSON(needs)` viaja por `env` y no se interpola en el script.
- Los scripts no imprimen las rutas del diff.

No pude correr `grep` (Bash está deshabilitado en esta sesión), así que no confirmé que ningún otro test de CI (`CiEnParaleloTest`, `PuertaDeAccesibilidadCiTest`) prohíba un `if: always()` a nivel de job. Revisé `PermisosMinimosDeJobsCiTest`, `DespliegueTrasElCiTest` y `RunnersPropiosDelCiTest`, y ninguno lo impide. Si alguno de los otros dos lo prohíbe, el plan ya manda dejarlo en `bloqueo.md`.

CRITICA: OBJECIONES
