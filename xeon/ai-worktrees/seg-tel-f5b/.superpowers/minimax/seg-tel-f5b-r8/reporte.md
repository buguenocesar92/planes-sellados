# Reporte seg-tel-f5b-r8 (ronda 2, tras revision-1)

## Tarea 1 — desborde de la tarjeta (punto 5): reproducido y corregido en su causa
Reproducido a 1440×900 con `php artisan telefonia:demo-transcripcion --segundos=12` (stack de worktree con
`docker run`, `E2E_CONTENEDOR=seg-f5b-app`). Medida (antes del arreglo): lista `ul` con alto 339 px y
`scrollHeight` 351 px; tarjeta `[data-llamada]` de 351 px. La tarjeta pasaba 12 px del borde inferior de su lista
y la lista la cortaba (sin su borde inferior), tal como en `escritorio-claro.png`.

Causa: el `li` de la tarjeta no podía ceder alto. La región de transcripción tenía `max-h-40` (160 px) pero ningún
camino flex `min-h-0` entre ella y el `ul`, así que el alto de la tarjeta (cabecera + estado + transcripción +
aviso + botón) era el de su contenido y la columna, acotada al alto de la ventana, la cortaba por scroll.
No era `min-h-0` de la sección ni del `ul` (esos cambios de la ronda 1 no hacían nada y se revirtieron a lo que había).

Arreglo: `li` en `flex flex-col` y, solo si tiene fragmentos, `min-h-0`; el bloque `[data-transcripcion]`
`flex min-h-0 flex-col`; la región `min-h-16 max-h-40`. Cuando la columna es baja, la región de transcripción
cede alto (su propio scroll ya existe) y la tarjeta cabe en la lista. Medida después: lista 339 = tarjeta 339,
región 100 px. Sin `overflow-hidden`.

## E2E del plan
`e2e/tests/consola-sala-llamada-1511.spec.ts`: usa `telefonia:demo-transcripcion` vía `enLaAplicacion()`;
comprueba `scrollWidth <= innerWidth` y que el `bottom` de la tarjeta no supere el de su `ul`.
Rojo registrado antes del arreglo (falla en el bottom) y verde después.

## Nota de entorno
Al empezar, la BD y el Redis de `seg-f5b-app` estaban podados; se levantaron `seg-f5b-db` y `seg-f5b-redis`
en la red `seg-f5b-net` (aislada de la de otros stacks).
