# Plan strix-motivo: sustituir el escáner o su pin exige STRIX_GUARD_MOTIVO y deja rastro

Worktree: `/home/cesar/ai-worktrees/hefesto-strix-motivo`, rama `fix/strix-bin-pin-con-motivo`, sacada de
`origin/develop` en `9716b670`. Entidad: Hefesto (personal). Zona sensible (hook de seguridad): confirma Opus.

Hallazgo R-2 (confirmación a posteriori de Opus, vía dev-8a, 2-dic): en el hook V2, `STRIX_GUARD_BIN=/bin/true` más
`STRIX_GUARD_PIN=<archivo con el sha256 de /bin/true>` dejan pasar el push **sin escanear y sin aviso**. Las variables
existen para la suite de tests, pero cualquiera (persona o agente) puede ponerlas.

## Datos de cliente: no

## Diagnóstico

- `.githooks/pre-push:56`: `GUARD="${STRIX_GUARD_BIN:-…}"` acepta cualquier ejecutable del entorno.
- `.githooks/pre-push:67`: `PIN="${STRIX_GUARD_PIN:-}"` acepta cualquier archivo de pin del entorno; `verificar_pin`
  (`:83-92`) solo compara el binario sustituto con el pin sustituto, así que el par controlado por el entorno siempre
  coincide.
- El opt-out oficial (`:37-53`) sí exige `STRIX_GUARD_MOTIVO` y deja rastro en stderr; la sustitución no.
- `tests/Feature/HookPrePushTest.php:247-260` (`pushConElHookPrePush`) sustituye BIN y PIN con `STRIX_GUARD_MOTIVO`
  vaciado (`false`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: una compuerta más en un script de bash.

## Decisión

La sustitución sigue siendo posible (la suite la necesita), pero se trata igual que el opt-out: sin
`STRIX_GUARD_MOTIVO` se bloquea; con él pasa y queda escrito en stderr qué se sustituyó y por qué. **No** se agrega
ninguna excepción por «estamos en tests» (variable o ruta): la suite pone su motivo como cualquiera.

## Reglas para el constructor

- Solo este worktree. Archivos: `.githooks/pre-push` (solo el bloque nuevo de la Tarea 1) y
  `tests/Feature/HookPrePushTest.php` (la línea 253 y lo que se agrega al final, contenido exacto).
- **Prohibido:** `claude-arquitecto.sh revisar|confirmar|sellar|criticar`; `gh`; push; commitear `.superpowers/`;
  editar `verificacion.txt` a mano o con `tee`/`>>`; docker; la suite completa; subir `CARGA_MAX_*`; `pkill -f`;
  `.env`; `--no-verify`; `HUMAN_OVERRIDE`; tocar `~/Dev/scripts/strix-guard/` o `~/.config-claude`; inspeccionar
  procesos ajenos. Si una verificación se corta, no se corre encima: `bloqueo.md` y se termina.
- Preparación (una vez, no es verificación): `carga-segura composer install --no-interaction --no-progress` en el
  worktree. No copiar ni enlazar `vendor/` de otro checkout.
- Toda verificación con `bash $S/verificar.sh strix-motivo <N|final> [--rojo] '<comando exacto de este plan>'`.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.

## Tarea 1: compuerta de sustitución

**Criterios de aceptación:**

1. En `tests/Feature/HookPrePushTest.php:253` se cambia `'STRIX_GUARD_MOTIVO' => false,` por
   `'STRIX_GUARD_MOTIVO' => 'suite de tests: escaner sintetico',`.
2. Al final de `tests/Feature/HookPrePushTest.php`, contenido exacto:

```php
/**
 * Push con el hook y un entorno a medida (R-2: sustitución del escáner o de su pin).
 *
 * @param  list<string>  $args
 * @param  array<string, string|false>  $entorno
 */
function pushConEntornoDelHookPrePush(string $repo, array $args, array $entorno): Process
{
    $push = new Process(['git', 'push', 'origin', ...$args], $repo, [
        'PATH' => $repo.'/bin:'.(getenv('PATH') ?: '/usr/bin:/bin'),
        'SKIP_PREPUSH_TESTS' => '0',
        'STRIX_GUARD_HOOK_ACTIVADO' => '1',
        'STRIX_GUARD_MOTIVO' => false,
        'STRIX_GUARD_BIN' => false,
        'STRIX_GUARD_PIN' => false,
        ...$entorno,
    ]);
    $push->run();

    return $push;
}

it('bloquea el escáner o el pin sustituidos sin STRIX_GUARD_MOTIVO, aunque el par coincida', function (string $caso) {
    ['repo' => $repo, 'remoto' => $remoto, 'base' => $base] = escenarioParaElHookPrePush();
    commitNuevoParaElHookPrePush($repo, conSecreto: true);
    $pinDeTrue = $repo.'/pin-de-true.sha256';
    File::put($pinDeTrue, hash_file('sha256', '/bin/true')."\n");

    $entorno = match ($caso) {
        'bin y pin' => ['STRIX_GUARD_BIN' => '/bin/true', 'STRIX_GUARD_PIN' => $pinDeTrue],
        'solo pin' => ['STRIX_GUARD_PIN' => $repo.'/.githooks/strix-guard.sha256'],
    };

    $push = pushConEntornoDelHookPrePush($repo, ['develop:refs/heads/feat/trabajo'], $entorno);
    $salida = $push->getOutput().$push->getErrorOutput();

    expect($push->isSuccessful())->toBeFalse($salida)
        ->and(str_contains($salida, 'requieren STRIX_GUARD_MOTIVO'))->toBeTrue($salida)
        ->and(shaEnElRemotoDelHookPrePush($remoto, 'feat/trabajo'))->toBeNull()
        ->and(shaEnElRemotoDelHookPrePush($remoto, 'develop'))->toBe($base)
        ->and(file_exists($repo.'/escaneos'))->toBeFalse();
})->with([
    '/bin/true con su propio sha como pin' => ['bin y pin'],
    'solo el pin' => ['solo pin'],
])->skip(fn (): bool => seOmitePorHerramientaAusente(herramientaQueFaltaParaElHookPrePush()), 'el hook es bash y usa git y make: sin ellos (p. ej. dentro del contenedor) no se puede ejecutar; en CI no se omite: falla');

it('con STRIX_GUARD_MOTIVO acepta el escáner sustituido, escanea y deja el motivo en stderr', function () {
    ['repo' => $repo, 'remoto' => $remoto] = escenarioParaElHookPrePush();
    $sha = commitNuevoParaElHookPrePush($repo);

    $push = pushConEntornoDelHookPrePush($repo, ['develop:refs/heads/feat/trabajo'], [
        'STRIX_GUARD_BIN' => $repo.'/bin/strix-guard',
        'STRIX_GUARD_PIN' => $repo.'/.githooks/strix-guard.sha256',
        'STRIX_GUARD_MOTIVO' => 'escaner sintetico de la suite',
    ]);
    $salida = $push->getOutput().$push->getErrorOutput();

    expect($push->isSuccessful())->toBeTrue($salida)
        ->and(str_contains($salida, 'SUSTITUIDO a proposito (motivo: escaner sintetico de la suite'))->toBeTrue($salida)
        ->and(file_exists($repo.'/escaneos'))->toBeTrue()
        ->and(shaEnElRemotoDelHookPrePush($remoto, 'feat/trabajo'))->toBe($sha);
})->skip(fn (): bool => seOmitePorHerramientaAusente(herramientaQueFaltaParaElHookPrePush()), 'el hook es bash y usa git y make: sin ellos (p. ej. dentro del contenedor) no se puede ejecutar; en CI no se omite: falla');
```

3. En `.githooks/pre-push`, **entre el bloque 3 (activación) y el bloque 4 (el escáner debe existir)**, contenido exacto:

```bash
# --- 3b) sustitucion del escaner o del pin: explicita y auditada ---------------
# STRIX_GUARD_BIN y STRIX_GUARD_PIN existen para la suite de tests. Sin motivo,
# STRIX_GUARD_BIN=/bin/true con el sha de /bin/true como pin dejaba pasar el push
# sin escanear y sin aviso (R-2, 2026-12-02). Igual que el opt-out: exige
# STRIX_GUARD_MOTIVO y deja rastro. No hay excepcion por "estamos en tests".
if [[ -n "${STRIX_GUARD_BIN:-}" || -n "${STRIX_GUARD_PIN:-}" ]]; then
  if [[ -z "${STRIX_GUARD_MOTIVO:-}" ]]; then
    echo "strix-guard: STRIX_GUARD_BIN/STRIX_GUARD_PIN sustituyen el escaner o su pin y requieren STRIX_GUARD_MOTIVO; no se declara limpio" >&2
    exit 1
  fi
  echo "strix-guard: escaner o pin SUSTITUIDO a proposito (motivo: ${STRIX_GUARD_MOTIVO}; bin=${STRIX_GUARD_BIN:-<defecto>}; pin=${STRIX_GUARD_PIN:-<defecto>})" >&2
fi
```

**Orden:** primero el commit de los tests (criterios 1 y 2) y el rojo; después el hook (criterio 3) y el verde.

**Verificación:**
- Rojo: `bash $S/verificar.sh strix-motivo 1 --rojo './vendor/bin/pest tests/Feature/HookPrePushTest.php --filter="STRIX_GUARD_MOTIVO"'` ≠ 0.
- Verde: `bash $S/verificar.sh strix-motivo 1 './vendor/bin/pest tests/Feature/HookPrePushTest.php tests/Generador/LosTestsDelHookPrePushSeSaltanSinBashTest.php && bash -n .githooks/pre-push && shellcheck -S warning .githooks/pre-push'` sale 0.

## Verificación final

- `bash $S/verificar.sh strix-motivo final 'carga-segura ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `bash $S/verificar.sh strix-motivo final 'red-team-fuzzer .'`
- `bash $S/verificar.sh strix-motivo final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh strix-motivo final 'test -z "$(git diff --name-only 9716b670..HEAD | grep -vxE "(\.githooks/pre-push|tests/Feature/HookPrePushTest\.php)")"'`

## Fuera de alcance

- `~/Dev/scripts/strix-guard/` (binario, instalador y `tests/hooks-regression.bats`): no es de una entidad; lo
  decide Brain. Si su instalador reescribe `.githooks/pre-push`, deshace este arreglo: avisado.
- Propagar a los otros 14 repos Hefesto/personal (después, con `propagador`, un PR por repo).
- Repos municipales (Brain).
- `pre-push.xeon-strix-original` y el pin `strix-guard.sha256`.

PLAN_LISTO
