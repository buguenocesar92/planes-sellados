El agente sigue comparando los tests, el fixture y las máquinas contra el plan. De lo que ya revisé, hay un hallazgo: en `Pagos.php:165` la regla de la referencia usa `$` en vez de `\z`. Cuando llegue el resultado del agente cierro la revisión.

## Revisión de pos-reglas-r3, ronda 1

Hay que corregir una cosa antes de aprobar: la validación de la referencia de pago no sigue el ancla que fija el plan.

**Lo que está bien:**
- **Tests:** los seis archivos son copia literal del plan. La única diferencia es el formato que aplicó pint en tres closures de `OrigenDelMvpTest.php`.
- **Fixture y máquinas:** el fixture y las tres máquinas de estado son idénticos al plan. `emitEvent` es `null` en `emitir` y `anular`, y `caja.cerrada` está en `cerrar`.
- **Alcance:** el diff no toca nada fuera de lo previsto. Solo cambia `presets/modulos/pos/**`, `tests/Generador/Modulos/Pos/**`, `phpstan.neon` (entre las marcas, solo `Chile` y `Core`), `CHANGELOG.md` y los planes. No hay cambios en `packages/`, `core-rs/` ni `schemas/`, y tampoco tablas, `env()` ni `@phpstan-ignore`.
- **Sin redondeo propio:** el único `round(` del módulo está en `CuadraturaDeOrigen.php:210` y solo convierte cantidades a milésimas. No aparecen `floor`, `ceil`, `(float)` ni `floatval`.
- **`verificacion.txt`:**
  - Trae, en serie, el verde de las seis tareas y la verificación final: pest 86/86, pint, red-team-fuzzer sin hallazgos y universal-pattern-detector con 0 ALTO y 0 MEDIO. Los 5 BAJO no se siguen porque el plan ya decidió que no hace falta un patrón.
  - El paso del CI del PR #196 cerró con exit 0. Todos los checks quedaron en pass o skipping, y el ancla `headRefOid` = HEAD está en el comando.
  - No hay bloques abiertos. Los rojos no se exigen en r3, según «Por qué r3».
- **Seguridad:**
  - El CSV neutraliza `= + - @ \t \r` al inicio de cada celda.
  - Se rechaza una referencia que parezca número de tarjeta (pasa Luhn).
  - El informe de origen no lleva nombres, RUT ni textos libres.
  - La cadena de la bitácora compara con `hash_equals`.
  - Un hash anterior con `\n` al final no rompe la verificación: tiene que ser idéntico al anterior esperado.

**Cambios pedidos:**

1. `presets/modulos/pos/src/Reglas/Pagos.php:165`: la regla de la referencia usa `'/^[A-Za-z0-9]{4,12}$/'`. El plan (Tarea 2, «regla de referencia») exige `/^[A-Za-z0-9]{4,12}\z/`, y la razón es que `$` acepta un salto de línea final. Ahora mismo, con `Pagos::validar('tarjeta_externa', 1590, null, [['medio'=>'tarjeta_externa','monto'=>1590,'referencia'=>"AUT123\n"]])`, la referencia pasa y se guarda `"AUT123\n"` en el resumen, porque solo se quitan espacios y guiones. Hay que hacer dos cosas:
   - **Corrección:** reemplazar el patrón por `'/^[A-Za-z0-9]{4,12}\z/'`. Por coherencia, la línea 161 también debería pasar a `'/^\d{13,19}\z/'`.
   - **Test:** como los tests del plan son literales, el rojo de esta corrección se registra en el `reporte.md` de la tarea. Debe mostrar que `"AUT123\n"` lanza `Referencia inválida` antes y no después del cambio, y luego hay que repetir el verde de la Tarea 2 y la verificación final con `verificar.sh`.

**Detalles menores** (no bloquean, pero conviene corregirlos en el mismo commit):
- **README desactualizado:** en `presets/modulos/pos/README.md`, «Qué trae» dice que la bitácora y el lector del MVP son «tareas siguientes de este carril». Ya están implementados, así que hay que quitar ese paréntesis.
- **CHANGELOG incompleto:** la entrada de `CHANGELOG.md` describe solo la Tarea 1. Hay que sumar una línea con las reglas de las tareas 2 a 4, la cadena de la bitácora y el lector y cuadratura del MVP.

VEREDICTO: CAMBIOS
