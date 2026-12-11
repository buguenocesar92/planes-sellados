# Plan muni-p0-perfil-institucion-r3: llevar el Paso 0 (PR #192) a develop actual y corregir sus dos rojos

Repo: Hefesto-spa/hefesto-scaffold · worktree `/home/cesar/ai-worktrees/hefesto-scaffold-muni-p0`
Rama de trabajo: `feature/muni-p0-perfil-institucion-r2`, creada por el arquitecto desde `origin/develop` (8b0321ca).
La rama vieja `feature/muni-p0-perfil-institucion` (582a58ae, PR #192) queda intacta: no se borra ni se reescribe.

## Datos de cliente: no

## Diagnóstico

Medido el 2026-12-10.

1. **PR #192 en conflicto.** `gh pr view 192` devuelve `mergeable=CONFLICTING` y `mergeStateStatus=DIRTY`. La rama está
   653 commits detrás de `origin/develop` y 5 adelante (`git rev-list --left-right --count origin/develop...HEAD` da
   `653 5`). `git merge-tree --write-tree origin/develop 582a58ae` marca tres conflictos de contenido:
   - `.env.example`: develop agregó al final (después de `PERSONA_RESOLVER_SISTEMA=web`, `.env.example:277`) el bloque
     del asistente y del módulo `comun`, que llega hasta `# COMUN_INDICE_CLAVE_V1=`, `.env.example:306`. La rama agregó
     en ese mismo lugar el bloque `INSTITUCION_TENANT_ID` / `INSTITUCION_FONDO_OSCURO` (commit b2236078).
   - `.github/workflows/ci.yml`: develop reescribió el paso `Pest` (`ci.yml:278`). Ahora es `run:` sin `env:`, y el token
     de Composer pasó a la instalación (`ci.yml:207`). La rama le agregaba `env: IDENTIDAD_CANDADO_PASO_DEDICADO: '1'`
     sobre el `env` viejo que tenía `COMPOSER_GH_TOKEN` (commit 582a58ae).
   - `tests/Generador/AegisFactoryTest.php:10`: develop cambió `'Automatización Graneros'` por `'Automatización Ejemplo'`
     y agregó una aserción sobre `manifiesto.nombre`. La rama lo cambiaba por `'Automatización Valle Claro'`. La versión
     de develop ya cumple lo que buscaba la rama, que era sacar el nombre del cliente.
2. **Rojo «Secretos (gitleaks)»** (run 46830020091 del 2-dic). Corría `gitleaks git .` **sin** `--log-opts=HEAD`, así
   que recorría `--all` y encontraba 3 `generic-api-key` en
   `.superpowers/minimax/obsidian-*/ObsidianSyncTest.php.txt` (commits b468743, 73eee3e y 6067e15). Ninguno de esos tres
   commits es ancestro de develop ni de la rama: son de ramas ajenas. Hoy `gitleaks git . --log-opts=origin/develop..582a58ae`
   da «no leaks found». Develop ya arregló el job (`ci.yml` de develop, paso «Buscar credenciales en el historial» con
   `--log-opts=HEAD`, y `.gitleaksignore`). **Se corrige solo con traer develop.**
3. **Rojo «Pint + Pest»** (mismo run). Falló en «Auditoría de dependencias (composer audit)»: 18 avisos en 7 paquetes,
   filament/actions y filament/filament < 5.12.1, entre otros. El `composer.lock` de develop ya trae las versiones
   corregidas (`develop` en verde: run 47890261402 y CI del 6-dic en success). **Se corrige con el lock de develop.**
   Pest nunca llegó a correr en GitHub sobre esta funcionalidad: su verde está pendiente.
4. **Defecto nuevo, que aparece al integrar con develop.** En develop, `ci.yml` es también un workflow reutilizable
   (`on.workflow_call`, `ci.yml:9-13`): las apps lo llaman con `uses: …/ci.yml@<sha>` y le pasan **solo**
   `COMPOSER_GH_TOKEN` (lo exige `tests/Generador/CiReutilizableTest.php`). El paso «Candado de identidad (barrido)» de
   582a58ae corre con `if: github.event_name != 'pull_request'` y lee `secrets.IDENTIDAD_CANDADO_SAL`. En una app que
   llama a ci.yml en un push a main, la sal llega vacía y el paso «falla a propósito», así que rompería el CI de **todas**
   las apps en cada push a main. En un workflow llamado, `github.repository` es el repo del llamador, así que la
   condición correcta es restringir el barrido y su aviso a `github.repository == 'Hefesto-spa/hefesto-scaffold'`.
5. **Por qué una rama nueva y no un merge en la vieja.** `revisar` hace diff contra `base.txt`. Un merge de develop en
   la rama vieja metería en el diff los 653 commits de develop: 1002 archivos y 12,6 MB, imposible de revisar. Con la
   rama nueva desde develop y los 5 commits re-aplicados con `cherry-pick -x`, el diff contra la base es exactamente la
   funcionalidad, unos 25 archivos. Esto además revisa por primera vez el trabajo original: ninguno de los slugs
   anteriores tiene `revision-*.md`. Sin force-push: #192 se cierra con una referencia a la PR nueva.
6. Secretos del repo (`gh secret list`): `IDENTIDAD_CANDADO_SAL` existe. `TELEGRAM_AVISOS_TOKEN` y `TELEGRAM_AVISOS_CHAT`
   no existen, así que el paso de aviso termina en `exit 0` con un warning, como ya está escrito.
7. **Sin carga local (orden de César del 2-dic, citada en `muni-p0-perfil-institucion-gh/plan.md:50-52`: «nada de carga
   en este xeon nunca más, todo por github, solo construcción de código»).** No hay evidencia de que se haya levantado.
   El host tiene `PHP 8.4.28` (`php -v`). La Pest de `Feature`/`Generador` además necesita base (`tests/TestCase.php:11`),
   y la única base local es Docker, que está prohibido. Por eso en local solo corren `php -l`, `bash -n`, comprobaciones
   estáticas con Python/YAML, `git grep`, gitleaks, `actionlint` sobre un archivo (con `taskset -c 0`, porque sin él se
   cuelga con 72 núcleos), y los dos escáneres. Pest, Pint, PHPStan y `composer install` corren **solo** en GitHub, con
   `ci-github.sh`. El `vendor/` del worktree está desactualizado y no se usa.
8. **Contratos de develop que el cherry-pick puede romper** (medidos en `tests/Generador/CiReutilizableTest.php`):
   - `:103`: en los `run` del job `tests`, `php -d memory_limit=1G ./vendor/bin/pest` aparece **exactamente 1 vez**.
     Hoy, el paso del barrido de 582a58ae lo repite (`… ./vendor/bin/pest tests/Feature/IdentidadDeClientesFueraDelArbolTest.php`),
     así que su `run` pasa a `php -d memory_limit=1G vendor/bin/pest tests/Feature/IdentidadDeClientesFueraDelArbolTest.php`,
     sin `./`. No choca con `CiDelNucleoTest.php:330`, que compara el texto exacto de los pasos del paquete.
   - `:121-122`: `secrets.COMPOSER_GH_TOKEN` y `COMPOSER_AUTH` aparecen **exactamente 3 veces cada uno** en `ci.yml`.
   - Además, `ci.yml` viaja íntegro a cada proyecto generado (`generador/Operaciones/Exclusiones.php` no lo excluye),
     y las apps también lo llaman por `workflow_call`. La condición `github.repository == 'Hefesto-spa/hefesto-scaffold'`
     cubre los dos casos.
   - `tests/Unit` viaja a los proyectos generados (`LosTestsDelGeneradorNoViajanTest.php:24-30`). Un test que afirma algo
     exclusivo del scaffold va en `tests/Generador`, como `CiReutilizableTest`.
9. **Barrido sin sal (regla 2) sobre el árbol de develop.** Lo medí con `git grep -noP '(?i:municipalidad)\s+(?i:de)\s+\p{Lu}[\p{L}]+(?:\s+\p{Lu}[\p{L}]+)*' -- . ':!vendor' ':!tests/Feature/IdentidadDeClientesFueraDelArbolTest.php' | grep -viE ':(municipalidad de (valle claro|ejemplo))$'`.
   Usa `-o`: se filtra la coincidencia, no la línea entera. Sin `vendor/` ni el propio test, y quitando los ficticios
   «Valle Claro» y «Ejemplo», da hoy en develop una sola coincidencia: `docs/superpowers/specs/2026-11-26-cierres-aceleracion-design.md:25`, que es justo la línea que corrige
   582a58ae. Después de la Tarea 2 tiene que dar cero. La regla 1 (huellas con sal) no se puede comprobar en local: corre
   en el push a main.

10. **actionlint y los secretos de un workflow reutilizable.** Medido hoy: `taskset -c 0 actionlint .github/workflows/ci.yml`
    en develop sale 1 solo por un aviso `SC2016:info` de shellcheck en `ci.yml:245`, que es ajeno a este plan. Con
    `-shellcheck=` (sin shellcheck) sale 0. Probé una copia de develop con un paso que lee `secrets.IDENTIDAD_CANDADO_SAL`:
    actionlint la rechaza con `property "identidad_candado_sal" is not defined in object type {…composer_gh_token…}`,
    porque en un workflow con `on.workflow_call` los secretos que se leen tienen que estar declarados. Decisión: declarar
    `IDENTIDAD_CANDADO_SAL`, `TELEGRAM_AVISOS_TOKEN` y `TELEGRAM_AVISOS_CHAT` como secretos **opcionales**
    (`required: false`) en `on.workflow_call.secrets`. Las apps no los pasan y llegan vacíos, y los pasos que los usan
    no corren fuera del scaffold. `CiReutilizableTest.php:73` solo exige `COMPOSER_GH_TOKEN` opcional, y ningún test
    fija el conjunto de secretos declarados (`grep -rn workflow_call tests tools/security`).

11. **El test del candado viaja a cada proyecto generado y rompe su Pest.** `tests/Feature/IdentidadDeClientesFueraDelArbolTest.php`
    no está excluido (`generador/Operaciones/Exclusiones.php:43-167` excluye `tests/Generador` en `:100`, pero no
    `tests/Feature`). Con `CI` definida, sin sal, fuera de una PR y sin `IDENTIDAD_CANDADO_PASO_DEDICADO`, el barrido
    **lanza** (`RuntimeException('Sin IDENTIDAD_CANDADO_SAL…')` en `barrerArbol()`). Eso pasa en
    `.github/workflows/generador.yml:263` («Pest del proyecto generado», `./vendor/bin/pest --compact`, sin esa variable)
    en cada push a main del scaffold, y en cualquier app que corra Pest en un workflow propio. Además, un sistema
    generado con `entidad: muni` lleva a propósito «Municipalidad de <comuna real>». Los workflows que corren Pest hoy
    (`git grep -n "vendor/bin/pest" .github/workflows`) son `ci.yml:279` (la suite), `ci.yml:294` (el paquete
    hefesto/php, con `working-directory`) y `generador.yml:263`. Corrección (Tarea 4): mover el test a
    `tests/Generador/`, que no viaja, y actualizar las tres referencias a su ruta: `archivosExcluidosDelBarrido()`
    (línea 120 del test), el `run` del paso del barrido en ci.yml y el comentario de `tools/dev/test-aislado.sh:216`.
    Medido el 10-dic con `git grep -n "tests/Feature/IdentidadDeClientesFueraDelArbolTest" 582a58ae -- .github tests tools`:
    exactamente `ci.yml:205`, `tests/Feature/IdentidadDeClientesFueraDelArbolTest.php:120` y `tools/dev/test-aislado.sh:216`.
12. **`set -e` no corta con `!`.** Un `! cmd` a mitad de un script con `set -e` no aborta. Por eso las comprobaciones
    negativas de este plan se escriben `if <cmd>; then exit 1; fi`.

## r3: por qué existe y qué falta (10-dic)

`muni-p0-perfil-institucion-r2` se selló y se construyó hasta el commit 5a (`71d18fe6`). El constructor paró en la
Tarea 5 (`../muni-p0-perfil-institucion-r2/bloqueo.md`): el hook pre-commit del repo pasa Pint
(`fully_qualified_strict_types`) y reescribió los nombres completos del test como `use`
(`App\Exceptions\TenantNoConfigurado` e `Illuminate\Support\Facades\Exceptions`). El test es equivalente, pero ya no
calza con el `CASOS` de `estatico5.py`, que no se puede editar tras su primer uso. Error del plan, no del constructor:
se corrige con este r3.

Estado heredado de r2 (no se rehace nada):
- Tareas 1 a 4 commiteadas: `2e8ca42b`, `3c7869bd`, `4bed0679`, `dde1062e` (T1), `b3021818` (T2), `2f6170eb` (T3),
  `f34c3cf6` (T4). Sus rojos y verdes están en `../muni-p0-perfil-institucion-r2/verificacion.txt`.
- 5a commiteado: `71d18fe6` (solo el test, 24 líneas agregadas, forma de Pint).

En r3 el constructor: (1) **no** repite pasos ni commits de las Tareas 1 a 4, y **no** corre los bloques
«Verificación» de las Tareas 1, 2 y 3 de abajo (se escribieron para el HEAD de cada tarea y hoy fallan: T1 cuenta 4
cherry-picks y ya hay 5; T2 lee un archivo que la T4 movió; T3 compara contra HEAD un ci.yml ya commiteado). En su lugar
registra estos verdes fijados a los SHA de cada commit, que valen con cualquier HEAD posterior, en este orden:
```
bash $S/verificar.sh muni-p0-perfil-institucion-r3 1 'set -e; for f in app/Support/Contraste.php app/Models/PerfilInstitucion.php app/Exceptions/TenantNoConfigurado.php config/institucion.php database/factories/PerfilInstitucionFactory.php database/migrations/2026_12_02_000001_create_perfiles_institucion_table.php app/Filament/Pages/PerfilDeInstitucion.php app/Support/Sitio/IdentidadVisible.php app/Providers/Filament/AdminPanelProvider.php app/Http/Controllers/Sitio/PortadaController.php tests/Unit/ContrasteTest.php tests/Feature/PerfilInstitucionTest.php tests/Feature/PerfilDeInstitucionTest.php tests/Feature/Sitio/PieDelSitioTest.php tests/Feature/Sitio/PaletaDelSitioSigueLaEntidadTest.php; do git show "dde1062e:$f" | php -l; done; test "$(git show dde1062e:.env.example | grep -c "^INSTITUCION_TENANT_ID=$")" = 1; test "$(git show dde1062e:.env.example | grep -c "^INSTITUCION_FONDO_OSCURO=$")" = 1; test "$(git show dde1062e:.env.example | tail -n 5 | head -n 1)" = "# Perfil de la institución (config/institucion.php)."; test "$(git show dde1062e:.env.example | grep -c "^ASISTENTE_HABILITADO=false$")" = 1; test "$(git log --format=%B 8b0321ca..dde1062e | grep -c "cherry picked from commit")" = 4; git diff --check 8b0321ca dde1062e'
bash $S/verificar.sh muni-p0-perfil-institucion-r3 2 'set -e; git show b3021818:tests/Feature/IdentidadDeClientesFueraDelArbolTest.php | php -l; git show b3021818:.github/workflows/ci.yml | python3 -c "import sys,yaml; d=yaml.safe_load(sys.stdin); st=d[\"jobs\"][\"tests\"][\"steps\"]; p=[s for s in st if s.get(\"name\")==\"Pest\"][0]; assert p[\"env\"]=={\"IDENTIDAD_CANDADO_PASO_DEDICADO\":\"1\"}, p; r=chr(10).join(str(s.get(\"run\",\"\")) for s in st); assert r.count(\"php -d memory_limit=1G ./vendor/bin/pest\")==1"; test "$(git show b3021818:.github/workflows/ci.yml | grep -o "secrets.COMPOSER_GH_TOKEN" | wc -l)" = 3; test "$(git show b3021818:.github/workflows/ci.yml | grep -o "COMPOSER_AUTH" | wc -l)" = 3; git diff --quiet 8b0321ca b3021818 -- tests/Generador/AegisFactoryTest.php; git diff --check 8b0321ca b3021818; test "$(git log --format=%B dde1062e..b3021818 | grep -c "cherry picked from commit 582a58ae")" = 1'
bash $S/verificar.sh muni-p0-perfil-institucion-r3 3 'set -e; test "$(git diff --numstat b3021818 2f6170eb -- .github/workflows/ci.yml | cut -f1,2)" = "$(printf "12\t2")"; test "$(git show --name-only --format= 2f6170eb | sort | tr "\n" " ")" = ".github/workflows/ci.yml tests/Generador/CandadoDeIdentidadSoloEnElScaffoldTest.php "; git show 2f6170eb:tests/Generador/CandadoDeIdentidadSoloEnElScaffoldTest.php | php -l; python3 /home/cesar/ai-worktrees/hefesto-scaffold-muni-p0/.superpowers/minimax/muni-p0-perfil-institucion-r2/estatico.py; tools/security/check-workflow-policy.sh; taskset -c 0 actionlint -shellcheck= .github/workflows/ci.yml'
```
La Tarea 4 sí registra su bloque «Verificación» tal cual (vale sobre el HEAD actual). La compuerta toma el último verde
de cada tarea; los rojos de las Tareas 3 y 4 están en `../muni-p0-perfil-institucion-r2/verificacion.txt` y no se repiten
(el código ya existe; la compuerta no exige un `--rojo` por tarea). (2) En la Tarea 5 arranca en el paso 2 con
`estatico5b.py`. (3) Hace la Tarea final puntos 1 a 5.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es integración de una rama y una condición de CI. No hay tres casos
  concretos ni un acoplamiento probado que un patrón resuelva.

## Reglas para el constructor

- Si `git diff --check` señala líneas que vienen tal cual de los commits originales (cherry-pick), para y escribe
  `bloqueo.md` con la salida literal. No las corrijas.

- `export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` antes de cualquier comando. Todos los
  comandos se ejecutan desde la raíz del worktree (`env -C /home/cesar/ai-worktrees/hefesto-scaffold-muni-p0 …`).
- Rama: `feature/muni-p0-perfil-institucion-r2`, ya creada desde develop y sin upstream. No cambies de rama ni toques
  `feature/muni-p0-perfil-institucion`.
- Cada verificación va con `bash $S/verificar.sh muni-p0-perfil-institucion-r3 <N|final> [--rojo] '<cmd>'`. Nunca
  edites `verificacion.txt`.
- **Sin carga local** (diagnóstico 7). Prohibido: `docker` (cualquier forma), `tools/dev/test-aislado.sh`, `pest`,
  `phpstan`, `pint`, `composer install`/`update`, `npm` y cualquier build. Solo `git`, `php -l`, `bash -n`,
  `python3` con `yaml`, `git grep`, `gitleaks`, `taskset -c 0 actionlint <archivo>`, los dos escáneres y `ci-github.sh`.
  La suite completa, PHPStan nivel 8 y Pint los corre la CI de la PR.
- En las Tareas 1 y 2 se usa `git cherry-pick -x`: sus commits llevan el mensaje original más «cherry picked from». En la
  Tarea 3, primero va el rojo estático (`--rojo`), después el arreglo, y el commit con `git commit --only -- <rutas>` y
  el mensaje literal.
- Prohibido también: `git reset --hard`, `git rebase`, cualquier push (lo hace el coordinador), `--no-verify`,
  `*_OMITIR`, `SKIP_PREPUSH`, borrar ramas o worktrees, editar el plan y tocar archivos que la tarea no nombra. Los
  commits no llevan atribución a IA.
- Si un test o una comprobación del plan contradice el código de develop, o aparece un conflicto distinto del descrito,
  **para** y escribe `bloqueo.md` en este directorio con el error literal. No improvises resoluciones.
- **La base es fija:** `8b0321ca655caa2be13d2ec341715f1e7d660e09` (la punta de develop al crear la rama). Ningún comando compara contra
  `origin/develop`, que se mueve con el `git fetch` de cualquier sesión.
- Los scripts de comprobación `estatico.py` y `estatico4.py` se crean **con el contenido exacto** que da este plan, en
  `/home/cesar/ai-worktrees/hefesto-scaffold-muni-p0/.superpowers/minimax/muni-p0-perfil-institucion-r2/`. Se llaman siempre por ruta absoluta, igual en el rojo y en el verde. No se editan después de su primer uso.
- Las comprobaciones negativas van como `if <cmd>; then exit 1; fi`, nunca como `! <cmd>` a mitad de un `set -e`
  (diagnóstico 12).

## Tarea 1 — Re-aplicar los 4 primeros commits (Contraste, perfil, página, identidad visible)

**Pasos**
1. `git cherry-pick -x aaba685a`: Contraste. No se espera conflicto.
2. `git cherry-pick -x b2236078`: perfil de institución. **Conflicto esperado en `.env.example`.** Resolución exacta:
   - conserva **todo** el bloque de develop, que termina en `# COMUN_INDICE_CLAVE_V1=`;
   - debajo, una línea en blanco;
   - debajo, las 5 líneas de la rama, sin cambios. Se toman de `git show b2236078:.env.example` (el bloque
     `INSTITUCION_*`); si no son idénticas al literal de abajo, para y escribe `bloqueo.md` (medido el 10-dic: son
     idénticas):
   ```
   # Perfil de la institución (config/institucion.php).
   # Obligatoria en producción: identificador único de la isla (nunca sale de la petición).
   INSTITUCION_TENANT_ID=
   # Superficie más clara del tema oscuro, contra la que se deriva el color primario oscuro (por omisión #1C2333).
   INSTITUCION_FONDO_OSCURO=
   ```
   Después: `git add .env.example && git cherry-pick --continue --no-edit`.
3. `git cherry-pick -x 8ed6a4a6`: la página del panel. No se espera conflicto.
4. `git cherry-pick -x a2860938`: la identidad visible. No se espera conflicto. Si aparece uno en
   `resources/views/components/sitio/*.blade.php`, `AdminPanelProvider.php` o `PortadaController.php`, para y escribe
   `bloqueo.md` con el conflicto.

**Tests de aceptación** (regresión: todos vienen en los commits y su verde lo da la CI de la PR. En local solo hay comprobación estática):
- `tests/Unit/ContrasteTest.php`, `tests/Feature/PerfilInstitucionTest.php`, `tests/Feature/PerfilDeInstitucionTest.php`,
  `tests/Feature/Sitio/PieDelSitioTest.php` y `tests/Feature/Sitio/PaletaDelSitioSigueLaEntidadTest.php` pasan `php -l`.
- `.env.example` tiene exactamente una línea `INSTITUCION_TENANT_ID=` y exactamente una línea `ASISTENTE_HABILITADO=false`.
- Hay 4 commits nuevos sobre la base `8b0321ca655caa2be13d2ec341715f1e7d660e09`, y cada uno trae la línea `(cherry picked from commit <sha>)`.

**Verificación**
```
bash $S/verificar.sh muni-p0-perfil-institucion-r3 1 'set -e; for f in app/Support/Contraste.php app/Models/PerfilInstitucion.php app/Exceptions/TenantNoConfigurado.php config/institucion.php database/factories/PerfilInstitucionFactory.php database/migrations/2026_12_02_000001_create_perfiles_institucion_table.php app/Filament/Pages/PerfilDeInstitucion.php app/Support/Sitio/IdentidadVisible.php app/Providers/Filament/AdminPanelProvider.php app/Http/Controllers/Sitio/PortadaController.php tests/Unit/ContrasteTest.php tests/Feature/PerfilInstitucionTest.php tests/Feature/PerfilDeInstitucionTest.php tests/Feature/Sitio/PieDelSitioTest.php tests/Feature/Sitio/PaletaDelSitioSigueLaEntidadTest.php; do php -l "$f"; done; test "$(grep -c "^INSTITUCION_TENANT_ID=$" .env.example)" = 1; test "$(grep -c "^INSTITUCION_FONDO_OSCURO=$" .env.example)" = 1; test "$(tail -n 5 .env.example | head -n 1)" = "# Perfil de la institución (config/institucion.php)."; test "$(grep -c "^ASISTENTE_HABILITADO=false$" .env.example)" = 1; test "$(git log --format=%B 8b0321ca655caa2be13d2ec341715f1e7d660e09..HEAD | grep -c "cherry picked from commit")" = 4; test -z "$(git diff --name-only --diff-filter=U)"; git diff --check 8b0321ca655caa2be13d2ec341715f1e7d660e09 HEAD; if git diff --name-only -z --diff-filter=AM 8b0321ca655caa2be13d2ec341715f1e7d660e09 HEAD | xargs -0 -r grep -nE "^(<<<<<<<|>>>>>>>)( |$)|^=======$"; then exit 1; fi'
```
Salida esperada: `exit=0`.

**Commit**: los 4 commits los crea `cherry-pick -x`, con sus mensajes originales. No hay commit adicional.

## Tarea 2 — Re-aplicar el candado de identidad (582a58ae) sobre el ci.yml de develop

**Pasos**
1. `git cherry-pick -x 582a58ae`. **Conflictos esperados:** `.github/workflows/ci.yml` y `tests/Generador/AegisFactoryTest.php`.
2. `tests/Generador/AegisFactoryTest.php`: deja la versión de develop con `git checkout --ours tests/Generador/AegisFactoryTest.php`.
   En un cherry-pick, `--ours` es HEAD, la base develop. El archivo debe quedar byte a byte igual a la base `8b0321ca655caa2be13d2ec341715f1e7d660e09`.
3. `.github/workflows/ci.yml`, en el conflicto del job `tests`:
   - conserva el bloque de develop: el paso «Compilador TypeSpec fijado (lo usa ModuloTspCompilaTest)» con su
     comentario y su `run:`, el paso «Instalar uv» y el comentario de develop sobre el test que sondea los vcs privados;
   - el paso `Pest` queda **así**, que es el de develop más un `env` con la variable del candado y nada más (ni
     `COMPOSER_GH_TOKEN` ni el bloque `if [ -n "$COMPOSER_GH_TOKEN" ]`/`COMPOSER_AUTH` de la rama vieja):
     ```yaml
           - name: Pest
             env:
               # El barrido del candado de identidad corre en su propio paso (abajo),
               # con la sal. Acá no la hay: si corriera en esta suite, fallaría en
               # cada push por falta de sal.
               IDENTIDAD_CANDADO_PASO_DEDICADO: '1'
             run: php -d memory_limit=1G ./vendor/bin/pest
     ```
   - justo después del paso `Pest` van los tres pasos de 582a58ae: «Candado de identidad (barrido)», «Aviso: barrido
     omitido en PR» y «Avisar a Telegram si el barrido falla». Hay **un solo cambio**: el `run` del barrido pasa a ser
     `php -d memory_limit=1G vendor/bin/pest tests/Feature/IdentidadDeClientesFueraDelArbolTest.php`, sin el `./`
     (diagnóstico 8: `CiReutilizableTest.php:103`). Los `if` se tocan en la Tarea 3, no acá;
   - después siguen los pasos de develop, desde «Dependencias del paquete hefesto/php».
4. `tools/dev/test-aislado.sh`, `tests/Feature/IdentidadDeClientesFueraDelArbolTest.php` y
   `docs/superpowers/specs/2026-11-26-cierres-aceleracion-design.md` se aplican tal como vienen en 582a58ae. Si el doc
   tiene conflicto, para y escribe `bloqueo.md`.
5. `git add` de los archivos resueltos y `git cherry-pick --continue --no-edit`.

**Tests de aceptación** (comprobación estática local; regresión de contratos de develop):
- `ci.yml` es YAML válido.
- En `jobs.tests.steps`, el paso `Pest` tiene `env == {'IDENTIDAD_CANDADO_PASO_DEDICADO': '1'}`.
- La unión de los `run` de `jobs.tests` contiene `php -d memory_limit=1G ./vendor/bin/pest` **exactamente 1 vez**.
- `secrets.COMPOSER_GH_TOKEN` aparece 3 veces y `COMPOSER_AUTH` aparece 3 veces en `ci.yml`.
- `tests/Generador/AegisFactoryTest.php` no tiene diferencias con la base `8b0321ca655caa2be13d2ec341715f1e7d660e09`.
- `tools/security/check-workflow-policy.sh` sale 0. actionlint **no** va en esta tarea: rechazará los secretos no
  declarados hasta la Tarea 3 (diagnóstico 10).
- Barrido sin sal (diagnóstico 9): cero coincidencias.

**Verificación**
```
bash $S/verificar.sh muni-p0-perfil-institucion-r3 2 'set -e; php -l tests/Feature/IdentidadDeClientesFueraDelArbolTest.php; bash -n tools/dev/test-aislado.sh; python3 -c "import yaml; d=yaml.safe_load(open(\".github/workflows/ci.yml\")); st=d[\"jobs\"][\"tests\"][\"steps\"]; p=[s for s in st if s.get(\"name\")==\"Pest\"][0]; assert p[\"env\"]=={\"IDENTIDAD_CANDADO_PASO_DEDICADO\":\"1\"}, p; r=chr(10).join(str(s.get(\"run\",\"\")) for s in st); assert r.count(\"php -d memory_limit=1G ./vendor/bin/pest\")==1, r.count(\"php -d memory_limit=1G ./vendor/bin/pest\")"; test "$(grep -o "secrets.COMPOSER_GH_TOKEN" .github/workflows/ci.yml | wc -l)" = 3; test "$(grep -o "COMPOSER_AUTH" .github/workflows/ci.yml | wc -l)" = 3; git diff --quiet 8b0321ca655caa2be13d2ec341715f1e7d660e09 -- tests/Generador/AegisFactoryTest.php; test -z "$(git diff --name-only --diff-filter=U)"; git diff --check 8b0321ca655caa2be13d2ec341715f1e7d660e09 HEAD; if git diff --name-only -z --diff-filter=AM 8b0321ca655caa2be13d2ec341715f1e7d660e09 HEAD | xargs -0 -r grep -nE "^(<<<<<<<|>>>>>>>)( |$)|^=======$"; then exit 1; fi; tools/security/check-workflow-policy.sh; if git grep -noP "(?i:municipalidad)\s+(?i:de)\s+\p{Lu}[\p{L}]+(?:\s+\p{Lu}[\p{L}]+)*" -- . ":!vendor" ":!tests/Feature/IdentidadDeClientesFueraDelArbolTest.php" | grep -viE ":(municipalidad de (valle claro|ejemplo))$"; then exit 1; fi'
```
Salida esperada: `exit=0`.

**Commit**: lo crea `cherry-pick -x`, con el mensaje original «Candado de identidad: la identidad de un cliente real no entra al árbol».

## Tarea 3 — El barrido con sal corre solo en el propio scaffold (no en apps generadas ni en llamadas workflow_call), y sus secretos quedan declarados

**Pasos**
1. Crea `tests/Generador/CandadoDeIdentidadSoloEnElScaffoldTest.php` con este contenido exacto. Va en `Generador`
   porque `tests/Unit` viaja a los proyectos generados (diagnóstico 8). Su verde lo da la CI de la PR:
   ```php
   <?php

   declare(strict_types=1);

   use Symfony\Component\Yaml\Yaml;

   /*
    * ci.yml viaja a cada proyecto generado y además las apps lo llaman como
    * workflow reutilizable (on.workflow_call), pasándole solo COMPOSER_GH_TOKEN.
    * En los dos casos la sal del candado no existe y `github.repository` es el
    * repo de la app: el barrido —que sin sal falla a propósito— tiene que quedar
    * restringido al propio scaffold o rompería cada push a main de cada app.
    */

   /** @return list<array<string, mixed>> */
   function pasosDelJobTestsDelCi(): array
   {
       $ci = Yaml::parseFile(base_path('.github/workflows/ci.yml'));

       return array_values($ci['jobs']['tests']['steps']);
   }

   /** @return array<string, mixed> */
   function pasoDelCiLlamado(string $nombre): array
   {
       foreach (pasosDelJobTestsDelCi() as $paso) {
           if (($paso['name'] ?? null) === $nombre) {
               return $paso;
           }
       }

       throw new RuntimeException("ci.yml no tiene el paso «{$nombre}» en jobs.tests");
   }

   it('el barrido con sal corre solo en los push del propio scaffold', function (): void {
       expect(pasoDelCiLlamado('Candado de identidad (barrido)')['if'] ?? null)
           ->toBe("github.event_name != 'pull_request' && github.repository == 'Hefesto-spa/hefesto-scaffold' && (github.ref == 'refs/heads/main' || github.ref == 'refs/heads/develop')");
   });

   it('el aviso de barrido omitido aparece solo en las PR del propio scaffold', function (): void {
       expect(pasoDelCiLlamado('Aviso: barrido omitido en PR')['if'] ?? null)
           ->toBe("github.event_name == 'pull_request' && github.repository == 'Hefesto-spa/hefesto-scaffold'");
   });

   it('la sal entra solo al paso del barrido', function (): void {
       $conSal = array_values(array_map(
           fn (array $paso): string => (string) ($paso['name'] ?? ''),
           array_filter(
               pasosDelJobTestsDelCi(),
               fn (array $paso): bool => str_contains((string) json_encode($paso), 'secrets.IDENTIDAD_CANDADO_SAL'),
           ),
       ));

       expect($conSal)->toBe(['Candado de identidad (barrido)']);
   });

   it('el aviso a Telegram solo sale si falló el barrido', function (): void {
       expect(pasoDelCiLlamado('Candado de identidad (barrido)')['id'] ?? null)->toBe('candado')
           ->and(pasoDelCiLlamado('Avisar a Telegram si el barrido falla')['if'] ?? null)
           ->toBe("failure() && steps.candado.outcome == 'failure'");
   });

   it('la suite de Pest omite el barrido porque corre en su paso dedicado', function (): void {
       expect(pasoDelCiLlamado('Pest')['env']['IDENTIDAD_CANDADO_PASO_DEDICADO'] ?? null)->toBe('1');
   });

   it('los secretos del candado están declarados como opcionales para workflow_call', function (): void {
       $w = Yaml::parseFile(base_path('.github/workflows/ci.yml'));
       $on = $w['on'] ?? $w[1] ?? $w[true] ?? [];
       $secretos = $on['workflow_call']['secrets'] ?? [];

       foreach (['COMPOSER_GH_TOKEN', 'IDENTIDAD_CANDADO_SAL', 'TELEGRAM_AVISOS_TOKEN', 'TELEGRAM_AVISOS_CHAT'] as $nombre) {
           expect($secretos[$nombre]['required'] ?? null)->toBeFalse($nombre);
       }
   });
   ```
2. Crea `/home/cesar/ai-worktrees/hefesto-scaffold-muni-p0/.superpowers/minimax/muni-p0-perfil-institucion-r2/estatico.py` con este contenido exacto (no es código del repo: vive en el directorio del plan,
   que git ignora):
   ```python
   import json
   import yaml

   RUTA = '.github/workflows/ci.yml'
   d = yaml.safe_load(open(RUTA))
   st = d['jobs']['tests']['steps']
   n = {s.get('name'): s for s in st}
   assert n['Candado de identidad (barrido)'].get('if') == "github.event_name != 'pull_request' && github.repository == 'Hefesto-spa/hefesto-scaffold' && (github.ref == 'refs/heads/main' || github.ref == 'refs/heads/develop')", 1
   assert n['Aviso: barrido omitido en PR'].get('if') == "github.event_name == 'pull_request' && github.repository == 'Hefesto-spa/hefesto-scaffold'", 2
   assert [s.get('name') for s in st if 'secrets.IDENTIDAD_CANDADO_SAL' in json.dumps(s)] == ['Candado de identidad (barrido)'], 3
   assert n['Pest']['env']['IDENTIDAD_CANDADO_PASO_DEDICADO'] == '1', 4
   sec = (d.get('on') or d.get(True))['workflow_call']['secrets']
   assert all(sec[k]['required'] is False for k in ('COMPOSER_GH_TOKEN', 'IDENTIDAD_CANDADO_SAL', 'TELEGRAM_AVISOS_TOKEN', 'TELEGRAM_AVISOS_CHAT')), 5
   assert n['Avisar a Telegram si el barrido falla'].get('if') == "failure() && steps.candado.outcome == 'failure'" and n['Candado de identidad (barrido)'].get('id') == 'candado', 6
   print('estatico: 6 aserciones OK')
   ```
   Lo llamamos **ESTATICO** = `python3 /home/cesar/ai-worktrees/hefesto-scaffold-muni-p0/.superpowers/minimax/muni-p0-perfil-institucion-r2/estatico.py`.
   Rojo, **antes** de tocar ci.yml: `bash $S/verificar.sh muni-p0-perfil-institucion-r3 3 --rojo 'python3 /home/cesar/ai-worktrees/hefesto-scaffold-muni-p0/.superpowers/minimax/muni-p0-perfil-institucion-r2/estatico.py'`. Hoy fallan
   las aserciones 1, 2 y 5. Las 3, 4 y 6 ya se cumplen y son regresión.
3. En `.github/workflows/ci.yml`, dentro de `jobs.tests`:
   - paso «Candado de identidad (barrido)»: `if: github.event_name != 'pull_request' && github.repository == 'Hefesto-spa/hefesto-scaffold' && (github.ref == 'refs/heads/main' || github.ref == 'refs/heads/develop')`;
   - paso «Aviso: barrido omitido en PR»: `if: github.event_name == 'pull_request' && github.repository == 'Hefesto-spa/hefesto-scaffold'`;
   - en `on.workflow_call.secrets`, inmediatamente después del bloque de `COMPOSER_GH_TOKEN` (sin tocarlo), con la
     misma sangría:
     ```yaml
         IDENTIDAD_CANDADO_SAL:
           description: "Sal del candado de identidad; solo la usa el propio scaffold"
           required: false
         TELEGRAM_AVISOS_TOKEN:
           description: "Token del aviso a Telegram del candado; solo lo usa el propio scaffold"
           required: false
         TELEGRAM_AVISOS_CHAT:
           description: "Chat del aviso a Telegram del candado; solo lo usa el propio scaffold"
           required: false
     ```
   - inmediatamente antes de la línea `      - name: Candado de identidad (barrido)`, con la misma sangría de 6 espacios que
     los otros comentarios de pasos, esta línea:
     `      # Solo en el propio scaffold y en main/develop: en una app la sal no existe, y una rama sin revisar no recibe la sal.`
   No cambies nada más del archivo: el diff de ci.yml contra HEAD es exactamente 12 líneas agregadas (9 de secretos,
   1 comentario y 2 `if`) y 2 quitadas (los 2 `if` viejos).
4. Verde:
   ```
   bash $S/verificar.sh muni-p0-perfil-institucion-r3 3 'set -e; python3 /home/cesar/ai-worktrees/hefesto-scaffold-muni-p0/.superpowers/minimax/muni-p0-perfil-institucion-r2/estatico.py; php -l tests/Generador/CandadoDeIdentidadSoloEnElScaffoldTest.php; test "$(git diff --numstat HEAD -- .github/workflows/ci.yml | cut -f1,2)" = "$(printf "12\t2")"; test "$(grep -rln "function pasosDelJobTestsDelCi\|function pasoDelCiLlamado" tests/)" = "tests/Generador/CandadoDeIdentidadSoloEnElScaffoldTest.php"; test "$(grep -o "secrets.COMPOSER_GH_TOKEN" .github/workflows/ci.yml | wc -l)" = 3; test "$(grep -o "COMPOSER_AUTH" .github/workflows/ci.yml | wc -l)" = 3; tools/security/check-workflow-policy.sh; taskset -c 0 actionlint -shellcheck= .github/workflows/ci.yml'
   ```
   Salida esperada: `exit=0`.

**Commit**
`git commit --only -- tests/Generador/CandadoDeIdentidadSoloEnElScaffoldTest.php .github/workflows/ci.yml -m "ci: el barrido del candado de identidad corre solo en el propio scaffold, no en apps generadas ni en las que llaman a ci.yml sin la sal"`

## Tarea 4 — El test del candado vive en tests/Generador (no viaja a los proyectos generados)

**Pasos**
0. Rojo, **antes de cualquier otro paso de esta tarea**:
   `bash $S/verificar.sh muni-p0-perfil-institucion-r3 4 --rojo 'test ! -e tests/Feature/IdentidadDeClientesFueraDelArbolTest.php && test -f tests/Generador/IdentidadDeClientesFueraDelArbolTest.php'`.
   Hoy falla, porque el test sigue en Feature.
1. `git mv tests/Feature/IdentidadDeClientesFueraDelArbolTest.php tests/Generador/IdentidadDeClientesFueraDelArbolTest.php`.
   `tests/Pest.php:18-20` liga `Feature` y `Generador` al mismo `TestCase`, así que el comportamiento no cambia.
2. En el test movido, dentro de `archivosExcluidosDelBarrido()`, `'tests/Feature/IdentidadDeClientesFueraDelArbolTest.php'`
   pasa a `'tests/Generador/IdentidadDeClientesFueraDelArbolTest.php'`. Toda mención de la ruta vieja dentro del test
   movido pasa a la nueva (hoy es solo esa, `:120`). Nada más del test cambia.
3. En `.github/workflows/ci.yml`, el `run` del paso «Candado de identidad (barrido)» pasa a
   `php -d memory_limit=1G vendor/bin/pest tests/Generador/IdentidadDeClientesFueraDelArbolTest.php`. Es una sola línea.
4. En `tools/dev/test-aislado.sh`, la línea `# ── el candado de identidad (tests/Feature/IdentidadDeClientesFueraDelArbolTest.php) ──`
   pasa a `# ── el candado de identidad (tests/Generador/IdentidadDeClientesFueraDelArbolTest.php) ──`. Es una sola línea.
5. En `tests/Generador/CandadoDeIdentidadSoloEnElScaffoldTest.php`, agrega `use Generador\Operaciones\Exclusiones;` junto
   al `use` de `Yaml`, y al final este caso:
   ```php
   it('el test del candado no viaja a los proyectos generados', function (): void {
       expect(Exclusiones::delArbolBase()->dejaAfuera('tests/Generador/IdentidadDeClientesFueraDelArbolTest.php'))->toBeTrue()
           ->and(file_exists(base_path('tests/Feature/IdentidadDeClientesFueraDelArbolTest.php')))->toBeFalse()
           ->and(pasoDelCiLlamado('Candado de identidad (barrido)')['run'] ?? null)
           ->toBe('php -d memory_limit=1G vendor/bin/pest tests/Generador/IdentidadDeClientesFueraDelArbolTest.php');
   });
   ```
6. Crea `/home/cesar/ai-worktrees/hefesto-scaffold-muni-p0/.superpowers/minimax/muni-p0-perfil-institucion-r2/estatico4.py` con este contenido exacto:
   ```python
   import yaml

   st = yaml.safe_load(open('.github/workflows/ci.yml'))['jobs']['tests']['steps']
   n = {s.get('name'): s for s in st}
   assert n['Candado de identidad (barrido)']['run'] == 'php -d memory_limit=1G vendor/bin/pest tests/Generador/IdentidadDeClientesFueraDelArbolTest.php', 'run del barrido'
   print('estatico4: OK')
   ```

**Tests de aceptación**
- El caso nuevo de `CandadoDeIdentidadSoloEnElScaffoldTest` lo verifica la CI de la PR.
- En local, estático:
  - el archivo está en Generador y no en Feature;
  - no queda ninguna referencia a la ruta vieja en `.github tests tools`, salvo la única permitida: la aserción
    `file_exists(base_path('tests/Feature/IdentidadDeClientesFueraDelArbolTest.php'))->toBeFalse()` del caso nuevo de
    `tests/Generador/CandadoDeIdentidadSoloEnElScaffoldTest.php` (por eso el `grep` lo excluye con `--exclude`);
  - el comentario de `test-aislado.sh` dice la ruta nueva;
  - ESTATICO y `estatico4.py` pasan;
  - `php -l` pasa en los dos tests;
  - actionlint sin shellcheck sale 0;
  - el barrido sin sal, con la exclusión actualizada, da cero.

**Verificación** (cadena final completa):
```
bash $S/verificar.sh muni-p0-perfil-institucion-r3 4 'set -e; test ! -e tests/Feature/IdentidadDeClientesFueraDelArbolTest.php; test -f tests/Generador/IdentidadDeClientesFueraDelArbolTest.php; if grep -rn --exclude=CandadoDeIdentidadSoloEnElScaffoldTest.php "tests/Feature/IdentidadDeClientesFueraDelArbolTest" .github tests tools; then exit 1; fi; test "$(grep -c "el candado de identidad (tests/Generador/IdentidadDeClientesFueraDelArbolTest.php)" tools/dev/test-aislado.sh)" = 1; php -l tests/Generador/IdentidadDeClientesFueraDelArbolTest.php; php -l tests/Generador/CandadoDeIdentidadSoloEnElScaffoldTest.php; python3 /home/cesar/ai-worktrees/hefesto-scaffold-muni-p0/.superpowers/minimax/muni-p0-perfil-institucion-r2/estatico.py; python3 /home/cesar/ai-worktrees/hefesto-scaffold-muni-p0/.superpowers/minimax/muni-p0-perfil-institucion-r2/estatico4.py; bash -n tools/dev/test-aislado.sh; taskset -c 0 actionlint -shellcheck= .github/workflows/ci.yml; if git grep -noP "(?i:municipalidad)\s+(?i:de)\s+\p{Lu}[\p{L}]+(?:\s+\p{Lu}[\p{L}]+)*" -- . ":!vendor" ":!tests/Generador/IdentidadDeClientesFueraDelArbolTest.php" | grep -viE ":(municipalidad de (valle claro|ejemplo))$"; then exit 1; fi'
```
Salida esperada: `exit=0`.

**Commit**
`git commit --only -- tests/Feature/IdentidadDeClientesFueraDelArbolTest.php tests/Generador/IdentidadDeClientesFueraDelArbolTest.php tests/Generador/CandadoDeIdentidadSoloEnElScaffoldTest.php .github/workflows/ci.yml tools/dev/test-aislado.sh -m "test: el candado de identidad vive en tests/Generador para no viajar a los proyectos generados, donde rompería su Pest sin sal"`

## Tarea 5 — El nombre del panel no tumba /admin en producción sin INSTITUCION_TENANT_ID

**Decisión de César (10-dic): opción b.** Crítica ronda 5, objeción 1: el `brandName` de
`a2860938:app/Providers/Filament/AdminPanelProvider.php:78-82` llama a `PerfilInstitucion::actual()`, que arma su clave
de caché con `tenantId()`. En producción sin `INSTITUCION_TENANT_ID`, `tenantId()` lanza `TenantNoConfigurado`
(`b2236078:app/Models/PerfilInstitucion.php:143-145`). Nada la atrapa y la clausura se evalúa en toda página del panel,
login incluido, así que `/admin` entero da 500. `.env.example` trae la variable vacía. Los tests actuales no lo ven,
porque en `testing` el tenant cae a `'local'`. La lectura pública ya la atrapa (`a2860938:app/Support/Sitio/IdentidadVisible.php:95-100`).
Corrección: la clausura atrapa `TenantNoConfigurado`, la reporta y usa `'Administración'`. Nunca da 500 por eso.

Archivos de la tarea: `tests/Feature/Sitio/PieDelSitioTest.php` y `app/Providers/Filament/AdminPanelProvider.php`.
Nada más.

**Pasos**
1. **Hecho en r2:** commit 5a `71d18fe6` con los dos casos, en la forma que deja Pint (no lo toques ni lo rehagas):
   agrega `use App\Exceptions\TenantNoConfigurado;` (antes de `use App\Models\PerfilInstitucion;`) y
   `use Illuminate\Support\Facades\Exceptions;` (después de `use Illuminate\Support\Facades\Cache;`), y al final del
   archivo los casos de `CASOS` (abajo).
2. Crea `/home/cesar/ai-worktrees/hefesto-scaffold-muni-p0/.superpowers/minimax/muni-p0-perfil-institucion-r3/estatico5b.py`
   con este contenido exacto (al crearlo, quita la sangría de 3 espacios del bloque de código de este plan; dentro de
   las cadenas queda la sangría real de los archivos: 12/16/20 espacios en `ORIG` y `BLOQUE`, 0/4/8 en `CASOS`):
   ```python
   SRC = open('app/Providers/Filament/AdminPanelProvider.php', encoding='utf-8').read()
   TEST = open('tests/Feature/Sitio/PieDelSitioTest.php', encoding='utf-8').read()
   ORIG = """            ->brandName(function (): string {
                   $perfil = PerfilInstitucion::actual();

                   return $perfil === null ? 'Administración' : $perfil->nombre_corto;
               })
   """
   BLOQUE = """            ->brandName(function (): string {
                   try {
                       $perfil = PerfilInstitucion::actual();
                   } catch (TenantNoConfigurado $e) {
                       // En producción sin INSTITUCION_TENANT_ID el modelo falla cerrado.
                       // El panel no se cae por eso: muestra el nombre genérico y el
                       // error queda reportado para que se corrija el despliegue.
                       report($e);

                       return 'Administración';
                   }

                   return $perfil === null ? 'Administración' : $perfil->nombre_corto;
               })
   """
   CASOS = """
   it('en producción sin tenant el login del panel responde y se llama Administración', function () {
       Exceptions::fake();
       config(['institucion.tenant_id' => null]);
       app()->detectEnvironment(fn () => 'production');

       try {
           expect(Filament\\Facades\\Filament::getPanel('admin')->getBrandName())->toBe('Administración');
           $this->get('/admin/login')->assertOk()->assertSee('Administración');
       } finally {
           app()->detectEnvironment(fn () => 'testing');
       }

       Exceptions::assertReported(TenantNoConfigurado::class);
   });

   it('con tenant y perfil, el login del panel muestra el nombre de la institución', function () {
       PerfilInstitucion::factory()->create(['nombre_corto' => 'Valle Claro']);

       expect(Filament\\Facades\\Filament::getPanel('admin')->getBrandName())->toBe('Valle Claro');
       $this->get('/admin/login')->assertOk()->assertSee('Valle Claro');
   });
   """
   USOS = "use App\\Exceptions\\TenantNoConfigurado;\nuse App\\Models\\PerfilInstitucion;\nuse App\\Support\\Sitio\\IdentidadVisible;\nuse Illuminate\\Foundation\\Testing\\RefreshDatabase;\nuse Illuminate\\Support\\Facades\\Cache;\nuse Illuminate\\Support\\Facades\\Exceptions;\n"
   assert TEST.endswith(CASOS), 1
   assert TEST.count(CASOS) == 1 and USOS in TEST, 2
   assert 'use App\\Exceptions\\TenantNoConfigurado;\n' in SRC, 3
   assert SRC.count(BLOQUE) == 1, 4
   assert SRC.count(ORIG) == 0, 5
   assert SRC.count('->brandName(') == 1, 6
   print('estatico5b: 6 aserciones OK')
   ```
   Rojo estático, **antes** del arreglo (HEAD es 5a):
   `bash $S/verificar.sh muni-p0-perfil-institucion-r3 5 --rojo 'python3 /home/cesar/ai-worktrees/hefesto-scaffold-muni-p0/.superpowers/minimax/muni-p0-perfil-institucion-r3/estatico5b.py'`.
   Hoy pasan la 1 y la 2, y falla la 3. Si falla la 1 o la 2, **para** y escribe `bloqueo.md` con `git show 71d18fe6`.
3. Precondición: el archivo en HEAD tiene que traer la clausura original, idéntica a `ORIG`. Medido el 10-dic con
   `git show a2860938:app/Providers/Filament/AdminPanelProvider.php | sed -n '78,82p'`, son estas 5 líneas:
   ```
               ->brandName(function (): string {
                   $perfil = PerfilInstitucion::actual();

                   return $perfil === null ? 'Administración' : $perfil->nombre_corto;
               })
   ```
   Compruébalo (es la **precondición** de 5b, no su verde) con
   `bash $S/verificar.sh muni-p0-perfil-institucion-r3 5 'set -e; test "$(sed -n 78,82p app/Providers/Filament/AdminPanelProvider.php | md5sum)" = "$(git show a2860938:app/Providers/Filament/AdminPanelProvider.php | sed -n 78,82p | md5sum)"; test "$(grep -c "^            ->brandName(function (): string {$" app/Providers/Filament/AdminPanelProvider.php)" = 1'`.
   Si sale distinto de 0, **para** y escribe `bloqueo.md`. Si sale 0, en `app/Providers/Filament/AdminPanelProvider.php`:
   - agrega `use App\Exceptions\TenantNoConfigurado;` justo antes de `use App\Filament\AvatarProviders\AvatarLocalProvider;`;
   - reemplaza esas 5 líneas (`ORIG`) por el contenido de `BLOQUE`, literal. El comentario que las precede no cambia.
   No cambies nada más del archivo: `git diff --numstat HEAD -- app/Providers/Filament/AdminPanelProvider.php` da
   `11` agregadas y `1` quitada (medido en seco el 10-dic sobre el archivo de `a2860938`).
4. Verde (5b todavía sin commitear, así que `HEAD` es 5a):
   ```
   bash $S/verificar.sh muni-p0-perfil-institucion-r3 5 'set -e; python3 /home/cesar/ai-worktrees/hefesto-scaffold-muni-p0/.superpowers/minimax/muni-p0-perfil-institucion-r3/estatico5b.py; php -l app/Providers/Filament/AdminPanelProvider.php; php -l tests/Feature/Sitio/PieDelSitioTest.php; test "$(git diff --numstat HEAD -- app/Providers/Filament/AdminPanelProvider.php | cut -f1,2)" = "$(printf "11\t1")"; test -z "$(git diff --name-only HEAD -- tests/Feature/Sitio/PieDelSitioTest.php)"; test "$(git show --numstat --format= HEAD -- tests/Feature/Sitio/PieDelSitioTest.php | cut -f2)" = 0; test "$(git show --name-only --format= HEAD)" = "tests/Feature/Sitio/PieDelSitioTest.php"; git diff --check HEAD'
   ```
   Salida esperada: `exit=0`. (Las tres últimas comprobaciones: el commit 5a solo agrega líneas, solo toca el test, y
   el test no cambió después de 5a.)

**Commit** (5b, el arreglo):
`git commit --only -- app/Providers/Filament/AdminPanelProvider.php -m "panel: sin INSTITUCION_TENANT_ID en producción el nombre cae a Administración en vez de dar 500 en todo /admin"`

Verde después del commit (lo commiteado es lo verificado aunque el hook pase Pint):
```
bash $S/verificar.sh muni-p0-perfil-institucion-r3 5 'set -e; python3 /home/cesar/ai-worktrees/hefesto-scaffold-muni-p0/.superpowers/minimax/muni-p0-perfil-institucion-r3/estatico5b.py; php -l app/Providers/Filament/AdminPanelProvider.php; test -z "$(git status --porcelain -- app/Providers/Filament/AdminPanelProvider.php tests/Feature/Sitio/PieDelSitioTest.php)"; test "$(git show --numstat --format= HEAD -- app/Providers/Filament/AdminPanelProvider.php | cut -f1,2)" = "$(printf "11\t1")"; test "$(git show --name-only --format= HEAD)" = "app/Providers/Filament/AdminPanelProvider.php"'
```
Si Pint cambia el archivo al commitear y este verde falla, **para** y escribe `bloqueo.md` con `git show HEAD`.

**Tests de aceptación** (Pest, en `tests/Feature/Sitio/PieDelSitioTest.php`; corren en la CI de GitHub):
- Sin `INSTITUCION_TENANT_ID` y en `production`: `getBrandName()` es `Administración`, `GET /admin/login` responde 200 y
  contiene `Administración`, y `TenantNoConfigurado` queda reportada (`Exceptions::assertReported`).
- Con la variable (`isla-a` del `beforeEach`) y un perfil con `nombre_corto = 'Valle Claro'`: `getBrandName()` es
  `Valle Claro` y `GET /admin/login` responde 200 y contiene `Valle Claro`.
- Regresión: el caso existente «el nombre del panel sigue al perfil entre peticiones» sigue en verde.

**Rojo de comportamiento en GitHub (lo hace el coordinador, no el constructor):** antes de `revisar`, el coordinador
empuja el commit 5a a la rama `rojo/muni-p0-perfil-institucion-r2-t5`, lanza
`gh workflow run ci.yml --ref rojo/muni-p0-perfil-institucion-r2-t5 -R Hefesto-spa/hefesto-scaffold` y registra
`bash $S/verificar.sh muni-p0-perfil-institucion-r3 5 --rojo 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold --sha <sha de 5a>'`.
Cuándo: después de que el constructor termine y antes de `revisar`. SHA exacto: `71d18fe6` (5a). Marca: `--rojo`.
Criterio: el registro `--rojo` de `ci-github.sh` sobre `71d18fe6` sale 0 (el CI falló) y el coordinador comprueba en el log del job `tests` que aparece `Tests:` con `1 failed` y que el caso con `FAILED`/`⨯`
es exactamente «en producción sin tenant el login del panel responde y se llama Administración», y copia esas dos
líneas literales a `rojo-github-t5.md` en este directorio. Si falla otro caso o hay más de uno, lo anota en `bloqueo.md`. El verde de comportamiento lo da la CI de la PR
(Tarea final, punto 6). La rama `rojo/…` no la borra ninguna sesión (los briefs lo prohíben): queda como deuda con
dueño, **César**, que la borra al cerrar la PR (ver «Fuera de alcance»).

## Tarea final

Cada comando va por separado con `bash $S/verificar.sh muni-p0-perfil-institucion-r3 final '<cmd>'`. Los puntos 4 y 5
tienen dos comandos cada uno; se registran así, literal, una llamada por comando:
```bash
bash $S/verificar.sh muni-p0-perfil-institucion-r3 final 'red-team-fuzzer .'
bash $S/verificar.sh muni-p0-perfil-institucion-r3 final 'red-team-fuzzer --base 8b0321ca655caa2be13d2ec341715f1e7d660e09 .'
bash $S/verificar.sh muni-p0-perfil-institucion-r3 final 'universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh muni-p0-perfil-institucion-r3 final 'set -e; for f in $(git diff --name-only --diff-filter=AM 8b0321ca655caa2be13d2ec341715f1e7d660e09 HEAD); do universal-pattern-detector --with-semgrep "$f"; done'
```
1. `set -e; for f in $(git diff --name-only --diff-filter=AM 8b0321ca655caa2be13d2ec341715f1e7d660e09 HEAD | grep "\.php$"); do php -l "$f"; done`
2. `gitleaks git . --no-banner --redact --config .gitleaks.toml --log-opts=HEAD`
3. `gitleaks dir . --no-banner --redact --config .gitleaks.toml`
4. `red-team-fuzzer .` y además `red-team-fuzzer --base 8b0321ca655caa2be13d2ec341715f1e7d660e09 .`. `--base` existe: `red-team-fuzzer --help`
   muestra `usage: red-team-fuzzer [-h] [--base BASE] [--todo] [--json] [--informe] [ruta]`.
5. `universal-pattern-detector --with-semgrep .` y además, porque el detector excluye `tests/` y solo lee algunas
   extensiones, archivo por archivo sobre el diff:
   `set -e; for f in $(git diff --name-only --diff-filter=AM 8b0321ca655caa2be13d2ec341715f1e7d660e09 HEAD); do universal-pattern-detector --with-semgrep "$f"; done`.
   La salida del revisor muestra cuántos archivos analizó cada corrida. Un «0 analizados» en todos no cuenta como
   limpio: si pasa, anótalo en `bloqueo.md`.
   En el 4 y el 5, salida 1 es un hallazgo alto y se corrige antes de entregar.
6. Suite completa, PHPStan nivel 8, Pint, E2E y proyecto generado, **en GitHub**. El coordinador empuja la rama, abre la
   PR a develop y registra `bash $S/verificar.sh muni-p0-perfil-institucion-r3 final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'`.
   Si un check sale rojo y el arreglo exige un archivo que el plan no nombra, el constructor **para** y escribe
   `bloqueo.md` con el nombre del check y el error literal. Si no, lo corrige **dentro de los archivos de este plan**, con un commit
   `--only` por arreglo y mensaje en español que diga el porqué, y se vuelve a registrar.

## Fuera de alcance

- En un `workflow_dispatch` fuera de `main`/`develop` el barrido se omite sin aviso (el aviso solo cubre
  `pull_request`). Es deliberado: la sal no llega a ramas sin revisar.
- La página `PerfilDeInstitucion` (`a2860938:app/Filament/Pages/PerfilDeInstitucion.php:57,184`) sigue fallando
  cerrado en producción sin `INSTITUCION_TENANT_ID`. Es deliberado: solo se llega a ella autenticado, y editar el
  perfil sin saber de qué isla es no debe ser posible. La Tarea 5 cubre solo el nombre del panel.
- La clausura del nombre del panel atrapa **solo** `TenantNoConfigurado` (decisión de César). Una base o una caché
  caídas siguen propagándose: el login tampoco funcionaría sin base.

- La release a `main` y la regla 1 del barrido (huellas con sal) sobre el árbol completo: corre en el push a main, y
  si develop trae un nombre de cliente se ataca en su propio plan.
- **Requisito para la release (no lo cubre este plan):** después del merge a develop, con el código ya revisado, el
  coordinador corre `gh workflow run ci.yml --ref develop -R Hefesto-spa/hefesto-scaffold`. Con `workflow_dispatch` y
  `github.ref == 'refs/heads/develop'`, el barrido corre con sal. El resultado se registra con `ci-github.sh` sobre ese
  SHA. Un `workflow_dispatch` sobre otra rama no recibe la sal: la condición del barrido exige `main` o `develop`
  (crítica ronda 4, objeción 2).
- **Riesgo residual declarado (no se mitiga aquí):** una PR del mismo repo que edite `ci.yml` podría reescribir la
  condición y leer `secrets.IDENTIDAD_CANDADO_SAL` (el `env` del paso «Candado de identidad (barrido)» en `jobs.tests`) en un push a su rama. Se mitiga con la regla de rama
  y CODEOWNERS sobre `.github/workflows/**` (decisión de César), no en este plan.
- Las menciones de la ruta vieja `tests/Feature/IdentidadDeClientesFueraDelArbolTest.php` en `docs/`, `.ai/`,
  `CLAUDE.md` y `AGENTS.md`, si las hay, quedan obsoletas a propósito. No se tocan en este plan.
- Borrar la rama `rojo/muni-p0-perfil-institucion-r2-t5` (solo lleva el commit 5a, para el rojo en GitHub): deuda con
  dueño, César, al cerrar la PR. Ninguna sesión borra ramas.
- Crear los secretos `TELEGRAM_AVISOS_TOKEN` y `TELEGRAM_AVISOS_CHAT`. Lo decide César.
- Cambiar la funcionalidad del perfil de institución, la página del panel o la identidad visible más allá de lo que
  exija la CI.
- **Deuda con dueño (riesgo que el revisor debe ver):** develop trae `COMUN_TENANT_ID` (`.env.example:301-302`,
  modo `fijo` del módulo `comun`) y esta rama agrega `INSTITUCION_TENANT_ID` para lo mismo. En una isla con `comun`
  pueden divergir. Se unifican cuando el perfil adopte el `TenantScope` de `comun`, en otro plan. Se anota en la PR.
- Borrar la rama vieja o reescribir #192. #192 se cierra con un comentario que apunta a la PR nueva.
- Zona sensible (migración, `.github/workflows`, `.env.example`): la PR queda abierta con la CI en verde, **sin
  merge**, pendiente de la confirmación de otra casa.

## Crítica ronda 4 (Opus, 10-dic): 4 objeciones, incorporadas

(1) el `grep` de la ruta vieja en la Tarea 4 excluye `CandadoDeIdentidadSoloEnElScaffoldTest.php` (su aserción
`file_exists(...)->toBeFalse()` es la única mención permitida); (2) seguridad: el barrido con sal exige además
`github.ref` en `main` o `develop`, así un `workflow_dispatch` sobre una rama sin revisar no recibe la sal (condición
actualizada en el paso, el test PHP, `estatico.py` y el comentario; riesgo residual de una PR que edite `ci.yml`
declarado en «Fuera de alcance»); (3) búsqueda de marcadores con `-z --diff-filter=AM` y `xargs -0`; (4) las cuatro
llamadas de los puntos 4 y 5 de la Tarea final, literales.

## Crítica ronda 5 (Opus, 10-dic): 6 objeciones

Incorporadas la 2 (origen y comprobación del bloque `.env.example`), 3 (regla de `git diff --check`), 4 (medición de
las tres referencias y regla para el test movido), 5 (cita de la sal) y 6 (omisión sin aviso en `workflow_dispatch`
declarada). La 1 es mayor: **Decisión de César (10-dic): opción b** → Tarea 5 (la clausura del `brandName` atrapa
`TenantNoConfigurado` y usa `'Administración'`; test Pest de aceptación por GET del login, rojo antes del arreglo).

## Sellado forzado de r2 (César, 10-dic, ronda extra)

Crítica ronda 6 (Opus): 5 objeciones, todas de forma o comprobaciones adicionales que no cambian el diseño (opción b,
decidida por César) ni la seguridad. Todas aplicadas:
1. Clausura original sin copiar → copiada literal en la Tarea 5 paso 3 (medida con `git show a2860938:… | sed -n 78,82p`),
   precondición registrada con parada a `bloqueo.md`, y aserción 5 de `estatico5.py` (`ORIG` ya no está). El 11/1 se
   midió en seco sobre el archivo de `a2860938`.
2. Test debilitable → `CASOS` con el texto completo y `TEST.endswith(CASOS)`; el verde comprueba que 5a solo agrega
   líneas, solo toca el test y que el test no cambió después.
3. El caso 1 no fijaba el nombre del panel → `getBrandName()` toBe `Administración` antes del GET (y `Valle Claro` en el
   caso 2). El GET 200 + texto es el criterio que pidió César; esto lo refuerza.
4. «La reporta» sin test → `Exceptions::fake()` / `Exceptions::assertReported(TenantNoConfigurado::class)`.
5. Rama `rojo/…` sin dueño → deuda con dueño (César) en «Fuera de alcance».

## r3 (10-dic)

Corrección de un error del plan r2 (forma de Pint en `CASOS`), sin cambio de diseño ni de seguridad: el test es el
mismo, con `use` en vez de nombres completos. Tareas 1-4 y 5a heredadas de r2.

## Sellado forzado de r3 (10-dic, ronda extra de César)

Crítica r3 (Opus): 4 objeciones, de forma y comprobaciones; ninguna cambia diseño ni seguridad. Aplicadas:
1. Verdes de T1-T3 que fallarían sobre el HEAD actual → reemplazados por verdes fijados a los SHA `dde1062e`,
   `b3021818`, `2f6170eb`; T4 tal cual; dicho que la compuerta no exige `--rojo` por tarea (`comprobar-entrega.sh:35,110`).
2. Precondición de 5b sin `set -e` → con `set -e` y etiquetada como precondición.
3. Pint puede reescribir 5b → verde adicional después del commit, con parada a `bloqueo.md`.
4. Rojo en GitHub → cuándo, SHA `71d18fe6`, criterio `1 failed` con el caso exacto y las líneas copiadas a `rojo-github-t5.md`.

PLAN_LISTO
