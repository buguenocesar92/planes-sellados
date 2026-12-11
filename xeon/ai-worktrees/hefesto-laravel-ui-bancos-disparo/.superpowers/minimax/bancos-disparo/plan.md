# bancos-disparo — un PR que cambia cualquier workflow también corre los bancos

Repo `hefesto-laravel-ui`, rama `bugfix/claude-bancos-disparo` desde `origin/develop`. **Base: `c699869`** (develop con
el #27). **Zona sensible:** CI. Pedido de dev-8e del 4-dic. Construye **Codex** con la opción B: un script
determinista corre los `verificar.sh` y hace el commit. Revisa **Opus**. Rige la excepción de César del 4-dic
(Copilot 402, Gemini sin cuota) y la confirmación con Gemini queda pendiente.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Datos de cliente: no

## Diagnóstico

- `bancos-navegador.yml:8-49` solo dispara en `pull_request` cuando cambia algo de su lista `paths`. De `.github/`
  nombra solo `.github/workflows/bancos-navegador.yml` (`:22`).
- El PR #27 cambió `ci.yml` y el commit r3 no disparó los bancos. El final remoto exige el check «Bancos de
  navegador» por nombre y sobre la cabeza, así que hubo que lanzarlos a mano (`workflow_dispatch`, run 47319780246).
- Un cambio en cualquier workflow puede romper el entorno en que corren los bancos: acciones fijadas, composer,
  caché, Python. Por eso cualquier cambio bajo `.github/workflows/` tiene que correrlos.
- El candado `tests/BancosDeNavegadorEnCiTest.php:38-47` exige que `paths` contenga la ruta exacta
  `.github/workflows/bancos-navegador.yml` y que no contenga `**`, `tests/**`, `docs/**` ni `**/*.md`.

**Decisión.** La entrada `.github/workflows/bancos-navegador.yml` de `paths` pasa a `.github/workflows/**`. Se
conserva el filtro: un PR solo de docs sigue sin gastar minutos, porque la cuenta tiene un tope mensual.

Se descarta exigir el check por nombre con protección de rama: un PR solo de docs no dispara los bancos y quedaría
esperando para siempre. La exigencia por nombre ya la hace `final-remoto.sh` en cada carril. Cambiar la protección de
rama es configuración del repo, no código, y queda fuera de este carril.

## Patrones de diseño (Refactoring Guru)

No aplica: es una línea de configuración de CI y su candado.

## Tarea 1 — `.github/workflows/**` dispara los bancos

**Archivos:** `.github/workflows/bancos-navegador.yml` y `tests/BancosDeNavegadorEnCiTest.php`. Nada más.

1. **Primero el test (rojo).** En `tests/BancosDeNavegadorEnCiTest.php`, en el test
   `it('existe el workflow de los bancos, solo para PR a develop y main y a mano', …)`:
   - en la lista de `toContain(...)`, `'.github/workflows/bancos-navegador.yml',` pasa a ser `'.github/workflows/**',`;
   - inmediatamente antes de la línea `// \`not->toContain()\` con varios valores…`, se agrega:
     ```php
         // Un cambio en cualquier workflow (ci.yml incluido) dispara los bancos: el final remoto los exige por nombre.
         ->not->toContain('.github/workflows/bancos-navegador.yml')
     ```

   Rojo:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh bancos-disparo 1 --rojo 'vendor/bin/pest tests/BancosDeNavegadorEnCiTest.php --filter="existe el workflow de los bancos" --fail-on-incomplete --fail-on-skipped'`
   → Pest falla y por eso el wrapper con `--rojo` sale **0** (`verificar.sh:181-184`).

   Forma exacta del rojo (no es un `--rojo`: comprueba la forma y sale 0):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh bancos-disparo 1 'set -o pipefail; ! vendor/bin/pest tests/BancosDeNavegadorEnCiTest.php --filter="existe el workflow de los bancos" --colors=never --fail-on-incomplete --fail-on-skipped > /tmp/bancos-disparo-rojo.txt; grep -E "Tests: +1 failed" /tmp/bancos-disparo-rojo.txt && grep -F ".github/workflows/**" /tmp/bancos-disparo-rojo.txt'`
   → exit 0. Falla exactamente un test, y la expectativa que falla es la del patrón nuevo, no un error de arranque.

2. **Después el workflow.** En `.github/workflows/bancos-navegador.yml`, la línea
   `      - '.github/workflows/bancos-navegador.yml'` pasa a ser
   `      - '.github/workflows/**'`. Justo encima, con la misma sangría, va el comentario
   `      # Cualquier workflow: un cambio en ci.yml también puede romper el entorno de los bancos.`
   No cambia ninguna otra línea.

### Verdes

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh bancos-disparo 1 'vendor/bin/pest tests/BancosDeNavegadorEnCiTest.php tests/WorkflowsSegurosTest.php tests/ArchivosDePruebaIndependientesTest.php --fail-on-incomplete --fail-on-skipped'` → exit 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh bancos-disparo 1 'vendor/bin/pint --test tests/BancosDeNavegadorEnCiTest.php'` → exit 0.

Commit (lo hace el script):
`git -c core.fsmonitor=false commit -m "fix(ci): un cambio en cualquier workflow dispara los bancos de navegador; ya no hay que lanzarlos a mano" --only -- .github/workflows/bancos-navegador.yml tests/BancosDeNavegadorEnCiTest.php`

## Verificación final

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh bancos-disparo final '~/bin/carga-segura bdisparo -- vendor/bin/pest --exclude-group=bancos --fail-on-incomplete --fail-on-skipped'` → exit 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh bancos-disparo final 'vendor/bin/phpstan analyse --memory-limit=2G --no-progress'` → exit 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh bancos-disparo final 'red-team-fuzzer .'` → exit 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh bancos-disparo final 'universal-pattern-detector --with-semgrep .'` → exit 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh bancos-disparo final 'git diff --quiet HEAD && test "$(git rev-list --count c699869..HEAD)" = 1 && test "$(git diff --name-only c699869 HEAD | tr "\n" " ")" = ".github/workflows/bancos-navegador.yml tests/BancosDeNavegadorEnCiTest.php "'` → exit 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh bancos-disparo final 'test -z "$(git status --porcelain --untracked-files=all -- . ":!.superpowers")"'` → exit 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh bancos-disparo final 'python3 -c "import re,sys; t=open(\".superpowers/minimax/bancos-disparo/verificacion.txt\").read(); sys.exit(1 if re.search(r\"^\\s*Tests:.*\\(0 assertions\\)\", t, re.M) else 0)"'` → exit 0.
- **Remota.** La corre el arquitecto después del push y del PR a develop, **sin lanzar nada a mano**: el PR toca
  `.github/workflows/bancos-navegador.yml`, así que los bancos tienen que dispararse solos. Eso es justo lo que el
  carril tiene que probar.
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh bancos-disparo final 'bash /home/cesar/Dev/reports/personal/hefesto-laravel-ui-scripts/bancos-disparo-remota.sh'`
  → `BANCOS-DISPARO REMOTA OK`. El script vive en el Xeon, fuera del repo (Codex no lo ve desde su sandbox). Exige:
  - exactamente un PR abierto de la rama hacia `develop`;
  - `final-remoto.sh` en OK: `headRefOid = HEAD`, que el PR no venga de un fork, y «Bancos de navegador» una sola vez y
    en el bucket `pass`. Un job saltado queda en `skipping` y falla;
  - un run de `bancos-navegador.yml` con evento `pull_request`, no `workflow_dispatch`, sobre HEAD y en `success`: es la
    prueba de que el disparo fue automático.

  Si cae por el flake conocido de `BotonEstadosNavegadorTest`, se relanza ese job una
  sola vez.

## Criterios de aceptación

- `paths` contiene `.github/workflows/**` y ya no contiene la ruta suelta de `bancos-navegador.yml`.
- El filtro se conserva: no contiene `**`, `tests/**`, `docs/**` ni `**/*.md`.
- Un solo commit con los dos archivos. Ningún `(0 assertions)`.

## Prohibiciones

- No tocar `ci.yml`, `vendor/`, `composer.*`, la skill ni los hooks. No leer `.env`. No subir `CARGA_MAX`.
- Nunca `--no-verify`, `SKIP_PREPUSH_TESTS` ni `HUMAN_OVERRIDE`.

## Fuera de alcance

- La protección de rama del repo, que es configuración y no código.
- Los runners hospedados y `COMPOSER_GH_TOKEN`, que van en su propio carril.
- Estabilizar `BotonEstadosNavegadorTest`.
- **Riesgo declarado, preexistente (objeción 7 de la crítica de Codex).** En `pull_request` GitHub corre la versión del
  workflow que trae el PR, y el job entrega `HEFESTO_READ_TOKEN` a `composer install` (`bancos-navegador.yml:99-102`).
  Este carril no amplía esa exposición: `paths` decide cuándo corre el job, no con qué permisos. El job solo corre en
  ramas del mismo repo (`:69`), así que desde un fork no hay secretos, y quien puede empujar una rama interna ya tiene
  escritura en el repo. Separar el job con secreto en un workflow protegido es otro carril y lo decide el coordinador.

PLAN_LISTO
