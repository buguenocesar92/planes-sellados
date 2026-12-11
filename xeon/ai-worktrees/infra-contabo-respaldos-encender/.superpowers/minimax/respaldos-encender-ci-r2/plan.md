# respaldos-encender-ci-r2: PR #71 al día con feature/hefesto-desplegar (6 conflictos) y CI verde

> Ronda r2 del slug `respaldos-encender-ci` (plan sellado, no se reescribe). Zona sensible: respaldos, restic,
> Bucket Lock y restauración. Se construye, se revisa con Opus y la PR #71 queda abierta con CI verde, **sin merge**.

## Datos de cliente: no

## Diagnóstico (medido el 2026-12-10 en /home/cesar/ai-worktrees/infra-contabo-respaldos-encender)

1. Estado de la rama. `git status -sb` → `feature/respaldos-encender...origin/feature/respaldos-encender [ahead 18]`,
   HEAD `81f2158fbaa440fdc5c4625de243c2747958480d`, árbol limpio. `git rev-list --left-right --count
   origin/feature/hefesto-desplegar...HEAD` → `107 12`: la rama está 107 commits detrás de su base
   (`origin/feature/hefesto-desplegar` = `e92440b4941c554ff139ea2af997daa21f8e6b6a`).
2. PR #71 (`gh pr view 71 -R Hefesto-spa/infra-contabo`): OPEN, base `feature/hefesto-desplegar`, cabeza remota
   `5c550693…` (no tiene los 18 commits locales), `mergeStateStatus=DIRTY`. Checks en esa cabeza:
   `Tests (bats)=FAILURE`, `Lint=SUCCESS`, `Secretos (gitleaks)=SUCCESS`.
3. Ronda anterior (`respaldos-encender-ci`, `revision-1.md`, CAMBIOS): «falta la tercera verificación final exigida:
   checks del PR, coincidencia de HEAD y ausencia de estados distintos de pass|skipping». Se resuelve en la
   «Tarea final» de este plan (la corre el ARQUITECTO tras el push, con `ci-github.sh`). Las tareas 1-3 de esa ronda
   quedaron verdes (`verificacion.txt` del slug anterior) y no se repiten.
4. Fusión de prueba sin tocar el árbol (`git merge-tree --write-tree --name-only HEAD e92440b`): 6 archivos en
   conflicto. Hunks medidos con `git merge-file --diff3` (base de fusión `637d5b2`):
   - `Makefile` (2 hunks): (a) el `.PHONY` ocupa cuatro líneas físicas (`Makefile:48-51`); nosotros cambiamos solo la
     última (`Makefile:51`, `islas-validar respaldos-listo`); ellos cambiaron la tercera (`tenants-host-quitar
     purgas-pendientes purga-aprobar escrow-traer …`) y la cuarta (`islas-validar isla-operar recuperacion-listo
     vigia-apply monitoreo-listo registro-tls-ca registro-tls-emitir registro-tls-revisar`). (b) al final (~línea 315): nosotros el
     objetivo `respaldos-listo:`; ellos `recuperacion-listo:`, `monitoreo-listo:`, `registro-tls-ca:`,
     `registro-tls-emitir:` y `registro-tls-revisar:`.
   - `docs/dominio-hefesto-studio.md` (~línea 339): nosotros agregamos la viñeta «Con Bucket Lock de N días…»; ellos
     cambiaron la viñeta «Horario» a backup cada 6 h (decisión de César del 2026-12-01).
   - `roles/respaldos/files/hefesto-restauracion` (2 hunks): ellos (commit `f578710`, «la prueba de restauración
     cuenta solo por tabla, sin SQL libre, como fija isla-v1») quitaron `consulta`/`REGEX_CONSULTA`; nosotros
     agregamos `manifiesto` a los `local` de `probar_dump` (~línea 168) y el bloque que llama a `comparar_exactos`
     tras el bucle de conteos (~línea 213).
   - `roles/respaldos/files/respaldo` (~línea 106, `cargar_backend`): nosotros cargamos `RESPALDOS_BLOQUEO_DIAS
     RESPALDOS_CONTEOS`; ellos `RESPALDOS_MAX_HORAS` más una línea de validación.
   - `roles/respaldos/templates/general.env.j2` (~línea 5): nosotros `RESPALDOS_BLOQUEO_DIAS` y `RESPALDOS_CONTEOS`;
     ellos `RESPALDOS_MAX_HORAS`.
   - `tests/hefesto-islas.bats` (~línea 185, test «migración»): el set `nuevas`; nosotros las 5 claves de respaldos,
     ellos `monitoreo_activo monitoreo_latido_activo monitoreo_digest_verificado`.
5. Texto literal de `politica()` en `e92440b` (`git show e92440b:roles/respaldos/files/respaldo | sed -n '/^politica()/,/^}/p'`):
   ```
   politica() {
     case $1 in
       basico) POLITICA=(--keep-last 4 --keep-daily 7) ;;
       intermedio) POLITICA=(--keep-last 4 --keep-daily 7 --keep-weekly 4) ;;
       premium) POLITICA=(--keep-last 4 --keep-daily 7 --keep-weekly 4 --keep-monthly 3) ;;
       *) return 1 ;;
     esac
   }
   ```
   Viñetas de ellos en `docs/dominio-hefesto-studio.md` §6.2 (`e92440b`, líneas 331-338): «Política (sin cambios…)»
   (7 diarios + 4 semanales; premium + 3 mensuales) y «Retención máxima (declarada)», que ya dice «35 diarios, 8
   semanales, 12 mensuales y las 4 últimas copias (las de las últimas 24 h: no alargan la retención)». No contradicen
   `--keep-last 4`; nuestra viñeta de Bucket Lock aclara que `--keep-within` supera el conteo de 35 diarios dentro de
   la ventana de N+2 ≤ 35 días, sin alargar la retención máxima declarada (~5 semanas intermedio, ~4 meses premium por
   `--keep-monthly 3`). Punto de Ley 21.719: esa declaración va a la política de privacidad.
6. Choque semántico que la fusión automática NO marca: ellos agregaron `--keep-last 4` al inicio de cada política
   (`roles/respaldos/files/respaldo`, función `politica`, commit `200be3d`). Nuestros tests
   `tests/respaldos-inmutable.bats:84`, `:91` y `:96` asertan el argv exacto de `forget` sin `--keep-last 4`:
   quedarán rojos después de la fusión. El test de ellos `tests/respaldos.bats` («ningún plan retiene más que el
   techo declarado») acepta nuestro `--keep-within "$((10#$dias + 2))d"` porque su `grep -oE -- '--keep-[a-z]+
   [0-9]+'` no lo captura (lleva comillas) y no hay otra forma de opción no acotada.
7. Revisado y sin choque: `respaldos-adicionales-contabo.bats` (ellos no agregan islas: solo cambian
   `islas/control.yml` y `islas/portal.yml`), los JSON de conteos de nuestros tests (`respaldos-conteos.bats:199`,
   `integracion/restauracion-desechable.bats:49`) usan `"conteos": []`, compatible con el contrato nuevo
   `{dump, tabla, minimo}`; `roles/respaldos/defaults/main.yml` de ellos trae `respaldos_max_horas: 7`.
   `/usr/bin/ansible-playbook --version` → `ansible-playbook [core 2.20.1]` (≥ 2.20): `PATH=/usr/bin:…` delante no
   rompe los tests que llaman a ansible.
8. Revisión: por regla de César del 2026-12-10 para este carril («solo Claude Opus + modelos baratos»), crítica y
   revisión van SOLO con Claude: `ARQ_CRITICOS=opus` y `ARQUITECTO_CADENA=claude`. Por ser zona sensible, la PR
   queda sin merge y la confirmación de otra casa queda pendiente para César.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una fusión de ramas con resolución de conflictos línea a
  línea y la actualización de tres aserciones de un test; no hay comportamiento nuevo ni acoplamiento que ordenar.

## Reglas para el constructor

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`; dentro de los comandos entre comillas que
  recibe `verificar.sh`, `$S` no existe (corre con `bash -c`): ahí nunca se usa `$S`. Corre `verificar.sh` con
  `env -C /home/cesar/ai-worktrees/infra-contabo-respaldos-encender` (busca la raíz con `git rev-parse`). Trabaja SOLO en
  `/home/cesar/ai-worktrees/infra-contabo-respaldos-encender`, rama `feature/respaldos-encender`. Usa `git -C <ruta>`
  o `env -C <ruta>`; no uses `cd`.
- TDD: para cada tarea, primero `bash $S/verificar.sh respaldos-encender-ci-r2 <N> --rojo '<comando>'` (debe salir 0,
  es decir, el comando falla), después el cambio, después `bash $S/verificar.sh respaldos-encender-ci-r2 <N>
  '<comando>'` en verde. Nunca edites `verificacion.txt`, `revision-*.md`, `base.txt` ni la skill.
- Commits en español, sin atribución a IA, sin `--no-verify`, sin `*_OMITIR`, con el mensaje literal de cada tarea.
  Tarea 2: `git commit --only -- <rutas>`. Tarea 1 es un merge: git no admite `--only` durante un merge, así que se
  hace `git -C <ruta> add -- <los 6 archivos>` y `git -C <ruta> commit -m '<mensaje>'` (el worktree es exclusivo de
  este carril; los criterios exactos antes de commitear están en el paso 5 de la Tarea 1).
- Prohibido: push, PR, merge a otra rama, `git reset --hard`, `git rebase`, stash, cambio de rama, force, Docker
  (no hay `## Docker permitido`), suites completas, `make test`, subir `CARGA_MAX`, envolverte a ti mismo o a
  `verificar.sh` en `carga-segura` (solo va envuelto el comando de test).
- Prohibido leer `.env`, sops descifrado, variables de entorno de otros servicios o inspeccionar contenedores.
- Si un test resulta contradictorio con este plan, o un test de regresión de la Tarea 3 sale rojo, NO improvises
  cambios en `roles/respaldos/files/*`: escribe `.superpowers/minimax/respaldos-encender-ci-r2/bloqueo.md` con el
  nombre del test, el comando y las últimas 30 líneas de salida, y PARA.
- Si `verificacion.txt` tiene un `### VERIFICAR inicio` sin su `fin`, no lo toques: `bloqueo.md` y PARA.
- Las verificaciones con `carga-segura` pueden esperar cupo: lánzalas de a una, con timeout de Bash de 3 600 000 ms;
  nunca dos `verificar.sh` en paralelo.

## Tarea 1: fusionar origin/feature/hefesto-desplegar (e92440b) resolviendo los 6 conflictos

**Pasos**
1. `git -C /home/cesar/ai-worktrees/infra-contabo-respaldos-encender fetch origin` y comprueba
   `git -C /home/cesar/ai-worktrees/infra-contabo-respaldos-encender cat-file -e e92440b4941c554ff139ea2af997daa21f8e6b6a^{commit}`. Fusiona SIEMPRE ese SHA exacto, no la
   punta móvil.
2. Rojo: `bash $S/verificar.sh respaldos-encender-ci-r2 1 --rojo 'git merge-base --is-ancestor e92440b4941c554ff139ea2af997daa21f8e6b6a HEAD'`.
3. `git -C /home/cesar/ai-worktrees/infra-contabo-respaldos-encender merge --no-ff --no-commit e92440b4941c554ff139ea2af997daa21f8e6b6a`. Deben quedar en conflicto
   exactamente los 6 archivos del Diagnóstico. Comprobación literal (desde la raíz del worktree):
   `env -C /home/cesar/ai-worktrees/infra-contabo-respaldos-encender bash -c 'diff <(git diff --name-only --diff-filter=U | LC_ALL=C sort) <(printf "%s\n" Makefile docs/dominio-hefesto-studio.md roles/respaldos/files/hefesto-restauracion roles/respaldos/files/respaldo roles/respaldos/templates/general.env.j2 tests/hefesto-islas.bats | LC_ALL=C sort)'`.
   Si hay diferencia: `git -C /home/cesar/ai-worktrees/infra-contabo-respaldos-encender merge --abort`, `bloqueo.md` y PARA.
4. Resolver cada conflicto así (quitar todas las marcas `<<<<<<<`, `|||||||`, `=======`, `>>>>>>>`):
   - `Makefile`, hunk `.PHONY`: las líneas 1 y 2 del `.PHONY` no están en conflicto. La tercera queda exactamente
     igual a la de `e92440b`:
     `	tenants-host-quitar purgas-pendientes purga-aprobar escrow-traer despachador-credenciales bundle-empaquetar empaquetar isla-secretos isla-secreto-pegar instalar-chequeo-xeon \`
     y la cuarta y última queda EXACTAMENTE
     `	islas-validar isla-operar recuperacion-listo vigia-apply monitoreo-listo registro-tls-ca registro-tls-emitir registro-tls-revisar respaldos-listo`
     (TAB inicial, sin `\` final). Ninguna línea del `.PHONY` puede quedar duplicada.
   - `Makefile`, hunk final: conservar los DOS bloques, primero el nuestro (comentario + `respaldos-listo:` +
     receta con TAB `python3 scripts/respaldos-listo.py --raiz . --servidor $(SERVIDOR)`), luego, separado por una
     línea en blanco, el bloque completo de ellos (`recuperacion-listo`, `monitoreo-listo`, `registro-tls-*`) tal cual.
   - `docs/dominio-hefesto-studio.md`: el hunk en conflicto queda EXACTAMENTE con estas dos viñetas, en este orden
     (copiar el contenido del bloque tal cual, sin las líneas de la cerca ni la sangría de 5 espacios del plan; se
     descarta nuestra línea «backup diario 01:30…»):
     ```markdown
     - **Con Bucket Lock de N días** (R2, IC-05) todo snapshot vive al menos N+2 días (`forget --keep-within (N+2)d`).
       `--keep-within` conserva todos los snapshots de los últimos N+2 días (hasta ~4·(N+2) con backup cada 6 h, más los
       manuales), por encima del conteo de 35 diarios, pero no alarga la retención máxima declarada arriba: N+2 ≤ 35 días.
     - **Horario:** backup cada 6 h (00:30, 06:30, 12:30 y 18:30, + hasta 30 min al azar; RPO de 6 h, decisión de César del
       2026-12-01); check los miércoles 04:00 (`--read-data-subset=5%`); restauración de prueba el día 1 de cada mes ~05:00
     ```
     La línea siguiente del archivo («  (+ hasta 2 h). Todos con `Persistent=true` …») ya está fuera del conflicto y no
     se toca.
   - `roles/respaldos/files/hefesto-restauracion`, hunk `local`: la línea queda EXACTAMENTE
     `  local n=$1 motor=$2 imagen=$3 dir=$4 ext=sql archivo c maximo intentos=0 rc sql salida i=0 tabla minimo rol manifiesto`
     (sin `consulta`: ellos quitaron el SQL libre).
   - `roles/respaldos/files/hefesto-restauracion`, hunk del `jq`: la línea de ELLOS
     `    | [(.key + 1), .value.tabla, .value.minimo] | map(tostring) | @tsv' "$CONF")` seguida de NUESTRO bloque
     `if [[ $motor == postgres ]]; then … comparar_exactos "$c" "$n" "$manifiesto"` `fi` (5 líneas) sin cambios.
     Después de resolver, `grep -n 'consulta' roles/respaldos/files/hefesto-restauracion` solo puede mostrar
     `consultar` y `motivo=consulta`; `REGEX_CONSULTA` y `.value.consulta` no deben aparecer.
   - `roles/respaldos/files/respaldo`, `cargar_backend`: queda exactamente
     ```
       cargar_env "$DIR/general.env" RESPALDOS_CUOTA_BYTES RESPALDOS_CUOTA_UMBRAL RESPALDOS_CHECK_SUBSET \
         RESPALDOS_BLOQUEO_DIAS RESPALDOS_CONTEOS RESPALDOS_MAX_HORAS || true
       # Horas antes de RESPALDO_ANTIGUO: un valor raro se ignora y cmd_cuota usa su valor por omisión.
       [[ ${RESPALDOS_MAX_HORAS:-} =~ ^[0-9]{1,3}$ ]] || unset RESPALDOS_MAX_HORAS
     ```
   - `roles/respaldos/templates/general.env.j2`: tras `RESPALDOS_CHECK_SUBSET=…`, las tres líneas en este orden:
     `RESPALDOS_BLOQUEO_DIAS={{ respaldos_r2_bucket_lock_dias | int }}`,
     `RESPALDOS_CONTEOS={{ 1 if respaldos_conteos_exactos | bool else 0 }}`,
     `RESPALDOS_MAX_HORAS={{ respaldos_max_horas | int }}`.
   - `tests/hefesto-islas.bats`, test «migración»: el comentario queda
     `# desplegar-firma-canales y los tres interruptores de Uptime Kuma de observabilidad-encender (apagados; los enciende`
     `# César). respaldos-encender (2-dic): respaldos y restauración encendidos, Bucket Lock y repos adicionales`
     `# coolify/supabase. Todo lo demás sigue idéntico a a318168.`
     y el set, la unión exacta de los dos:
     `nuevas = {"islas_firma_saltar", "monitoreo_activo", "monitoreo_latido_activo", "monitoreo_digest_verificado",`
     `          "respaldos_activo", "respaldos_restaurar_activo", "respaldos_r2_bucket_lock_dias",`
     `          "respaldos_supabase_uuid", "respaldos_repos_adicionales"}`.
     El bloque `sin_islas` del test «barrido» (nuestro) debe seguir presente tras la fusión automática.
5. `git -C /home/cesar/ai-worktrees/infra-contabo-respaldos-encender add -- Makefile docs/dominio-hefesto-studio.md roles/respaldos/files/hefesto-restauracion roles/respaldos/files/respaldo roles/respaldos/templates/general.env.j2 tests/hefesto-islas.bats`
   Antes del commit: `git -C /home/cesar/ai-worktrees/infra-contabo-respaldos-encender diff --name-only --diff-filter=U` sale vacío y
   `git -C /home/cesar/ai-worktrees/infra-contabo-respaldos-encender status --porcelain | grep -v '^[MADRC] '` sale vacío (nada sin stagear ni sin seguimiento). Luego el
   commit del merge con el mensaje de abajo.

**Tests de aceptación**
- (rojo hoy) `git merge-base --is-ancestor e92440b… HEAD` sale 1 antes de la fusión y 0 después.
- (verde tras el cambio) ningún marcador de conflicto, sintaxis bash válida en los dos scripts y sin SQL libre:
  ver el comando de Verificación.

**Verificación**
`bash $S/verificar.sh respaldos-encender-ci-r2 1 'git merge-base --is-ancestor e92440b4941c554ff139ea2af997daa21f8e6b6a HEAD && ! git grep -nE "^(<<<<<<<|\|\|\|\|\|\|\||=======|>>>>>>>)( |$)" -- Makefile docs/dominio-hefesto-studio.md roles/respaldos tests/hefesto-islas.bats && bash -n roles/respaldos/files/respaldo && bash -n roles/respaldos/files/hefesto-restauracion && ! grep -nE "REGEX_CONSULTA|\.value\.consulta" roles/respaldos/files/hefesto-restauracion && grep -qx "RESPALDOS_MAX_HORAS={{ respaldos_max_horas | int }}" roles/respaldos/templates/general.env.j2 && grep -qx "RESPALDOS_BLOQUEO_DIAS={{ respaldos_r2_bucket_lock_dias | int }}" roles/respaldos/templates/general.env.j2 && grep -qx "RESPALDOS_CONTEOS={{ 1 if respaldos_conteos_exactos | bool else 0 }}" roles/respaldos/templates/general.env.j2 && grep -qF "RESPALDOS_BLOQUEO_DIAS RESPALDOS_CONTEOS RESPALDOS_MAX_HORAS || true" roles/respaldos/files/respaldo && grep -qF "comparar_exactos \"\$c\" \"\$n\" \"\$manifiesto\"" roles/respaldos/files/hefesto-restauracion && ! grep -qE "read -r -u 4 i tabla consulta minimo" roles/respaldos/files/hefesto-restauracion && grep -qF "\"monitoreo_digest_verificado\"" tests/hefesto-islas.bats && grep -qF "\"respaldos_repos_adicionales\"" tests/hefesto-islas.bats && grep -qF "sin_islas=\"respaldos-encender respaldos-inmutable\"" tests/hefesto-islas.bats && grep -qE "registro-tls-revisar respaldos-listo$" Makefile && [ "$(grep -c "purgas-pendientes purga-aprobar" Makefile)" -eq 1 ] && for t in respaldos-listo recuperacion-listo monitoreo-listo registro-tls-ca registro-tls-emitir registro-tls-revisar; do grep -q "^$t:" Makefile || exit 1; done && grep -qF "forget --keep-within (N+2)d" docs/dominio-hefesto-studio.md && grep -qF "no alarga la retención máxima declarada arriba" docs/dominio-hefesto-studio.md && ! grep -qF "backup diario 01:30" docs/dominio-hefesto-studio.md && grep -qF "backup cada 6 h (00:30, 06:30, 12:30 y 18:30" docs/dominio-hefesto-studio.md && shellcheck roles/respaldos/files/respaldo roles/respaldos/files/hefesto-restauracion'`
(`shellcheck` 0.11.0 está en `/usr/bin/shellcheck`; los scripts ya traen sus directivas `disable=SC1091`.)

**Commit** (merge): `Merge de feature/hefesto-desplegar (e92440b) en respaldos-encender: conserva conteos exactos y Bucket Lock sobre la restauración sin SQL libre, los respaldos cada 6 h y RESPALDOS_MAX_HORAS`

## Tarea 2: respaldos-inmutable asume la política con --keep-last 4

**Pasos**
1. Rojo (después de la Tarea 1):
   `bash $S/verificar.sh respaldos-encender-ci-r2 2 --rojo '~/bin/carga-segura respaldos-encender-ci-r2-t2 -- env PATH=/usr/bin:$HOME/.local/bin:$PATH bats -f "forget: con lock de 30 días|forget: sin lock" tests/respaldos-inmutable.bats'`
2. En `tests/respaldos-inmutable.bats`, en las TRES aserciones `[ "$(forget_argv)" = '[…]' ]` (hoy líneas 84, 91 y
   96), insertar `"--keep-last", "4", ` justo después de `"--prune", `. Quedan exactamente:
   - línea 84: `'["--retry-lock", "30m", "forget", "--prune", "--keep-last", "4", "--keep-daily", "7", "--keep-weekly", "4", "--keep-within", "32d", "--max-unused", "unlimited"]'`
   - líneas 91 y 96: `'["--retry-lock", "30m", "forget", "--prune", "--keep-last", "4", "--keep-daily", "7", "--keep-weekly", "4"]'`
   No se toca ningún otro test ni `roles/respaldos/files/respaldo`.
3. Si con ese argv los dos tests filtrados no quedan verdes, NO pruebes otro orden: `bloqueo.md` con la salida y PARA.

**Tests de aceptación**
- (rojo tras la Tarea 1) los dos tests filtrados fallan porque el argv real ya trae `--keep-last 4`.
- (verde) los dos pasan; el test «un lock fuera de rango…» del mismo archivo sigue verde (lo cubre la Tarea 3).

**Verificación**
`bash $S/verificar.sh respaldos-encender-ci-r2 2 '~/bin/carga-segura respaldos-encender-ci-r2-t2 -- env PATH=/usr/bin:$HOME/.local/bin:$PATH bats -f "forget: con lock de 30 días|forget: sin lock" tests/respaldos-inmutable.bats'`

**Commit**: `git -C /home/cesar/ai-worktrees/infra-contabo-respaldos-encender commit --only -m 'tests: respaldos-inmutable espera --keep-last 4 en forget tras traer los respaldos cada 6 h' -- tests/respaldos-inmutable.bats`

## Tarea 3: regresión focal de lo que tocó la fusión (sin cambios de código)

**Pasos** — cada comando por separado, de a uno, todos con `tarea=3` y SIN `--rojo` (deben salir 0). Si alguno sale
≠0: `bloqueo.md` y PARA (ver Reglas).
1. `bash $S/verificar.sh respaldos-encender-ci-r2 3 '~/bin/carga-segura respaldos-encender-ci-r2-t3a -- env PATH=/usr/bin:$HOME/.local/bin:$PATH bats tests/respaldos-inmutable.bats tests/respaldos-encender.bats tests/respaldos-conteos.bats'`
2. `bash $S/verificar.sh respaldos-encender-ci-r2 3 '~/bin/carga-segura respaldos-encender-ci-r2-t3b -- env PATH=/usr/bin:$HOME/.local/bin:$PATH bats tests/respaldos.bats tests/restauracion-isla.bats tests/restauracion-isla-rol.bats'`
3. `bash $S/verificar.sh respaldos-encender-ci-r2 3 '~/bin/carga-segura respaldos-encender-ci-r2-t3c -- env PATH=/usr/bin:$HOME/.local/bin:$PATH bats tests/respaldos-adicionales-contabo.bats'`
4. `bash $S/verificar.sh respaldos-encender-ci-r2 3 '~/bin/carga-segura respaldos-encender-ci-r2-t3d -- env PATH=/usr/bin:$HOME/.local/bin:$PATH bats -f "migración: islas_lista después|barrido: los 27" tests/hefesto-islas.bats'`
5. `bash $S/verificar.sh respaldos-encender-ci-r2 3 '~/bin/carga-segura respaldos-encender-ci-r2-t3e -- env PATH=/usr/bin:$HOME/.local/bin:$PATH bats -f "sin SERVIDOR, vmi3479100 resuelve" tests/multi-servidor.bats'`

6. Estos ocho archivos llegan con la fusión (hoy no están en HEAD). Comprobar antes, fuera de `verificar.sh`:
   `for f in estructura documentacion-desfasada monitoreo-listo registro-tls-ca registro-tls-emitir registro-tls-revisar recuperacion-llaves purga-humana; do test -f /home/cesar/ai-worktrees/infra-contabo-respaldos-encender/tests/$f.bats || exit 1; done`
   (si falta alguno: `bloqueo.md` y PARA). Luego:
   `bash $S/verificar.sh respaldos-encender-ci-r2 3 '~/bin/carga-segura respaldos-encender-ci-r2-t3f -- env PATH=/usr/bin:$HOME/.local/bin:$PATH bats tests/estructura.bats tests/documentacion-desfasada.bats tests/monitoreo-listo.bats tests/registro-tls-ca.bats tests/registro-tls-emitir.bats tests/registro-tls-revisar.bats tests/recuperacion-llaves.bats tests/purga-humana.bats'`
   (tests de ellos que leen el `Makefile` o `docs/dominio-hefesto-studio.md`: lista tomada de
   `git grep -l -e Makefile -e dominio-hefesto-studio e92440b -- 'tests/*.bats'`, acotada a los que dependen de los
   hunks resueltos).
7. `bash $S/verificar.sh respaldos-encender-ci-r2 3 '~/bin/carga-segura respaldos-encender-ci-r2-t3g -- env PATH=/usr/bin:$HOME/.local/bin:$PATH bats tests/respaldos-rol.bats'`

**Comandos 6 y 7 (tests que vienen de ellos):** correrlos primero FUERA de `verificar.sh`, con el mismo comando
interno (`env -C /home/cesar/ai-worktrees/infra-contabo-respaldos-encender ~/bin/carga-segura … bats …`). Si salen verdes, registrarlos con `verificar.sh` tal como
está arriba. Si alguno sale rojo: NO lo registres, escribe `bloqueo.md` (test, comando, últimas 30 líneas) y PARA; el
arquitecto decide si es un rojo de base y replanifica con un filtro `bats -f` explícito.

**Tests de aceptación** (todos regresión, verdes esperados): los 7 comandos salen 0. En particular, de
`tests/respaldos.bats`: «forget: la política sale del plan…» y «ningún plan retiene más que el techo declarado»;
de `respaldos-conteos.bats`: «consulta: una sola línea… idéntica en respaldo y en hefesto-restauracion» y
«restauracion: sin manifiesto…»; de `respaldos-inmutable.bats`: «README: Bucket Lock…» (exige `--keep-within` en
`docs/dominio-hefesto-studio.md`).

**Commit**: ninguno (sin cambios). Si no hubo bloqueo, la tarea termina con la evidencia en `verificacion.txt`.

## Tarea final

Constructor (local, sobre el último commit):
1. `bash $S/verificar.sh respaldos-encender-ci-r2 final 'red-team-fuzzer .'`
2. `bash $S/verificar.sh respaldos-encender-ci-r2 final 'universal-pattern-detector --with-semgrep .'`
   (en este repo su resultado es simbólico: informa «0 archivos analizados», ignora `tests/`, bash y YAML; no prueba
   nada. La cobertura real la dan `shellcheck` de la Tarea 1 y el CI).
Si `red-team-fuzzer .` o `universal-pattern-detector` salen distinto de 0: no toques código (menos el de ellos) para
silenciarlos; escribe `bloqueo.md` con el hallazgo (archivo y regla, nunca valores de secretos) y PARA.
No hay PHPStan, tsc ni ruff aplicables (repo Ansible/bash/bats; `scripts/respaldos-listo.py` ya pasó su ronda y no
se toca). La suite bats completa, yamllint, ansible-lint, shellcheck y gitleaks los corre el CI de GitHub.

ARQUITECTO (no el constructor), después de que el constructor termine:
3. `git -C /home/cesar/ai-worktrees/infra-contabo-respaldos-encender push origin feature/respaldos-encender` (sin
   `--force` ni `--no-verify`; en segundo plano con timeout 7 200 000 ms si el pre-push es largo) y esperar a que la
   cabeza de la PR #71 sea igual a `git rev-parse HEAD`.
4. `env -C /home/cesar/ai-worktrees/infra-contabo-respaldos-encender bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-encender-ci-r2 final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/infra-contabo --sha <HEAD empujado, 40 hex>'`
   En segundo plano con timeout de Bash de 7 200 000 ms (la suite bats del CI tarda ~35 min), de a una verificación.
4b. Evidencia de la PR (pendiente de la revisión anterior). Campos confirmados en el `gh` instalado:
   `gh pr checks 71 -R Hefesto-spa/infra-contabo --json name,state,bucket` devuelve objetos como
   `{"bucket":"fail","name":"Tests (bats)","state":"FAILURE"}`.
   `env -C /home/cesar/ai-worktrees/infra-contabo-respaldos-encender bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh respaldos-encender-ci-r2 final 'test "$(gh pr view 71 -R Hefesto-spa/infra-contabo --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && c=$(gh pr checks 71 -R Hefesto-spa/infra-contabo --json name,bucket) && test "$(jq "[.[]|select(.name==\"Tests (bats)\" and .bucket==\"pass\")]|length" <<<"$c")" -eq 1 && test -z "$(jq -r ".[]|select(.bucket!=\"pass\" and (.bucket!=\"skipping\" or .name==\"Tests (bats)\"))|.name" <<<"$c")" && test "$(jq length <<<"$c")" -ge 3'`
   Regla: `skipping` se acepta en cualquier check salvo `Tests (bats)`, que tiene que ser `pass`; `cancel` nunca vale.
5. `env -C /home/cesar/ai-worktrees/infra-contabo-respaldos-encender ARQUITECTO_CADENA=claude bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh revisar respaldos-encender-ci-r2` (regla del carril, ver Diagnóstico 8). El revisor mira la
   resolución de conflictos (`git show --cc <merge>`), no los 107 commits de `feature/hefesto-desplegar`, que ya
   fueron revisados y aprobados en sus PR (#74-#85).

## Fuera de alcance

- Alcance de la revisión: la base sellada es `81f2158`, así que el diff que recibe `revisar` incluye lo que trae
  `feature/hefesto-desplegar` (`git diff --stat 81f2158 e92440b` → «174 files changed, 10435 insertions(+), 1801
  deletions(-)»: docs/, roles/islas/, roles/, scripts/, tests/), ya revisado y aprobado en las PR #74-#85. Los hallazgos
  sobre archivos que no sean los 6 en conflicto ni `tests/respaldos-inmutable.bats` NO son de esta ronda.

- Merge de la PR #71 (zona sensible: queda abierta con CI verde, pendiente de confirmación de otra casa).
- Cualquier cambio de código en `roles/respaldos/files/respaldo` o `hefesto-restauracion` más allá de la resolución
  literal de la Tarea 1; cambios a `scripts/respaldos-listo.py`, `group_vars/`, `islas/`.
- La PR #66 (`feature/hefesto-desplegar` → `main`) y cualquier release o tag.
- Tests de integración con Docker real (`RESPALDOS_INTEGRACION_DOCKER=1`): siguen en `skip`.
- Reescribir el plan sellado `respaldos-encender-ci` o su `verificacion.txt`.

PLAN_LISTO
