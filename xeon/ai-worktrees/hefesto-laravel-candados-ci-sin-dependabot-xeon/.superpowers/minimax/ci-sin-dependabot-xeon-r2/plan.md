# Plan — ci-sin-dependabot-xeon-r2 (hefesto-laravel-candados)

- Repo: buguenocesar92/hefesto-laravel-candados (Hefesto, cuenta personal). Worktree
  `~/ai-worktrees/hefesto-laravel-candados-ci-sin-dependabot-xeon`, rama `bugfix/ci-sin-dependabot-xeon` (PR #12 a
  develop), sobre `05cf04a` (commit del slug `ci-sin-dependabot-xeon`, que quitó la cláusula del workflow).
- Slug nuevo porque el plan anterior dejaba fuera de alcance todo archivo salvo `ci.yml`, y el CI del PR #12 mostró
  que un test fija la expresión vieja. No se re-sella el anterior.
- **Crítica del plan omitida (`ARQ_CRITICA_PLAN=0`):** es actualizar una cadena esperada en un test para que siga a un
  cambio de una expresión de workflow ordenado por César; sin código de aplicación, auth, datos ni migraciones.

## Diagnóstico

- CI del PR #12 (run 46825795449), ambos jobs (8.4 y 8.5): falla `tests/Unit/PoliticaDeWorkflowsTest.php:60`,
  test «el job pruebas de ci.yml sigue a RUNNER_CI y deja las PR de forks en GitHub». 1 failed, 160 passed.
- `tests/Unit/PoliticaDeWorkflowsTest.php:58` fija `$esperado` con la expresión vieja
  `(vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && ...`; `.github/workflows/ci.yml:36` ya tiene
  `vars.RUNNER_CI == 'xeon' && (github.event_name ...`.
- Ningún otro archivo rastreado, fuera de planes viejos en `.superpowers/`, menciona dependabot (`git grep -n dependabot`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es cambiar una cadena literal esperada en un test.

## Reglas para el constructor

- Entorno (2-dic): en el Xeon no hay carga. Prohibido en local: `docker`, `pest`, `phpstan`, `pint`, `composer`,
  `npm`, builds, y subir `CARGA_MAX_TRABAJOS`. Solo editar, `git`, `grep`, `php -l` y los escáneres de la verificación
  final. Lee también `anexo-reglas-20261202.md` en esta carpeta. La suite corre en el CI del PR.
- `export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` antes de cualquier comando con `$S`.
- Commit con `git commit --only -- tests/Unit/PoliticaDeWorkflowsTest.php`, en español, sin `Co-Authored-By` ni
  atribución a una IA. Nada de push.
- Registrar cada verificación con `bash $S/verificar.sh ci-sin-dependabot-xeon-r2 <N|final> '<comando literal>'`.
  Prohibido editar `verificacion.txt` a mano.

## Tarea 1 — El test de política sigue a la expresión nueva

Archivo: `tests/Unit/PoliticaDeWorkflowsTest.php` y nada más.

Cambio exacto en la línea 58: el valor de `$esperado` pasa a ser

```php
    $esperado = '    runs-on: ${{ vars.RUNNER_CI == \'xeon\' && (github.event_name != \'pull_request\' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON(\'["self-hosted","xeon-ci"]\') || \'ubuntu-24.04\' }}';
```

El nombre del test, la línea 60 y el resto del archivo quedan igual.

El test es el propio `PoliticaDeWorkflowsTest` (ya existe; corre en el CI). Comprobación local equivalente sin pest
(reproduce la aserción de la línea 60 con PHP puro):

```
php -r '$t=file_get_contents("tests/Unit/PoliticaDeWorkflowsTest.php"); preg_match("/\\\$esperado = (\x27.*\x27);/", $t, $m); $e=eval("return ".$m[1].";"); exit(str_contains(file_get_contents(".github/workflows/ci.yml"), $e."\n") ? 0 : 1);'
```

Verificación:
1. Rojo (antes de editar): `bash $S/verificar.sh ci-sin-dependabot-xeon-r2 1 --rojo '<comando php de arriba>'` (sale 1).
2. Verde: `bash $S/verificar.sh ci-sin-dependabot-xeon-r2 1 '<comando php de arriba> && php -l tests/Unit/PoliticaDeWorkflowsTest.php && ! git grep -q "dependabot\[bot\]" -- tests .github && git diff --check HEAD~1'`

## Verificación final

En local, con `bash $S/verificar.sh ci-sin-dependabot-xeon-r2 final '<cmd>'`, salida 0:
1. `red-team-fuzzer .`
2. `universal-pattern-detector --with-semgrep .`

Después el arquitecto empuja y registra la evidencia remota del PR #12 (todo pass/skipping, `headRefOid` = HEAD).

## Fuera de alcance

- `.github/workflows/ci.yml` (ya cambiado en `05cf04a`), cualquier otro test o archivo, `composer.json`.
- Quitar el conmutador `RUNNER_CI` entero.

PLAN_LISTO
