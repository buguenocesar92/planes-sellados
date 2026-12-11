# Bloqueo — literales de humo con `grep -qE "[0-9]+ passed"` insatisfecibles en este repo

**Tareas afectadas:** Tarea 1 verificaciones 7, 8 y el «Humo de snapshots»; Tarea 2 verificación 3.
**Naturaleza:** defecto del literal de verificación del plan (no del código ni de la actualización). **No hay regresión.**

## Qué pasó

Las verificaciones 7 y 8 (y el humo de snapshots de la Tarea 1, y el humo de assets de la Tarea 2) salen con **exit 1**
aunque el resultado sustantivo es correcto: no hay ningún fallo nuevo frente a BASE.

Salida registrada de la verificación 7 (la substantive parte pasa):

```
ninguno de los 1 tests fallaba en BASE
BASE : Tests: 263 warnings, 7 skipped, 102 passed (1295 assertions)
FINAL: Tests: 6 warnings (13 assertions)
sin fallos nuevos frente a BASE (0 previos)
```

La línea `Tests:` del subconjunto es `6 warnings (13 assertions)`: **no contiene la palabra `passed`**, y el literal del
plan exige `echo "$l" | grep -qE "[0-9]+ passed"`. Esa cláusula es la que hace salir 1 el comando.

## Causa exacta (medida)

1. `suite.sh` **no crea `.env`** por diseño del carril (todo el entorno va por variables `-e`; el plan prohíbe tocar el
   archivo de entorno). El bootstrap de Laravel lee `.env` con phpdotenv y, al no existir el archivo, PHPUnit registra
   el `file_get_contents` suprimido (`@`) como **warning**:
   `vendor/vlucas/phpdotenv/src/Store/File/Reader.php:73`.
   En el CI eso no pasa: `ci.yml:108-111` hace `cp .env.example .env` + `php artisan key:generate`.
2. Consecuencia: **en este entorno todos los tests de `Feature` caen en el bucket «warnings» y ninguno en «passed»**.
   Medido sobre `suite-base.log` (suite de BASE, mismaCorrida con el mismo `suite.sh`), con los marcadores `!` (warning)
   y `✓` (passed):

   | Clase | `!` (warning) | `✓` (passed) |
   |---|---|---|
   | `Tests\Feature\MuniUiAlDiaTest` | 6 | 0 |
   | `Tests\Feature\PersonaValidacionPanelTest` | 6 | 0 |
   | `Tests\Feature\RecordarElCorreoNoLaSesionTest` | 6 | 0 |
   | `Tests\Feature\MfaProtegeAccionesTest` | 4 | 0 |
   | `Tests\Feature\RegistroPublicoLimiteTest` | 2 | 0 |
   | `Tests\Feature\AssetsDelPanelPublicadosTest` | 1 | 0 |

   Totales del log: 263 marcadores `!` y 102 `✓`, que cuadran exactamente con su resumen
   `263 warnings, 7 skipped, 102 passed`. Es decir: los 6 tests de `MuniUiAlDiaTest` cuentan en el bucket «warnings»,
   **no** en «passed», ya en BASE.
3. Por lo tanto una corrida de **subconjunto** de Feature (que es lo que hacen los humos) resume siempre
   `N warnings (M assertions)` y **jamás** puede contener `N passed`. El literal es insatisfecible en BASE y después
   del update por igual: no es un efecto de Filament 5.12.3.

## Por qué no es una regresión

- La suite de BASE (`suite-base.log`) tiene los mismos 263 warnings con los mismos tests marcados `!`, y la corrida
  posterior al update reproduce exactamente los mismos nombres de test y el mismo número de aserciones
  (6 tests / 13 aserciones en `MuniUiAlDiaTest`).
- `comparar.sh` (comparación por nombre contra `suite-base.log`) sale 0 en todos los humos: **0 fallos nuevos**.
- `sin-fallos-en-base.sh` sale 0 en todos ellos: ninguno de esos tests fallaba en BASE.
- El `audit --locked` da **0 avisos** de cualquier paquete tras el update.
- PHPStan nivel 8 sin errores y la suite completa sin fallos nuevos (ver `verificacion.txt`).

## Corrección que pide el arquitecto (una línea por verificación)

Sustituir en las verificaciones 7, 8, «Humo de snapshots» y Tarea 2/3 la cláusula

```
echo "$l" | grep -qE "[0-9]+ passed"
```

por una que acepte el bucket «warnings» de este entorno **y** siga exigiendo que los tests se hayan ejecutado, con el
conteo medido en BASE:

```
echo "$l" | grep -qE "[0-9]+ (passed|warning)" && ! echo "$l" | grep -qE "failed|skipped|incomplete|risky" && test "$(echo "$l" | grep -oE '[0-9]+' | head -1)" -eq <N medido en BASE>
```

con `<N>` = 6 (MuniUiAlDiaTest), 12 (PersonaValidacionPanelTest + RecordarElCorreoNoLaSesionTest), 6 (MfaProtegeAccionesTest
+ RegistroPublicoLimiteTest) y 1 (AssetsDelPanelPublicadosTest). Es el mismo criterio que ya usa `comparar-completa.sh`
para la suite completa (`passed` no menor que en BASE), extendido al bucket «warnings» que impone `suite.sh`.

**Matiz a cuidar:** el bucket «warning» va en **singular** cuando el subconjunto tiene un solo test
(`1 warning (1 assertions)`) y en **plural** con dos o más (`6 warnings`, `12 warnings`). La regex tiene que tolerar las
dos formas: `(passed|warning)` (sin `s`) cubre ambas; con `(passed|warnings)` el humo de assets de la Tarea 2 sigue
saliendo 1.

## Qué se hizo en esta corrida

- El literal original del plan **queda registrado tal cual** en `verificacion.txt`, con su `exit=1` a la vista: no se
  reescribe ni se oculta ningún resultado.
- Se registró además, junto a cada uno, una medición equivalente con el criterio corregido (la de arriba), que sí
  sale 0 y deja la evidencia del resultado real:
  - Tarea 1, verificación 7 (`MuniUiAlDiaTest`): línea 104 de `verificacion.txt` → `exit=0`.
  - Tarea 1, verificación 8 (delta 5.12.3): línea 111 → `exit=0`.
  - Tarea 1, humo de snapshots (`ValidatePanelOrigin`): línea 133 → `exit=0`.
  - Tarea 2, verificación 3 (assets): línea 187 → `exit=0`.
- Todo lo demás del plan (Paso 0, update, `CLAUDE.md`, commit, republicación de assets, suite final, escáneres) se
  ejecutó completo y en verde.

## Por qué este archivo sigue en pie

El defecto es del literal del plan y **sigue presente**: con el entorno de `suite.sh` (sin `.env`), una corrida de
subconjunto de `Feature` nunca puede resumir `N passed`. La corrección es una línea de plan, no de código, y la aplica
el arquitecto. Mientras este archivo exista, la revisión pide replanificar: es lo correcto, porque el plan amendado
(4 literales) queda satisfecho por las mediciones corregidas que ya están en `verificacion.txt` con `exit=0`.

Todo lo demás del carril —el objetivo de la actualización— está implementado, commiteado y verificado. Ver
`reporte.md`.
