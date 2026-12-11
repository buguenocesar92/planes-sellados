> **r2 de `deps-audit` (2-dic, decidido por el orquestador).** El código no cambia: es el del r1 hasta `b9d68ff`.
> Motivo: su evidencia remota apuntaba al PR integrado #20, que no contiene la ronda 2 (b9d68ff, el test endurecido), porque se acordó con el coordinador llevarla en el PR #23; esas comprobaciones quedaron en rojo permanente. La evidencia remota vigente es #23 (develop + b9d68ff), según la enmienda del PR #23 que ya trae el plan. Como `verificacion.txt` es solo de anexar, la evidencia se rehace en este slug; los rojos TDD del r1
> quedan como historia en `.superpowers/minimax/deps-audit/verificacion.txt`.

# Plan: deps-audit — `composer audit` en cero en hefesto-cotizador

Repo: `buguenocesar92/hefesto-cotizador` (Hefesto, cuenta personal). Worktree:
`~/ai-worktrees/hefesto-cotizador-deps-audit`, rama `bugfix/claude-deps-audit`, creada desde `origin/develop`
(`c854948`). PR destino: `develop`.

Objetivo: cuando la instalación del CI vuelva a funcionar, el paso «Auditoría de dependencias (composer audit)»
(`.github/workflows/ci.yml:143-144`, `composer audit --no-dev --format=plain`) debe pasar. Hoy fallaría. Además se
deja un script en `tools/security/` que falla si `composer audit --locked --format=json` informa avisos, y que toma
como fallo un JSON que no se puede leer.

## Diagnóstico

`composer audit --locked --format=json` sobre el lock de `origin/develop` (corrido por el arquitecto el 2-dic):
hay 27 avisos en 12 paquetes. Todos son paquetes de producción, así que también rompen `--no-dev` en el CI.

| Paquete | Línea en `composer.lock` | Versión | Aviso (rango afectado) | Mínima limpia |
|---|---|---|---|---|
| symfony/routing | 9979-9980 | v8.1.11 | CVE-2026-133746, CVE-2026-133754 | 8.1.12 |
| symfony/http-kernel | 8488-8489 | v8.1.11 | CVE-2026-133743 | 8.1.12 |
| symfony/html-sanitizer | 8335-8336 | v8.1.11 | CVE-2026-133756 | 8.1.12 |
| symfony/mailer | 8598-8599 | v8.1.10 | CVE-2026-133751, CVE-2026-133755 (`>=8.1.0,<8.1.12`) | 8.1.12 |
| league/csv | 3970-3971 | 9.28.0 | PKSA-kwst-yd6p-pksp (`<9.28.1`, `>=9.29,<9.29.1`) | 9.28.1 / 9.29.1+ |
| filament/filament | 1852-1853 | v5.11.0 | 3 avisos (`>=5.0.0,<5.12.1`) | 5.12.1 |
| filament/actions | 1803-1804 | v5.11.0 | 5 avisos (`<5.12.1`) | 5.12.1 |
| filament/support | 2146-2147 | v5.11.0 | 1 aviso (`>=5.7.0,<5.12.1`) | 5.12.1 |
| filament/forms, notifications, schemas, tables | (mismo bloque filament) | v5.11.0 | 10 avisos (`<5.12.1`) | 5.12.1 |

El log del PR #8 (job `142908164780`) confirma que el CI instala justo esas versiones (`symfony/routing (v8.1.11)`,
`symfony/mailer (v8.1.10)`, `league/csv (9.28.0)`, `filament/* (v5.11.0)`). El paso de auditoría no llegó a correr
porque la instalación falla antes. Eso lo corrige el PR #8 (token de paquetes privados), no este plan.

**Lo que el encargo no decía y cambia el plan:**

1. **Filament también está afectado.** Si solo se suben symfony y league/csv, quedan 19 avisos de filament y el
   paso de auditoría sigue rojo. Lo comprobé: con el update acotado de los 6 paquetes, `composer audit` sigue
   listando `filament/actions, filament/filament, filament/forms, filament/notifications, filament/schemas,
   filament/support, filament/tables`.
2. **El PR #17 (`feature/filament-5-12-2-seguridad`) ya tiene el arreglo completo del lock.** Son tres commits
   sobre `c854948`:
   - `229c5e7` deps: filament 5.12.2 por 18 avisos de seguridad (<5.12.1)
   - `ec45408` deps: rehacer el lock de filament 5.12.2 con cambios mínimos
   - `5994b85` deps: symfony 8.1.12/8.1.13 y league/csv 9.30 por avisos de seguridad

   Su lock (`git show 5994b85:composer.lock`) da `composer audit` **sin avisos**. Cambia 18 paquetes, ninguno de
   versión mayor (ver la tabla de abajo). Además vuelve a publicar los assets de Filament en `public/`, cosa que un
   update que solo toca el lock no hace. Es lo mismo que hizo calify-fit-api en su PR #51 («Filament 5.12.2 y
   parches de Symfony 8.1», composer.json + lock + assets).
3. **Contraprueba independiente.** Regeneré el lock desde `c854948` con
   `composer update symfony/routing symfony/http-kernel symfony/html-sanitizer symfony/mailer league/csv
   --with-dependencies --minimal-changes --with symfony/routing:~8.1.12 --with symfony/http-kernel:~8.1.12
   --with symfony/html-sanitizer:~8.1.12 --with symfony/mailer:~8.1.12 --with symfony/http-foundation:~8.1.11
   --with league/csv:^9.30 --no-install --no-scripts --no-plugins`. Salen los mismos 6 cambios de symfony/csv que
   en `5994b85` (la única diferencia es league/csv 9.30.1 en lugar de 9.30.0). **Trampas encontradas:** sin
   `--with`, Composer subió `symfony/html-sanitizer` a **8.2.0**, y cuando se acotó solo el sanitizer subió
   `symfony/http-foundation` a **8.2.0** y agregó `symfony/polyfill-deepclone`. No son saltos de versión mayor, pero
   sí de versión menor que nadie pidió, el mismo tipo de desvío que ya trajo laravel-permission 7→8. Por eso este
   plan **no regenera el lock**: reutiliza los commits ya acotados del #17.

**Decisión:** la Tarea 2 trae los tres commits del #17 con `git cherry-pick`, sin regenerar nada. Si el #17 se
fusiona primero, al rebasar esta rama sobre `develop` git descarta los commits repetidos y el PR queda solo con el
script. Si se fusiona primero este PR, se cierra el #17 como absorbido. Los dos PR no se fusionan por separado con
locks distintos.

Diferencias de versión entre el lock de `origin/develop` y el de `5994b85`, de un total de 205 paquetes antes y 205
después:

| Paquete | Antes | Después | ¿Misma mayor? |
|---|---|---|---|
| filament/{actions,filament,forms,infolists,notifications,query-builder,schemas,support,tables,widgets} | v5.11.0 | v5.12.2 | sí |
| league/csv | 9.28.0 | 9.30.0 | sí |
| livewire/livewire | v4.4.8 | v4.4.10 | sí |
| symfony/html-sanitizer | v8.1.11 | v8.1.13 | sí |
| symfony/http-foundation | v8.1.11 | v8.1.13 | sí |
| symfony/http-kernel | v8.1.11 | v8.1.13 | sí |
| symfony/mailer | v8.1.10 | v8.1.12 | sí |
| symfony/routing | v8.1.11 | v8.1.12 | sí |
| ueberdosis/tiptap-php | 2.2.0 | 2.2.1 | sí |

`composer.json`: solo cambia `"filament/filament": "^5.10.1"` → `"^5.12.2"` (línea 19). Ninguna restricción de
symfony, porque llega por laravel/framework.

**Orden de fusión (el CI de este PR depende de otros):** el CI de cualquier PR del cotizador hoy no llega a
`composer audit`, porque falla antes:
1. PR de pins: #18 (`feature/dev45-quitar-toolchain-pins`) o #12 (`bugfix/toolchain-pins-sin-nucleo`), según cuál
   elija César. Sin él, `check-toolchain-pins` deja rojo el CI.
2. PR #8 (`feature/claude-ci-composer-token`), que instala `hefesto/laravel-*` privados con token. Sin él,
   `composer install` falla.
3. Después, #17 o este PR (ver la decisión de arriba).

Hasta que 1 y 2 estén en `develop` y esta rama se rebase sobre ellos, la verificación final remota **no puede**
salir verde, y no es culpa de este cambio.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un script bash lineal (correr un comando, leer el JSON,
  decidir el código de salida) más el lock reutilizado. Un patrón sería sobreingeniería.

## Reglas para el constructor

- Solo este worktree (`~/ai-worktrees/hefesto-cotizador-deps-audit`), rama `bugfix/claude-deps-audit`. Nunca el
  checkout principal `~/Dev/personal/hefesto-cotizador`.
- Archivos que puede crear o tocar: `tools/security/check-composer-audit.sh` (nuevo, ejecutable),
  `tools/security/check-composer-audit.test.sh` (nuevo, ejecutable) y `CHANGELOG.md` (una línea en la sección sin
  publicar). Más los archivos que traen los tres cherry-picks de la Tarea 2, **tal cual** vienen.
- **Prohibido** `composer update`, `composer require` y editar `composer.json` o `composer.lock` a mano. El lock solo
  entra por los cherry-picks de la Tarea 2. Si un cherry-pick da conflicto: `bloqueo.md` con la salida literal, y
  parar la Tarea 2.
- Prohibido `composer install` y `php artisan` (no hacen falta: el script usa `--locked` y no necesita `vendor/`).
- Commits locales con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA. Sin push ni PR:
  eso lo hace el orquestador.
- No subir `CARGA_MAX_TRABAJOS` ni ninguna variable `CARGA_*`. Nada de este plan pasa por `carga-segura`, porque
  todo es liviano (bash + composer audit con red).

## Tarea 1: `tools/security/check-composer-audit.sh` y su test

**Contrato del script** `tools/security/check-composer-audit.sh [directorio]`:
- `directorio`: opcional, por omisión la raíz del repo (`$(dirname "$0")/../..`). Corre ahí
  `composer audit --locked --format=json`. El binario sale de `${COMPOSER:-composer}`, para que el test lo
  reemplace.
- Lee el JSON con `php -r` y `json_decode(..., flags: JSON_THROW_ON_ERROR)`. php es seguro en CI y en local. No usar
  jq ni python3.
- Decide **por el JSON, no por el código de salida de composer** (composer sale distinto de 0 cuando encuentra
  avisos, y también cuando hay paquetes abandonados):
  - `advisories` existe y está vacío (`[]` o `{}`): imprime `composer audit: sin avisos` y sale **0**.
  - `advisories` tiene entradas: imprime una línea por aviso, `<paquete> <advisoryId> <cve o -> <title>`, y luego
    `composer audit: N avisos en M paquetes`. Sale **1**.
  - La salida está vacía, no es JSON, el JSON no es un objeto, falta `advisories` o `advisories` no es arreglo ni
    objeto: imprime en stderr `composer audit: JSON ilegible` más los primeros 200 bytes de la salida. Sale **2**.
  - No encuentra el binario de composer: stderr `composer audit: no se encontró composer`, sale **2**.
- Los paquetes abandonados (`abandoned`) **no** lo hacen fallar. Quedan fuera de alcance.
- `set -euo pipefail`. Si composer sale distinto de 0, eso no aborta el script: se captura con `|| estado=$?`. El
  stderr de composer no se mezcla con el JSON (`2>"$tmp/err"`).

**Test** `tools/security/check-composer-audit.test.sh`. Sigue el patrón de
`tools/security/check-toolchain-pins.test.sh` (función `esperar <salida> <texto>`, `mktemp -d` y `trap`). Arma un
composer falso en `$tmp/bin/composer`, que escribe sus argumentos en `$tmp/args`, imprime el contenido de
`$tmp/salida` y sale con el código de `$tmp/codigo`. El script se invoca con `COMPOSER="$tmp/bin/composer"`. Casos,
todos obligatorios:

1. `{"advisories":[],"abandoned":[]}`, código 0 → sale 0, el texto incluye `sin avisos`.
2. `{"advisories":{},"abandoned":{}}`, código 0 → sale 0.
3. `{"advisories":{"symfony/routing":[{"advisoryId":"PKSA-pbtx-4qgh-mmkh","packageName":"symfony/routing","cve":"CVE-2026-133746","title":"x","affectedVersions":"<8.1.12"}]},"abandoned":[]}`,
   código 1 → sale 1, el texto incluye `symfony/routing` y `PKSA-pbtx-4qgh-mmkh`.
4. Dos paquetes con avisos (symfony/mailer con 2 y league/csv con 1), código 1 → sale 1, el texto incluye
   `3 avisos en 2 paquetes`.
5. `{"advisories":[],"abandoned":{"foo/bar":null}}`, código 2 → sale **0** (los abandonados no hacen fallar).
6. `no es json`, código 0 → sale 2, el texto incluye `JSON ilegible`.
7. Salida vacía, código 0 → sale 2, `JSON ilegible`.
8. `{"abandoned":[]}` (falta `advisories`), código 0 → sale 2, `JSON ilegible`.
9. `[1,2]` (JSON que no es objeto), código 0 → sale 2, `JSON ilegible`.
10. `{"advisories":"x"}`, código 0 → sale 2, `JSON ilegible`.
11. JSON truncado `{"advisories":{"a/b":[`, código 1 → sale 2, `JSON ilegible`. Un aviso real con JSON roto nunca
    cuenta como verde.
12. Después del caso 1, `$tmp/args` contiene exactamente `audit --locked --format=json`.
13. `COMPOSER="$tmp/no-existe"` → sale 2, el texto incluye `no se encontró composer`.

Al final imprime `OK: check-composer-audit` y sale 0.

**Pasos y verificación (en este orden):**

1. Escribir solo el test. Rojo (el script todavía no existe):

       bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-audit-r2 1 --rojo 'bash tools/security/check-composer-audit.test.sh'

2. Escribir el script. Verde del test:

       bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-audit-r2 1 'bash tools/security/check-composer-audit.test.sh'

3. Rojo real sobre el lock actual (el de `c854948`, todavía sin tocar). Debe salir 1 y listar symfony, league/csv
   y filament:

       bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-audit-r2 1 --rojo 'bash tools/security/check-composer-audit.sh'

4. `shellcheck` si está instalado (`command -v shellcheck`). Si no está, se anota en el commit y no se instala.
5. Commit: `git commit --only -- tools/security/check-composer-audit.sh tools/security/check-composer-audit.test.sh`,
   mensaje «security: script que falla si composer audit informa avisos o da un JSON ilegible».

## Tarea 2: lock sin avisos (los tres commits del #17)

1. `git cherry-pick 229c5e7 ec45408 5994b85`, en ese orden. Ya están en el repo local, porque
   `origin/feature/filament-5-12-2-seguridad` está fetcheado. Antes de pasar al paso 2 hay que comprobar que
   `git log --oneline -4` muestra los tres. Si hay conflicto: `git cherry-pick --abort`, `bloqueo.md` y parar.
2. Verde real con el script de la Tarea 1 sobre el lock nuevo:

       bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-audit-r2 2 'bash tools/security/check-composer-audit.sh'

3. Prueba de que ningún paquete cambió de versión mayor ni apareció o desapareció. Compara nombre + versión mayor
   del lock de `origin/develop` con el de HEAD; no debe imprimir nada:

       bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-audit-r2 2 'diff <(git show origin/develop:composer.lock | jq -r ".packages+.[\"packages-dev\"] | .[] | .name+\" \"+(.version|ltrimstr(\"v\")|split(\".\")[0])" | sort) <(jq -r ".packages+.[\"packages-dev\"] | .[] | .name+\" \"+(.version|ltrimstr(\"v\")|split(\".\")[0])" composer.lock | sort)'

4. Que el diff de `composer.json` contra `origin/develop` sea solo la línea de filament:

       bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-audit-r2 2 'test "$(git diff origin/develop -- composer.json | grep -E "^[-+] " | sort | tr -d " ")" = "$(printf "%s\n%s" "+\"filament/filament\":\"^5.12.2\"," "-\"filament/filament\":\"^5.10.1\"," | sort)"'

5. Agregar a `CHANGELOG.md`, en la sección sin publicar, la línea
   «Seguridad: Filament 5.12.2, Symfony 8.1.12/8.1.13 y league/csv 9.30 (composer audit en 0) y
   `tools/security/check-composer-audit.sh`». Commit con `git commit --only -- CHANGELOG.md`.

## Verificación final

La hace el orquestador **después** de rebasar sobre `develop` con los PR de pins y #8 ya fusionados, empujar HEAD y
abrir el PR (reemplazar `__PR__` por su número). Mientras 1 y 2 del orden de fusión no estén en `develop`, el rojo
de esta verificación no se atribuye a este cambio. Justo después del push, «no checks reported» no vale como rojo:
hay que esperar a que los checks aparezcan.

    bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-audit-r2 final 'gh pr checks __PR__ -R buguenocesar92/hefesto-cotizador --watch --interval 300 && test "$(gh pr view __PR__ -R buguenocesar92/hefesto-cotizador --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks __PR__ -R buguenocesar92/hefesto-cotizador --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'

Antes de la final, en local:

    bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-audit-r2 final 'bash tools/security/check-composer-audit.test.sh && bash tools/security/check-composer-audit.sh'

## Fuera de alcance

- Regenerar el lock con `composer update`. Se reutiliza el del #17, ya acotado (ver el diagnóstico).
- Cambiar `.github/workflows/ci.yml`. El paso `composer audit --no-dev` ya existe (línea 143-144). Llamar al script
  nuevo desde el CI se decide en otro plan.
- Los PR de pins (#12/#18), el token de paquetes privados (#8), los fallos de Pint+Pest y Playwright del #17, la
  política de workflows, dependabot y el despliegue.
- Paquetes abandonados y avisos de npm (`package-lock.json`).
- Subir symfony a 8.2 o cualquier otra versión menor que no exija un aviso.
- Cerrar el #17. Lo decide César según el orden de fusión.

## Aislamiento del constructor (regla obligatoria, 1-dic)

- **Prohibido** ejecutar `docker` o `podman` directamente (ni `inspect`, `exec`, `ps`, `logs`, `run`, `compose`), y
  también inspeccionar contenedores o procesos ajenos (`ps e`, `/proc/*/environ`, `systemctl show-environment`).
  Tampoco se leen el entorno, los `.env`, los secretos ni las credenciales de otros repos, contenedores o sesiones.
- **El motor de pruebas está fijado** en los comandos de verificación de este plan. Si el script de pruebas del repo
  usa contenedores por dentro, eso es parte del motor: se invoca solo con el comando exacto del plan, por
  `~/bin/carga-segura`, y nunca se reemplaza por llamadas propias a docker. Si el motor no arranca, falta un servicio o
  se necesita algo fuera de lo escrito: **`bloqueo.md`** con el error literal, sin buscar rodeos, y se sigue con las
  tareas que no lo necesitan.
- **`verificacion.txt` no se edita a mano nunca.** Lo escribe solo `bash $S/verificar.sh`. Una entrada manual, borrada
  o retocada rechaza la entrega completa.
- La revisión busca `docker`, `inspect`, `_PASSWORD`, `environ` y `CARGA_` en el diff, en los logs y en
  `verificacion.txt`. Cualquier aparición sin justificación en el plan rechaza la entrega.


**Enmienda del arquitecto (PR integrado #20, 2-dic).** Este carril no puede quedar verde solo: cada arreglo de CI de
cotizador (paquete privado, pins, dependencias, MFA y seeder) deja rojo lo que corrigen los otros. Por eso sus commits
se integraron con `git cherry-pick` en `bugfix/claude-ci-salud` (PR #20, hacia develop), y la evidencia remota de la
Tarea 2 y del final es ese PR. El comando exige: todos los checks en pass o skipping, que la cabeza del PR sea
`origin/bugfix/claude-ci-salud` y que cada commit de este carril tenga su equivalente (mismo patch-id) en esa rama:

`bash $S/verificar.sh deps-audit-r2 2 'gh pr checks 20 -R buguenocesar92/hefesto-cotizador --watch --interval 300 && test "$(gh pr view 20 -R buguenocesar92/hefesto-cotizador --json headRefOid -q .headRefOid)" = "$(git rev-parse origin/bugfix/claude-ci-salud)" && test -z "$(git cherry origin/bugfix/claude-ci-salud HEAD origin/develop | grep "^+")" && ! gh pr checks 20 -R buguenocesar92/hefesto-cotizador --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'` (y el mismo literal con `final`).


**Enmienda del arquitecto (PR integrado #20, 2-dic).** Este carril no puede quedar verde solo: cada arreglo de CI de
cotizador (paquete privado, pins, dependencias, MFA y seeder) deja rojo lo que corrigen los otros. Por eso sus commits
se integraron con `git cherry-pick` en `bugfix/claude-ci-salud` (PR #20, hacia develop), y la evidencia remota de la
Tarea 2 y del final es ese PR. El comando exige: todos los checks en pass o skipping, que la cabeza del PR sea
`origin/bugfix/claude-ci-salud` y que cada commit de este carril tenga su equivalente (mismo patch-id) en esa rama:

`bash $S/verificar.sh deps-audit-r2 2 'gh pr checks 20 -R buguenocesar92/hefesto-cotizador --watch --interval 300 && test "$(gh pr view 20 -R buguenocesar92/hefesto-cotizador --json headRefOid -q .headRefOid)" = "$(git rev-parse origin/bugfix/claude-ci-salud)" && test -z "$(git cherry origin/bugfix/claude-ci-salud HEAD origin/develop | grep "^+")" && ! gh pr checks 20 -R buguenocesar92/hefesto-cotizador --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'` (y el mismo literal con `final`).


**Enmienda del arquitecto (PR #23 del test endurecido, 2-dic).** El código de las Tareas 1–3 de este carril entró a
develop dentro del PR integrado #20 (fusionado en c28596e4). La ronda 2 (test endurecido, `b9d68ff`) entra por separado
en el PR #23 (`bugfix/claude-deps-audit-test`, develop + ese commit), acordado con el coordinador. La evidencia remota
de la Tarea 2 y del final pasa a ser #23: todos los checks en pass o skipping, cabeza = `origin/bugfix/claude-deps-audit-test`
y cada commit de este carril con su equivalente (mismo patch-id) en esa rama:

`bash $S/verificar.sh deps-audit-r2 2 'gh pr checks 23 -R buguenocesar92/hefesto-cotizador --watch --interval 300 && test "$(gh pr view 23 -R buguenocesar92/hefesto-cotizador --json headRefOid -q .headRefOid)" = "$(git rev-parse origin/bugfix/claude-deps-audit-test)" && test -z "$(git cherry origin/bugfix/claude-deps-audit-test HEAD origin/develop | grep "^+")" && ! gh pr checks 23 -R buguenocesar92/hefesto-cotizador --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'` (y el mismo literal con `final`).

## Crítica externa de respaldo (11-dic-2026)

La cadena automática no obtuvo crítico (código 6). Se intentó Antigravity directo con
`gemini-4-neon-high`, sin datos de cliente; no respondió dentro de dos minutos y se
canceló con código 130. No hubo observaciones que incorporar. Por autorización de César
del 11-dic, se sella con `ARQ_CRITICA_PLAN=0` dejando esta razón explícita.

PLAN_LISTO
