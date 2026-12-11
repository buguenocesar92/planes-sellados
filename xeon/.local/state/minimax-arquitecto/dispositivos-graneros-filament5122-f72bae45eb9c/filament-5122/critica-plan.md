<!-- crítica: claude (claude-fable-5-2), 2026-11-30T14:56:30-03:00 -->
**Veredicto: el plan es ejecutable y sus referencias al código son correctas; quedan 5 objeciones, ninguna de seguridad.** Las dos primeras son rojos que valdrían por una causa equivocada.

## Objeciones

1. **Dos rojos valen con cualquier fallo (Tarea 1 paso 6 y Tarea 2 paso 1).** `verificar.sh:89-92` da por bueno un `--rojo` con cualquier código distinto de 0. Además `comprobar-entrega.sh:111` ignora los bloques `rojo=1`, así que la compuerta tampoco lo detecta. Un fallo de docker, MariaDB sin arrancar (`suite.sh:34`, salida 3) o un 137 por memoria cuenta como rojo válido. La regla «Rojos válidos» solo fija la causa para `filament-todos.py` y `audit-cero.sh`.
   - **Tarea 1 paso 6:** redirigir la salida a `/home/cesar/ai-worktrees/dispositivos-graneros-filament5122/.superpowers/minimax/filament-5122/hash-rojo.log` y registrar después, sin `--rojo`: `grep -E "^ *Tests: +1 failed, 5 passed" <log> && grep -F "el lock esta en sintonia con el manifiesto" <log>`. El archivo tiene 6 tests (`ComposerLockDeReleaseTest.php:145-201`) y solo el de `:145` debe fallar; si falla también el de `:155`, el hash calculado está mal.
   - **Tarea 2 paso 1:** redirigir a `assets-rojo.log` y registrar en verde: `grep -E "^ *Tests: +[0-9]+ failed" <log> && grep -F "public/js/filament/" <log>`. Es la lista de desfasados de `AssetsDeFilamentAlineadosTest.php:37,44`.
   - Si alguno de los dos `grep` no sale 0: `bloqueo.md`.

2. **El rojo de `audit-cero.sh` depende de que el implementador lea «salió 1, no 2».** Con `--rojo`, la salida 2 (sin red o sin JSON, `audit-cero.sh:13-15`) también devuelve 0. Corrección: reemplazar ese `--rojo` por una verificación verde y mecánica, que se registra una vez antes del update y no se repite:
   `verificar.sh filament-5122 1 'o="$(bash /home/cesar/ai-worktrees/_planes/filament-5122/audit-cero.sh)"; rc=$?; echo "$o"; test $rc -eq 1 && echo "$o" | grep -qE "filament/\*: \[.+\]" && echo "$o" | grep -qF "otros: []" && echo "$o" | grep -qF "league/csv: []"'`
   Los textos salen de `audit-cero.sh:23-25`. El literal verde posterior (verificación 3 y Final 3) queda igual.

3. **`composer validate` no tiene línea base (Tarea 1 verificación 4).** Si ya falla en BASE por algo ajeno, el implementador se bloquea tras el update y culpa al cambio. Corrección: agregar al Paso 0 `verificar.sh filament-5122 1 'php /home/cesar/ai-worktrees/dev26/composer/composer.phar validate --no-check-publish --no-check-all'`; si sale distinto de 0, `bloqueo.md` antes de tocar nada.

4. **PHPStan puede morir por memoria en vez de dar error.** `php85-test:5` limita el contenedor a `--memory=2g` y el plan pide `-d memory_limit=2G --memory-limit=2G` (Paso 0.3, Tarea 1 verificación 9, Final 2). PHP nunca llega a su propio límite: el kernel mata antes, con 137 y sin mensaje. El CI usa 1G (`ci.yml:142`). Corrección: usar `-d memory_limit=1G ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress` en los tres literales.

5. **El Diagnóstico describe mal el barrido.** Dice que la heurística «solo lee `$table->`», pero `barrido-string.py:14` usa `\$\w+->`, que sí casa con `$tabla->`. No cambia la conclusión (la revisión manual de los 16 campos coincide con el código), pero hay que corregir la frase. También `ci.yml:126-131` es `:127-131`.

## Riesgos NO VERIFICADOS

- **Delta de Filament 5.12.1/5.12.2:** el worktree no tiene `vendor/`, así que no pude contrastar `callMountedAction`, la regla `string`, `prohibited`, `OptionsArrayStateCast` ni las firmas de `RequestPasswordReset`. La única red es el humo de la verificación 8 y la suite final.
- **Cambio de correo del perfil:** `->profile(isSimple: false)` pasa a exigir verificación en producción y no hay ningún test de perfil (`tests/Feature/*Perfil*` y `*Profile*` no existen). El `reporte.md` debe nombrarlo como «cambio de comportamiento sin test» para decidirlo antes de fusionar a `main`.
- **Hash `17183696afc3072b729e706452d222ce`:** no lo pude recalcular; el paso 5 de la Tarea 1 lo protege con parada.
- **Entorno:** la opción `--base` de `universal-pattern-detector`, la imagen `seguridad-graneros-app:php2shell-8.5.12` y `core.hooksPath` en el worktree. `--base` sí existe en `red-team-fuzzer:11`.
- **Barrido de texto parcial:** no tuve grep. No encontré otros usos del hash viejo ni tests que afirmen el piso `^5.10` en lo leído, pero `docs/`, `tools/` y `.github/` no se barrieron completos.

## Verificado sin objeción

- **Líneas citadas:** `composer.json:15,19,35,61-64,91`, `CLAUDE.md:438` (literal exacto para el `sed`) y `ComposerLockDeReleaseTest.php:33,51,155-160`, con solo dos apariciones del hash.
- **Tests:** los 19 archivos nombrados existen.
- **Ayudantes:** existen todos y hacen lo que el plan dice. `comparar.sh:9` falla si la suite no termina, `solo-filament.py:29` exige al menos un cambio y `alcance.sh:17` exige árbol limpio.
- **Credencial:** `composer-privado.sh:10` la pasa solo por entorno y `carga-segura:185-186` la hereda sin ponerla en argumentos ni en el log; el código de salida se propaga (`:209-212`).
- **Hook:** `phpstan.neon:19-21` solo analiza `app` y `tools`, así que el `pre-commit` no corre PHPStan sobre el test; solo gitleaks y Pint.
- **Compuerta:** `comprobar-entrega.sh:29-32` casa con el esquema de registros del plan y `.superpowers/` está ignorado (`.gitignore:61`).
- **Barrido de `app/`:** 16 campos de texto, 7 `Select`, un `FileUpload`, sin `CheckboxList`, `ToggleButtons` ni exportaciones. `Ingresar.php:49,78,96` y `SolicitarRecuperacion.php:70,106` coinciden con el Diagnóstico.

CRITICA: OBJECIONES
