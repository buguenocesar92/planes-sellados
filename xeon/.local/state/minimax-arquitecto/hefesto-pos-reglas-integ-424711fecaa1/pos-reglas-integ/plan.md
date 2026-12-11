# Plan pos-reglas-integ: revisión de integración de #196 contra develop

- **Repo y PR:** `hefesto-scaffold`, PR #196 (`feature/pos-reglas` → `develop`), head `69a594c7cee5d2566835a82a36052d81a5e2323f`.
- **Base del slug = merge-base con `origin/develop`:** `098282d4303f7cc25fa9de170d1d53e6ffe7e852` (behind_by=0). El diff que se revisa, `098282d4..69a594c7`, es exactamente el diff del PR: 38 archivos y 2143 líneas agregadas, todas en `presets/modulos/pos/` y `tests/Generador/Modulos/Pos/`.
- **Por qué existe este carril:**
  - El código ya fue aprobado en `pos-reglas-r3`, con base `e7644b23`. La ronda 1 la revisó Opus y la ronda 2 sonnet; confirmó Opus.
  - El constructor desde r2 fue sonnet. Constructor, revisores y confirmador son todos de Anthropic.
  - Es zona sensible (dinero, cuadratura, fiado, topes). Falta la mirada de otra casa sobre el diff completo e integrado con develop.
  - **No se construye nada:** es solo revisión. Revisa **Codex** (GPT).
- **Excepción vigente**, autorizada por César el 4-dic: Copilot devuelve 402 (cuota mensual) y Gemini no tiene cuota. Hasta el 8-dic basta con la aprobación de una casa distinta a la del constructor. La confirmación con Gemini queda pendiente para cuando vuelva.
- **Crítica del plan:** agy sin sesión, 4-dic. Este plan no tiene tareas de construcción, así que se sella con `ARQ_CRITICA_PLAN=0`.

## Diagnóstico

- La spec es `docs/superpowers/specs/2026-12-01-modulo-pos-design.md` (rama de #177): §4 reglas, §5 máquinas, §8 importador, §10 bitácora.
- El plan detallado de lo construido es `pos-reglas-r3` (`.superpowers/minimax/pos-reglas-r3/plan.md` del worktree `~/ai-worktrees/hefesto-pos-reglas`). Su alcance:
  - reglas puras sin base de datos, con toda la aritmética de dinero en `packages/hefesto-php/src/Chile/Checkout.php`;
  - las tres máquinas `venta-pos`, `sesion-caja-pos` y `devolucion-pos`, con `emitEvent: null` en `emitir` y `anular`;
  - el mapeo de origen del importador.
- Codex ya hizo una crítica post hoc de este carril el 4-dic. Sus objeciones de desborde y de orden de validación se atienden en `pos-reglas-endurecer-r2` (#224, borrador), que **va después** de #196. La revisión de integración no las repite: verifica que #196 por sí solo sea correcto y seguro para entrar a develop.
- **Integración con develop:** el merge `69a594c7` trajo `098282d4` (#225, arreglo de `FilamentMapper:126` con PHPStan 2.4). El CI remoto de #196 sobre `69a594c7` quedó todo en pass o skipping, y está registrado en `pos-reglas-r3` como final, con exit 0.

## Qué debe mirar el revisor

1. Todo cálculo de dinero pasa por `Checkout` (`lineTotal`, `portion`, `changeDue`). No hay `float`, `round()` ni división de enteros sin `Checkout` en `presets/modulos/pos/src/Reglas`.
2. Los mensajes de error de las reglas son los de la spec §4 («Pago insuficiente», «La suma de los pagos debe ser igual al total», «Se excede el límite de crédito», «Importe inválido», «No ingrese el número de la tarjeta», …), y no filtran datos del pago.
3. Las máquinas validan contra el esquema `hefesto.statemachine/v1`. Los guards (`fuera_de_umbral`, `misma_sesion`, `con_autorizacion`, `queda_pendiente`) y los roles calzan con la spec §5.
4. El importador (`Importacion/Origen`) no confía en el payload: montos enteros validados, sin `eval` ni deserialización insegura, sin rutas de archivo que vengan del payload.
5. Los tests de `tests/Generador/Modulos/Pos` prueban lo que dicen. Ninguno está marcado `skip` o `todo`, ni tiene 0 aserciones.
6. El merge con develop no dejó conflictos mal resueltos (`CHANGELOG.md` fuera del diff del PR).

## Fuera de alcance

- Construir o cambiar código. Si el revisor pide cambios, se abre un carril nuevo; este plan no se edita.
- Las objeciones ya cubiertas por #224 (sumas sin desborde en `CuadraturaDeOrigen`, orden de validación en `Fiado` y `TopePorMedio`). Si el revisor las vuelve a encontrar, las anota como «cubiertas por #224» y no bloquea por ellas.
- Si `verificacion.txt` tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Patrones de diseño (Refactoring Guru)

**No.** Es una revisión sin construcción: no se introduce diseño nuevo.

## Sello de crítica externa

El crítico directo `agy2` (`gemini-4-neon-high`) respondió el 11-dic-2026 con
veredicto **NO APROBADO**, señalando que el plan de integración contiene
verificaciones obsoletas o frágiles (en particular el `;` de la verificación
final, el alcance declarado y referencias temporales a `origin/develop`/PR).
Se sella con `ARQ_CRITICA_PLAN=0` porque este carril constructor debe aplicar la
revisión-1 ya emitida y no puede replanificar ni ampliar el alcance sellado;
las objeciones del crítico quedan registradas para el carril de revisión del
plan, no como cambios de producto en este carril.

## Tarea 1: el diff integrado pasa el CI completo

Test de aceptación: los tests del módulo POS ya commiteados en `tests/Generador/Modulos/Pos/` (Pest con `--fail-on-incomplete --fail-on-skipped` en el job «Pint + Pest»), más PHPStan 8 y los proyectos generados en MariaDB y PostgreSQL. Corren en GitHub, no en el Xeon (regla del 2-dic).

**Verificación** (con HEAD = `69a594c7`):

`bash $S/verificar.sh pos-reglas-integ 1 'test "$(git rev-parse HEAD)" = 69a594c7cee5d2566835a82a36052d81a5e2323f && test "$(gh pr view 196 -R Hefesto-spa/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && test "$(git merge-base HEAD origin/develop)" = 098282d4303f7cc25fa9de170d1d53e6ffe7e852 && test "$(git rev-list --count HEAD..origin/develop)" = 0 && b="$(gh pr checks 196 -R Hefesto-spa/hefesto-scaffold --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping" && for j in "Pint + Pest" "Proyecto generado (mariadb, stan + test)" "Proyecto generado (postgres, stan + test)" "Secretos (gitleaks)" "Trivy (vulnerabilidades)" "Política de workflows"; do test "$(gh pr checks 196 -R Hefesto-spa/hefesto-scaffold --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'`

## Verificación final

- El mismo comando con `final`.
- `bash $S/verificar.sh pos-reglas-integ final 'red-team-fuzzer . --base 098282d4303f7cc25fa9de170d1d53e6ffe7e852; universal-pattern-detector --with-semgrep . --base 098282d4303f7cc25fa9de170d1d53e6ffe7e852'`

PLAN_LISTO
