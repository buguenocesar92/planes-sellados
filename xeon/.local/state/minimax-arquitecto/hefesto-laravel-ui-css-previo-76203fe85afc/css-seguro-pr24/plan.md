# Plan: revisión del PR #24 completo de hefesto-laravel-ui (solo verificación)

Repo `hefesto-laravel-ui` (Hefesto). Worktree `~/ai-worktrees/hefesto-laravel-ui-css-previo`, HEAD separado.
Base: `3100f62` (merge-base con `origin/develop`). Objeto de revisión: `c5fb553`, la cabeza del PR #24.

## Diagnóstico

El PR #24 trae 9 commits de lista blanca CSS:
- `b87ac23` y `7329ccc` (PR #17).
- `350ce2d`, `0fd78f4`, `6f30b27` y `ac1c21e` (barrido).
- `4dc0644`, `053db00` y `c5fb553` (css-seguro-guarda-r2, aprobado por Gemini).

La revisión de los 6 primeros por separado (`css-seguro-previo-r2`, revision-1) encontró tres fallas:
1. Regex de `{!! … !!}` roto en la guarda.
2. Puntos ciegos de `interpolacionesDeEstilo()`.
3. `CssSeguro::numero()` deja pasar `NAN` y acota `INF`.

Las tres son M-1, M-2 y el `NAN` que corrigen `053db00` y `4dc0644`. Lo que se fusiona es el conjunto, así que se
revisa el diff completo `3100f62..c5fb553`. Inyección de CSS por estilos interpolados: zona de seguridad.

## Patrones de diseño (Refactoring Guru)

No. No amerita ningún patrón: no se escribe código.

## Tarea 1 — Verificación del conjunto

Sin cambios de código. Con `verificar.sh css-seguro-pr24 1 '<comando>'`, uno a la vez, en primer plano:
```
~/bin/carga-segura css-pr24-t1 -- vendor/bin/pest tests/CssSeguroTest.php tests/CssSeguroEndurecidoTest.php tests/EsqueletoCssSeguroTest.php tests/EstilosEnLineaGuardaTest.php tests/EstilosEnLineaGuardaFormasTest.php tests/EstilosEnLineaSegurosTest.php tests/TablasColumnasNoArregloTest.php
```
Salida 0.

## Verificación final

Con `verificar.sh css-seguro-pr24 final '<comando>'`, uno a la vez:
```
~/bin/carga-segura esc-rtf -- red-team-fuzzer --base 3100f62 .
~/bin/carga-segura esc-upd -- universal-pattern-detector --with-semgrep .
gh pr checks 24 -R buguenocesar92/hefesto-laravel-ui --watch --interval 300 && test "$(gh pr view 24 -R buguenocesar92/hefesto-laravel-ui --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 24 -R buguenocesar92/hefesto-laravel-ui --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"
```
Las tres con salida 0. La última prueba que el CI del PR (suite completa, PHPStan y Pint) pasó sobre este mismo HEAD.

## Prohibiciones (reglas del 1-dic y del 2-dic)

- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Ningún cambio de código, commit, push ni merge. Ningún `docker`, ni lectura de `.env` o de credenciales ajenas.
- Nada pesado fuera de `~/bin/carga-segura`. `verificacion.txt` solo lo escribe `verificar.sh`.

## Crítica del plan

No aplica crítica de plan: no hay tareas de construcción. La revisión la hace Gemini y la confirma Opus.

## Fuera de alcance

- Corregir hallazgos nuevos: si la revisión pide cambios, van en un carril de construcción aparte.

PLAN_LISTO
