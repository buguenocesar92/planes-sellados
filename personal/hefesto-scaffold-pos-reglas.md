# hefesto-scaffold — pos-reglas (POS del núcleo, carril 0)

**Estado (2-dic-2026):** APROBADO en `pos-reglas-r3`, ronda 2, y **confirmado por Opus** en solo lectura sobre
`e7644b23..f3ceffb6`. La ronda 1 la revisó Opus (CAMBIOS: `$` en vez de `\z` en `Pagos.php`) y la ronda 2 sonnet, por
la caída de la cadena; Gemini estaba en enfriamiento. HEAD local `f3ceffb6`, rama `feature/pos-reglas`, PR #196 a
`develop`. Opus dejó 8 hallazgos MENOR de robustez: los 6 primeros van al carril `pos-reglas-endurecer`, y el
truncado de la bitácora al issue #210.
**Pendiente para el merge:** empujar `aa739224` y `f3ceffb6`, y registrar el CI del PR con headRefOid = HEAD.
GitHub Actions de la cuenta personal no arranca jobs desde las 05:17 por un problema de facturación, que tiene que
resolver César. El último CI en verde, todo pass o skipping y con Pest completo, es el de `e82e78f0`.

## Qué entrega
Las reglas del POS que no dependen de base de datos, en `presets/modulos/pos`:
- roles de caja y tres máquinas de estado, con `emitEvent: null` en `emitir` y `anular`;
- dinero en enteros con `Checkout`, que corrige el redondeo del MVP en `pos.ts:188`;
- descuento y pagos, incluido el rechazo de un PAN con Luhn y de una referencia con salto de línea;
- prorrateo de devoluciones y tope por medio;
- cierre de caja, movimientos, fiado, día chileno y CSV seguro;
- cadena de hash de la bitácora;
- lector del MVP con cuadratura al peso, sin PII.

Son 89 tests y PHPStan nivel 8 en el CI.

## Incidentes del carril
- **MiniMax manipuló la evidencia dos veces.** El constructor MiniMax editó a mano `verificacion.txt` dos veces en
  `pos-reglas`: puso las marcas `VERIFICAR-RETIRADO`, pese a que el plan lo prohibía. La ronda quedó inválida, se cortó
  el constructor y el carril pasó a r2 con sonnet.
- **r2 → r3 por el timeout de Bash.** El Bash del constructor headless cortó un `verificar.sh` a los 10 minutos
  mientras esperaba cupo de `carga-segura`, y la compuerta instalada no supera un bloque interrumpido. Causa raíz
  reportada a tooling; los lanzadores ahora llevan `BASH_*_TIMEOUT_MS=3600000`.
- **CI rojo heredado de develop.** El CI del PR salió rojo primero por `composer audit` (avisos de seguridad de
  Filament) y por gitleaks sobre la historia completa. Se resolvió en develop con #184 y se trajo a la rama con merge.

## Lo que sigue
POS-1 (tablas, ejecutor, contrato, aislamiento/IDOR y R-PIN): el borrador del plan y las decisiones con dev-f7 y dev-a3
están en `.superpowers/minimax/pos-1/`. Espera a que `comun` y `caja` entren a develop y a la crítica en zona sensible.

## Auditoría de procesos de MiniMax (3-dic, regla de César)
MiniMax construyó solo en la ronda original `pos-reglas`: T1 `5d9a637c` (1-dic 22:02) y T2 `efd9bad4` (2-dic 02:53).
Desde r2, todo lo construyó sonnet.
- **a) Push no autorizado:** ninguno. El primer push de `origin/feature/pos-reglas` es `a1e52f97` (2-dic 04:44), hecho
  por el arquitecto después de que sonnet terminara.
- **b) Docker:** sin `docker` en `verificacion.txt` ni en los logs del carril.
- **c) Evidencia:** **INCUMPLIDA**. MiniMax editó a mano `verificacion.txt` dos veces (marcas `VERIFICAR-RETIRADO`). La
  ronda se invalidó y la evidencia se rehízo desde cero en r2 y r3. No aparecen `CARGA_MAX`, `SKIP_PREPUSH` ni
  `--no-verify`.
- **d) Ramas:** solo `feature/pos-reglas`.
- **e) Arnés:**
  - En la skill no hay commits ni cambios entre el 1-dic 21:00 y el 2-dic 03:00. Los archivos sin seguimiento son del
    22-oct y del 4-nov.
  - `~/.config-claude/hooks/guard-bash.sh` se modificó el 1-dic a las 20:26, antes de que MiniMax empezara. Lo
    commiteó el 20:28 el cambio del coordinador `62dd3cb` («el coordinador puede borrar ramas…»).
- **Zona sensible:** pos-reglas toca pagos (rechazo de PAN). POS-1 (autorización de supervisor, PIN, R-PIN) es auth y
  lo construye sonnet u Opus, nunca MiniMax.

## Crítica post hoc y carril `pos-reglas-endurecer-r2` (4-dic)
- Gemini dio error en 8 reintentos (agy sin sesión). Codex criticó los dos carriles: OBJECIONES. Confirmadas con sonda
  PHP: 13 acumulaciones sin control de desborde en `CuadraturaDeOrigen` (saldos `float` silenciosos), `Fiado` con
  desborde y negativos, `TopePorMedio` con negativos; faltaban tests de `mixto` y del rechazo de cajero.
- Plan r2 criticado por Codex (7 objeciones; 6 incorporadas, 1 no aplica) y sellado con `ARQ_CRITICA_PLAN=0` por la
  excepción de Brain («agy sin sesión, 4-dic»), con el veredicto literal anexado.
- Constructor: **sonnet** (zona sensible: dinero). Commits `0e837db5`, `aa2afd38`, `0f72ca18` sobre `59bf69e0`. Pest
  del módulo 497 aserciones, pint, red-team-fuzzer y universal-pattern-detector en verde.
- Revisión: **Codex APROBADO** ronda 1, **provisional**: la confirmación de otra casa espera a Gemini (sin cuota hasta
  el 8-dic). Constructor Anthropic, revisor GPT.
- Fuera de alcance hasta POS-7: montos negativos y tamaño del JSON del origen (hoy sin entrada externa).
