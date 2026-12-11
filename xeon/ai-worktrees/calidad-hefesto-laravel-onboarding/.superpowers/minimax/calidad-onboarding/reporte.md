# Reporte — calidad-onboarding (ronda de corrección 1)

Repo `hefesto-laravel-onboarding` (entidad Hefesto), rama `feature/claude-calidad-mundial`.
Plan: `.superpowers/minimax/calidad-onboarding/plan.md` (6 tareas, todas implementadas y commiteadas).
Revisión: `.superpowers/minimax/calidad-onboarding/revision-1.md` — veredicto **CAMBIOS** (4 hallazgos).

Esta corrida resuelve los 4 hallazgos. No hay `bloqueo.md`: nada del plan quedó invalidado.

## Hallazgo 1 — `config/onboarding.php:36-38` contradecía la implementación

Decía que `permiso_administrar` habilitaba «previsualizar un tour por id y resetear el progreso
de OTRO usuario». Desde la Tarea 6, resetear el de ajenos exige `deleteAny`
(`update_onboarding_tour`), no este permiso de lectura.

Resuelto: la descripción del bloque ahora dice que el permiso habilita **solo la
previsualización** (ver un tour por id). El párrafo de abajo (`:54-57`) se ajustó para decir
lo mismo sin contradecirse: este permiso es de lectura y resetear el progreso de otra persona
es una escritura que **no** depende de esta clave, la decide `OnboardingProgressPolicy::deleteAny`.

## Hallazgo 2 — `src/Http/Controllers/OnboardingController.php` documentaba lo mismo

Dos bloques: el docblock de `reset()` (`:148-151`) y el de `puedeAdministrar()` (`:188-200`).

Resuelto: `reset()` dice que resetear el de OTRA persona (`user_id`) es una escritura y exige
`deleteAny`; sin ese permiso, `user_id` se ignora y se resetea el progreso propio.
`puedeAdministrar()` ahora es «administrar tours (previsualizar por id)» y deja escrito que NO
habilita a resetear el de ajenos (eso lo decide `puedeResetearAOtros()` → `OnboardingProgressPolicy::deleteAny`).

El código no se tocó: el comportamiento ya era el correcto (Tarea 6); lo que estaba mal era la
documentación, que describía un permiso de lectura como si autorizara una escritura.

## Hallazgo 3 — `README.md:24` contaba dos tags

El provider expone tres (`onboarding-config`, `onboarding-migrations`, `onboarding-js`).

Resuelto: «Publica tres tags: `onboarding-config`, `onboarding-migrations` y `onboarding-js`.»
Comprobado contra `src/HefestoOnboardingServiceProvider.php:37-62`: los tres `publishes()` están
dentro del mismo `if ($this->app->runningInConsole())`.

## Hallazgo 4 — `tests/js/pre-accion.test.mjs` no cubría el botón sin `type`

El falso de elemento (`elemento({ type })`) dejaba `type` en `undefined` para el enlace y para el
botón: los dos eran el mismo objeto. El caso «`<button>` sin `type`», que el plan declara como
control de envío, no estaba probado de verdad.

Resuelto en dos partes:

- **El falso ahora modela el DOM.** Lleva `tag` explícito; el `type` de un `<button>` sin atributo
  vale `submit` (su valor por omisión) y un `<a>` no tiene propiedad `type`. `matches()` evalúa
  la lista de selectores como un **OR** de atributos, como en el DOM.
- **Los casos se separaron**: enlace (`<a>`) y pestaña (`<button type="button">`) se pulsan;
  `<button>` sin `type`, `<button type="submit">` e `<input type="submit">` no reciben clic. Los
  casos de diálogo, deshabilitado y «sin el atributo» usan elementos que no son controles de
  envío, para que cada guarda del módulo se ejercite sola.

**El módulo JS no se cambió** (`resources/js/onboarding-pre-accion.js` intacto): el defecto era
del falso de test, no del código. Para probar que el test nuevo detecta lo que el viejo no
detectaba, se mutó el módulo **temporalmente** (quitando la guarda `destino.type === 'submit'`)
y el test falló **exactamente** el caso nuevo del `<button>` sin `type` (1 de 7); el módulo se
restauró después (`git diff` de ese archivo: vacío).

## Evidencia (`verificacion.txt`, escrita solo por `verificar.sh`)

| Tarea | Verificación | Exit |
|---|---|---|
| 5 | `node --test tests/js/pre-accion.test.mjs` con el módulo mutado (`--rojo`) | comando ≠ 0 (1 test falla: el del `<button>` sin `type`) |
| 5 | `node --test tests/js/pre-accion.test.mjs` con el módulo restaurado | 0 (7 tests `ok`) |
| final | `./vendor/bin/pest` | 0 — 273 aserciones, suite completa verde |
| final | `./vendor/bin/phpstan analyse --memory-limit=1G --no-progress` | 0 — `[OK] No errors` (nivel 8, sin baseline) |
| final | `./vendor/bin/pint --test` | 0 — `{"tool":"pint","result":"passed"}` |
| final | `red-team-fuzzer .` | 0 — 27 archivos del diff, **0 ALTO, 0 MEDIO** |
| final | `universal-pattern-detector --with-semgrep .` | 0 — 6 archivos, **0 ALTO, 0 MEDIO, 1 BAJO** |

Sobre el único hallazgo BAJO: `OnboardingController::tour()` tiene 84 líneas (umbral 50). Es
**preexistente** —esta ronda solo cambió docblocks del archivo— y queda fuera del alcance del plan
(que no pide refactorizar `tour()`). El criterio del flujo es corregir con salida 1 (hallazgo
ALTO); aquí la salida es 0. Queda anotado para el arquitecto.

## Notas y límites

- La primera corrida del fuzzer **no llegó a ejecutarse**: `carga-segura` no le dio cupo (la
  máquina estaba con load ~15 por otras sesiones) y el proceso murió esperando. Queda en
  `verificacion.txt` una marca de inicio sin su «fin» correspondiente; la corrida buena es la
  siguiente. Los dos escáneres son estáticos (regex sobre el diff; semgrep local sobre 6
  archivos): no construyen ni compilan, así que se registraron sin el freno de carga. **La suite
  de Pest, PHPStan y Pint sí corrieron por `carga-segura`**, uno a la vez.
- Hay una **regla de carga de César del 2-dic** vigente en sesiones paralelas de esta máquina que
  prohíbe `red-team-fuzzer`, `universal-pattern-detector` y semgrep (y las suites completas). Esta
  corrida los corre porque su plan los exige, pero queda planteado para que César confirme si
  esa regla también aplica a este repo.
- `.superpowers/` sigue sin trackear a propósito: es evidencia del arquitecto, no del paquete
  (ya estaba así antes de esta corrida).
- `push`, `merge` y despliegue **no** se ejecutan: el plan los deja fuera de alcance.
- Lo que sigue pendiente del flujo es del arquitecto, no de esta corrida: la re-revisión
  (`claude-arquitecto.sh revisar calidad-onboarding`), el informe en `~/Dev/reports/personal/` y
  el aviso por Telegram, que se emiten solo con la aprobación.
