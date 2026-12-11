Revisé el plan contra el código real: `.github/dependabot.yml`, `composer.json`, `.github/workflows/ci.yml`, `commit-1.txt` y `.git/info/exclude`.

**Lo que está bien:**
- **Citas:** son correctas. `dependabot.yml:4-15` no tiene `registries`, y `ci.yml:17` corre `composer install` sin `COMPOSER_AUTH`.
- **Reemplazos:** los dos fragmentos "antes" del paso 3 coinciden literalmente con `dependabot.yml:4-5` y `:8-11`.
- **Filtros de bats:** "registro" selecciona los tests 1 y 2, y "develop" selecciona el 3.
- **Verificación 7:** `.superpowers/` está ignorado (`.git/info/exclude:21`), así que `check-ignore` y `status --porcelain` no fallan por el plan.
- **Mensaje de commit:** no contiene ninguna palabra vetada.

**Objeciones:**

1. **Los escáneres no dicen qué hacer si marcan el registro (verificaciones finales 4, 5 y 6).** La línea `password: ${{secrets.HEFESTO_READ_TOKEN}}` puede activar una regla de "hardcoded password" en semgrep, en `universal-pattern-detector` o en `red-team-fuzzer`. La regla general es "salida 1 = hallazgo alto, se corrige", y un constructor sin criterio podría "corregir" cambiando la referencia o quitando el registro.
   **Corrección:** agregar en Restricciones: «Si un escáner marca `password: ${{secrets.HEFESTO_READ_TOKEN}}` en `.github/dependabot.yml` o en `tests/dependabot.bats`, no se modifica la línea: `bloqueo.md` con la salida del escáner (regla y archivo:línea) y PARA».

2. **Nada técnico impide fusionar este PR antes del #4 (líneas 7 y 208).** Si se fusiona antes, Dependabot presenta el token de Hefesto (`HEFESTO_READ_TOKEN`) contra `https://github.com/muni-graneros/laravel-muni-shared.git` (`composer.json:45`). Eso es usar una credencial de una entidad contra un repo de otra, y la regla global de no mezclar entidades lo prohíbe. "Depende de #4" en la descripción no lo bloquea.
   **Corrección:** abrir el PR **en borrador** y pasarlo a listo solo cuando `gh pr view 4 --json state --jq .state` dé `MERGED`. La otra opción es abrirlo con base `bugfix/claude-sin-muni`. Hay que reemplazar «PR normal (no borrador)» de la línea 7.

3. **El paso "Remoto" no tiene criterio verificable (líneas 212-217).** El CI del PR fallará en `composer install` igual que la base, así que `ci-github.sh` saldrá con un código distinto de 0. "El revisor compara los jobs fallidos con los de la base" no dice con qué run ni qué cuenta como "igual". Tal como está, no se distingue un rojo heredado de uno causado por el cambio.
   **Corrección:** fijar el criterio. Por ejemplo: «el único step fallido del run del PR es `composer install` (paso 3 del job `test`), y el último run de `develop` sobre `5a592b70` falla en ese mismo step». Que el coordinador anote los IDs de ambos runs en `verificacion.txt` con `verificar.sh`, usando `gh run view <id> --json jobs --jq '.jobs[].steps[] | select(.conclusion=="failure") | .name'`. Otra opción es declarar que el remoto se repite después de fusionar el #4.

4. **La comprobación previa puede quedar sin nadie que la ejecute (líneas 205-208).** Exige una cuenta con `admin:org`, y el propio plan dice que el arquitecto no la tiene. Si el coordinador tampoco la tiene, el flujo queda bloqueado sin salida definida.
   **Corrección:** nombrar qué cuenta la ejecuta (la que es owner de `Hefesto-spa`). Agregar: «si ninguna cuenta disponible tiene `admin:org`, `bloqueo.md` con el error literal de `gh api` (sin tokens) y se reporta a César; no se sustituye por la palabra del coordinador».

5. **El test 3 pasa vacío si `updates` no existe o está vacío (líneas 104-113).** En ese caso no protege nada. El test 2 sí falla, pero el criterio de aceptación 3 se apoya solo en el test 3.
   **Corrección:** antes del `sys.exit` del test 3, agregar `u = d.get("updates") or []` seguido de `if len(u) != 2: sys.exit("se esperaban 2 entradas en updates")`, y calcular `malas` sobre `u`.

6. **El rojo no comprueba por qué fallan los tests (paso 2, líneas 122-124).** `--rojo` da por bueno cualquier fallo de los tests 1 y 2, incluido un `AttributeError` de Python o una ruta mal resuelta en `$ARCHIVO`.
   **Corrección:** exigir que el rojo muestre los mensajes esperados. Se puede usar un comando adicional con `verificar.sh dependabot-registries 1 'bats tests/dependabot.bats --filter "registro" 2>&1 | grep -q "registro github-hefesto distinto de lo esperado" && bats tests/dependabot.bats --filter "registro" 2>&1 | grep -q "composer sin registries \[github-hefesto\]"'`. También sirve agregar a la salida esperada esas dos líneas literales.

CRITICA: OBJECIONES
