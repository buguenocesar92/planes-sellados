# Reporte inv-ci-rapido-r2

## Ronda 2

Se corrigieron únicamente las objeciones 1 a 4 de la revisión:

- `cambios-por-ruta.sh` calcula el veredicto y los avisos antes de una única escritura final de `e2e=...`.
- `FiltrosPorRutaDelCiTest.php` cubre la matriz completa de `ci-listo.sh`, incluidos códigos de salida, líneas de éxito, saltos y errores.
- El candado E2E extrae `EXENTOS_DE_E2E` del script y recorre recursivamente los TypeScript de E2E y los `playwright.config.*`, ignorando comentarios.
- Ambos filtros comprueban que ninguna ruta no vacía de `FAKE_CAMBIOS` aparece en stdout ni stderr.

Commit de implementación: `1d75e5d`. Hooks activos; no se omitió ningún hook.

Verificaciones:

- Tarea 1 `--rojo`: el comando interno pasó y `verificar.sh` lo rechazó como rojo esperado.
- Tarea 1 verde: OK; `shellcheck` y 40 tests de `FiltrosPorRutaDelCiTest` (416 aserciones).
- Tarea 2 verde: OK; 110 tests (1039 aserciones), Pint y `lint-workflows` (`rc=0`).
- Tarea 3 verde: OK; 3 tests (605 aserciones), lint PHP y Pint.
- Final `red-team-fuzzer .`: OK; 0 hallazgos altos, 1 medio informado por el escáner.
- Final `universal-pattern-detector --with-semgrep .`: OK; código 0, sin hallazgos.

## Respuesta del arquitecto a revision-2 (4-dic)
1. `.superpowers/minimax/**` (plan, crítica, reporte, verificación) son artefactos obligatorios del flujo de la skill y los escribe el arquitecto, no el constructor. `comprobar-entrega.sh` los excluye de las reglas de código. No son implementación y no se sacan del diff.
2. `universal-pattern-detector --with-semgrep` en modo semgrep no analiza `tests/` ni `*.sh` (lista de exclusión de la herramienta: `tests/`, `database/migrations/`, etc.). La corrida de la misma entrega sin semgrep, en `verificacion.txt` del r2, analizó «diff contra c1eb2cd · 162 archivos»: 0 ALTO y 1 MEDIO preexistente (`ElementosAcotadosPorAmbitoTest.php:190`, `withoutMiddleware` en un test). Los `tools/ci/*.sh` pasan por `shellcheck` en cada verificación y por `red-team-fuzzer .` (salida 0).
3. Candado de deriva de E2E: no quitar los comentarios en línea lo hace MÁS estricto. Un prefijo exento dentro de un comentario hace fallar el test (falsa alarma), nunca lo deja pasar. El plan pide ignorar las líneas de comentario y eso se cumple. Un parser con tokens de TS queda fuera de alcance.
4. PENDIENTE explícito, como pide el plan: el PR borrador que toque solo `tests/Unit/` (Playwright `skipping`, Pest acotado y «CI listo» `pass`) solo puede correrse con el filtro ya en develop, y este PR no se fusiona hasta que inventario esté en producción. Comando: `GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr checks <N> -R Graneros-Municipalidad/inventario-graneros`.
Evidencia del PR real (#18, toca `ci.yml`, corre todo): 7/7 checks `pass`, con «CI listo» incluido. Medición después: run 47267129921, 6 min en total, Pint + Pest 3 min, Playwright 6 min, Trivy 0. La medición antes está en `../inv-ci-rapido/verificacion.txt`: 6, 8 y 17 min.
