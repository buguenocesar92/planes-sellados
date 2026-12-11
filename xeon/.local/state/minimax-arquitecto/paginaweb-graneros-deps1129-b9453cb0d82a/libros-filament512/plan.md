# Plan libros-filament512: el panel vuelve a guardar libros con Filament 5.12.1 — paginaweb-graneros

Worktree `/home/cesar/ai-worktrees/paginaweb-graneros-deps1129`, rama `bugfix/claude-deps-20261129` (PR #193).
**BASE = `84b935e9711b6b6507755d41f3adea75e7058a3a`** (HEAD del PR al planificar). Todos los diffs van contra ese sha
literal o contra el commit de la Tarea 1 buscado **por su asunto**; nunca `HEAD~1`, `HEAD~N` ni `origin/develop`.
**Solo local:** commit local, sin push, PR, CI ni comentarios en GitHub (los hace el arquitecto).

Reglas de este plan:
- git siempre con `-c core.fsmonitor=`. Commit con `git -c core.fsmonitor= commit -m "…" --only -- <rutas>`
  (`-m` antes de `--only --`), sin ninguna atribución a la IA.
- Todo lo pesado (pest, phpstan, MariaDB) va por `/home/cesar/bin/carga-segura <nombre> -- …`, de a uno.
  Prohibido definir, exportar o cambiar cualquier variable `CARGA_*`.
- Pest y PHPStan corren con el PHP 8.5 del CI a través de `.superpowers/minimax/libros-filament512/ci-php.sh`
  (lo escribió el arquitecto: copia del de `conflicto-182` con SLUG propio y una clave de cifrado efímera por
  invocación). El constructor **no** edita `ci-php.sh`.
- Pint con el PHP del host: `php ./vendor/bin/pint …` (la imagen php85 no trae git).
- Ningún comando de este plan nombra el archivo de entorno de Laravel ni crea uno: el `phpunit.xml` y `ci-php.sh` ya dan
  todo lo que el test necesita.
- Nada de `rm -rf` ni `mv` sobre `vendor/`; no se toca `vendor/` ni `composer.lock`.

## Diagnóstico

**Síntoma (CI, run 46343747825, job «Pint + Pest»):** 1 failed, 2437 passed.
`tests/Feature/LibrosPanelTest.php:44 > it se corrige el título sin tocar código` →
`Component has errors: "data.paginas" => ["El campo hojas publicadas debe ser una cadena de caracteres."]`.

**Reproducido en local** (2026-11-30, `ci-php.sh` con MariaDB 11 efímera, PHP 8.5.13, sobre BASE):
`./vendor/bin/pest --colors=never --filter='se corrige el título' tests/Feature/LibrosPanelTest.php` →
`⨯ it se corrige el título sin tocar código` / mismo mensaje / `Tests: 1 failed (3 assertions)`.

**Único salto de versión relevante.** `composer.lock` de `origin/develop` (676cf8a) vs BASE: `filament/forms`,
`filament/schemas`, `filament/support` `v5.12.0 → v5.12.1`; `laravel/framework` `v13.44.1` y `livewire/livewire`
`v4.4.10` no cambian. Producción (`origin/main`) está en `filament/forms v5.11.3`.

**Causa raíz (vendor, comparando el `vendor/` de 5.12.0 de `paginaweb-graneros-conflicto-182` con el de este worktree):**
1. `vendor/filament/forms/src/Components/TextInput.php:70-77` (nuevo en 5.12.1): `setUp()` agrega a **todo**
   `TextInput` la regla `string` cuando no es numérico, y `numeric`/`integer` cuando lo es:
   `$this->string(static fn (TextInput $component): bool => ! $component->isNumeric());`
   En 5.12.0 `TextInput` no tenía `setUp()` ni regla `string` (las reglas `numeric`/`integer` se agregaban dentro de
   `numeric()`/`integer()`). `string()` es `rule('string', …)` en
   `vendor/filament/forms/src/Components/Concerns/CanBeValidated.php:460-465`.
   (Lo mismo para `Textarea`: `vendor/filament/forms/src/Components/Textarea.php` agrega `$this->string()` en su
   `setUp()`; revisado abajo, no afecta a este repo.)
2. Un campo `disabled()->dehydrated(false)` **sí se valida**: `vendor/filament/schemas/src/Concerns/CanBeValidated.php:79-87`
   solo salta los componentes con `isNeitherDehydratedNorValidated()`, que en
   `vendor/filament/schemas/src/Components/Concerns/HasState.php:835-846` devuelve `! isValidatedWhenNotDehydrated()`, y
   ese valor por omisión es `true` (`HasState.php:63`). En 5.12.0 pasaba lo mismo, pero el campo no tenía reglas fuera
   de `nullable`, así que nunca fallaba.
3. Lado del repo: `app/Filament/Resources/Libros/Schemas/LibroForm.php:56-60` declara
   `TextInput::make('paginas')->label('Hojas publicadas')->disabled()->dehydrated(false)` **sin** `numeric()`/`integer()`.
   El estado viene del modelo como entero: `app/Models/Libro.php:50` (`'paginas' => 'integer'`), columna
   `unsignedSmallInteger('paginas')->default(0)` (`database/migrations/2026_08_18_001609_create_libros_table.php:36`),
   factory `paginas => 0` (`database/factories/LibroFactory.php:30`). El `0` (o `30`) entero no pasa `string`.
   `getRequiredValidationRule()` (`vendor/filament/forms/src/Components/Concerns/CanBeValidated.php:777-780`) da
   `nullable`, por eso `null` sí pasaría: el fallo es con cualquier entero, que es siempre en edición.

**Comprobación directa de las reglas** (PHP 8.5 del CI, `APP_ENV=testing`, `TextInput::make('paginas')…->getValidationRules()`
validado con `validator()`):

| Campo | Reglas | `0` | `30` | `"30"` |
|---|---|---|---|---|
| actual (`disabled()->dehydrated(false)`) | `nullable, string` | falla | falla | pasa |
| con `->integer()` | `nullable, numeric, integer` | pasa | pasa | pasa |

**Riesgo funcional (confirmado, no es solo el test):** en el navegador, Livewire conserva el entero del snapshot y el
input deshabilitado no lo reescribe, así que `EditLibro::save()` devuelve el mismo error bajo «Hojas publicadas» y
**ningún libro se puede editar** (cambiar título, descripción, subir la guía nueva, ocultarlo). Crear sí funciona (el
estado inicial es `null` y pasa `nullable`). Hoy no afecta a producción (main en 5.11.3, develop en 5.12.0): afectaría
en cuanto el PR #193 llegue a producción sin este arreglo.

**Barrido del resto del panel** (heurístico: `TextInput::make` sin `numeric()`/`integer()` en `app/Filament`, cruzado
con los casts `integer`/`decimal`/`array` de `app/Models` y los tipos de columna): `paginas` es el único con estado
entero. Los demás campos con casts enteros (`orden`, `order`, `zoom`, `alto_escritorio`, `alto_movil`, `cantidad`,
`intervalo_segundos`, `latitud`, `longitud`) ya llevan `numeric()`/`integer()`; `num_sesion`, `numero` y `valor` son
columnas `string`/`text`; los `numero` de `PaginaFijaForm.php:111,119` vienen como cadena en
`database/datos/paginas-fijas.json`; ningún `Textarea` apunta a un atributo con cast `array`. El CI (2437 en verde)
coincide. No es prueba exhaustiva: ver Riesgos en «Fuera de alcance».

## Patrones de diseño (Refactoring Guru)

**No**: el arreglo es declarar el tipo del campo con la API de Filament (`->integer()`) en una línea; no hay variación de
comportamiento ni estructura que justifique un patrón.

## Tarea 1: «Hojas publicadas» se declara entero y la edición de libros vuelve a guardar

Archivos (solo estos dos):
- `tests/Feature/LibrosPanelTest.php` — **solo se agrega** un test; no se modifica ni borra ninguna línea existente
  (el test `se corrige el título sin tocar código` queda idéntico).
- `app/Filament/Resources/Libros/Schemas/LibroForm.php` — una línea.

### Paso 1: base de datos efímera del carril

```
/home/cesar/bin/carga-segura libros-db-abajo -- bash .superpowers/minimax/libros-filament512/ci-php.sh abajo
/home/cesar/bin/carga-segura libros-db-arriba -- bash .superpowers/minimax/libros-filament512/ci-php.sh arriba
```
Salida esperada de `arriba`: `libros-filament512-db sano tras Ns` y `libros-filament512-redis sano tras Ns`.

### Paso 2: test rojo (agregar al final de `tests/Feature/LibrosPanelTest.php`, después del último `it(...)`)

```php
/**
 * Las hojas las cuenta el sitio al partir el PDF y el campo se muestra deshabilitado.
 *
 * Filament 5.12.1 valida como texto todo campo de texto que no se declare numérico,
 * aunque esté deshabilitado: con la cantidad de hojas como número, guardar la guía
 * fallaba con «hojas publicadas debe ser una cadena de caracteres».
 */
it('se edita un libro ya partido en hojas sin que el panel pida escribirlas', function () {
    $guia = Libro::factory()->create([
        'titulo' => 'Guia turistica',
        'paginas' => 30,
    ]);

    livewire(EditLibro::class, ['record' => $guia->getRouteKey()])
        ->assertFormFieldDisabled('paginas')
        ->fillForm(['titulo' => 'Guía Turística de Graneros 2026'])
        ->call('save')
        ->assertHasNoFormErrors();

    $guia->refresh();

    expect($guia->titulo)->toBe('Guía Turística de Graneros 2026')
        ->and($guia->paginas)->toBe(30);
});
```

Registrar el rojo (tiene que fallar con el mensaje `data.paginas … cadena de caracteres`):
```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh libros-filament512 1 --rojo '/home/cesar/bin/carga-segura libros-rojo -- bash .superpowers/minimax/libros-filament512/ci-php.sh ./vendor/bin/pest --colors=never --filter="se edita un libro ya partido en hojas" tests/Feature/LibrosPanelTest.php'
```
Salida esperada en `verificacion.txt`: `⨯ it se edita un libro ya partido en hojas…`, `data.paginas`, y
`### VERIFICAR fin … exit=1`. Si sale en verde, **parar**: el test no reproduce el fallo y no se sigue.

Inmediatamente después, comprobar que el rojo es **el del diagnóstico** (y no una MariaDB caída, la imagen ausente o un
error de sintaxis). Los `[.]` y `[e]` son obligatorios: `verificar.sh` escribe el comando en `verificacion.txt` antes de
correrlo, y con el texto literal el grep se encontraría a sí mismo:
```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh libros-filament512 1 'grep -q "cadena de caracter[e]s" .superpowers/minimax/libros-filament512/verificacion.txt && grep -q "data[.]paginas" .superpowers/minimax/libros-filament512/verificacion.txt'
```
Si sale ≠ 0, **parar**: el rojo no es el del diagnóstico; copiar la salida del rojo a `reporte.md` y no seguir.

### Paso 3: corrección mínima

En `app/Filament/Resources/Libros/Schemas/LibroForm.php`, dentro de `TextInput::make('paginas')` (líneas 56-60),
agregar `->integer()` justo después de `->label('Hojas publicadas')`. El bloque queda exactamente:

```php
            TextInput::make('paginas')
                ->label('Hojas publicadas')
                ->integer()
                ->disabled()
                ->dehydrated(false)
                ->helperText('Las cuenta el sitio al partir el documento.'),
```

No usar `validatedWhenNotDehydrated(false)`, `->rule()`, `->rules([])`, `formatStateUsing` ni convertir el entero a
cadena: el campo es un número y se declara como tal. No tocar ningún otro campo ni archivo.

### Paso 4: formato

`php ./vendor/bin/pint --format agent app/Filament/Resources/Libros/Schemas/LibroForm.php tests/Feature/LibrosPanelTest.php`

### Paso 5: verificaciones en verde (antes del commit, cada una con `verificar.sh … 1`)

1. El test nuevo y los cinco existentes del archivo, en verde:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh libros-filament512 1 '/home/cesar/bin/carga-segura libros-verde -- bash .superpowers/minimax/libros-filament512/ci-php.sh ./vendor/bin/pest --colors=never tests/Feature/LibrosPanelTest.php'`
   Esperado: `Tests: 6 passed`, `exit=0` (los avisos `!` de `file_get_contents` que salen en local no son fallos).
2. PHPStan nivel 8 del repo:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh libros-filament512 1 '/home/cesar/bin/carga-segura libros-stan -- bash .superpowers/minimax/libros-filament512/ci-php.sh ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
   Esperado: `[OK] No errors`, `exit=0`.
3. Solo cambiaron los dos archivos de la tarea frente a BASE:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh libros-filament512 1 'test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=no | grep -vE "^(.M|M.) (app/Filament/Resources/Libros/Schemas/LibroForm\.php|tests/Feature/LibrosPanelTest\.php)$")" && git -c core.fsmonitor= diff --quiet 84b935e9711b6b6507755d41f3adea75e7058a3a -- composer.lock vendor public'`

### Paso 6: commit

El commit ejecuta `.githooks/pre-commit` (`core.hooksPath=.githooks` está en la config común del repo): gitleaks sobre
lo staged, Pint y PHPStan del host (`--memory-limit=1G`) sobre `LibroForm.php`. Es esperado. Por eso el commit va
por `carga-segura` (que pasa `"$@"` intacto, así que el `-m` multilínea llega igual).
- **Prohibido `--no-verify`** (saltaría también gitleaks).
- Si el hook cancela el commit, **no reintentar ni cambiar código**: copiar su salida a `reporte.md` y parar.

```
/home/cesar/bin/carga-segura libros-commit -- git -c core.fsmonitor= commit -m "fix(libros): el panel vuelve a guardar libros con Filament 5.12.1

Filament 5.12.1 agrega la regla string a todo TextInput no numérico, incluso
deshabilitado y sin deshidratar. «Hojas publicadas» trae un entero del modelo y
bloqueaba el guardado de cualquier libro. Se declara entero con ->integer()." --only -- app/Filament/Resources/Libros/Schemas/LibroForm.php tests/Feature/LibrosPanelTest.php
```

### Paso 7: verificaciones tras el commit (con `verificar.sh … 1`)

4. El commit existe, tiene exactamente esos dos archivos, y el test existente no perdió ninguna línea:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh libros-filament512 1 'C="$(git -c core.fsmonitor= log -1 --format=%H -F --grep="fix(libros): el panel vuelve a guardar libros con Filament 5.12.1" 84b935e9711b6b6507755d41f3adea75e7058a3a..)"; test -n "$C" && test "$(git -c core.fsmonitor= diff --name-only "$C^" "$C" | sort | tr "\n" " ")" = "app/Filament/Resources/Libros/Schemas/LibroForm.php tests/Feature/LibrosPanelTest.php " && test "$(git -c core.fsmonitor= diff --numstat "$C^" "$C" -- tests/Feature/LibrosPanelTest.php | cut -f2)" = 0 && git -c core.fsmonitor= diff "$C^" "$C" -- app/Filament/Resources/Libros/Schemas/LibroForm.php | grep -qxF "+                ->integer()"'`
5. Pint no deja nada pendiente en los archivos del commit:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh libros-filament512 1 'php ./vendor/bin/pint --format agent app/Filament/Resources/Libros/Schemas/LibroForm.php tests/Feature/LibrosPanelTest.php && git -c core.fsmonitor= diff --quiet -- app/Filament/Resources/Libros/Schemas/LibroForm.php tests/Feature/LibrosPanelTest.php'`

Criterios de aceptación:
- El test nuevo falla sobre BASE (registrado con `--rojo`) y pasa con el arreglo.
- `se corrige el título sin tocar código` pasa sin ningún cambio en su texto.
- Un commit, dos archivos, una línea de código de aplicación (`->integer()`).

## Final

Registrar cada una con `verificar.sh libros-filament512 final`:
1. Suite completa como el job del CI (MariaDB efímera del carril):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh libros-filament512 final '/home/cesar/bin/carga-segura libros-suite -- bash .superpowers/minimax/libros-filament512/ci-php.sh ./vendor/bin/pest --colors=never'`
   Esperado: `0 failed` (en el CI eran 2437 passed + 1 failed; ahora el test arreglado pasa y suma el nuevo), `exit=0`.
   Si aparece un fallo que no sea de `LibrosPanelTest`, no tocar código fuera de la Tarea 1 (prohibido `git stash`,
   `checkout` o `reset` para compararlo): anotarlo en `reporte.md` con el nombre del test y su mensaje, como ajeno al
   carril, y lo decide el arquitecto.
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh libros-filament512 final '/home/cesar/bin/carga-segura libros-stan-final -- bash .superpowers/minimax/libros-filament512/ci-php.sh ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
3. Árbol limpio y nada fuera de la tarea frente a BASE:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh libros-filament512 final 'test -z "$(git -c core.fsmonitor= status --porcelain --untracked-files=no)" && test -z "$(git -c core.fsmonitor= diff --name-only 84b935e9711b6b6507755d41f3adea75e7058a3a -- . | grep -vxE "app/Filament/Resources/Libros/Schemas/LibroForm\.php|tests/Feature/LibrosPanelTest\.php")"'`
**Limpieza, después de la 1–3 y antes de la 4 y la 5** (los escáneres no necesitan base de datos, y así la contraseña
efímera `.db-pass` ya no está en disco cuando recorren el árbol):
`/home/cesar/bin/carga-segura libros-db-fin -- bash .superpowers/minimax/libros-filament512/ci-php.sh abajo`
y luego `test ! -e .superpowers/minimax/libros-filament512/.db-pass` (si existe, parar).

4. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh libros-filament512 final 'red-team-fuzzer .'`
5. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh libros-filament512 final 'universal-pattern-detector --with-semgrep .'`

Salida 1 de 4 o 5 = hallazgo alto: si está en los dos archivos de la tarea, se corrige; si está en código previo,
se anota en `reporte.md` sin tocarlo.

## Ronda 2: se repiten PHPStan y la suite con el entorno del CI (decisión del arquitecto, 30-nov)

La revisión 1 dejó dos verificaciones en rojo. Las dos fallaron por el entorno y no por el arreglo:
- **`libros-stan`:** la app arrancó como producción y abortó con «APP_URL tiene que ser https».
- **`libros-suite`:** dio 95 fallos de vistas y portada.

El paso «Preparar entorno» del CI (`.github/workflows/ci.yml:167-180`) copia la plantilla versionada de entorno,
genera la clave y corre `storage:link`. El `ci-php.sh` del carril no hacía nada de eso. El arquitecto lo amplió para
que el contenedor parta de esa plantilla con `--env-file` (el respaldo es `ci-php.sh.v-antes-ronda2`). La plantilla no
tiene secretos y la `APP_KEY` efímera la sobrescribe. Con el cambio, el mismo PHPStan dio `[OK] No errors` en la prueba
del arquitecto.

En esta ronda:
1. **NO** se toca el código ni el commit `fix(libros)`, y no se edita `ci-php.sh`.
2. Se levanta el entorno con `ci-php.sh abajo` seguido de `arriba`, como en el Paso 1.
3. Se corre `bash .superpowers/minimax/libros-filament512/ci-php.sh php artisan storage:link`, como el CI. Ningún
   comando nombra el archivo de entorno.
4. Se registran otra vez, con su **comando literal**, la verificación `libros-stan` de la Tarea 1 y toda la
   verificación Final, en el mismo orden: la suite, PHPStan, el árbol limpio, `abajo` con la comprobación de `.db-pass`
   y los dos escáneres.
5. Al terminar se borra el enlace `public/storage` con `rm` simple, sin `-r`. Ese enlace no está en git y no debe
   quedar.
6. Si la suite sigue con fallos, se separan los que también fallan en el CI de `84b935e` de los demás. En el CI, el
   único fallo fue `LibrosPanelTest`. Si queda alguno nuevo, va a `bloqueo.md` con la lista de fallos. No se toca
   código ni tests.

## Ronda 3: la suite completa la decide el CI del PR (decisión del arquitecto, 30-nov)

**Por qué.** En dos rondas, la suite completa no se pudo reproducir en local con el entorno del CI:
- **Ronda 1**, sin plantilla de entorno: 95 fallos de vistas.
- **Ronda 2**, con `--env-file`: 159 fallos, porque las variables del contenedor pisan las `<env>` de `phpunit.xml`
  (`RedisStore` en vez de `ArrayStore`).

En ninguna de las dos fue `LibrosPanelTest`. El CI del PR #193 sobre `84b935e` dio 2437 passed y un solo fallo, el
de `LibrosPanelTest`, que es justo el que esta tarea arregla. El entorno que manda es el del CI, y el PR solo se
fusiona con verde estricto: `gh pr checks` sale 0, todos los checks en pass o skipping y headRefOid igual al sha
empujado.

**Decisión.**
- `ci-php.sh` ya no pasa la plantilla a Pest, solo a PHPStan y artisan. Respaldo: `ci-php.sh.v-antes-ronda3`.
- La verificación Final 1, la suite completa, se reemplaza por los archivos de tests del recurso de libros y del
  panel que esta tarea toca:
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh libros-filament512 final '/home/cesar/bin/carga-segura libros-archivo -- bash .superpowers/minimax/libros-filament512/ci-php.sh ./vendor/bin/pest --colors=never tests/Feature/LibrosPanelTest.php'`
  Debe dar `0 failed` y `exit=0`.
- La suite completa queda a cargo del CI del PR, como compuerta de la fusión.

En esta ronda:
1. **NO** se toca el código, el commit `fix(libros)` ni `ci-php.sh`.
2. El arquitecto ya archivó el registro anterior como `verificacion.ronda1-2.txt` (tiene los rojos de la suite) y
   el bloqueo como `bloqueo.ronda2.md`. No se tocan.
3. Se levanta el entorno con `ci-php.sh abajo` seguido de `arriba`. Después se corre `ci-php.sh php artisan storage:link`.
4. En un `verificacion.txt` nuevo se registran, con su comando literal y **en verde**, todas las verificaciones no
   `--rojo` de la Tarea 1 y de la Final, en orden. La Final 1 se reemplaza por `libros-archivo`, como dice arriba.
   El rojo de la Tarea 1 no se repite: queda en el registro archivado.
5. Al terminar se borra el enlace `public/storage` con `rm` simple y se corre `ci-php.sh abajo`, comprobando que
   `.db-pass` ya no está.
6. Si algo sale en rojo, se escribe `bloqueo.md` con la salida, sin tocar código ni tests.

## Fuera de alcance

- Push, PR, CI, comentarios en GitHub, y re-sellar o editar este plan (lo hace el arquitecto).
- `composer.json`, `composer.lock`, `vendor/`, `public/` (assets y los enlaces `public/assets`, `public/uploads`,
  `public/docs/docs`), workflows y `ci-php.sh`.
- Cualquier otro campo o formulario del panel, aunque parezca similar (el barrido del diagnóstico no encontró otro
  afectado). Un test transversal «ningún TextInput no numérico recibe un entero» queda para otro carril.
- Cambiar el comportamiento de `dehydrated(false)` o usar `validatedWhenNotDehydrated(false)`.
- Modificar o borrar cualquier test existente.
- Crear, leer o mostrar el archivo de entorno de Laravel.
- Tocar `~/.claude`, el arnés de revisión, `verificar.sh` o variables `CARGA_*`.
- Riesgos que se anotan, no se resuelven acá: (a) el barrido de campos es heurístico (regex sobre la cadena de
  llamadas); un `TextInput` cuyo estado llegue como entero desde un JSON o un `formatStateUsing` podría fallar igual y
  la suite no lo cubre; (b) el mismo cambio de Filament agrega `string` a `Textarea`.

## Respuesta a la crítica

1. **Rojo por la razón equivocada** — Aceptada. Tras el rojo del Paso 2 se agrega una verificación que exige
   `cadena de caracter[e]s` y `data[.]paginas` en `verificacion.txt`. Las clases de caracteres evitan que el grep se
   encuentre a sí mismo, también en el texto del mensaje (que la crítica no cubría). Si falla, se para.
2. **Hook de pre-commit** — Aceptada. Verificado: `core.hooksPath=.githooks` está en
   `/home/cesar/Dev/muni/paginaweb-graneros/.git/config` y el worktree lo hereda; el PHP del host es 8.4.28.
   `carga-segura` pasa `"$@"` sin tocarlo (`~/bin/carga-segura:107,186`), así que el `-m` multilínea llega igual.
   El PHPStan que corre el hook, ejecutado con el PHP del host sobre `LibroForm.php` en BASE, dio `[OK] No errors` y rc=0 (30-nov).
   El Paso 6 va por `carga-segura`, prohíbe `--no-verify` y manda parar y anotar en `reporte.md` si el hook cancela.
3. **`.db-pass` en disco durante los escáneres** — Aceptada la corrección y rebatido el riesgo con evidencia. Los dos
   escáneres listan archivos con `git ls-files --cached --others --exclude-standard` (`red-team-fuzzer:197,203`,
   `universal-pattern-detector:1154,1164`), y `.superpowers/` está excluido por `.git/info/exclude:19` del repo común.
   `git ls-files --others --exclude-standard -- .superpowers` sale vacío, así que nunca lo leían. Igual se mueve
   `ci-php.sh abajo` entre la verificación final 3 y la 4, y se comprueba `test ! -e …/.db-pass`.
4. **La verificación 4 no detecta todos los borrados** — Aceptada. Se reemplaza el `grep -E "^-[^-]"` por
   `git diff --numstat … | cut -f2` igual a `0`.
- **Observación sobre el barrido de JSON** (`paginas_fijas.datos`, `departamentos.secciones`): fuera del alcance del
  constructor. Queda para el arquitecto, que lo consultará en producción antes de llevar #193 a main.
- **Observación sobre el cambio de UI** (`type="number"`): el campo sigue deshabilitado. La verificación en vivo queda
  para el arquitecto.

> Crítica del plan (29-nov): claude (claude-fable-5-2) con objeciones, respondidas en «Respuesta a la crítica» (critica-plan.md). Se sella con ARQ_CRITICA_PLAN=0 porque la crítica ya se hizo.

PLAN_LISTO
