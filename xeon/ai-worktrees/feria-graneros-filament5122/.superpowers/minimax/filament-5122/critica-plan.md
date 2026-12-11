<!-- crítica: claude (claude-fable-5-2), 2026-11-30T16:10:34-03:00 -->
Ya contrasté el plan con el repo, los ayudantes y la compuerta: el plan no pasa, hay cuatro objeciones que lo bloquean o lo dejan ambiguo y cuatro menores.

No tuve shell ni grep (solo lectura de archivos), y `vendor/` no existe en el worktree, así que lo que dependía de eso va marcado NO VERIFICADO.

## Objeciones

1. **Los escáneres del Final casi seguro cortan el carril, y la compuerta los exige en 0.**
   - Evidencia: `comprobar-entrega.sh:150-163` exige `red-team-fuzzer` y `universal-pattern-detector` con salida 0 si el diff toca algo que no sea `.md`/`.txt`/`docs/`/`.superpowers/`. Ninguno excluye `public/js/filament/` (`red-team-fuzzer:45`, `universal-pattern-detector:935-938`) y solo saltan `*.min.js` (`:491`, `:1596`). Los 36 JS compilados de Filament no llevan ese sufijo.
   - Consecuencia: si un escáner sale 1, la regla de la ronda 2 manda `bloqueo.md` después de todo el trabajo. El plan no dice que se hayan probado sobre un diff equivalente (NO VERIFICADO).
   - Corrección: el arquitecto corre ambos escáneres con `--base` sobre la republicación equivalente de otro repo y anota el resultado en el Diagnóstico. Si salen 1, define en el plan la salida concreta. Además, mover Final 6 y 7 al cierre de la Tarea 2, antes de la suite completa, para fallar barato.

2. **El rojo del piso no existe, aunque la respuesta a la crítica dice que sí.**
   - Evidencia: `plan.md:322` afirma «dos rojos separados, `filament-todos.py` y el piso». La Tarea 1 solo registra en rojo `filament-todos.py` (`plan.md:218`). El `sed` de `composer.json:15` se aplica sin test que falle antes.
   - Corrección: antes del paso 2 de la Tarea 1, registrar con `--rojo` este literal, y repetirlo sin `--rojo` tras el `sed`:
     `python3 -I -c "import json;r=json.load(open(\"composer.json\"))[\"require\"][\"filament/filament\"];print(r);exit(0 if r==\"^5.12.2\" else 1)"`

3. **El reintento del test inestable no es ejecutable al pie de la letra** (`plan.md:299-303`).
   - Faltan el comando literal, la ruta del archivo y si se registra con `verificar.sh`. «Con la carga más baja» no es una instrucción.
   - Además el segundo intento de Final 1 sobrescribe `suite-final.log`.
   - Corrección: escribir la orden SUITE completa con `tests/Feature/RecuperacionDeContrasenaEncoladaTest.php` como argumento final, nombre `fe5122-reintento` y salida a `reintento.log`. Fijar el criterio de «pasa» como `grep -E "^ *Tests: +[0-9]+ passed" reintento.log` sin `failed`. Antes de repetir Final 1, copiar `suite-final.log` a `suite-final-1.log`. Borrar «con la carga más baja».

4. **El rojo de contenido de la Tarea 2 puede valer por la causa equivocada** (`plan.md:264`).
   - `cmp -s` sale 2 si falta un archivo, y el rojo contaría igual. El paso 1a solo mira `composer show`.
   - Las tres rutas de `vendor/` son NO VERIFICADAS aquí; las tres de `public/` sí existen.
   - Corrección: añadir al literal de 1a
     `&& test -f vendor/filament/forms/dist/components/select.js && test -f vendor/filament/tables/dist/components/columns/select.js && test -f vendor/filament/filament/dist/index.js`

5. **La credencial puede fallar en el primer paso.**
   - `composer-privado.sh:8` usa `timeout 10 gh auth token --user muni-graneros`. La memoria del proyecto registra que ese comando se cuelga en este equipo, lo que daría salida 65 en Paso 0.2.
   - El plan no dice que la receta se haya probado desde una sesión no interactiva como la del constructor (NO VERIFICADO).
   - Tampoco está verificado que `carga-segura` no registre el entorno del proceso, donde viaja `COMPOSER_AUTH` (NO VERIFICADO).
   - Corrección: el arquitecto confirma ambas cosas y lo anota en las Reglas comunes.

6. **El diagnóstico de `fillForm` tiene citas corridas y omite un dato.**
   - `'ferias' =>` está en `FiscalizadorVariasFeriasTest.php:159,181,201` y `AdminAbsorbidoEnPanelTest.php:123,141,161`, no en `158,180` ni `122,140,160`.
   - Ambos `Select` usan `->relationship(` (`FiscalizadorResource.php:54`, `UserResource.php:93`), que el plan no menciona.
   - La afirmación «`'ferias' => []` no entra al camino nuevo» y la ausencia de hooks `updating*` en `app/` quedan NO VERIFICADAS.
   - Corrección: arreglar las líneas, nombrar `relationship()` y dejar escrito que la única prueba de esa conclusión es Final 1.

7. **La afirmación «ningún test lee `composer.json`, el lock ni `CLAUDE.md`» no pude reproducirla** (`plan.md:157`).
   - Revisé `AuditoriaDeDependenciasBloqueaTest.php:19,44-49` (solo lee workflows y entrypoints) y `AssetsDelPanelPublicadosTest.php:21` (solo assets bajo `/vendor/`). El resto queda NO VERIFICADO.
   - No bloquea, porque Final 1 lo cubriría, pero conviene pegar la salida del `grep` en el plan.

8. **La deriva previa de assets se decide tarde.**
   - Si `assets-base.txt` (Paso 0.5) trae rutas fuera de `public/(js|css|fonts)/filament/`, la Tarea 2 paso 2 bloqueará sin remedio (`plan.md:272`).
   - Corrección: añadir a Paso 0.5 la verificación
     `test -z "$(cut -c4- <ruta absoluta de assets-base.txt> | grep -vE "^public/(js|css|fonts)/filament/")"`, y `bloqueo.md` si falla.

## Lo que sí coincide con el código

- `composer.json:15` y `:34`, y `CLAUDE.md:221` y `:227`, calzan con los `sed`.
- Las citas de `ci.yml` (`:79`, `:177`, `:180-188`, `:191`, `:197`, `:216`, `:255-424`) y `phpunit.xml:29-30` son correctas.
- El hook `.githooks/pre-commit:35-36` sale tras gitleaks si no hay `.php` preparados.
- HEAD es la BASE declarada.
- `--base` y `--with-semgrep` existen en los escáneres, con salidas 0/1/2.
- Los ayudantes hacen lo que el plan dice.
- La compuerta ignora los bloques `--rojo` (`comprobar-entrega.sh:111`).

CRITICA: OBJECIONES
