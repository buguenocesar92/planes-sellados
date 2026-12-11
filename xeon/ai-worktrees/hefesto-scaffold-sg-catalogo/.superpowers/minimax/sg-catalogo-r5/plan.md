# Plan sg-catalogo-r5: PR #203 al día con develop y Pest en verde

Repo `Hefesto-spa/hefesto-scaffold` (Hefesto) · worktree `/home/cesar/ai-worktrees/hefesto-scaffold-sg-catalogo` ·
rama `feature/servicios-gestionados-catalogo` · PR **#203** a `develop`.

## Datos de cliente: no

`export S=~/.claude/skills/minimax-con-arquitecto-claude/scripts` en todo el plan (exportada: los comandos de
`verificar.sh` corren en `bash -c`). SHA medidos: rama remota `2f72f30a`, `origin/develop` `8b0321ca`.

## Diagnóstico (medido por el arquitecto el 2026-12-10)

1. **El worktree local está atrasado respecto de su propia rama remota.** `git rev-parse HEAD` = `8d07390f`;
   `git rev-parse origin/feature/servicios-gestionados-catalogo` = `2f72f30a` («Merge develop en
   feature/servicios-gestionados-catalogo», 6-dic). `git merge-base --is-ancestor HEAD origin/feature/...` = verdadero:
   avance rápido sin conflicto. Árbol limpio. Varios archivos que este plan cita (p. ej.
   `app/Policies/HeadlessApiTokenPolicy.php`, `tests/Feature/HeadlessTokensPermisoPropioTest.php`,
   `tests/Feature/Asistente/AmbitoTest.php`) **no existen en `8d07390f`**: aparecen tras el avance rápido o la fusión.
2. **La PR está en conflicto con develop.** `gh pr view 203` → `mergeable=CONFLICTING`, `mergeStateStatus=DIRTY`.
   `git rev-list --count origin/feature/...​..origin/develop` = 47 commits nuevos en develop.
   `git merge-tree --write-tree --name-only origin/develop origin/feature/...` → un solo conflicto:
   `database/seeders/RolesSeeder.php` (namespace `Database\Seeders`; develop añade `use App\Asistente\Permisos;` en
   la línea 5), dos trozos:
   - lista `$permissions = [` (línea 65 en la rama): develop agrega `...Permisos::TODOS,` (permisos del asistente R8) y
     la rama `...self::PERMISOS_SERVICIOS_CATALOGO,`, ambos antes de `'manage_headless_api_token'`.
   - `$admin->syncPermissions([` (línea 78 en la rama): develop `'access_panel_admin', ...Permisos::TODOS,` y la rama
     `'access_panel_admin', ...self::PERMISOS_SERVICIOS_CATALOGO,`; ambos terminan en
     `...$this->permisosDeAdministrador(), ]);`.
   Los dos lados son aditivos: la resolución correcta conserva **ambos** spreads en **ambos** bloques.
   `composer.json`/`composer.lock` no cambian entre la base `77acae99` y `origin/develop`: `vendor/` sigue válido.
3. **Pest rojo en la CI de `2f72f30a`** (run 47676049491, job «Pint + Pest»): 1 failed / 3881 passed. Falla
   `tests/Unit/Servicios/PanelCatalogoEstaticoTest.php:52-54` («el candado de policies cuenta cinco»): busca
   `toHaveCount(5` en `tests/Feature/PoliciesCubrenTodoTest.php`, pero en `2f72f30a` ese archivo dice
   `toHaveCount(6, ...)` (línea 106), porque la rama suma `ServicioCatalogoPolicy` a las cinco de develop
   (HeadlessApiToken, OnboardingProgress, OnboardingStep, Solicitud, User; `RolePolicy` se excluye). El candado
   estático quedó viejo. «CI listo» falla solo por arrastre.
4. **Hueco de prueba:** `PanelCatalogoEstaticoTest.php:41-50` («el seeder reparte…») solo busca la cadena
   `PERMISOS_SERVICIOS_CATALOGO` en el seeder; no detecta una resolución que pierda un spread en `syncPermissions`.
   PHPStan no analiza `database/` (`phpstan.neon:30-37`), y los tests Unit leen el seeder como texto.
   `tests/Pest.php:16-18` vincula `TestCase` solo a `Feature` y `Generador`: `tests/Unit` corre sin app ni base.
   Los Feature usan `RefreshDatabase` contra MariaDB (`phpunit.xml:31`): no se corren en local (sin base propia,
   sin Docker); los cubre la CI de GitHub.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una fusión de ramas y dos tests estáticos; no hay tres casos
  ni acoplamiento probado que lo justifiquen.

## Reglas para el constructor

- Orden estricto: Tarea 1 → 2 → 3 → final. TDD: rojo primero con `bash $S/verificar.sh sg-catalogo-r5 <N> --rojo '<cmd>'`,
  luego verde sin `--rojo`.
- Commit por tarea con `git commit --only -m "<mensaje>" -- <rutas>`; en la Tarea 2 el commit es el de la fusión
  (`git commit -m`, sin pathspec, porque un merge no lo admite). Mensajes literales del plan, en español, **sin
  atribución a IA**, sin `--no-verify`, sin variables `*_OMITIR`, sin Docker, sin subir `CARGA_MAX`.
- Prohibido: `git reset --hard`, `rebase`, force-push, borrar ramas o worktrees, push, abrir/mergear PR (eso es del
  coordinador), editar `verificacion.txt` a mano.
- Si un test es contradictorio con el plan, o aparece un conflicto distinto del descrito, **parar y reportar** en
  `bloqueo.md`; no improvisar.
- Si un comando del plan sale distinto de 0 por código que viene de develop (archivo que estas tareas no tocan),
  **no se corrige**: se escribe `bloqueo.md` con archivo:línea y se **para**; el arquitecto re-planifica.
- Igual si un escáner (`red-team-fuzzer`, `universal-pattern-detector`) sale distinto de 0 por líneas que ya existían en
  `8d07390f` o que vienen de develop: no se corrigen; `bloqueo.md` con archivo:línea y el hallazgo, y parar. (Medido:
  `red-team-fuzzer --todo database/seeders/RolesSeeder.php` en `8d07390f` → 0 ALTO, salida 0.)

## Tarea 1 — avance rápido y test del seeder (rojo antes de fusionar)

**Pasos**
1. Precondición: `test -z "$(git status --short)"` y `git branch --show-current` = `feature/servicios-gestionados-catalogo`.
2. `git fetch origin`; comprobar que nada se movió:
   `test "$(git rev-parse origin/feature/servicios-gestionados-catalogo)" = "$(git rev-parse 2f72f30a^{commit})" && test "$(git rev-parse origin/develop)" = "$(git rev-parse 8b0321ca^{commit})" || { echo "rama remota o develop movidas" >> .superpowers/minimax/sg-catalogo-r5/bloqueo.md; false; }`.
   Si ese comando sale distinto de 0, **parar** sin seguir con el merge. Si sale 0, `git merge --ff-only origin/feature/servicios-gestionados-catalogo` (HEAD pasa a `2f72f30a`).
3. Añadir al final de `tests/Unit/Servicios/PanelCatalogoEstaticoTest.php` este caso, literal:
   ```php
   it('el seeder crea y asigna al admin los permisos del asistente y los del catálogo', function (): void {
       $seeder = fuenteDelPanelDeServicios('database/seeders/RolesSeeder.php');
       preg_match('/\$permissions = \[(.*?)\n\s*\];/s', $seeder, $lista);
       preg_match('/\$admin->syncPermissions\(\[(.*?)\]\);/s', $seeder, $admin);

       expect($seeder)->toMatch('/^use App\\\\Asistente\\\\Permisos;$/m');
       foreach ([$lista[1] ?? '', $admin[1] ?? ''] as $bloque) {
           expect($bloque)->toContain('...Permisos::TODOS')
               ->and($bloque)->toContain('...self::PERMISOS_SERVICIOS_CATALOGO');
       }
       expect($admin[1] ?? '')->toContain('...$this->permisosDeAdministrador()');
       expect($lista[1] ?? '')->toContain("'access_panel_admin'")
           ->and($lista[1] ?? '')->toContain("'manage_headless_api_token'")
           ->and($admin[1] ?? '')->toContain("'access_panel_admin'");
   });
   ```
   Por qué: fija la resolución del conflicto en los dos bloques y el `use` de develop.

**Tests de aceptación**
- «el seeder crea y asigna al admin los permisos del asistente y los del catálogo»: entrada = fuente del seeder;
  aserciones = `use App\Asistente\Permisos;` presente, `...Permisos::TODOS` y `...self::PERMISOS_SERVICIOS_CATALOGO`
  en `$permissions` y en `syncPermissions`, `...$this->permisosDeAdministrador()` en `syncPermissions`, `'access_panel_admin'`
  en los dos bloques y `'manage_headless_api_token'` en `$permissions` (presentes en ambos lados: `2f72f30a` líneas 66, 69, 79;
  develop líneas 55, 61, 75).
  **Rojo en `2f72f30a`** (falta todo lo de develop).

**Verificación**
```bash
bash $S/verificar.sh sg-catalogo-r5 1 --rojo "vendor/bin/pest tests/Unit/Servicios/PanelCatalogoEstaticoTest.php --filter='asistente y los del'"
# verde de la tarea (no depende de la fusión): el archivo es PHP válido y el caso previo sigue verde
bash $S/verificar.sh sg-catalogo-r5 1 "git merge-base --is-ancestor 2f72f30a HEAD && php -l tests/Unit/Servicios/PanelCatalogoEstaticoTest.php && vendor/bin/pest tests/Unit/Servicios/PanelCatalogoEstaticoTest.php --filter='seeder reparte'"
```

**Commit**: `git commit --only -m "test(servicios): el seeder conserva los permisos del asistente y los del catálogo en los dos bloques" -- tests/Unit/Servicios/PanelCatalogoEstaticoTest.php`

## Tarea 2 — fusión de develop con el seeder resuelto

**Pasos**
1. `git merge --no-ff --no-commit origin/develop` → conflicto solo en `database/seeders/RolesSeeder.php`
   (`git diff --name-only --diff-filter=U` debe listar solo ese; si lista otro, `bloqueo.md` y parar).
2. Antes de editar, confirmar la cabecera con `git show origin/develop:database/seeders/RolesSeeder.php | sed -n 1,15p`
   (`use App\Asistente\Permisos;`).
3. En `RolesSeeder.php`, primer trozo: el comentario de develop sobre el asistente, `...Permisos::TODOS,` y luego
   `...self::PERMISOS_SERVICIOS_CATALOGO,`, seguidos del comentario y `'manage_headless_api_token'` existentes.
   Segundo trozo: el comentario de develop y `$admin->syncPermissions([` con `'access_panel_admin',`,
   `...Permisos::TODOS,`, `...self::PERMISOS_SERVICIOS_CATALOGO,`, `...$this->permisosDeAdministrador(),` y `]);`
   (multilínea). Sin marcadores `<<<<<<<`, `|||||||`, `=======`, `>>>>>>>`.
4. Orden exacto: (a) `git add database/seeders/RolesSeeder.php` (registra la resolución a mano en el índice);
   (b) `vendor/bin/pint --format agent database/seeders/RolesSeeder.php`; (c) `git diff -- database/seeders/RolesSeeder.php`
   (working tree contra esa resolución = solo lo que cambió Pint): debe estar vacío o tocar solo líneas dentro de los dos
   trozos resueltos; si toca otras líneas, `bloqueo.md` y parar; (d) `git add database/seeders/RolesSeeder.php`.
5. Correr la **Verificación con la fusión aún abierta** (`MERGE_HEAD` presente), y **después** el Commit.
6. Si la cuenta de policies no da 6, `bloqueo.md` y parar (la Tarea 3 depende de ese número).

**Tests de aceptación**
- El caso de la Tarea 1 pasa a verde (regresión del rojo).
- Unit locales de `tests/Unit/Servicios/` (ValidadorDeFichas, EsquemaCatalogo, FichasDelRepositorio,
  CatalogoApiContrato y el «el seeder reparte…» de `PanelCatalogoEstaticoTest.php:41-50`) en verde.
- Literales: sin marcadores en el seeder (el único archivo en conflicto; el primer comando ya exige `--diff-filter=U` vacío); `php -l` del seeder sin errores; 6 policies sin `RolePolicy`
  y `PoliciesCubrenTodoTest.php` con `toHaveCount(6,`.
- Los Feature **no** son criterio de esta tarea (no se pueden correr en local): pasan al cierre del coordinador (ver Tarea final).

**Verificación** (en este orden, antes del commit)
```bash
bash $S/verificar.sh sg-catalogo-r5 2 'test -f "$(git rev-parse --git-path MERGE_HEAD)" && test -z "$(git diff --name-only --diff-filter=U)"'
bash $S/verificar.sh sg-catalogo-r5 2 '! grep -nE "^(<<<<<<<|\|\|\|\|\|\|\||=======|>>>>>>>)( |$)" database/seeders/RolesSeeder.php && php -l database/seeders/RolesSeeder.php'
bash $S/verificar.sh sg-catalogo-r5 2 'test "$(ls app/Policies/*.php | grep -v RolePolicy.php | wc -l)" -eq 6 && grep -qE "toHaveCount\(6," tests/Feature/PoliciesCubrenTodoTest.php'
bash $S/verificar.sh sg-catalogo-r5 2 "vendor/bin/pest tests/Unit/Servicios/ValidadorDeFichasTest.php tests/Unit/Servicios/EsquemaCatalogoTest.php tests/Unit/Servicios/FichasDelRepositorioTest.php tests/Unit/Servicios/CatalogoApiContratoTest.php"
bash $S/verificar.sh sg-catalogo-r5 2 "vendor/bin/pest tests/Unit/Servicios/PanelCatalogoEstaticoTest.php --filter='seeder'"
```

**Commit** (fusión): `test -z "$(git diff --name-only --diff-filter=U)" && git commit -m "Merge develop en feature/servicios-gestionados-catalogo: el seeder suma los permisos del asistente y los del catálogo"`

## Tarea 3 — el candado estático cuenta seis policies

**Pasos**
1. Rojo primero, acotado al caso: hoy busca `toHaveCount(5`.
2. `tests/Unit/Servicios/PanelCatalogoEstaticoTest.php:52-54`: renombrar a `'el candado de policies cuenta seis'` y
   cambiar la aserción a `->toMatch('/toHaveCount\(6,/')`. Por qué: con `ServicioCatalogoPolicy` las policies contadas
   son seis; el candado sigue la cuenta real de `PoliciesCubrenTodoTest.php:106`.
3. No tocar `tests/Feature/PoliciesCubrenTodoTest.php`.

**Tests de aceptación**
- «el candado de policies cuenta seis»: entrada = fuente de `PoliciesCubrenTodoTest.php`; aserción
  `toMatch('/toHaveCount\(6,/')` (no acepta `toHaveCount(60…`). **Rojo hoy** (la versión de cinco falla), verde tras el cambio.
- El resto de `PanelCatalogoEstaticoTest.php` sigue verde (regresión).

**Verificación**
```bash
bash $S/verificar.sh sg-catalogo-r5 3 --rojo "vendor/bin/pest tests/Unit/Servicios/PanelCatalogoEstaticoTest.php --filter='candado de policies'"
# tras el cambio
bash $S/verificar.sh sg-catalogo-r5 3 'vendor/bin/pest tests/Unit/Servicios/PanelCatalogoEstaticoTest.php'
```

**Commit**: `git commit --only -m "test(servicios): el candado estático cuenta las seis policies que hay con el catálogo" -- tests/Unit/Servicios/PanelCatalogoEstaticoTest.php`

## Tarea final

Acotada a los archivos de este plan (el diff contra la base arrastra 47 commits de develop que no se revisan acá):
```bash
bash $S/verificar.sh sg-catalogo-r5 final 'vendor/bin/pint --test database/seeders/RolesSeeder.php tests/Unit/Servicios/PanelCatalogoEstaticoTest.php'
bash $S/verificar.sh sg-catalogo-r5 final 'vendor/bin/pest tests/Unit'
bash $S/verificar.sh sg-catalogo-r5 final 'red-team-fuzzer database/seeders/RolesSeeder.php && red-team-fuzzer tests/Unit/Servicios/PanelCatalogoEstaticoTest.php'
bash $S/verificar.sh sg-catalogo-r5 final 'universal-pattern-detector --with-semgrep database/seeders/RolesSeeder.php'
```
(`red-team-fuzzer [ruta]` y `universal-pattern-detector [--with-semgrep] [ruta]` aceptan un archivo, según su `--help`.)
PHPStan nivel 8, los tests Feature y la suite completa los da GitHub: tras el push el coordinador corre
`bash $S/verificar.sh sg-catalogo-r5 final "bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold"` (comillas
dobles: `$S` se expande antes). Criterio: todo exit 0; `git status --short` vacío. Si uno sale distinto de 0 por
código de develop: `bloqueo.md` y parar (ver Reglas).

**Criterio de cierre del coordinador (antes de dar por aprobada la PR):** tras el push,
`bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold --sha "$(git rev-parse HEAD)"` sale 0 (incluye el job «Pint + Pest» con
0 failed y los Feature `NingunPermisoHuerfanoTest`, `SeederSinCuentasDemoTest`, `HeadlessTokensPermisoPropioTest`,
`Asistente/AmbitoTest`, `PoliciesCubrenTodoTest`) y `gh pr view 203 -R Hefesto-spa/hefesto-scaffold --json mergeable` da
`MERGEABLE`. Si falla, el arquitecto re-planifica.

Nota para el coordinador: si `revisar` falla por tamaño del diff (los 47 commits de develop), tomar como base de la
revisión el commit de fusión resultante.

## Fuera de alcance

- No se cambia la lógica del catálogo, la policy, el recurso Filament ni la API del catálogo (cerrado en r1-r4).
- No se toca `PoliciesCubrenTodoTest.php` ni `App\Asistente\Permisos`.
- No se toca el bloque de cuentas de demostración de `RolesSeeder` (`Hash::make('password')` bajo la guardia de entorno).
- No se corrige nada que venga de develop.
- Sin rebase ni force-push: la rama se actualiza con merge. Push, PR y merge los hace el coordinador. Sin release a
  `main` ni tag.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus (consultas.log 14:45, 14:47, 14:50; sellar-sgcat4.log; sellar-sgcat5.log). Las cinco objeciones de la
5.ª quedaron aplicadas arriba y ninguna era mayor:
1. Candado `toHaveCount(6` débil: ahora `toMatch('/toHaveCount\(6,/')` y `grep -qE "toHaveCount\(6,"`.
2. Grep de marcadores sobre todo lo de develop: reducido al seeder (único conflicto; `--diff-filter=U` vacío ya se exige).
3. Escáneres sobre código previo: regla de `bloqueo.md` añadida; medido 0 ALTO sobre el seeder; demo fuera de alcance.
4. Pint fuera de los trozos: comprobación con `git diff` antes del `git add` y parada si toca otras líneas.
5. Feature como criterio de la Tarea 2: movidos al criterio de cierre del coordinador (`ci-github.sh --sha` + `MERGEABLE`).

PLAN_LISTO
