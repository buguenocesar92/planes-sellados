# Diagnóstico — modales sin trampa de foco y contraste bajo, resuelto desde el kit

Fecha: 2026-12-01. Arquitecto en solo lectura: no se ejecutaron tests, builds ni navegadores; todo sale de leer
fuente y de calcular contraste con la fórmula WCAG (luminancia relativa). Lo que solo se puede confirmar en
navegador está marcado **«por confirmar en banco»**.

- Kit leído en `/home/cesar/ai-worktrees/_lectura-hefesto-laravel-ui` (origin/develop, `3100f62`). Las rutas del
  kit son relativas a esa raíz.
- Hallazgos de origen: `auditoria-hefesto-medias-tablero-20261201.md:12` y los informes por repo
  (`auditoria-hefesto-hefesto-pos-20261201.md:80-92`, `auditoria-hefesto-ordenia-20261201.md:80-113`,
  `auditoria-hefesto-arcop-open-gen-auditor-sistema-completo-20261201.md:88-109`). Los «2» de arcop son CA-7 y CA-8.
- Consumidores leídos en su checkout local, que **no está en develop/main** (pos en
  `bugfix/strix-hefesto-pos-2026-10-20`, ordenia en `plan/ordenia-w4-2026-10-20`, arcop en
  `plan/arcop-open-gen-auditor-sistema-completo`): las líneas pueden diferir en ±1 de las de la auditoría.

## Resumen

1. **El kit ya tiene el modal que la auditoría pide**, y bien hecho: `modal`, `drawer`, `command-palette`,
   `pantalla-bloqueo` y `sesion-guardia` atrapan el foco, cierran con Esc, devuelven el foco y se nombran. El
   problema no es que falte el componente.
2. **Ninguno de los tres consumidores puede usarlo hoy**: los tres son React (Next 16 o Vite), sin Blade ni
   Alpine. El kit solo existe en Blade/Alpine, no publica nada instalable fuera de Composer
   (`package.json:4-5`: `private`, «no publica bundle») y la spec multistack **no incluye Modal/Dialog en ninguna
   ola** (solo Drawer, en la segunda: spec `:157-165`).
3. **Los tokens del kit sí resuelven todos los hallazgos de contraste** (texto secundario 4,55–6,28:1, foco
   4,71–5,47:1 en claro), pero son de la identidad Hefesto (teal/ámbar) y pos y ordenia tienen paleta verde
   propia: lo que les sirve es el **contrato de roles y umbrales**, no los hexadecimales.
4. **El kit tiene brechas propias** frente al modal de referencia, sobre todo en `drawer` (quedó atrás respecto de
   `modal`) y en el apilado de diálogos. Son arreglos a componentes existentes, se pueden hacer ya.
5. Los tres consumidores **pueden arreglar sus modales hoy sin esperar al kit**: pos ya trae un `Dialog` de Radix
   sin usar; ordenia y arcop con `<dialog>` nativo y `showModal()`.

## 1. Qué ofrece hoy el kit para capas superpuestas

No hay ningún `<dialog>` nativo ni `showModal()` en el paquete (0 coincidencias en `resources/` y `src/`). Todo
diálogo modal es Alpine + `x-trap` (plugin Focus). `popover` es la única pieza sobre una API nativa (`popover`).

**¿`x-trap` está disponible con el Alpine de Livewire?** Sí. Verificado en el `dist` de Livewire 4.4.8
(`~/Dev/personal/calify-fit-api/vendor/livewire/livewire/dist/livewire.esm.js`, que empaqueta
`@alpinejs/focus` junto a anchor, collapse, intersect, mask, morph, persist, resize y sort); el worktree del kit no
tiene `vendor/`. `DESIGN.md:239-240` lo fija como regla. **Pero** `README.md:293-294` dice lo contrario («Alpine 3
core (sin plugins)… en apps sin Filament, `npm i alpinejs`»): en una página Blade sin Livewire que siga el README,
`x-trap` es una directiva desconocida y se ignora en silencio. Esa contradicción ya está recogida en
`plan-ui-api-y-docs-coherentes.md:65-67`; lo que ese plan no cubre es que el componente no avisa (ver §4, brecha 3).

**Qué hace de verdad `.inert`:** el plugin pone `aria-hidden="true"` en los hermanos
(`node_modules/@alpinejs/focus/src/index.js:181-185`, leído en `~/Dev/personal/hefesto-laravel-ui`), no el atributo
HTML `inert`. El teclado lo contiene la trampa y el ratón lo tapa el velo; el fondo no queda inerte de verdad.
`.noscroll` pone `overflow:hidden` en `<html>` y compensa la barra (`index.js:206-224`).

| Pieza | Base | Trampa de foco | Esc | Devuelve el foco | Rol y nombre | Scroll del fondo | Fondo «inerte» | Movimiento reducido |
|---|---|---|---|---|---|---|---|---|
| `modal` | Alpine, teletransportado a `body` (`:122`) | Sí, `x-trap.inert.noscroll` (`:158`) + respaldo propio del foco inicial (`:101-113`, `:157`) | Sí, en el elemento con `.stop` (`:159`) | Sí (sin `.noreturn`) | `dialog`/`alertdialog`, `aria-modal`, `aria-labelledby` o `aria-label` de respaldo (`:161-166`) | Bloqueado | `aria-hidden` en hermanos | Guardia propia (`:264`) |
| `drawer` | Alpine, teletransportado (`:29`) | Sí (`:37`), **sin** respaldo del foco inicial | Sí, pero **en `window`** (`:26`) | Sí | `dialog`, `aria-modal`, nombre (`:37-38`) | Bloqueado | `aria-hidden` en hermanos | Vía `--hf-dur` (`:73`) |
| `command-palette` | Alpine, teletransportado (`:80`) | Sí, armada tras pintar (`:39`, `:93`) | Sí, **en `window`** (`:55`) | Sí (`:97-103`) | `dialog`, `aria-modal`, `aria-label` (`:93`); combobox + listbox dentro | Bloqueado | `aria-hidden` en hermanos | Solo el disparador (`:183`); el resto vía `--hf-dur` |
| `pantalla-bloqueo` | Alpine, teletransportado (`:323`) | Sí (`:324`) | No cierra, a propósito (`:356`) | — | `dialog`, `aria-modal` (`:333-334`) | Bloqueado | `aria-hidden` | Sí (`:500`) |
| `sesion-guardia` | Alpine, teletransportado (`:342`) | Sí, solo en el tramo final (`:348`) | En el elemento (`:378`) | A mano (`.noreturn`) | `alertdialog`, `aria-modal` (`:374-375`) | Bloqueado | `aria-hidden` | Sí (`:479`) |
| `sidebar` (móvil) | Alpine | Sí (`:158`) | En el elemento (`:156`) | Sí | navegación | Bloqueado | `aria-hidden` | — |
| `popover` | **Nativo** `popover="auto"` (`:179`) | No, a propósito: es disclosure (`:184-187`); se cierra al salir con Tab (`:134-144`) | Nativo | Nativo | `role="group"` nombrado por el disparador (`:187-188`) | No bloquea (correcto) | No (correcto) | Vía `--hf-dur` |
| `dropdown` | Alpine, sin teletransporte | Sí, `x-trap.noreturn` (`:234`) con roving tabindex | En el elemento, solo si está abierto (`:190`, `:183-188`) | A mano (`:156-169`) | `menu` + botón con `aria-haspopup`/`aria-expanded` (`:212-216`, `:245`) | No bloquea (correcto) | No | Vía `--hf-dur` |
| `toast-host` | Alpine | No (correcto: no es modal) | Solo el aviso con foco, `.stop` (`:335`) | A mano (`:305-313`) | Dos regiones vivas persistentes (`:323-324`) | — | — | Vía `--hf-dur` |
| `tooltip` | Alpine | No | **En `window`** (`:158`) | — | `role="tooltip"` opcional (`:179`) | — | — | Sí (`:223`) |
| Confirmación | Variante de `modal`: `role="alertdialog"`, `:dismissable="false"`, `initial-focus="cancelar"` (`modal.blade.php:61-67`); la usa `ajustes-cuenta.blade.php:74` | — | — | — | — | — | — | — |

**Contraste del velo y del borde** (calculado; coincide con lo que afirma `hefesto-ui.css:77-89`):

| Caso | Par | Razón |
|---|---|---|
| Claro, velo `#0a0e14` al 55 % sobre `--hf-bg` → `#74767b` | panel `#ffffff` contra el velo | 4,55:1 (el relleno dibuja el límite) |
| Claro | `--hf-overlay-border` `#7b849c` contra el panel | 3,73:1 |
| Oscuro, velo sobre `--hf-bg` `#0b0f14` → `#0a0e14` | panel `#111620` contra el velo | 1,07:1 (el relleno no separa) |
| Oscuro | `--hf-overlay-border` `#5f719d` contra el velo | 3,99:1; 3,70:1 en el peor fondo (`--hf-surface-3`) |
| Oscuro | `--hf-overlay-border` contra el panel | 3,74:1 |
| Panel Filament | `--hf-overlay-border` `#758493` claro / `#5d7697` oscuro | 3,24:1 y 3,21:1 en el peor caso |

Todo ≥ 3:1 (WCAG 1.4.11). El velo es un token (`--hf-scrim`, `hefesto-ui.css:89`, `:190`, `:254`, `:319`;
`hefesto-ui-filament.css:58`, `:166`).

**Tests que lo cubren**

- `tests/DialogoDeConfirmacionTest.php` (19 casos) + banco `tests/navegador/dialogo-de-confirmacion.py` en Chromium y
  Firefox: foco inicial, trampa, Esc, fondo que no cierra, evento por id, movimiento reducido.
- `tests/DialogosCoherentesTest.php` (7 casos sobre `modal` y `drawer`): **solo lee el HTML**. Acepta Esc en
  `window` de forma explícita (`:53-58`) y da por buena la trampa con que aparezca la cadena `x-trap.inert` (`:59`).
- `tests/RotuloDelAtajoTest.php` + `rotulo-del-atajo.py` (paleta; **solo Chromium**, `:448`).
- `tests/PanelFlotanteTest.php` (popover), `MenuDesplegableAccesibleTest.php` (dropdown), `AvisosFlotantesTest.php`
  + `avisos-flotantes.py`, `PantallaDeBloqueoTest.php` + banco, `GuardiaDeSesionTest.php` + banco, `AyudaBreveTest.php`.
- Tokens: `BordeDeSuperficieTest.php:221` (borde contra el velo), `:322` y `:362` (`--hf-scrim`),
  `FocoVisibleTest.php:95` (foco ≥ 3:1), `ContrasteTokensTest.php`, `MovimientoReducidoEnPanelTest.php`.
- **Sin cobertura:** `drawer` no tiene banco de navegador propio (solo aparece como contenedor en
  `pares-dato-valor.py`); ningún banco abre un diálogo sobre otro; ninguno prueba una página sin el plugin Focus.

## 2. Stack de cada consumidor y qué pieza lo reemplazaría

| Consumidor | Stack (verificado en `package.json`) | Modal defectuoso | ¿Puede consumir el kit hoy? |
|---|---|---|---|
| `~/Dev/personal/hefesto-pos` | Next 16.3.4, React 19.2.6, Tailwind 4.2.1, `@base-ui/react`; shadcn en `components/ui/` | `app/page.tsx:63` (64 en `origin/main`) y `components/operations.tsx:26`: `<section role="dialog" aria-modal>` hecho a mano. Esc solo para el de la página (`app/page.tsx:20`) | No (no hay Blade). **No lo necesita para la trampa:** ya tiene `components/ui/dialog.tsx` (Radix `Dialog`), `alert-dialog.tsx`, `sheet.tsx` y `sonner.tsx` sin usar en esos dos modales |
| `~/Dev/personal/ordenia` | Next 16.3.4, React 19.2.6, Tailwind 4.2.1; sin librería de diálogos | `app/dashboard.tsx:31` (dos diálogos: revisión y reclasificar, sin Esc) y `app/secure-capture.tsx:3` (tiene Esc en `window`, sin trampa) | No. Necesita el `Dialog` React del kit multistack, o `<dialog>` nativo ya |
| `arcop-open-gen-auditor-sistema-completo` y su gemelo `hefesto-arcop-open-gen-auditor` | Vite 8 + React 19.3.1 + Express 5 en `apps/gen-auditor/`; el repo también trae Composer, pero la interfaz auditada es React | `apps/gen-auditor/web/main.jsx:63` (componente `Modal` común) y tres diálogos escritos en línea (`:220`, `:221`, `:222`); 0 `onKeyDown`/`Escape` en el archivo | No. Igual que ordenia |

Pieza del kit que los reemplazaría cuando exista en React: un `Dialog` (equivalente de `modal.blade.php`, con la
variante `alertdialog`) y un `Drawer`. Hoy no existe ninguna de las dos fuera de Blade. Dato a tener en cuenta:
hefesto-pos tiene ramas `origin/feature/claude-migracion-astro-diseno` y `origin/feature/codex-astro-etapa-1/2`; si
esa migración sigue, su destino es el envoltorio Astro del kit (isla React), no Next.

## 3. Hallazgos de contraste y tokens que los resolverían

Razones calculadas con la fórmula WCAG. «Kit» es `hefesto-ui.css` (claro `:42-155`, oscuro `:168-289`).

| Hallazgo | Valor del consumidor | Razón hoy | Token del kit (claro / oscuro) | Razón del token |
|---|---|---|---|---|
| POS-07 texto secundario | `--muted #7a8580` sobre blanco | 3,82:1 | `--hf-muted` `#5a6070` / `#7a8ba8` | claro 6,28 (blanco), 5,41 (peor superficie); oscuro 5,25 y 4,55 |
| POS-07 grises sueltos | `#919b94`, `#8d9790`, `#9aa494`, `#b3beb0` | 2,87 · 3,02 · 2,59 · 1,93 | `--hf-hint` `#656c79` / `#7c8daa` | claro 5,28 y 4,55; oscuro 5,39 y 4,67 |
| POS-08 foco | `#94b99d` y `#c5d5b6` | 2,17 · 1,55 | `--hf-focus` `#0f766e` / `#f59e0b` | claro 5,47 y 4,71; oscuro 8,43 y 7,31 |
| ORD-04 texto | `#8c9a90`, `#a0aba0`, `#9aa69c`, `#a9b5a6` | 2,94 · 2,38 · 2,53 · 2,13 | `--hf-muted` / `--hf-hint` | como arriba; sobre el `#f2f6eb` de ordenia: 5,73 y 4,82 |
| ORD-04 placeholder | `#abb4ad` | 2,13 | `--hf-hint` (así lo usa `input.blade.php:153`) | 5,28 |
| ORD-04 borde del checkbox | `#d5dfd1` | 1,37 | `--hf-field-border` `#7b849c` | 3,73 (blanco); 3,41 sobre `#f2f6eb` |
| ORD-04 foco | `#8ec6ac` | 1,94 | `--hf-focus` | 5,47 |
| ORD-04 botón borrar | `#b9c1b6` | 1,85 | `--hf-danger-fg` `#b03030` / `#ef4444` | no calculado aquí; lo vigila `ContrasteMensajeErrorTest` |
| CA-8 foco | `#4fd1c580` (50 % sobre blanco → `#a7e8e2`) | 1,37 (1,87 aun opaco) | `--hf-focus` | 5,47; es el mismo `#0f766e` que sugiere la auditoría |

Además del color, el kit aporta la **regla** que a los tres les falta: el indicador de foco es un `outline` de 3 px
con `outline-offset` y nunca se apaga (`FocoVisibleTest.php:36`, `:59`); ordenia y arcop tienen `outline:0`/`none`
en el campo principal y en el buscador.

**Qué le falta al kit para que esto sirva fuera de Laravel**

1. **Canal de distribución.** `hefesto-ui.css` es CSS plano y serviría tal cual, pero no hay forma de instalarlo
   sin Composer: `package.json` es `private` y sin `exports`. La spec lo prevé (§4, `:133-137`) y deja el canal
   como decisión de César.
2. **Tokens de identidad, no de marca ajena.** pos y ordenia tienen verde propio. Falta documentar el contrato
   por rol («texto secundario ≥ 4,5:1 contra las tres superficies», «foco ≥ 3:1», «borde de control ≥ 3:1») para
   que una app con otra paleta redefina los `--hf-*` y siga cumpliendo. Hoy esas garantías viven en los tests del
   kit y miden solo los valores del kit.
3. **Un verificador reutilizable.** `scripts/a11y-check.py` mide contraste y corre axe, pero solo acepta archivos
   HTML locales (`:804-808`); no sirve tal cual para la página de un consumidor.
4. **El foco contra el velo.** `--hf-focus` claro contra el velo compuesto (`#74767b`) da 1,20:1. Hoy no se nota
   porque todos los anillos caen dentro del panel; un consumidor que enfoque el propio diálogo, o un panel a sangre,
   lo perdería. No hay token ni regla para ese caso.
5. **Escala tipográfica.** La auditoría pide mínimo 12 px a los consumidores y el kit no tiene token de tamaño:
   73 declaraciones entre 10 y 11,5 px en `resources/views/components/` (2 de 10 px, 11 de 10,5, 26 de 11, 34 de
   11,5). No es un fallo WCAG, pero el kit no puede ser la referencia en esto.

## 4. Brechas del kit frente al modal de referencia (priorizadas)

Referencia: WAI-ARIA APG «Dialog (Modal)» y `<dialog>` con `showModal()` (capa superior, fondo inerte real, Esc
como petición de cierre, foco devuelto por el navegador).

1. **Apilado: el modal queda debajo del drawer** — *por confirmar en banco*. `modal` pinta en `z-index:200`
   (`modal.blade.php:235`) y `drawer` en `210` (`drawer.blade.php:30`); ambos son hijos de `body`. El caso
   «confirmar desde un drawer» está previsto en el propio modal (`:140-143`), pero por la hoja el diálogo de
   confirmación quedaría tapado por el cajón, con el foco atrapado en algo que no se ve. Ningún banco lo abre.
2. **`drawer` quedó atrás respecto de `modal`.** Esc en `window` (`drawer.blade.php:26`), lo que el modal
   documenta como defecto (`modal.blade.php:146-152`): cierra el cajón cuando Esc iba para un `popover` nativo o
   un `tooltip` (`tooltip.blade.php:158`) abiertos dentro. Sin respaldo del foco inicial, que según el modal «le
   pasa a TODO modal» (`:129-137`): si la trampa se arma antes de pintar, el foco se queda en el disparador. Sin
   apertura por evento, sin `dismissable`, sin `initial-focus`, sin limpiar el `aria-hidden` heredado de otro
   diálogo (`modal.blade.php:102`). Los atributos del consumidor van a la raíz y no al panel (`:26`).
3. **Sin el plugin Focus el diálogo se degrada en silencio.** Sin `x-trap` no hay trampa, ni bloqueo de scroll,
   ni devolución del foco, y nada lo avisa. Es exactamente el defecto de POS-08/ORD-05/CA-7, reproducible en una
   landing Blade que siga `README.md:293-294`.
4. **`command-palette` con Esc en `window`** (`:55`) y comentario desfasado en `dropdown.blade.php:75-77` («modal
   lo escucha en window»; ya no).
5. **Fondo no inerte de verdad** (`aria-hidden`, no `inert`) y **teletransporte a `body`**, que el propio paquete
   reconoce frágil bajo Livewire (`popover.blade.php:60-62`: «Livewire huerfane el panel del `modal` al remorfear»).
   `<dialog>` + `showModal()` resolvería las brechas 1, 3 y 5 de una vez, pero choca con `toast-host`
   (`z-index:300`) y `sesion-guardia` (`z-index:1000`), que quedarían bajo la capa superior e inertes: necesita spec.
6. **Altura en móvil.** `max-height:calc(100vh - 40px)` (`modal.blade.php:188`): con la barra del navegador
   visible el pie con los botones puede quedar fuera. Corresponde `100dvh` con respaldo.
7. **Ids por defecto que chocan.** Dos modales sin `id` y con el mismo título (o sin título) comparten id
   (`modal.blade.php:23`) y responden juntos a `hf-modal-open`. Documentado (`:19-21`), no vigilado.
8. **Área táctil de la ×**: 28×28 px en modal y drawer (`modal.blade.php:236`, `drawer.blade.php:57`). Cumple 24,
   no los 44 de terreno; `plan-ui-tacto-y-movil.md` no los menciona.
9. **Cobertura:** `drawer` sin banco; paleta solo en Chromium; `DialogosCoherentesTest` valida cadenas, no
   comportamiento.

## 5. Carriles propuestos

Orden recomendado: A → B → C → D. A y B se pueden hacer ya. C y D dependen del kit multistack.

### A. `ui-dialogos-paridad` — arreglo a componentes existentes (no requiere decisión)

- **Alcance:** llevar `drawer` al contrato de `modal` (Esc en el elemento con `tabindex="-1"` y `.stop`, respaldo
  del foco inicial, `hf-drawer-open`/`hf-drawer-close`, limpieza de `aria-hidden`); Esc de `command-palette` fuera
  de `window`; resolver el apilado modal-sobre-drawer; `100dvh` en el modal; aviso en consola cuando falta el plugin
  Focus; corregir el comentario de `dropdown`.
- **Archivos:** `resources/views/components/{drawer,modal,command-palette,dropdown}.blade.php`,
  `tests/DialogosCoherentesTest.php`, banco nuevo `tests/navegador/dialogos-apilados.py` y su test Pest.
- **Tests de aceptación:** (1) ninguno de los tres diálogos enlaza Esc en `window`; (2) con un modal abierto desde
  un drawer, `elementFromPoint` en el centro devuelve el modal, Esc cierra solo el modal y el foco vuelve al botón
  del drawer, un segundo Esc cierra el drawer y el foco vuelve al disparador de la página; (3) 30 Tab con el drawer
  abierto no sacan el foco; (4) un `popover` abierto dentro del drawer se cierra con Esc sin cerrar el drawer;
  (5) el drawer abre por evento solo con su id; (6) sin el plugin Focus, la consola registra el error y Esc sigue
  cerrando.
- **Banco de navegador:** sí, Chromium y Firefox, por `~/bin/carga-segura`.
- **Choques:** `plan-style-css-seguro-barrido.md:65` edita los `style` de `modal` y `drawer`: este carril va
  **después** de que ese barrido esté en develop, y debe pasar su guarda sin tocarla. La corrección del texto de
  `README.md:293-294` ya es de `plan-ui-api-y-docs-coherentes`; aquí no se duplica.

### B. `ui-contrato-de-contraste` — documentación y prueba (no requiere decisión)

- **Alcance:** tabla por rol con el umbral garantizado y la razón medida en cada rama de tema (texto secundario,
  ayuda, foco, borde de control, borde flotante, velo), y una regla para el foco que cae sobre el velo. Sin cambiar
  ningún valor de color.
- **Archivos:** `DESIGN.md` (sección de tokens), test nuevo `tests/ContratoDeContrasteTest.php` que recalcula la
  tabla contra las hojas.
- **Tests de aceptación:** cada fila de la tabla coincide con el cálculo sobre las dos hojas en todas las ramas; el
  test falla si un token baja del umbral o si la tabla queda desactualizada.
- **Banco de navegador:** no.
- **Choques:** `kit-tokens-base` (otra sesión) reorganiza las hojas y los ayudantes `tokenHex`/`bloquesDeTema`:
  este carril va **después** y usa esos ayudantes.

### C. `kit-tokens-instalables` — depende del kit multistack (decisión 2 de la spec: canal)

- **Alcance:** que una app sin Composer instale la hoja de tokens: `exports` en `package.json` hacia
  `resources/css/hefesto-ui.css`, guía de «otra paleta, mismo contrato» y un modo de `scripts/a11y-check.py` que
  acepte una URL local del consumidor.
- **Archivos:** `package.json`, `README.md`, `scripts/a11y-check.py`.
- **Tests de aceptación:** un proyecto mínimo importa la hoja por el nombre del paquete y resuelve los tokens; el
  verificador devuelve salida distinta de cero ante una página con texto a menos de 4,5:1.
- **Banco de navegador:** sí (el verificador usa Playwright).
- **Depende de:** carril «Publicación» de la spec (`:174-175`) y de que César elija canal (git con etiqueta o
  GitHub Packages).

### D. `kit-dialog-multistack` — componente nuevo; requiere decisión de César

- **Decisión que falta:** Modal/Dialog no está en la primera ni en la segunda ola de la spec; solo Drawer. Hay que
  agregarlo a la segunda ola junto a Drawer, y decidir si la base común de los cinco stacks pasa a ser `<dialog>`
  nativo (resuelve apilado, inercia real y dependencia del plugin; obliga a mover `toast-host` y `sesion-guardia` a
  la capa superior).
- **Alcance:** `contracts/dialog.json` y `contracts/drawer.json`, CSS por componente, envoltorios React
  (`Dialog.tsx`, `Drawer.tsx`) y Astro (isla), comportamiento Alpine reutilizable (`hfDialog`), y Blade migrado.
- **Tests de aceptación:** los de A, corridos contra cada stack con el mismo banco; props iguales al contrato;
  axe sin violaciones con el diálogo abierto; paridad visual contra Blade en claro y oscuro.
- **Banco de navegador:** sí.
- **Depende de:** cimientos (`kit-cimientos-boton`) y de A, que fija el comportamiento de referencia.

### Qué queda del lado de cada consumidor (para avisar a su dueño)

Nada de esto depende del kit; el kit solo aporta después el componente común y la hoja de tokens.

- **hefesto-pos:** cambiar los dos `<section role="dialog">` (`app/page.tsx:63`, `components/operations.tsx:26`)
  por el `Dialog` que ya tiene en `components/ui/dialog.tsx`; `aria-label` en los botones de solo icono; subir
  `--muted` y los grises de `app/globals.css:2` a ≥ 4,5:1 y el foco de `:2` y `:9` a ≥ 3:1. Si la migración a
  Astro sigue adelante, conviene decidir antes dónde se arregla.
- **ordenia:** pasar los tres diálogos (`app/dashboard.tsx:31`, `app/secure-capture.tsx:3`) a `<dialog>` con
  `showModal()`; quitar `outline:0` del campo de captura y del buscador; subir los grises de `app/globals.css:2`.
- **arcop (los dos repos gemelos):** reescribir el `Modal` de `apps/gen-auditor/web/main.jsx:63` sobre `<dialog>` y
  usarlo también en `:220-222`, que hoy lo duplican en línea; foco opaco en `web/style.css:2` y `:20`; revisar los
  `outline:none` de `.search input` y `.add-domain input`.
- **Los tres**, cuando exista C: importar la hoja de tokens y mapear su paleta a los roles `--hf-*`. Cuando exista
  D: reemplazar su diálogo por el del kit.

## Lo que no se verificó

- Nada en navegador: el apilado modal/drawer (brecha 1), el efecto de Esc sobre un `popover` dentro del drawer y
  la degradación sin plugin Focus son lectura de código.
- El contraste de `--hf-danger-fg` y de los tonos de `toast-host` no se recalculó.
- Los consumidores se leyeron en ramas locales que no son develop/main; no se leyó ningún `.env`.
- Las ramas Astro de hefesto-pos no se abrieron.
