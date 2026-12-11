# Plan: residuales de la verificación adversarial (venta-puestos, 2026-10-29)

## Diagnóstico
Verificación adversarial sobre el slug `s1s2-hallazgos-codex-2026-10-29` (tests de ataque en `/tmp/claude-1000/-home-cesar-Dev/09acec04-772c-4e99-8bc1-27a0f4c55a2c/scratchpad/adv-venta/adv.rules.test.js`, casos A5, A6 y B1; reutilízalos).
1. MEDIA-BAJA `app/firestore.rules:231-241`: con ticket, `update {estado:'disponible'}` conserva la venta; luego `esVentaNueva` (`:111-114`) permite volver a `vendido` con la misma venta ajena y `vendedorUid` propio. En el estado intermedio (no vendido pero con venta) cualquier operador modifica la venta sin ticket (`tocaVentaHecha` solo mira `estado == 'vendido'`).
2. BAJA `app/firestore.rules:145` y `:134-142`: la ventana de `config/dia` admite `hasta` hasta `desde + 26h`, y en la hora de cambio UTC-3/UTC-4 un admin puede abrir la jornada con la fecha de ayer o de mañana.

## Tarea 1 (PROVISIONAL): sin estado intermedio con venta
- Tests primero en `app/tests/reglas/` (rojo): A5 (con ticket, `estado:'disponible'` conservando `venta` → `assertFails`), A6 (sin ticket, modificar `venta` de un puesto no vendido que aún la tiene → `assertFails`); un puesto que deja de estar vendido con `venta: null` en la misma escritura y con ticket → `assertSucceeds`; los flujos de anulación existentes siguen verdes.
- Regla: toda escritura cuyo `estado` resultante no sea `'vendido'` exige `venta == null` (o ausente) en el resultado; y toda modificación de `venta` de un doc que ya tiene `venta` no nula exige ticket, sin importar `estado`. Ajusta el cliente de anulación si hoy no limpia `venta` en la misma escritura.

## Tarea 2 (PROVISIONAL): la jornada no excede su día
- Tests primero: `hasta` posterior al fin del día local de `fecha` → escritura de `config/dia` falla; jornada con `fecha` distinta de la fecha local de `desde` → falla; jornada normal (desde ahora hasta fin del día local) → OK.
- Regla de escritura de `config/dia`: `fecha` debe ser igual a la fecha local de `desde` y `hasta` debe caer dentro del mismo día local (comprueba con ambos desfases −3h/−4h, exigiendo que AMBOS den `fecha` para `desde` y para `hasta - 1s`, o la alternativa más estricta que justifiques por escrito; prefiere rechazar una apertura en la hora ambigua antes que aceptar dos fechas). Elimina la tolerancia `desde + 26h` de la regla de venta o redúcela a lo que exige la nueva escritura. El cliente (`app/src/lib/jornadaDia.js`) debe producir siempre una jornada válida; si la hora es ambigua, mensaje claro.

## Tarea 3: verificación
Igual que la Tarea 7 del plan `s1s2-hallazgos-codex-2026-10-29` (emulador en 8396 si 8380 está ocupado; nunca 8181), más los tests de ataque de la carpeta indicada copiados temporalmente y borrados después. Salidas a `verificacion.txt` con `tee -a` y `echo "EXIT=$?"`. Commits por tarea, `git commit --only`, en español, PROVISIONAL si toca reglas, sin atribución a IA.

## Fuera de alcance
Duplicados de `puestos` en reglas, códigos sin feria (no autorizan nada), migraciones en producción, publicar, `.github/workflows/`.

PLAN_LISTO
