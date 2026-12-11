# Plan: alinear la tabla de versiones del CLAUDE.md con composer.lock — control-acceso-graneros

Rama `bugfix/claude-deps-20261128` (PR #183 a develop), worktree
`/home/cesar/ai-worktrees/control-acceso-graneros-deps`, HEAD `a9f7bbb`.
**Solo local: commits locales, sin push**, sin PR ni CI (los publica el arquitecto).

`verificar.sh` es `/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh`. Todo comando pesado
(Pest, escáneres) va envuelto en `~/bin/carga-segura <nombre> -- <comando>`.

## Diagnóstico

El CI del PR #183 cae en `tests/Feature/DocumentacionNoMienteTest.php:49-71`, test «la tabla de versiones del
CLAUDE.md coincide con composer.lock». El test lee de `CLAUDE.md` cada fila con la forma
``| paquete | `vX.Y.Z` |`` y exige que la versión sea idéntica a la de `composer.lock` (sin la `v`).

Reproducido en local sobre `a9f7bbb` con php85, sin base de datos (el archivo no usa `RefreshDatabase`), salida 1:

```
  ⨯ it la tabla de versiones del CLAUDE.md coincide con composer.lock
   FAILED  Tests\Feature\DocumentacionNoMienteTest > it la tabla de versione…
  El CLAUDE.md dice que laravel/framework es v13.42.0 y composer.lock tiene v13.44.1
Failed asserting that two strings are identical.
  Tests:    1 failed, 11 warnings (124 assertions)
```

El test se detiene en la primera fila que no coincide, pero el bump de dependencias (`a4d3e7e`) dejó desfasadas
**las cinco** filas que el test lee, en `CLAUDE.md:278-282`:

| Línea | Paquete | CLAUDE.md hoy | composer.lock |
|---|---|---|---|
| 278 | laravel/framework | 13.42.0 | 13.44.1 |
| 279 | livewire/livewire | 4.4.8 | 4.4.10 |
| 280 | filament/filament | 5.11.3 | 5.12.0 |
| 281 | laravel/octane | 2.24.0 | 2.26.0 |
| 282 | laravel/reverb | 1.13.0 | 1.14.0 |

La fila `php` (`CLAUDE.md:283`, `` `8.4` (imagen: 8.5) ``) no calza con la expresión del test y no cambia. Ninguna
otra documentación del repo nombra esas versiones exactas (`grep` sobre los `.md` fuera de `vendor/`,
`node_modules/` y `.superpowers/`); el README y la WIKI solo nombran versiones mayores, que no cambiaron. Los 11
«warnings» locales son `file_get_contents` de un archivo de entorno que el worktree no tiene: no son fallos.

No es un bug del código: es documentación desfasada, y el test existente es el test de aceptación.

## Patrones de diseño (Refactoring Guru)

No. Son cinco valores en una tabla de documentación; no hay código que diseñar.

## Tarea 1: actualizar las cinco filas de la tabla «Versiones de ESTE repo»

Archivo permitido: solo `CLAUDE.md`. No se toca el test.

### Test de aceptación (ya existe, no se modifica)

`tests/Feature/DocumentacionNoMienteTest.php`, líneas 49-71:

```php
it('la tabla de versiones del CLAUDE.md coincide con composer.lock', function () {
    $instaladas = docsVersionesInstaladas();

    preg_match_all(
        '/^\|\s*([a-z0-9\/-]+)\s*\|\s*`v?([0-9][0-9.]*)`\s*\|/m',
        docsRepo('CLAUDE.md'),
        $filas,
        PREG_SET_ORDER
    );

    expect($filas)->not->toBeEmpty('El CLAUDE.md ya no trae la tabla "Versiones de ESTE repo"');

    foreach ($filas as [, $paquete, $declarada]) {
        // OJO: `toHaveKey($clave, $mensaje)` interpreta el segundo argumento
        // como el VALOR esperado, no como el mensaje; la aserción se apaga sola.
        expect(array_key_exists($paquete, $instaladas))
            ->toBeTrue("El CLAUDE.md declara {$paquete}, que no está instalado");
        expect($declarada)->toBe(
            $instaladas[$paquete],
            "El CLAUDE.md dice que {$paquete} es v{$declarada} y composer.lock tiene v{$instaladas[$paquete]}"
        );
    }
});
```

### Pasos

1. **Rojo previo estricto (antes de tocar nada).** Registrar la verificación 1: tiene que salir 0, es decir, Pest
   sale 1 con el mensaje esperado y un solo test fallido. Sin `--rojo`.

2. **Cambio exacto.** En `CLAUDE.md`, reemplazar las líneas 278-282:

```
| laravel/framework | `v13.42.0` |
| livewire/livewire | `v4.4.8` |
| filament/filament | `v5.11.3` |
| laravel/octane | `v2.24.0` |
| laravel/reverb | `v1.13.0` |
```

   por:

```
| laravel/framework | `v13.44.1` |
| livewire/livewire | `v4.4.10` |
| filament/filament | `v5.12.0` |
| laravel/octane | `v2.26.0` |
| laravel/reverb | `v1.14.0` |
```

   Nada más: ni la fila `php`, ni el encabezado, ni el resto del archivo. Antes de escribir, confirmar contra
   `composer.lock` que esas cinco versiones siguen siendo las instaladas; si alguna difiere, detenerse y reportar.

3. Registrar la verificación 2: tiene que salir 0; si no, detenerse y reportar, sin commitear.

4. **Commit local.**

```bash
git -c core.fsmonitor= commit --only \
  -m "docs: alinea la tabla de versiones del CLAUDE.md con composer.lock" \
  -m "El bump de dependencias dejó la tabla en Laravel 13.42.0, Livewire 4.4.8, Filament 5.11.3, Octane 2.24.0 y Reverb 1.13.0; DocumentacionNoMienteTest la compara con el lock y el CI caía. Quedan 13.44.1, 4.4.10, 5.12.0, 2.26.0 y 1.14.0." \
  -- CLAUDE.md
```

   El commit ejecuta `.githooks/pre-commit` y `.githooks/commit-msg`. **Si un hook falla: detenerse y reportar la
   salida. Prohibido `--no-verify`.** Sin atribución a IA en el mensaje. Después del commit,
   `git -c core.fsmonitor= status --short` tiene que quedar vacío; si no, correr
   `git -c core.fsmonitor= add -- CLAUDE.md` y volver a comprobar. No hacer un segundo commit.

5. Registrar la verificación 3.

### Verificación (cada una con `verificar.sh … 1`)

Forma: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh docs-versiones 1 '<comando>'`,
lanzado dentro de `~/bin/carga-segura ctrl-doc -- …`. Ningún comando lleva comillas simples por dentro.

1. Rojo previo estricto, **solo antes del paso 2** (ejecutado sobre `a9f7bbb`: sale 0):
   `s=$(/home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/DocumentacionNoMienteTest.php 2>&1); test $? -eq 1 && grep -q "El CLAUDE.md dice que laravel/framework es v13.42.0 y composer.lock tiene v13.44.1" <<<"$s" && grep -qE "Tests: +1 failed, " <<<"$s"`
2. El test de aceptación en verde, después del paso 2 (hoy sale 1, con la salida del diagnóstico):
   `/home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/DocumentacionNoMienteTest.php`
3. Alcance, después del commit: el único cambio desde `a9f7bbb` son 5 líneas de `CLAUDE.md` (hoy sale 1 porque
   aún no hay commit):
   `test "$(git -c core.fsmonitor= diff --numstat a9f7bbb..HEAD | tr "\t" " ")" = "5 5 CLAUDE.md"`

## Final

Registrar con `final`
(`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh docs-versiones final '<comando>'`),
cada uno dentro de `~/bin/carga-segura`:

1. `/home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/DocumentacionNoMienteTest.php`
2. `bash /home/cesar/ai-worktrees/dev26/comparar-unit.sh control-acceso-graneros /home/cesar/ai-worktrees/control-acceso-graneros-deps`
3. `red-team-fuzzer .`
4. `universal-pattern-detector --with-semgrep .`

## Fuera de alcance

- Push, PR, CI y cualquier comentario en el PR #183.
- Modificar `tests/Feature/DocumentacionNoMienteTest.php` o relajar su expresión regular.
- `composer.json`, `composer.lock` y cualquier cambio de versión de paquetes: la tabla se ajusta al lock, no al revés.
- El resto de `CLAUDE.md` (incluida la fila `php` y la sección «Foundational Context»), `README.md` y `docs/WIKI.md`.
- El resto de la suite Feature (pide MariaDB; la corre el CI) y los fallos previos de la suite Unit listados en
  `/home/cesar/ai-worktrees/dev26/base-fallos-control-acceso.txt`.
- Crear un archivo de entorno en el worktree para callar los avisos locales de Pest.
- El mismo desfase en otros repos (p. ej. discapacidad-graneros): va en su propio carril.
- `.superpowers/minimax/` salvo `docs-versiones/`; no tocar la skill ni sus scripts.

> Crítica del plan (29-nov): no se pidió crítica aparte. Es un cambio de 5 líneas de documentación cuyo test de aceptación ya existe en el repo y se midió en rojo; las demás casas están sin cupo. Se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
