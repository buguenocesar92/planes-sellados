# Auditoría Gen-Auditor: diálogos nativos (CA-7), contraste y foco (CA-8) y texto legal de la Ley 21.719

**Verificación ajustada 2-dic: sin Xeon.** Regla de César (2-dic): en el Xeon solo se construye código y se corre el
test puntual de cada tarea (`node --test <archivo>`, rojo y verde). Fuera del local: `npm ci`, `npm test` completo,
`npm run build`/Vite, Playwright, `npx playwright install`, Chromium, los scripts de navegador y docker. Eso corre en
el CI hospedado de GitHub (`ubuntu-24.04`); la evidencia final la registra el orquestador tras publicar la PR.

**Orden decidido (2-dic, arquitecto): este carril va DESPUÉS de `fix/retirar-copia-php`.** Hoy el CI del repo solo
corre PHP (Pint, PHPStan, Pest) y no ejecuta ningún test Node de `apps/gen-auditor`: si este carril entrara primero,
`gh pr checks` en verde no probaría nada de lo que cambia. `retirar-copia-php`
(`/home/cesar/ai-worktrees/arcop-sistema-completo-retirar-php`) reescribe `ci.yml` a Node (`npm ci && npm run check`
en `apps/gen-auditor`, que corre `npm test` completo y `vite build`) y deja ya en el README la frase legal correcta.
Con eso fusionado, este carril tiene CI que prueba sus tres tests y su build, y su Tarea 4 agrega un job de navegador
para `dialog-check.mjs` y `ui-check.mjs`. Se descartó la alternativa (que este carril agregue su propio job Node sobre
el CI PHP): duplicaría el trabajo de `retirar-copia-php` y chocaría con su reescritura de `ci.yml`.

- **El orquestador**, después de fusionar `fix/retirar-copia-php` en `develop`, rebasa esta rama sobre
  `origin/develop` antes de lanzar al constructor. El constructor no rebasa ni cambia de rama.
- **Precondición, la comprueba el constructor antes de la Tarea 1** (desde la raíz del worktree):
  `test ! -e composer.json && test -f tests/retiro-copia-php.test.mjs && grep -q 'npm ci && npm run check' .github/workflows/ci.yml`.
  Si falla, el rebase no se hizo: `bloqueo.md` con la salida literal y no se empieza.

- Rama: `fix/auditoria-modales-contraste`, creada desde `origin/develop` @ `96734e2` (igual a `origin/main`) y
  **rebasada sobre `origin/develop` con `retirar-copia-php` ya fusionado** (ver «Orden decidido»). Los números de línea
  del diagnóstico son de `96734e2`; los reemplazos son por texto literal, así que el rebase no los afecta.
- Worktree: `/home/cesar/ai-worktrees/arcop-open-gen-auditor-sistema-completo-auditoria-modales-contraste`.
- Repo vigente: `arcop-open-gen-auditor-sistema-completo`. La copia `hefesto-arcop-open-gen-auditor` **no se toca**.
- Hallazgos que cubre: **CA-7** y **CA-8** del informe
  `~/Dev/reports/personal/auditoria-hefesto-arcop-open-gen-auditor-sistema-completo-20261201.md:88-109`, y la
  tarea **«Texto legal»** (orden de César del 2026-12-01; no tiene id en el informe).
- Contrato de referencia: `~/Dev/reports/personal/hefesto-laravel-ui-planes-borrador/diagnostico-modales-y-contraste.md`
  (§2 fila arcop, §3 fila CA-8, §5 «Qué queda del lado de cada consumidor»).
- Entidad: Hefesto. Cuatro tareas, un solo carril.

## Diagnóstico

Todo se verificó leyendo la base `96734e2`. Rutas relativas a la raíz del worktree.

**Pila del frontend.** `apps/gen-auditor/package.json`: Vite 8.3.4, React 19.3.1, `@vitejs/plugin-react` 6.1.2,
Tailwind 4.3.3, `@playwright/test` 1.56.1 (devDependency), Node `>=22.12` (el equipo tiene v22.23.4). Tests con
`node:test` (`"test": "node --test tests/*.test.js"`, `package.json:14`); modelo de estilo:
`apps/gen-auditor/tests/security.test.js:1` (`import test from 'node:test';import assert from 'node:assert/strict'`).
**No hay vitest ni testing-library.** Hay un script de navegador con Playwright, `apps/gen-auditor/scripts/ui-check.mjs`
(levanta Vite con `node_modules/vite/bin/vite.js` y recorre `/?demo=1`): es el modelo del test de comportamiento.
El CI de `96734e2` (`.github/workflows/ci.yml`) solo corre Pint, PHPStan, Pest y `composer audit` del paquete PHP:
**no corre nada de `apps/gen-auditor`**. Por eso este carril va después de `retirar-copia-php`, que lo pasa a Node.
No hay `node_modules` en el worktree ni Chromium de Playwright 1.56.1 en `~/.cache/ms-playwright`, y **no se
instalan en local** (regla del 2-dic): los tres tests de aceptación solo leen archivos con `node:fs` y corren sin
dependencias; lo que necesita Vite o Chromium corre en el CI.

### CA-7: confirmado

- `apps/gen-auditor/web/main.jsx:63`: componente `Modal` = `<div className="modal-scrim" onClick={onClose}><section
  className="modal" role="dialog" aria-modal="true" aria-label={title}>`. Sin trampa de foco, sin Esc. El
  `autoFocus` de su primer `<input>` solo existe si el primer campo es `<input>` (no `<select>` ni `<textarea>`).
- Otros tres diálogos copiados en línea, con el mismo defecto: `main.jsx:220` (desafío DNS, `aria-label="Verifica tu
  dominio"`), `main.jsx:221` (detalle de hallazgo) y `main.jsx:222-228` (detalle de activo, `modal wide`).
- 0 `onKeyDown`, 0 `Escape`, 0 `<dialog>`, 0 `showModal` en el archivo.
- **Defecto adicional que rompe la devolución del foco** (no estaba en el informe): `AssetTable`
  (`main.jsx:123`), `AssetsPanel` (`:133`) y `FindingsPanel` (`:135`) son funciones declaradas **dentro** de `App` y
  se usan como elementos (`<AssetTable compact/>` `:133`, `<AssetTable/>` `:179`, `<AssetsPanel/>` `:183`,
  `<FindingsPanel/>` `:184`). Cada render de `App` crea un tipo de componente nuevo y React remonta su DOM: al abrir
  el detalle de un activo, el botón que lo abrió se destruye y el foco no tiene adónde volver. No usan hooks, así que
  se pueden llamar como funciones (`{AssetTable({compact:true})}`) sin cambiar nada más.
- `style.css:2`: `.modal-scrim{position:fixed;…;z-index:100}` y `.modal{…;width:560px;max-width:100%;…}`;
  `style.css:44`: `.modal.wide{max-width:720px;…}`, que **anula** el `max-width:100%` y desborda en móvil (560 px en
  una pantalla de 390).
- Guía de plataforma consultada (modern-web-guidance: `dialog`, `light-dismiss-a-dialog`,
  `platform-controls-dismiss-dialog`, `prevent-page-scroll-under-modal-dialog`): `<dialog>` + `showModal()` da capa
  superior, fondo inerte, trampa de foco, Esc y gesto atrás, y devuelve el foco al disparador al cerrar; **no** se
  agregan `role="dialog"`, `aria-modal`, trampa manual ni manejador de Esc; nombre con `aria-labelledby`; nunca
  `display` fijo en `dialog`; `overscroll-behavior:contain` en `dialog:modal` y en `::backdrop` con
  `overflow:hidden`. `closedby` tiene soporte limitado (Chrome/Edge 134, Firefox 141, **no Safari**): Esc funciona
  igual sin él; el clic en el fondo necesita la alternativa por `pointerdown`/`pointerup` fuera del rectángulo.
  `overscroll-behavior` en contenedores no desplazables es mejora progresiva (sin detección ni alternativa).
- Consecuencias de pasar a capa superior: el aviso `.toast` (`z-index:150`) queda debajo y en el fondo inerte
  mientras hay un diálogo abierto. Hoy ningún flujo muestra un aviso con un diálogo abierto (los errores del
  formulario salen dentro, `main.jsx:63`; el aviso de éxito sale después de cerrar), así que no cambia nada visible.

### CA-8: confirmado, y más amplio que el informe

- Foco: `style.css:2` `button:focus-visible,input:focus-visible,select:focus-visible,textarea:focus-visible{outline:3px
  solid #4fd1c580;outline-offset:3px}` y `style.css:20` `.asset-table tbody tr:focus-visible{outline:3px solid
  #4fd1c580;…}`. Calculado: **1,37:1** sobre `#ffffff` (1,31:1 sobre `#eef2f7`); aun opaco, `#4fd1c5` da 1,87:1.
- Foco apagado (era «por confirmar» en el informe, `:112`): `.search input{…;outline:none}` y `.add-domain
  input{…;outline:none}` (`style.css:2`) tienen la misma especificidad (0,1,1) que `input:focus-visible` y van
  **después** en la misma línea: ganan. **Confirmado: esos dos campos no muestran foco.**
- Texto atenuado: 43 selectores con grises entre **1,65:1 y 4,40:1** (tabla abajo). El intento previo de
  `style.css:4-5` (`#687a90`) se queda en 4,40:1 sobre blanco y 3,91:1 sobre `#eef2f7`.
- Borde de campo: `input,select,textarea{…;border:1px solid #dbe2ec}` (`style.css:2`) = **1,30:1**; `.search` con
  `#e4e9f1` = 1,22:1 (WCAG 1.4.11 pide 3:1 para identificar el control).
- Tamaño: 94 declaraciones bajo 12 px (de 8 a 11,5 px), 19 de ellas en `@media`. La lista exacta es la salida roja
  del test de la Tarea 2.
- Área táctil: `.collapse-btn` (icono 16 px sin relleno), `.logout` (`padding:3px` + 17 px = 23 px) y
  `.toast>button` (icono 15 px) quedan bajo 24×24.
- Movimiento reducido: ya existe (`style.css:5`, `@media(prefers-reduced-motion:reduce)`); se conserva.
- **No hay modo oscuro**: ni `prefers-color-scheme` ni `color-scheme` en `style.css` ni en `index.html`. La app es
  clara con dos zonas oscuras (barra lateral `#111a2b`, aviso `#142737`, más el panel de bienvenida del login). Crear
  un tema oscuro sería un rediseño: queda fuera (ver «Fuera de alcance»).

**Colores congelados (instrucción de César vía coordinador).** La paleta Hefesto está por decidirse (la definitiva
será la de hefesto-studio.cl). Por eso: (1) los estilos nuevos usan solo `var(--hf-*)`; (2) la app **no carga** la
hoja del kit, así que se crea un único `web/tokens.css` con los nombres del kit y valores **tomados de la propia
app**; (3) los cuatro valores que cambian son colores que la app ya usa, elegidos como el más cercano que cumple, y
quedan marcados como PROVISIONALES; (4) el test calcula sobre lo que diga `tokens.css` al correr, así que cuando
César fije la paleta basta con editar ese archivo, y el test falla si la elegida no cumple.

Tokens del kit cuyos **nombres** se adoptan (`~/Dev/personal/hefesto-laravel-ui`, leído en
`/home/cesar/ai-worktrees/_lectura-hefesto-laravel-ui`, origin/develop `3100f62`, archivo
`resources/css/hefesto-ui.css`): `--hf-muted` `:50`, `--hf-hint` `:51`, `--hf-field-border` `:62`, `--hf-focus`
`:131` (claro) y `:215`/`:279` (oscuro); rama oscura aplicable a un subárbol con `[data-hf-theme="dark"]` `:231`.
Nota para César: el kit en develop es teal (claro) / ámbar (oscuro), con la marca brasa `--hf-brand-ember #dd7f4b`
y `--hf-brand-accent #feaf84` en `:36-37`; no coincide con la «línea Hefesto» descrita (fondo casi negro, coral).
Por eso no se copió ningún hexadecimal del kit.

| Token (tokens.css) | Valor hoy en la app | Valor provisional | Origen del valor | Peor caso medido |
|---|---|---|---|---|
| `--hf-focus` | `#4fd1c580` (1,37:1) | `#0d8d7c` | fondo de `.btn.primary` (`style.css:2`) | 3,65:1 sobre `#eef2f7`; 4,24:1 sobre la barra `#111a2b`; 3,72:1 sobre el aviso `#142737` |
| `--hf-muted` | `#687a90` y otros 20 grises (1,65–4,40:1) | `#53667c` | `.integration-options h3` (`style.css:2`) | 5,25:1 sobre `#eef2f7` |
| `--hf-hint` | (mismos grises) | `var(--hf-muted)` | ningún gris más claro de la app llega a 4,5:1 | igual que `--hf-muted` |
| `--hf-field-border` | `#dbe2ec` (1,30:1) | `#7b8799` | color de `.icon-btn` (`style.css:2`) | 3,39:1 sobre `#f5f7fb` |
| `--hf-muted` en `[data-hf-theme="dark"]` | `#65758f` en `.workspace-label` (3,73:1) | `#8693ac` | `.brand>div>span` (`style.css:2`) | 4,93:1 sobre `#142737` |

Por qué el foco sirve en todas las superficies con un solo valor: el anillo va **fuera** del elemento
(`outline-offset:3px`), así que se mide contra el fondo que lo rodea, no contra el relleno del botón. Sobre
`#183f40` (relleno del ítem activo de la barra) daría 2,81:1, pero el anillo no cae ahí: los ítems tienen 4 px de
margen y el anillo se aleja 6 px.

**Inventario de texto atenuado** (fórmula WCAG 2.x de luminancia relativa; fondo = superficie donde aparece; cuando
hay dos valores es porque una regla posterior o un `@media` también puede ganar):

| Selector | Color hoy | Fondo | Razón hoy | Con `--hf-muted` #53667c |
|---|---|---|---|---|
| `.muted` | #687a90 | #ffffff | 4.40 | 5.90 |
| `.eyebrow` | #8c97ab | #ffffff | 2.95 | 5.90 |
| `.eyebrow` | #8c97ab | #f5f7fb | 2.75 | 5.50 |
| `.breadcrumb` | #a0aabc | #ffffff | 2.34 | 5.90 |
| `.connection` | #8491a3 | #ffffff | 3.20 | 5.90 |
| `.page-heading p` | #687a90 | #f5f7fb | 4.10 | 5.50 |
| `.metric-label` | #687a90 | #ffffff | 4.40 | 5.90 |
| `.metric>small` | #687a90 | #ffffff | 4.40 | 5.90 |
| `.section-head p` | #687a90 | #ffffff | 4.40 | 5.90 |
| `.priority-row small` | #687a90 | #ffffff | 4.40 | 5.90 |
| `.badge.neutral` | #8691a4 | #f1f4f8 | 2.88 | 5.35 |
| `.tiny-chip` | #97a3b6 | #ffffff | 2.55 | 5.90 |
| `.evidence-grid p` | #687a90 | #f8fafc | 4.20 | 5.64 |
| `.compliance-panel>.eyebrow` | #a6b2bb | #fafcfb | 2.10 | 5.73 |
| `.compliance-panel>p` | #687a90 | #fafcfb | 4.27 | 5.73 |
| `.law-checks small` | #687a90 | #fafcfb | 4.27 | 5.73 |
| `.law-note` | #a1a9b6 | #fafcfb | 2.30 | 5.73 |
| `.right-card p` | #687a90 | #ffffff | 4.40 | 5.90 |
| `.tabs button` | #95a0b2 | #ffffff | 2.64 | 5.90 |
| `.traceability p` | #687a90 | #f8fafc | 4.20 | 5.64 |
| `th` | #98a3b2 | #fafbfd | 2.47 | 5.70 |
| `td` | #7c899b | #ffffff | 3.55 | 5.90 |
| `td small` | #a8b0bd | #ffffff | 2.19 | 5.90 |
| `.hash` | #8696ac | #ffffff | 3.01 | 5.90 |
| `.footnote` | #8c97ab | #ffffff | 2.95 | 5.90 |
| `.empty` | #b6bfcc | #ffffff | 1.86 | 5.90 |
| `.empty` | #b6bfcc | #eef2f7 | 1.65 | 5.25 |
| `.summary>span` | #99a4b4 | #ffffff | 2.52 | 5.90 |
| `.client-heading p` | #687a90 | #ffffff | 4.40 | 5.90 |
| `.score` | #8b9aaf | #fcfdff | 2.81 | 5.80 |
| `.add-domain` | #a8b7c7 | #fcfdff | 2.01 | 5.80 |
| `.notice` | #7c8eaa | #f2f6fb | 3.07 | 5.44 |
| `.draft-list p` | #8c99ab | #ffffff | 2.89 | 5.90 |
| `.draft-list small` | #a5afbc | #ffffff | 2.22 | 5.90 |
| `.integration>p` | #8c9aac | #ffffff | 2.86 | 5.90 |
| `.integration-options p` | #96a3b3 | #f8fafc | 2.45 | 5.64 |
| `.modal>p` | #8d9bad | #ffffff | 2.83 | 5.90 |
| `.field` | #738398 | #ffffff | 3.87 | 5.90 |
| `footer` | #a6b0bf | #f5f7fb | 2.04 | 5.50 |
| `.login-form>p` | #97a2b3 | #ffffff | 2.58 | 5.90 |
| `.divider` | #a7b1c1 | #ffffff | 2.16 | 5.90 |
| `.sla.ok` | #687a90 | #ffffff | 4.40 | 5.90 |
| `.asset-table th` | #8c97ab | #ffffff | 2.95 | 5.90 |
| `.board-col>header h2` | #687a90 | #eef2f7 | 3.91 | 5.25 |
| `.fcard .meta` | #8c97ab | #ffffff | 2.95 | 5.90 |
| `.workspace-label` (barra) | #65758f | #111a2b | 3.73 | zona oscura #8693ac: 5.62 |

Lo que ya cumple y no se toca: iconos de botones solo icono (`.icon-btn` `#7b8799` 3,64:1 sobre blanco y 3,39:1 sobre
`#f5f7fb`; `.collapse-btn` 4,58:1 y `.logout` 5,04:1 sobre `#111a2b`; `.toast>button` 5,93:1), texto de la barra salvo
`.workspace-label` (entre 5,52 y 9,30:1), `.law-checks>div>span:last-child` (`#526178`, 5,59:1), `td strong`
(`#4b596e`, 6,32:1), `.breadcrumb strong` (`#516079`, 5,66:1).

**Texto en color que tampoco cumple y queda PENDIENTE de la paleta** (no es gris atenuado: cambiarlo cambia el tono de
marca o de estado, y esos colores están congelados). Lo anoto para que el carril de paleta lo resuelva:

| Uso | Color | Fondo | Razón |
|---|---|---|---|
| Texto del botón primario (`.btn.primary`, blanco sobre teal) | `#ffffff` | `#0d8d7c` | **4,10:1** (12 px semibold: no es texto grande) |
| `.text-btn`, `.tabs button.selected`, `.loading`, `.cell-link:hover` | `#138979` / `#238e7a` / `#168b7a` / `#0d8d7c` | blanco | 4,30 / ≈4,1 / 4,19 / 4,10 |
| Insignias de estado `.badge.green` / `.amber` / `.red` | `#2a9b73` / `#b28224` / `#c86c6c` | sus fondos tintados | 3,15 / 3,21 / 3,26 |
| `.sla.overdue`, `.tabs .tab-count` | `#c86c6c` | blanco / `#fff0f0` | 3,61 / 3,26 |
| `.error` | `#ae6161` | `#fff0f0` | 4,05 |
| `.demo-banner`, `.privacy-notice`, `.audit-banner p` | `#418a79` / `#6c968b` / `#8ca99c` | sus fondos tintados | 3,79 / 2,96 / 2,34 |
| Cifras `.summary .red` / `.summary .amber` (25 px, texto grande: umbral 3:1) | `#cb6969` / `#b78a35` | blanco | 3,64 / 3,13 (cumplen 3:1) |
| Panel de bienvenida del login (texto sobre degradado radial `#17565a` → `#111d30`) | `#8298a6` / `#9ab4bc` / `#5fcab3` | depende del punto | 2,78–5,63 / 3,83–7,75: **por confirmar en navegador** |

### Texto legal: confirmado

Hecho de fondo (instrucción de César, corregida): la Ley 21.719 **no rige hoy**; su vigencia se postergó al **15 de
octubre de 2027** (Ley 21.855, BCN idNorma 1230520, fuente dada por César; no la abrí). Hoy rige la Ley 19.628. La
mención de la 21.719 se mantiene, con la fecha nueva, y se dice que el sistema ya está preparado para ella. Prohibido:
decir o dar a entender que «ya rige» / «vigente» / «en vigor» hoy, la fecha 1-dic-2026 como vigencia, y presentar a la
Agencia de Protección de Datos (o notificarle) como obligación actual.

Inventario (`git grep` de `21.719`, `21719`, `Agencia`, `1 de diciembre`, `1-dic`, `01-12-2026`, `ya rige`,
`vigente`, `vigencia`, `en vigor`, `obligatori` sobre la base; solo los que tocan la vigencia de la ley):

| Archivo:línea | Texto hoy | Problema | Acción |
|---|---|---|---|
| `apps/gen-auditor/web/main.jsx:159` (pie de la vista Privacidad, **público**) | «Transición normativa: Ley 21.719 desde el 01-12-2026. …» | fecha derogada como vigencia | Tarea 3 |
| `apps/gen-auditor/docs/SEGURIDAD.md:8` | «La Ley 21.719 entra en vigor el 01-12-2026. …» | fecha derogada, «en vigor» | Tarea 3 |
| `ESTADO-Y-PENDIENTES.md:83` | «transición Ley 21.719 (vigente desde 01-12-2026)» | «vigente desde», fecha derogada | Tarea 3 |
| `README.md:8` | «El ciclo ARCOP de la **Ley 21.719** — …» | presenta la 21.719 como la ley que se cumple hoy | **Resuelto por `retirar-copia-php`** (README nuevo con la frase legal correcta); aquí solo lo vigila el test |
| `composer.json:3` (`description`, pública en Packagist) | «El ciclo ARCOP de la Ley 21.719 (…)» | igual | **Desaparece**: `retirar-copia-php` borra `composer.json` |
| `CLAUDE.md:3` | «el ciclo ARCOP de la Ley 21.719 como panel Blade» | igual | `retirar-copia-php` reescribe `CLAUDE.md` sin esa frase; aquí no se toca |
| `CHANGELOG.md:139` | «solicitudes de la Ley 21.719» | registro histórico | No se reescribe la historia |
| `.github/workflows/ci.yml:27`, `src/Http/Controllers/RecepcionController.php:84` | comentarios internos («(Ley 21.719)», «21.719 pide poder demostrar…») | no hablan de vigencia | No se tocan |
| `apps/gen-auditor/server/app.js:249`, `apps/gen-auditor/sql/004_assets_remediation.sql:12`, `apps/gen-auditor/openapi.json:2775` | identificador de marco `CL-21719` | es un código de dato, no texto | No se toca (cambiarlo rompe el contrato de la API) |
| `apps/gen-auditor/docs/SEGURIDAD.md:5` | enlace a Academia Judicial cuya URL dice «crea-la-agencia» | es una URL de la fuente | No se toca |

No hay ninguna mención de «Agencia» como obligación ni de «ya rige» en la base. Las demás coincidencias de
`vigente`/`obligatori` son de autorizaciones, perfiles o campos («autorización vigente», «Notas · obligatorias»), no de
la ley.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Son cuatro diálogos que pasan a un componente común `Dialog` sobre
  el elemento nativo (extraer una función y borrar código duplicado, no un patrón), un archivo de variables CSS y un
  cambio de textos; no hay tres variantes de comportamiento ni acoplamiento probado que lo justifique.

## Reglas para el constructor (todas las tareas)

- TDD estricto: primero copias el test de la tarea **tal cual**, lo corres y confirmas que sale **rojo por la razón
  esperada**; luego el cambio mínimo; luego verde. Commit local por tarea con `git commit --only -- <rutas>`, mensaje
  en español, **sin atribución a IA** (ni `Co-Authored-By`).
- No editar este plan ni los tests de aceptación para hacerlos pasar. Si un test parece equivocado, escribe
  `.superpowers/minimax/auditoria-modales-contraste/bloqueo.md` con la evidencia y sigue con las tareas independientes.
- Verificación local **solo** con los `node --test <archivo>` de cada tarea, registrados con
  `bash $S/verificar.sh auditoria-modales-contraste <N> [--rojo] '<comando>'`
  (`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`); no tienen dependencias y corren directo.
  **Prohibido en local:** `npm ci`, `npm install`, `npm test`, `npm run build`, `vite`, `npx playwright install`,
  `node scripts/dialog-check.mjs`, `node scripts/ui-check.mjs`, cualquier navegador y docker. Los dos escáneres
  estáticos de la verificación final van por `~/bin/carga-segura <nombre> -- <comando>`. No exportar variables
  `CARGA_*` ni subir cupos.
- No tocar `.env`, `.githooks`, `CLAUDE.md`, `README.md`, `.github/` (salvo el job `navegador` que agrega la Tarea 4
  al final de `.github/workflows/ci.yml`), ni la copia `hefesto-arcop-open-gen-auditor` ni los worktrees `wt-*`. No
  push, merge, rebase ni cambio de rama. Nada de credenciales en código ni en logs.
- **No escribir hexadecimales nuevos** en `style.css`: lo nuevo usa `var(--hf-*)`. Los únicos hex permitidos en lo que
  agregas son los de `web/tokens.css` (copiados abajo) y el velo `#0c172c7a`, que se **mueve** de `.modal-scrim` a
  `.modal::backdrop` sin cambiar.
- No cambiar el aspecto más allá de lo que piden los tests (sin rediseño, sin tema oscuro, sin tocar colores de
  marca ni de estado).
- No agregar dependencias a `package.json`.
- Archivos nuevos (los tests, `dialog-check.mjs`, `tokens.css`): `git add -- <archivo>` antes de su
  `git commit --only`, porque `--only` no incluye archivos sin seguimiento.
- `.superpowers/` no se versiona en este repo: no lo agregues a ningún commit.

### Preparación

Ninguna (ajuste del 2-dic): no se corre `npm ci` ni se instala Chromium en local. Solo la precondición de «Orden
decidido».

## Tarea 1: diálogos nativos con `<dialog>` y `showModal()` (CA-7)

**Archivos:** `apps/gen-auditor/web/main.jsx`, `apps/gen-auditor/web/style.css`,
`apps/gen-auditor/tests/dialogos.test.js` (nuevo), `apps/gen-auditor/scripts/dialog-check.mjs` (nuevo).

**Comportamiento exacto.**

1. Import: `import React,{useState,useEffect,useRef,useId} from 'react';` (`main.jsx:1`).
2. Antes de `function Modal` (`main.jsx:63`), un componente de nivel superior y un ayudante, **exactamente**:

```jsx
// Diálogo modal nativo. <dialog> + showModal() da, sin código propio: capa superior, fondo inerte,
// trampa de foco, Esc (y gesto atrás en móvil) y devolución del foco al disparador al cerrar.
// No agregar role="dialog", aria-modal, trampa manual ni manejador de teclado.
// Para cerrar, SIEMPRE dialog.close() (los botones usan closeDialog): el evento close avisa a onClose
// y el padre limpia su estado. Desmontar el diálogo sin close() deja el foco en <body>.
function Dialog({labelledBy,onClose,lightDismiss=false,className='',children}){
 const ref=useRef(null),onCloseRef=useRef(onClose);onCloseRef.current=onClose;
 useEffect(()=>{const d=ref.current;
  // closedby="any": también cierra un clic en el fondo; "closerequest": solo Esc o gesto atrás.
  d.setAttribute('closedby',lightDismiss?'any':'closerequest');
  const handleClose=()=>onCloseRef.current();
  d.addEventListener('close',handleClose);
  // Safari aún no implementa closedby: clic en el fondo = pulsar y soltar fuera del rectángulo.
  const fallback=lightDismiss&&!('closedBy' in HTMLDialogElement.prototype);
  const outside=e=>{const r=d.getBoundingClientRect();return e.clientX<r.left||e.clientX>r.right||e.clientY<r.top||e.clientY>r.bottom;};
  let pressedOutside=false;const down=e=>{pressedOutside=outside(e);},up=e=>{if(pressedOutside&&outside(e))d.close();};
  if(fallback){d.addEventListener('pointerdown',down);d.addEventListener('pointerup',up);}
  d.showModal();
  // autoFocus de React corre antes de showModal() y se pierde: el foco inicial se da aquí.
  d.querySelector('[data-autofocus]')?.focus();
  return()=>{d.removeEventListener('close',handleClose);if(fallback){d.removeEventListener('pointerdown',down);d.removeEventListener('pointerup',up);}if(d.open)d.close();};
 },[]);
 return <dialog ref={ref} className={('modal '+className).trim()} aria-labelledby={labelledBy}>{children}</dialog>;
}
const closeDialog=e=>e.currentTarget.closest('dialog').close();
```

   Contrato: el padre monta `<Dialog>` cuando su estado no es nulo; el `<dialog>` se abre en el efecto de montaje con
   `showModal()`; **todo cierre pasa por `dialog.close()`** (Esc y gesto atrás los hace el navegador; los botones usan
   `closeDialog`); el evento `close` llama a `onClose` y el padre pone su estado en `null`. Así el navegador devuelve el
   foco al disparador. El `close()` de la limpieza es solo red de seguridad.
3. `Modal` (`main.jsx:63`) se reescribe sobre `Dialog`, **exactamente**:

```jsx
function Modal({title,fields,onSave,onClose}){const [busy,setBusy]=useState(false),[error,setError]=useState(''),titleId=useId();return <Dialog labelledBy={titleId} onClose={onClose}><div className="section-head"><h2 id={titleId}>{title}</h2><button type="button" className="icon-btn" aria-label="Cerrar" onClick={closeDialog}><X size={20}/></button></div><form onSubmit={async e=>{e.preventDefault();const form=e.currentTarget,dlg=form.closest('dialog');setBusy(true);setError('');try{await onSave(Object.fromEntries(new FormData(form)));dlg.close();}catch(err){setError(err.message);}finally{setBusy(false);}}}>{fields.map((f,i)=><label className="field" key={f.name}>{f.label}{f.options?<select data-autofocus={i===0||undefined} name={f.name} required>{f.options.map(x=><option key={x.value} value={x.value}>{x.label}</option>)}</select>:f.type==='textarea'?<textarea data-autofocus={i===0||undefined} name={f.name} required minLength={f.min||3} maxLength={f.max||4000} rows={4}/>:<input data-autofocus={i===0||undefined} name={f.name} type={f.type||'text'} required minLength={f.min||2} maxLength={f.max||160} placeholder={f.placeholder||''}/>}</label>)}{error&&<p className="error" role="alert">{error}</p>}<div className="modal-footer"><button type="button" className="btn secondary" onClick={closeDialog}>Cancelar</button><button className="btn primary" disabled={busy}>{busy?'Guardando…':'Guardar registro'}</button></div></form></Dialog>}
```

   Cambios respecto de hoy: `titleId=useId()` y `<h2 id={titleId}>`; el botón × y «Cancelar» usan `closeDialog`; el
   envío guarda `form` y `dlg` **antes** del `await` (después, `e.currentTarget` es `null`) y cierra con `dlg.close()`;
   `autoFocus` se reemplaza por `data-autofocus={i===0||undefined}` en el primer campo, sea `<input>`, `<select>` o
   `<textarea>`.
4. Los tres diálogos en línea (`main.jsx:220`, `:221`, `:222-228`) pasan a `<Dialog>`, quitando el `div.modal-scrim`,
   el `section` con `role`/`aria-modal`/`aria-label`/`stopPropagation`, y cerrando con `closeDialog`:
   - DNS: `<Dialog labelledBy="dlg-dns-title" onClose={()=>setDns(null)}>`, `<h2 id="dlg-dns-title">Verifica tu
     dominio</h2>`, × y «Entendido» con `onClick={closeDialog}` (`type="button"`). **Sin** `lightDismiss`: el valor TXT
     se muestra una sola vez y un clic perdido en el fondo lo haría perder.
   - Hallazgo: `<Dialog labelledBy="dlg-detail-title" lightDismiss onClose={()=>setDetail(null)}>`,
     `<h2 id="dlg-detail-title">{detail.title}</h2>`; × con `closeDialog`; «Planificar remediación» con
     `onClick={e=>{advance(detail,'start');closeDialog(e);}}` (cierra el detalle con `close()` para que el foco vuelva a
     la fila antes de que se abra el formulario).
   - Activo: `<Dialog labelledBy="dlg-asset-title" lightDismiss className="wide" onClose={()=>setAssetDetail(null)}>`,
     `<h2 id="dlg-asset-title">{assetDetail.name}</h2>`; × con `closeDialog`.
   - El contenido interior (párrafos, `pre`, pie, listas) no cambia.
   - Los formularios (`Modal`) tampoco llevan `lightDismiss`: hoy un clic en el velo borra lo escrito; con el cambio
     solo cierran Esc, × y «Cancelar». Es el único cambio de comportamiento visible y es a propósito.
5. `<AssetTable compact/>` → `{AssetTable({compact:true})}` (`main.jsx:133`); `<AssetTable/>` → `{AssetTable({})}`
   (`:179`); `{view==='security'&&assetTab==='assets'&&<AssetsPanel/>}` → `…&&AssetsPanel()}` (`:183`);
   `…&&<FindingsPanel/>}` → `…&&FindingsPanel()}` (`:184`). Nada más cambia en esas funciones.
6. `style.css`: borrar la regla `.modal-scrim{…}` entera (`:2`; `.mobile-scrim` se queda); en `:44` cambiar
   `.modal.wide{max-width:720px;…}` por `.modal.wide{max-width:min(720px,calc(100% - 40px));max-height:86vh;overflow-y:auto}`;
   y agregar al final del archivo:

```css
/* ── Diálogos nativos (CA-7) ──────────────────────────────────────────────
   El velo es el ::backdrop del <dialog>. Sin `display` en dialog: anularía el estado cerrado. */
dialog.modal{border:0;color:inherit;max-width:calc(100% - 40px)}
dialog.modal:modal{overscroll-behavior:contain}
.modal::backdrop{background:#0c172c7a;backdrop-filter:blur(3px);overflow:hidden;overscroll-behavior:contain}
```

**Test de aceptación (estático, sin dependencias)** — `apps/gen-auditor/tests/dialogos.test.js`, tal cual:

```js
// CA-7 (auditoría 2026-12-01): los diálogos son <dialog> nativos abiertos con showModal().
// Guarda estática sin dependencias; el comportamiento real (trampa, Esc, foco devuelto) lo mide
// scripts/dialog-check.mjs en Chromium.
import test from 'node:test';import assert from 'node:assert/strict';import {readFileSync} from 'node:fs';

// Sin comentarios: el código puede EXPLICAR por qué no hay role="dialog" sin que el conteo lo tome.
const jsx=readFileSync(new URL('../web/main.jsx',import.meta.url),'utf8').replace(/\/\*[\s\S]*?\*\//g,'').replace(/(^|[\s;{}])\/\/[^\n]*/g,'$1');
const css=readFileSync(new URL('../web/style.css',import.meta.url),'utf8');
const count=re=>(jsx.match(re)||[]).length;

test('no quedan diálogos hechos a mano',()=>{
 assert.equal(count(/role="dialog"/g),0,'role="dialog" manual');
 assert.equal(count(/aria-modal/g),0,'aria-modal manual (el modal nativo ya lo expone)');
 assert.equal(count(/modal-scrim/g),0,'velo propio .modal-scrim');
 assert.equal(count(/\bautoFocus\b/g),0,'autoFocus de React: se aplica antes de showModal() y se pierde; usar data-autofocus');
 assert.ok(!/\.modal-scrim\b/.test(css),'regla .modal-scrim muerta en style.css');
});

test('un único <dialog> común, abierto con showModal() y nombrado por su título',()=>{
 assert.equal(count(/<dialog\b/g),1,'debe haber exactamente un <dialog> (el componente común Dialog)');
 const m=/function Dialog\(\{([^}]*)\}\)\{([\s\S]*?)\n\}/.exec(jsx);
 assert.ok(m,'falta function Dialog({...}){...} de nivel superior');
 const [,props,body]=m;
 for(const p of ['labelledBy','onClose','lightDismiss','className','children'])assert.match(props,new RegExp('\\b'+p+'\\b'),`Dialog no recibe ${p}`);
 assert.match(body,/\.showModal\(\)/,'Dialog no llama showModal()');
 assert.doesNotMatch(body,/\.show\(\)/,'show() no es modal');
 assert.match(body,/<dialog\b[^>]*aria-labelledby=\{labelledBy\}/,'el <dialog> no usa aria-labelledby={labelledBy}');
 assert.match(body,/addEventListener\('close'/,'Dialog no escucha el evento close');
 assert.match(body,/closedby/,'Dialog no fija closedby');
 assert.match(body,/'closedBy' in HTMLDialogElement\.prototype/,'falta la alternativa de cierre por fondo donde no hay closedby (Safari)');
 assert.match(body,/data-autofocus/,'Dialog no aplica el foco inicial data-autofocus');
 assert.doesNotMatch(body,/key(down|up)|Escape/,'Esc lo da el navegador: sin manejador propio');
});

test('los cuatro diálogos usan Dialog con un título enlazado',()=>{
 const uses=[...jsx.matchAll(/<Dialog\b((?:=>|[^>])*?)>/g)].map(x=>x[1]);
 assert.equal(uses.length,4,`se esperan 4 usos de <Dialog> (formulario, DNS, hallazgo, activo); hay ${uses.length}`);
 for(const u of uses){
  const id=/labelledBy=\{?["']?([\w-]+|titleId)["']?\}?/.exec(u);assert.ok(id,`<Dialog${u}> sin labelledBy`);
  if(id[1]!=='titleId')assert.match(jsx,new RegExp(`id="${id[1]}"`),`no hay un elemento con id="${id[1]}"`);
 }
 assert.match(jsx,/titleId=useId\(\)/,'Modal debe generar el id de su título con useId()');
 // Formularios y el desafío DNS (valor que se muestra una sola vez) no se cierran por un clic en el fondo.
 const light=uses.filter(u=>/lightDismiss/.test(u)).length;
 assert.equal(light,2,'solo los dos diálogos de consulta (hallazgo y activo) llevan lightDismiss');
});

test('los cierres pasan por dialog.close() para que el navegador devuelva el foco',()=>{
 assert.match(jsx,/closest\('dialog'\)\.close\(\)/,'los botones Cerrar/Cancelar/Entendido deben cerrar el <dialog>');
 assert.doesNotMatch(jsx,/onClick=\{\(\)=>set(Dns|Detail|AssetDetail)\(null\)\}/,'cerrar poniendo el estado en null desmonta sin close(): el foco cae en <body>');
 // Componentes declarados DENTRO de App: usados como <X/> se remontan en cada render y destruyen el
 // botón que abrió el diálogo, así que el foco no tiene adónde volver. Se llaman como funciones.
 for(const c of ['AssetTable','AssetsPanel','FindingsPanel'])assert.doesNotMatch(jsx,new RegExp('<'+c+'\\b'),`<${c}/> se remonta en cada render; llamar ${c}(...)`);
});

test('estilos del <dialog> nativo: velo en ::backdrop, sin display fijo y ancho dentro de la pantalla',()=>{
 assert.match(css,/\.modal::backdrop\s*\{[^}]*background/,'falta .modal::backdrop con el velo');
 assert.match(css,/\.modal::backdrop\s*\{[^}]*overscroll-behavior:\s*contain/,'el fondo debe contener el scroll');
 assert.doesNotMatch(css,/(^|[},])\s*dialog(\.modal)?\s*\{[^}]*display\s*:/,'display fijo en dialog anula el estado cerrado');
 assert.match(css,/\.modal\.wide\s*\{[^}]*max-width:\s*min\(720px,\s*calc\(100% - 40px\)\)/,'.modal.wide desborda en móvil');
});
```

Rojo esperado en la base: los 5 casos fallan (`role="dialog" manual 4 !== 0`, «debe haber exactamente un <dialog>»,
etc.). Comprobado por el arquitecto sobre una copia de la base: 0/5 en la base y 5/5 con el arreglo descrito.

**Test de comportamiento en navegador** — `apps/gen-auditor/scripts/dialog-check.mjs`, tal cual (mismo patrón que
`scripts/ui-check.mjs`; no se pudo correr al planificar porque no había dependencias instaladas):

```js
// CA-7 en navegador real (Chromium de @playwright/test, ya en devDependencies). Mismo patrón que
// scripts/ui-check.mjs: levanta Vite en modo demostración y recorre los diálogos con TECLADO.
// Sale con código distinto de 0 ante el primer fallo. Uso: node scripts/dialog-check.mjs
import {fileURLToPath} from 'node:url';
import {chromium} from '@playwright/test';import {spawn} from 'node:child_process';import {setTimeout as delay} from 'node:timers/promises';
process.chdir(fileURLToPath(new URL('../',import.meta.url)));
const PORT=process.env.DIALOG_CHECK_PORT||'5179',BASE=`http://127.0.0.1:${PORT}`;
const server=spawn(process.execPath,['node_modules/vite/bin/vite.js','--host','127.0.0.1','--port',PORT,'--strictPort'],{stdio:'ignore'});let browser;
const fail=m=>{throw new Error(m);};
try{
 for(let n=0;n<50;n++){try{const r=await fetch(BASE);if(r.ok)break;}catch{}await delay(200);}
 browser=await chromium.launch({headless:true});
 const page=await browser.newPage({viewport:{width:1440,height:1000},reducedMotion:'reduce'});
 const errors=[];page.on('pageerror',e=>errors.push(e.message));
 const dialogs=()=>page.locator('dialog[open]');
 const focusInsideDialog=()=>page.evaluate(()=>{const d=document.querySelector('dialog[open]');return !!d&&d.contains(document.activeElement);});
 const activeText=()=>page.evaluate(()=>(document.activeElement?.textContent||'').trim());
 const isModal=()=>page.evaluate(()=>document.querySelector('dialog[open]')?.matches(':modal')===true);
 async function openWithKeyboard(locator){await locator.focus();await page.keyboard.press('Enter');await dialogs().first().waitFor();}
 async function expectClosedAndFocusOn(text,step){
  await page.waitForFunction(()=>!document.querySelector('dialog[open]'));
  const t=await activeText();if(!t.includes(text))fail(`${step}: el foco no volvió al disparador («${text}»); está en «${t}»`);
 }
 await page.goto(`${BASE}/?demo=1`);await page.getByRole('heading',{name:'Dashboard de gobernanza'}).waitFor();

 // 1. Formulario: nombre accesible, foco inicial, trampa, Esc, foco devuelto, el fondo NO lo cierra.
 await page.getByRole('button',{name:/Seguridad externa/}).click();
 const nuevo=page.getByRole('button',{name:'Nuevo cliente'});
 await openWithKeyboard(nuevo);
 if(await page.getByRole('dialog',{name:'Nuevo cliente'}).count()!==1)fail('1: el diálogo no se llama «Nuevo cliente» (aria-labelledby)');
 if(!await isModal())fail('1: el diálogo no está abierto con showModal() (:modal)');
 if(await page.evaluate(()=>document.activeElement?.getAttribute('name'))!=='name')fail('1: el foco inicial no está en el primer campo');
 for(let i=0;i<25;i++){await page.keyboard.press('Tab');if(!await focusInsideDialog())fail(`1: el Tab ${i+1} sacó el foco del diálogo`);}
 for(let i=0;i<5;i++){await page.keyboard.press('Shift+Tab');if(!await focusInsideDialog())fail(`1: Shift+Tab ${i+1} sacó el foco del diálogo`);}
 await page.mouse.click(5,5);await delay(150);
 if(await dialogs().count()!==1)fail('1: un clic en el fondo cerró un formulario (debe quedar abierto)');
 await page.keyboard.press('Escape');await expectClosedAndFocusOn('Nuevo cliente','1 (Esc)');

 // 2. Guardar en demostración: cierra, devuelve el foco y muestra el aviso.
 await openWithKeyboard(nuevo);
 await page.keyboard.type('Cliente de prueba');await page.keyboard.press('Tab');await page.keyboard.type('Servicio de prueba');
 await page.keyboard.press('Enter');await expectClosedAndFocusOn('Nuevo cliente','2 (guardar)');
 await page.getByRole('status').filter({hasText:'Demostración'}).waitFor();

 // 3. Detalle de activo: abrir desde la tabla, cerrar con el botón Cerrar (teclado), foco devuelto.
 await page.getByRole('button',{name:'Activos',exact:true}).click();
 const portal=page.getByRole('button',{name:'Portal Web'});
 await openWithKeyboard(portal);
 if(await page.getByRole('dialog',{name:'Portal Web'}).count()!==1)fail('3: el detalle de activo no se nombra por su título');
 await page.getByRole('dialog').getByRole('button',{name:'Cerrar'}).focus();await page.keyboard.press('Enter');
 await expectClosedAndFocusOn('Portal Web','3 (Cerrar)');
 // 3b. Esc también, y el clic en el fondo SÍ cierra un diálogo de consulta.
 await openWithKeyboard(portal);await page.keyboard.press('Escape');await expectClosedAndFocusOn('Portal Web','3b (Esc)');
 await openWithKeyboard(portal);await page.mouse.click(5,5);
 await page.waitForFunction(()=>!document.querySelector('dialog[open]'),null,{timeout:2000}).catch(()=>fail('3b: el clic en el fondo no cerró el detalle de activo'));

 // 4. Detalle de hallazgo desde el tablero → «Planificar remediación» abre el formulario; al cerrarlo
 //    el foco vuelve a la fila que abrió el primero.
 await page.getByRole('button',{name:'Gobernanza',exact:true}).click();
 const fila=page.getByRole('button',{name:/Content-Security-Policy no observada/}).first();
 await openWithKeyboard(fila);
 if(await page.getByRole('dialog',{name:'Content-Security-Policy no observada'}).count()!==1)fail('4: el detalle de hallazgo no se nombra por su título');
 await page.getByRole('dialog').getByRole('button',{name:/Planificar remediación/}).click();
 await page.getByRole('dialog',{name:'Iniciar tratamiento'}).waitFor();
 if(await dialogs().count()!==1)fail('4: quedaron dos diálogos abiertos');
 await page.keyboard.press('Escape');await expectClosedAndFocusOn('Content-Security-Policy no observada','4 (Esc tras Planificar)');

 // 5. Móvil: el diálogo ancho cabe en la pantalla.
 await page.setViewportSize({width:390,height:844});
 await page.getByRole('button',{name:'Abrir navegación'}).click();await page.getByRole('button',{name:'Activos',exact:true}).click();
 await openWithKeyboard(page.getByRole('button',{name:'Portal Web'}));
 const box=await dialogs().first().boundingBox();
 if(!box||box.x<0||box.x+box.width>390)fail(`5: el diálogo desborda en 390 px (${JSON.stringify(box)})`);
 await page.keyboard.press('Escape');

 if(errors.length)fail(errors.join('\n'));
 console.log('DIALOG PASS: nombre, foco inicial, trampa con Tab/Shift+Tab, Esc, botón Cerrar, foco devuelto, fondo según tipo, encadenado y móvil.');
}finally{if(browser)await browser.close();server.kill('SIGTERM');}
```

Rojo esperado en la base: falla en el paso 1 (no hay `dialog[open]`; `waitFor` agota el tiempo) o en la trampa de
foco. **No se ejecuta en local (regla del 2-dic):** el constructor solo crea el archivo tal cual. Lo corre el job
`navegador` del CI (Tarea 4); hasta que esa PR tenga checks, el comportamiento en navegador queda **no verificado**.

**Verificación** (local, solo el test puntual):

```bash
cd /home/cesar/ai-worktrees/arcop-open-gen-auditor-sistema-completo-auditoria-modales-contraste/apps/gen-auditor
bash $S/verificar.sh auditoria-modales-contraste 1 --rojo 'node --test tests/dialogos.test.js'   # antes del cambio: # fail 5
bash $S/verificar.sh auditoria-modales-contraste 1 'node --test tests/dialogos.test.js'          # → # pass 5, # fail 0
```

`npm run build` (sintaxis JSX real) y `dialog-check.mjs` quedan para el CI: el primero en el job `test`
(`npm run check`), el segundo en el job `navegador`.

**Commit:** `git commit --only -- apps/gen-auditor/web/main.jsx apps/gen-auditor/web/style.css apps/gen-auditor/tests/dialogos.test.js apps/gen-auditor/scripts/dialog-check.mjs -m "fix(gen-auditor): diálogos con <dialog> nativo y showModal() para atrapar el foco, cerrar con Esc y devolver el foco (CA-7)"`

## Tarea 2: tokens `--hf-*`, foco visible, texto atenuado, borde de campo, tamaño mínimo y área táctil (CA-8)

**Archivos:** `apps/gen-auditor/web/tokens.css` (nuevo), `apps/gen-auditor/web/style.css`,
`apps/gen-auditor/web/main.jsx`, `apps/gen-auditor/tests/accesibilidad-css.test.js` (nuevo).

**Comportamiento exacto.**

1. Crear `apps/gen-auditor/web/tokens.css`, **exactamente**:

```css
/* Tokens de rol de Gen-Auditor con los NOMBRES del kit hefesto-laravel-ui
   (resources/css/hefesto-ui.css, origin/develop 3100f62): --hf-muted :50, --hf-hint :51,
   --hf-field-border :62, --hf-focus :131; rama oscura por atributo [data-hf-theme="dark"] :231.
   La app no carga la hoja del kit: estos son valores LOCALES tomados de la propia app.

   PROVISIONAL hasta que César fije la paleta Hefesto (los colores de la línea están congelados).
   Ningún valor es nuevo: los cuatro que cambian respecto de hoy son colores que la app ya usa,
   elegidos como el más cercano que cumple. tests/accesibilidad-css.test.js mide la razón WCAG
   sobre lo que diga este archivo AL CORRER: cambiar la paleta aquí no requiere tocar el test,
   y el test falla si la paleta elegida no cumple. */
:root {
  /* Foco (WCAG 2.4.7 / 1.4.11, ≥ 3:1). Antes #4fd1c580 (1,37:1 sobre blanco). Es el teal del
     botón primario: 4,10:1 sobre blanco, 3,65:1 sobre #eef2f7 y 4,24:1 sobre la barra #111a2b. */
  --hf-focus: #0d8d7c;
  /* Texto atenuado (≥ 4,5:1). Antes #687a90 y una veintena de grises entre 1,9 y 4,4:1. Es el
     gris de `.integration-options h3`: 5,25:1 en el peor fondo claro (#eef2f7). */
  --hf-muted: #53667c;
  /* Ayuda/terciario: misma tinta mientras no haya paleta; ningún gris más claro de la app cumple. */
  --hf-hint: var(--hf-muted);
  /* Borde de campo (≥ 3:1). Antes #dbe2ec (1,30:1). Es el gris de `.icon-btn`: 3,64:1 sobre
     blanco, 3,39:1 sobre #f5f7fb. */
  --hf-field-border: #7b8799;
}
/* Zonas oscuras dentro del tema claro (barra lateral, aviso flotante): misma mecánica que el kit. */
[data-hf-theme="dark"] {
  /* Gris de `.brand>div>span`: 5,62:1 sobre #111a2b, 4,93:1 sobre #142737. */
  --hf-muted: #8693ac;
  --hf-hint: var(--hf-muted);
}
```

2. `main.jsx:4`: `import './style.css';` → `import './tokens.css';import './style.css';` (tokens primero).
3. `main.jsx:153`: el `<aside className={'sidebar '+…}>` recibe `data-hf-theme="dark"`; `main.jsx:229`: el
   `<div className="toast" role="status">` recibe `data-hf-theme="dark"`. Nada más cambia en esas etiquetas.
4. `style.css:2`: reemplazar las **dos** apariciones de `#4fd1c580` (`:2` en la regla de `:focus-visible` y `:20` en
   `.asset-table tbody tr:focus-visible`) por `var(--hf-focus)`. Después de esto, `4fd1c5` no debe aparecer en el
   archivo.
5. `style.css:4-5`: borrar el comentario `/* Improve small text contrast… */` y la regla de color `#687a90` con su
   `.metric-label{font-size:11px}.metric>small{font-size:10px}`; **conservar**
   `@media(prefers-reduced-motion:reduce){*{transition:none!important;scroll-behavior:auto!important}}` en su lugar.
6. Agregar **al final** de `style.css` (después del bloque de diálogos de la Tarea 1), **exactamente**:

```css
/* ── Accesibilidad (CA-8, auditoría 2026-12-01) ─────────────────────────────
   Va AL FINAL a propósito: mismo selector y misma especificidad que las reglas
   de arriba, así que gana por orden (también sobre las de @media anteriores).
   Los valores salen de web/tokens.css; el test tests/accesibilidad-css.test.js
   recalcula el contraste sobre ellos. No poner hex aquí. */

/* Foco visible y opaco (2.4.7, 1.4.11). */
button:focus-visible,input:focus-visible,select:focus-visible,textarea:focus-visible{outline:3px solid var(--hf-focus);outline-offset:3px}
.asset-table tbody tr:focus-visible{outline:3px solid var(--hf-focus);outline-offset:-3px}
/* Estos dos campos apagan su outline (`outline:none`): el anillo lo dibuja el contenedor. */
.search:focus-within,.add-domain:focus-within{outline:3px solid var(--hf-focus);outline-offset:2px}

/* Borde de campo ≥ 3:1 (1.4.11). */
input,select,textarea{border:1px solid var(--hf-field-border)}
.search{border:1px solid var(--hf-field-border)}

/* Texto atenuado ≥ 4,5:1 (1.4.3). */
.muted,.eyebrow,.breadcrumb,.connection,.page-heading p,.metric-label,.metric>small,.section-head p,.priority-row small,.badge.neutral,.tiny-chip,.evidence-grid p,.compliance-panel>.eyebrow,.compliance-panel>p,.law-checks small,.law-note,.right-card p,.tabs button,.traceability p,th,td,td small,.hash,.footnote,.empty,.summary>span,.client-heading p,.score,.add-domain,.notice,.draft-list p,.draft-list small,.integration>p,.integration-options p,.modal>p,.field,footer,.login-form>p,.divider,.sla.ok,.asset-table th,.board-col>header h2,.fcard .meta,.workspace-label{color:var(--hf-muted)}

/* Tamaño mínimo: 12 px el texto, 11 px los rótulos cortos en mayúsculas, contadores e iniciales. */
.eyebrow,.workspace-label,.brand>div>span,.tiny-chip,.compliance-panel>.eyebrow,.login-story .eyebrow,.asset-table th,.board-col>header h2,.badge,.nav-item i,.tabs .tab-count,.board-col>header .count,.add-domain kbd,.avatar{font-size:11px}
small,code,pre,.mono,table,.client-avatar,th,td strong,td small,.breadcrumb,.btn.compact,.connection,.client-heading p,.compliance-panel>.muted,.compliance-panel>p,.demo-banner,.demo-banner button,.divider,.domain-row>strong,.draft-list p,.empty,.evidence-grid button>span,.evidence-grid p,.evidence-grid strong,.fcard .meta,.field,footer,.footnote,.hash,.hash-value,.heading-actions .btn,.integration-options code,.integration-options p,.law-checks>div>span:last-child,.law-checks small,.law-note,.loading,.login-form .small,.login-pills,.login-story>small,.metric>small,.metric-label,.notice,.page-heading p,.priority-row small,.priority-row strong,.privacy-notice,.profile small,.profile strong,.right-card p,.score,.search input,.add-domain input,.section-head p,.sidebar-note>span,.sidebar-note p,.sla,.summary>span,.tabs button,.text-btn,.toast,.top-actions select,.traceability p,.traceability strong,.audit-banner p{font-size:12px}

/* El botón del aviso de demostración se queda solo con su icono en móvil (font-size:0): se repone
   aquí porque la regla de 12 px de arriba anula la de @media anterior. */
@media(max-width:700px){.demo-banner button{font-size:0}}

/* Área táctil ≥ 24×24 en los botones solo icono que no llegaban (2.5.8). */
.collapse-btn,.logout,.toast>button{display:inline-flex;align-items:center;justify-content:center;min-width:24px;min-height:24px}
```

   Va al final a propósito: mismo selector, misma especificidad, gana por orden también sobre los `@media`
   anteriores. Eso obliga a reponer `.demo-banner button{font-size:0}` en móvil (lo hace el propio bloque).

**Test de aceptación** — `apps/gen-auditor/tests/accesibilidad-css.test.js`, tal cual:

```js
// CA-8 (auditoría 2026-12-01): foco visible, contraste por rol, tamaño mínimo de texto y área táctil.
// Sin dependencias: lee web/tokens.css y web/style.css y calcula la razón de contraste WCAG 2.x
// (luminancia relativa) sobre el valor que los tokens --hf-* tengan AL CORRER. Si la paleta
// cambia (decisión pendiente de César), el test vuelve a medir y falla si la elegida no cumple.
import test from 'node:test';import assert from 'node:assert/strict';import {readFileSync,existsSync} from 'node:fs';

const web=new URL('../web/',import.meta.url);
const read=f=>readFileSync(new URL(f,web),'utf8');

// ── Parser mínimo de CSS plano (sin anidamiento): reglas en orden de documento ──────────────
function parse(css){
 css=css.replace(/\/\*[\s\S]*?\*\//g,'').replace(/@import[^;]*;/g,'');
 const rules=[],media=[];let pos=0;
 while(pos<css.length){
  const o=css.indexOf('{',pos),c=css.indexOf('}',pos);
  if(o===-1&&c===-1)break;
  if(o!==-1&&(c===-1||o<c)){
   const head=css.slice(pos,o).trim();
   if(head.startsWith('@')){media.push(head);pos=o+1;continue;}
   const close=css.indexOf('}',o),decls=[];
   for(const d of css.slice(o+1,close).split(';')){const i=d.indexOf(':');if(i>0)decls.push([d.slice(0,i).trim().toLowerCase(),d.slice(i+1).trim()]);}
   rules.push({selectors:head.split(',').map(s=>s.trim().replace(/\s+/g,' ')),media:media.join(' '),decls});
   pos=close+1;
  }else{media.pop();pos=c+1;}
 }
 return rules;
}
// Declaraciones que pueden quedar vigentes para un selector EXACTO: una declaración sin @media
// posterior anula a las anteriores (misma especificidad, gana la última); una dentro de @media
// se suma porque gana en su condición.
function candidates(rules,selector,props){
 props=[].concat(props);let out=[];
 for(const r of rules){if(!r.selectors.includes(selector))continue;
  for(const [p,v] of r.decls){if(!props.includes(p))continue;if(!r.media)out=[];out.push({value:v.replace(/\s*!important$/,''),media:r.media});}}
 return out;
}

// ── Tokens --hf-* (nombres del kit hefesto-laravel-ui; valores locales provisionales) ─────
function scope(rules,sel){const m={};for(const r of rules)if(r.selectors.includes(sel))for(const [p,v] of r.decls)if(p.startsWith('--hf-'))m[p]=v;return m;}
function loadTokens(){
 assert.ok(existsSync(new URL('tokens.css',web)),'falta apps/gen-auditor/web/tokens.css');
 const rules=parse(read('tokens.css'));const light=scope(rules,':root');
 return {light,dark:{...light,...scope(rules,'[data-hf-theme="dark"]')}};
}
function resolve(value,vars,depth=0){
 value=value.trim();
 const v=/^var\((--hf-[a-z0-9-]+)\)$/i.exec(value);
 if(v){assert.ok(depth<8,'ciclo de var()');assert.ok(vars[v[1]],`token ${v[1]} no definido en tokens.css`);return resolve(vars[v[1]],vars,depth+1);}
 if(value.toLowerCase()==='white')return '#ffffff';
 const h=/^#([0-9a-f]{3}|[0-9a-f]{6})$/i.exec(value);
 assert.ok(h,`valor no resoluble a un color opaco: «${value}» (los tokens de texto, foco y borde no admiten transparencia)`);
 const x=h[1].toLowerCase();return '#'+(x.length===3?[...x].map(c=>c+c).join(''):x);
}

// ── Fórmula WCAG 2.x ────────────────────────────────────────────────────────────────────────
const lin=c=>{c/=255;return c<=0.04045?c/12.92:((c+0.055)/1.055)**2.4;};
const lum=h=>{const n=parseInt(h.slice(1),16);return 0.2126*lin(n>>16&255)+0.7152*lin(n>>8&255)+0.0722*lin(n&255);};
const ratio=(a,b)=>{const x=lum(a),y=lum(b);return (Math.max(x,y)+0.05)/(Math.min(x,y)+0.05);};

// Fondos reales: se leen de style.css (último `background` sin @media del selector). Un degradado
// aporta todos sus colores. Un fondo con transparencia (#rrggbbaa) se rechaza: no es superficie.
function surface(rules,sel,vars){
 const c=candidates(rules,sel,['background','background-color']).filter(x=>!x.media);
 assert.ok(c.length,`style.css no declara fondo para «${sel}»`);
 const found=c.at(-1).value.match(/#[0-9a-f]{3,8}\b|\bwhite\b|var\(--hf-[a-z0-9-]+\)/gi)||[];
 assert.ok(found.length,`fondo sin color legible en «${sel}»: ${c.at(-1).value}`);
 return found.map(x=>resolve(x,vars));
}

const LIGHT_SURFACES=[':root','.card','.modal','.topbar','.login-shell','.board-col','th','.notice','.evidence-grid>button','.traceability','.mini-row','.badge.neutral','.domains','.compliance-panel','.priority-row:hover','.asset-table tbody tr:hover','.integration-options article'];
const DARK_SURFACES=['.sidebar','.nav-item:hover','.sidebar-note','.toast'];
const FIELD_SURFACES=[':root','.card','.modal','.topbar','.login-shell'];
// Texto atenuado (gris secundario) que hoy queda bajo 4,5:1: debe salir de --hf-muted o --hf-hint.
const MUTED_SELECTORS=['.muted','.eyebrow','.breadcrumb','.connection','.page-heading p','.metric-label','.metric>small','.section-head p','.priority-row small','.badge.neutral','.tiny-chip','.evidence-grid p','.compliance-panel>.eyebrow','.compliance-panel>p','.law-checks small','.law-note','.right-card p','.tabs button','.traceability p','th','td','td small','.hash','.footnote','.empty','.summary>span','.client-heading p','.score','.add-domain','.notice','.draft-list p','.draft-list small','.integration>p','.integration-options p','.modal>p','.field','footer','.login-form>p','.divider','.sla.ok','.asset-table th','.board-col>header h2','.fcard .meta'];
const FOCUS_SELECTORS=['button:focus-visible','input:focus-visible','select:focus-visible','textarea:focus-visible','.asset-table tbody tr:focus-visible','.search:focus-within','.add-domain:focus-within'];
// Rótulos cortos en mayúsculas, contadores e iniciales: piso 11 px. Todo otro texto: 12 px.
const LABELS=new Set(['.eyebrow','.workspace-label','.brand>div>span','.tiny-chip','.compliance-panel>.eyebrow','.login-story .eyebrow','.asset-table th','.board-col>header h2','.badge','.nav-item i','.tabs .tab-count','.board-col>header .count','.add-domain kbd','.avatar','.client-avatar']);
const TOUCH_SELECTORS=['.collapse-btn','.logout','.toast>button'];

const css=()=>parse(read('style.css'));

test('tokens.css define los roles con nombres del kit, en claro y en la zona oscura',()=>{
 const {light,dark}=loadTokens();
 for(const t of ['--hf-focus','--hf-muted','--hf-hint','--hf-field-border'])assert.ok(light[t],`:root no define ${t}`);
 const darkOnly=scope(parse(read('tokens.css')),'[data-hf-theme="dark"]');
 for(const t of ['--hf-muted','--hf-hint'])assert.ok(darkOnly[t],`[data-hf-theme="dark"] no define ${t}`);
 for(const t of ['--hf-focus','--hf-muted','--hf-hint','--hf-field-border'])resolve(light[t],light);
 for(const t of ['--hf-muted','--hf-hint','--hf-focus'])resolve(dark[t],dark);
});

test('texto atenuado ≥ 4,5:1 sobre cada fondo real (claro y zona oscura)',()=>{
 const {light,dark}=loadTokens(),rules=css(),fails=[];
 for(const [vars,surfs,zona] of [[light,LIGHT_SURFACES,'claro'],[dark,DARK_SURFACES,'oscuro']])
  for(const t of ['--hf-muted','--hf-hint'])for(const s of surfs)for(const bg of surface(rules,s,vars)){
   const fg=resolve(vars[t],vars),r=ratio(fg,bg);if(r<4.5)fails.push(`${zona} ${t} ${fg} sobre ${s} ${bg} = ${r.toFixed(2)}:1`);}
 assert.deepEqual(fails,[]);
});

test('indicador de foco ≥ 3:1 sobre cada fondo real y cableado a var(--hf-focus)',()=>{
 const {light,dark}=loadTokens(),rules=css(),fails=[];
 for(const [vars,surfs,zona] of [[light,LIGHT_SURFACES,'claro'],[dark,DARK_SURFACES,'oscuro']])
  for(const s of surfs)for(const bg of surface(rules,s,vars)){const fg=resolve(vars['--hf-focus'],vars),r=ratio(fg,bg);if(r<3)fails.push(`${zona} --hf-focus ${fg} sobre ${s} ${bg} = ${r.toFixed(2)}:1`);}
 assert.deepEqual(fails,[]);
 assert.ok(!/4fd1c5/i.test(read('style.css')),'queda el foco translúcido #4fd1c580 en style.css');
 for(const sel of FOCUS_SELECTORS){
  const c=candidates(rules,sel,'outline');
  assert.ok(c.length,`«${sel}» no declara outline`);
  for(const {value} of c){assert.match(value,/var\(--hf-focus\)/,`«${sel}» outline sin var(--hf-focus): ${value}`);
   const w=/([\d.]+)px/.exec(value);assert.ok(w&&+w[1]>=2,`«${sel}» outline de menos de 2px: ${value}`);}
 }
});

test('borde de los campos ≥ 3:1 y cableado a var(--hf-field-border)',()=>{
 const {light}=loadTokens(),rules=css(),fails=[];
 for(const s of FIELD_SURFACES)for(const bg of surface(rules,s,light)){const fg=resolve(light['--hf-field-border'],light),r=ratio(fg,bg);if(r<3)fails.push(`--hf-field-border ${fg} sobre ${s} ${bg} = ${r.toFixed(2)}:1`);}
 assert.deepEqual(fails,[]);
 for(const sel of ['input','select','textarea','.search']){
  const c=candidates(rules,sel,'border');assert.ok(c.length,`«${sel}» no declara border`);
  for(const {value} of c)assert.match(value,/var\(--hf-field-border\)/,`«${sel}» border sin var(--hf-field-border): ${value}`);
 }
});

test('el texto gris secundario sale de --hf-muted o --hf-hint (sin hex sueltos que ganen la cascada)',()=>{
 const rules=css(),fails=[];
 for(const sel of MUTED_SELECTORS){
  const c=candidates(rules,sel,'color');
  if(!c.length){fails.push(`${sel}: sin color`);continue;}
  for(const {value,media} of c)if(!/^var\(--hf-(muted|hint)\)$/.test(value))fails.push(`${sel}${media?' '+media:''}: ${value}`);
 }
 const w=candidates(rules,'.workspace-label','color');
 if(!w.length||w.some(x=>!/^var\(--hf-(muted|hint)\)$/.test(x.value)))fails.push('.workspace-label: sin var(--hf-muted|hint)');
 assert.deepEqual(fails,[]);
});

test('las zonas oscuras usan la rama oscura de los tokens y tokens.css carga antes que style.css',()=>{
 const jsx=read('main.jsx');
 const aside=/<aside\b[^>]*>/.exec(jsx);assert.ok(aside,'no hay <aside>');assert.match(aside[0],/data-hf-theme="dark"/,'la barra lateral no declara data-hf-theme="dark"');
 const toast=/<div\b[^>]*className="toast"[^>]*>/.exec(jsx);assert.ok(toast,'no hay aviso .toast');assert.match(toast[0],/data-hf-theme="dark"/,'el aviso .toast no declara data-hf-theme="dark"');
 const t=jsx.indexOf("import './tokens.css'"),s=jsx.indexOf("import './style.css'");
 assert.ok(t!==-1,'main.jsx no importa ./tokens.css');assert.ok(t<s,'tokens.css debe importarse antes que style.css');
});

test('ningún texto vigente bajo 12 px (11 px en rótulos cortos)',()=>{
 const rules=css(),fails=[],seen=new Set();
 for(const r of rules)for(const sel of r.selectors){
  if(seen.has(sel)||!r.decls.some(([p])=>p==='font-size'))continue;seen.add(sel);
  for(const {value,media} of candidates(rules,sel,'font-size')){
   const px=/^([\d.]+)px$/.exec(value);if(!px||+px[1]===0)continue; // font-size:0 oculta el texto (botón solo icono): no es texto pequeño
   const min=LABELS.has(sel)?11:12;if(+px[1]<min)fails.push(`${sel}${media?' '+media:''}: ${value} < ${min}px`);
  }
 }
 assert.deepEqual(fails,[]);
});

test('botones solo icono con área táctil ≥ 24×24 y movimiento reducido respetado',()=>{
 const rules=css(),fails=[];
 for(const sel of TOUCH_SELECTORS)for(const p of ['min-width','min-height']){
  const c=candidates(rules,sel,p);if(!c.length){fails.push(`${sel}: sin ${p}`);continue;}
  for(const {value} of c){const px=/^([\d.]+)px$/.exec(value);if(!px||+px[1]<24)fails.push(`${sel}: ${p} ${value}`);}
 }
 assert.deepEqual(fails,[]);
 assert.match(read('style.css'),/@media\s*\(\s*prefers-reduced-motion:\s*reduce\s*\)/);
});
```

Rojo esperado en la base: 8/8 fallan. Comprobado por el arquitecto sobre una copia: 0/8 en la base, 8/8 con el
arreglo descrito; y con una paleta que no cumple (`--hf-muted:#687a90`, `--hf-focus:#feaf84`) vuelven a fallar los
casos 2 y 3, que es lo que se busca.

**Verificación:**

```bash
cd /home/cesar/ai-worktrees/arcop-open-gen-auditor-sistema-completo-auditoria-modales-contraste/apps/gen-auditor
bash $S/verificar.sh auditoria-modales-contraste 2 --rojo 'node --test tests/accesibilidad-css.test.js'   # antes del cambio: # fail 8
bash $S/verificar.sh auditoria-modales-contraste 2 'node --test tests/accesibilidad-css.test.js tests/dialogos.test.js'   # → # pass 13, # fail 0
bash $S/verificar.sh auditoria-modales-contraste 2 '! grep -q 4fd1c5 web/style.css'                      # → salida 0 (no queda el foco translúcido)
```

`npm run build` y `ui-check.mjs` («UI PASS», sin desborde horizontal en 390 px) quedan para el CI (jobs `test` y
`navegador`). Sin ellos en local, el desborde en móvil con el texto a 12 px queda **no verificado** hasta los checks
de la PR.

**Commit:** `git commit --only -- apps/gen-auditor/web/tokens.css apps/gen-auditor/web/style.css apps/gen-auditor/web/main.jsx apps/gen-auditor/tests/accesibilidad-css.test.js -m "fix(gen-auditor): foco opaco, texto atenuado y bordes de campo con tokens --hf-* provisionales, piso de 12 px y área táctil de 24 px (CA-8)"`

## Tarea 3: texto legal de la Ley 21.719 (vigencia 15-10-2027; hoy rige la 19.628)

**Archivos:** `apps/gen-auditor/web/main.jsx`, `apps/gen-auditor/docs/SEGURIDAD.md`, `ESTADO-Y-PENDIENTES.md`,
`apps/gen-auditor/tests/texto-legal.test.js` (nuevo). `README.md` y `composer.json` ya no se tocan: tras el rebase
sobre `retirar-copia-php`, `composer.json` no existe y el README ya dice «preparado para la **Ley 21.719**, que entra
en vigencia el 15 de octubre de 2027». El test sigue leyendo `README.md` como guarda.

**Comportamiento exacto** (reemplazos literales; cada texto viejo aparece una sola vez):

1. `apps/gen-auditor/web/main.jsx:159`

   Texto actual:

```text
Transición normativa: Ley 21.719 desde el 01-12-2026. No se aplican plazos ni decisiones de un régimen sin revisar su vigencia y alcance.
```

   Texto nuevo:

```text
Hoy rige la Ley 19.628. La Ley 21.719 entra en vigencia el 15 de octubre de 2027 y Gen-Auditor ya está preparado para ella. No se aplican plazos ni decisiones de un régimen sin revisar su vigencia y alcance.
```

2. `apps/gen-auditor/docs/SEGURIDAD.md:8`

   Texto actual:

```text
- La Ley 21.719 entra en vigor el 01-12-2026. Versionar reglas y revisar régimen aplicable. No calcular derechos/plazos nuevos como si estuvieran vigentes antes de esa fecha.
```

   Texto nuevo:

```text
- Hoy rige la Ley 19.628. La Ley 21.719 entra en vigencia el 15 de octubre de 2027 ([Ley 21.855](https://www.bcn.cl/leychile/navegar?idNorma=1230520), que postergó su vigencia) y el sistema ya está preparado para ella. Versionar reglas y revisar régimen aplicable. No calcular derechos ni plazos de la Ley 21.719 antes del 15 de octubre de 2027.
```

3. `ESTADO-Y-PENDIENTES.md:83`

   Texto actual:

```text
Ley 19.628 y transición Ley 21.719 (vigente desde 01-12-2026), plazos
```

   Texto nuevo:

```text
Ley 19.628 (la que rige hoy) y Ley 21.719 (entra en vigencia el 15 de octubre de 2027; el sistema ya está preparado para ella), plazos
```

(Los antiguos puntos 4 `README.md` y 5 `composer.json` salen del carril por el cambio de orden: ver «Archivos».) No se
cambia ningún identificador `CL-21719`.

**Test de aceptación (prueba guardiana)** — `apps/gen-auditor/tests/texto-legal.test.js`, tal cual:

```js
// Prueba guardiana del texto legal (orden de César, 2026-12-01).
// Hecho: la Ley 21.719 NO rige hoy; su vigencia se postergó al 15 de octubre de 2027 (Ley 21.855).
// Lo exigible hoy es la Ley 19.628. La mención de la 21.719 se mantiene, con la fecha nueva y
// diciendo que el sistema ya está preparado para ella.
// Lista CERRADA de frases prohibidas: agregar una frase nueva aquí es una decisión del dueño.
import test from 'node:test';import assert from 'node:assert/strict';import {readFileSync} from 'node:fs';

const root=new URL('../../../',import.meta.url);
// main.jsx es la interfaz pública; los demás son documentación versionada que la describe.
const FILES=['apps/gen-auditor/web/main.jsx','apps/gen-auditor/docs/SEGURIDAD.md','ESTADO-Y-PENDIENTES.md','README.md'];
const read=f=>{let s=readFileSync(new URL(f,root),'utf8');if(f.endsWith('.jsx'))s=s.replace(/\/\*[\s\S]*?\*\//g,'').replace(/(^|[\s;{}])\/\/[^\n]*/g,'$1');return s;};

const FORBIDDEN=[
 [/\bya rige\b/i,'«ya rige»'],
 [/\bya (est[aá] )?vigente\b/i,'«ya vigente»'],
 [/\bya entr[oó] en (vigencia|vigor)\b/i,'«ya entró en vigencia/vigor»'],
 [/\b(vigente|en vigor|en vigencia|rige) desde\b/i,'«vigente/en vigor/rige desde» (la vigencia se dice con «entra en vigencia el 15 de octubre de 2027»)'],
 [/\b0?1[-/.]12[-/.]2026\b|\b2026-12-01\b|\b1[ º°]?(de )?dic(iembre|\.)?( de)? 2026\b|\b1-dic-2026\b/i,'1 de diciembre de 2026 (fecha de vigencia derogada)'],
 [/\b(debe|deber[aá]n?|obligaci[oó]n|obligatori[oa]|exig\w*|notific\w*|report\w*|informar)\b[^.\n]{0,80}\bAgencia\b/i,'la Agencia de Protección de Datos presentada como obligación actual'],
];
// Ventana de la frase que rodea cada mención: del delimitador anterior al siguiente.
function sentences(text,needle){const out=[];let i=-1;
 while((i=text.indexOf(needle,i+1))!==-1){
  let a=i,b=i;while(a>0&&!/[.!?\n<>'"`]/.test(text[a-1])||(a>0&&text[a-1]==='.'&&/\d/.test(text[a-2]||'')&&/\d/.test(text[a]||'')))a--;
  while(b<text.length&&!/[.!?\n<>'"`]/.test(text[b])||(text[b]==='.'&&/\d/.test(text[b-1]||'')&&/\d/.test(text[b+1]||'')))b++;
  out.push(text.slice(a,b+1));}
 return out;}

for(const f of FILES){
 test(`${f}: sin frases prohibidas sobre la vigencia`,()=>{
  const t=read(f),fails=[];
  for(const [re,label] of FORBIDDEN){const m=re.exec(t);if(m)fails.push(`${label}: «${t.slice(Math.max(0,m.index-60),m.index+m[0].length+60).replace(/\s+/g,' ')}»`);}
  assert.deepEqual(fails,[]);
 });
 test(`${f}: cada mención de la Ley 21.719 que habla de vigencia lleva la fecha nueva, y el sistema se declara preparado`,()=>{
  const t=read(f);if(!t.includes('21.719'))return;
  const fails=[];
  for(const s of sentences(t,'21.719'))if(/vigen|vigor|\brig[ea]\b|desde|transici/i.test(s)&&!/15 de octubre de 2027/.test(s))fails.push(s.replace(/\s+/g,' ').trim());
  assert.deepEqual(fails,[],'mención de vigencia sin «15 de octubre de 2027»');
  assert.match(t,/preparad[oa]s?\s+para\s+(ella|la\s+\**Ley\s+21\.719)/i,'falta decir que el sistema ya está preparado para la Ley 21.719');
 });
}

test('la interfaz nombra la ley que rige hoy (19.628) junto a la 21.719',()=>{
 const t=read('apps/gen-auditor/web/main.jsx');
 assert.match(t,/21\.719/,'la interfaz debe seguir mencionando la Ley 21.719 (no se quita)');
 assert.match(t,/19\.628/,'la interfaz debe decir que hoy rige la Ley 19.628');
 assert.match(t,/entra en vigencia el 15 de octubre de 2027/,'fórmula de vigencia: «entra en vigencia el 15 de octubre de 2027»');
});
```

Ahora son 9 tests (4 archivos × 2 + el de la interfaz). Rojo esperado sobre la base rebasada: fallan 7 de 9; pasan
los dos de `README.md`, que `retirar-copia-php` ya dejó correcto. (El 2/11 → 11/11 original lo comprobó el arquitecto
sobre `96734e2` con 5 archivos; el 7/9 sobre la base rebasada es una estimación, no se pudo correr porque
`retirar-copia-php` aún no está construido.)

**Verificación** (local, solo el test puntual):

```bash
cd /home/cesar/ai-worktrees/arcop-open-gen-auditor-sistema-completo-auditoria-modales-contraste/apps/gen-auditor
bash $S/verificar.sh auditoria-modales-contraste 3 --rojo 'node --test tests/texto-legal.test.js'   # antes del cambio: # fail 7
bash $S/verificar.sh auditoria-modales-contraste 3 'node --test tests/texto-legal.test.js'          # → # pass 9, # fail 0
```

**Commit:** `git commit --only -- apps/gen-auditor/web/main.jsx apps/gen-auditor/docs/SEGURIDAD.md ESTADO-Y-PENDIENTES.md apps/gen-auditor/tests/texto-legal.test.js -m "docs(legal): la Ley 21.719 entra en vigencia el 15-10-2027 (Ley 21.855); hoy rige la 19.628 y el sistema queda preparado"`

## Tarea 4: job `navegador` en el CI hospedado para lo que solo prueba un navegador

**Archivos:** `.github/workflows/ci.yml` (solo se agrega un job al final) y `tests/ci-navegador.test.mjs` (nuevo, en
las guardas de la raíz que el CI ya corre con `node --test tests/*.test.mjs`).

**Por qué:** `scripts/dialog-check.mjs` (Tarea 1) y `scripts/ui-check.mjs` necesitan Chromium y Vite, y ya no se corren
en el Xeon. Sin este job, el comportamiento real de los diálogos (trampa de foco, Esc, foco devuelto, fondo según tipo)
y el desborde en móvil no los probaría nadie.

**Comportamiento exacto.** Al final de `.github/workflows/ci.yml` (tras el rebase termina con el job `test` de
`retirar-copia-php`), agregar **exactamente** este bloque, con dos espacios de sangría para `navegador:` bajo `jobs:`.
No se toca nada de lo que ya hay:

```yaml
  navegador:
    name: Gen-Auditor en Chromium (diálogos y UI)
    # Runner hospedado de GitHub; corre solo si el job test pasó.
    runs-on: ubuntu-24.04
    needs: test
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '24'
      - name: Dependencias y Chromium de Playwright
        working-directory: apps/gen-auditor
        run: npm ci && npx playwright install --with-deps chromium
      - name: Diálogos nativos con teclado (CA-7)
        working-directory: apps/gen-auditor
        run: node scripts/dialog-check.mjs
      - name: Recorrido UI y desborde en 390 px (CA-8)
        working-directory: apps/gen-auditor
        run: node scripts/ui-check.mjs
```

**Test de aceptación** — `tests/ci-navegador.test.mjs`, tal cual:

```js
// Tarea 4 (auditoria-modales-contraste): lo que solo prueba un navegador corre en el CI hospedado,
// nunca en hardware propio (regla del 2-dic). Estilo node:test como tests/retiro-copia-php.test.mjs.
import test from 'node:test';
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import path from 'node:path';
import { fileURLToPath } from 'node:url';

const raiz = path.resolve(path.dirname(fileURLToPath(import.meta.url)), '..');
const ci = readFileSync(path.join(raiz, '.github/workflows/ci.yml'), 'utf8');
const inicio = ci.indexOf('\n  navegador:');
const job = inicio === -1 ? '' : ci.slice(inicio);

test('existe el job navegador y depende del job test', () => {
  assert.ok(inicio !== -1, 'falta el job navegador en ci.yml');
  assert.match(job, /\n    needs: test\n/);
});

test('corre en un runner hospedado de GitHub, sin hardware propio ni matriz', () => {
  assert.match(job, /\n    runs-on: ubuntu-24\.04\n/);
  assert.doesNotMatch(ci, /self-hosted|xeon|RUNNER_CI|matrix:/i);
});

test('instala Chromium y corre los dos scripts de navegador', () => {
  assert.match(job, /working-directory: apps\/gen-auditor\s*\n\s*run: npm ci && npx playwright install --with-deps chromium/);
  assert.match(job, /working-directory: apps\/gen-auditor\s*\n\s*run: node scripts\/dialog-check\.mjs/);
  assert.match(job, /working-directory: apps\/gen-auditor\s*\n\s*run: node scripts\/ui-check\.mjs/);
});
```

Rojo esperado sobre la base rebasada: fallan los 3 (no hay job `navegador`).

**Verificación** (local, desde la raíz del worktree; solo tests puntuales):

```bash
cd /home/cesar/ai-worktrees/arcop-open-gen-auditor-sistema-completo-auditoria-modales-contraste
bash $S/verificar.sh auditoria-modales-contraste 4 --rojo 'node --test tests/ci-navegador.test.mjs'   # antes del cambio: # fail 3
bash $S/verificar.sh auditoria-modales-contraste 4 'node --test tests/ci-navegador.test.mjs'          # → # pass 3, # fail 0
bash $S/verificar.sh auditoria-modales-contraste 4 'node --test tests/retiro-copia-php.test.mjs'      # → # fail 0 (el ci.yml de retirar-copia-php sigue cumpliendo)
```

Que el job realmente pase (Chromium instalado, `DIALOG PASS` y `UI PASS`) **solo lo prueba el CI** de la PR.

**Commit:** `git add -- tests/ci-navegador.test.mjs && git commit --only -- .github/workflows/ci.yml tests/ci-navegador.test.mjs -m "ci: job de navegador hospedado para los diálogos nativos y el recorrido UI de Gen-Auditor"`

## Verificación final

**Local (constructor, Xeon)**, desde la raíz del worktree, cada uno con
`bash $S/verificar.sh auditoria-modales-contraste final '<comando>'`:

```bash
cd /home/cesar/ai-worktrees/arcop-open-gen-auditor-sistema-completo-auditoria-modales-contraste
node --test apps/gen-auditor/tests/dialogos.test.js apps/gen-auditor/tests/accesibilidad-css.test.js apps/gen-auditor/tests/texto-legal.test.js tests/ci-navegador.test.mjs   # → # pass 25, # fail 0
~/bin/carga-segura red-team -- red-team-fuzzer .
~/bin/carga-segura patrones -- universal-pattern-detector --with-semgrep .
```

Solo los cuatro archivos de test de este carril (sin dependencias) y los dos escáneres estáticos, que la compuerta de
entrega exige con salida 0 porque el diff toca archivos que no son `.md` (salida 1 = hallazgo alto, se corrige).
**No** se corren en local `npm test` completo, `npm run build`, `dialog-check.mjs` ni `ui-check.mjs`.

**Remota (orquestador, tras publicar la PR; el constructor no la corre).** El CI hospedado ejecuta: job `test` (guardas
de la raíz, `npm ci && npm run check` en `apps/gen-auditor` = `node --check`, `npm test` completo con las tres
pruebas nuevas y `vite build`, y `npm test` de `packages/arcop-open`) y job `navegador` (Chromium, `dialog-check.mjs`
y `ui-check.mjs`). HEAD empujado antes; «no checks reported» o un check pendiente no valen como rojo. `__PR__` es el
número de la PR:

```bash
bash $S/verificar.sh auditoria-modales-contraste final 'gh pr checks __PR__ -R buguenocesar92/arcop-open-gen-auditor-sistema-completo --watch --interval 300 && test "$(gh pr view __PR__ -R buguenocesar92/arcop-open-gen-auditor-sistema-completo --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks __PR__ -R buguenocesar92/arcop-open-gen-auditor-sistema-completo --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

Forma validada por la coordinación (`~/Dev/reports/personal/dev64-herramientas/evidencia-remota.md`). La entrega no se
da por buena sin esta línea en verde. Esta app no tiene analizador estático configurado (ni ESLint ni `tsc`: es
`.jsx`); el `vite build` del CI es la comprobación de sintaxis. Si un test ajeno de `npm test` falla en CI (por
ejemplo `database.test.js` con PGlite), se compara con el CI de `develop` antes de tocar nada.

## Lista de verificación manual en navegador (no se ejecuta en el Xeon)

**Ajuste 2-dic:** ni el constructor ni el orquestador levantan Vite ni abren navegador en el Xeon. Esta lista queda
**no verificada** por este carril: la parte de teclado, foco devuelto y móvil la cubre en automático el job
`navegador` del CI; el resto (lector de pantalla, capturas claro/oscuro, contraste del panel de login en DevTools,
estados de botón) queda para que César la haga en su equipo o para un carril aparte.

Arranque (en un equipo que no sea el Xeon): `cd apps/gen-auditor && npm ci && npx vite --host 127.0.0.1 --port 5179`
y abrir `http://127.0.0.1:5179/?demo=1`.

Teclado completo
- [ ] Desde la barra de direcciones, Tab recorre barra lateral → cabecera → contenido; el anillo de foco se ve en
  **todos** los controles, incluidos el buscador «Buscar cliente o dominio» y el campo «Añadir dominio» (anillo en su
  contenedor) y los botones de la barra lateral oscura.
- [ ] «Nuevo cliente» (Seguridad externa) con Enter: el foco cae en «Nombre del cliente»; Tab y Shift+Tab no salen del
  diálogo; Esc cierra y el foco vuelve a «Nuevo cliente»; un clic en el velo **no** cierra.
- [ ] Guardar en demostración: cierra, aparece el aviso y el foco vuelve a «Nuevo cliente».
- [ ] Activos → «Portal Web» con Enter: detalle ancho; × con Enter cierra y el foco vuelve a «Portal Web»; Esc igual;
  clic en el velo cierra.
- [ ] Gobernanza → fila de prioridad → «Planificar remediación»: se abre «Iniciar tratamiento» sin dos diálogos a la
  vez; Esc cierra y el foco vuelve a la fila.
- [ ] Desafío DNS (solo con sesión real, no en demostración): el valor se lee completo, «Entendido» y × cierran, el
  velo no cierra.
- [ ] Con un diálogo abierto, el contenido de atrás no recibe clics ni foco, y la rueda del ratón sobre el velo no
  desplaza la página (Chrome/Firefox recientes; en Safari puede desplazar: mejora progresiva).

Lector de pantalla (Orca en Linux o NVDA)
- [ ] Al abrir cada diálogo se anuncia «diálogo» con su título («Nuevo cliente», «Portal Web», el título del hallazgo,
  «Verifica tu dominio») y el campo enfocado.
- [ ] Al cerrar se anuncia de nuevo el botón que lo abrió.
- [ ] El pie de Privacidad se lee: «Hoy rige la Ley 19.628. La Ley 21.719 entra en vigencia el 15 de octubre de 2027 y
  Gen-Auditor ya está preparado para ella. …».

Claro y oscuro
- [ ] La app no tiene tema oscuro: con el sistema en oscuro debe verse **igual** que en claro (sin texto invisible).
  Capturas de escritorio con el sistema en claro y en oscuro.
- [ ] Zonas oscuras: el rótulo «WORKSPACE» de la barra se lee; el foco ámbar no existe: el anillo es teal y se ve sobre
  la barra y sobre el aviso flotante.
- [ ] Panel de bienvenida del login: medir con las DevTools el contraste de «EVIDENCIA QUE GENERA CONFIANZA», el
  párrafo y «Gen-Auditor · Una solución de Hefesto Studio» en el punto más claro del degradado (pendiente de paleta).

Móvil (390×844)
- [ ] Sin desborde horizontal en Gobernanza, Privacidad, Seguridad externa y Activos con el texto a 12 px.
- [ ] El detalle de activo (ancho) cabe en la pantalla con 20 px de margen y desplaza dentro si es largo.
- [ ] El aviso de demostración en móvil sigue mostrando solo el icono en «Conectar mi organización».
- [ ] Los botones solo icono (colapsar barra, cerrar sesión, cerrar aviso) tienen al menos 24×24 (inspeccionar).

Estados y movimiento
- [ ] Con `prefers-reduced-motion: reduce` (DevTools → Rendering) no hay transiciones al abrir la barra ni al pasar
  sobre las métricas.
- [ ] Los cuatro estados de un botón primario y uno secundario (reposo, hover, foco, deshabilitado) siguen
  distinguibles.

## Fuera de alcance

- **CA-1, CA-2 y CA-3** (seguridad del servidor): otro carril.
- **Migración de la app a la línea visual Hefesto** (fondo casi negro como tema principal, coral en primario y cifras,
  rótulos mono en mayúsculas, tarjetas oscuras de borde fino) y la **paleta definitiva** (la de hefesto-studio.cl):
  carril aparte que requiere mostrarle el diseño a César. Cuando se decida, solo cambia `web/tokens.css` y el test de la
  Tarea 2 vuelve a medir.
- **Texto en color que no cumple 4,5:1** (botón primario 4,10:1, acentos teal, insignias de estado, avisos tintados,
  error): tabla «pendiente de la paleta» del diagnóstico. Va en el carril de paleta, porque cambiarlo es cambiar colores
  de marca y de estado, hoy congelados.
- **Tema oscuro** de la app: no existe; crearlo es un rediseño.
- **Abrir un hallazgo con teclado desde `FindingsPanel`**: las tarjetas `article.fcard` (`main.jsx:136`) solo
  responden a `onClick`; no son alcanzables con Tab. Defecto real de teclado, fuera de CA-7 (que trata la trampa y Esc).
  Carril corto aparte: convertir el título en `<button>`.
- Borde del campo «Añadir dominio» (`.add-domain input`, sin borde, se reconoce por el texto de ayuda): no se toca.
- `CLAUDE.md` y `README.md` (los reescribe `retirar-copia-php`) y `CHANGELOG.md:139` (historial); decide César.
- Lector de pantalla, capturas claro/oscuro y medición en DevTools de la lista manual: no verificados en este carril
  (regla del 2-dic, sin navegador en el Xeon).
- La copia `hefesto-arcop-open-gen-auditor`: tiene los mismos defectos y textos; necesita su propio carril.
- Reemplazar el `Dialog` local por el del kit multistack (`kit-dialog-multistack`, carril D del diagnóstico) cuando
  exista.


## Aislamiento del constructor (regla obligatoria, 1-dic)

- **Prohibido** ejecutar `docker` o `podman` directamente (ni `inspect`, `exec`, `ps`, `logs`, `run`, `compose`), y
  también inspeccionar contenedores o procesos ajenos (`ps e`, `/proc/*/environ`, `systemctl show-environment`).
  Tampoco se leen el entorno, los `.env`, los secretos ni las credenciales de otros repos, contenedores o sesiones.
- **El motor de pruebas está fijado** en los comandos de verificación de este plan. Si el script de pruebas del repo
  usa contenedores por dentro, eso es parte del motor: se invoca solo con el comando exacto del plan, por
  `~/bin/carga-segura`, y nunca se reemplaza por llamadas propias a docker. Si el motor no arranca, falta un servicio o
  se necesita algo fuera de lo escrito: **`bloqueo.md`** con el error literal, sin buscar rodeos, y se sigue con las
  tareas que no lo necesitan.
- **`verificacion.txt` no se edita a mano nunca.** Lo escribe solo `bash $S/verificar.sh`. Una entrada manual, borrada
  o retocada rechaza la entrega completa.
- La revisión busca `docker`, `inspect`, `_PASSWORD`, `environ` y `CARGA_` en el diff, en los logs y en
  `verificacion.txt`. Cualquier aparición sin justificación en el plan rechaza la entrega.

PLAN_LISTO
