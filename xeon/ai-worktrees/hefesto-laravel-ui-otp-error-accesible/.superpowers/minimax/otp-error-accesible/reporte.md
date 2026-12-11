# Reporte de construcción — `otp-error-accesible` (A4)

Repo: `hefesto-laravel-ui`. Rama: `bugfix/claude-otp-input-error-accesible` (base `origin/develop`).
Commit: `d418b71 fix(a11y): el otp-input nombra su grupo y comunica el error en texto`.

La tarea 1 del plan está completa: test rojo, implementación, suite verde y commit local.
No hubo bloqueo: el plan se implementó entero, sin necesitar replanificar.

## Qué se implementó

`resources/views/components/otp-input.blade.php`:

- Props nuevas y aditivas: `label` (por omisión «Código de verificación»), `labelHidden`,
  `hint` y `error`. Los componentes que ya lo usaban (`name`, `length`) no cambian.
- El contenedor pasa a ser `role="group"` con `aria-labelledby` a su etiqueta y
  `aria-describedby` encadenado (consumidor → ayuda → error). Sin error, ayuda ni
  descripción del consumidor, el atributo no se emite.
- `id` determinista: manda el del consumidor; si no viene, `hf-otp-` + `name` saneado
  (`pasos[0][codigo]` → `hf-otp-pasos-0-codigo-<hash>`), con el `name` intacto hacia el backend.
- Las casillas dicen su posición («Dígito 3 de 6»). Con error, todas llevan
  `aria-invalid="true"` y `hf-otp--error`; la primera además `aria-describedby` al mensaje.
- El error se escribe en texto (icono `aria-hidden` + texto, `--hf-danger-fg` sobre
  `--hf-danger-bg`) dentro de una región `role="status" aria-live="polite"` que existe
  desde el primer render, con el alto reservado.
- `enfocarPrimera()` enfoca la primera casilla: por `x-init` cuando aparece el nodo del
  error, y por el `$watch('value')` cuando el consumidor limpia el código tras un rechazo.
- La etiqueta, la fila de casillas (`display:flex;gap:9px;`) y la región viva quedan en un
  envoltorio en columna. `x-modelable`, el `<input type="hidden">`, el pegado, el retroceso
  y el `wire:model` del consumidor no cambian de comportamiento.

`CHANGELOG.md`: entrada en «Corregido» de la sección sin publicar.
`tests/OtpInputErrorAccesibleTest.php`: el test de aceptación del plan, copiado tal cual (11 pruebas).

## Tres decisiones que conviene que el arquitecto mire

1. **`this.$el` en vez de `this.$root`.** El plan (regla 5 y sus notas) propone
   `this.$root.dataset.hfOtpError`. Se implementó `this.$el.dataset.hfOtpError`: `$root` es
   la raíz del árbol Alpine, que en un sistema real no es este componente (el `x-data` del
   layout o del panel) y ahí el `dataset` no existiría, dejando el foco quieto en el segundo
   rechazo. `$el` es el elemento que lleva este `x-data`, que es el «contenedor» del que
   habla la propia regla. La cadena `hfOtpError` que busca el test se mantiene.

2. **La región viva quedó DENTRO del grupo, no al lado.** El `x-init` del `<span>` del error
   llama a `enfocarPrimera()`, que es un método del `x-data` del grupo: fuera de ese ámbito
   Alpine no lo resolvería. El envoltorio en columna sigue conteniendo etiqueta, casillas y
   región viva, como pide la regla 6. El `aria-describedby` del grupo puede apuntar a un
   descendiente sin problema.

3. **El borde de error se mantiene al enfocar, con `.hf-otp.hf-otp--error`.** Una regla
   `.hf-otp--error:focus` la rechazaba `tests/FocoVisibleTest.php` (toda regla `:focus` debe
   declarar su propio `outline`). Subir la especificidad a dos clases empata con
   `.hf-otp:focus` y le gana por orden, sin tocar el indicador de foco, que es el `outline`.
   Es lo que ya hace `input.blade.php`, donde el borde de error es inline y no lo pierde al
   enfocar. Medido en el navegador: la casilla enfocada conserva el borde de error y el
   `outline` de 3 px.

## Verificación

Todo queda en `verificacion.txt` con su código de salida real.

| Verificación | Resultado |
|---|---|
| `vendor/bin/pest tests/OtpInputErrorAccesibleTest.php` (rojo, antes del código) | exit 1 (10 de 11 en rojo) |
| `vendor/bin/pest tests/OtpInputErrorAccesibleTest.php` | exit 0 — 11 pruebas, 63 aserciones |
| `vendor/bin/pest` (suite completa) | exit 0 — 1435 pruebas, 30 saltadas, 7311 aserciones |
| `vendor/bin/phpstan analyse --memory-limit=2G --no-progress` | exit 0 — sin errores |
| `vendor/bin/pint --test` | exit 0 |
| `red-team-fuzzer .` (final) | exit 0 — 0 alto, 0 medio |
| `universal-pattern-detector --with-semgrep .` (final) | exit 0 — 0 alto, 0 medio, 0 bajo |

La suite completa falló una vez en medio (exit 1): `FocoVisibleTest` contra la regla
`.hf-otp--error:focus` de la primera versión. Se corrigió como se cuenta arriba y la corrida
posterior quedó en verde; el historial completo está en `verificacion.txt`.

## Comprobación en el navegador

Con un banco temporal (fuera del repo, ya borrado) con el HTML real del componente, la hoja
de tokens del paquete y Alpine 3:

- el grupo queda con `role="group"`, nombre por la etiqueta y descripción por ayuda y error;
- la casilla enfocada es la primera (`document.activeElement`), con `aria-invalid="true"`,
  `aria-describedby` al mensaje y el borde de error en `--hf-field-border-error`;
- al limpiar el valor enlazado (el consumidor rejecting el código), el foco vuelve a la
  primera casilla;
- sin errores de consola (solo el 404 del favicon del banco);
- en claro y en oscuro, y a 390 px: las seis casillas caben sin desborde (40×48 px por la
  regla de `@media (max-width:420px)`).

## Fuera de alcance, sin tocar

A1, A2, A3 y S3; el límite de intentos del OTP; `input.blade.php` y el resto de componentes;
el comportamiento de pegado, retroceso y `x-modelable`. Sin push, sin tag, sin PR: eso lo
hace el arquitecto tras la revisión.

## Recordatorio

El componente cambió en el kit de Hefesto: queda pendiente `/design-sync` hacia el proyecto
de sistema de diseño de Hefesto (solo esa entidad).
