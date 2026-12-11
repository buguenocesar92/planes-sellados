# Plan `rescate-compose-develop-r3`: re-verificar el carril sobre el HEAD actual

Entidad: Hefesto. Repo: `hefesto-scaffold` (origin `Hefesto-spa/hefesto-scaffold`). Worktree:
`~/ai-worktrees/hefesto-rescate-compose-extract-ir`, rama `feature/rescate-compose-extract-ir`. HEAD `e6e0549c`.
Zona sensible (infra: el merge trae workflows de CI de develop). Este plan no se versiona.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (todos los `$S` del plan son esta ruta; úsala
como `"$S"`).

Constructor: un script determinista, sin modelo. Revisa Codex y confirma Claude, que es otra casa.

## Datos de cliente: no

## Por qué hay r3

El carril **ya está construido** y aprobado; r3 no reconstruye nada, solo deja la evidencia al día con el árbol
actual y vuelve a poner el diff que se revisa en el alcance del carril.

- `rescate-compose-develop` (v1) quedó **superado** por su propio arquitecto: el verde de Requerimientos con
  `DB_CONNECTION=sqlite` es imposible (`REGEXP_REPLACE` no existe en SQLite; esa suite necesita MariaDB o
  PostgreSQL, y así corre en el CI de develop). Ver `rescate-compose-develop/decisiones.md` y `SUPERADO.md`.
  Además su `verificacion.txt` quedó con un bloque abierto (el `phpstan` que una sesión cortó el 11-dic a las
  04:06), y `verificar.sh` no anexa nada sobre un bloque abierto: solo se rehace con un slug nuevo.
- `rescate-compose-develop-r2` selló y pasó la compuerta (su `verificacion.txt` coincide byte a byte con el
  espejo), pero su **evidencia es del árbol de `9df97d1b`** (4-dic 06:48) y su veredicto es del 4-dic 08:50.
  A las 09:15 del 4-dic el HEAD pasó a `e6e0549c` (merge de `origin/develop@165f2f71`): **ese merge no lo cubre
  ninguna evidencia**.
- La base que el script dejó en r2 es `9df97d1b` (`sellar` guarda `HEAD` en el momento de sellar, y el
  constructor ya había commiteado). Con esa base, el diff que se revisa es el contenido nuevo de develop, no el
  trabajo del carril. r3 se sella **con la base `dfa52556`** (el arranque del carril, como el plan de r2 decía:
  «r2 se sella sobre la base dfa52556»), y así el diff vuelve a ser el del carril.

## Diagnóstico

- Historial de la rama (`git log --first-parent`): `e6e0549c` (merge de `origin/develop@165f2f71`) →
  `9df97d1b` (saca `.superpowers` del índice) → `ca88bb7a` (merge de `origin/develop@8eb0f18b`) → `dfa52556`
  (arranque del carril).
- `git ls-tree -r --name-only HEAD -- .superpowers` sale vacío: los planes quedan en disco y fuera del índice.
- `git diff --name-only 8eb0f18b555e3d6991f0ef1bd69b6cd043722318 HEAD -- .superpowers` sale vacío: develop también
  los sacó (629a07f6), así que el merge no los volvió a meter.
- `git rev-parse 9df97d1b:composer.lock` = `ca88bb7a:composer.lock` = `8eb0f18b...:composer.lock`: el commit que
  saca `.superpowers` no toca las dependencias, y las que trae el merge son las de develop.
- `git status --porcelain` sale vacío: no hay trabajo sin commitear.
- `origin/develop` avanzó de `165f2f71` a `74e71d32` (1151 commits); la rama es una foto de `165f2f71`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es re-verificar un merge ya hecho y registrar su evidencia;
  un arreglo de causa no es un patrón.

## Crítica del plan

Cadena de críticos del 11-dic: `copilot` sin cuota (`copilot-gpt-6.1-sol` sin cuota, 23 min de enfriamiento),
`deepseek` sin saldo y vetado en su defecto, `opus` no se llama desde una sesión MiniMax. Antigravity directo
tampoco responde hoy: `agy` (cuenta 1) agota los siete modelos de la lista (`gemini-4-neon-high`,
`gemini-4-carbon-high`, `gemini-4-carbon-medium`, `gemini-4-hydrogen-high`, `gemini-4-neon-low`,
`gemini-4-neon-medium`, `gemini-4-neon-xhigh`, todos con «sin cuota» el 11-dic) y `agy2` (cuenta 2) responde
`Individual quota reached ... Resets in 52h34m18s`. Ningún crítico de otra casa responde: **se sella con
`ARQ_CRITICA_PLAN=0` por la excepción**, y el porqué queda aquí.

## Prohibiciones del constructor (sin excepción)

- Prohibido usar docker, podman, nerdctl, `gh`, `git push` y red. `composer install` es la única excepción.
- Prohibido leer el entorno, los `.env` o credenciales.
- Prohibido editar, mover, renombrar o copiar `verificacion.txt`: solo lo escribe `verificar.sh`.
- Si `verificacion.txt` tiene un bloque `VERIFICAR inicio` sin su `fin`, NO lo toques: escribe `bloqueo.md` con la
  línea y PARA.
- Nada de `CARGA_MAX*`, `SKIP_PREPUSH`, `--no-verify` ni `core.hooksPath`. No tocar `.env`, `.githooks/` ni la skill.
- No se commitea nada del carril: este plan solo verifica; `.superpowers` sigue fuera del índice.

## Hooks omitidos

Ninguno.

## Tarea 1 — El carril conserva su forma y el árbol actual está verde

**Pasos**
1. `git -c core.fsmonitor=false checkout dfa525561d41f4c6a2ba41883a387660e7debc11` (base del carril),
   `bash "$S/claude-arquitecto.sh" sellar rescate-compose-develop-r3` con `ARQ_CRITICA_PLAN=0`, y
   `git -c core.fsmonitor=false checkout feature/rescate-compose-extract-ir` (volver a la rama).
   El `checkout` es a un commit ya commiteado: no borra nada.
2. Verde de forma, con `1` y después con `final`:
   `git merge-base --is-ancestor dfa525561d41f4c6a2ba41883a387660e7debc11 HEAD && test "$(git rev-list --count --first-parent dfa525561d41f4c6a2ba41883a387660e7debc11..HEAD)" = 3 && git merge-base --is-ancestor 165f2f71 HEAD && git merge-base --is-ancestor 8eb0f18b555e3d6991f0ef1bd69b6cd043722318 HEAD`
3. Verde de los planes fuera del índice, con `1` y después con `final`:
   `test -z "$(git ls-tree -r --name-only HEAD -- .superpowers)" && test -z "$(git diff --name-only 8eb0f18b555e3d6991f0ef1bd69b6cd043722318 HEAD -- .superpowers)"`
4. Verde de dependencias, con `1` y después con `final`:
   `test "$(git rev-parse 9df97d1b:composer.lock)" = "$(git rev-parse ca88bb7a:composer.lock)" && test "$(git rev-parse ca88bb7a:composer.lock)" = "$(git rev-parse 8eb0f18b555e3d6991f0ef1bd69b6cd043722318:composer.lock)"`
5. Verde de árbol limpio, con `1` y después con `final`:
   `test -z "$(git diff --name-only HEAD)" && test -z "$(git diff --cached --name-only)"`
6. Verde de Pest, con `1` y después con `final`:
   `~/bin/carga-segura rescate-dev-pest -- env DB_CONNECTION=sqlite php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/ComposeExtractIrValidadorTest.php tests/Generador/ComposeExtractIrGeneracionTest.php tests/Generador/MotorPostgresTest.php tests/Generador/Nucleo/PresetsRealesTest.php tests/Generador/Nucleo/EsquemaTest.php tests/Generador/Nucleo/ContratosDePresetsTest.php tests/Generador/NingunCandadoUsaToContainConMensajeTest.php tests/Generador/LosTestsQueEjecutanHerramientasTest.php tests/Feature/DespliegueEndurecidoTest.php tests/Feature/DocumentacionDelDespliegueEndurecidoTest.php`
7. Verde de PHPStan, con `1` y después con `final`:
   `~/bin/carga-segura rescate-dev-stan -- vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
8. Verde de escáneres, con `1` y después con `final`:
   `red-team-fuzzer . --base dfa525561d41f4c6a2ba41883a387660e7debc11` y
   `universal-pattern-detector --with-semgrep . --base dfa525561d41f4c6a2ba41883a387660e7debc11`.
   El `--base` es obligatorio para que el escaneo no sea vacío: sin él los dos escáneres comparan contra
   `HEAD` y, con el trabajo ya commiteado, analizan 0 archivos (aun así salen con 0). Con el `--base` analizan
   el diff del carril.

**Criterios de aceptación**
- La base del slug es `dfa525561d41f4c6a2ba41883a387660e7debc11` y el diff que se revisa es el del carril:
  `ca88bb7a`, `9df97d1b` y `e6e0549c`.
- `verificacion.txt`: los 8 verdes de `tarea=1` y los 8 de `final`, todos con `exit=0`.

## Fuera de alcance

- `composer audit` **no** es verde en este árbol y no se exige: `laravel/framework` 13.45 y `guzzlehttp/guzzle`
  8.6.2 tienen avisos publicados el 9 y el 10-dic; develop ya los corrigió (13.46 / 8.7.0) y el carril los hereda
  por ser una foto de `origin/develop@165f2f71`. `laravel/mcp` 0.9.4 sigue con avisos **también en develop** (lo
  trae `hefesto/laravel-shared`), así que tampoco lo arregla este carril.
- Subir la rama al `origin/develop` de hoy (`74e71d32`, 1151 commits por delante) es otra carril: son cambios de
  develop, no del carril.
- Cualquier cambio de código del carril. La firma de `bloque()` con `?string $secretos` queda para cuando infra
  la use (observación de Opus).

PLAN_LISTO
