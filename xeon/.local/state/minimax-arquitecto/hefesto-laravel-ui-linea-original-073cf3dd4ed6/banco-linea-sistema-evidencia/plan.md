# banco-linea-sistema-evidencia — revisión de Claude sobre #25 (banco de ui-sistema); este slug solo registra evidencia

Repo `hefesto-laravel-ui`, rama `feature/claude-kit-linea-original`, PR #25. **Base: `4a9bf5b`. Cabeza revisada:
`3a48d67`.** No es zona sensible: solo cambian pruebas.

## Por qué existe este slug (autorizado por dev-8e el 4-dic)

`banco-linea-sistema` construyó `3a48d67` (Codex, opción B). Su `revisar` devolvió CAMBIOS de forma mecánica
(`revision-1.md`: «Verificación en rojo (tarea final)») por un **defecto del plan**, no del código. Lo explica
`.superpowers/minimax/banco-linea-sistema/notas.md`:

- El final remoto literal buscaba `RECORRIDOS chromium 52` en el log de Actions. Pest imprime la salida del banco
  (`$salida`) solo cuando el test falla, y con el test en verde esa línea nunca llega al log. El comando sale 1 aunque
  el código esté bien.
- El conteo exacto sí quedó probado. Dentro del test del banco real, `3a48d67` agrega
  `expect($salida)->toContain("RECORRIDOS {$motor} {$esperados}")`, con `['chromium' => 52, 'firefox' => 24]`. Ese
  test pasó en el run 47302946514 (`✓ it en Chromium y Firefox: tema que gana…`, `Tests: 586 passed`, con
  `--fail-on-skipped`).

**Qué cambia en el comando:** el texto que el final remoto busca en el log es el **nombre del test** del banco real, en
vez de `RECORRIDOS chromium 52`. Las otras condiciones de `final-remoto.sh` siguen igual:
- `headRefOid = HEAD`;
- `isCrossRepository = false`;
- «Bancos de navegador» exactamente una vez y en `pass`;
- «Pint + PHPStan + Pest» en `pass`;
- el run de `bancos-navegador.yml` con `headSha = HEAD`.

Si el test pasa, también pasó su aserción `RECORRIDOS`. Además, `final-remoto.sh` tenía un falso «no contiene» por
SIGPIPE con `pipefail`, ya corregido (el script está fuera del repo).

Este slug **no construye nada ni cambia ningún archivo**. Su diff es `4a9bf5b..3a48d67`. Revisa **Claude**
(`ARQUITECTO_CADENA=claude,claude-api`): construyó Codex y Gemini necesita el login de César. Se sella **sin crítica**
(`ARQ_CRITICA_PLAN=0`) por autorización de dev-8e: es un slug solo de evidencia sobre un plan que ya criticó Codex
(`banco-linea-sistema/critica-codex.txt`, 5 objeciones incorporadas). Para sellar con base `4a9bf5b`, el arquitecto
desprende el worktree en `4a9bf5b` (árbol limpio) y vuelve a la rama justo después. No se edita `base.txt`.

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Datos de cliente: no

El banco es sintético: componentes del kit con textos inventados.

## Diagnóstico (lo que el revisor tiene que juzgar)

1. **Chromium 159 trata «no-preference» como «light».** El diagnóstico en CI (run 47281812791) dio
   `emulado=no-preference dark=False light=True no-preference=False`. El CSS (`resources/css/hefesto-ui.css:208`) es
   correcto y no se toca.
2. **El cambio, en `tests/navegador/linea-original.py`:**
   - `ESPERADO["ui-sistema"]` queda solo con `light` y `dark`;
   - un comentario explica el porqué, y el docstring también;
   - en el bucle de esquemas, la primera línea es `if esquema not in ESPERADO[nombre]: continue`;
   - un contador imprime `RECORRIDOS <motor> <n>`.
3. **El cambio, en `tests/LineaOriginalNavegadorTest.php`:**
   - un candado estático que compara las claves exactas de las 9 páginas y la posición del salto;
   - en el banco real, el conteo exacto: 52 en Chromium y 24 en Firefox.

## Patrones de diseño (Refactoring Guru)

No aplica: este slug no agrega código.

## Tarea 1 — Verde de no regresión de los candados sobre la cabeza `3a48d67`

Evidencia ya registrada en `banco-linea-sistema/verificacion.txt`: el rojo del candado (`1 failed`) y los cuatro
verdes de la Tarea 1.

Verde sobre la cabeza (lo corre el arquitecto, sin constructor):

`bash $S/verificar.sh banco-linea-sistema-evidencia 1 'set -o pipefail; vendor/bin/pest tests/LineaOriginalNavegadorTest.php --filter="candado estático|genera el banco" --colors=never --fail-on-incomplete --fail-on-skipped | command grep -E "Tests: +4 passed"'`
→ 0.

## Verificación final

- `bash $S/verificar.sh banco-linea-sistema-evidencia final 'vendor/bin/phpstan analyse --memory-limit=2G --no-progress'` → 0.
- `bash $S/verificar.sh banco-linea-sistema-evidencia final 'red-team-fuzzer .'` → 0.
- `bash $S/verificar.sh banco-linea-sistema-evidencia final 'universal-pattern-detector --with-semgrep .'` → 0.
- `bash $S/verificar.sh banco-linea-sistema-evidencia final 'git diff --quiet HEAD && test "$(git rev-parse --short=7 HEAD)" = 3a48d67'` → 0.
- `bash $S/verificar.sh banco-linea-sistema-evidencia final 'bash /home/cesar/Dev/reports/personal/hefesto-laravel-ui-scripts/final-remoto.sh 25 feature/claude-kit-linea-original "it en Chromium y Firefox: tema que gana, contraste en el render"'`
  → `FINAL-REMOTO OK`.

**Antes de pedir el merge a dev-8e:**
- `behind_by=0` contra `develop`;
- los dos jobs en `pass` por nombre;
- `workflow-token-sha` ya en `develop`, porque trae `--fail-on-incomplete` (compuerta de merge).

## Criterios de aceptación

- `revisar` con Claude da APROBADO (fuera de zona sensible, es definitivo).
- Verdes y final en 0; ningún `(0 assertions)`.

## Fuera de alcance

- Cualquier cambio de código o de tests.
- `.github/`: lo llevan `workflow-token-sha` y el carril de runners hospedados.

PLAN_LISTO
