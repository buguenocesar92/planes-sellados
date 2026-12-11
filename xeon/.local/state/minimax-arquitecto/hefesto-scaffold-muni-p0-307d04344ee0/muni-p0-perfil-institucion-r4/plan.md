# Plan muni-p0-perfil-institucion-r4: los 9 fallos de Pest de la PR #267 (develop manda)

Repo: Hefesto-spa/hefesto-scaffold · worktree `/home/cesar/ai-worktrees/hefesto-scaffold-muni-p0`
Rama: `feature/muni-p0-perfil-institucion-r2` (PR #267 a `develop`), HEAD `33f7f090`. Base de la funcionalidad:
`8b0321ca655caa2be13d2ec341715f1e7d660e09`. `origin/develop` está en `f61ce626`, que solo agrega `80a4e080` (composer).
`git merge-tree --write-tree origin/develop HEAD` no da conflictos.

## Datos de cliente: no

## Criterio de César (10-dic)

Lo que ya está en develop manda: develop son decisiones aprobadas y la rama se adapta. En concreto: la regla del último
super_admin se queda; el texto del pie es el de develop; `zona_horaria` respeta el esquema y, si hace falta un valor,
se da por defecto y no con null; la excepción de `SinNombresDeOtraEntidadTest` sigue a la línea que cambia 582a58ae;
la base caída se atrapa como lo hace develop; el acceso del administrator sigue la policy y los permisos de develop, y
no se amplían permisos sin decisión de César.

## Diagnóstico

Medido el 10-dic sobre el log del job «Pint + Pest» de la PR #267 (run 48633982044, job 149465194715, `Tests: 9 failed,
1 risky, 8 skipped, 3963 passed`). `vendor/` local es viejo (framework v13.42, filament/schemas v5.11); la CI usa el
lock de develop (framework v13.46, filament v5.12.4). El comportamiento citado no cambia entre esas versiones.

1. **«el rol administrator (no super_admin) entra a la página y guarda»: 302 en vez de 200.** No es un permiso: es el
   segundo factor. `config/mfa.php:16` deja `enabled` en `true` por omisión, y el panel lleva `'mfa'`
   (`app/Providers/Filament/AdminPanelProvider.php:270`, `app/Http/Middleware/TwoFactorAuthentication.php`) en
   `authMiddleware`, después de `Authenticate`. Sin `auth.two_factor_verified` en la sesión redirige a `mfa.verify`.
   El caso «sin permiso no se ve ni en el menú ni por URL» da 403 porque esa cuenta no tiene `access_panel_admin`
   (`app/Models/User.php:63-70`) y `Authenticate` la corta antes del segundo factor. El permiso de la página **sí** lo
   concede develop: `database/seeders/RolesSeeder.php` (`permisosDeAdministrador()`) le da a `administrator` todos los
   permisos de páginas de Shield salvo `SOLO_SUPER_ADMIN` (`Respaldos`, `Componentes`), y `PerfilDeInstitucion` no
   está en esa lista. Los tests de develop que entran al panel marcan el segundo factor como verificado:
   `tests/Feature/MuestrarioDeComponentesTest.php:23` (`$this->withSession(['auth.two_factor_verified' => true]);`).
   **Corrección: el test (segundo factor)**, con ese mismo patrón. No se amplía ningún permiso. El guardado de ese
   caso depende además de la Tarea 2: sin perfil previo recorre el mismo camino del diagnóstico 3 (zona en null).
2. **«guardar() sin permiso responde 403…»: `ValidationException` del último super_admin.**
   `tests/Feature/PerfilDeInstitucionTest.php:56-76` crea una sola cuenta super_admin y le quita el rol (línea 69).
   `app/Support/GuardaDeRolAdministrador.php:70-89` (`antesDeQuitar`) lo prohíbe si no queda otra cuenta con el rol.
   La regla se queda. **Corrección: solo el test**: otra cuenta conserva el rol antes de quitárselo a la primera.
3. **«el administrador guarda el perfil de su isla»: `zona_horaria` NOT NULL.** La migración de la rama
   (`database/migrations/2026_12_02_000001_create_perfiles_institucion_table.php:32`) declara
   `string('zona_horaria', 64)->default('America/Santiago')`, sin `nullable`. El campo del formulario trae
   `->default('America/Santiago')` (`app/Filament/Pages/PerfilDeInstitucion.php:154-157`), pero `mount()` llama
   `$this->form->fill($perfil?->only([...]) ?? [])` (líneas 59-72). Sin perfil pasa `[]`, y Filament solo aplica los
   valores por defecto cuando el estado es `null` (`vendor/filament/schemas/src/Concerns/HasState.php:419-436`: con
   `$state !== null` hace `rawState($state)` y no hidrata los defaults). La zona queda en null y el `INSERT` falla
   (`PerfilDeInstitucion.php:187`). El esquema no se toca. Además, la barrera de negocio del modelo
   (`app/Models/PerfilInstitucion.php:113-115`, evento `saving` → `validar()`) solo mide el largo de `zona_horaria`
   (`:226`): cualquier otra escritura con `null` (seeder, importador) también termina en el NOT NULL.
   **Corrección en código:** `fill()` recibe `null` cuando no hay perfil, así se aplica el valor por defecto; el campo
   pasa a `->required()`, para que vaciarlo dé un error en el campo y no un 500; y el modelo, en `saving` antes de
   `validar()`, escribe `America/Santiago` si la zona llega vacía o nula (crítica r4 ronda 1, objeción 3, opción a).
4. **«GET / no se cae si la base no responde» y «si la base no responde, la identidad cae a la configuración…»:
   `PDOException Connection refused`.** El código de producción ya atrapa la base caída: el log del job muestra
   `QueryException … Connection: base-caida … select * from perfiles_institucion` reportada (nivel ERROR, con
   `request_id`) desde `IdentidadVisible::perfil()` (`app/Support/Sitio/IdentidadVisible.php:95-100`), y el
   segundo caso llama a `IdentidadVisible::datos()` directo y falla igual. La excepción que tumba el test es otra: el
   `PDOException` crudo de `Connector.php:65`, sin `QueryException` alrededor, sale del **cierre** de `RefreshDatabase`.
   `vendor/laravel/framework/src/Illuminate/Foundation/Testing/RefreshDatabase.php:183-197` deshace la transacción en
   `beforeApplicationDestroyed` sobre `connectionsToTransact()`, que es `[config('database.default')]` evaluado al
   cerrar (`:206-211`). Los dos tests dejan `database.default` en `base-caida` (`PieDelSitioTest.php:49-55` y
   `:94-100`), así que el cierre intenta conectarse a la base caída. Develop no tiene un patrón de código que copiar
   para esto; su patrón de test con base caída (`tests/Feature/SondasDeOrquestacionTest.php:35-39`) no usa
   `RefreshDatabase`. **Corrección: solo los dos tests**: guardan la conexión original y la restauran en un `finally`,
   igual que el mismo archivo ya restaura el entorno con `detectEnvironment` (`PieDelSitioTest.php:64-68`). El panel
   no está en juego: la Tarea 5 de r3 ya lo cubre.
5. **«el pie lleva la atribución…» (rama) y PortadaTest «tiene skip link, landmarks…» y «el pie muestra solo los
   datos de contacto…» (develop): el pie sale mutilado.** El HTML trae «Hecho con Hefesto» pero no `<footer` ni el
   aviso de datos. Causa: el comentario Blade de `resources/views/components/sitio/pie.blade.php:6` contiene la
   palabra `@php`. `BladeCompiler::compileString` guarda los bloques `@php … @endphp` (`storeUncompiledBlocks`,
   `vendor/laravel/framework/src/Illuminate/View/Compilers/BladeCompiler.php:293`, `:400-437`) **antes** de quitar los
   comentarios (`:298-300`). El `@php` del comentario abre un bloque que termina en el `@endphp` real de la línea 11,
   y se traga el `--}}` de la línea 8. El `{{--` de la línea 1 queda abierto hasta el `--}}` del comentario de la
   atribución (línea 34), y se borra todo lo que hay entre medio: `<footer>`, la identidad y el aviso. Queda solo
   «Hecho con Hefesto» y `</footer>`. `cabecera.blade.php` y `seo.blade.php` no tienen el problema (el `@php` de
   `seo.blade.php:15` está dentro de un bloque PHP, no de un comentario). Además, el aviso de la rama
   (`pie.blade.php:29`, Ley 19.628 y vigencia 2027) reemplazaba el de develop
   (`git show origin/develop:resources/views/components/sitio/pie.blade.php`, línea 25). **Corrección en código:**
   el comentario deja de escribir la directiva y el aviso vuelve a ser el de develop, literal. «Hecho con Hefesto» se
   queda: es una decisión de César del 1-dic (`docs/superpowers/specs/2026-12-01-muni-producto-paso0-aislamiento-design.md:116`)
   y develop no tiene nada en su lugar. El test de la rama (`PieDelSitioTest.php:111-118`) pasa a exigir el aviso de
   develop, `<footer` y la atribución. PortadaTest de develop no se toca.
6. **SinNombresDeOtraEntidadTest «cada excepción apunta a una línea que existe…».** La excepción
   `docs/superpowers/specs/2026-11-26-cierres-aceleracion-design.md:25` (`tests/Generador/SinNombresDeOtraEntidadTest.php:47`)
   guarda el hash de la línea vieja, que nombraba al cliente real. 582a58ae (cherry-pick `b3021818`) la cambió a «es
   un repo de otra municipalidad». El test exige además que la línea «todavía la necesita»
   (`SinNombresDeOtraEntidadTest.php:126-127`): actualizar el hash no basta, porque la línea nueva ya no contiene la
   palabra. **Corrección: borrar esa excepción** (la línea 47). Quedan 12.
7. El «1 risky» del job (`it el código no aparece en los registros del sistema`) es ajeno a la rama.
8. **Sin carga local** (orden de César del 2-dic, la misma de r2/r3): en local solo `git`, `php -l`, `python3`, los
   escáneres y `ci-github.sh`. Pest, Pint y PHPStan corren en GitHub. Docker prohibido.

## Estado heredado

r2/r3 dejaron commiteadas las Tareas 1 a 5 (`2e8ca42b` … `33f7f090`, ver `../muni-p0-perfil-institucion-r3/plan.md`).
El rojo y el verde de la Tarea 5 están en `../muni-p0-perfil-institucion-r3/rojo-github-t5.md`. r4 no rehace nada de
eso: solo agrega dos commits. La revisión de r4 cubre la funcionalidad completa: el arquitecto fija `base.txt` en
`8b0321ca655caa2be13d2ec341715f1e7d660e09` después de sellar (r3 nunca llegó a `revisar`).

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No**: son correcciones puntuales de tests y dos de código.

## Reglas para el constructor

- `export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todo desde la raíz del worktree
  (`env -C /home/cesar/ai-worktrees/hefesto-scaffold-muni-p0 …` o `git -C`). Sin `cd`.
- ESTATICO = `python3 /home/cesar/ai-worktrees/hefesto-scaffold-muni-p0/.superpowers/minimax/muni-p0-perfil-institucion-r4/estatico-r4.py`.
  Ya existe (lo escribió el arquitecto) y **no se edita**. Su contenido está al final de este plan.
- Cada verificación con `bash $S/verificar.sh muni-p0-perfil-institucion-r4 <N|final> [--rojo] '<cmd>'`. Nunca edites
  `verificacion.txt`.
- Prohibido: `docker`, `pest`, `phpstan`, `pint`, `composer install/update`, `npm`, `tools/dev/test-aislado.sh`,
  `git reset --hard`, `git rebase`, cualquier push (lo hace el coordinador), `--no-verify`, `*_OMITIR`,
  `SKIP_PREPUSH`, borrar ramas, editar este plan, tocar archivos que la tarea no nombra.
- Commits con `git commit --only -- <rutas> -m "<mensaje literal>"`, sin atribución a IA. El hook pre-commit pasa Pint:
  si reformatea y el verde de después del commit falla, **para** y escribe `bloqueo.md` con `git show HEAD`.
- Si un texto «antes» de este plan no está en el archivo tal cual, **para** y escribe `bloqueo.md`. No improvises.

## Tarea 1 — Los tests siguen a develop (commit A, solo tests)

Archivos: `tests/Feature/PerfilDeInstitucionTest.php`, `tests/Feature/PerfilInstitucionTest.php`,
`tests/Feature/Sitio/PieDelSitioTest.php`, `tests/Generador/SinNombresDeOtraEntidadTest.php`. Nada más.

**Rojo estático** (antes de tocar nada):
`bash $S/verificar.sh muni-p0-perfil-institucion-r4 1 --rojo 'python3 /home/cesar/ai-worktrees/hefesto-scaffold-muni-p0/.superpowers/minimax/muni-p0-perfil-institucion-r4/estatico-r4.py tests'`
(hoy falla en `t1`).

**Pasos**

1. `tests/Feature/PerfilDeInstitucionTest.php`, caso «el rol administrator (no super_admin) entra a la página y
   guarda»: justo después de su línea `    $this->actingAs($admin);` (la línea 32; es la única de ese caso) agrega:
   ```php
       // El segundo factor está activo por omisión (config/mfa.php) y sin él el
       // panel redirige a mfa.verify. Acá se prueba el permiso de la página, no la
       // MFA: mismo patrón que MuestrarioDeComponentesTest.
       $this->withSession(['auth.two_factor_verified' => true]);
   ```
2. Mismo archivo, caso «guardar() sin permiso responde 403 y no escribe, aunque el componente ya esté montado»:
   justo después de su línea `    $admin->assignRole(Role::findOrCreate('super_admin', 'web'));` (la línea 58; las
   líneas 80 y 98 son iguales pero de otros casos: no las toques) agrega:
   ```php
       // Otra cuenta conserva el rol: develop no deja el panel sin ningún
       // super_admin (GuardaDeRolAdministrador::antesDeQuitar) y este caso no
       // prueba esa regla, sino el 403 de guardar().
       User::factory()->create()->assignRole('super_admin');
   ```
3. Mismo archivo, caso «el administrador guarda el perfil de su isla» (líneas 78-94):
   - la línea `    livewire(PerfilDeInstitucion::class)` de ese caso (línea 83) pasa a ser estas dos:
     ```php
         livewire(PerfilDeInstitucion::class)
             ->assertSet('data.zona_horaria', 'America/Santiago')
     ```
   - la línea `        ->and(PerfilInstitucion::actual()?->tenant_id)->toBe('isla-a');` (línea 93) pasa a ser:
     ```php
             ->and(PerfilInstitucion::actual()?->tenant_id)->toBe('isla-a')
             ->and(PerfilInstitucion::actual()?->zona_horaria)->toBe('America/Santiago');
     ```
4. Mismo archivo, al final (después del último `});`, con una línea en blanco antes):
   ```php
   it('vaciar la zona horaria deja el error en el campo y no guarda', function () {
       $admin = User::factory()->create();
       $admin->assignRole(Role::findOrCreate('super_admin', 'web'));
       $this->actingAs($admin);

       livewire(PerfilDeInstitucion::class)
           ->set('data.nombre_oficial', 'Municipalidad de Valle Claro')
           ->set('data.nombre_corto', 'Valle Claro')
           ->set('data.tipo_organizacion', 'gobierno')
           ->set('data.pais_alojamiento', 'CL')
           ->set('data.color_primario', '#1A4D8F')
           ->set('data.zona_horaria', '')
           ->call('guardar')
           ->assertHasErrors(['data.zona_horaria']);

       expect(PerfilInstitucion::query()->count())->toBe(0);
   });
   ```
5. `tests/Feature/Sitio/PieDelSitioTest.php`, caso «GET / no se cae si la base no responde: usa la configuración»
   (líneas 46-58). Reemplaza su cuerpo completo por:
   ```php
   it('GET / no se cae si la base no responde: usa la configuración', function () {
       config(['sitio.entidad.nombre' => 'Organización de Ejemplo']);
       Cache::flush();
       $conexion = config('database.default');
       config([
           'database.connections.base-caida' => [
               'driver' => 'mysql', 'host' => '127.0.0.1', 'port' => 1, 'database' => 'nada',
               'username' => 'nadie', 'password' => '', 'options' => [PDO::ATTR_TIMEOUT => 1],
           ],
           'database.default' => 'base-caida',
       ]);

       try {
           $this->get('/')->assertOk()->assertSee('Organización de Ejemplo');
       } finally {
           // RefreshDatabase deshace su transacción al cerrar el test sobre la
           // conexión por omisión: si sigue siendo la base caída, el que se cae
           // es el cierre del test y no la portada.
           config(['database.default' => $conexion]);
       }
   });
   ```
6. Mismo archivo, caso «si la base no responde, la identidad cae a la configuración sin romper» (líneas 91-103).
   Reemplázalo por:
   ```php
   it('si la base no responde, la identidad cae a la configuración sin romper', function () {
       config(['sitio.entidad.nombre' => 'Organización de Ejemplo']);
       Cache::flush();
       $conexion = config('database.default');
       config([
           'database.connections.base-caida' => [
               'driver' => 'mysql', 'host' => '127.0.0.1', 'port' => 1, 'database' => 'nada',
               'username' => 'nadie', 'password' => '', 'options' => [PDO::ATTR_TIMEOUT => 1],
           ],
           'database.default' => 'base-caida',
       ]);

       try {
           expect(IdentidadVisible::datos()['nombre'])->toBe('Organización de Ejemplo');
       } finally {
           config(['database.default' => $conexion]);
       }
   });
   ```
7. Mismo archivo, caso «el pie lleva la atribución discreta y cita la ley vigente sin afirmar que la 21.719 ya rige»
   (líneas 111-118). Reemplázalo por:
   ```php
   it('el pie se ve completo: aviso de datos de develop y atribución discreta', function () {
       $html = $this->get('/')->assertOk()->getContent();

       expect($html)->toContain('<footer')
           ->toContain('Los datos personales que se entregan en este sistema se tratan según la Ley 21.719, solo para el trámite que los pide.')
           ->toContain('Hecho con Hefesto');
   });
   ```
8. `tests/Generador/SinNombresDeOtraEntidadTest.php`: borra la línea 47, la que empieza con
   `        'docs/superpowers/specs/2026-11-26-cierres-aceleracion-design.md:25' => [`. Nada más.
9. `tests/Feature/PerfilInstitucionTest.php`, al final (después del último `})->throws(QueryException::class);`, con
   una línea en blanco antes):
   ```php
   it('sin zona horaria, el perfil guarda la de omisión y no un null', function () {
       config(['institucion.tenant_id' => 'isla-a']);
       $perfil = PerfilInstitucion::factory()->create(['zona_horaria' => null]);

       expect($perfil->fresh()->zona_horaria)->toBe('America/Santiago');
   });
   ```

**Verde** (antes del commit):
```
bash $S/verificar.sh muni-p0-perfil-institucion-r4 1 'set -e; php -l tests/Feature/PerfilDeInstitucionTest.php; php -l tests/Feature/PerfilInstitucionTest.php; php -l tests/Feature/Sitio/PieDelSitioTest.php; php -l tests/Generador/SinNombresDeOtraEntidadTest.php; python3 /home/cesar/ai-worktrees/hefesto-scaffold-muni-p0/.superpowers/minimax/muni-p0-perfil-institucion-r4/estatico-r4.py tests; test "$(git diff --name-only HEAD | sort | tr "\n" " ")" = "tests/Feature/PerfilDeInstitucionTest.php tests/Feature/PerfilInstitucionTest.php tests/Feature/Sitio/PieDelSitioTest.php tests/Generador/SinNombresDeOtraEntidadTest.php "'
```
Salida esperada: `exit=0`.

**Commit A:**
`git commit --only -- tests/Feature/PerfilDeInstitucionTest.php tests/Feature/PerfilInstitucionTest.php tests/Feature/Sitio/PieDelSitioTest.php tests/Generador/SinNombresDeOtraEntidadTest.php -m "test: los casos del perfil siguen a develop (MFA, último super_admin, cierre de RefreshDatabase, aviso del pie) y exigen la zona horaria por defecto"`

**Verde después del commit:**
```
bash $S/verificar.sh muni-p0-perfil-institucion-r4 1 'set -e; python3 /home/cesar/ai-worktrees/hefesto-scaffold-muni-p0/.superpowers/minimax/muni-p0-perfil-institucion-r4/estatico-r4.py tests; test -z "$(git status --porcelain -- tests)"; test "$(git show --name-only --format= HEAD | sort | tr "\n" " ")" = "tests/Feature/PerfilDeInstitucionTest.php tests/Feature/PerfilInstitucionTest.php tests/Feature/Sitio/PieDelSitioTest.php tests/Generador/SinNombresDeOtraEntidadTest.php "'
```

**Tests de aceptación** (Pest, en GitHub). Se cumplen todos con A+B; con A solo se aplica el criterio de la Tarea 3
punto 1. Solo con B quedan en verde: el del administrator, los dos de zona horaria del formulario y el del modelo.
- El administrator con el segundo factor verificado recibe 200 en la página del perfil y guarda (`assertOk`), con los
  permisos que da `RolesSeeder` de develop, sin permisos nuevos (en verde solo con el commit B).
- `guardar()` de una cuenta que perdió super_admin responde 403 y no escribe; la regla del último super_admin sigue
  activa (otra cuenta conserva el rol).
- Con la base caída, `GET /` responde 200 con el nombre de la configuración y `IdentidadVisible::datos()` cae a la
  configuración; el cierre del test ya no se conecta a la base caída.
- El pie trae `<footer`, el aviso de develop literal y «Hecho con Hefesto».
- La lista de excepciones de `SinNombresDeOtraEntidadTest` queda en 12 y todas pasan «todavía la necesita».
- Formulario nuevo: `data.zona_horaria` es `America/Santiago` al montar y queda guardada; vaciarla da error en el campo.
- Modelo: crear un perfil con `zona_horaria = null` guarda `America/Santiago`.

## Tarea 2 — El pie de develop sin mutilar y la zona horaria por defecto (commit B, código)

Archivos: `resources/views/components/sitio/pie.blade.php`, `app/Filament/Pages/PerfilDeInstitucion.php` y
`app/Models/PerfilInstitucion.php`. Nada más.

**Rojo estático** (antes de tocar el código; HEAD es el commit A):
`bash $S/verificar.sh muni-p0-perfil-institucion-r4 2 --rojo 'python3 /home/cesar/ai-worktrees/hefesto-scaffold-muni-p0/.superpowers/minimax/muni-p0-perfil-institucion-r4/estatico-r4.py codigo'`
(hoy falla en `c1`).

**Pasos**

1. `resources/views/components/sitio/pie.blade.php`, líneas 6-7. Antes:
   ```
       FQCN y no `use`: un `use` dentro de un bloque @php compila dentro de la
       vista y PHP lo rechaza si no está al principio del archivo compilado.
   ```
   Después:
   ```
       FQCN y no `use`: un `use` dentro del bloque PHP de abajo compila dentro de
       la vista y PHP lo rechaza si no está al principio del archivo compilado.
       Este comentario no escribe la directiva con su arroba: Blade guarda esos
       bloques antes de quitar los comentarios, y la palabra abría uno acá mismo
       que se tragaba el pie entero.
   ```
2. Mismo archivo, línea 29. Antes (12 espacios de sangría):
   `            <p>Los datos personales que se entregan en este sistema se tratan según la Ley 19.628, solo para el trámite que los pide. El sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.</p>`
   Después (la línea de develop, literal):
   `            <p>Los datos personales que se entregan en este sistema se tratan según la Ley 21.719, solo para el trámite que los pide.</p>`
3. `app/Filament/Pages/PerfilDeInstitucion.php`, `mount()` (líneas 57-72). Antes:
   ```php
           $perfil = PerfilInstitucion::actual();

           $this->form->fill($perfil?->only([
   ```
   Después:
   ```php
           $perfil = PerfilInstitucion::actual();

           // Sin perfil va null y no []: solo con null Filament aplica los valores
           // por defecto del formulario (la zona horaria, que la tabla exige).
           $this->form->fill($perfil?->only([
   ```
   y la línea `        ]) ?? []);` (línea 72) pasa a ser `        ]));`.
4. Mismo archivo, campo de zona horaria (líneas 154-157). Antes:
   ```php
                           TextInput::make('zona_horaria')
                               ->label('Zona horaria')
                               ->maxLength(64)
   ```
   Después:
   ```php
                           TextInput::make('zona_horaria')
                               ->label('Zona horaria')
                               ->required()
                               ->maxLength(64)
   ```

5. `app/Models/PerfilInstitucion.php`, evento `saving` (líneas 113-115). Antes:
   ```php
           static::saving(function (self $perfil): void {
               $perfil->validar();
           });
   ```
   Después:
   ```php
           static::saving(function (self $perfil): void {
               // La tabla exige la zona horaria y tiene valor por omisión: si llega
               // vacía o nula (un seeder, un importador), se guarda la de omisión.
               if ($perfil->textoDe('zona_horaria') === '') {
                   $perfil->setAttribute('zona_horaria', 'America/Santiago');
               }

               $perfil->validar();
           });
   ```

**Verde** (antes del commit):
```
bash $S/verificar.sh muni-p0-perfil-institucion-r4 2 'set -e; php -l app/Filament/Pages/PerfilDeInstitucion.php; php -l app/Models/PerfilInstitucion.php; python3 /home/cesar/ai-worktrees/hefesto-scaffold-muni-p0/.superpowers/minimax/muni-p0-perfil-institucion-r4/estatico-r4.py codigo; python3 /home/cesar/ai-worktrees/hefesto-scaffold-muni-p0/.superpowers/minimax/muni-p0-perfil-institucion-r4/estatico-r4.py tests; test "$(git diff --name-only HEAD | sort | tr "\n" " ")" = "app/Filament/Pages/PerfilDeInstitucion.php app/Models/PerfilInstitucion.php resources/views/components/sitio/pie.blade.php "; test "$(git diff --numstat HEAD -- app/Filament/Pages/PerfilDeInstitucion.php | cut -f1,2)" = "$(printf "4\t1")"; test "$(git diff --numstat HEAD -- app/Models/PerfilInstitucion.php | cut -f1,2)" = "$(printf "6\t0")"; test "$(git diff --numstat HEAD -- resources/views/components/sitio/pie.blade.php | cut -f1,2)" = "$(printf "6\t3")"'
```
Salida esperada: `exit=0`.

**Commit B:**
`git commit --only -- app/Filament/Pages/PerfilDeInstitucion.php app/Models/PerfilInstitucion.php resources/views/components/sitio/pie.blade.php -m "pie y perfil: el comentario del pie ya no abre un bloque PHP que se tragaba el pie; vuelve el aviso de develop, que además corrige la vigencia de la Ley 21.719; y la zona horaria toma su valor por defecto en el formulario y en el modelo"`

**Verde después del commit:**
```
bash $S/verificar.sh muni-p0-perfil-institucion-r4 2 'set -e; python3 /home/cesar/ai-worktrees/hefesto-scaffold-muni-p0/.superpowers/minimax/muni-p0-perfil-institucion-r4/estatico-r4.py codigo; test -z "$(git status --porcelain -- app resources tests)"; test "$(git show --name-only --format= HEAD | sort | tr "\n" " ")" = "app/Filament/Pages/PerfilDeInstitucion.php app/Models/PerfilInstitucion.php resources/views/components/sitio/pie.blade.php "'
```

**Tests de aceptación**: los de la Tarea 1 en verde en GitHub, más PortadaTest de develop sin cambios
(«tiene skip link, landmarks…» y «el pie muestra solo los datos de contacto configurados»).

## Tarea 3 — Rojo y verde en GitHub (la hace el coordinador, no el constructor)

1. **Rojo del commit A** (no pasa por `verificar.sh`: un rojo con `--sha <A>` no se repetiría nunca en verde y la
   compuerta lo vería como último estado; crítica r4 ronda 1, objeción 1). El coordinador empuja solo A a la rama de
   la PR (`git -C <worktree> push origin <sha A>:refs/heads/feature/muni-p0-perfil-institucion-r2`, avance rápido) y
   espera que termine el CI de la PR antes de empujar B. Lo documenta en `rojo-github.md` en este directorio, como
   r3 con `rojo-github-t5.md`: URL de la ejecución, id del job «Pint + Pest», la línea `Tests:` literal y los nombres
   de los casos fallidos copiados del log. Criterio:
   - (a) fallan estos siete: PerfilDeInstitucionTest «el rol administrator (no super_admin) entra a la página y
     guarda», cuyo fallo en el log tiene que ser el NOT NULL de `zona_horaria` (`QueryException` / `Integrity
     constraint violation … zona_horaria`) y **no** un 302 ni un 403, así se comprueba que el arreglo de la MFA
     funcionó; PerfilDeInstitucionTest «el administrador guarda el perfil de su isla» y «vaciar la zona
     horaria deja el error en el campo y no guarda»; PerfilInstitucionTest «sin zona horaria, el perfil guarda la de
     omisión y no un null»; PieDelSitioTest «el pie se ve completo: aviso de datos de develop y atribución discreta»;
     PortadaTest «tiene skip link, landmarks y navegación con nombre» y «el pie muestra solo los datos de contacto
     configurados»;
   - (b) pasan los tres corregidos solo con tests (último super_admin y los dos de base caída) y
     SinNombresDeOtraEntidadTest «cada excepción apunta a una línea que existe…»;
   - (c) cualquier otro fallo tiene que ser uno de los intermitentes conocidos y ajenos a la rama
     (`HeadlessRebuildOutboxSkipLockedTest`, `ComandoNewTest`, `UsarPaqueteCompartidoOrdenaImportsTest`,
     `ObsidianSyncRestosTest`) y se anota en `rojo-github.md`.
   Si no se cumple (a), (b) o (c), el diagnóstico estaba mal: se anota en `bloqueo.md` y no se empuja B.
2. **Verde de B.** Empuja HEAD y registra
   `bash $S/verificar.sh muni-p0-perfil-institucion-r4 final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'`.

## Tarea final

Cada comando por separado con `bash $S/verificar.sh muni-p0-perfil-institucion-r4 final '<cmd>'`:
1. `set -e; for f in $(git diff --name-only --diff-filter=AM 8b0321ca655caa2be13d2ec341715f1e7d660e09 HEAD | grep "\.php$"); do php -l "$f"; done`
2. `gitleaks git . --no-banner --redact --config .gitleaks.toml --log-opts=HEAD` (sin `gitleaks dir`: barre el
   `vendor/` ignorado; ver `../muni-p0-perfil-institucion-r3/compuerta-apagada-20261210.md`).
3. `red-team-fuzzer .`
4. `red-team-fuzzer --base 8b0321ca655caa2be13d2ec341715f1e7d660e09 .`
5. `universal-pattern-detector --with-semgrep .`
6. `set -e; for f in $(git diff --name-only --diff-filter=AM 8b0321ca655caa2be13d2ec341715f1e7d660e09 HEAD); do universal-pattern-detector --with-semgrep "$f"; done`
En 3 a 6, salida 1 es un hallazgo alto y se corrige antes de entregar. El 7 es la Tarea 3 punto 2 (CI de GitHub).

## Fuera de alcance

- Ampliar permisos: ninguno. El administrator ya tiene `View:PerfilDeInstitucion` por `RolesSeeder` de develop.
  **Pregunta para César** (no bloquea): ¿el perfil de la institución debe ser editable por `administrator` o solo por
  `super_admin`? Hoy develop lo concede a `administrator` por la regla general de páginas de Shield; si debe ser solo
  de super_admin, se agrega a `RolesSeeder::SOLO_SUPER_ADMIN` en otro plan.
- Cambiar la regla del último super_admin, la MFA o el esquema de `perfiles_institucion`.
- El texto legal del aviso: queda el de develop por decisión de César. Si la redacción debe cambiar (la rama decía
  Ley 19.628 y 21.719 «preparado»), se decide aparte y entra por develop.
- Todo lo que r3 dejó fuera de alcance sigue igual (rama `rojo/muni-p0-perfil-institucion-r2-t5`, secretos de
  Telegram, `COMUN_TENANT_ID` frente a `INSTITUCION_TENANT_ID`, CODEOWNERS de workflows, regla 1 del barrido en main).
- Zona sensible (migración, `.github/workflows`, `.env.example`, páginas con permisos): la PR #267 queda **sin merge**,
  con la CI en verde.

## Crítica r4 ronda 1 (Opus, 10-dic): 3 objeciones, incorporadas

(1) el rojo de GitHub de A va a `rojo-github.md` y no a `verificar.sh`; (2) criterio del rojo con los seis casos que
deben fallar, los cinco que deben pasar y la lista de intermitentes conocidos; (3) opción a: el modelo pone
`America/Santiago` en `saving` si la zona llega vacía o nula, con su caso Pest en `PerfilInstitucionTest`. La nota
legal (la Ley 21.719 rige desde el 1-dic-2026, así que el aviso de la rama era incorrecto) va en el mensaje del
commit B.

## Crítica r4 ronda 2 (Opus, 10-dic): 2 objeciones, incorporadas

(1) el caso del administrator, con A solo, pasa del 302 al NOT NULL de la zona: va a la lista (a) del rojo con ese
fallo exacto, y (b) queda en tres casos; diagnóstico 1 aclarado. (2) los tests de aceptación de la Tarea 1 se cumplen
con A+B; los que solo quedan en verde con B están dichos.

## Contenido de estatico-r4.py (ya creado, no se edita)

```python
"""Comprobación estática de muni-p0-perfil-institucion-r4. Uso: python3 estatico-r4.py tests|codigo

Se corre desde la raíz del worktree. No se edita después de su primer uso.
"""
import re
import sys

modo = sys.argv[1] if len(sys.argv) > 1 else ''
assert modo in ('tests', 'codigo'), 'uso: estatico-r4.py tests|codigo'


def leer(ruta):
    return open(ruta, encoding='utf-8').read()


AVISO_DEVELOP = 'Los datos personales que se entregan en este sistema se tratan según la Ley 21.719, solo para el trámite que los pide.'

if modo == 'tests':
    pdi = leer('tests/Feature/PerfilDeInstitucionTest.php')
    pie = leer('tests/Feature/Sitio/PieDelSitioTest.php')
    sin = leer('tests/Generador/SinNombresDeOtraEntidadTest.php')
    modelo = leer('tests/Feature/PerfilInstitucionTest.php')
    assert pdi.count("$this->withSession(['auth.two_factor_verified' => true]);") == 1, 't1'
    assert pdi.count("User::factory()->create()->assignRole('super_admin');") == 1, 't2'
    assert pdi.count("->assertSet('data.zona_horaria', 'America/Santiago')") == 1, 't3'
    assert pdi.count("->and(PerfilInstitucion::actual()?->zona_horaria)->toBe('America/Santiago');") == 1, 't4'
    assert pdi.count("it('vaciar la zona horaria deja el error en el campo y no guarda'") == 1, 't5'
    assert pdi.count("->assertHasErrors(['data.zona_horaria'])") == 1, 't6'
    assert pie.count("$conexion = config('database.default');") == 2, 't7'
    assert pie.count("config(['database.default' => $conexion]);") == 2, 't8'
    assert pie.count(AVISO_DEVELOP) == 1 and 'Ley 19.628' not in pie, 't9'
    assert pie.count("->toContain('<footer')") == 1, 't10'
    assert 'cierres-aceleracion-design.md:25' not in sin, 't11'
    assert len(re.findall(r"^        '[^']+:\d+' => \['[0-9a-f]{64}', \$\w+\],$", sin, re.M)) == 12, 't12'
    assert modelo.count("it('sin zona horaria, el perfil guarda la de omisión y no un null'") == 1, 't13'
    assert modelo.count("PerfilInstitucion::factory()->create(['zona_horaria' => null]);") == 1, 't14'
    print('estatico-r4 tests: 14 aserciones OK')
else:
    vista = leer('resources/views/components/sitio/pie.blade.php')
    pagina = leer('app/Filament/Pages/PerfilDeInstitucion.php')
    modelo = leer('app/Models/PerfilInstitucion.php')
    comentarios = re.findall(r'\{\{--.*?--\}\}', vista, re.S)
    assert comentarios and all('@php' not in c for c in comentarios), 'c1'
    assert vista.count(AVISO_DEVELOP) == 1 and 'Ley 19.628' not in vista, 'c2'
    assert vista.count('Hecho con Hefesto') == 1 and vista.count('<footer') == 1, 'c3'
    assert '?? []);' not in pagina, 'c4'
    assert re.search(r"'zona_horaria',\n        \]\)\);\n", pagina), 'c5'
    assert re.search(r"TextInput::make\('zona_horaria'\)\s*->label\('Zona horaria'\)\s*->required\(\)", pagina), 'c6'
    assert re.search(r"static::saving\(function \(self \$perfil\): void \{\n(?:            //[^\n]*\n)+            if \(\$perfil->textoDe\('zona_horaria'\) === ''\) \{\n                \$perfil->setAttribute\('zona_horaria', 'America/Santiago'\);\n            \}\n\n            \$perfil->validar\(\);\n        \}\);", modelo), 'c7'
    print('estatico-r4 codigo: 7 aserciones OK')
```

PLAN_LISTO
