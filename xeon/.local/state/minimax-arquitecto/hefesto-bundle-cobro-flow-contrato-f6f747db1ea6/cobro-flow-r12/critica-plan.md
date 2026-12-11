Hay 4 objeciones al plan `cobro-flow-r12`. El núcleo está bien: las 18 líneas existen donde dice el diagnóstico, el test de guarda falla antes del cambio y pasa después, y la comprobación de alcance compara cada línea quitada con su reemplazo. Lo que falla es la verificación final, una referencia a otro plan, un dato del mensaje de commit y una línea base que falta.

**Lo comprobado contra el código real:**
- **Líneas del diagnóstico:** `ci-n8n.bats:31,32,41,42,45,46,47,101,134,135`, `harness-creds-n8n.bats:11`, `harness-esperar.bats:19,34,54,56,57` y `harness-pki-permisos.bats:28,29` son todas `! …`. Suman 18.
- **Workflows:** ningún workflow con `pull_request` contiene las cadenas vigiladas (`ci.yml:1-99`, `e2e-n8n.yml:7-21`). Por eso no espero que la conversión cause bloqueos.
- **Comprobación de alcance:** `test -z "$(git status --porcelain)"` es viable, porque `.superpowers/` está en `.gitignore:23` y `verificar.sh` escribe ahí (`verificar.sh:109`).
- **Comillas:** ningún comando del plan contiene comillas simples, así que pasan bien por `verificar.sh` (`bash -c`, `verificar.sh:175`).

## Objeciones

1. **A la verificación final le faltan los escáneres obligatorios y las precondiciones.** La sección de verificación final (`plan.md:83-89`) corre solo bats, lint y gitleaks. El paso 4 del flujo único (CLAUDE.md global) exige `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`. Ninguno de los dos aparece, y el plan anterior sí los tenía (`cobro-flow-r11/plan.md:112-119`). Tampoco están la precondición de herramientas, `actionlint` ni la guarda `git ls-files .superpowers`.
   **Corrección:** antes del ítem 1, agregar la precondición:
   `command -v red-team-fuzzer && command -v universal-pattern-detector && command -v actionlint && command -v gitleaks && command -v shellcheck && test -x "$HOME/bin/carga-segura"`.
   Después de `make lint`, agregar tres ítems:
   - `~/bin/carga-segura r12-rtf -- red-team-fuzzer .`
   - `~/bin/carga-segura r12-upd -- universal-pattern-detector --with-semgrep .`
   - `actionlint`

   En el ítem 3, agregar `git merge-base --is-ancestor b1c00c3 HEAD && test -z "$(git ls-files .superpowers)" &&` al comienzo.

2. **El paso remoto depende de otro plan.** El ítem 4 (`plan.md:89`) dice "el mismo comando remoto de `cobro-flow-r11` con el slug `cobro-flow-r12`". El plan sellado debe valerse solo. Ese comando además usa `GH_TOKEN` y un `--watch`, y está en zona sensible (CI).
   **Corrección:** copiar aquí, literal, el bloque de `cobro-flow-r11/plan.md:125` cambiando solo `cobro-flow-r11` por `cobro-flow-r12`.

3. **Dos de las 18 negaciones no eran mudas.** Son `harness-pki-permisos.bats:29` y `harness-esperar.bats:57`: cada una es la última línea de su test, así que su código de salida sí decide el resultado. El propio plan lo reconoce en `plan.md:13-14` ("que no es la última del test"). Aun así, el diagnóstico (`plan.md:16-18`) y el mensaje de commit (`plan.md:78`) dicen "18 aserciones … eran mudas", y eso quedaría como dato falso en el historial.
   **Corrección:** en el diagnóstico y en el cuerpo del commit, decir "16 aserciones del PR (…) eran mudas; las 2 que cierran su test se uniforman con la misma forma". La comprobación de alcance no cambia: sigue contando 18 líneas.

4. **Falta una línea base antes de convertir.** La regla de `plan.md:40-42` dice que un `not ok` después de convertir "revela un defecto real". Pero si un test ya fallaba antes por el entorno (falta `python3-yaml` o `jq`, que `ci-n8n.bats:12` necesita), el constructor lo reportaría como defecto real sin serlo.
   **Corrección:** antes del Rojo, agregar este paso con código esperado 0:
   `S=…/scripts; bash "$S/verificar.sh" cobro-flow-r12 1 'o="$(env LC_ALL=C bats tests/estaticos/ci-n8n.bats tests/estaticos/harness-creds-n8n.bats tests/estaticos/harness-esperar.bats tests/estaticos/harness-pki-permisos.bats)"; r=$?; printf "%s\n" "$o"; test $r = 0 && ! printf "%s\n" "$o" | grep -qE "^not ok|# skip"'`
   Y en `plan.md:40` precisar: "si la línea base falla, escribir `bloqueo.md` como fallo de entorno y terminar sin convertir; si la línea base pasó y tras convertir un test cae, es defecto real".

CRITICA: OBJECIONES
