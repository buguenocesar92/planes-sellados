# Plan `fix-phpstan-24`: PHPStan 2.4.0 rompe «Pint + Pest» en todos los PR (FilamentMapper.php:126)

Entidad: Hefesto. Repo: `hefesto-scaffold` (origin `Hefesto-spa/hefesto-scaffold`). Worktree:
`~/ai-worktrees/hefesto-fix-phpstan-24`, rama `fix/phpstan-24-filament-mapper`, que sale de `origin/develop` 8eb0f18b.
Lo asignó dev-8e con prioridad 1. Fuera de zona sensible. Constructor: Codex en opción B (solo edita; un script corre
los `verificar.sh` literales y commitea). Revisa Opus (otra casa). Este plan no se versiona.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (todos los `$S` del plan son esta ruta; úsala
como `"$S"`).

## Datos de cliente: no

## Crítica del plan

agy sin sesión, 4-dic: Gemini, Copilot y DeepSeek no disponibles. Crítica de Codex registrada en `critica-codex.txt`
(veredicto literal: `CRITICA: OBJECIONES`). Confirma el diagnóstico y que la reescritura conserva el comportamiento.
Objeciones incorporadas:
- el test verifica la salida real (`formatState` → `'-34.07, -70.73'`; probado en local) y no solo que haya un
  formateador;
- el verde `! git grep phpstan-ignore` era imposible por un ignore previo en `HasDeclarativeSchema.php:113`, así que
  pasa a mirar solo lo que agrega el commit;
- se instalan las dependencias de la raíz antes de usar `vendor/bin/pint`.

`^2.4` no fija 2.4.x: excluye 2.1–2.3, donde el código sin la guarda no está probado, y así lo pidió dev-8e. El final
remoto se ajusta a «2.4 o posterior». Se sella con `ARQ_CRITICA_PLAN=0` por la excepción.

## Diagnóstico

- En el job «Pint + Pest», el paso «PHPStan del paquete hefesto/php» (`.github/workflows/ci.yml:208-209`) falla en
  todos los PR desde ~09:20 del 4-dic: #141 (run de 911a9b80) y #223. El error es
  `packages/hefesto-php/src/Declarativo/Filament/FilamentMapper.php:126: Instanceof between TextColumn and TextColumn
  will always evaluate to true` (`instanceof.alwaysTrue`).
- Causa: `packages/hefesto-php` no versiona `composer.lock` (está ignorado), y su `composer.json:26` pide
  `"phpstan/phpstan": "^2.1"`. El CI (`ci.yml:198-199`) resuelve en cada corrida. El run de las 09:15 bloqueó
  phpstan 2.3.7 y pasó; el de las 09:45 bloqueó 2.4.0 y falla. Reproducido en local con 2.4.0.
- Por qué es siempre verdadero (no es código muerto): `FilamentMapper::columns()` (`FilamentMapper.php:122-124`)
  hace `$column = dataType === Boolean ? IconColumn : TextColumn`. PHPStan 2.4 correlaciona esa condición con la de la
  línea 126 (`dataType === LatLng`): si el tipo es LatLng no es Boolean, así que `$column` ya es `TextColumn`. La
  rama sí corre: es el formato `lat, lng` de las columnas LatLng. Lo redundante es solo la guarda `instanceof`. La
  guarda de `badgeColors` (`:139`) sigue siendo necesaria, porque un Boolean puede traer `badgeColors` y entonces
  `$column` es `IconColumn`.
- Hoy ningún test cubre que la columna LatLng tenga formato (`tests/Declarativo/Filament/FilamentMapperTest.php:92-105`
  solo mira rut, sku, categoria, abre_en y despacho).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es reordenar una rama para que el tipo quede explícito.

## Prohibiciones del constructor (sin excepción)

- Prohibido usar docker, podman, nerdctl, `gh`, `git push` y red. Prohibido leer el entorno, los `.env` o
  credenciales.
- Prohibido editar, mover, renombrar o copiar `verificacion.txt`: solo lo escribe `verificar.sh`.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Nada de `CARGA_MAX*`, `SKIP_PREPUSH`, `--no-verify` ni `core.hooksPath`. No tocar `.env`, `.githooks/` ni la skill.
- No se agrega `ignoreErrors`, ni `@phpstan-ignore`, ni `treatPhpDocTypesAsCertain: false`.

## Hooks omitidos

Ninguno.

## Tarea 1 — La columna LatLng sin guarda redundante y phpstan acotado a ^2.4

**Pasos**
1. Rojo (antes de editar, con phpstan 2.4.0 instalado en `packages/hefesto-php/vendor`):
   `bash "$S/verificar.sh" fix-phpstan-24 1 --rojo '~/bin/carga-segura fix-stan -- env -C packages/hefesto-php vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=1G --no-progress'`
   → exit 1, con el error de la línea 126.
2. Test de caracterización (pasa antes y después del cambio, y fija que la rama LatLng sigue viva), al final de `packages/hefesto-php/tests/Declarativo/Filament/FilamentMapperTest.php`,
   tal cual:

```php
it('la columna LatLng es de texto y formatea lat, lng', function () {
    $porNombre = [];
    foreach (FilamentMapper::columns(Manifest::fromFile(Sello::ruta('remate_cierre'))) as $col) {
        $porNombre[$col->getName()] = $col;
    }

    expect($porNombre)->toHaveKey('coordenadas')
        ->and($porNombre['coordenadas'])->toBeInstanceOf(TextColumn::class)
        ->and($porNombre['coordenadas']->formatState(['lat' => -34.07, 'lng' => -70.73]))->toBe('-34.07, -70.73');
});
```

   `remate_cierre` declara `coordenadas` como `lat_lng` con `table` (`tests/Declarativo/ManifestTest.php:51-52`). Los
   `use` necesarios ya están en el archivo. El test no se ajusta.
3. En `FilamentMapper::columns()` (`FilamentMapper.php:122-130`), reemplazar el ternario y el `if` de la línea 126 por
   esta forma, sin tocar nada más del método:

```php
            if ($field->dataType === DataType::Boolean) {
                $column = IconColumn::make($field->name)->boolean();
            } else {
                $column = TextColumn::make($field->name);
                if ($field->dataType === DataType::LatLng) {
                    $column->formatStateUsing(static fn (mixed $state): string => is_array($state)
                        ? implode(', ', [self::scalar($state['lat'] ?? null), self::scalar($state['lng'] ?? null)])
                        : self::scalar($state));
                }
            }
```

   La guarda `instanceof TextColumn` de `badgeColors` (`:139`) se queda igual.
4. En `packages/hefesto-php/composer.json:26`, cambiar `"phpstan/phpstan": "^2.1"` por `"phpstan/phpstan": "^2.4"`.
   Nada más cambia en ese archivo.
5. `~/bin/carga-segura fix-stan-raiz -- composer install --no-interaction --no-progress` (dependencias de la raíz, para Pint) y
   después `vendor/bin/pint --dirty --format agent` desde la raíz del repo.
6. Commit:
   `git -c core.fsmonitor=false commit -m "fix(declarativo): FilamentMapper sin guarda instanceof redundante que PHPStan 2.4 marca, y phpstan del paquete acotado a ^2.4" --only -- packages/hefesto-php/src/Declarativo/Filament/FilamentMapper.php packages/hefesto-php/tests/Declarativo/Filament/FilamentMapperTest.php packages/hefesto-php/composer.json`
7. Verdes, cada uno con `1` y después con `final`, en este orden:
   - `~/bin/carga-segura fix-stan -- env -C packages/hefesto-php vendor/bin/phpstan analyse -c phpstan.neon --memory-limit=1G --no-progress`
   - `~/bin/carga-segura fix-stan-pest -- env -C packages/hefesto-php vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Declarativo/Filament/FilamentMapperTest.php`
   - `~/bin/carga-segura fix-stan-pest-todo -- env -C packages/hefesto-php vendor/bin/pest --fail-on-incomplete`
   - `test "$(git diff --name-only HEAD~1 HEAD | sort | tr '\n' ' ')" = "packages/hefesto-php/composer.json packages/hefesto-php/src/Declarativo/Filament/FilamentMapper.php packages/hefesto-php/tests/Declarativo/Filament/FilamentMapperTest.php " && git diff HEAD~1 HEAD -- packages/hefesto-php/composer.json | grep -qxF '+        "phpstan/phpstan": "^2.4"'`
   - `! git diff HEAD~1 HEAD | grep -E '^\+.*(phpstan-ignore|treatPhpDocTypesAsCertain|ignoreErrors)'`
   - `vendor/bin/pint --test packages/hefesto-php/src/Declarativo/Filament/FilamentMapper.php packages/hefesto-php/tests/Declarativo/Filament/FilamentMapperTest.php`
   - `red-team-fuzzer .`
   - `universal-pattern-detector --with-semgrep .`

**Criterios de aceptación**
- Un solo commit sobre 8eb0f18b que toca exactamente los tres archivos.
- `verificacion.txt` tiene el rojo con `exit=1` y los 8 verdes con `1` y con `final`, todos con `exit=0`.

## Final remoto (lo corre el arquitecto después del push y del PR a develop)

`gh pr checks <PR>` y los mismos 9 jobs obligatorios de #141, comprobados por nombre, en `pass`. En el log de «Pint +
Pest», el paso «PHPStan del paquete hefesto/php (nivel 8)» tiene que terminar con `[OK] No errors` con phpstan 2.4 o posterior (la versión resuelta se lee en el paso de dependencias).

## Fuera de alcance

- Versionar `packages/hefesto-php/composer.lock`, que está ignorado a propósito: es un paquete de biblioteca.
- Cualquier otro cambio en `FilamentMapper` o en el CI.

PLAN_LISTO
