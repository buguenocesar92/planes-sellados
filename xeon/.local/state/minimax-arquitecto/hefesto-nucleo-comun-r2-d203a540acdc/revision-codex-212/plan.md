# Pedido de revisión de código — PR #212 (feature nucleo-comun), 4-dic

Revisión de otra casa, solo lectura. Cubre todo el código propio de la rama hasta 31e5cb19
(carriles nucleo-comun, r2, r3, r4, r5, r6 y r7). 8c5119a9 ya fue aprobado por Codex
(reporte hefesto-scaffold-nucleo-comun-r8) y queda fuera.

- Rango: `git diff a62d497aa966e27734c01b855bd912628aacaee0..31e5cb19 -- . ':!docs' ':!.superpowers'` (51 archivos, ~2370 líneas).
- Constructores: `minimax-construye.sh` (MiniMax; r7 registra MiniMax-M3). Codex no construyó estos commits,
  así que revisa como otra casa.
- Evidencia por carril: `.superpowers/minimax/nucleo-comun-r*/verificacion.txt` y `plan.md`.
- Spec: `docs/superpowers/specs/` (piezas comunes del núcleo, §1.0).

## Qué revisar
1. Aislamiento por tenant: ninguna consulta, idempotencia, outbox ni historial cruza tenants; el tenant de una fila
   existente no cambia (260940d4).
2. Dinero y Cantidad: aritmética entera, rangos, desbordes (70e8c67e).
3. Outbox: despacho solo tras commit, sin pérdida ni duplicado en rollback.
4. Índice ciego de PII cifrada: no filtra el valor, clave fuera del código, comparación en tiempo constante donde aplique.
5. Tests: que fallarían ante la regresión que nombran (sin falsos verdes por ->throws ni por autoload).
6. PHPStan nivel 8 y pint; seguridad (inyección, IDOR, mass assignment).

No objetes estilo. Por hallazgo: qué, archivo:línea, por qué, corrección.
Última línea exacta: REVISION: APROBADO o REVISION: CAMBIOS.
