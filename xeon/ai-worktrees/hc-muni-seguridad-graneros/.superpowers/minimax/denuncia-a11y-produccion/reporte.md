# denuncia-a11y-produccion — informe de construcción

## Qué se corrigió (primera ronda)

Los siete hallazgos de accesibilidad (WCAG 2.2 AA) medidos el 20-nov-2026 en
producción, en `/denuncia` y `/denuncia/emergencia` (la versión sin JavaScript)
y su equivalente en React donde el hallazgo se comparte.

| Hallazgo | Dónde quedó resuelto |
|---|---|
| 2.4.11 Foco no oculto | `resources/css/publico.css`: `--sp-alto-cabecera`, `scroll-padding-top` en el `html` y `scroll-margin-top` en los controles; `data-cabecera` en la cabecera |
| 1.4.3 Contraste de la ayuda de los campos | `--sp-placeholder` (claro y oscuro) y la regla `::placeholder` de `publico.css`; `CamposBase.tsx` usa el mismo token |
| 2.4.2 Título | `denuncia/sin-javascript.blade.php` y la vista raíz `publico.blade.php` |
| 2.4.1 Evitar bloques | Enlace «Saltar al formulario» en el marco (Blade y React), con `id="formulario"` en el `<main>` |
| 1.3.5 Propósito de la entrada | `autocomplete="tel"` y `autocomplete="street-address"` en el formulario sin JavaScript |
| 2.4.4 Propósito de los enlaces | `FormularioDeDenunciaData::urlSitio` pasa a ser el sitio municipal (`config('sitio.entidad.url')`) |
| 2.4.6 Encabezados | Variante `emergencia` del marco Blade: `h1` «Aviso de emergencia» y aviso lateral propio |

Commits: `c051f41c` (foco), `78f8c57c` (el resto), `b78de1a4` (el README y los
comentarios) y `4289c626` (el spec de Playwright, que no parseaba).

## Segunda ronda: los cambios que pidió la revisión

La revisión (`revision-1.md`) pidió tres cambios. Los tres están hechos y
commiteados (`bd86824e` y `c61d4071`).

### 1. El token del alto de la cabecera

`--sp-alto-cabecera` era un número único de 120 px que nadie usaba: la
cabecera sólo declaraba `data-cabecera` y no tomaba ninguna variable para su
propia altura, así que el token y el marcado podían separarse sin que nada lo
notara.

Ahora:

- El token se declara **por franja de ancho**, con los valores medidos en
  Chromium el 21-nov-2026: 103 px en el teléfono (la barra de navegación baja
  a una segunda fila), 111 px en la franja de 560 a 571 px (donde la barra se
  apila en dos filas) y 65 px en el escritorio (la barra va en la misma fila
  que el escudo).
- La cabecera **usa** el token: `header[data-cabecera] { min-height:
  var(--sp-alto-cabecera) }`, con `display: flex` para que el contenido se
  centre en el aire que sobra. Con el token igual al alto natural medido, la
  cabecera no cambia de alto (103 / 111 / 65 px, igual que antes).
- Las tres reglas que dependen del alto lo consumen: el `min-height` de la
  cabecera, el `scroll-padding-top` del `html` y el `scroll-margin-top` de los
  controles.

**Y salió un cuarto arreglo, que la primera vuelta no había visto:** el
recorte del área útil del scroll deja **32 px de aire** por debajo de la
cabecera (`--sp-aire-cabecera`). Sin ese aire, el navegador deja el control
*pegado* al borde de la cabecera: no lo desplaza si ya lo ve a medias, y en
la denuncia en React el campo de descripción quedaba con **13 px debajo** de
la cabecera (medido el 21-nov-2026 en Chromium a 390×500). Con el aire, el
control queda 19 px por debajo en el caso más apretado.

El aire se midió, no se calculó: se recorrieron los dos formularios (Blade y
React) con Tab y Shift+Tab en cuatro ventanas (390×500, 390×844, 1440×900 y
565×700) con distintos valores de margen y de recorte, y se eligió el que
deja holgura en todos los casos (los que no la dejaban: sin aire, −13 px en
React a 390×500 y −4 px en Blade a 1440×900).

### 2. La variante React del recorrido con el teclado

El spec `e2e/tests/denuncia-foco-no-oculto.spec.ts` ahora recorre también
`/denuncia` con el interruptor `denuncia-en-react` encendido (el helper
`conInterruptorEncendido` lo enciende y lo devuelve como estaba), en 390×844,
en 390×500 y en 1440×900.

Al recorrido se le añadió además la **ventana del escritorio** (1440×900),
que el plan no pedía: al medir el aire del recorte apareció que, sin él, el
camino sin JavaScript dejaba 4 px de un control debajo de la cabecera a
1440 px. Con el aire, el escritorio queda con 54 px de holgura.

Dos cosas que hubo que arreglar en el spec al añadir la variante:

- **El recorrido se detiene en el borde del formulario.** Antes contaba los
  controles y los recorría todos; en React eso daba un paso de más (los
  radios son una sola parada de tabulación y el señuelo lleva
  `tabindex="-1"`), el foco daba la vuelta al principio del documento y
  aterrizaba en el enlace «Saltar al formulario»: es `fixed` y se pinta
  ENCIMA de la cabecera (`z-50` contra `z-20`), así que la comparación con el
  borde de la cabecera no le corresponde y era un falso positivo.
- **El caso que encontró**: el campo de descripción en React quedaba con
  13 px debajo de la cabecera, cosa que el camino sin JavaScript no tenía.
  Lo corrige el aire del recorte (ver arriba).

### 3. Los enlaces de la cabecera, en el DOM y contra la URL configurada

El test de Pest sólo miraba el código fuente (`href={urlSitio}`). Ahora:

- El spec de Playwright comprueba los dos enlaces («Municipalidad de
  Graneros» e «Ir al sitio municipal ↗») sobre el **DOM dibujado** y contra
  la URL que tiene configurada el servidor (`config('sitio.entidad.url')`,
  preguntada a la aplicación por `tinker`), no contra una URL escrita en el
  spec.
- El test de Pest deja de mirar el `.tsx` y comprueba las **props
  dibujadas** que el servidor entrega a la pantalla de React (el `data-page`
  de Inertia): el `urlSitio` que viaja en ellas es el sitio municipal.

## Decisiones que el plan dejaba abiertas

1. **El alto de la cabecera es un token por franja de ancho, no uno solo.**
   Con un número único el escritorio pagaba 55 px de aire de sobra y el
   teléfono 17 px; el aire es lo que hace que el navegador no deje el
   control pegado al borde de la cabecera, así que no alcanza con un valor
   grande.
2. **`scroll-padding-top` en el `html` además del `scroll-margin-top` en los
   controles.** Con sólo el margen, un control que ya estaba a la vista pero
   medio tapado no se movía: el navegador no lo desplaza porque ya lo ve a
   medias. El `scroll-padding` recorta el área útil del scroll y lo obliga a
   salir de debajo de la cabecera. Los dos se suman: el control enfocado
   queda holgadamente debajo.
3. **El enlace «Saltar al formulario» usa `fixed` y no `sr-only`.** Con 1×1 px
   no llegaría al área táctil mínima de 24×24 (WCAG 2.5.8) que mide
   `e2e/tests/publico-accesibilidad.spec.ts`.
4. **La URL del sitio municipal no se escribió a mano en el marcado**: la
   calcula el servidor (`config('sitio.entidad.url')`) y viaja en la Data class
   a los dos caminos (Blade y React). Los tipos de TypeScript no cambiaron, así
   que no hubo que regenerarlos.
5. **La página de emergencia es una variante del marco Blade** (prop
   `emergencia`), no una página aparte: comparte la grilla, la cabecera y el
   lateral con el resto de la denuncia.

## Verificación

Todo queda registrado con su código de salida real en `verificacion.txt`.

**El tipado de los specs de Playwright** se comprueba con `npx tsc --noEmit
-p e2e`: el directorio `e2e/` tiene su propio `tsconfig.json` (el de la raíz
del repo no incluye `e2e/`), así que ese es el comando que usa el repo y el
que se registra aquí.

**Las corridas en rojo y qué se hizo con cada una:**

| Corrida | Por qué salió en rojo | Qué se hizo |
|---|---|---|
| Tarea 1, rojo (Pest) | El test del token nuevo (todavía no estaba) | Se implementó y quedó en verde |
| Tarea 2, rojo (Playwright) | El spec con el aire del recorte quitado del CSS compilado: el recorrido de React en 390×500 falla | Se comprobó que el spec detecta el defecto, no sólo el arreglo; con el aire restaurado, las doce pruebas pasan |
| Final, segunda mitad de la suite (la primera vez) | `Tests\Feature\Panel\RolesSinJergaTest` («la lista de roles no habla de «Guard»»): el nombre de la cuenta que mira se dibuja en la cabecera del panel, y Faker (es_ES) tiene «Guardado» entre los apellidos | **Era el mismo falso positivo del «Calle Juana»**: medido y arreglado en la tercera ronda (ver abajo). La explicación de esta tabla en la segunda ronda («el nombre de un rol que otro test deja puesto») era falsa |

La tercera ronda midió el fallo y lo corrigió: no era una carrera de la suite
sino un apellido al azar.

**La E2E se corrió de verdad**, contra la app servida en un contenedor con la
base efímera del worktree: doce pruebas en verde —las nueve de recorrido
(las dos páginas sin JavaScript y la de React, en 390×844, 390×500 y
1440×900), la de la relación entre el alto de la cabecera y el del foco, la de
los dos enlaces de la barra de gobierno en React y la del enlace para saltar
al formulario. **La tercera ronda volvió a correrla** (aunque no tocara la
superficie pública), y volvió a salir en verde: las doce, en Chromium.

### La verificación final de la tercera ronda

Los doce comandos de la «Tarea final» del plan se volvieron a correr enteros,
**de a una** (nunca dos `seg-test.sh` a la vez en esta máquina), y los doce
salieron con `exit=0`:

| Comando | Resultado |
|---|---|
| `seg-test.sh … --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*` | `exit=0` — 3186 pruebas, 1048 s |
| `seg-test.sh … --exclude-group=concurrencia tests/Feature/[J-Z]*` | `exit=0` — 3037 pruebas, 670 s (la que había salido con `exit=1`) |
| `npm run test:js` | `exit=0` |
| `node --test tests/js/*.test.js` | `exit=0` |
| `npx tsc --noEmit` | `exit=0` |
| `./vendor/bin/phpstan analyse --memory-limit=2G` | `exit=0` |
| `./vendor/bin/pint --test` | `exit=0` |
| `red-team-fuzzer .` | `exit=0` — 0 hallazgos altos |
| `universal-pattern-detector --with-semgrep .` | `exit=0` — 0 altos, 0 medios, 18 bajos (olores preexistentes) |
| `cd e2e && … npx playwright test tests/denuncia-foco-no-oculto.spec.ts` | `exit=0` — 12 pruebas en Chromium |

El fuzzer marca un **aviso medio** en `resources/views/publico.blade.php:69`
por el `{!! json_encode($page, JSON_HEX_TAG) !!}`: es **el mismo texto que
usa el propio Inertia** (`vendor/inertiajs/inertia-laravel/src/Directive.php:24`,
el `<x-inertia::app />`), y con `JSON_HEX_TAG` los `<`, `>` y `&` van
escapados, así que no hay forma de cerrar el `<script>`. No se toca.

## Tercera ronda: los cambios que pidió la segunda revisión

La segunda revisión (`revision-2.md`) pidió dos cambios. Los dos están hechos y
commiteados (`479f6217` y `bb8d317d`).

### 1. El test que se caía al azar (`RolesSinJergaTest`)

La segunda mitad de la suite terminó con `exit=1` por un test del panel:
`la lista de roles no habla de «Guard»` (`assertDontSee('Guard')`).

**La explicación de la segunda ronda era falsa.** Se dijo que era una carrera
de la suite y que «Guard» aparecía «en el nombre de un rol de la base cuando
otro test lo deja puesto». No era eso. La causa real es la misma del «Calle
Juana» que ya se había visto en otra prueba: **el nombre de la cuenta**.

Lo que pasa, medido:

- El nombre de la cuenta que mira el panel se dibuja en la cabecera de
  `/admin/shield/roles` (se comprobó: con el nombre «Rodrigo Guardado», un
  `assertSee('Rodrigo Guardado')` pasa).
- La app genera los nombres con Faker en `es_ES` (`config/app.php`,
  `faker_locale`), y **«Guardado» está entre los apellidos** de Faker en
  `es_ES`. En 3000 nombres al azar, 3 lo traen (uno de cada mil).
- Con ese nombre, la palabra «Guard» aparece en la página aunque la lista de
  roles no hable de jerga, y la comprobación se cae.

No era contaminación entre tests: era un dato al azar dentro de uno.

La prueba en rojo está registrada en `verificacion.txt`: con la semilla 832
(el nombre sale «Rodrigo Guardado») el test falla con **el mismo mensaje** que
cayó en la suite («Not to contain: Guard»), y con el nombre fijo pasa siempre.
El arreglo es el que ya se usa en `AdjuntarFotosAlIncidenteTest`: la cuenta se
crea con el nombre fijo en vez de al azar.

El arreglo **no toca el producto**: el panel tiene que mostrar el nombre de
quien entra, y la lista de roles sigue sin hablar de «Guard» (la comprobación
sigue siendo la misma y en verde).

### 2. Una entrada del CHANGELOG por tarea

La rama había dejado **cuatro** entradas para **dos** tareas del plan, y dos
de ellas se repetían (la del alto de la cabecera y la del foco contaban lo
mismo). Ahora quedan dos, una por tarea:

1. la del foco (que ya incluye el token responsive del alto de la cabecera y
   el recorrido con y sin JavaScript), y
2. la del resto de los hallazgos (título, salto al formulario,
   autocompletado, enlaces y encabezado de emergencia).

La comprobación de los dos enlaces de la barra de gobierno contra el DOM
dibujado se quedó con la entrada de los enlaces, que es de donde sale su
destino.

## Lo que falta

- La **E2E completa** la corre el CI con su stack; acá sólo se levantaron las
  piezas necesarias (contenedor de la app + base efímera del worktree).
- **Al desplegar hay que reconstruir los assets** del bundle público: el
  cambio está en `resources/css/publico.css`.
- **Queda vivo un falso positivo del mismo tipo, fuera del alcance de este
  plan**: `tests/Feature/EventosEnVivoDeUbicacionYTurnoTest.php` busca «Juana»
  en el payload de un evento, y `fake()->streetAddress()` produce «Calle
  Juana» una de cada 400 veces. Es preexistente en `develop` (la revisión del
  plan que lo tocó pidió devolver el archivo a su estado base) y **no se
  tocó acá**: no pertenece a este plan. Se deja anotado para que no vuelva a
  tumbar una suite completa. El arreglo es el mismo de arriba: fijar la
  dirección en el test.
