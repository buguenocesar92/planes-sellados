# Plan: web-limpieza-sin-schedule (paginaweb-graneros)

Worktree `/home/cesar/ai-worktrees/web-rollback-limpieza`, rama `bugfix/rollback-sin-pull-y-limpieza-orgs`, base
`f86aefd3d3237ad1333b1b2c9d34e44b702240cf` (el carril `web-rollback-limpieza`, ya aprobado). Cambio mecánico, una tarea.

## Diagnóstico

César no autorizó borrar imágenes de GHCR de forma automática y el workflow ya está deshabilitado en GitHub. Hoy
`.github/workflows/limpieza-ghcr.yml:22-24` declara `on: schedule: - cron: '17 5 * * 0'` además de `workflow_dispatch`.
Si alguien rehabilita el workflow, el cron borraría versiones cada domingo sin que nadie lo pida. Se deja solo
`workflow_dispatch` (por omisión `simular: true`, que no borra nada).

Comentarios que quedan falsos sin el cron:
- `:3-5` «Una vez por semana se conservan las últimas versiones etiquetadas y se borra el resto.»
- `:54` «En la ejecución programada no hay input: ahí se borra de verdad.»

Ningún test exige `schedule` ni `cron` en este workflow (grep sobre `tests/`: las coincidencias son del scheduler de
Laravel, ajenas). `tests/Unit/LimpiezaGhcrTest.php` lee el workflow con `$flujoLimpieza()` (Yaml).

Escáneres sobre f86aefd: `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` salen 0 (Final del carril
anterior).

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**: es quitar un disparador del YAML y ajustar dos comentarios.

## Reglas para el constructor

- Prohibido Docker, `composer install/update`, `npm`, suites completas y PHPStan. Solo los dos archivos de la tarea.
- Todo comando de verificación va por
  `/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh web-limpieza-sin-schedule <N|final> [--rojo] '<comando>'`
  exactamente como está escrito acá. `verificacion.txt` es de solo anexar.
- No hagas commit: tu sandbox monta el git del worktree en solo lectura. Al terminar el verde, escribe
  `.superpowers/minimax/web-limpieza-sin-schedule/listo.txt` con las rutas; el commit lo hace el arquitecto.
- `public/uploads`, `public/assets` y `public/docs/docs` están quitados del árbol y marcados `--skip-worktree` a
  propósito: no tocarlos.
- No editar `junit-rojo.py`, `estado-limpio.sh` ni este plan. Si algo contradice el plan, `bloqueo.md` y detenerse.

## Tarea 1 — La limpieza de GHCR solo corre a mano

Archivos: `.github/workflows/limpieza-ghcr.yml`, `tests/Unit/LimpiezaGhcrTest.php`.

### Test primero (rojo)

En `tests/Unit/LimpiezaGhcrTest.php`, sin tocar los casos existentes, agregar:

```php
it('la limpieza solo corre a mano: sin schedule ni cron', function () use ($flujoLimpieza): void {
    $flujo = $flujoLimpieza();
    // symfony/yaml lee la clave `on` como el booleano true.
    $disparadores = (array) ($flujo['on'] ?? $flujo[true] ?? []);

    expect($disparadores)->toHaveKey('workflow_dispatch')
        ->and($disparadores)->not->toHaveKey('schedule')
        ->and(array_keys($disparadores))->toBe(['workflow_dispatch'])
        ->and((bool) ($disparadores['workflow_dispatch']['inputs']['simular']['default'] ?? false))->toBeTrue();
});
```

Antes de escribirlo, comprobar cómo `Yaml::parseFile` devuelve la clave `on` en este repo (`true` o `'on'`) y dejar
solo la forma que corresponde si la otra da un aviso de PHP; el contenido de las aserciones no cambia.

Rojo:

```
/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh web-limpieza-sin-schedule 1 --rojo './vendor/bin/pest --log-junit /tmp/web-ls-rojo.xml tests/Unit/LimpiezaGhcrTest.php; ! python3 -I .superpowers/minimax/web-limpieza-sin-schedule/junit-rojo.py /tmp/web-ls-rojo.xml "la limpieza solo corre a mano: sin schedule ni cron"'
```

`junit-rojo.py` sale 0 si el caso existe y falla; el `!` lo invierte y `verificar.sh --rojo` acepta el rojo.

### Implementación

En `limpieza-ghcr.yml`:
- Borrar las líneas `  schedule:` y `    - cron: '17 5 * * 0'`. `on:` queda solo con `workflow_dispatch` y sus `inputs`
  sin cambios (`simular`, `default: true`).
- `:3-5`: reemplazar «Una vez por semana se conservan las últimas versiones etiquetadas y se borra el resto.» por
  «Se corre solo a mano (workflow_dispatch; por omisión simula y no borra nada): conserva las últimas versiones
  etiquetadas y borra el resto. No tiene cron: borrar imágenes sin que nadie lo pida no está autorizado.»
- `:54`: reemplazar el comentario por «Solo se borra si quien lo lanza a mano desmarca «simular».» La expresión de
  `SIMULAR` no cambia.
- Nada más.

### Verde

```
/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh web-limpieza-sin-schedule 1 './vendor/bin/pest --fail-on-empty-test-suite tests/Unit/LimpiezaGhcrTest.php && timeout 90 "$HOME/.local/bin/actionlint" .github/workflows/limpieza-ghcr.yml && ./vendor/bin/pint --test tests/Unit/LimpiezaGhcrTest.php'
```

Antes del primer verde, `./vendor/bin/pint tests/Unit/LimpiezaGhcrTest.php`. Si actionlint sale 124, repetir una vez.

## Final (lo corre el arquitecto después del commit)

```
/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh web-limpieza-sin-schedule final './vendor/bin/pest --fail-on-empty-test-suite tests/Unit/LimpiezaGhcrTest.php && timeout 90 "$HOME/.local/bin/actionlint" .github/workflows/limpieza-ghcr.yml && /usr/local/bin/red-team-fuzzer . && /usr/local/bin/universal-pattern-detector --with-semgrep . && bash .superpowers/minimax/web-limpieza-sin-schedule/estado-limpio.sh'
```

## Fuera de alcance

Rehabilitar el workflow en GitHub, cambiar la lógica de borrado o `KEEP`, otros workflows.

## Crítica del plan

Sellado con `ARQ_CRITICA_PLAN=0`: cambio mecánico de dos líneas de YAML y dos comentarios, pedido explícito del
coordinador; el carril base ya pasó cuatro rondas de crítica y su revisión.

PLAN_LISTO
