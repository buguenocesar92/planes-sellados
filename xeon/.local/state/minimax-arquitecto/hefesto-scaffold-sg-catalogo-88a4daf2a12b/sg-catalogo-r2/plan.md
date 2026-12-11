# Plan sg-catalogo-r2: evidencia desde cero del catálogo de servicios (S1) y un arreglo de fondo

Repo `buguenocesar92/hefesto-scaffold` (Hefesto) · worktree `/home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo` ·
rama `feature/servicios-gestionados-catalogo`, 6 commits sobre `origin/develop` (a62d497a), sin push ni PR.
Base de este plan: `baf7e9a876da760d5eac774299bceec7d2242632` (HEAD al sellar). Plan anterior:
`.superpowers/minimax/sg-catalogo/plan.md` (sellado). Su código ya existe. Este carril rehace la evidencia TDD, corrige
un defecto de fondo (Tarea 3) y dos comentarios falsos (Tarea 4).
`V=~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh`. En los comandos va escrito entero.

## Diagnóstico

### La evidencia de `sg-catalogo` no vale: va a r2

- `.superpowers/minimax/sg-catalogo/verificacion.txt:443` es una línea `### VERIFICAR-RETIRADO …`. `verificar.sh` no
  escribe esa marca. El constructor reescribió a mano un bloque `inicio` sin `fin` (tarea 2, `carga-segura …
  EstadoEfectivoTest.php`, corrida muerta a mitad). El archivo es de solo anexar. Por regla, la evidencia de ese
  carril entero se descarta y se rehace aquí. El archivo viejo **no se edita ni se archiva**.
- `verificacion.txt:1-2` tiene dos `inicio` de la tarea 1 seguidos. El primero quedó sin `fin`.
- Rojo de la tarea 1 (`:2-385`): se corrió con `~/bin/carga-segura sgcat -- tools/dev/test-aislado.sh …`, con Docker.
  Ese no es el comando literal del plan sellado, y hoy está prohibido (regla del Xeon, 2-dic). Las verificaciones de
  `:386-442` usaron el mismo camino.

| Tarea de sg-catalogo | Rojo local | Verde local | Tests con base (Feature) | Valor hoy |
|---|---|---|---|---|
| 1 `290b832d` | `:2-385`, con `carga-segura` (Docker), no literal | `:444-480` literal, `exit=0` | `ConfiguracionPresenteTest`: solo CI, nunca corrió | no vale: rojo no literal |
| 2 `f0f6cbca` | `:481-580` literal, `exit=2` (`actual size 0 …`) | `:581-598`, `exit=0` | `EstadoEfectivoTest`: nunca corrió (el intento de `:443` murió) | descartada por la marca a mano |
| 3 `5d87f1bc` | `:599-682`, `exit=1` (`Expecting [] not to be empty`) | `:683-726`, `exit=0` | `SincronizarServiciosTest`: nunca corrió | descartada |
| 4 `3e6cb300` | `:727-791`, `exit=1` (`null is identical to 'catalogoServicios'`) | `:792-809`, `exit=0` | `CatalogoServiciosApiTest`: nunca corrió | descartada |
| 5 `a8f479b3` | `:810-925`, `exit=1` (5 failed) | `:926-1001`, `exit=0` | `ServicioCatalogoPanelTest` y candados: nunca corrió | descartada |
| final `baf7e9a8` | — | ninguna | ningún CI de PR (no hay PR) | falta |

Ninguna verificación remota existe: el código de las tareas 2 a 5 nunca se probó contra una base.

### Lo que sí se puede reconstruir (lo comprobó el arquitecto el 2-dic)

- Cada tarea es **un** commit que trae juntos el test y el código. Los tests no cambiaron desde su commit hasta HEAD
  (`git diff --quiet <commit> HEAD -- <test>` sale 0 en los 9 archivos de test del carril). Los tests coinciden con el
  plan sellado, salvo que `CatalogoServiciosApiTest.php` importa `TestResponse` en vez de nombrarla completa. Es estilo
  Pint y no cambia nada.
- `composer.json` y `composer.lock` no cambian en la rama (`git diff --quiet a62d497a HEAD -- composer.json composer.lock`
  sale 0). El `vendor/` del worktree sirve para los árboles viejos, enlazado con `cp -al`.
- Los tests de `tests/Unit/Servicios/` no arrancan la app (`tests/Pest.php` solo extiende `TestCase` en `Feature` y
  `Generador`). Su rojo es local: árbol del commit padre de la tarea más el archivo de test. El arquitecto lo corrió el
  2-dic en worktrees desechables, ya borrados:

  | Rojo | Árbol (padre) | Test (de HEAD) | Salida real |
  |---|---|---|---|
  | t1 | `a62d497aa966e27734c01b855bd912628aacaee0` | `ValidadorDeFichasTest` | `Tests: 21 failed (0 assertions)`, 21 × `Class "App\Services\Servicios\ValidadorDeFichas" not found` |
  | t2 | `290b832da601f2e46625eb9cd0b6caafb2b5532f` | `EsquemaCatalogoTest` | `Tests: 5 failed (3 assertions)`: `Class "App\Models\ServicioCatalogo" not found` y 2 × `actual size 0 matches expected size 1` |
  | t3 | `f0f6cbcaad692a38dab4c6c249869b97909a76aa` | `FichasDelRepositorioTest` | `Tests: 3 failed (3 assertions)`: `Expecting [] not to be empty` |
  | t4 | `5d87f1bcaf7b33af1b37e477dfc703207dd14701` | `CatalogoApiContratoTest` | `Tests: 3 failed, 1 passed`: `null is identical to 'catalogoServicios'` (la copia byte a byte ya era igual antes) |
  | t5 | `3e6cb300016a4dca27edbc715c33c2a0b7d2a5f2` | `PanelCatalogoEstaticoTest` | `Tests: 5 failed (5 assertions)`: `two arrays are equal` y archivos inexistentes |

  Verde en el worktree real: `./vendor/bin/pest --colors=never tests/Unit/Servicios` → `Tests: 38 passed (116 assertions)`.
- Los cuatro tests de `tests/Feature/Servicios/` del carril usan `RefreshDatabase`, así que su rojo y su verde los da el CI. Sobre
  a62d497a ninguno corta la carga del archivo: fallan por test (clase o ruta inexistente). Tampoco declaran funciones
  que choquen con otras de `tests/`. Por eso pueden ir juntos en una rama de rojo remoto.

### Las tres dudas del constructor (log `_planes-respaldo/sg-catalogo-construye-serie.log:43-49`)

- **Token `read:ssg` en `CatalogoServiciosApiTest`: el test está bien.** `EnsureVpnOrTunnelAccess::handleApiBoundary`
  (`app/Http/Middleware/EnsureVpnOrTunnelAccess.php:96-98`) exige `read:ssg` para todo método seguro en modo `api`, y
  `'headless.token'` es ese middleware en modo `api` (`bootstrap/app.php:144`). `ObservabilidadTest.php:52` usa lo
  mismo. No se toca.
- **`fillForm` con `nombre` (deshabilitado) y `ram_mb` (fuera del formulario) en `ServicioCatalogoPanelTest`: el test
  está bien.** En Filament 5.11 `fillForm` termina en `fillFormDataForTesting`
  (`vendor/filament/schemas/src/Concerns/InteractsWithSchemas.php:618-640`), que hace `data_set` sin comprobar si el campo
  existe o está deshabilitado. Al guardar, `nombre` lleva `->dehydrated(false)`
  (`ServicioCatalogoResource.php:72`) y `handleRecordUpdate` filtra con `Arr::only($data, ServicioCatalogo::COMPUERTAS)`
  (`EditServicioCatalogo.php:25`). No se toca. Si el CI lo contradice, la corrección prevista en el plan anterior
  (dejar en `fillForm` solo las dos compuertas) va en otra ronda.
- **Comentario «74» de `PoliciesCubrenTodoTest.php:155`: es falso y se corrige (Tarea 4).** Con cuatro policies se
  revisaban 74 métodos (37 × 2). La quinta suma `viewAny`, `view` y `update`, revisados con y sin permiso: 80.

### Defectos de fondo

- **D1 (Tarea 3). Una compuerta con fecha futura cuenta como probada y anula el vencimiento de 35 días.**
  `app/Models/ServicioCatalogo.php:171`, `:177` y `:189` solo miran `=== null`. `:184-185` exige que
  `restauracion_probada_en` sea posterior a `now()->subDays(35)`, y una fecha de 2099 también lo es. El panel
  (`ServicioCatalogoResource.php:74-83`) acepta cualquier fecha en los `DateTimePicker`. Un operador que escriba mal el
  año, o que marque «para la semana que viene», deja un servicio en `disponible`, o un `piloto` sin licencia revisada,
  y el portal lo publica con `GET /api/v1/catalogo/servicios`. Va contra la regla «falla hacia lo honesto» del plan
  anterior y contra §16 (restauración probada hace menos de 35 días). El arreglo va en el modelo, que es la fuente
  única del estado: una compuerta cuenta solo si tiene fecha y esa fecha no es futura. El test es un Feature **sin
  base**: arma el modelo en memoria con `forceFill`. Los casts de fecha y `now()` necesitan la app, así que no puede ir
  en `tests/Unit`. El arquitecto lo corrió el 2-dic contra HEAD: `Tests: 9 failed` por
  `Failed asserting that two variables reference the same object.`, y el caso de control pasa. Con el arreglo de abajo
  quedan 10 en verde, los 38 unitarios siguen en verde y `pint --test` pasa sobre los dos archivos.
- **D2 (Tarea 4). Dos comentarios falsos.** `tests/Feature/PoliciesCubrenTodoTest.php:155` («hoy quedan 74 con las
  cinco») y `app/Models/ServicioCatalogo.php:146` («que es lo que puede Watershed prometer»; Watershed no es nada de
  este repo, la empresa es Hefesto).
- **Revisado sin defecto:** el endpoint vive dentro del grupo `headless.token` + `mfa` + `sin-cache`
  (`routes/api.php:52`), entrega solo los diez campos públicos y el estado efectivo, y apagado responde 404. El
  catálogo es central y sin columna de inquilino: no hay IDOR entre tenants. `forceFill` en
  `EditServicioCatalogo.php:25` solo escribe las ocho compuertas. La policy declara solo `viewAny`, `view` y `update`
  con permisos literales. Los overrides del Resource frenan también a super_admin. El seeder crea y asigna los tres
  permisos, `resources.manage` evita los nueve permisos sobrantes y la sincronización no sigue enlaces simbólicos
  (`SincronizarServiciosCommand.php:105`) ni toca las compuertas.

### El CI de develop hoy no deja leer ni el rojo ni el verde

- «Pint + Pest» corta en `composer audit` (`.github/workflows/ci.yml:159-160`) antes de Pest, por el aviso de Filament
  GHSA-qv43-q4qj-j3gv (`filament/filament` v5.11.0 en `composer.lock`). Lo arregla el PR #178.
- «Secretos (gitleaks)» falla en todas las ramas por 3 hallazgos del historial. Lo arregla otra sesión.
- El CI de PR prueba el merge con develop. Cuando #178 entre, los PR de este carril toman el `composer.lock` nuevo sin
  tocar la rama. No se hace rebase ni merge: los sha de este plan tienen que seguir existiendo.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es evidencia rehecha más un predicado privado de una línea (fecha presente y no futura) y dos comentarios; no hay variación de comportamiento ni acoplamiento que lo justifique.

## Reglas del constructor (valen en todas las tareas)

- Constructor **solo Claude** (headless, sonnet basta). Nada de MiniMax, Codex, Gemini ni otro proveedor.
- **TDD** en la Tarea 3: el test va en **su propio commit, antes del código**, con el asunto exacto del plan (lo
  comprueba `comprobar-tdd.sh`). Commits locales con `git commit --only -- <rutas>`, en español, con el porqué y **sin
  ninguna atribución a IA** (ni `Co-Authored-By`, aunque el harness lo sugiera). Sin push, PR, merge ni rebase. Tampoco
  `git stash` ni cambios de rama en el worktree principal. Ningún test existente cambia, salvo el comentario de la
  Tarea 4.
- **Nada de carga en el Xeon.** En local solo corren los comandos literales de este plan: Pest sobre archivos sin base,
  `php -l`, `cmp`, `git` y, en la verificación final, `red-team-fuzzer` y `universal-pattern-detector`. Los dos
  escaneres son estáticos, revisan solo el diff y tardan unos 3 s; la compuerta de entrega los exige. Prohibido: Pest
  con base, `tools/dev/test-aislado.sh`, `~/bin/carga-segura`, PHPStan, Pint sobre el repo, la suite completa y
  `composer install`. Todo eso lo corre el CI del PR. El pre-commit del repo corre Pint y PHPStan solo sobre los
  archivos staged: se tolera y no se salta con `--no-verify`. Si falla, se corrige lo que señala.
- **Regla de seguridad:** prohibido Docker (`docker`, `docker compose`, `podman`, `nerdctl`; este plan no tiene
  `## Docker permitido`). Prohibido inspeccionar procesos, contenedores o servicios ajenos (`docker ps`,
  `/proc/*/environ`, `ps e`, `systemctl show`). Prohibido leer `.env*` o variables `*_PASSWORD`, `*_TOKEN`, `*_KEY` o
  `*_SECRET`. Prohibido editar `~/.local/state` y cualquier archivo bajo `.superpowers/`, salvo lo que escriben
  `verificar.sh` y la Tarea 5 (`reporte.md`). Datos de prueba ficticios. Si algo exige romper una regla, se escribe
  `.superpowers/minimax/sg-catalogo-r2/bloqueo.md` con el error literal y se para.
- **`verificacion.txt` solo lo escribe `verificar.sh`.** Prohibido escribir en él de cualquier otra forma, y prohibido
  tocar `.superpowers/minimax/sg-catalogo/` (el carril viejo). **Si en `.superpowers/minimax/sg-catalogo-r2/verificacion.txt`
  aparece un bloque `### VERIFICAR inicio` sin su `### VERIFICAR fin`** (una corrida muerta a mitad), **no se toca**:
  ni se borra, ni se marca, ni se completa. Se escribe `bloqueo.md` con el número de línea y se para todo el carril.
- Worktrees temporales: solo los de este plan, bajo `/home/cesar/ai-worktrees/sgcat2-*`, y se borran con la limpieza
  indicada, que comprueba la ruta antes de borrar.
- Toda verificación va con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r2 <N|final> [--rojo] '<cmd>'`,
  desde el worktree principal y **tal cual está escrita**. Los comandos de rojo salen con 1 solo si el rojo queda
  demostrado (árbol correcto, test idéntico al de HEAD y fallo por la razón esperada), y con 0 en cualquier otro caso:
  con `--rojo`, un 0 queda como rojo inválido.
- Orden: tareas 1 → 5. La Tarea 4 va después de la 3 porque las dos tocan `ServicioCatalogo.php`.

## Tarea 1: rojo real reconstruido y verde local de los cinco tests unitarios

Archivos del repo: ninguno. Worktrees temporales `sgcat2-rojo-t1` … `sgcat2-rojo-t5`.

1. Preparar (comandos sueltos, sin `verificar.sh`):

```bash
R=/home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo
for par in t1:a62d497aa966e27734c01b855bd912628aacaee0:ValidadorDeFichasTest t2:290b832da601f2e46625eb9cd0b6caafb2b5532f:EsquemaCatalogoTest t3:f0f6cbcaad692a38dab4c6c249869b97909a76aa:FichasDelRepositorioTest t4:5d87f1bcaf7b33af1b37e477dfc703207dd14701:CatalogoApiContratoTest t5:3e6cb300016a4dca27edbc715c33c2a0b7d2a5f2:PanelCatalogoEstaticoTest; do
  IFS=: read -r n base test <<<"$par"
  d=/home/cesar/ai-worktrees/sgcat2-rojo-$n
  git -C "$R" worktree add -q --detach "$d" "$base" || exit 1
  cmp -s "$R/composer.lock" "$d/composer.lock" || { echo "composer.lock distinto en $d"; exit 1; }
  cp -al "$R/vendor" "$d/vendor" || exit 1
  mkdir -p "$d/tests/Unit/Servicios"
  git -C "$R" show "baf7e9a876da760d5eac774299bceec7d2242632:tests/Unit/Servicios/$test.php" > "$d/tests/Unit/Servicios/$test.php" || exit 1
done
```

Si `cmp` falla, escribir `bloqueo.md` (no correr `composer install`).

2. Rojos (desde `/home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo`):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r2 1 --rojo 'cd /home/cesar/ai-worktrees/sgcat2-rojo-t1 && test "$(git rev-parse HEAD)" = a62d497aa966e27734c01b855bd912628aacaee0 || exit 0; test "$(git hash-object tests/Unit/Servicios/ValidadorDeFichasTest.php)" = "$(git rev-parse baf7e9a876da760d5eac774299bceec7d2242632:tests/Unit/Servicios/ValidadorDeFichasTest.php)" || exit 0; o="$(./vendor/bin/pest --colors=never tests/Unit/Servicios/ValidadorDeFichasTest.php 2>&1)"; rc=$?; grep -E "not found|Tests:" <<<"$o" | sort | uniq -c; [ "$rc" -ne 0 ] && grep -qE "Tests: +21 failed" <<<"$o" && grep -qF "Class \"App\Services\Servicios\ValidadorDeFichas\" not found" <<<"$o" && exit 1; exit 0'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r2 1 --rojo 'cd /home/cesar/ai-worktrees/sgcat2-rojo-t2 && test "$(git rev-parse HEAD)" = 290b832da601f2e46625eb9cd0b6caafb2b5532f || exit 0; test "$(git hash-object tests/Unit/Servicios/EsquemaCatalogoTest.php)" = "$(git rev-parse baf7e9a876da760d5eac774299bceec7d2242632:tests/Unit/Servicios/EsquemaCatalogoTest.php)" || exit 0; o="$(./vendor/bin/pest --colors=never tests/Unit/Servicios/EsquemaCatalogoTest.php 2>&1)"; rc=$?; grep -E "not found|Failed asserting|Tests:" <<<"$o" | sort | uniq -c; [ "$rc" -ne 0 ] && grep -qE "Tests: +5 failed" <<<"$o" && grep -qF "Class \"App\Models\ServicioCatalogo\" not found" <<<"$o" && grep -qF "actual size 0 matches expected size 1" <<<"$o" && exit 1; exit 0'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r2 1 --rojo 'cd /home/cesar/ai-worktrees/sgcat2-rojo-t3 && test "$(git rev-parse HEAD)" = f0f6cbcaad692a38dab4c6c249869b97909a76aa || exit 0; test "$(git hash-object tests/Unit/Servicios/FichasDelRepositorioTest.php)" = "$(git rev-parse baf7e9a876da760d5eac774299bceec7d2242632:tests/Unit/Servicios/FichasDelRepositorioTest.php)" || exit 0; o="$(./vendor/bin/pest --colors=never tests/Unit/Servicios/FichasDelRepositorioTest.php 2>&1)"; rc=$?; grep -E "Expecting|Failed asserting|Tests:" <<<"$o" | sort | uniq -c; [ "$rc" -ne 0 ] && grep -qE "Tests: +3 failed" <<<"$o" && grep -qF "Expecting [] not to be empty" <<<"$o" && exit 1; exit 0'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r2 1 --rojo 'cd /home/cesar/ai-worktrees/sgcat2-rojo-t4 && test "$(git rev-parse HEAD)" = 5d87f1bcaf7b33af1b37e477dfc703207dd14701 || exit 0; test "$(git hash-object tests/Unit/Servicios/CatalogoApiContratoTest.php)" = "$(git rev-parse baf7e9a876da760d5eac774299bceec7d2242632:tests/Unit/Servicios/CatalogoApiContratoTest.php)" || exit 0; o="$(./vendor/bin/pest --colors=never tests/Unit/Servicios/CatalogoApiContratoTest.php 2>&1)"; rc=$?; grep -E "Expecting|Failed asserting|Tests:" <<<"$o" | sort | uniq -c; [ "$rc" -ne 0 ] && grep -qE "Tests: +3 failed, 1 passed" <<<"$o" && grep -qF "Failed asserting that null is identical to" <<<"$o" && exit 1; exit 0'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r2 1 --rojo 'cd /home/cesar/ai-worktrees/sgcat2-rojo-t5 && test "$(git rev-parse HEAD)" = 3e6cb300016a4dca27edbc715c33c2a0b7d2a5f2 || exit 0; test "$(git hash-object tests/Unit/Servicios/PanelCatalogoEstaticoTest.php)" = "$(git rev-parse baf7e9a876da760d5eac774299bceec7d2242632:tests/Unit/Servicios/PanelCatalogoEstaticoTest.php)" || exit 0; o="$(./vendor/bin/pest --colors=never tests/Unit/Servicios/PanelCatalogoEstaticoTest.php 2>&1)"; rc=$?; grep -E "Failed asserting|Tests:" <<<"$o" | sort | uniq -c; [ "$rc" -ne 0 ] && grep -qE "Tests: +5 failed" <<<"$o" && grep -qF "Failed asserting that two arrays are equal" <<<"$o" && exit 1; exit 0'
```

Salida esperada (la de la tabla del diagnóstico): los cinco comandos con `exit=1` y `verificar.sh` con 0.

3. Verde (en el worktree real):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r2 1 './vendor/bin/pest --colors=never tests/Unit/Servicios'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r2 1 'cmp schemas/openapi/headless-v1.json presets/astro-react/archivos/frontend-astro/openapi/headless-v1.json && for f in config/servicios.php app/Enums/NivelServicio.php app/Enums/EstadoCatalogo.php app/Enums/ModoIngreso.php app/Enums/CapacidadArcop.php app/Services/Servicios/ValidadorDeFichas.php database/migrations/2026_12_02_000001_create_servicios_catalogo_table.php app/Models/ServicioCatalogo.php database/factories/ServicioCatalogoFactory.php app/Console/Commands/SincronizarServiciosCommand.php app/Http/Controllers/Api/V1/CatalogoServiciosController.php routes/api.php app/Policies/ServicioCatalogoPolicy.php app/Filament/Resources/ServicioCatalogoResource.php app/Filament/Resources/ServicioCatalogoResource/Pages/ListServiciosCatalogo.php app/Filament/Resources/ServicioCatalogoResource/Pages/EditServicioCatalogo.php database/seeders/RolesSeeder.php config/filament-shield.php; do php -l "$f" >/dev/null || exit 1; done && echo SINTAXIS_Y_CONTRATO_OK'
```

Esperado: `Tests: 38 passed (116 assertions)` y `SINTAXIS_Y_CONTRATO_OK`, los dos con `exit=0`.

4. Limpiar:

```bash
R=/home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo
for n in t1 t2 t3 t4 t5; do p=/home/cesar/ai-worktrees/sgcat2-rojo-$n; git -C "$R" worktree list --porcelain | grep -qx "worktree $p" && git -C "$R" worktree remove --force "$p"; done; git -C "$R" worktree prune
```

Criterios: cinco bloques `tarea=1 rojo=1 exit=1` y dos verdes `tarea=1 rojo=0 exit=0`. No quedan worktrees
`sgcat2-rojo-*`. `test -x vendor/bin/pest` sigue en el worktree real: los enlaces duros no se llevan el original.

## Tarea 2: rama de rojo remoto para los tests con base (sin push)

Archivos de `feature/servicios-gestionados-catalogo`: ninguno. Se crea una rama local que **nunca se fusiona**:
`test/sg-catalogo-r2-rojo` = a62d497a (develop, sin nada del carril) más solo los cuatro tests Feature del carril, tal
como están en HEAD. Da el rojo de las tareas 2, 3, 4 y 5 de sg-catalogo.

```bash
R=/home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo; A=/home/cesar/ai-worktrees/sgcat2-rama-rojo
git -C "$R" worktree add -q -b test/sg-catalogo-r2-rojo "$A" a62d497aa966e27734c01b855bd912628aacaee0 || exit 1
cp -al "$R/vendor" "$A/vendor" || exit 1
git -C "$A" checkout baf7e9a876da760d5eac774299bceec7d2242632 -- tests/Feature/Servicios/CatalogoServiciosApiTest.php tests/Feature/Servicios/EstadoEfectivoTest.php tests/Feature/Servicios/ServicioCatalogoPanelTest.php tests/Feature/Servicios/SincronizarServiciosTest.php
git -C "$A" commit -q -m "test(sg-catalogo-r2): rama de rojo remoto, no se fusiona" -m "Los cuatro tests con base del catálogo de servicios contra develop (a62d497a), antes de cualquier código del carril: su rojo solo lo puede dar el CI del PR."
git -C "$R" worktree list --porcelain | grep -qx "worktree $A" && git -C "$R" worktree remove --force "$A"; git -C "$R" worktree prune
```

(El `vendor/` enlazado es para que el pre-commit pueda correr sobre los archivos staged; está en `.gitignore`.)

Verificación (local, sin red):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r2 2 'git rev-parse --verify -q refs/heads/test/sg-catalogo-r2-rojo >/dev/null && test "$(git rev-parse test/sg-catalogo-r2-rojo^)" = a62d497aa966e27734c01b855bd912628aacaee0 && test "$(git diff --name-only test/sg-catalogo-r2-rojo^ test/sg-catalogo-r2-rojo | tr "\n" " ")" = "tests/Feature/Servicios/CatalogoServiciosApiTest.php tests/Feature/Servicios/EstadoEfectivoTest.php tests/Feature/Servicios/ServicioCatalogoPanelTest.php tests/Feature/Servicios/SincronizarServiciosTest.php " && git diff --quiet baf7e9a876da760d5eac774299bceec7d2242632 test/sg-catalogo-r2-rojo -- tests/Feature/Servicios/CatalogoServiciosApiTest.php tests/Feature/Servicios/EstadoEfectivoTest.php tests/Feature/Servicios/ServicioCatalogoPanelTest.php tests/Feature/Servicios/SincronizarServiciosTest.php && test -z "$(git ls-tree -r --name-only test/sg-catalogo-r2-rojo -- app/Models/ServicioCatalogo.php)" && echo RAMA_DE_ROJO_OK'
```

Esperado: `RAMA_DE_ROJO_OK`, `exit=0`. El rojo remoto lo registra el coordinador (Cierre, C2) con `rojo-pr.sh`,
bajo `tarea=2`.

## Tarea 3: bugfix, una compuerta con fecha futura no cuenta como probada

Archivos exactos:
- `tests/Feature/Servicios/CompuertaConFechaFuturaTest.php` (nuevo, **commit propio antes del código**);
- `app/Models/ServicioCatalogo.php` (solo lo indicado en 3.3);
- `CHANGELOG.md` (una viñeta).

### 3.1 Test, escrito primero y commiteado solo

`tests/Feature/Servicios/CompuertaConFechaFuturaTest.php`, literal (el arquitecto lo corrió contra HEAD y pasó
`pint --test`):

```php
<?php

declare(strict_types=1);

use App\Enums\EstadoCatalogo;
use App\Enums\ModoIngreso;
use App\Models\ServicioCatalogo;

/**
 * Sin base: el servicio se arma en memoria. Una compuerta con fecha futura no
 * está probada, y una restauración «probada» en el futuro no puede saltarse el
 * vencimiento de 35 días.
 *
 * @param  array<string, mixed>  $compuertas
 * @param  array<string, mixed>  $ficha
 */
function servicioConCompuertasEnMemoria(array $compuertas = [], array $ficha = []): ServicioCatalogo
{
    return (new ServicioCatalogo)->forceFill(array_merge(
        [
            'estado' => EstadoCatalogo::Disponible,
            'ingreso' => ModoIngreso::Oidc,
            'vigente' => true,
            'restauracion_por_elemento' => false,
        ],
        $ficha,
        array_fill_keys(ServicioCatalogo::COMPUERTAS_DE_DISPONIBLE, now()->subDay()),
        $compuertas,
    ));
}

it('con las siete compuertas probadas ayer sigue disponible', function (): void {
    expect(servicioConCompuertasEnMemoria()->estadoEfectivo())->toBe(EstadoCatalogo::Disponible);
});

it('una compuerta de disponible con fecha futura no cuenta', function (string $compuerta): void {
    expect(servicioConCompuertasEnMemoria([$compuerta => now()->addYear()])->estadoEfectivo())
        ->toBe(EstadoCatalogo::APedido);
})->with(ServicioCatalogo::COMPUERTAS_DE_DISPONIBLE);

it('un piloto con la licencia revisada en el futuro baja a pedido', function (): void {
    $servicio = servicioConCompuertasEnMemoria(['licencia_revisada_en' => now()->addDay()], ['estado' => EstadoCatalogo::Piloto]);

    expect($servicio->estadoEfectivo())->toBe(EstadoCatalogo::APedido);
});

it('la restauración por elemento con fecha futura no cuenta', function (): void {
    $servicio = servicioConCompuertasEnMemoria(
        ['restauracion_elemento_probada_en' => now()->addDay()],
        ['restauracion_por_elemento' => true],
    );

    expect($servicio->estadoEfectivo())->toBe(EstadoCatalogo::APedido);
});
```

Commit del test, solo:
`git commit --only -m "test(servicios): una compuerta con fecha futura no cuenta" -m "<porqué: hoy una fecha futura sostiene disponible o piloto y anula el vencimiento de 35 días de la restauración>" -- tests/Feature/Servicios/CompuertaConFechaFuturaTest.php`
(antes, `git add -- tests/Feature/Servicios/CompuertaConFechaFuturaTest.php`, solo ese archivo, para que `--only` lo
encuentre).

### 3.2 Rojo local (con el commit del test como HEAD y sin el arreglo)

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r2 3 --rojo 'test "$(git log -1 --format=%s)" = "test(servicios): una compuerta con fecha futura no cuenta" || exit 0; git diff --quiet baf7e9a876da760d5eac774299bceec7d2242632 HEAD -- app/Models/ServicioCatalogo.php || exit 0; git diff --quiet HEAD -- app/Models/ServicioCatalogo.php || exit 0; o="$(./vendor/bin/pest --colors=never tests/Feature/Servicios/CompuertaConFechaFuturaTest.php 2>&1)"; rc=$?; grep -E "Failed asserting|Tests:" <<<"$o" | sort | uniq -c; [ "$rc" -ne 0 ] && grep -qE "Tests: +9 failed" <<<"$o" && grep -qF "Failed asserting that two variables reference the same object" <<<"$o" && ! grep -q SQLSTATE <<<"$o" && exit 1; exit 0'
```

Esperado: `Tests: 9 failed` (los 7 casos del dataset, el piloto y la restauración por elemento), el caso de control en
verde, `exit=1` y `verificar.sh` con 0. Si aparece `SQLSTATE`, el test tocó la base: `bloqueo.md`.

### 3.3 Código

`app/Models/ServicioCatalogo.php`:

- Agregar `use Carbon\CarbonInterface;` entre `use App\Enums\NivelServicio;` y `use Illuminate\Database\Eloquent\Model;`.
- En `estadoEfectivo()`, reemplazar el retorno del piloto:

```php
            return $this->compuertaProbada('licencia_revisada_en')
                ? EstadoCatalogo::Piloto
                : EstadoCatalogo::APedido;
```

- En el `foreach (self::COMPUERTAS_DE_DISPONIBLE …)`, la condición pasa a `if (! $this->compuertaProbada($compuerta)) {`.
- El bloque de `$restauracion` (vencimiento de 35 días) **no cambia**.
- La condición de la restauración por elemento pasa a
  `if ($this->restauracion_por_elemento && ! $this->compuertaProbada('restauracion_elemento_probada_en')) {`.
- Después de `estadoEfectivo()`, el método nuevo:

```php
    /**
     * Una compuerta cuenta solo si tiene fecha y esa fecha no es futura: una marca
     * puesta «para más adelante» no prueba nada y, en la restauración, saltaría el
     * vencimiento de 35 días.
     */
    private function compuertaProbada(string $compuerta): bool
    {
        $marca = $this->getAttribute($compuerta);

        return $marca instanceof CarbonInterface && ! $marca->isFuture();
    }
```

Como el foreach ya rechaza una `restauracion_probada_en` futura, el bloque de 35 días queda acotado por los dos lados.

`CHANGELOG.md`: al final de la sección «### Nuevo: catálogo de servicios gestionados, apagado por omisión», después
de la viñeta que empieza con «Se enciende con», agregar:

```markdown
- Una compuerta marcada con fecha futura no cuenta: no sostiene «piloto» ni «disponible» ni alarga la validez de 35
  días de la prueba de restauración.
```

Commit del arreglo:
`git commit --only -m "fix(servicios): el estado efectivo ignora las compuertas con fecha futura" -m "<porqué>" -- app/Models/ServicioCatalogo.php CHANGELOG.md`.

### 3.4 Verificación local

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r2 3 './vendor/bin/pest --colors=never tests/Feature/Servicios/CompuertaConFechaFuturaTest.php tests/Unit/Servicios'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r2 3 'php -l app/Models/ServicioCatalogo.php && php -l tests/Feature/Servicios/CompuertaConFechaFuturaTest.php'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r2 3 'bash .superpowers/minimax/sg-catalogo-r2/comprobar-tdd.sh baf7e9a876da760d5eac774299bceec7d2242632 "test(servicios): una compuerta con fecha futura no cuenta" "fix(servicios): el estado efectivo ignora las compuertas con fecha futura" tests/Feature/Servicios/CompuertaConFechaFuturaTest.php && git diff --quiet baf7e9a876da760d5eac774299bceec7d2242632 HEAD -- tests/Feature/Servicios/EstadoEfectivoTest.php tests/Unit/Servicios && echo TAREA_3_OK'
```

Esperado: 48 tests en verde (10 + 38), `exit=0` en los tres, `TDD_OK …` y `TAREA_3_OK`. El verde de
`EstadoEfectivoTest` con el arreglo lo da el CI del PR real.

## Tarea 4: dos comentarios que no dicen la verdad

Archivos exactos: `tests/Feature/PoliciesCubrenTodoTest.php` (solo el comentario de la línea 155) y
`app/Models/ServicioCatalogo.php` (solo el docblock de `estadoEfectivo()`).

- `PoliciesCubrenTodoTest.php`: `// ya no pasan por acá, ver el reject() de arriba); hoy quedan 74 con las cinco` pasa a
  `// ya no pasan por acá, ver el reject() de arriba); hoy quedan 80 con las cinco`.
- `ServicioCatalogo.php`: `* «a pedido», que es lo que puede Watershed prometer sin haberlo probado.` pasa a
  `* «a pedido», que es lo único que Hefesto puede prometer sin haberlo probado.`

Commit: `git commit --only -m "docs(servicios): corrige dos comentarios que no decían la verdad" -m "<porqué: el conteo de métodos de policies con cinco es 80 y Watershed no es nada de este repo>" -- tests/Feature/PoliciesCubrenTodoTest.php app/Models/ServicioCatalogo.php`.

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r2 4 'grep -qF "hoy quedan 80 con las cinco" tests/Feature/PoliciesCubrenTodoTest.php && ! grep -rqi watershed app tests && test "$(git diff HEAD~1 HEAD --numstat -- tests/Feature/PoliciesCubrenTodoTest.php app/Models/ServicioCatalogo.php | cut -f1,2 | tr "\n" " ")" = "$(printf "1\t1 1\t1 ")" && php -l tests/Feature/PoliciesCubrenTodoTest.php && php -l app/Models/ServicioCatalogo.php && echo TAREA_4_OK'
```

Esperado: `TAREA_4_OK`, `exit=0`. Cada archivo cambia exactamente una línea.

## Tarea 5: verificación final (constructor)

En este orden, cada comando con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r2 final '<cmd>'`:

1. `./vendor/bin/pest --colors=never tests/Unit/Servicios tests/Feature/Servicios/CompuertaConFechaFuturaTest.php` → 48 pasados, `exit=0`.
2. `red-team-fuzzer .` → sin hallazgos ALTO, salida 0.
3. `universal-pattern-detector --with-semgrep .` → salida 0.
4. `test -z "$(git status --short)" && test "$(git rev-list --count baf7e9a876da760d5eac774299bceec7d2242632..HEAD)" = 3 && echo ARBOL_LIMPIO`
   (`.superpowers/` está en `.gitignore:54`, así que no aparece en `git status`).

Después, `.superpowers/minimax/sg-catalogo-r2/reporte.md` (única escritura permitida bajo `.superpowers/` fuera de
`verificar.sh`): los tres commits nuevos, el sha de `test/sg-catalogo-r2-rojo` y las salidas de los rojos. Sin push.

## Cierre (coordinador)

**Constructor:** termina en la Tarea 5. `git status --short` limpio salvo `.superpowers/`. No hace push, no abre ni
cierra PR.

**Coordinador** (desde `/home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo`, cuenta personal de `gh`, un CI a la
vez, push con `SKIP_PREPUSH_TESTS=1`):

- **C0. Sellar** con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh sellar sg-catalogo-r2`
  con HEAD en `baf7e9a8`. El plan y sus dos scripts (`rojo-pr.sh`, `comprobar-tdd.sh`) viven en
  `.superpowers/minimax/sg-catalogo-r2/`, que `.gitignore:54` ignora: no se versionan. Constructor Claude
  (`CONSTRUCTOR_MODELO=sonnet`), nunca `minimax-construye.sh`.
- **C1. Prerrequisitos del CI**, antes de cualquier push: #178 fusionado en develop
  (`gh pr view 178 -R buguenocesar92/hefesto-scaffold --json state -q .state` = `MERGED`) y los 3 hallazgos de
  gitleaks del historial resueltos en develop. Sin lo primero no se lee ningún rojo ni verde. Sin lo segundo, el verde
  nunca queda todo `pass|skipping`. No rebasear ni fusionar develop en la rama.
- **C2. Rojo remoto:**
  - `SHA=$(git rev-parse test/sg-catalogo-r2-rojo)`; `SKIP_PREPUSH_TESTS=1 git push origin test/sg-catalogo-r2-rojo`.
  - `gh pr create -R buguenocesar92/hefesto-scaffold --draft --base develop --head test/sg-catalogo-r2-rojo --title "NO FUSIONAR: rojo remoto sg-catalogo-r2" --body "Solo evidencia TDD de sg-catalogo-r2: se cierra sin fusionar."`
  - `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh sg-catalogo-r2 2 --rojo 'bash .superpowers/minimax/sg-catalogo-r2/rojo-pr.sh <PR_ROJO> <SHA> EstadoEfectivoTest SincronizarServiciosTest CatalogoServiciosApiTest ServicioCatalogoPanelTest'`
    → `ROJO DEMOSTRADO`, `exit=1`. `rojo-pr.sh` es el de r7-whatsapp-r2 con el espacio de nombres cambiado a
    `Tests\Feature\Servicios\`. Sale 1 solo si los checks terminaron, la cabeza es `<SHA>` y cada clase aparece como
    `FAIL` en el log de los runs fallidos.
- **C3. Verde en el PR real:**
  - `SKIP_PREPUSH_TESTS=1 git push -u origin feature/servicios-gestionados-catalogo`.
  - `gh pr create -R buguenocesar92/hefesto-scaffold --draft --base develop --head feature/servicios-gestionados-catalogo --title "Catálogo de servicios gestionados (S1), apagado por omisión" --body-file <cuerpo sin atribución a IA>`.
  - `bash /home/cesar/ai-worktrees/_planes-respaldo/verde-pr.sh sg-catalogo-r2 final hefesto-scaffold <PR>`.
    Cubre lo que el Xeon no corre: los cuatro tests con base del carril, `CompuertaConFechaFuturaTest`,
    `ConfiguracionPresenteTest`, los candados de policies, panel y API (`PoliciesCubrenTodoTest`,
    `NomenclaturaPermisosShieldTest`, `ApiExigeSegundoFactorTest`, `FronteraDeRolTest`, `HeadlessListaPermitidaTest`,
    `FrontendAstroReactTest`), `MigracionesPortablesTest` en MariaDB y Postgres, Pint, PHPStan nivel 8, Trivy y gitleaks.
- **C4.** `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh revisar sg-catalogo-r2` con la
  cadena vigente.
- **C5. Tras el veredicto:** `gh pr close <PR_ROJO> -R buguenocesar92/hefesto-scaffold --delete-branch` y
  `git branch -D test/sg-catalogo-r2-rojo`. El PR real sale de borrador solo con APROBADO.

**Conteo de evidencia esperada en `verificacion.txt` de sg-catalogo-r2:** 6 rojos locales (5 en la Tarea 1 y 1 en la
3), 1 rojo remoto (C2, 4 clases), verdes locales en las tareas 1 a 4 y en la final, y 1 verde remoto (`verde-pr.sh`
final).

## Fuera de alcance

- Tocar `.superpowers/minimax/sg-catalogo/` (plan, `verificacion.txt`, logs): no se edita, no se archiva, no se borra.
- `->maxDate(now())` en los `DateTimePicker` del panel. El modelo ya neutraliza la fecha futura (Tarea 3), y el aviso
  en el formulario necesita un test Livewire con base: va en otro carril si se quiere.
- Cambiar los tests de `tests/Feature/Servicios/` que ya existen, incluidos los dos casos que dudaba el constructor
  (`read:ssg` y `fillForm`): están bien. Si el CI los contradice, se corrigen en otra ronda.
- El arreglo de Filament (#178) y el de gitleaks del historial de develop.
- Pantallas del portal, fichas nuevas, la de Documentos, el estado por informe del nodo, y todo lo listado en
  «Fuera de alcance» del plan anterior.
- Rebase o merge de develop; push, PR o cierre de PR por parte del constructor.

PLAN_LISTO
