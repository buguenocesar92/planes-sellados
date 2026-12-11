# Informe

Plan: `.superpowers/minimax/incidentes-en-vivo-ajustes/plan.md` (M-1, B-1 y B-2 de la auditoría
del 20-nov-2026).

El plan se escribió y se implementó en dos rondas (M-1 en `e52b928f`, B-1 en
`8cb73fdd`/`e9ef3874`/`5ed89176`, B-2 en `8cb73fdd`) y la revisión 2 pidió tres cambios, que son
los de la **ronda de corrección 2** (abajo). Esta corrida es la **ronda 3**: el código del plan
ya estaba, así que lo que hizo fue (a) tapar el **criterio de aceptación que ninguna prueba
medía** y (b) volver a correr toda la batería con su rojo y su verde, para dejar la evidencia
completa en `verificacion.txt`.

## Ronda 4 — los dos hallazgos de la revisión 1

La revisión 1 (`revision-1.md`) pidió dos cosas. **La primera se cierra aquí**; la segunda es
cuestión de la **rama**, no del plan, y queda documentada en `bloqueo.md` con el inventario
exacto y las dos maneras de separarla.

### Hallazgo 1 — el informe de esta tarea, ahora dentro del diff

El plan pide justificar dos decisiones en este informe: la **forma del respaldo de sondeo** de
Livewire y **qué hacer con `mapa.js`**. Las dos estaban justificadas desde la ronda anterior, en
las secciones «Tarea 1 — el respaldo de sondeo se desconecta de verdad» y «Tarea 1 — `mapa.js` y
la navegación SPA» de más abajo. **El revisor no las vio por una razón concreta:** `.superpowers/`
está en `.gitignore` (línea 45), así que este informe no entraba en el diff que él lee; el único
informe que aparecía en el diff era el del slug de accesibilidad, que ese slug versionó a mano.

**Corrección: este informe ahora se versiona** (`git add -f`), igual que
`.superpowers/minimax/denuncia-a11y-produccion/reporte.md`, así que el próximo revisor lo lee en
el diff y no tiene que adivinar. Las dos justificaciones, completas:

- **El respaldo de sondeo: `wire:poll.30s` en un nodo APARTE del motor, dentro de la zona
  `wire:ignore`.** Es la forma más simple que funciona con Livewire 4.4.2 y Filament 5: si el
  motor no arranca, el nodo sigue en el DOM y la tabla se refresca cada 30 s como antes del
  interruptor; si arranca, **saca ese nodo del DOM**, y la directiva `poll` de Livewire borra su
  temporizador cuando el elemento queda desconectado (`stopWhen(() => theElementIsDisconnected(el))`,
  `vendor/livewire/livewire/dist/livewire.js:17317`; `theElementIsDisconnected` es
  `el.isConnected === false`, `:17396`; el `clear()` del reloj, `:17333`), de modo que queda **un
  solo reloj**. La alternativa —quitar el atributo `poll` del nodo del motor— sólo lo **pausa**
  (`pauseWhile(() => theDirectiveIsOffTheElement(el))`, `:17314`): el temporizador seguía
  corriendo y la tabla se refrescaba dos veces. De ahí que el respaldo vaya en un nodo aparte y
  no como un atributo que se quita.
- **`mapa.js` NO se carga siempre, y el defecto de M-1 no aplica al mapa.** `mapa.js` pesa 49 KB
  (el motor de la lista en vivo, 14 KB) y el panel lo descargaría en **todas** sus
  pantallas: cargarlo siempre costaría en cada página del panel, que es justo lo que este plan
  vino a arreglar. Y el caso de M-1 no se reproduce: M-1 era una pestaña **ya en la lista** cuando
  se encendió el interruptor, y esa página no vuelve a pedir su `<head>`. El mapa se **navega**:
  el panel va con `->spa()` (`app/Providers/Filament/AdminPanelProvider.php:190`), sus enlaces
  llevan `wire:navigate`, y `wire:navigate` fusiona el `<head>` de la página de destino e inyecta
  los guiones que falten **antes** de inicializar Alpine en la página nueva
  (`livewire.js:14341` `swapCurrentPageWithNewHtml`, `:14389` `mergeNewHead`, `:14409`
  `injectScriptTagAndWaitForItToFullyLoad`, `:14718` y `:14839` `nowInitializeAlpineOnTheNewPage`):
  al llegar al mapa, su motor llega antes de que se monte su `x-data`. Las dos pruebas que lo
  dejan fijo están en `tests/Feature/MapasDelPanelTest.php`: «encendido, la página del mapa
  llega con su motor: el head trae el guion» y «el panel navega con `wire:navigate`, así que la
  página de destino trae su propio head».

### Hallazgo 2 — el inventario de lo que NO es de este plan

El revisor marcó doce rutas del diff como «cambios fuera de alcance». **No son de este plan: son
del slug `denuncia-a11y-produccion`**, que tiene plan propio, tres rondas de revisión propia y un
veredicto **APROBADO** (revisión 3). El inventario:

| Ruta del diff | De qué plan es | Base de su plan | Veredicto |
|---|---|---|---|
| `resources/css/publico.css`, `resources/js/publico/components/denuncia/Marco.tsx` (+ `CamposBase.tsx`), `resources/views/components/denuncia/marco.blade.php`, `app/Data/Publico/FormularioDeDenunciaData.php`, `e2e/tests/denuncia-foco-no-oculto.spec.ts`, `tests/Feature/Publico/*`, `tests/js/contraste-de-la-denuncia.test.js`, `resources/views/denuncia/*`, `resources/views/publico.blade.php`, `.superpowers/minimax/denuncia-a11y-produccion/*` | `denuncia-a11y-produccion` (accesibilidad de la denuncia) | `c75cc4b1` | APROBADO (revisión 3) |
| `tests/Feature/Panel/RolesSinJergaTest.php:35` | el mismo slug: la cuenta del test lleva un nombre fijo porque Faker (`es_ES`) puede producir «Guardado» y la comprobación de «Guard» se caía al azar | `c75cc4b1` | APROBADO (revisión 3) |
| `CHANGELOG.md:78-79` | las dos entradas del slug de accesibilidad (las de este plan son las 80 y 81) | `c75cc4b1` | APROBADO (revisión 3) |
| `README.md:54` | la cantidad de pruebas del slug de accesibilidad (5160 → 5267) | `c75cc4b1` | APROBADO (revisión 3) |

**Por qué aparecen en el diff de este plan:** la base de este plan (`b9618f2a`, 19-nov 17:09) es
anterior a ese trabajo (21-nov). Los commits de los dos planes **se alternan** en la misma rama:

```
b9618f2a  (base de ESTE plan)
  e52b928f … c75cc4b1   ← los commits de ESTE plan (M-1, B-1, B-2 y sus pruebas)
  c051f41c … 8ebe6687   ← el BLOQUE de accesibilidad, 12 commits contiguos
  75505e2e               ← de ESTE plan otra vez (el guion se carga siempre)
```

**Qué NO se hizo y por qué:** no se revirtió nada de ese bloque. (a) El plan dice
«no toques lo que el plan pone fuera de alcance», y ese trabajo ya tiene su propio plan, su
propia revisión y su veredicto: **revertirlo sería tirar trabajo ya aprobado** y romper las
pruebas de ese slug. (b) La corrección que pide el revisor («llevarlos a una revisión/plan
separado») **ya está hecha**: se llevaron al slug `denuncia-a11y-produccion`, con plan, tres rondas
y veredicto. Lo que faltaba era que el revisor lo supiera, y esta es la forma de que lo sepa.

**Cómo queda separada, si el dueño quiere separarla de verdad** (el bloque es contiguo, así que
se puede sin perder nada):

- **Para que la revisión de este plan vea sólo su trabajo:** cambiar la base de la revisión a
  `8ebe6687` (el último commit del bloque de accesibilidad). El diff pasa a ser `75505e2e` y esta
  ronda. No reescribe la historia ni mueve un byte del repo.
- **Para que la rama no lleve ese trabajo:** sacarlo de la rama con
  `git rebase --onto c75cc4b1 8ebe6687 feature/claude-rendimiento-panel-y-denuncia-20261119`
  (deja la rama con `c75cc4b1` + `75505e2e` + esta ronda). El bloque no se pierde: queda en la
  etiqueta `denuncia-a11y-produccion`, que se creó en esta corrida, y se puede subir a otra rama
  con `git rebase --onto develop c75cc4b1 denuncia-a11y-produccion`.

Las dos cosas son decisiones de **topología de la rama**, no de código: las toma el arquitecto o
el dueño, no el constructor. Por eso van en `bloqueo.md` y no se ejecutan aquí.

### La verificación de esta ronda

Cada comando con `verificar.sh` y su **código de salida real** en `verificacion.txt`:

| Tarea | Comando | Salida |
|---|---|---|
| 1 | `seg-test.sh --filter="nVivo\|iempoReal\|ieDeLaLista" tests/Feature` | 347 aserciones, exit 0 |
| 1 | `seg-test.sh --filter="nVivo\|iempoReal\|ieDeLaLista\|ncidente\|apa" tests/Feature` | 9.014 aserciones, exit 0 |
| 1 | `node --test tests/js/incidentes-en-vivo.test.js tests/js/mapa-coalescencia.test.js` | 19 pruebas, exit 0 |
| 2 | `node --test tests/js/incidentes-en-vivo.test.js` | 16 pruebas, exit 0 |
| 2 | `seg-test.sh --filter="achesDeArranque\|nfiguracionDeProduccion\|ompose" tests/Feature tests/Unit` | 283 aserciones, exit 0 |
| final | `seg-test.sh --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*` | 3.186 avisos, exit 0 |
| final | `seg-test.sh --exclude-group=concurrencia tests/Feature/[J-Z]*` | 12.792 aserciones, exit 0 |
| final | `npm run test:js` | 298 archivos, 3.238 pruebas, exit 0 |
| final | `node --test tests/js/*.test.js` | 305 pruebas, exit 0 |
| final | `npx tsc --noEmit` | exit 0 |
| final | `./vendor/bin/phpstan analyse --memory-limit=2G` | 638 archivos, sin errores, exit 0 |
| final | `./vendor/bin/pint --test` | passed, exit 0 |
| final | `red-team-fuzzer .` | 0 ALTO, 1 MEDIO (preexistente), exit 0 |
| final | `universal-pattern-detector --with-semgrep .` | 0 ALTO, 0 MEDIO, 18 BAJO, exit 0 |

Los «warnings» que reporta Pest son **del arnés**, no del código: el contenedor efímero de pruebas
no trae el `.env` del sistema, así que las pruebas que lo leen avisan y PHPUnit las marca como
warning. Corren y comprueban igual.

**No hay rojo nuevo en esta ronda, y es lo que corresponde:** esta ronda no escribió código —el
plan ya estaba implementado desde las rondas 1 y 2—, así que no hay ningún test que deba fallar
antes que el código. Los rojos de la Tarea 1 y de la Tarea 2 ya están en `verificacion.txt` desde
entonces, cada uno con el comando exacto que lo produjo (el pie en vivo en su versión previa a
M-1, el guion sin el `stopListening`, el compose sin `VIEW_COMPILED_PATH`) y su salida real.

Una nota de honestidad sobre la evidencia: la primera vez que se encadenó la batería final, las
dos mitades de Pest se invocaron con la variable de la ruta entre comillas simples y **no se
expandió**: el comando murió con «realpath: ''» antes de correr una sola prueba. Esos dos
bloques se quitaron de `verificacion.txt` y quedó una nota en su lugar; las dos mitades se
volvieron a correr con la ruta absoluta y son las que están en la tabla (exit 0 en las dos).

## Ronda 3 — el criterio de aceptación que faltaba: «el guion se carga siempre»

El plan pide, en la Tarea 1, dos cosas distintas sobre el pie en vivo:

1. el pie trae **su propio respaldo** de sondeo (`wire:poll.30s`), y
2. `resources/js/incidentes-en-vivo.js` **se carga siempre** en el panel (es chico y sin el pie
   no hace nada).

La segunda no la medía ninguna prueba. La del pie (`PieDeLaListaEnVivoTest`) mira el DOM del
componente de Livewire: que estén el nodo del motor y el del respaldo. Eso dice que el pie se
monta; **no** dice que el motor que lo anima esté en la página.

Y en el estado previo a M-1 (`856a3355`) el fallo era completo: con el interruptor encendido la
tabla ya no sondeaba (`ListaDeIncidentesEnVivo::sondeo()` devuelve `null`) y el pie no traía
sondeo propio. El motor era lo único que podía refrescar la lista, y el motor sólo existía si el
guion estaba en el `<head>`, que se cargaba… según el interruptor. Una pestaña abierta antes de
encenderlo quedaba con el pie, sin motor y sin sondeo: la lista quieta. Ninguna prueba lo
detecta, porque todas miran el DOM del componente, no el `<head>` del panel.

### La prueba que lo ata

`tests/Feature/Panel/PieDeLaListaEnVivoTest.php`, «el panel carga siempre el guion de la lista en
vivo, aunque el interruptor nazca apagado»:

- apaga el interruptor (que es como nace),
- pide la página completa de `/admin/incidentes` con el MFA superado,
- y exige que el HTML traiga el guion.

Con Vite apagado en la suite (`withoutVite()` en `tests/TestCase`) `@vite` no emite nada, así que
la prueba usa un **hot file temporal** y `withVite()`, igual que `MapasDelPanelTest` para el
motor del mapa.

### El rojo que lo demuestra

Con el panel en su estado previo a M-1 (`856a3355`: `ListaDeIncidentesEnVivo::activa() ? … : null`)
y el pie en su estado previo al respaldo en nodo aparte (`e52b928f`), la prueba falla:

```
FAILED  Tests\Feature\Panel\PieDeLaListaEnVivoTest > it el panel carga siempre el guion de la lista en vivo…
```

y, en el mismo rojo, las otras tres del pie que dependen de las dos formas de M-1
(«encender el interruptor con la lista abierta…», «el respaldo de sondeo va en un nodo aparte del
motor…» y «el pie entrega HTML con las etiquetas cerradas»).

## Ronda 3 — la evidencia completa, con su rojo

El código ya estaba implementado, así que esta corrida **revirtió los arreglos a mano** para
producir el rojo de cada tarea y los restauró desde `HEAD` después. Los cuatro`:

| Tarea | Rojo (código revertido a) | Fallo que salió |
|---|---|---|
| 1 (M-1) | `AdminPanelProvider` → `856a3355`, pie → `e52b928f` | «el pie en vivo trae su respaldo de sondeo» |
| 2 (B-2) | `incidentes-en-vivo.js` → `e52b928f` | 4 subtests del archivo JS, incluido «al salir conserva el canal compartido» |
| 2 (B-1) | `docker-compose.prod.yml` → `caee37a2` | «falta la ruta de vistas en app» |

Después, todo en verde con el código restaurado.

## Ronda 3 — la verificación final

Los nueve comandos del plan, en cadena y de a uno (dos verificaciones intercaladas rompen la
compuerta de entrega), con `verificar.sh` y su código de salida real en `verificacion.txt`:

| Comando | Salida |
|---|---|
| `seg-test.sh --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*` | exit 0 |
| `seg-test.sh --exclude-group=concurrencia tests/Feature/[J-Z]*` | exit 0 |
| `npm run test:js` | 298 archivos, 3.238 pruebas, exit 0 (la primera corrida: exit 1) |
| `node --test tests/js/*.test.js` | exit 0 |
| `npx tsc --noEmit` | exit 0 |
| `./vendor/bin/phpstan analyse --memory-limit=2G` | sin errores, exit 0 |
| `./vendor/bin/pint --test` | passed, exit 0 |
| `red-team-fuzzer .` | 0 ALTO, 1 MEDIO (`publico.blade.php`, de un commit anterior de la rama), exit 0 |
| `universal-pattern-detector --with-semgrep .` | 0 ALTO, 0 MEDIO, 18 BAJO, exit 0 |

### El `npm run test:js` que salió en rojo la primera vez

La primera corrida dio exit 1: `1 failed | 297 passed (298)`. El archivo que falla era
`resources/js/consola/components/sala/ModoDemostracion.test.tsx` («Esc apaga la guía en pantalla…»,
un `AssertionError` de un `<section>` que debería estar fuera del DOM).

No es una regresión de esta corrida, y no lo es por dos razones que se comprueban:

- El único archivo que cambió es `tests/Feature/Panel/PieDeLaListaEnVivoTest.php`, una prueba de
  PHP: no toca JavaScript.
- El archivo falla **suelto** no: en isolation pasa (13 de 13) y en la segunda corrida de la suite
  completa pasan las 298. Es la intermitencia por carga de la suite de Vitest, que ya se conoce en
  este repo y cambia de archivo entre corridas.

La segunda corrida quedó registrada con su código de salida real (exit 0). El registro conserva
la primera (exit 1): es la evidencia, no un error de tipeo.

---

# Ronda de corrección 2 (revisión 2)

La revisión 2 (`revision-2.md`) pidió tres cambios y esta corrida los resuelve.

Los tres cambios eran de las **pruebas** y del **CHANGELOG**, no del comportamiento: el código
que pedía el plan ya estaba implementado desde la ronda anterior (M-1 en `e52b928f`, B-1 en
`8cb73fdd`/`e9ef3874`/`5ed89176`, B-2 en `8cb73fdd`). Lo que la revisión detectó es que las
pruebas no llegaban a medir ese comportamiento: una armaba el componente **después** de encender
el interruptor y se pasaba con un `OR` sobre el documento viejo, y la otra leía el texto del
entrypoint y daba por hecho una llamada que el guion podía no hacer.

| Revisión 2 | Qué se corrigió | Commit |
|---|---|---|
| Punto 1 | La lista abierta se mide sobre **esa misma lista** | `f203f4d6` |
| Punto 2 | El arranque con comando propio se prueba **ejecutando** el entrypoint | `9948d6f9` |
| Punto 3 | El CHANGELOG queda con **una línea por tarea** | `f203f4d6` |

## Tarea 1 — la lista abierta se mide sobre esa misma lista (revisión 2, punto 1)

### Qué cambió

`tests/Feature/Panel/PieDeLaListaEnVivoTest.php`, «encender el interruptor con la lista abierta
no la deja sin sondeo ni sin motor»:

- **Antes**: se leía el documento con el interruptor apagado y, después de encenderlo, se armaba
  un componente **nuevo** (`Livewire::test(ListIncidentes::class)`) y se aceptaba
  `str_contains($html, 'wire:poll') || str_contains($documento, 'incidentes-en-vivo')`. Con ese
  `OR`, el test pasaba aunque el pie **nunca** apareciera al refrescar la lista que estaba
  abierta: el documento viejo traía el guion del panel y con él la condición.
- **Ahora**: la lista se crea con el interruptor **apagado** (se comprueba que el pie todavía no
  está y que el sondeo de 30 s lo pone la tabla), se enciende el interruptor y se refresca **esa
  misma instancia** con `$refresh`. Se exige el pie actualizado: el nodo del motor
  (`data-incidentes-en-vivo`) y su nodo de respaldo (`data-incidentes-en-vivo-respaldo`) con su
  `wire:poll.30s`. Ese respaldo es lo único que deja la lista refrescándose si el motor no llega
  a arrancar, porque con el interruptor encendido la tabla ya no sondea.

Los nodos se buscan **por atributo** con DOMDocument, no con `str_contains`:
`data-incidentes-en-vivo` y `data-incidentes-en-vivo-respaldo` son atributos distintos y un
`str_contains` del segundo no distingue el motor de su propio respaldo. Como el HTML que se
parsea es el de la página **completa** del panel, y el parser de libxml es de HTML4 (`<header>`
no lo conoce), los avisos de libxml se apagan: no interesan (aquí se busca un atributo) y sin
apagarlos el test moría con una excepción antes de comprobar nada.

### El rojo que lo demuestra

Con el pie de la lista en su versión **previa a M-1** (`git show e52b928f^:…/lista-en-vivo.blade.php`,
sin el nodo de respaldo), el test falla con el mensaje del defecto:

```
FAILED  Tests\Feature\Panel\PieDeLaListaEnVivoTest > it encender el interruptor con la lista abierta…
Expecting null not to be null 'el pie en vivo trae su respaldo de sondeo'.
```

Es M-1: con el interruptor encendido la tabla deja de sondear y el pie no trae respaldo, así que
la lista que estaba abierta se queda quieta hasta que alguien recargue a mano.

## Tarea 2 — el arranque con comando propio se prueba ejecutando el entrypoint (revisión 2, punto 2)

### Qué cambió

`tests/Feature/CachesDeArranqueEnProduccionTest.php`:

- **Antes**: leía el texto del entrypoint y buscaba la **primera coincidencia** de cada orden
  (`strpos`). Eso no demuestra nada de la rama `if [ $# -gt 0 ]` (la del worker y la del reverb):
  esa rama sólo aparece si el entrypoint corre con argumentos. Y para `view:cache` la primera
  coincidencia era la **definición** de `compilar_vistas()`, no su llamada: el test daba por
  hecho un `view:cache` que el guion podía no ejecutar.
- **Ahora** el entrypoint **se ejecuta**: el mismo guion, con stubs de `php`, `su-exec`,
  `composer` y `supervisord` que anotan la orden que reciben y devuelven 0. `su-exec` ejecuta lo
  que le sigue (como el real), así que cada orden queda anotada por el binario que la ejecuta, y
  el orden anotado **es** el orden real de arranque. El comando de cada servicio sale del propio
  compose (el de producción no lo declara: lo hereda del base), así que la prueba tampoco puede
  quedar desfasada del despliegue.

Las pruebas:

- «el worker y el reverb compilan sus vistas antes de arrancar su comando» (los dos servicios):
  exige `php artisan view:cache` **antes** del comando propio, y que la compilación salga por
  `su-exec www-data` (el usuario de la app, no root).
- «la app compila sus vistas y sus demás cachés antes de arrancar Octane»: la otra rama del
  entrypoint, ejecutada sin argumentos, con sus cuatro cachés antes de `octane:start`.
- El texto sigue mirándose, pero por **línea exacta** (`compilar_vistas`, que es la llamada y no
  la definición) o por **prefijo** (las órdenes `como_app php artisan …`).

### El rojo que lo demuestra

Con la llamada a `compilar_vistas` quitada de la rama `if [ $# -gt 0 ]` (el estado previo a
`5ed89176`), las dos pruebas del worker y del reverb fallan:

```
FAILED  Tests\Feature\CachesDeArranqueEnProduccionTest > it el worker y el reverb compilan sus vistas…
Expecting null not to be null 'el entrypoint no compiló las vistas de worker'.
```

## Tarea 3 — el CHANGELOG con una línea por tarea (revisión 2, punto 3)

Las líneas 78 y 79 (dos entradas para la Tarea 1) quedan en **una**:

> **La lista de incidentes en vivo refresca sola, con o sin tiempo real.** El respaldo de sondeo
> de 30 s del pie de `/admin/incidentes` va en un nodo aparte… Además el panel carga siempre
> `resources/js/incidentes-en-vivo.js` aunque `incidentes-en-tiempo-real` nazca apagado, así que
> encender o apagar el interruptor con la lista abierta ya no la deja sin refresco…

La Tarea 2 conserva su única entrada («Las vistas compiladas y los oyentes del panel quedan
aislados por contenedor»).

## Lo que la ronda anterior dejó implementado (sin cambios en esta corrida)

## Tarea 1 — el respaldo de sondeo se desconecta de verdad (M-1, revisión 1, punto 1)

### Qué cambió

El pie de la lista en vivo ya no lleva el sondeo en el mismo nodo que el motor. Ahora son dos
nodos dentro de una zona `wire:ignore`:

```html
<div hidden wire:ignore>
    <div wire:poll.30s data-incidentes-en-vivo-respaldo></div>
    <div data-incidentes-en-vivo x-data="incidentesEnVivo(@js($opciones))"></div>
</div>
```

- Si el guion no llega a cargar, o Alpine no puede montar el componente, el nodo del respaldo
  sigue en el DOM y Livewire refresca la tabla cada 30 s, como antes del interruptor.
- Si el motor arranca bien, **saca ese nodo del DOM**. La directiva `poll` de Livewire comprueba
  en cada tic si el elemento sigue conectado (`stopWhen(() => theElementIsDisconnected(el))`) y,
  si no, **borra su temporizador**: el sondeo de Livewire deja de refrescar de verdad, no queda
  pausado. Queda un solo reloj, el del motor.
- Si el motor falla (no hay `Echo`, el canal se niega, un error de JavaScript), sus relojes se
  detienen y el respaldo se queda: la lista nunca queda quieta.

Antes, quitar el atributo `wire:poll.30s` del elemento del motor sólo **pausaba** el sondeo
(`pauseWhile(() => theDirectiveIsOffTheElement(el))`): el temporizador seguía corriendo y la
prueba (`PieDeLaListaEnVivoTest`) sólo miraba el HTML, así que no llegaba a comprobar que
quedara un solo refresco.

### Por qué funciona con Livewire 4.4.2 (el código, no la memoria)

`vendor/livewire/livewire/dist/livewire.js`:

- La directiva `poll` (línea 17306) registra el reloj y registra las condiciones:
  `pauseWhile(() => theDirectiveIsOffTheElement(el))` y `stopWhen(() => theElementIsDisconnected(el))`.
- `theElementIsDisconnected` (línea 17396) es `el.isConnected === false`: el nodo que sale del
  DOM cumple exactamente eso.
- En `poll()` (línea 17325) las condiciones se evalúan en **cada tic**, y la de parada va antes
  que la de pausa (`:17333` y `:17335`): al primer tic tras la desconexión, el intervalo se borra
  (`clear()`) y no se dispara ninguna petición.
- `wire:ignore` no impide el sondeo: la directiva `ignore` (línea 17130) sólo marca el elemento
  para el morph (`__livewire_ignore`), y el morph de un elemento así **no toca sus hijos**
  (línea 15972). El nodo que el motor saca no vuelve en el siguiente refresco de la tabla, y el
  sondeo que lo seguía ve el elemento desconectado.

### Las pruebas

- `tests/js/incidentes-en-vivo.test.js`:
  - «el motor arranca y desconecta el respaldo de sondeo (que va en un nodo aparte)»;
  - «con el motor andando, el sondeo de Livewire deja de refrescar: queda un solo reloj» — modela
    el reloj de la directiva `poll` con las dos condiciones del código de arriba (`tic()`), y
    comprueba que en tres tics de 30 s no refresca ni una vez, que su reloj queda borrado y que
    el motor conserva el suyo (`respaldoMs` = 30 s);
  - «si el motor no arranca, el respaldo de sondeo se queda».
- `tests/Feature/Panel/PieDeLaListaEnVivoTest.php`: «el respaldo de sondeo va en un nodo aparte
  del motor, y los dos en la zona que Livewire no toca» — comprueba con DOMDocument que el
  `wire:poll.30s` está en el nodo del respaldo y **no** en el del motor, y que los dos cuelgan de
  la zona `wire:ignore`.

## Tarea 1 — `mapa.js` y la navegación SPA (M-1, revisión 1, punto 3)

### Decisión: `mapa.js` NO se carga siempre

`mapa.js` (49 KB) sigue cargándose sólo cuando `MapasDelPanel::visibles()` es verdadero. El
defecto de M-1 **no** aplica al mapa, y la razón está en el código de la navegación:

- El panel navega con `->spa()` (`app/Providers/Filament/AdminPanelProvider.php:190`), que es la
  navegación de Livewire: los enlaces llevan `wire:navigate` (`vendor/filament/support/src/helpers.php:179`).
- `wire:navigate` pide la página de destino, **fusiona su `<head>`** (`mergeNewHead`,
  `livewire.js:14389`) e inyecta los guiones que falten (`injectScriptTagAndWaitForItToFullyLoad`).
- Y lo hace **antes de inicializar Alpine en la página nueva**: `swapCurrentPageWithNewHtml`
  (`livewire.js:14341`) encadena `mergeNewHead(...).finally(...)` → `afterRemoteScriptsHaveLoaded()`
  → `nowInitializeAlpineOnTheNewPage()` (`livewire.js:14708-14720`).

Es decir: al navegar al mapa, el motor llega **antes** de que se monte su `x-data`. El caso de
M-1 era otro: la pestaña ya estaba **en la lista** cuando se encendió el interruptor, y esa
página no vuelve a pedir su `<head>`; por eso el guion de la lista se carga siempre y el del mapa
no.

### La prueba que lo deja fijo

`tests/Feature/MapasDelPanelTest.php`:

- «encendido, la página del mapa llega con su motor: el head trae el guion» — el HTML de
  `/admin/mapa` (la página de destino de la navegación) trae el `<script>` del mapa.
- «el panel navega con `wire:navigate`, así que la página de destino trae su propio head» — el
  enlace del menú al mapa lleva `wire:navigate`.

## Tarea 2 — el worker y el reverb compilan sus vistas (B-1, revisión 1, punto 2)

`docker/docker-entrypoint.prod.sh`: el worker y el reverb entran al entrypoint con un comando
propio y salían por esa rama **antes** de la caché de vistas; sus `VIEW_COMPILED_PATH` (que ya
apuntan a `/app/bootstrap/cache/views`, fuera del volumen compartido) quedaban sin compilar, y
cada vista que el worker sirve (correos, avisos) pagaba la compilación en el momento.

Ahora hay una función `compilar_vistas` y se llama en las dos rutas: la de la app (como antes) y
la del comando propio, **antes** de lanzarlo.

Prueba: `tests/Feature/CachesDeArranqueEnProduccionTest.php`, «el worker y el reverb también
compilan sus vistas antes de arrancar su comando» — lee el entrypoint y comprueba que la llamada
a `compilar_vistas` está antes del `exec su-exec "$APP_USER" "$@"`.

## Lo que el plan pedía y esta corrida deja igual

- `incidentes-en-vivo.js` se carga siempre en el panel (ya estaba): es chico y sin el pie no hace
  nada.
- El interruptor `incidentes-en-tiempo-real` **no se enciende**: sigue siendo una decisión de
  despliegue.
- `docs/DESPLIEGUE.md` ya dice que no hace falta recargar las pestañas al encender el
  interruptor.

## Verificación final

Todos los comandos del plan, con `verificar.sh` y su código de salida real en
`verificacion.txt`:

| Comando | Salida |
|---|---|
| `seg-test.sh --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*` | 306 pruebas, 65.245 aserciones, exit 0 |
| `seg-test.sh --exclude-group=concurrencia tests/Feature/[J-Z]*` | 12.714 aserciones, exit 0 |
| `npm run test:js` | 298 archivos, 3.238 pruebas, exit 0 |
| `node --test tests/js/*.test.js` | 302 pruebas, exit 0 |
| `npx tsc --noEmit` | exit 0 |
| `./vendor/bin/phpstan analyse --memory-limit=2G` | sin errores, exit 0 |
| `./vendor/bin/pint --test` | passed, exit 0 |
| `red-team-fuzzer .` | 0 ALTO, 1 MEDIO (`publico.blade.php`, de un commit anterior de la rama), exit 0 |
| `universal-pattern-detector --with-semgrep .` | 0 ALTO, 0 MEDIO, 17 BAJO, exit 0 |

Los «warnings» que reporta Pest (3.186 en la primera mitad, 3.016 en la segunda) son **del
arnés, no del código**: el contenedor efímero de pruebas no trae el `.env` del sistema, así que
las pruebas que lo leen avisan y PHPUnit las marca como warning. Corren y comprueban igual (los
números de aserciones lo dicen); el aviso viene del entorno y es el mismo de la ronda anterior.

De los 17 BAJO, tres son de `resources/js/incidentes-en-vivo.js`: el archivo pasó los 350
líneas (umbral del "objeto masivo") y las dos funciones quedan sobre las 50 líneas del
"método extenso". **No se corrigió a propósito**: el módulo es uno solo y cohesivo (las
reglas de cuándo recargar y el componente de Alpine que las aplica), partirlo en clases
sería el patrón de diseño que el plan dice que no aplica, y el resto del repositorio tiene
archivos mucho más largos (`IncidentesTable.php`, el propio `AdminPanelProvider.php`). Es un
olor, no un defecto: no hay ALTO ni MEDIO.

## La línea de tiempo de verificaciones

Cada comando quedó registrado en `verificacion.txt` con su código de salida real (rojo primero,
después verde). Los rojos de esta ronda (los dos son de la revisión 2, y cada uno revierte el
arranque que el cambio tiene que demostrar):

| Tarea | Rojo | Por qué |
|---|---|---|
| 1 | `seg-test.sh --filter="nVivo\|iempoReal\|ieDeLaLista\|con la lista abierta" tests/Feature` | el pie de la lista en su versión **previa a M-1** (sin nodo de respaldo): el test nuevo falla con «el pie en vivo trae su respaldo de sondeo» |
| 2 | `seg-test.sh --filter="achesDeArranque\|nfiguracionDeProduccion\|ompose" tests/Feature tests/Unit` | el entrypoint **sin** la llamada a `compilar_vistas` en la rama del comando propio: fallan el worker y el reverb con «el entrypoint no compiló las vistas de …» |

Los rojos de la ronda anterior (los tres últimos) siguen en `verificacion.txt`, con su salida:

| Tarea | Rojo | Por qué |
|---|---|---|
| 1 | `node --test tests/js/incidentes-en-vivo.test.js` | 3 pruebas nuevas contra el guion viejo |
| 1 | `seg-test.sh --filter="ieDeLaLista" tests/Feature` | el pie nuevo contra el HTML viejo |
| 2 | `seg-test.sh --filter="achesDeArranque" tests/Feature` | el entrypoint viejo |

## Los bloqueos de entorno de la corrida anterior: siguen resueltos

La corrida anterior había anotado dos bloqueos del entorno, ambos fuera de las rutas que toca
este plan (`CorreosConMarcaMunicipalTest` y `@testing-library/user-event` ausente). Hoy ninguno
está: `npm run test:js` pasa (298 archivos, 3.238 pruebas), `npx tsc --noEmit` pasa y las dos
mitades de Pest pasan enteras. Por eso el archivo de bloqueos de esa corrida sigue borrado: el
bloqueo quedó resuelto y no debe quedar un artefacto que pida replanificar.

Esta corrida no encontró ningún bloqueo: el plan se cumple entero, así que **no hay
`bloqueo.md`** que dejar.
