# Plan: cotizador-doc-permiso-headless (hefesto-cotizador, documentación del permiso de tokens Headless)

Sigue al PR #21 (fa930cb), que creó `manage_headless_api_token` y `HeadlessApiTokenPolicy`. La revisión de Opus
señaló dos riesgos que hay que documentar, sin cambiar código:
1. Hasta que alguien asigne el permiso, solo `super_admin` opera los tokens. Es lo seguro por omisión.
2. Si se le da a `administrator`, `RolesSeeder::syncPermissions` (`database/seeders/RolesSeeder.php:65`) se lo quita
   en silencio cada vez que `env:provision` vuelve a sembrar (`app/Console/Commands/ProvisionEnvironment.php:54`).

El constructor es Claude haiku. Es solo documentación y tests.

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Diagnóstico

- `README.md:230-245`: la sección «### API headless y CMS dinámico» no dice quién puede administrar tokens ni cómo
  repartir el permiso.
- `CHANGELOG.md`, bajo «## Sin publicar» → «### Seguridad»: ya tiene la viñeta de #21. Le falta la parte del rol propio.
- `tests/Feature/EstructuraDelReadmeTest.php` solo valida el árbol ASCII. Ningún test exige estas frases.

## Patrones de diseño (Refactoring Guru)

No aplica ningún patrón: es documentación y dos tests, sin código de producción que estructurar.

## Global

- No toques `app/`, `database/`, `config/`, `.github/`, `composer.*` ni `phpstan.neon`.
- **Prohibido:** docker, la suite completa, subir `CARGA_MAX*` y editar `verificacion.txt`.
- **Los planes no se versionan:** nunca hagas `git add -f` de `.superpowers/`. Commitea con
  `git commit --only -- <rutas>`, mensaje en español y sin atribución a IA.

## Tarea 1: tests (rojo primero)

Crea `tests/Feature/DocumentacionPermisoTokensHeadlessTest.php` con este contenido literal:

```php
<?php

declare(strict_types=1);

/**
 * El README dice a quién dar `manage_headless_api_token` y por qué no a `administrator`.
 * Si alguien recorta esa nota, quien despliega vuelve a darle el permiso a `administrator`
 * y lo pierde en silencio en el próximo `env:provision`.
 */
it('el README explica a quién dar manage_headless_api_token y por qué no a administrator', function (): void {
    $readme = (string) file_get_contents(base_path('README.md'));

    expect($readme)
        ->toContain('`manage_headless_api_token`')
        ->toContain('solo `super_admin`')
        ->toContain('`RolesSeeder::syncPermissions`')
        ->toContain('`env:provision`')
        ->toContain('operador_headless');
});
```

Crea `tests/Feature/RolesSeederRolPropioHeadlessTest.php` con este contenido literal. Sostiene la razón que da el README:

```php
<?php

declare(strict_types=1);

use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Spatie\Permission\Models\Role;
use Spatie\Permission\PermissionRegistrar;

/**
 * El README manda dar `manage_headless_api_token` a un rol propio y no a `administrator`,
 * porque `RolesSeeder::syncPermissions` reescribe los permisos de `administrator` en cada
 * `env:provision`. Este test fija las dos mitades de esa afirmación.
 */
uses(RefreshDatabase::class);

it('volver a sembrar quita el permiso a administrator pero lo conserva en un rol propio', function (): void {
    $this->seed(RolesSeeder::class);

    $propio = Role::firstOrCreate(['name' => 'operador_headless', 'guard_name' => 'web']);
    $propio->givePermissionTo(['access_panel_admin', 'manage_headless_api_token']);
    Role::findByName('administrator', 'web')->givePermissionTo('manage_headless_api_token');

    $this->seed(RolesSeeder::class);
    app(PermissionRegistrar::class)->forgetCachedPermissions();

    expect(Role::findByName('administrator', 'web')->fresh()?->hasPermissionTo('manage_headless_api_token'))->toBeFalse()
        ->and(Role::findByName('operador_headless', 'web')->fresh()?->hasPermissionTo('manage_headless_api_token'))->toBeTrue();
});
```

Commit: `test(docs): exige que el README documente el rol propio para manage_headless_api_token`.

Verificación de la Tarea 1. El rojo del test de README es local y no usa base de datos. Sale distinto de 0 porque el
README todavía no dice nada:
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cotizador-doc-permiso-headless 1 --rojo '~/bin/carga-segura dph-t1 -- ./vendor/bin/pest tests/Feature/DocumentacionPermisoTokensHeadlessTest.php'`
y además
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cotizador-doc-permiso-headless 1 '~/bin/carga-segura dph-t1-l -- sh -c "php -l tests/Feature/DocumentacionPermisoTokensHeadlessTest.php && php -l tests/Feature/RolesSeederRolPropioHeadlessTest.php"'`.
El test del seeder usa base de datos y lo corre el CI. Es un test de caracterización: debe pasar sin cambios de código.

## Tarea 2: README y CHANGELOG

- `README.md`: inserta este bloque literal en la sección «### API headless y CMS dinámico». Va justo después del
  párrafo que termina en «el despliegue lo compila automáticamente.» y antes del siguiente encabezado `###`,
  con una línea en blanco antes y otra después.

````markdown
#### Quién administra los tokens: `manage_headless_api_token`

Ver, emitir y revocar tokens Headless API exige un único permiso, `manage_headless_api_token`.
Lo gobierna `HeadlessApiTokenPolicy`, y `view_any_user` no basta. `RolesSeeder` crea el permiso
pero no se lo da a nadie. Hasta que alguien lo asigne, solo `super_admin` opera los tokens.
Es lo seguro por omisión: una credencial de máquina que escribe en el CMS no se reparte sola.

No se lo des al rol `administrator`. `RolesSeeder::syncPermissions` reescribe sus permisos
cada vez que corre `env:provision`, y se lo quitaría en silencio. Dalo con un rol propio.
Puedes hacerlo desde la pantalla de Roles de Shield, donde aparece como permiso
personalizado, o así:

```php
use Spatie\Permission\Models\Role;

$rol = Role::firstOrCreate(['name' => 'operador_headless', 'guard_name' => 'web']);
$rol->givePermissionTo(['access_panel_admin', 'manage_headless_api_token']);
$usuario->assignRole('operador_headless'); // se suma a los roles que ya tenga
```
````

  (Las cuatro comillas invertidas solo delimitan el bloque en este plan; no van en el README.)
- `CHANGELOG.md`: bajo «## Sin publicar» → «### Seguridad», agrega al final de esa lista esta viñeta literal:
  `- Documentación del permiso de tokens Headless: el README explica que hasta asignar \`manage_headless_api_token\` solo \`super_admin\` opera los tokens (lo seguro por omisión) y que se da con un rol propio (ejemplo \`operador_headless\`), nunca a \`administrator\`: \`RolesSeeder::syncPermissions\` se lo quita en silencio en \`env:provision\`.`
  (Sin las barras invertidas, que solo escapan las comillas invertidas en este plan.)

Commit: `docs: rol propio para manage_headless_api_token y por qué no a administrator`.

Verificación:
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cotizador-doc-permiso-headless 2 '~/bin/carga-segura dph-t2 -- ./vendor/bin/pest tests/Feature/DocumentacionPermisoTokensHeadlessTest.php tests/Feature/EstructuraDelReadmeTest.php'`
y
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cotizador-doc-permiso-headless 2 'grep -q operador_headless CHANGELOG.md'`.

## Verificación final (la registra el carril)

El carril hace push, abre el PR a `develop` y registra
`verificar.sh cotizador-doc-permiso-headless final '<scratchpad>/evidencia-pr.sh hefesto-cotizador <PR>'`,
con todo en pass o skipping y `headRefOid` = HEAD. Corre además `red-team-fuzzer .` y
`universal-pattern-detector --with-semgrep .`.

## Fuera de alcance

- Cambiar `RolesSeeder`, para que no pise permisos ajenos o asigne el permiso. Eso es una decisión de producto.
- La CLI `hefesto:api-token`.
- calify y scaffold: llevan su propio PR cuando entren #55 y #190.

PLAN_LISTO
