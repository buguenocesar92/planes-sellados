# Plan: alinear la tabla de versiones del CLAUDE.md con composer.lock — discapacidad-graneros

Rama `bugfix/claude-laravel-13441-20261128`, worktree `/home/cesar/ai-worktrees/discapacidad-graneros-laravel`,
HEAD `1f6b0ed`.
**Solo local: commits locales, sin push**, sin PR ni CI (los publica el arquitecto).

`verificar.sh` es `/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh`. Todo comando pesado
(Pest, escáneres) va envuelto en `~/bin/carga-segura <nombre> -- <comando>`.

## Diagnóstico

`tests/Feature/ConfiguracionCoherenteTest.php:8-14`, test «CLAUDE.md declara las versiones reales del
composer.lock», exige que `CLAUDE.md` contenga, para seis paquetes, el nombre y la versión exacta que trae
`composer.lock` (con su `v`). El bump `4487231` subió tres de ellos y la tabla no se actualizó.

Reproducido en local sobre `1f6b0ed` con php85, sin base de datos, salida 1:

```
  ⨯ it CLAUDE.md declara las versiones reales del composer.lock with ('…
  ⨯ it CLAUDE.md declara las versiones reales del composer.lock with ('…
  ⨯ it CLAUDE.md declara las versiones reales del composer.lock with ('…
  ! it CLAUDE.md declara las versiones reales del composer.lock with ('…   (los otros 3 paquetes pasan)
   FAILED  Tests\Feature\ConfiguracionCoherenteTest > it CLAUDE.md declara l…
  To contain: v13.44.1
   FAILED  Tests\Feature\ConfiguracionCoherenteTest > it CLAUDE.md declara l…
  To contain: v4.4.10
   FAILED  Tests\Feature\ConfiguracionCoherenteTest > it CLAUDE.md declara l…
  To contain: v5.12.1
  Tests:    3 failed, 14 warnings (39 assertions)
```

Filas desfasadas, en `CLAUDE.md:224-226`:

| Línea | Paquete | CLAUDE.md hoy | composer.lock |
|---|---|---|---|
| 224 | laravel/framework | `v13.42.0` | `v13.44.1` |
| 225 | livewire/livewire | `v4.4.8` | `v4.4.10` |
| 226 | filament/filament | `v5.10.2` | `v5.12.1` |

Las otras tres filas coinciden con el lock y no cambian: `bezhansalleh/filament-shield` `4.2.0`,
`muni-graneros/laravel-muni-shared` `v1.24.0`, `muni-graneros/laravel-muni-ui` `v0.19.0`. En la base `d575c11` las
seis coincidían: el rojo lo introduce el bump.

El encabezado de la tabla (`CLAUDE.md:220`) dice «verificado en composer.lock el 2026-10-16»; al cambiar las
versiones esa fecha deja de ser cierta, así que se actualiza a la fecha del cambio. El test no la mira.

Los 14 «warnings» locales son `file_get_contents` de un archivo de entorno que el worktree no tiene: no son fallos.
No es un bug del código: es documentación desfasada, y el test existente es el test de aceptación.

## Patrones de diseño (Refactoring Guru)

No. Son tres valores y una fecha en una tabla de documentación; no hay código que diseñar.

## Tarea 1: actualizar tres filas de la tabla «Versiones de ESTE repo»

Archivo permitido: solo `CLAUDE.md`. No se toca el test.

### Test de aceptación (ya existe, no se modifica)

`tests/Feature/ConfiguracionCoherenteTest.php`, líneas 8-14:

```php
it('CLAUDE.md declara las versiones reales del composer.lock', function (string $paquete): void {
    $lock = json_decode((string) file_get_contents(base_path('composer.lock')), true);
    $version = collect($lock['packages'])->firstWhere('name', $paquete)['version'] ?? null;

    expect($version)->not->toBeNull()
        ->and((string) file_get_contents(base_path('CLAUDE.md')))->toContain($paquete)->toContain($version);
})->with(['laravel/framework', 'livewire/livewire', 'filament/filament', 'bezhansalleh/filament-shield', 'muni-graneros/laravel-muni-shared', 'muni-graneros/laravel-muni-ui']);
```

### Pasos

1. **Rojo previo estricto (antes de tocar nada).** Registrar la verificación 1: tiene que salir 0, es decir, Pest
   sale 1 con exactamente 3 tests fallidos y los tres mensajes esperados. Sin `--rojo`.

2. **Cambio exacto.** Antes de escribir, confirmar contra `composer.lock` que las tres versiones nuevas siguen
   siendo las instaladas (el propio `CLAUDE.md:231` trae el comando «Regenerar la tabla»); si alguna difiere,
   detenerse y reportar.

   En `CLAUDE.md`, línea 220, reemplazar:

```
### Versiones de ESTE repo (verificado en composer.lock el 2026-10-16)
```

   por (con la fecha del día en que se hace el cambio, formato AAAA-MM-DD; hoy es 2026-11-29):

```
### Versiones de ESTE repo (verificado en composer.lock el 2026-11-29)
```

   y las líneas 224-226:

```
| laravel/framework | `v13.42.0` |
| livewire/livewire | `v4.4.8` |
| filament/filament | `v5.10.2` |
```

   por:

```
| laravel/framework | `v13.44.1` |
| livewire/livewire | `v4.4.10` |
| filament/filament | `v5.12.1` |
```

   Nada más: ni las otras tres filas, ni el comando «Regenerar la tabla», ni el resto del archivo.

3. Registrar la verificación 2: tiene que salir 0; si no, detenerse y reportar, sin commitear.

4. **Commit local.**

```bash
git -c core.fsmonitor= commit --only \
  -m "docs: alinea la tabla de versiones del CLAUDE.md con composer.lock" \
  -m "El bump de dependencias dejó la tabla en Laravel 13.42.0, Livewire 4.4.8 y Filament 5.10.2; ConfiguracionCoherenteTest la compara con el lock y caía en tres casos. Quedan 13.44.1, 4.4.10 y 5.12.1, con la fecha de verificación al día." \
  -- CLAUDE.md
```

   El commit ejecuta `.githooks/pre-commit` y `.githooks/commit-msg`. **Si un hook falla: detenerse y reportar la
   salida. Prohibido `--no-verify`.** Sin atribución a IA en el mensaje. Después del commit,
   `git -c core.fsmonitor= status --short` tiene que quedar vacío; si no, correr
   `git -c core.fsmonitor= add -- CLAUDE.md` y volver a comprobar. No hacer un segundo commit.

5. Registrar la verificación 3.

### Verificación (cada una con `verificar.sh … 1`)

Forma: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh docs-versiones 1 '<comando>'`,
lanzado dentro de `~/bin/carga-segura disc-doc -- …`. Ningún comando lleva comillas simples por dentro.

1. Rojo previo estricto, **solo antes del paso 2** (ejecutado sobre `1f6b0ed`: sale 0):
   `s=$(/home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/ConfiguracionCoherenteTest.php 2>&1); test $? -eq 1 && grep -qE "Tests: +3 failed, " <<<"$s" && grep -qE "To contain: v13\.44\.1$" <<<"$s" && grep -qE "To contain: v4\.4\.10$" <<<"$s" && grep -qE "To contain: v5\.12\.1$" <<<"$s"`
2. El test de aceptación en verde, después del paso 2 (hoy sale 1, con la salida del diagnóstico):
   `/home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/ConfiguracionCoherenteTest.php`
3. Alcance, después del commit: el único cambio desde `1f6b0ed` son 4 líneas de `CLAUDE.md` (hoy sale 1 porque
   aún no hay commit):
   `test "$(git -c core.fsmonitor= diff --numstat 1f6b0ed..HEAD | tr "\t" " ")" = "4 4 CLAUDE.md"`

## Final

Registrar con `final`
(`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh docs-versiones final '<comando>'`),
cada uno dentro de `~/bin/carga-segura`:

1. `/home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --colors=never tests/Feature/ConfiguracionCoherenteTest.php`
2. `bash /home/cesar/ai-worktrees/dev26/comparar-unit.sh discapacidad-graneros /home/cesar/ai-worktrees/discapacidad-graneros-laravel`
   (ejecutado sobre `1f6b0ed`: sale 0, «sin fallos nuevos frente a develop (34 previos)»).
3. `red-team-fuzzer .` (ejecutado sobre `1f6b0ed`: sale 0, 0 ALTO, 0 MEDIO).
4. `universal-pattern-detector --with-semgrep .` (ejecutado sobre `1f6b0ed`: sale 0).

## Fuera de alcance

- Push, PR, CI y cualquier comentario en el PR.
- Modificar `tests/Feature/ConfiguracionCoherenteTest.php` o relajar su comprobación.
- `composer.json`, `composer.lock` y cualquier cambio de versión de paquetes: la tabla se ajusta al lock, no al revés.
- El resto de `CLAUDE.md`, `README.md` y demás documentación.
- El resto de la suite Feature (pide base de datos; la corre el CI) y los fallos previos de la suite Unit listados
  en `/home/cesar/ai-worktrees/dev26/base-fallos-discapacidad.txt`.
- Crear un archivo de entorno en el worktree para callar los avisos locales de Pest.
- Los otros carriles de este worktree en `.superpowers/minimax/` (`base-municipal`, `final-2026-11-04`, `laravel`);
  no tocar la skill ni sus scripts.

> Crítica del plan (29-nov): no se pidió crítica aparte. Es un cambio de 4 líneas de documentación cuyo test de aceptación ya existe en el repo y se midió en rojo; las demás casas están sin cupo. Se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
