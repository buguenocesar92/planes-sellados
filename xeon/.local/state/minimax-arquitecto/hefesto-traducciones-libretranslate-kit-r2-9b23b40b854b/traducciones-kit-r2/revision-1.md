Revisé el plan, el log, el estado, `verificacion.txt` completo y los archivos tocados por las tareas 2 y 3 (`.github/workflows/ci.yml`, `ops/gateway-start.sh`, `tests/ensayo-restauracion.sh`).

**El código cumple el plan:**
- **Tarea 1:** el merge `f7662d2` usa el mensaje literal del plan. Los tres tests de aceptación están registrados (el rojo con exit 1, el verde con exit 0), y `git diff --quiet a5710bb HEAD` da 0: el merge no metió nada fuera del kit.
- **Tarea 2:** en `ci.yml:31-38` y `ci.yml:41-48` el contenido de los `run: |` tiene ahora 10 espacios, incluido el heredoc `ENVEOF`. La directiva SC2086 está en `ci.yml:25` y el diff del commit es de 17 líneas agregadas y 16 quitadas: 16 líneas con nueva sangría más la directiva. El YAML no parseaba y ahora sí; `actionlint` da 0, el test de los dos pasos «Composicion…» pasa y el diff con `-w` es exactamente la directiva. El mensaje del commit es el literal del plan.
- **Tarea 3:** las tres directivas están donde pide el plan (`ops/gateway-start.sh:4`, `tests/ensayo-restauracion.sh:34` y `:144`). Ninguna línea de código cambió; el numstat da `1 0` y `2 0`. `shellcheck` falla antes con los tres avisos y da 0 después. El mensaje del commit es el literal del plan.
- **Tarea final:** todo con exit 0 y cada comando por separado: bats (132 `ok`, sin `not ok` ni omisiones), `compileall`, `bash -n`, gitleaks sobre el árbol y sobre el historial (27 commits, sin fugas), `shellcheck --version` (0.11.0), shellcheck, actionlint, `red-team-fuzzer` (0 ALTO, 0 MEDIO), `universal-pattern-detector` (0 ALTO, 0 MEDIO, 8 BAJO ya existentes) y el árbol limpio.
- **Seguridad y alcance:** solo se agregaron comentarios de directiva y se cambió sangría. No hay cambios de lógica, secretos ni archivos fuera de lo autorizado. Los valores de `BASIC_AUTH_HASH` en `ci.yml` son sintéticos y ya estaban en el kit. Docker, push y PR no se usaron.

**CAMBIOS**

1. `.superpowers/minimax/traducciones-kit-r2/verificacion.txt` (termina en la línea 221): falta el registro de CI en GitHub que exige el plan en `plan.md:209-212`. El plan dice: «`ci-github.sh` sobre el SHA final con los pasos *Shellcheck limpio*, *Suite bats* y *Buscar secretos* en `success`; *Composicion valida* y *Composicion de la receta de deploy* se informan aparte. Su salida se registra en `verificacion.txt` con `verificar.sh` antes de `revisar`; sin ese registro no se pide revisión.» No hay ninguna corrida de `ci-github.sh` registrada. Este punto es de la persona que coordina, no de quien construye; el código no hay que tocarlo. Lo que falta:
   - publicar `feature/traducciones-kit-r2` en `dec3419`;
   - correr `ci-github.sh` sobre ese SHA y registrar su salida con `verificar.sh traducciones-kit-r2 final '<comando ci-github.sh>'`;
   - confirmar que «Shellcheck limpio», «Suite bats» y «Buscar secretos» quedan en `success` e informar aparte los dos pasos de «Composicion…».

   Si «Shellcheck limpio» sale rojo en GitHub (shellcheck 0.9.x), cuenta como rojo de la Tarea 3 (`plan.md:206-207`) y vuelve a construcción.

VEREDICTO: CAMBIOS
