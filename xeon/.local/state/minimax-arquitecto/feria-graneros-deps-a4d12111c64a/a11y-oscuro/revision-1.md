**Revisión ronda 1 — `a11y-oscuro`: sin ítems de cambio.**

Contrasté el diff, el commit, el vendor instalado y la evidencia contra el plan sellado.

- **Tarea 1 — cumplida.**
  - `tests/Unit/ClaveDeTemaDelPanelEnE2eTest.php` es idéntico al del plan.
  - `e2e/tests/accesibilidad.spec.ts` tiene la constante `CLAVE_TEMA_FILAMENT` bajo `NORMAS`, el `fijarModo` nuevo con la clave como argumento de `addInitScript`, y los dos comentarios pedidos. `NORMAS`, el filtro de impacto, la guarda de modo y la lista de pantallas no se tocaron.
  - El vendor confirma la clave: `vendor/filament/filament/resources/views/components/layout/base.blade.php:113-114` lee `filament:theme:mode`, con una sola asignación `window.theme = localStorage.getItem(…)`. El candado compara contra el dato real.
- **Alcance — limpio.** Un solo commit (`ed3b858`) con exactamente los dos archivos del plan, mensaje en español y sin atribución a IA. Nada de CSS, `public/`, panel provider ni configuración de Playwright.
- **Tests — prueban el comportamiento.**
  - El rojo falla en los tres tests por las razones que anticipa el plan; el verde da 3 passed.
  - El E2E da 16 passed, con los cuatro tests de modo oscuro en verde.
  - `salida/medida.json` muestra `esOscuro: true` y cero violaciones en las cuatro pantallas en oscuro: el modo oscuro se midió de verdad, no pasó por omisión.
  - Los números de línea de `spec.log` (172, 202, 225…) coinciden con el spec editado.
- **Verificación — completa.** Están las cuatro líneas de la Tarea 1 y las siete del Final, cada una con su último bloque en `exit=0`. Los escáneres no reportan hallazgos altos; los medios y bajos son de assets publicados de Filament en `public/js/filament/**`, ajenos a este diff.
- **Seguridad — sin hallazgos.** El cambio es un spec E2E y un test estático que lee archivos de ruta fija; no hay entrada de usuario, red ni secretos.

Observaciones que no bloquean, para el arquitecto:

1. **Primera corrida del E2E con `exit=18`.** Playwright no instaló chromium en Ubuntu 26.04 y el constructor reintentó en vez de parar como pide la «regla de parada por montaje». No encontré `reporte.md` que explique qué hizo entre ambas corridas. El script `e2e-accesibilidad.sh` sigue coincidiendo con lo que describe el plan, y ni el spec ni la configuración de Playwright aparecen en el diff, así que el arreglo parece haber sido de entorno. La prohibición de fondo (no editar para hacerlo pasar) se respetó.
2. **El script deja trabajadores vivos.** El primer `pgrep` dio `exit=1` con cinco procesos en el puerto 18231; el bloque repetido da `exit=0`, presumiblemente tras el remedio manual del plan. La causa probable es que `limpiar()` en `.superpowers/minimax/a11y-oscuro/e2e-accesibilidad.sh:21` busca `php -S` y el binario real es `php8.4 -S`. Es un defecto del script del arquitecto, no del diff; conviene corregir el patrón si se reutiliza.
3. **Suite Unit con 26 fallos.** `comparar-unit.sh` reporta «sin fallos nuevos frente a develop»; son los previos de la base, que el plan deja fuera de alcance.

VEREDICTO: APROBADO
