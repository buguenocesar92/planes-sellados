<!-- crítica: claude (claude-fable-5-2), 2026-11-30T15:27:27-03:00 -->
# Crítica del plan `filament-5122` (rrhh-graneros)

El plan es ejecutable casi entero, pero tiene un hueco real: el humo dirigido y la suite final pueden salir verdes sin probar nada. Hay además dos reglas ambiguas para un implementador literal y falta un candado permanente del piso.

No tuve Bash ni Grep en esta sesión: no ejecuté git, composer, docker ni tests. Lo que no pude comprobar va marcado NO VERIFICADO.

## Objeciones

1. **El humo de la verificación 8 y la suite final pasan aunque los tests del delta ya fallen en BASE.**
   - `comparar.sh:12-13` solo detecta fallos nuevos por nombre; un test que ya fallaba en `suite-base.log` queda enmascarado.
   - Paso 0, verificación 2 (plan:206) solo exige que exista la línea `Tests:`, no que la suite de BASE esté sana.
   - El riesgo es concreto: `suite.sh:38-40` pasa solo `APP_*`, `DB_*`, `REDIS_*` y `HOME`, mientras el CI hace `cp .env.example .env` + `key:generate` (`ci.yml:108-111`). La frase «el CI no… pide variables extra» (plan:24) ignora las variables `MFA_*`, `SESSION_*`, `SEGURIDAD_*`, etc. de `.env.example`.
   - `comparar-completa.sh:10` solo exige `passed final ≥ passed base`, así que tampoco lo detecta.
   - **Corrección A**, nueva verificación 7 del Paso 0: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 1 'test -z "$(bash /home/cesar/ai-worktrees/dev26/normalizar-fallos.sh pest < /home/cesar/ai-worktrees/rrhh-graneros-filament5122/.superpowers/minimax/filament-5122/suite-base.log | grep -E "EscaladaAlCrearCuentaTest|PanelImportarDotacionTest|PanelSolicitudesTest|TemaMuniUiPublicadoTest|ImportarDotacionEstadoDelServidorTest|AssetsDelPanelPublicadosTest")"'`. Si sale ≠ 0: `bloqueo.md`.
   - **Corrección B**, añadir al final del literal de la verificación 8 de la Tarea 1: `&& l="$(grep -E "^ *Tests: " /home/cesar/ai-worktrees/rrhh-graneros-filament5122/.superpowers/minimax/filament-5122/rh5122-humo.log | tail -1)" && echo "$l" | grep -qE "[0-9]+ passed" && ! echo "$l" | grep -qE "failed|skipped"`.
   - **Corrección C**: borrar de plan:24 «ni pide variables extra» y escribir que el CI carga `.env.example`, que `suite.sh` no lo reproduce y que por eso la línea base se mide y se filtra con la corrección A.

2. **El objetivo declarado («fijar el piso») no deja ningún test permanente.**
   - El rojo del piso (plan:229) es un one-liner que vive solo en `verificacion.txt`. Nada en la suite impide que una edición posterior devuelva `composer.json:19` a `^5.10`.
   - El repo ya protege sus pines así: `tests/Unit/PinDeFilamentShieldTest.php:166-173` y `tests/Unit/MfaVersion1262Test.php:15`.
   - «Fuera de alcance» (plan:346) excluye tests, lo que contradice el objetivo.
   - **Corrección**: anteponer una tarea que cree `tests/Unit/PisoDeFilamentTest.php` con dos casos. El primero exige que `require['filament/filament']` sea exactamente `^5.12.2`; el segundo, que todo `filament/*` de `packages` + `packages-dev` del lock cumpla `version_compare(ltrim($v,'v'),'5.12.2','>=')`.
   - Se registra en rojo antes del paso 2 con `php85-test … vendor/bin/pest tests/Unit/PisoDeFilamentTest.php` y en verde con el mismo literal después del update.
   - Hay que añadir `tests/Unit/PisoDeFilamentTest\.php` a las regex de alcance (plan:257, 299, 314) y al commit de la Tarea 1.
   - Con un `.php` preparado, `.githooks/pre-commit:35-54` corre Pint: el plan debe fijar el texto ya en forma Pint.

3. **La regla de rojos se contradice.**
   - plan:70 dice que cada `--rojo` se re-registra «con el mismo literal», y la línea siguiente lo limita a `filament-todos.py` y `audit-cero.sh`.
   - Dos rojos quedan sin verde literal: el del piso (plan:229, su verde es la verificación 4, otro literal) y el de `public/` (plan:287, su verde es la verificación 2 de la Tarea 2).
   - La compuerta no lo exige (`comprobar-entrega.sh:111` ignora `rojo=1`), pero un implementador literal no sabe cuál regla aplicar.
   - **Corrección**: reemplazar la frase por la lista cerrada. Mismo literal en verde: `filament-todos.py` (verificación 1b) y el `cmp` de la Tarea 2. Añadir explícitamente el verde literal del rojo del piso tras el paso 2 y el del rojo de `public/` tras el commit de la Tarea 2; ambos dan 0.

4. **El re-registro tras el commit de la Tarea 1 es ambiguo.**
   - plan:266-268 dice «las verificaciones que comparan `--numstat` o `sha256` contra BASE y la de alcance». La verificación 10 usa `sha256` pero no contra BASE.
   - **Corrección**: escribir «re-registrar, con el mismo literal, las verificaciones 4, 5 y 6 de esta tarea (no la 10)».

5. **La verificación 1a de la Tarea 2 depende del formato de `composer show`.**
   - El `grep -E "^versions : \* v5\.12\.2$"` (plan:272) falla ante un espacio final o un aviso, y eso produciría un `bloqueo.md` falso. NO VERIFICADO: no hay `vendor/` en el worktree.
   - **Corrección**: `python3 -I -c "import json,sys;d=json.load(open(\"vendor/composer/installed.json\"));m={p[\"name\"]:p[\"version\"] for p in d[\"packages\"] if p[\"name\"].startswith(\"filament/\")};print(m);sys.exit(0 if m and set(m.values())=={\"v5.12.2\"} else 1)"`. Cubre los 11 paquetes y no depende del formato.

6. **La Tarea 2 no anticipa que `filament:assets` publica assets de todos los paquetes, no solo de Filament.**
   - `AssetsCommand.php:25-67` (vendor 5.12.2 de `laravel-muni-ui-foco-primario`) recorre todo lo registrado en `FilamentAsset`.
   - El plan ya manda detenerse si aparece una ruta ajena (plan:282), pero el Paso 0.5 guarda `assets-base.txt` sin mirarlo, así que el bloqueo llegaría recién tras el update.
   - **Corrección**: añadir al Paso 0.5 la verificación `test -z "$(cut -c4- <ruta>/assets-base.txt | grep -vE "^public/(js|css|fonts)/filament/")"`. Si sale ≠ 0: `bloqueo.md` antes de la Tarea 1.

## Lo que contrasté y está bien

- **Ediciones exactas**: `composer.json:19` es `"filament/filament": "^5.10",` con ocho espacios, `:35` es `filament/upgrade ^5.10` y `:88-89` fija la plataforma 8.5. `CLAUDE.md:274` calza con el `sed`.
- **CI**: el job `tests` está en `ci.yml:38-131` y no siembra.
- **Sincronía lock/json**: `PinDeFilamentShieldTest.php:212-219` recalcula el `content-hash` y está en la verificación 7, así que un lock desincronizado se detecta.
- **Barrido del delta**: `UserResource.php:88-112`, `ImportarDotacionPage.php:94` y `SolicitudResource.php:108` son lo que dice el plan. Los `fillForm` con `roles` están en `EscaladaAlCrearCuentaTest.php:60,80,98`. Ninguno de los seis tests del humo tiene `skip`.
- **Assets**: son 47 archivos publicados (36 js, 3 css, 8 fonts). Las tres rutas `dist/` del `cmp` existen en el vendor 5.12.2 de referencia. `filament:upgrade` solo publica y limpia `config`, `route` y `view` (`UpgradeCommand.php:18-23`).
- **Credenciales**: `composer-privado.sh:8-10` entrega el token solo por entorno y `carga-segura` no registra entorno ni línea de comando. Ningún comando del plan lo imprime.
- **Escáneres**: `--base` existe en `red-team-fuzzer:569` y `universal-pattern-detector:1770`; `--with-semgrep` en `:1773`; salidas 0/1/2 como dice el plan.
- **Despliegue**: `cd.yml:277` es el job `desplegar` y su condición con `RUTA_DESPLIEGUE` está en `:298-301` (el plan cita `:277-299`).

## NO VERIFICADO

- Que `2630ca9` sea `origin/develop` y el valor de `core.hooksPath`.
- Que existan 15 archivos con `fillForm` (confirmé 8 con lectura parcial).
- La existencia de la imagen `seguridad-graneros-app:php2shell-8.5.12`.
- El resultado de la prueba en seco y del `composer audit` sobre BASE.
- Si el worktree tiene un archivo de entorno (el arnés me bloquea comprobarlo); de existir, Laravel lo cargaría dentro de `suite.sh` y `php85-test`.

CRITICA: OBJECIONES
