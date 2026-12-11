Revisión de la ronda 1 de `u1-endurece-a11y`: lo implementado cumple el plan sellado y no hay ítems de cambios.

**Cumplimiento por tarea**

- **Tarea 1:** la vista `preferencias-de-notificaciones.blade.php` es idéntica a `vista-propuesta.blade.php.txt`. El bloque «Preferencias» de `panel.css`, el `test.use` sin WebGL y los tres grupos de tests del spec coinciden con los archivos de referencia. `PanelCssAccesibleTest.php` trae los cuatro tests del plan tal cual. `app/Livewire/PreferenciasDeNotificaciones.php` no se tocó.
- **Tarea 2:** el bloque del anillo de foco en oscuro coincide con el propuesto y queda antes del de preferencias. No hay ninguna regla sin `.dark` que cambie el anillo. El test es el del plan.
- **Tarea 3:** el bloque del contorno de la ventana va entre los otros dos, así que `panel.css` termina en el mismo orden que `panel-css-propuesto.css.txt`. No se publicó ninguna vista de Filament ni se tocó el `tabindex`.

**Verificaciones (`verificacion.txt`, contrastado con el diff)**

Hay 18 bloques, todos con `inicio` y `fin`, con los comandos del plan en su orden. `CARGA_MAX` no aparece.

- **Rojos reales:**
  - Pest de la Tarea 1: 4 fallidos.
  - E2E de preferencias: 4 fallidos, con casillas de 13 px y sin `fi-checkbox-input`.
  - E2E del anillo: 2 fallidos, 2,32:1 en oscuro.
  - E2E de la campana vacía: 4 fallidos, foco sin indicador.
- **Verdes por tarea:** Pest con 24, 5 y 6 pasados; E2E con 5, 9 y 13 pasados; `tsc --noEmit` limpio.
- **Final:** Pest 182 pasados, PHPStan `[OK] No errors`, Pint `passed`, typecheck limpio y el archivo de accesibilidad entero con 29 pasados. Estas cifras coinciden con las del prototipo del arquitecto (13 y 29).
- **Escáneres:** `red-team-fuzzer` da 0 ALTO y `universal-pattern-detector` da 0 ALTO y 0 MEDIO, ambos con salida 0.

**Alcance, commits y seguridad**

- El diff toca solo los cuatro archivos previstos, sin dependencias nuevas ni cambios en `e2e.sh`, `pest.sh` o `AdminPanelProvider.php`.
- Son tres commits, uno por tarea, en español, con el porqué y sin atribución a IA.
- El cambio es CSS plano y Blade con salida escapada (`{{ }}`); no añade superficie de inyección, IDOR ni SSRF, ni secretos. `wire:change` queda también en las casillas deshabilitadas, como decidió el plan: el servidor sigue rechazando silenciar lo crítico y `CampanaDelPanelTest` pasa.

**Observaciones que no bloquean**

- `e2e/tests/accesibilidad.spec.ts:267-268` tiene dos líneas en blanco seguidas, porque el `.txt` de referencia empieza con una línea vacía. Es cosmético.
- El único MEDIO de `red-team-fuzzer` es `{!! $cuerpo !!}` en `resources/views/emails/aviso.blade.php:5`. Ese archivo no está en este diff: viene del carril U1 anterior y el escáner lo ve porque compara contra una base más antigua. Conviene confirmar en el cierre de rama que `$cuerpo` llega saneado.
- No comprobé el `git status` limpio ni que `u1-a11y-web` no siga corriendo: no hay comandos en esta revisión y el plan no los registra con `verificar.sh`.

VEREDICTO: APROBADO
