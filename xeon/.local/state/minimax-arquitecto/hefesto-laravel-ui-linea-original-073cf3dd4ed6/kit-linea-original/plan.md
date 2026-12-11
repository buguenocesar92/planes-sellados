# kit-linea-original — la marca de hefesto-studio.cl en el kit: oscuro por omisión, coral, crema y tipografía del sistema

Plan (2026-12-01, rebasado el 2026-12-02 sobre la base nueva). Repo `hefesto-laravel-ui`, rama
`feature/claude-kit-linea-original`, worktree `~/ai-worktrees/hefesto-laravel-ui-linea-original` (nunca `/tmp`).
Base: HEAD `a8b973f` = `origin/develop` `e85293d` (ya trae #20 otp-input A4, #22 bancos de navegador en GitHub
Actions, #23 y #24 CssSeguro/guarda de estilos) **más un merge local de la rama de #18** (`652a46e`,
`bugfix/claude-filament-foco-visible`: reglas `.fi-*:focus-visible` en `hefesto-ui-filament.css:296-345` y
`tests/FocoDelPanelFilamentTest.php`, `tests/FocoDelPanelNavegadorTest.php`, `tests/navegador/foco-del-panel.py`).
**#18 no está en develop: esta rama lo apila.** Si #18 cambia antes de entrar a develop, el arquitecto lo vuelve a
traer a esta rama (merge de la rama de #18); el constructor no lo trae ni lo toca por su cuenta.
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.

Absorbe `plan-kit-tokens-base.md` (sus tareas 1 a 3 y la parte de documentación de la 4) y aplica la marca que
César decidió el 2026-12-01: **paleta, tema principal oscuro y tipografía del sitio hefesto-studio.cl**;
estructura, componentes y animaciones del artifact original, repintados. La densidad (opción A de la decisión 9
de la spec) sale a un plan hermano, `plan-kit-densidad-acotada.md`, que se fusiona **después** de este.

Fuentes: `~/Dev/reports/personal/hefesto-laravel-ui-linea-original-20261201.md` (paleta candidata calibrada:
base de todos los valores de abajo), spec `docs/superpowers/specs/2026-12-01-kit-multistack-design.md` (rama
`origin/feature/docs-claude-kit-multistack-spec`: «Decisión sobre las propuestas», «Hallazgos antes de planificar
`kit-tokens-base`», decisión 9), `DESIGN.md`, `LECCIONES.md` (las 23) y la skill `blade-livewire-design`.

Todos los contrastes del plan son cálculo con la fórmula WCAG 2.x sobre los hexadecimales (python3, el
2026-12-01); la tarea 6 los vuelve a medir en el render.

Decisión de César (2026-12-01, tras el primer borrador): el oscuro es la marca y va **siempre** por omisión, aunque
el sistema del visitante informe `light`; el crema entra solo por elección explícita, y el sistema operativo manda
únicamente si el usuario eligió «Sistema» (`data-hf-theme="system"`).

Zona sensible: no toca middleware, auth, permisos, rutas, migraciones, Docker, CSP, cifrado, tokens de sesión ni
hooks. Del CI solo agrega **una línea** a `paths:` de `.github/workflows/bancos-navegador.yml` (la ruta del banco
nuevo de la tarea 6, como exige `tests/BancosDeNavegadorEnCiTest.php`); nada más del workflow cambia. La cookie de
preferencia visual `hf-tema` mantiene su contrato (`sistema | claro | oscuro`, escrita y leída por el anfitrión);
solo cambia cómo el paquete la traduce a `data-hf-theme`. No agrega scripts en línea.

Crítica del plan: no es zona sensible (tokens, CSS y componentes de UI sin datos personales); se sella con ARQ_CRITICA_PLAN=0 (regla del coordinador del 2-dic).

**Bancos de navegador desde #22 (regla del 2-dic):** los bancos (`tests/navegador/*.py`) ya no corren en local ni en
el Xeon; corren en GitHub con `.github/workflows/bancos-navegador.yml` (`vendor/bin/pest --group=bancos
--fail-on-skipped`; hacia `develop` solo Chromium, hacia `main` y a mano también Firefox, por `HF_BANCOS_MOTORES`).
Todo archivo de prueba que lance un banco lleva la línea exacta `uses()->group('bancos');` y figura en `paths:` del
workflow; todo `.py` importa `from lanzamiento import motores_activos, opciones_de_lanzamiento`, lanza con
`.launch(**opciones_de_lanzamiento(motor))` y elige motores con `motores_activos(("chromium", "firefox"))`; toda
aserción que cuenta pasadas multiplica por `count(motoresDeBancos())` (`tests/Helpers/MotoresDeBancos.php`); ningún
banco lee `pagina.url` tras `press("Enter")` sin `wait_for_url`/`expect_navigation`. Los candados están en
`tests/BancosDeNavegadorEnCiTest.php`. El constructor no abre navegador: localmente los casos de banco se saltan
(sin `.venv-a11y`).

## Diagnóstico

Verificado el 2026-12-02 leyendo el worktree en `a8b973f` (develop `e85293d` + #18). Todas las líneas son de ese
HEAD. Desde el borrador (`3100f62`) cambiaron: `hefesto-ui-filament.css` (#18 insertó `:295-346`; lo que estaba
después se corrió 52 líneas), `app-shell.blade.php` (+10 por `CssSeguro::medida`), `tests/SelectorDeTemaTest.php`,
`tests/AnilloDeAvanceTest.php`, `tests/AgendaDeHorasTest.php` (+2 por `uses()->group('bancos')` y conteos con
`motoresDeBancos()`), `tests/navegador/selector-tema.py` (+1 por el import de `lanzamiento`), `otp-input.blade.php`
(#20: ahora lee `--hf-danger-*`), `README.md` (línea de bancos en `:379-381`) y `CHANGELOG.md`. `hefesto-ui.css`,
`selector-tema.blade.php`, `auth-shell`, `dashboard-shell`, `brand-logo`, `HefestoPanel.php`, `DESIGN.md` y las
pruebas de contraste no cambiaron.

**Tema y cascada (`resources/css/hefesto-ui.css`)**

- `:1-21` documenta la jerarquía vieja: claro por omisión → oscuro por `prefers-color-scheme` → activadores
  explícitos. Marca invariante en `:33-39` (acero `#44566c`, `#223b59`, `#feaf84`, `#dd7f4b`, `#eab02c`).
- El **claro** está en `:root` (`:42-155`) y se repite entero en el congelador `[data-hf-theme="light"]`
  (`:294-351`). El **oscuro** está tres veces: dos copias idénticas en `@media screen and (prefers-color-scheme:
  dark) { :root:not([data-hf-theme="light"]):not([data-theme="light"]):not(.light) { … } }` (`:168-226`, selector
  en `:169`) y en `[data-hf-theme="dark"], [data-theme="dark"], .dark` (`:231-289`). Cinco bloques de 45–60
  líneas para dos paletas.
- **Trampa de especificidad** (`DESIGN.md:87-90`): la regla del sistema (`:169`) puntúa 0,4,0 y los activadores
  (`:231-233`) 0,1,0; sobre `:root` gana el sistema. No se nota porque los bloques son idénticos.
  `resources/views/components/selector-tema.blade.php:191-198` repite el par para `color-scheme`. No se puede
  subir la especificidad de los activadores: `tests/ImpresionGanaAlTemaTest.php:226-280` exige que ninguna regla
  de tema fuera de `@media screen` puntúe más que el selector más débil del papel (0,1,0).
- **Impresión** (`:387-452`): `:root, [data-hf-theme="dark"], [data-theme="dark"], .dark` (`:393-396`). No
  enumera los activadores de claro: un `[data-hf-theme="light"]` anidado imprime su fondo de pantalla. Con un
  claro crema, eso sería beige sobre el papel.
- `--hf-dur`, `--hf-dur-slow`, `--hf-ease` y los radios viven dentro del bloque claro (`:110-139`), no en un
  bloque invariante: con `:root` oscuro hay que moverlos.
- **Tipografía**: `'DM Sans'`/`'DM Mono'` en `:141-142` y `:344-345`; `'IBM Plex Sans'`/`'IBM Plex Mono'` en
  `:216-217` y `:280-281`. `--hf-topbar-h` 56 px en claro (`:144`, `:346`) y 52 px en oscuro (`:218`, `:282`).
  **Ninguna fuente web se carga**: no hay `@import`, `<link>` a googleapis/bunny ni `@font-face` en `resources/`
  ni `src/` (leído entero). Las familias se nombran y el navegador cae a la pila; el cambio es solo de la pila.
- **Meta `color-scheme`** de los armazones sin tema: `"light dark"` (`app-shell.blade.php:35`,
  `auth-shell.blade.php:20`, `dashboard-shell.blade.php:17`): con «sin preferencia» el navegador pinta los
  controles nativos en claro.
- `resources/css/hefesto-ui-tailwind.css:30` lee `--hf-border-strong`, que no existe en ninguna hoja.
- `DESIGN.md:25` dice «Son 48» y la hoja declara 53 (faltan en la tabla `--hf-field-border`,
  `--hf-field-border-error`, `--hf-overlay-border`, `--hf-scrim`).

**Tema Filament «Forja» (`resources/css/hefesto-ui-filament.css`)**

- 18 primitivos `--hf-t-*` acero/brasa/oro/cielo (`:8-12`); semánticos claro en `:root{` (`:29-124`) mezclando
  hex y `var(--hf-t-*)`; oscuro en `.dark {` (`:141-200`) con `color-mix(…, #161e2a)` en los fondos de estado.
- Cromo con literales acero: barra lateral `:203-206` (`#293d59 → #151f2f`), cabecera `:208-214`
  (`rgba(254,175,132,…)`), rótulo de grupo oro `:217-221`, ítems `:228-244` (`#fff`, brillo brasa/oro), badge
  `:246` (`#3a2a05`), pie `:252-255`, barra superior `:262-269` (`#fff`, `rgba(34,54,78,…)`), botón primario
  `:293` (`rgba(34,54,78,.55)`), papel `#eff6fc` (`:272`, `:397`), títulos `--hf-t-acero-d` (`:275`, `:286`,
  `:288`), tarjetas `#fff` (`:281`, `:284`), pestaña activa `:362-363`, FilePond claro `:536-554` (`#f8fafc`,
  `#e2e8f0`, `#0f172a`, `#64748b`, `#334155`).
- **Animación de vitrina**: `@keyframes hf-fall` (`:382`), la entrada escalonada (`:389-390`) y su guardia de
  movimiento reducido (`:391`): `:381-391`.
- **PR #18** (apilado) agrega tras `.fi-btn:active` (`:294`) el bloque `:296-345`: contornos
  `3px solid var(--hf-focus)` para siete controles (`:318-327`) y `3px solid var(--hf-t-cielo)` para tres de la
  barra lateral (`:340-345`, «oscura en los dos modos»); su prueba exige literalmente `var(--hf-t-cielo)`
  (`tests/FocoDelPanelFilamentTest.php:56-70`, segundo `it`, regex en `:59`).
- `src/Filament/HefestoPanel.php:34-39`: franja con respaldos `#dd7f4b`, `#44566c`, `#eab02c` y
  `PRIMARIO = '#44566c'` (`Color::hex()` en `:120`). Filament 5 genera la paleta en OKLCH desde ese color y elige
  sola el tono legible (`Color::findShade()` en `vendor/filament/support/src/Colors/Color.php`, leído en el
  checkout principal; el worktree no trae `vendor/`).

**Pruebas que miden mal o que la paleta rompe**

- `tests/Pest.php:71-84` `bloqueTrasAncla()` toma el primer `{` tras un comentario; `:87-94` `tokenHex()` solo
  lee `#rrggbb` literal; `:127-174` `colorResuelto()`/`tokenColor()` siguen un `var()` hasta la **primera**
  declaración de la hoja entera, fuera del tema que se mide (un alias `--hf-field-border-error:
  var(--hf-danger-fg)` en el oscuro se resuelve con el rojo del claro).
- `tests/FocoVisibleTest.php:140`: el ancla `'[data-hf-theme="light"]'` cae primero en el `:not(…)` de
  `hefesto-ui.css:169`: el caso «light forzado» **mide el oscuro del sistema**. Su resolutor propio
  (`:105-126`) solo entiende hex o `var(--hf-t-*)`; `:155-157` salta superficies nulas; `:180-185` fija fondos viejos
  (`#0b0f14`, `#1c2333`).
- Anclas por comentario: `tests/Helpers/PaletasYTonosDeAlerta.php:25-28`, `ContrasteTokensTest.php:18,33,57,101`,
  `BordeDeSuperficieTest.php:100-103,123-124,250-255,335-340`, `AnuncioYResumenTest.php:482-483`,
  `TextareaYCasillaTest.php:323-334`, `ZonaArchivosAccesibleTest.php:288-290`,
  `CalendarioFechaMinimaTest.php:146-149`, `AgendaDeHorasTest.php:527-530`. Con alias, `AnuncioYResumenTest:492-494`
  y `ZonaArchivosAccesibleTest:299-301` hacen `continue` en silencio (dejan de medir) y `TextareaYCasillaTest:323-334`
  castea `null` a `''` (ratio 1:1).
- Regex de hex sobre la hoja entera: `ContrasteTokensTest.php:71-81` (cuatro `--hf-hint` con `[0]==[3]`),
  `:136` (dos `--hf-field-border:` en el panel), `ContrasteMensajeErrorTest.php:69-87` (`--hf-danger-(fg|bg):\s*#…`
  emparejados por índice), `BordeDeSuperficieTest.php:83-93,358-359` (conteos de declaraciones).
- Literales de paleta: `HojaImprimibleTest.php:428` (`'--hf-surface: #111620'`),
  `ImpresionGanaAlTemaTest.php:501-506` (`tokenHex` del papel), `SelectorDeTemaTest.php:134` (meta
  `light dark`), `:359` (exige la regla del sistema en `prefers-color-scheme: dark`),
  `ImpresionGanaAlTemaTest.php:282-310` (exige al menos un `prefers-color-scheme: dark`; con la jerarquía nueva no
  queda ninguno), `AnilloDeAvanceTest.php:266` (ancla `'[data-hf-theme="light"] {'`), `TemaFilamentTest.php:196-210`
  (`@keyframes hf-fall{`), `HefestoPanelTest.php:66` (título «acero»), `tests/navegador/selector-tema.py:76`
  (`FONDO` = `rgb(245, 246, 248)` / `rgb(11, 15, 20)`).

**Peligro y coral.** Con la paleta calibrada, `--hf-danger-fg` (`#ff7389`) y el coral (`#ff744b`) miden 1,03:1
entre sí en oscuro y 1,15:1 en claro (`#a61b3a` / `#aa3717`). El contraste de luminancia no los puede separar
(los dos tienen que medir ≥ 4,5:1 sobre el mismo fondo): la única palanca es el matiz.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es reorganización de declaraciones CSS, valores nuevos y
  ayudantes de prueba con funciones puras; no hay jerarquía de objetos ni colaboración que ordenar. El mapa de
  bloques de tema es un arreglo de datos, no una estructura de clases.

## Decisiones de diseño

1. **Jerarquía nueva de `hefesto-ui.css`** (en orden de cascada; todas las reglas de tema a 0,1,0 y gana el
   orden). Decisión de César (2026-12-01): **el oscuro es la marca y va siempre por omisión, aunque el sistema del
   visitante informe `light`; el crema entra solo por elección explícita.**
   1. `:root { … }` invariantes: marca, primitivos, radios, movimiento, tipografía, tokens tipográficos nuevos.
   2. **Oscuro, una sola vez:** `:root, [data-hf-theme="dark"], [data-theme="dark"], .dark { … }`. Es el tema
      por omisión y, a la vez, el de los activadores explícitos de oscuro. La triplicación desaparece. **No hay
      ninguna regla que siga la preferencia del sistema sobre `:root`.**
   3. **Crema solo si el usuario eligió «Sistema»:** `@media screen and (prefers-color-scheme: light) {
      [data-hf-theme="system"]:where(:not(.dark):not([data-theme="dark"])) { … } }`. El sistema operativo manda
      únicamente bajo `data-hf-theme="system"`, que pone el conmutador (o el armazón con `theme="system"`). El
      atributo solo ya puntúa 0,1,0; el `:where()` agrega la exclusión de un activador oscuro en el mismo elemento
      sin subir la especificidad (envolver el selector entero en `:where()` lo dejaría en 0,0,0 y perdería contra
      `:root`). Si un navegador no entiende `:where()`, cae solo esta regla y queda el oscuro: falla hacia la marca.
   4. **Crema explícito:** `[data-hf-theme="light"], [data-theme="light"], .light { … }`. Ahora `.light` y
      `[data-theme="light"]` **traen valores** (antes solo excluían). Va después del oscuro: en el mismo elemento
      gana el claro, como hoy gana el congelador.
   5. `@media print { :root, [data-hf-theme="dark"], [data-theme="dark"], .dark, [data-hf-theme="light"],
      [data-theme="light"], .light, [data-hf-theme="system"] { papel } }`, último.
   Quedan **dos** copias del crema («Sistema» y explícito): una regla dentro de `@media` y otra fuera no se pueden
   fundir. La tarea 2 las obliga a ser idénticas.
2. **El contrato con el anfitrión no cambia; cambia solo el mapeo a atributo.** Hoy (`selector-tema.blade.php:15-33`)
   el paquete **no lee ninguna cookie en el servidor**: no hay middleware, provider ni helper (no consulta
   `request()`). El anfitrión tiene la ruta POST, guarda la cookie `hf-tema` con `sistema | claro | oscuro` y pasa
   `theme` al armazón y `value` al selector. Todo eso se queda igual: el campo sigue llamándose `hf-tema` y los
   radios siguen enviando `sistema`, `claro` u `oscuro`. Lo único que cambia es el mapeo a `data-hf-theme`, que hoy
   (`selector-tema.blade.php:27`) es `claro → light`, `oscuro → dark`, lo demás → sin atributo, y pasa a:

   | Valor de la cookie | `data-hf-theme` | Se ve |
   |---|---|---|
   | `oscuro` | `dark` | oscuro |
   | `claro` | `light` | crema |
   | `sistema` | `system` | crema si el SO prefiere claro; si no, oscuro |
   | sin cookie, o cualquier otro valor | sin atributo | oscuro |

   Ese mapeo lo aplican **el selector** (Alpine, al elegir) **y los armazones** (`theme` acepta el valor de la
   cookie tal cual, `sistema | claro | oscuro`, y también `light | dark | system` por compatibilidad con los
   anfitriones que ya traducen; cualquier otro valor se ignora). Sin valor, el selector marca **Oscuro** (antes
   «Sistema»). Un anfitrión que no cambia nada sigue funcionando: si ya traducía con el mapeo viejo, pasa
   `light`, `dark` o `null`, y `null` ahora es oscuro (la marca); si pasa la cookie tal cual, «Sistema» sigue al
   SO. Meta `color-scheme`: sin atributo `dark`; `light` → `light`; `dark` → `dark`; `system` → `dark light`. No hace
   falta un plan `kit-tema-cookie`.
3. **Filament sigue a su conmutador, y sin `.dark` el panel es crema.** En el panel solo se carga
   `hefesto-ui-filament.css` y Filament pone `.dark` en el `<html>` o nada. En Filament la ausencia de `.dark`
   **es** la elección de claro que hizo el usuario (o el `defaultThemeMode` del anfitrión): si el `:root{` del panel
   fuera oscuro, en el modo claro los tokens del kit serían oscuros y los componentes propios de Filament claros,
   dos temas en la misma pantalla. Por eso en el panel `:root{` = crema y `.dark` = oscuro, y la barra lateral es
   oscura en los dos modos (estructura de «Forja»). Que el panel nazca oscuro lo fija el anfitrión con
   `defaultThemeMode(ThemeMode::Dark)`; el plugin no lo impone.
4. **Peligro corrido a rosa/carmesí.** Oscuro `#ff6fae` (matiz OKLCH 355° contra 37° del coral: 42° de
   distancia; mín. 6,29:1), claro `#9d174d` (4° contra 36°: 32°; mín. 6,35:1). La razón de luminancia contra el
   coral sigue cerca de 1 (1,04 y 1,23): **el peligro nunca depende del color**. La tarea 3 lo vigila con una
   prueba de matiz (≥ 30°) y con un registro de cómo dice «peligro» sin color cada componente que lo usa.
5. **Marca (los cinco `--hf-brand-*` + uno nuevo), invariante en los dos temas:**
   `--hf-brand-primary` coral `#ff744b` · `--hf-brand-dark` casi negro `#101110` · `--hf-brand-accent` coral
   claro `#ff916f` (texto sobre `--hf-brand-dark`: 8,59:1) · `--hf-brand-ember` coral profundo `#aa3717` (solo
   franja: 2,95:1 sobre `--hf-brand-dark`, no es texto) · `--hf-brand-gold` ámbar `#f2b441` (10,26:1) ·
   **nuevo** `--hf-brand-on-dark` `#f0f0e8` (16,52:1; al 70 % de opacidad 8,39:1). La franja queda coral
   profundo / coral / ámbar. `HefestoPanel::PRIMARIO` pasa a `#ff744b`.
6. **Tipografía del sitio:** `--hf-font-sans: ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto,
   "Helvetica Neue", Arial, sans-serif` y `--hf-font-mono: ui-monospace, SFMono-Regular, Menlo, Consolas,
   "Liberation Mono", "Courier New", monospace`, declaradas **una vez** en el `:root` invariante (los dos temas son
   iguales). En el panel `--hf-font-sans` sigue en `inherit` (manda el panel) y `--hf-font-mono` pasa a la misma
   pila. `--hf-topbar-h` queda en 56 px en los dos temas (el artifact).
7. **Un alias de un token de tema se declara en cada bloque de tema, nunca en `:root`.** Una propiedad
   personalizada con `var()` se resuelve en el elemento que la declara y los hijos heredan el valor ya resuelto:
   `--hf-label-color: var(--hf-hint)` en `:root` dejaría la etiqueta con el gris del tema raíz dentro de una
   región `.dark` anidada. Por eso `--hf-label-color` y `--hf-heading-muted` van en cada bloque de tema y de
   papel, como hoy `--hf-field-border-error`. Los primitivos (`--hf-p-*`) no tienen ese problema: son literales.
8. **`--hf-wordmark`, la marca gigante decorativa del pie** (el «hefesto.» enorme del sitio): oscuro `#242820`
   (muestreado del sitio sobre `#101110`), crema `#e2e2d6`, papel `#ffffff` (desaparece al imprimir: no gasta
   tinta). Mide a propósito muy poco contra su fondo (oscuro 1,26 · 1,22 · 1,15 · 1,08; crema 1,12 · 1,17 · 1,07 ·
   1,05): es **texto puramente decorativo**, al que WCAG 1.4.3 no se aplica (excepción «incidental»), **a condición
   de que no comunique nada**: el elemento que lo pinte lleva `aria-hidden="true"` y el nombre de la marca está en
   otro lugar accesible. Ninguna prueba de contraste lo mide como texto; una prueba exige el `aria-hidden` en todo
   componente que lo lea (hoy ninguno: la prueba queda armada para cuando exista). Se declara en las dos hojas y en
   todos los bloques de tema y de papel.
9. **No hay `--hf-accent-fg` ni `--hf-accent-display`.** `--hf-accent` cubre texto, controles y la palabra
   destacada del titular en los dos temas: en crema `#aa3717` mide ≥ 5,17:1 sobre las cuatro superficies (texto
   normal, no solo grande), en oscuro `#ff744b` ≥ 6,07:1. Un segundo token de acento para texto sería una
   duplicación que tarde o temprano diverge. Queda escrito en la convención de `DESIGN.md` y una prueba impide
   declararlos.

### Paleta final y contraste (mínimo = peor de las cuatro superficies; las cuatro, en orden bg · surface · surface-2 · surface-3)

Superficies oscuras `#101110` · `#141511` · `#191b19` · `#1f211e` (panel = `#191b19`).
Superficies crema `#eeeee5` · `#f4f2eb` · `#eae9df` · `#e5e8dc` (panel = `#f4f2eb`).

| Token | Oscuro | contra las 4 superficies | Crema | contra las 4 superficies | Umbral |
|---|---|---|---|---|---|
| text | `#f0f0e8` | 16,52 · 16,01 · 15,13 · 14,16 | `#20271e` | 13,13 · 13,68 · 12,57 · 12,34 | 4,5 |
| muted (y `--hf-heading-muted`) | `#a5a79e` | 7,77 · 7,53 · 7,11 · 6,66 | `#59614f` | 5,54 · 5,77 · 5,30 · 5,21 | 4,5 |
| hint (y `--hf-label-color`) | `#8f9189` | 5,93 · 5,75 · 5,43 · 5,08 | `#5f6656` | 5,11 · 5,32 · 4,89 · 4,80 | 4,5 |
| accent / focus | `#ff744b` | 7,08 · 6,86 · 6,48 · 6,07 | `#aa3717` | 5,51 · 5,74 · 5,27 · 5,17 | 4,5 (texto) |
| accent-strong | `#ff916f` | 8,59 · 8,32 · 7,86 · 7,36 | `#8f2d12` | 7,05 · 7,35 · 6,75 · 6,63 | 4,5 |
| field-border / overlay-border | `#73756d` | 4,05 · 3,92 · 3,71 · 3,47 | `#7d8472` | 3,32 · 3,46 · 3,18 · 3,12 | 3 |
| ok-fg | `#5bd08a` | 9,76 · 9,46 · 8,94 · 8,37 | `#1d6b45` | 5,55 · 5,78 · 5,31 · 5,22 | 4,5 |
| warn-fg | `#f2b441` | 10,26 · 9,94 · 9,39 · 8,79 | `#7a5200` | 5,93 · 6,18 · 5,67 · 5,57 | 4,5 |
| danger-fg (y field-border-error) | `#ff6fae` | 7,33 · 7,11 · 6,71 · 6,29 | `#9d174d` | 6,76 · 7,04 · 6,47 · 6,35 | 4,5 |
| info-fg | `#7fb2ff` | 8,75 · 8,48 · 8,01 · 7,50 | `#1f5a9e` | 5,97 · 6,22 · 5,71 · 5,61 | 4,5 |
| ok-border | `#3f9a66` | 5,43 · 5,26 · 4,97 · 4,65 | = ok-fg | 5,22 mín. | 3 |
| warn-border | `#b08427` | 5,57 · 5,39 · 5,09 · 4,77 | = warn-fg | 5,57 mín. | 3 |
| danger-border | `#d0568e` | 4,87 · 4,72 · 4,46 · 4,17 | = danger-fg | 6,35 mín. | 3 |
| info-border | `#5b87c9` | 5,19 · 5,02 · 4,75 · 4,44 | = info-fg | 5,61 mín. | 3 |
| border (separador) | `#343630` | 1,55 · 1,50 · 1,42 · 1,33 | `#c3c8b7` | 1,47 · 1,53 · 1,40 · 1,38 | decorativo |
| border-2 (separador) | `#4a4c45` | 2,17 · 2,11 · 1,99 · 1,86 | `#a8ad9b` | 1,97 · 2,06 · 1,89 · 1,85 | decorativo |
| wordmark (marca gigante del pie, `aria-hidden`) | `#242820` | 1,26 · 1,22 · 1,15 · 1,08 | `#e2e2d6` | 1,12 · 1,17 · 1,07 · 1,05 | no aplica: texto decorativo (WCAG 1.4.3, incidental) |

| Par | Oscuro | Crema |
|---|---|---|
| on-accent sobre accent / accent-strong | `#101110`: 7,08 / 8,59 | `#ffffff`: 6,43 / 8,23 |
| on-danger sobre danger-fg | `#101110`: 7,33 | `#ffffff`: 7,88 |
| ok fg/bg · text/bg · muted/bg · hint/bg · border/bg | `#10261a`: 8,24 · 13,95 · 6,56 · 5,01 · 4,58 | `#dcebdc`: 5,23 · 12,38 · 5,22 · 4,82 · 5,23 |
| warn fg/bg · text/bg · muted/bg · hint/bg · border/bg | `#2a2008`: 8,70 · 14,01 · 6,59 · 5,03 · 4,72 | `#f3e6c4`: 5,58 · 12,35 · 5,21 · 4,81 · 5,58 |
| danger fg/bg · text/bg · muted/bg · hint/bg · border/bg | `#2e1220`: 6,65 · 14,98 · 7,05 · 5,38 · 4,42 | `#f6dfe6`: 6,24 · 12,13 · 5,12 · 4,72 · 6,24 |
| info fg/bg · text/bg · muted/bg · hint/bg · border/bg | `#101f33`: 7,67 · 14,48 · 6,81 · 5,20 · 4,55 | `#dfe7f0`: 5,58 · 12,28 · 5,18 · 4,78 · 5,58 |
| accent-soft: text / accent | `#2a1710`: 14,92 / 6,39 | `#f3ddd2`: 11,74 / 4,92 |
| logo-plate-fg sobre logo-plate | `#101110` sobre `#d6d6cf`: 12,96 | `#101110` sobre `#ffffff`: 18,92 |
| velo `--hf-scrim` `#050605` | borde flotante contra el velo compuesto: 4,02 (.55) / 3,96 (.5) | panel contra el velo: 4,43 (.55) / 3,73 (.5) |
| danger contra accent (luminancia / matiz OKLCH) | 1,04 / 42° | 1,23 / 32° |
| respaldo del foco `#767676` | 4,17 sobre `#101110` · 3,57 sobre `#1f211e` | 3,89 sobre `#eeeee5` · 3,66 sobre `#e5e8dc` |

**Papel** (impresión, sobre blanco): text `#000000` 21 · muted y hint `#3a3f4b` 10,54 · border y
overlay-border `#767676` 4,54 · border-2 `#3a3f4b` · **accent `#c6502c`: 4,58 como texto y 4,58 con negro
encima** (la misma ventana estrecha que el `#11847b` de hoy, ahora en coral) · accent-strong `#8f2d12` 8,23 ·
ok `#1d6b45` 6,48 · warn `#7a5200` 6,92 · danger `#9d174d` 7,88 (blanco encima 7,88) · info `#1f5a9e` 6,97 ·
fondos de estado, accent-soft, superficies, placa y wordmark `#ffffff`; on-accent `#000000`; logo-plate-fg `#000000`.

**Barra lateral de «Forja»** (oscura en los dos modos), degradado `#191b19 → #141511 → #101110`: texto
`#f0f0e8` 15,13 mín. · atenuado `#a5a79e` 7,11 · rótulo de grupo `#8f9189` 5,43 · **foco `#ff744b` 6,48 mín.**
(contra el tono más claro del degradado) · ítem activo sobre `#2a1710`: texto 14,92, foco 6,39 · badge
`#101110` sobre ámbar `#f2b441` 10,26 · hover `rgba(255,255,255,.06)` compuesto `#272927`: texto 12,80, foco 5,48.

**Primitivos `--hf-p-*`** (55, iguales en las dos hojas):
gris `990 #050605` `950 #101110` `940 #141511` `920 #191b19` `900 #1f211e` `850 #343630` `800 #4a4c45`
`600 #73756d` `500 #8f9189` `400 #a5a79e` `200 #d6d6cf` `50 #f0f0e8` · crema `50 #f4f2eb` `100 #eeeee5`
`200 #eae9df` `300 #e5e8dc` `400 #e2e2d6` · oliva `950 #242820` `900 #20271e` `700 #59614f` `650 #5f6656` `500 #7d8472` `400 #a8ad9b`
`300 #c3c8b7` · coral `100 #f3ddd2` `300 #ff916f` `400 #ff744b` `600 #c6502c` `700 #aa3717` `800 #8f2d12`
`950 #2a1710` · verde `100 #dcebdc` `300 #5bd08a` `500 #3f9a66` `700 #1d6b45` `950 #10261a` · ambar
`100 #f3e6c4` `300 #f2b441` `500 #b08427` `700 #7a5200` `950 #2a2008` · rosa `100 #f6dfe6` `300 #ff6fae`
`500 #d0568e` `700 #9d174d` `950 #2e1220` · azul `100 #dfe7f0` `300 #7fb2ff` `500 #5b87c9` `700 #1f5a9e`
`950 #101f33` · papel `0 #ffffff` `500 #767676` `700 #3a3f4b` `1000 #000000`.

### Inventario de lo que depende de los valores viejos (archivo:línea → tarea)

| Archivo:línea | Qué | Tarea |
|---|---|---|
| `resources/css/hefesto-ui.css:1-21` | cabecera con la jerarquía vieja | 2 |
| `hefesto-ui.css:25-39` | marca acero | 3 (alias) y 4 (valores, `--hf-brand-on-dark`) |
| `hefesto-ui.css:42-155` | claro en `:root`; invariantes `:110-144` dentro | 2 (pasa a bloque crema; invariantes a `:root`) · 3 (valores) |
| `hefesto-ui.css:141-142,216-217,280-281,344-345` | DM Sans/Mono, IBM Plex | 4 |
| `hefesto-ui.css:144,218,282,346` | `--hf-topbar-h` 56/52 | 4 |
| `hefesto-ui.css:158-226` · `:228-289` · `:291-351` | regla del sistema, oscuro explícito, congelador | 2 (fusión y `:where()`) · 3 (valores) |
| `hefesto-ui.css:387-452` | papel (selectores `:393-396`, acento `#11847b` `:424`) | 2 (selectores) · 3 (valores) |
| `resources/css/hefesto-ui-filament.css:1-12` | cabecera «Forja» acero y `--hf-t-*` | 5 (la cadena «Tema Filament de Hefesto» se conserva: `GeneraVitrinaTest.php:933`) |
| `hefesto-ui-filament.css:29-124` · `:141-200` | semánticos claro y oscuro | 3 (se conservan `:root{` y `\n.dark {`: `TemaFilamentTest.php:149,187`, `MovimientoReducidoEnPanelTest.php:98`) |
| `hefesto-ui-filament.css:87-94` | `--hf-brand-*` del panel | 4 |
| `hefesto-ui-filament.css:203-294,347-363,397-399` | cromo con literales acero (el bloque de #18 `:296-345` va aparte) | 5 |
| `hefesto-ui-filament.css:381-391` | `@keyframes hf-fall`, escalonado y su guardia | 5 |
| `hefesto-ui-filament.css:427-482` | reglas `.dark …` (ya leen tokens; `:449` lee `--hf-t-sb-mut`) | 5 (se revisa, no se reescribe) |
| `hefesto-ui-filament.css:516-555` | FilePond claro con literales | 5 |
| `hefesto-ui-filament.css:576-634` (selector `:580-583`) | papel del panel | 2 (selectores) · 3 (valores) |
| `hefesto-ui-filament.css:296-345` (#18) | foco con `--hf-focus` (`:318-327`) y `--hf-t-cielo` en la barra (`:340-345`) | 5 (re-medido; la barra pasa a `--hf-t-sb-foco`) |
| `resources/css/hefesto-ui-tailwind.css:30` | `--hf-border-strong` inexistente | 4 |
| `resources/views/components/selector-tema.blade.php:15-33,52-59,85-124,177-198` | contrato, opciones `sistema/claro/oscuro`, JS que quita el atributo, `color-scheme` | 2 |
| `app-shell.blade.php:2,20-29,31,35`, `auth-shell.blade.php:2,13,16,20`, `dashboard-shell.blade.php:2,10,13,17` | prop `theme`, comentario «sigue al sistema», atributo y meta `light dark` | 2 (en `app-shell` no se toca el bloque `CssSeguro::medida` de `:10-18`) |
| `brand-logo.blade.php:43` | respaldos `#223b59`/`#feaf84` y `fill="#ffffff"` | 4 |
| `brand-bar.blade.php:37,45`, `brand-footer.blade.php:68,71,77,78,79` | `#e8f1f2`, `#d9e6e8`, `#fff`, `rgba(255,255,255,.12)` | **no se tocan**: siguen legibles sobre `#101110` (16,49 · 14,81 · 18,92); los reemplaza `plan-kit-foco-marca` (re-sellar) |
| `dashboard-shell.blade.php:49` (`rgba(10,14,20,.5)`), `switch.blade.php:93` (`rgba(0,0,0,.25)`), `auth-shell.blade.php:35` y `error-page.blade.php:26` (`#000` en `mask-image`) | velo, sombra y máscara neutros | **no se tocan**: casi negro sigue siendo válido; la máscara no es un color visible |
| 50 componentes con `#767676` | respaldo del foco (DESIGN §5) | no cambia: 4,17 / 3,57 / 3,89 / 3,66 sobre las superficies nuevas |
| `src/Filament/HefestoPanel.php:33-39` | franja y `PRIMARIO` acero | 4 |
| `DESIGN.md:16` | ejemplo `#0f766e` | 4 |
| `DESIGN.md:19-35,41-68` | marca y catálogo («48») | 4 |
| `DESIGN.md:70-93` | §3 jerarquía y trampa | 2 |
| `DESIGN.md:107-108` | §4 «reutiliza `--hf-t-brasa-br`…» | 5 |
| `DESIGN.md:128-130` | §5 respaldo `#767676` (4,54/4,62) | 4 (cifras contra los fondos nuevos) |
| `DESIGN.md:236-238` | §10 CSS moderno sin `@supports` | 2 (`:where()` permitido, con su razón) |
| `README.md:95-97,112` · `:134-149` | marca acero; presets teal/ámbar/DM Sans y jerarquía | 4 · 2 |
| `CHANGELOG.md:6` `## [Sin publicar]` | entrada «Cambiado — rompe la apariencia» | 2, 3, 4, 5 |
| `tests/Pest.php:71-94,112-174` | ayudantes | 1 |
| `tests/Helpers/PaletasYTonosDeAlerta.php:22-30` | anclas | 1 |
| `tests/FocoVisibleTest.php:95-167` · `:180-185` | ancla mala y resolutor · fondos viejos | 1 · 3 |
| `tests/ContrasteTokensTest.php:17-112,130-175` | anclas, `tokenHex`, regex de hex | 1 (y valores en 3) |
| `tests/ContrasteMensajeErrorTest.php:69-87` · `:11-13` | regex de hex · comentario con cifras viejas | 1 · 3 |
| `tests/AnuncioYResumenTest.php:482-493`, `TextareaYCasillaTest.php:323-334`, `ZonaArchivosAccesibleTest.php:288-301`, `CalendarioFechaMinimaTest.php:146-149`, `AgendaDeHorasTest.php:527-530` | anclas | 1 |
| `tests/AlertaRolEIconoTest.php:156`, `BotonEstadosTest.php:31,176`, `ContrasteAlertaTest.php:84,130` | consumen `paletasDelPaquete()` | 1 |
| `tests/BordeDeSuperficieTest.php:83-93,100-103,123-124,250-255,335-340,358-359` | anclas y conteos | 1 |
| `tests/ImpresionGanaAlTemaTest.php:282-310` · `:491-523`, `:23` | `prefers-color-scheme: dark` obligatorio · acento del papel y comentario | 2 · 3 |
| `tests/HojaImprimibleTest.php:411-432` (`:428`) | literal `#111620` | 3 |
| `tests/SelectorDeTemaTest.php:14-25,97-112,117-152,178-217,268-277,332-362,469-527,563` | omisión, meta, radios `light/dark/system`, JS, `color-scheme`, banco y su conteo con `motoresDeBancos()` | 2 |
| `tests/navegador/selector-tema.py:15-21,78-80,480-538,579-602` | páginas, orden con «sistema» por omisión, transición sin preferencia y sin JS sobre `sistema.html`, bucle principal | 2 |
| `tests/AnilloDeAvanceTest.php:266` | ancla del congelador | 2 |
| `tests/CalendarioFechaMinimaTest.php:452-454` | comentario con cifras viejas | 3 |
| `tests/GeneraVitrinaTest.php:765` | comentario teal/ámbar | 4 |
| `tests/HefestoPanelTest.php:66` | título «acero» | 4 |
| `tests/TemaFilamentTest.php:196-210` | `hf-fall` | 5 |
| `tests/FranjaDeMarcaTest.php:56-57` | `.fi-topbar::before` con `--hf-t-ember/acero/oro` | 5 (los nombres se conservan, cambian los valores) |
| `tests/FocoDelPanelFilamentTest.php:56-70` (#18) | `var(--hf-t-cielo)` en la barra | 5 |
| `tests/navegador/selector-tema.py:76` | `FONDO` viejo | 3 |
| `tests/navegador/foco-del-panel.py` (#18) | mide en el render | no se toca (ver «Notas del arquitecto (2-dic)»: hoy no cumple los candados de #22) |
| `resources/views/components/otp-input.blade.php` (#20) | ahora lee `--hf-danger-*` (error en texto) | 3 (entra al registro de `PeligroNoSoloColorTest` como `texto`; el componente no se edita) |
| `.github/workflows/bancos-navegador.yml:24-48` | `paths:` con los archivos del grupo `bancos` | 6 (una línea: `tests/LineaOriginalNavegadorTest.php`) |

## Tarea 1 — Los ayudantes recortan por selector y resuelven alias dentro de su bloque

**Archivos:** `tests/Helpers/TokensDeTema.php` (nuevo), `tests/Pest.php`, `tests/Helpers/PaletasYTonosDeAlerta.php`,
`tests/TokensDeTemaTest.php` (nuevo), `tests/TokensPorTemaTest.php` (nuevo),
`tests/fixtures/generar-tokens-por-tema.php` (nuevo), `tests/fixtures/tokens-por-tema-0.2.1.json` (nuevo,
**generado con las hojas sin tocar**), y la migración de anclas en `tests/FocoVisibleTest.php`,
`ContrasteTokensTest.php`, `ContrasteMensajeErrorTest.php`, `AnuncioYResumenTest.php`, `TextareaYCasillaTest.php`,
`ZonaArchivosAccesibleTest.php`, `CalendarioFechaMinimaTest.php`, `AgendaDeHorasTest.php`,
`BordeDeSuperficieTest.php`, `AlertaRolEIconoTest.php`, `BotonEstadosTest.php`, `ContrasteAlertaTest.php`.
Ninguna hoja CSS cambia en esta tarea.

**Contrato:**

- `tests/Helpers/TokensDeTema.php` (lo carga el `glob` de `Pest.php:22-24`; **no** usa funciones de Pest, para que
  el generador lo pueda incluir solo). Funciones, con PHPDoc de tipos para PHPStan nivel 8:
  - `rutaDeHoja(string $hoja): string` — `'ui'` → `resources/css/hefesto-ui.css`, `'filament'` → la del panel.
  - `normalizarSelector(string $s): string` (espacios colapsados, `, ` entre selectores) y
    `normalizarMedia(string $m): string` (espacios colapsados, sin espacio tras `(` ni antes de `)`, `: ` tras dos
    puntos).
  - `reglasDeHoja(string $css): list<array{media: ?string, selector: string, cuerpo: string, orden: int}>` — quita
    comentarios, recorre por llaves balanceadas, entra en `@media` (un nivel, media normalizada sin `@media`),
    salta cualquier otra regla `@…` con bloque (`@page`, `@keyframes`, `@supports`).
  - `declaracionesDe(string $cuerpo): array<string, string>` — `--nombre => valor` (la última gana).
  - `mapaDeTemas(): array<string, array{0: string, 1: string, 2: string, 3: ?string}>` — `clave => [hoja, tema,
    selector exacto, media exacta o null]`, en orden de cascada. **Único lugar que sabe cómo está escrita la
    cascada.** En esta tarea describe la 0.2.1:
    `ui·claro` `[ui, claro, ':root', null]` · `ui·oscuro-sistema` `[ui, oscuro,
    ':root:not([data-hf-theme="light"]):not([data-theme="light"]):not(.light)', 'screen and (prefers-color-scheme:
    dark)']` · `ui·oscuro-explicito` `[ui, oscuro, '[data-hf-theme="dark"], [data-theme="dark"], .dark', null]` ·
    `ui·claro-forzado` `[ui, claro, '[data-hf-theme="light"]', null]` · `ui·papel` `[ui, papel, ':root,
    [data-hf-theme="dark"], [data-theme="dark"], .dark', 'print']` · `filament·claro` `[filament, claro, ':root',
    null]` · `filament·oscuro` `[filament, oscuro, '.dark', null]` · `filament·papel` `[filament, papel, ':root,
    [data-hf-theme="dark"], [data-theme="dark"], .dark', 'print']`.
  - `bloquesDeTema(): array<string, array{hoja: string, tema: string, selector: string, media: ?string, cuerpo:
    string, declaraciones: array<string, string>, orden: int}>` — para cada clave, la **única** regla con ese
    selector y esa media que declara `--hf-text` (así el `:root` de marca no se confunde con el de tema). Cero o
    más de una lanza `RuntimeException` con la clave y el conteo.
  - `bloqueCanonico(string $hoja, string $tema): string` — la **última** clave del mapa con esa hoja y ese tema.
  - `invariantesDeCss(string $css): array<string, string>` — declaraciones `--hf-p-*`, `--hf-t-*` y `--hf-brand-*`
    de las reglas sin media cuyo selector es exactamente `:root`. `invariantesDe(string $hoja)` la aplica a la hoja.
  - `colorEnDeclaraciones(?string $valor, array $propias, array $invariantes, int $saltos = 0): ?string` — `#rrggbb`
    en minúsculas; `var(--x[, respaldo])` se busca en `$propias` y, **solo si el nombre es `--hf-p-*`, `--hf-t-*` o
    `--hf-brand-*`**, en `$invariantes`; el respaldo del `var()` se ignora (el respaldo no es la paleta);
    `color-mix(in srgb, A P%, B)` con la misma aritmética de `Pest.php:147-165`; cualquier otra cosa, `null`.
    Más de 8 saltos, `null`.
  - `colorDeTema(string $clave, string $token): ?string` — `$token` sin `--hf-`.
  - `tablaDeTema(): array<string, array<string, string>>` — claves `ui·claro`, `ui·oscuro`, `ui·papel`,
    `filament·claro`, `filament·oscuro`, `filament·papel` (en ese orden); por cada una, del bloque canónico, todo
    `--hf-*` declarado que no sea `p-`, `t-` ni `brand-` y que resuelva a color, ordenado por nombre.
- `tests/Pest.php`: `tokenHex($bloque, $nombre)` y `tokenColor($bloque, $hoja, $nombre)` **conservan la firma** y
  pasan a `colorEnDeclaraciones(declaracionesDe($bloque)[…], declaracionesDe($bloque), $invariantes)`, con
  `$invariantes` = los de las dos hojas (`tokenHex`) o los de `$hoja` (`tokenColor`). `bloqueTrasAncla()` y
  `colorResuelto()` no cambian (se usan para otras cosas).
- `paletasDelPaquete()` (`tests/Helpers/PaletasYTonosDeAlerta.php`) devuelve `array<string, array{0: string, 1:
  string}>` = `[css de la hoja, cuerpo del bloque canónico]` con las mismas cuatro claves de hoy; sus tres
  consumidores dejan de llamar a `bloqueTrasAncla()` y usan el bloque directo.
- Toda prueba que recortaba un bloque de tema con `bloqueTrasAncla()` y un comentario pasa a `bloquesDeTema()`,
  `bloqueCanonico()` o `colorDeTema()`. Ninguna aserción se debilita: lo que se medía en N bloques se sigue
  midiendo en los mismos N (ahora por clave). Los conteos de `BordeDeSuperficieTest.php:83-93,358-359` y
  `ContrasteTokensTest.php:71-81,136` pasan a «cada bloque de `bloquesDeTema()` de esa hoja declara el token y los
  gemelos resuelven igual». `ContrasteMensajeErrorTest.php:69-87` pasa a «en cada bloque claro y oscuro de las dos
  hojas, `danger-fg` sobre `danger-bg` ≥ 4,5:1». Los `continue` silenciosos de `AnuncioYResumenTest:492-494` y
  `ZonaArchivosAccesibleTest:299-301` y el cast de `TextareaYCasillaTest:323-334` pasan a fallar con mensaje si el
  color no se resuelve.
- `FocoVisibleTest.php:95-167`: recorre `bloquesDeTema()` salvo papel (en papel no hay foco), resuelve con
  `colorDeTema()`, sin resolutor propio y sin saltar superficies: `bg`, `surface`, `surface-2`, `surface-3` deben
  resolver en cada bloque (`panel` se mide si existe).
- Generador: `php tests/fixtures/generar-tokens-por-tema.php > tests/fixtures/tokens-por-tema-0.2.1.json`, con
  las hojas **sin tocar**, antes de cualquier otro cambio. Contenido del script:

```php
<?php

// Fotografía de los colores resueltos de la 0.2.1, por hoja y tema. Se genera UNA vez,
// antes de tocar las hojas: kit-linea-original, tareas 1 y 2.
require __DIR__.'/../Helpers/TokensDeTema.php';

echo json_encode(tablaDeTema(), JSON_PRETTY_PRINT | JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES | JSON_THROW_ON_ERROR), "\n";
```

**Test (escribirlo primero) — `tests/TokensDeTemaTest.php`:**

```php
<?php

/*
 * Los bloques de tema se recortan por SELECTOR y los alias se resuelven DENTRO
 * de su bloque (kit-linea-original, tarea 1). Antes, `bloqueTrasAncla()` tomaba
 * el primer `{` tras un comentario y `tokenColor()` seguía un `var()` hasta la
 * primera declaración de la hoja, fuera del tema medido: FocoVisibleTest medía
 * el oscuro del sistema operativo creyendo medir el claro forzado.
 */

it('el mapa de temas encuentra cada bloque y cada uno declara --hf-text', function () {
    $bloques = bloquesDeTema();

    expect(array_keys($bloques))->toBe(array_keys(mapaDeTemas()));

    foreach ($bloques as $clave => $b) {
        expect($b['declaraciones'])->toHaveKey('--hf-text', "«{$clave}» no declara --hf-text: se recortó mal.");
        expect(in_array($b['tema'], ['claro', 'oscuro', 'papel'], true))->toBeTrue("«{$clave}» tiene un tema desconocido.");
        expect(in_array($b['hoja'], ['ui', 'filament'], true))->toBeTrue("«{$clave}» tiene una hoja desconocida.");
    }
});

it('cada hoja tiene claro, oscuro y papel', function () {
    foreach (['ui', 'filament'] as $hoja) {
        foreach (['claro', 'oscuro', 'papel'] as $tema) {
            $clave = bloqueCanonico($hoja, $tema);

            expect(bloquesDeTema()[$clave]['hoja'])->toBe($hoja);
            expect(bloquesDeTema()[$clave]['tema'])->toBe($tema);
        }
    }
});

it('todo bloque claro de hefesto-ui.css resuelve el fondo claro, no el del sistema operativo', function () {
    $claro = colorDeTema(bloqueCanonico('ui', 'claro'), 'bg');
    $oscuro = colorDeTema(bloqueCanonico('ui', 'oscuro'), 'bg');

    expect($claro)->not->toBeNull()->and($oscuro)->not->toBeNull();
    expect($claro)->not->toBe($oscuro);

    foreach (bloquesDeTema() as $clave => $b) {
        if ($b['hoja'] === 'ui' && $b['tema'] === 'claro') {
            expect(colorDeTema($clave, 'bg'))->toBe($claro, "«{$clave}» no resuelve el fondo claro.");
        }
    }
});

it('los bloques gemelos de un mismo tema resuelven igual, token por token', function () {
    $tabla = tablaDeTema();

    foreach (bloquesDeTema() as $clave => $b) {
        $referencia = $tabla[$b['hoja'].'·'.$b['tema']];

        expect(count($referencia))->toBeGreaterThan(20, "La tabla de {$b['hoja']}·{$b['tema']} casi no tiene colores.");

        foreach ($referencia as $token => $hex) {
            expect(colorDeTema($clave, $token))->toBe($hex, "«{$clave}»: --hf-{$token} no coincide con su gemelo.");
        }
    }
});

it('un alias se resuelve dentro de su bloque y un primitivo entre los invariantes', function () {
    $propias = [
        '--hf-danger-fg' => '#EF4444',
        '--hf-field-border-error' => 'var(--hf-danger-fg)',
        '--hf-accent' => 'var(--hf-p-coral-400)',
        '--hf-soft' => 'color-mix(in srgb, var(--hf-accent) 50%, #000000)',
        '--hf-hint' => 'var(--hf-muted)',
        '--hf-respaldo' => 'var(--hf-no-existe, #123456)',
    ];
    $invariantes = ['--hf-p-coral-400' => '#FF744B', '--hf-muted' => '#123456'];

    expect(colorEnDeclaraciones('var(--hf-field-border-error)', $propias, $invariantes))->toBe('#ef4444');
    expect(colorEnDeclaraciones('var(--hf-accent)', $propias, $invariantes))->toBe('#ff744b');
    expect(colorEnDeclaraciones('var(--hf-soft)', $propias, $invariantes))->toBe('#803a26');
    // Un semántico que el bloque no declara NO se busca en otro tema ni entre los invariantes.
    expect(colorEnDeclaraciones('var(--hf-hint)', $propias, $invariantes))->toBeNull();
    // El respaldo de un var() no es la paleta.
    expect(colorEnDeclaraciones('var(--hf-respaldo)', $propias, $invariantes))->toBeNull();
    expect(colorEnDeclaraciones('var(--hf-p-no-existe-1)', $propias, $invariantes))->toBeNull();
});

it('tokenHex y tokenColor ya no salen del bloque que se les pasa', function () {
    $bloque = '{ --hf-bg: #0b0f14; --hf-field-border-error: var(--hf-danger-fg); --hf-danger-fg: #EF4444; }';

    expect(tokenHex($bloque, 'field-border-error'))->toBe('#ef4444');
    // Antes resolvía con la primera --hf-danger-fg de la hoja (la del tema claro).
    expect(tokenColor('{ --hf-x: var(--hf-danger-fg); }', cssHefestoUi(), 'x'))->toBeNull();
});

it('ninguna prueba recorta un bloque de tema por comentario', function () {
    $anclas = [
        'Valores LIGHT (default)',
        'Regla 1: preferencia del OS',
        'Regla 2: activadores EXPLÍCITOS de dark',
        'Regla 3: override EXPLÍCITO a light',
        '[data-hf-theme="light"]',
        'En oscuro mandan los tonos claros de la paleta',
        'Tema Filament de Hefesto',
    ];

    $culpables = [];

    foreach (glob(__DIR__.'/*Test.php') ?: [] as $archivo) {
        foreach (file($archivo) ?: [] as $n => $linea) {
            if (! str_contains($linea, 'bloqueTrasAncla(')) {
                continue;
            }

            foreach ($anclas as $ancla) {
                if (str_contains($linea, "'".$ancla."'")) {
                    $culpables[] = basename($archivo).':'.($n + 1);
                }
            }
        }
    }

    $paletas = (string) file_get_contents(__DIR__.'/Helpers/PaletasYTonosDeAlerta.php');

    foreach ($anclas as $ancla) {
        if (str_contains($paletas, "'".$ancla."'")) {
            $culpables[] = 'Helpers/PaletasYTonosDeAlerta.php → '.$ancla;
        }
    }

    expect($culpables)->toBe([], 'Recortan un bloque de tema por comentario (usar bloquesDeTema()): '.implode(' | ', $culpables));
});
```

**Test (escribirlo primero) — `tests/TokensPorTemaTest.php`:**

```php
<?php

/*
 * Red de seguridad de la reorganización (kit-linea-original, tareas 1 y 2): ningún
 * color RESUELTO cambia mientras se reordena la cascada. La referencia se generó
 * con las hojas de la 0.2.1 (tests/fixtures/generar-tokens-por-tema.php). La
 * tarea 3 la reemplaza a propósito por la tabla de la paleta nueva.
 */

it('ningún color resuelto cambió respecto de la 0.2.1, por hoja y por tema', function () {
    $referencia = json_decode((string) file_get_contents(__DIR__.'/fixtures/tokens-por-tema-0.2.1.json'), true, 512, JSON_THROW_ON_ERROR);

    expect(array_keys($referencia))->toBe(['ui·claro', 'ui·oscuro', 'ui·papel', 'filament·claro', 'filament·oscuro', 'filament·papel']);

    $actual = tablaDeTema();

    foreach ($referencia as $tema => $tokens) {
        expect(count($tokens))->toBeGreaterThan(20, "{$tema}: la referencia casi no tiene colores; se generó mal.");
        expect($actual[$tema])->toBe($tokens, "{$tema}: cambió un color resuelto.");
    }
});
```

**Verificación:**

- Paso de construcción, no de verificación (antes de escribir nada más), genera la referencia:
  `php tests/fixtures/generar-tokens-por-tema.php > tests/fixtures/tokens-por-tema-0.2.1.json && test -s tests/fixtures/tokens-por-tema-0.2.1.json`
  (el generador necesita el ayudante: se escribe el ayudante, se genera, y recién después se tocan `Pest.php` y las
  pruebas). `TokensPorTemaTest` del verde comprueba la referencia.
- Rojo: `bash $S/verificar.sh kit-linea-original 1 --rojo 'vendor/bin/pest tests/TokensDeTemaTest.php'` → fallan
  «tokenHex y tokenColor ya no salen del bloque» (hoy resuelve con la hoja entera) y «ninguna prueba recorta un
  bloque de tema por comentario» (lista los archivos del diagnóstico).
- Verde: `bash $S/verificar.sh kit-linea-original 1 'test ! -e .venv-a11y && vendor/bin/pest tests/TokensDeTemaTest.php tests/TokensPorTemaTest.php tests/FocoVisibleTest.php tests/ContrasteTokensTest.php tests/ContrasteMensajeErrorTest.php tests/AnuncioYResumenTest.php tests/TextareaYCasillaTest.php tests/ZonaArchivosAccesibleTest.php tests/CalendarioFechaMinimaTest.php tests/AgendaDeHorasTest.php tests/BordeDeSuperficieTest.php tests/AlertaRolEIconoTest.php tests/BotonEstadosTest.php tests/ContrasteAlertaTest.php'`
  → 0 fallos: las dos pruebas nuevas y las doce con anclas migradas. `AgendaDeHorasTest` está en el grupo
  `bancos` (lanza `tests/navegador/agenda-de-horas*.py`): el `test ! -e .venv-a11y` garantiza que localmente sus
  casos de navegador se saltan y no abren Chromium (sus banco y conteos con `motoresDeBancos()` no se tocan; los
  corre `bancos-navegador.yml` en el PR). `AlertaRolEIconoTest` no abre navegador: ejecuta `python3
  scripts/gen-registry.py`, que sí está permitido. El resto de la suite (muchas pruebas leen las hojas) lo corre el
  CI del PR, no el constructor.

**Criterios de aceptación:** las dos pruebas nuevas en verde; `git diff --stat` no muestra ningún `.css`; la
referencia JSON tiene las seis claves con más de 20 colores cada una; el caso «light forzado» de `FocoVisibleTest`
mide `#f5f6f8` como fondo (no `#0b0f14`).

## Tarea 2 — Oscuro siempre por omisión, crema solo por elección, una sola copia del oscuro y la trampa cerrada

**Archivos:** `resources/css/hefesto-ui.css`, `resources/css/hefesto-ui-filament.css` (solo el selector del papel),
`resources/views/components/selector-tema.blade.php`, `resources/views/components/{app-shell,auth-shell,dashboard-shell}.blade.php`
(prop `theme` y meta), `tests/Helpers/TokensDeTema.php` (solo `mapaDeTemas()`), `tests/EspecificidadDeTemaTest.php`
(nuevo), `tests/SelectorDeTemaTest.php`, `tests/navegador/selector-tema.py`, `tests/ImpresionGanaAlTemaTest.php`,
`tests/AnilloDeAvanceTest.php`, `DESIGN.md` (§3 y §10), `README.md` (`:134-149` la jerarquía y la sección del selector de tema), `CHANGELOG.md`.

**Contrato:**

- `hefesto-ui.css` queda con la jerarquía de la decisión 1, **sin cambiar ningún valor**: los valores del bloque
  oscuro nuevo son los de `:231-289`; los del crema (las dos copias), los de `:42-155` menos los invariantes. Los
  invariantes (`--hf-radius*`, `--hf-ease`, `--hf-dur`, `--hf-dur-slow` con su comentario) pasan al `:root`
  invariante de arriba, junto a la marca. `--hf-font-*`, `--hf-topbar-h`, sombras, `--hf-ring`, `--hf-glow` y la
  placa siguen por tema en esta tarea (la 4 unifica la tipografía y la barra).
- Desaparece la regla del sistema sobre `:root` (`:158-226`): **ninguna** regla de la hoja sigue
  `prefers-color-scheme` salvo la del crema bajo `[data-hf-theme="system"]`.
- El bloque de reducción de movimiento (`:354-356`) sigue después de los bloques de tema.
- La cabecera `:1-21` se reescribe con la jerarquía nueva. Los comentarios largos de `--hf-field-border`,
  `--hf-overlay-border`, `--hf-scrim` y `--hf-focus` se conservan una vez (en el oscuro), con «ver el bloque
  oscuro» en el crema; sus cifras se actualizan en la tarea 3.
- Papel, en **las dos hojas**: el selector pasa a `:root, [data-hf-theme="dark"], [data-theme="dark"], .dark,
  [data-hf-theme="light"], [data-theme="light"], .light, [data-hf-theme="system"]`. Sin otro cambio en la del panel.
- `selector-tema.blade.php` (decisión 2):
  - `$opciones` y el campo `hf-tema` **no cambian** de vocabulario: los radios siguen enviando `sistema`, `claro` u
    `oscuro` (se reordenan a Oscuro, Claro, Sistema: Oscuro es la marca). `$alias` sigue aceptando
    `dark`/`light`/`system` como entrada de `value`. Sin valor, o con un valor desconocido, queda marcado `oscuro`.
  - JS (`:85-124`): `oscuro` → `setAttribute('data-hf-theme', 'dark')`, `claro` → `'light'`, `sistema` →
    `setAttribute('data-hf-theme', 'system')`. Ya no hay `removeAttribute('data-hf-theme')`.
  - Comentario de contrato (`:15-33`): se conserva la ruta POST del anfitrión con `hf-tema` en
    `{sistema, claro, oscuro}`; el punto 2 (`:26-28`) pasa a la tabla de la decisión 2 («el anfitrión pasa al
    armazón `theme` = la cookie tal cual; el armazón traduce») y dice que sin cookie el kit queda oscuro.
  - Reglas `color-scheme` (`:191-198`), en este orden:
    `@media screen { :root, [data-hf-theme="dark"], [data-theme="dark"], .dark { color-scheme: dark; } }`,
    `@media screen and (prefers-color-scheme: light) { [data-hf-theme="system"]:where(:not(.dark):not([data-theme="dark"])) { color-scheme: light; } }`,
    `[data-hf-theme="light"], [data-theme="light"], .light { color-scheme: light; }`. Ningún `color-scheme: dark`
    fuera de `@media screen` (en papel el navegador queda en claro). El comentario `:177-190` se actualiza.
- Armazones (`app-shell`, `auth-shell`, `dashboard-shell`): `theme` se traduce con el mapeo de la decisión 2
  (`oscuro`/`dark` → `dark`, `claro`/`light` → `light`, `sistema`/`system` → `system`, cualquier otro valor o
  ninguno → sin atributo), así un valor arbitrario de la cookie nunca llega al atributo. Meta `color-scheme`: sin
  atributo `dark`, `light` → `light`, `dark` → `dark`, `system` → `dark light`. Comentarios «null sigue al sistema
  operativo» → «sin tema = oscuro, la marca». `error-page` no cambia (ya es `dark` por omisión).
- `README.md`, sección del selector de tema, con el título «Contrato del tema (dos capas)»:
  - **Capa 1, preferencia guardada:** cookie `hf-tema` con valores `oscuro | claro | sistema` (y el mismo nombre en
    el campo del formulario). En un anfitrión Laravel la escribe el servidor (ruta POST del anfitrión) y el
    anfitrión la pasa tal cual a `theme` del armazón y a `value` del selector.
  - **Capa 2, lo que lee el CSS:** atributo `data-hf-theme` en `<html>` con valores `dark | light | system`.
    Mapeo: oscuro→`dark`, claro→`light`, sistema→`system`; sin cookie o valor fuera de la lista → sin atributo, que
    se ve **oscuro**. Nunca se escriben `oscuro|claro|sistema` en el atributo ni `dark|light|system` en la cookie.
  - Tabla de la decisión 2 con los cuatro casos.
  - **Anfitrión estático sin servidor (Pages, Astro estático):** la preferencia la guarda un script del anfitrión
    (con nonce si hay CSP), en la cookie `hf-tema` escrita por JS o en `localStorage['hf-tema']`, con el mismo nombre
    y los mismos valores `oscuro|claro|sistema`; el script aplica el mismo mapeo y la misma lista blanca antes del
    primer pintado. El kit no trae ese script (los componentes del kit no llevan `<script>`).
  - Panel Filament: fuera del contrato; usa `.dark` y su propio conmutador.
- `mapaDeTemas()` pasa a: `ui·oscuro` `[ui, oscuro, ':root, [data-hf-theme="dark"], [data-theme="dark"], .dark',
  null]` · `ui·claro-sistema` `[ui, claro, '[data-hf-theme="system"]:where(:not(.dark):not([data-theme="dark"]))',
  'screen and (prefers-color-scheme: light)']` · `ui·claro-explicito` `[ui, claro, '[data-hf-theme="light"],
  [data-theme="light"], .light', null]` · `ui·papel` (selector nuevo) · `filament·claro` · `filament·oscuro` ·
  `filament·papel` (selector nuevo). `TokensPorTemaTest` **sigue verde sin tocar la referencia**: esa es la prueba
  de que la cascada se reordenó sin cambiar un color.
- Pruebas existentes que se adaptan:
  - `SelectorDeTemaTest.php:14-25` (comentario), `:97-112` (sin tema no escribe `data-hf-theme`: se queda; el bucle
    `:106` agrega `system`), `:134` → `['' => 'dark', 'theme="light"' => 'light', 'theme="dark"' => 'dark',
    'theme="system"' => 'dark light']`, `:178-217` → los radios siguen siendo `sistema`/`claro`/`oscuro`, pero sin
    valor (y con valor hostil) marca `oscuro`, no `sistema`; los alias `dark`/`light`/`system` marcan su equivalente;
    `:268-277` → exige
    `setAttribute('data-hf-theme', 'system')` y **prohíbe** `removeAttribute('data-hf-theme')`; `:332-362` → las tres
    reglas de arriba (la de `:359` pasa a la de `system` en `prefers-color-scheme: light`); `:469-527` (banco) →
    `$paginas = ['oscuro' => 'oscuro', 'claro' => 'claro', 'sistema' => 'sistema']` (el anfitrión pasa la cookie tal
    cual) más una página `sin-cookie` que nace con `oscuro` marcado, sin atributo y con meta `dark`. El archivo
    conserva `uses()->group('bancos');` (`:5`). El conteo de `:563` (hoy `6 * count(motoresDeBancos())`, «tres
    páginas × dos preferencias del SO») pasa a `8 * count(motoresDeBancos())` con el comentario «cuatro páginas ×
    dos preferencias del SO × los motores de la corrida»: nunca un número fijo de navegadores (LECCIÓN 19).
  - `tests/navegador/selector-tema.py:15-21` (docstring) y `:78-80` → `TEMA_DE = {"sistema": "system", "claro": "light", "oscuro": "dark", "sin-cookie": None}`,
    `ORDEN = ["oscuro", "claro", "sistema"]` (es el orden de los radios: `sin-cookie` no entra ahí); `paginas` (`:564`,
    hoy `[carpeta / f"{n}.html" for n in ORDEN]`) pasa a las tres de `ORDEN` más `carpeta / "sin-cookie.html"`, y el
    recorrido trata `sin-cookie` como radio marcado `oscuro` sin atributo. Se agrega `sin-cookie.html` (sin atributo,
    `oscuro` marcado). El bucle
    principal (`:579-602`, `for so in ("light", "dark")` en `:583`) recorre las cuatro páginas: `sin-cookie.html` se espera
    oscura con el SO en `light` y en `dark`; `sistema.html`, crema solo con el SO en `light`. Las funciones
    `transiciones_sin_preferencia` (`:480-491`) y `sin_javascript` (`:493-538`), llamadas en `:600-601`, pasan de `sistema.html` a
    `sin-cookie.html` (al cargar, la píldora encendida es `oscuro`); `transiciones_sin_preferencia`, que ya abre el
    contexto con `no-preference`, agrega que el fondo de `sin-cookie.html` es el oscuro. Se conservan sin cambio el
    import `from lanzamiento import motores_activos, opciones_de_lanzamiento` (`:66`), `NAVEGADORES =
    motores_activos(("chromium", "firefox"))` (`:70`) y `.launch(**opciones_de_lanzamiento(nav))` (`:580`); ningún
    `press("Enter")` nuevo lee `pagina.url` sin esperar (candados de `BancosDeNavegadorEnCiTest`).
  - `ImpresionGanaAlTemaTest.php:282-310` busca `prefers-color-scheme\s*:\s*(dark|light)`, exige `screen` en cada
    una **y** que el selector de cada una contenga `[data-hf-theme="system"]`.
  - `AnilloDeAvanceTest.php:266` pasa a «ningún bloque de `bloquesDeTema()` declara `--hf-dur` ni `--hf-dur-slow`».
- `DESIGN.md` §3: la jerarquía nueva con sus cinco pasos; **el oscuro es la marca y va siempre por omisión, aunque
  el sistema informe `light`; el crema solo por elección explícita (`data-hf-theme="light"`, `[data-theme="light"]`,
  `.light`) o por «Sistema» (`data-hf-theme="system"`) con el SO en claro**; la tabla del mapeo cookie → atributo
  (decisión 2); por qué en el panel la ausencia de `.dark` es crema (decisión 3); y la trampa
  reemplazada por «todas las reglas de tema puntúan 0,1,0 y gana el orden». §10: `:where()` permitido sin
  `@supports`, con la razón (si cae, queda el oscuro, que es la marca). `README.md:134-149`: la jerarquía.
- `CHANGELOG.md` bajo `## [Sin publicar]`, `### Cambiado`: «**Rompe la apariencia:** el tema por omisión de
  `hefesto-ui.css` y de los armazones pasa a **oscuro, siempre**, aunque el sistema del visitante prefiera claro.
  El crema entra solo por `data-hf-theme="light"`, `data-theme="light"` o `.light`, o por la opción «Sistema»
  (`data-hf-theme="system"`). «Sistema» ahora sigue al SO mediante `data-hf-theme="system"`; sin cookie el kit
  queda oscuro. El contrato con el anfitrión (cookie y campo `hf-tema`, `sistema | claro | oscuro`) no cambia.»

**Test (escribirlo primero) — `tests/EspecificidadDeTemaTest.php`:**

```php
<?php

use Illuminate\Support\Facades\Blade;

/*
 * Jerarquía de la línea original (kit-linea-original, tarea 2). Decisión de
 * César (2026-12-01): el oscuro es la marca y va SIEMPRE por omisión, aunque el
 * sistema del visitante informe «light». El crema entra solo por elección
 * explícita (light) o por «Sistema» (data-hf-theme="system") con el SO en claro.
 * Todas las reglas de tema puntúan 0,1,0 y gana el ORDEN: antes la del sistema
 * puntuaba 0,4,0 y solo «funcionaba» porque los bloques eran idénticos (DESIGN §3).
 */

/** Especificidad (ids, clases, tipos) de un selector simple; `:where()` no suma. */
function especificidadDeTema(string $selector): array
{
    $s = (string) preg_replace('/:where\((?:[^()]|\((?:[^()]|\([^()]*\))*\))*\)/', '', $selector);
    $ids = preg_match_all('/#[A-Za-z_-]/', $s);
    $clases = preg_match_all('/\.[A-Za-z_-]|\[[^\]]+\]|:(?!not\(|where\(|is\()[a-z-]+/', $s);

    return [$ids, $clases, 0];
}

/** El CSS que viaja en el @once de selector-tema. */
function cssDelSelectorDeTema(): string
{
    $fuente = (string) file_get_contents(__DIR__.'/../resources/views/components/selector-tema.blade.php');

    expect(preg_match('#<style[^>]*>(.*?)</style>#s', $fuente, $m))->toBe(1);

    return $m[1];
}

const SELECTOR_CREMA_POR_SISTEMA = '[data-hf-theme="system"]:where(:not(.dark):not([data-theme="dark"]))';

it('el mapa describe la jerarquía nueva', function () {
    expect(array_keys(mapaDeTemas()))->toBe([
        'ui·oscuro', 'ui·claro-sistema', 'ui·claro-explicito', 'ui·papel',
        'filament·claro', 'filament·oscuro', 'filament·papel',
    ]);
});

it('el oscuro es el tema de :root, fuera de toda media, y existe una sola vez', function () {
    $oscuro = bloquesDeTema()['ui·oscuro'];

    expect($oscuro['media'])->toBeNull();
    expect(explode(', ', $oscuro['selector']))->toBe([':root', '[data-hf-theme="dark"]', '[data-theme="dark"]', '.dark']);

    $conTexto = array_filter(
        reglasDeHoja(cssHefestoUi()),
        fn (array $r): bool => array_key_exists('--hf-text', declaracionesDe($r['cuerpo']))
    );

    // oscuro, crema por «Sistema», crema explícito y papel: la triplicación del oscuro se fue.
    expect(count($conTexto))->toBe(4);
});

it('el sistema operativo solo manda bajo data-hf-theme="system": ninguna regla de preferencia toca :root', function () {
    foreach (reglasDeHoja(cssHefestoUi()) as $r) {
        if ($r['media'] === null || ! str_contains($r['media'], 'prefers-color-scheme')) {
            continue;
        }

        expect($r['media'])->toBe('screen and (prefers-color-scheme: light)', 'Solo existe la preferencia light, y solo en pantalla.');
        expect($r['selector'])->toBe(SELECTOR_CREMA_POR_SISTEMA, 'Una regla de preferencia del sistema alcanza algo más que «Sistema».');
    }

    expect(bloquesDeTema()['ui·claro-sistema']['selector'])->toBe(SELECTOR_CREMA_POR_SISTEMA);
});

it('las dos copias del crema son idénticas', function () {
    expect(bloquesDeTema()['ui·claro-sistema']['declaraciones'])
        ->toBe(bloquesDeTema()['ui·claro-explicito']['declaraciones']);
});

it('toda regla de tema de pantalla puntúa 0,1,0 y el orden es oscuro, crema por sistema, crema explícito, papel', function () {
    $b = bloquesDeTema();

    foreach (['ui·oscuro', 'ui·claro-sistema', 'ui·claro-explicito'] as $clave) {
        foreach (explode(', ', $b[$clave]['selector']) as $selector) {
            expect(especificidadDeTema($selector))->toBe([0, 1, 0], "«{$clave}»: `{$selector}` no puntúa 0,1,0.");
        }
    }

    expect($b['ui·oscuro']['orden'])->toBeLessThan($b['ui·claro-sistema']['orden']);
    expect($b['ui·claro-sistema']['orden'])->toBeLessThan($b['ui·claro-explicito']['orden']);
    expect($b['ui·claro-explicito']['orden'])->toBeLessThan($b['ui·papel']['orden']);
});

it('el papel alcanza a los siete activadores en las dos hojas', function () {
    foreach (['ui·papel', 'filament·papel'] as $clave) {
        expect(explode(', ', bloquesDeTema()[$clave]['selector']))->toBe([
            ':root', '[data-hf-theme="dark"]', '[data-theme="dark"]', '.dark',
            '[data-hf-theme="light"]', '[data-theme="light"]', '.light', '[data-hf-theme="system"]',
        ]);
    }
});

it('selector-tema declara color-scheme con la misma jerarquía, el oscuro solo en pantalla', function () {
    $reglas = array_values(array_filter(
        reglasDeHoja(cssDelSelectorDeTema()),
        fn (array $r): bool => str_contains($r['cuerpo'], 'color-scheme')
    ));

    $resumen = array_map(fn (array $r): array => [
        $r['media'],
        $r['selector'],
        trim((string) preg_replace('/^.*color-scheme\s*:\s*([a-z]+).*$/s', '$1', $r['cuerpo'])),
    ], $reglas);

    expect($resumen)->toBe([
        ['screen', ':root, [data-hf-theme="dark"], [data-theme="dark"], .dark', 'dark'],
        ['screen and (prefers-color-scheme: light)', SELECTOR_CREMA_POR_SISTEMA, 'light'],
        [null, '[data-hf-theme="light"], [data-theme="light"], .light', 'light'],
    ]);
});

it('el conmutador sigue enviando sistema, claro y oscuro; sin valor marca oscuro y «Sistema» pone el atributo', function () {
    $sinValor = Blade::render('<x-hefesto::selector-tema action="/preferencias/tema" />');

    foreach (['oscuro', 'claro', 'sistema'] as $valor) {
        expect((bool) preg_match('/<input\b[^>]*\btype="radio"[^>]*\bname="hf-tema"[^>]*\bvalue="'.$valor.'"/', $sinValor))
            ->toBeTrue("Falta el radio «{$valor}».");
    }

    expect((bool) preg_match('/<input\b[^>]*\bvalue="oscuro"[^>]*\bchecked\b/', $sinValor))->toBeTrue('Sin cookie no queda marcado Oscuro.');

    foreach (['sistema' => 'sistema', 'claro' => 'claro', 'oscuro' => 'oscuro', 'system' => 'sistema', '<b>x</b>' => 'oscuro'] as $entrada => $marcado) {
        $html = Blade::render('<x-hefesto::selector-tema action="/preferencias/tema" value="'.e($entrada).'" />');

        expect((bool) preg_match('/<input\b[^>]*\bvalue="'.$marcado.'"[^>]*\bchecked\b/', $html))->toBeTrue("value=«{$entrada}» no marca «{$marcado}».");
    }

    $fuente = (string) file_get_contents(__DIR__.'/../resources/views/components/selector-tema.blade.php');

    expect($fuente)->toContain("setAttribute('data-hf-theme', 'system')")
        ->not->toContain("removeAttribute('data-hf-theme')");
});

it('el contrato cookie → atributo: los cuatro casos, en el armazón', function (?string $cookie, ?string $atributo) {
    // El anfitrión pasa la cookie hf-tema tal cual (sistema | claro | oscuro) o nada.
    $props = $cookie === null ? '' : ' theme="'.e($cookie).'"';
    $html = Blade::render("<x-hefesto::app-shell system=\"Licencias\"{$props}>Contenido</x-hefesto::app-shell>");

    preg_match('/<html\b[^>]*>/', $html, $raiz);

    expect($atributo === null
        ? ! str_contains($raiz[0] ?? '', 'data-hf-theme')
        : str_contains($raiz[0] ?? '', 'data-hf-theme="'.$atributo.'"'))
        ->toBeTrue('Cookie «'.($cookie ?? 'sin cookie').'» no da '.($atributo === null ? 'sin atributo' : "data-hf-theme=\"{$atributo}\"").'.');
})->with([
    'oscuro' => ['oscuro', 'dark'],
    'claro' => ['claro', 'light'],
    'sistema' => ['sistema', 'system'],
    'sin cookie' => [null, null],
    'valor basura' => ['"><script>alert(1)</script>', null],
]);

it('el contrato queda escrito en el componente y en el README', function () {
    $componente = (string) file_get_contents(__DIR__.'/../resources/views/components/selector-tema.blade.php');
    $readme = (string) file_get_contents(__DIR__.'/../README.md');

    foreach ([$componente, $readme] as $texto) {
        expect($texto)->toContain('hf-tema')
            ->toContain('sistema')
            ->toContain('data-hf-theme="system"')
            ->toContain('sin cookie');
    }

    expect($componente)->not->toContain("['claro' => 'light', 'oscuro' => 'dark'][\$cookie] ?? null");

    // Las dos capas, sin confundir vocabularios, y la variante estática.
    expect($readme)->toContain('Contrato del tema (dos capas)')
        ->toContain('oscuro | claro | sistema')
        ->toContain('dark | light | system')
        ->toContain("localStorage['hf-tema']");
});

it('los armazones: sin tema oscuro y meta dark; system se escribe y declara dark light; un valor ajeno se ignora', function () {
    $casos = ['' => [null, 'dark'], 'theme="light"' => ['light', 'light'], 'theme="dark"' => ['dark', 'dark'],
        'theme="system"' => ['system', 'dark light'], 'theme="claro"' => ['light', 'light'],
        'theme="oscuro"' => ['dark', 'dark'], 'theme="sistema"' => ['system', 'dark light'], 'theme="sepia"' => [null, 'dark']];

    foreach (['app-shell' => 'system="Licencias"', 'auth-shell' => '', 'dashboard-shell' => ''] as $nombre => $props) {
        foreach ($casos as $tema => [$atributo, $meta]) {
            $html = Blade::render("<x-hefesto::{$nombre} {$props} {$tema}>Contenido</x-hefesto::{$nombre}>");

            preg_match('/<html\b[^>]*>/', $html, $raiz);

            expect($atributo === null
                ? ! str_contains($raiz[0] ?? '', 'data-hf-theme')
                : str_contains($raiz[0] ?? '', 'data-hf-theme="'.$atributo.'"'))
                ->toBeTrue("«{$nombre}» con «{$tema}» escribe mal data-hf-theme.");
            expect((bool) preg_match('/<meta\b[^>]*\bname="color-scheme"[^>]*\bcontent="'.$meta.'"/', $html))
                ->toBeTrue("«{$nombre}» con «{$tema}» no declara color-scheme «{$meta}».");
        }
    }
});

it('el ayudante de especificidad cuenta como CSS', function (string $selector, array $esperado) {
    expect(especificidadDeTema($selector))->toBe($esperado);
})->with([
    [':root', [0, 1, 0]],
    [':root:not(.light)', [0, 2, 0]],
    [SELECTOR_CREMA_POR_SISTEMA, [0, 1, 0]],
    ['[data-hf-theme="light"]', [0, 1, 0]],
    ['.dark', [0, 1, 0]],
]);
```

**Verificación:**

- Rojo: `bash $S/verificar.sh kit-linea-original 2 --rojo 'vendor/bin/pest tests/EspecificidadDeTemaTest.php'` →
  fallan el mapa, el oscuro único, la regla del sistema, el papel, `selector-tema`, el conmutador y los armazones.
- Verde: `bash $S/verificar.sh kit-linea-original 2 'test ! -e .venv-a11y && vendor/bin/pest tests/EspecificidadDeTemaTest.php tests/TokensPorTemaTest.php tests/SelectorDeTemaTest.php tests/ImpresionGanaAlTemaTest.php tests/AnilloDeAvanceTest.php tests/MotoresDeBancosTest.php'`
  → 0 fallos, con `TokensPorTemaTest` verde **y su referencia sin tocar** (`git diff --stat tests/fixtures` vacío).
  `SelectorDeTemaTest` está en el grupo `bancos` (`tests/navegador/selector-tema.py`): localmente su caso de
  navegador se salta por el `test ! -e .venv-a11y` y el resto del archivo (estático) corre; el `.py` cambiado lo
  ejecuta `bancos-navegador.yml` en el PR (Chromium hacia `develop`), con `--fail-on-skipped`.

**Criterios de aceptación:** ningún color resuelto cambió; la hoja declara `--hf-text` en cuatro bloques (antes
cinco) y ninguna regla de preferencia del sistema alcanza `:root`; `git diff` de `hefesto-ui-filament.css` solo toca
el selector del papel; el selector no escribe nada en `localStorage` ni agrega scripts en línea.

## Tarea 3 — Primitivos `--hf-p-*`, semánticos como alias y la paleta calibrada (con el peligro en rosa)

**Archivos:** `resources/css/hefesto-ui.css`, `resources/css/hefesto-ui-filament.css` (bloques `:root{`, `.dark {`
y papel; **no** el cromo), `tests/Helpers/PaletaEsperada.php` (nuevo), `tests/TokensEsperadosTest.php` (nuevo),
`tests/TokensEnCapasTest.php` (nuevo), `tests/ContrasteDePaletaTest.php` (nuevo),
`tests/PeligroNoSoloColorTest.php` (nuevo), se borran `tests/TokensPorTemaTest.php`,
`tests/fixtures/tokens-por-tema-0.2.1.json` y `tests/fixtures/generar-tokens-por-tema.php` (la referencia de la
0.2.1 deja de valer a propósito; la reemplaza la tabla esperada), y se adaptan `tests/FocoVisibleTest.php:180-185`,
`tests/HojaImprimibleTest.php:428`, `tests/ImpresionGanaAlTemaTest.php:23,491-523`,
`tests/ContrasteMensajeErrorTest.php:11-13`, `tests/CalendarioFechaMinimaTest.php:452-454`,
`tests/navegador/selector-tema.py:76`, `CHANGELOG.md`.

**Contrato:**

- **Capa 1, primitivos**: los 55 de la tabla de arriba, `--hf-p-<familia>-<paso>`, solo `#rrggbb`. En
  `hefesto-ui.css`, dentro del `:root` invariante, en un grupo rotulado «Primitivos»; en el panel, al principio de
  su `:root{` (junto a los `--hf-t-*`, para no mover el ancla `:root{`). Mismos nombres y valores en las dos
  hojas; una declaración por hoja; ninguno sin uso.
- **Capa 2, semánticos**: todo color de los bloques de tema y de papel de las dos hojas pasa a `var(--hf-p-…)`
  con los valores de `paletaEsperada()`. Ningún token se renombra ni se borra. `--hf-field-border-error` sigue
  siendo `var(--hf-danger-fg)`; `--hf-hint` del papel sigue `var(--hf-muted)`. Los `--hf-brand-*` pasan a alias de
  primitivos (los valores de la decisión 5 los fija la tarea 4; acá se alias-an con los de hoy si existen como
  primitivo, o quedan literales hasta la tarea 4 — `TokensEnCapasTest` no los vigila). En el panel se **agrega**
  `--hf-panel` en claro, oscuro y papel (hoy no lo declara: así las dos hojas tienen la misma tabla). Se
  **agrega** `--hf-wordmark` (decisión 8) en todos los bloques de tema y de papel de las dos hojas: oscuro
  `var(--hf-p-oliva-950)`, crema `var(--hf-p-crema-400)`, papel `var(--hf-p-papel-0)`; `ContrasteDePaletaTest` no
  lo mide como texto a propósito (decorativo). Los
  `--hf-t-*` del panel no cambian en esta tarea (los repinta la 5); los semánticos del panel dejan de leerlos.
- Fuera de color no cambia nada (sombras, `--hf-ring`, `--hf-glow`, radios, movimiento, fuentes).
- Comentarios de medición en las hojas: se reescriben con las cifras de la tabla de este plan (las viejas
  `3,73:1`, `8,43:1`, `#cecfd0`… quedan falsas).
- **Peligro sin color**: `PeligroNoSoloColorTest` registra, para cada componente cuyo fuente lee `--hf-danger-*` o
  `--hf-field-border-error` (34 en `a8b973f`, contados con la misma expresión de la prueba; `otp-input` entró con
  #20 y comunica el error en texto con `aria-invalid`), cómo dice «peligro» sin color; donde el componente tiene una prop de tono o de error,
  lo comprueba en el render. Lo que no se puede probar estáticamente (que el gráfico o la barra de progreso en tono
  de peligro tengan su cifra legible al lado, que la franja de la fila tenga su texto) lo mide el banco de la
  tarea 6, que corre en GitHub (`bancos-navegador.yml`), y la reja `npm run a11y:vitrina`, que sigue sin job (ver
  «Fuera de alcance»); ninguno de los dos lo corre el constructor.
- Pruebas adaptadas: `FocoVisibleTest.php:180-185` mide el respaldo `#767676` contra `#ffffff`, `#eeeee5`,
  `#e5e8dc`, `#101110` y `#1f211e` (los extremos nuevos; el `#eff6fc` del panel sale). `HojaImprimibleTest.php:428`
  pasa a «el bloque `ui·oscuro` declara `--hf-surface` y va antes del papel» (por `bloquesDeTema()`, sin literal).
  `ImpresionGanaAlTemaTest.php:491-523` mide `colorDeTema('ui·papel', …)` y `filament·papel`: acento como texto
  sobre blanco ≥ 4,5 y `on-accent` sobre acento ≥ 4,5 (`#c6502c`: 4,58 / 4,58). `selector-tema.py:76`:
  `FONDO={"light":"rgb(238, 238, 229)","dark":"rgb(16, 17, 16)"}`. Los comentarios con cifras viejas
  (`ContrasteMensajeErrorTest.php:11-13`, `ImpresionGanaAlTemaTest.php:23`, `CalendarioFechaMinimaTest.php:452-454`)
  se actualizan o se marcan «medido con la paleta 0.2.1».
- `CHANGELOG.md` `### Cambiado`: «**Rompe la apariencia:** paleta de hefesto-studio.cl (casi negro `#101110`,
  coral `#ff744b`, crema `#eeeee5`); peligro en rosa (`#ff6fae` / `#9d174d`) para separarlo del coral por matiz;
  primitivos `--hf-p-*` en las dos hojas y semánticos como alias. Ningún token se renombró. Nuevos: `--hf-panel` en
  el panel y `--hf-wordmark` (marca gigante decorativa del pie) en las dos hojas.»

**Test (escribirlo primero) — `tests/Helpers/PaletaEsperada.php`:**

```php
<?php

/*
 * La paleta de la línea original, token por token y tema por tema
 * (kit-linea-original, tarea 3). Cada valor está medido en el plan contra las
 * cuatro superficies de su tema. Cambiar un valor acá es cambiar la marca: va en
 * el mismo commit que la hoja y con su medición.
 */

/** @return array{oscuro: array<string, string>, claro: array<string, string>, papel: array<string, string>} */
function paletaEsperada(): array
{
    return [
        'oscuro' => [
            'accent' => '#ff744b', 'accent-soft' => '#2a1710', 'accent-strong' => '#ff916f',
            'bg' => '#101110', 'border' => '#343630', 'border-2' => '#4a4c45',
            'danger-bg' => '#2e1220', 'danger-border' => '#d0568e', 'danger-fg' => '#ff6fae',
            'field-border' => '#73756d', 'field-border-error' => '#ff6fae', 'focus' => '#ff744b',
            'hint' => '#8f9189', 'info-bg' => '#101f33', 'info-border' => '#5b87c9', 'info-fg' => '#7fb2ff',
            'logo-plate' => '#d6d6cf', 'logo-plate-fg' => '#101110', 'muted' => '#a5a79e',
            'ok-bg' => '#10261a', 'ok-border' => '#3f9a66', 'ok-fg' => '#5bd08a',
            'on-accent' => '#101110', 'on-danger' => '#101110', 'overlay-border' => '#73756d',
            'panel' => '#191b19', 'scrim' => '#050605', 'surface' => '#141511', 'surface-2' => '#191b19',
            'surface-3' => '#1f211e', 'text' => '#f0f0e8',
            'warn-bg' => '#2a2008', 'warn-border' => '#b08427', 'warn-fg' => '#f2b441',
            'wordmark' => '#242820',
        ],
        'claro' => [
            'accent' => '#aa3717', 'accent-soft' => '#f3ddd2', 'accent-strong' => '#8f2d12',
            'bg' => '#eeeee5', 'border' => '#c3c8b7', 'border-2' => '#a8ad9b',
            'danger-bg' => '#f6dfe6', 'danger-border' => '#9d174d', 'danger-fg' => '#9d174d',
            'field-border' => '#7d8472', 'field-border-error' => '#9d174d', 'focus' => '#aa3717',
            'hint' => '#5f6656', 'info-bg' => '#dfe7f0', 'info-border' => '#1f5a9e', 'info-fg' => '#1f5a9e',
            'logo-plate' => '#ffffff', 'logo-plate-fg' => '#101110', 'muted' => '#59614f',
            'ok-bg' => '#dcebdc', 'ok-border' => '#1d6b45', 'ok-fg' => '#1d6b45',
            'on-accent' => '#ffffff', 'on-danger' => '#ffffff', 'overlay-border' => '#7d8472',
            'panel' => '#f4f2eb', 'scrim' => '#050605', 'surface' => '#f4f2eb', 'surface-2' => '#eae9df',
            'surface-3' => '#e5e8dc', 'text' => '#20271e',
            'warn-bg' => '#f3e6c4', 'warn-border' => '#7a5200', 'warn-fg' => '#7a5200',
            'wordmark' => '#e2e2d6',
        ],
        'papel' => [
            'accent' => '#c6502c', 'accent-soft' => '#ffffff', 'accent-strong' => '#8f2d12',
            'bg' => '#ffffff', 'border' => '#767676', 'border-2' => '#3a3f4b',
            'danger-bg' => '#ffffff', 'danger-border' => '#9d174d', 'danger-fg' => '#9d174d',
            'hint' => '#3a3f4b', 'info-bg' => '#ffffff', 'info-border' => '#1f5a9e', 'info-fg' => '#1f5a9e',
            'logo-plate' => '#ffffff', 'logo-plate-fg' => '#000000', 'muted' => '#3a3f4b',
            'ok-bg' => '#ffffff', 'ok-border' => '#1d6b45', 'ok-fg' => '#1d6b45',
            'on-accent' => '#000000', 'on-danger' => '#ffffff', 'overlay-border' => '#767676',
            'panel' => '#ffffff', 'surface' => '#ffffff', 'surface-2' => '#ffffff', 'surface-3' => '#ffffff',
            'text' => '#000000',
            'warn-bg' => '#ffffff', 'warn-border' => '#7a5200', 'warn-fg' => '#7a5200',
            'wordmark' => '#ffffff',
        ],
    ];
}

/** Matiz OKLCH (grados) de un #rrggbb: lo único que separa el peligro del coral. */
function matizOklch(string $hex): float
{
    [$r, $g, $b] = array_map(function (string $h): float {
        $c = hexdec($h) / 255;

        return $c <= 0.04045 ? $c / 12.92 : (($c + 0.055) / 1.055) ** 2.4;
    }, str_split(ltrim($hex, '#'), 2));

    $l = (0.4122214708 * $r + 0.5363325363 * $g + 0.0514459929 * $b) ** (1 / 3);
    $m = (0.2119034982 * $r + 0.6806995451 * $g + 0.1073969566 * $b) ** (1 / 3);
    $s = (0.0883024619 * $r + 0.2817188376 * $g + 0.6299787005 * $b) ** (1 / 3);

    $a = 1.9779984951 * $l - 2.4285922050 * $m + 0.4505937099 * $s;
    $bb = 0.0259040371 * $l + 0.7827717662 * $m - 0.8086757660 * $s;
    $h = rad2deg(atan2($bb, $a));

    return $h < 0 ? $h + 360 : $h;
}

function distanciaDeMatiz(float $a, float $b): float
{
    $d = abs($a - $b);

    return min($d, 360 - $d);
}
```

**Test (escribirlo primero) — `tests/TokensEsperadosTest.php`:**

```php
<?php

/*
 * La paleta resuelta es EXACTAMENTE la tabla esperada, en cada bloque de tema de
 * las dos hojas (kit-linea-original, tarea 3). Compara colores RESUELTOS por
 * bloque, no cadenas: un alias roto o un primitivo con otro valor falla acá.
 */

it('cada bloque de tema resuelve cada token a su valor esperado', function () {
    $esperada = paletaEsperada();

    foreach (bloquesDeTema() as $clave => $b) {
        foreach ($esperada[$b['tema']] as $token => $hex) {
            expect(colorDeTema($clave, $token))->toBe($hex, "«{$clave}»: --hf-{$token} no resuelve a {$hex}.");
        }
    }
});

it('ningún bloque declara un color que la tabla no conozca', function () {
    $esperada = paletaEsperada();

    foreach (tablaDeTema() as $hojaTema => $tokens) {
        [, $tema] = explode('·', $hojaTema);

        expect(array_keys($tokens))->toBe(
            array_keys($esperada[$tema]),
            "{$hojaTema}: la hoja y la tabla esperada no tienen los mismos tokens de color."
        );
    }
});

it('las dos hojas resuelven la misma paleta', function () {
    $t = tablaDeTema();

    foreach (['claro', 'oscuro', 'papel'] as $tema) {
        expect($t['filament·'.$tema])->toBe($t['ui·'.$tema], "El panel y hefesto-ui.css difieren en {$tema}.");
    }
});

it('la tabla esperada está en orden alfabético, como la que arma tablaDeTema()', function () {
    foreach (paletaEsperada() as $tema => $tokens) {
        $ordenada = $tokens;
        ksort($ordenada);

        expect(array_keys($tokens))->toBe(array_keys($ordenada), "La tabla de {$tema} no está ordenada.");
    }
});
```

**Test (escribirlo primero) — `tests/TokensEnCapasTest.php`:**

```php
<?php

/*
 * Tokens en capas (decisión 6 de la spec): primitivos --hf-p-* invariantes y
 * semánticos --hf-* que los aliasan por tema. Las variables de componente llevan
 * prefijo propio y nunca --hf- (DESIGN).
 */

/** nombre => lista de valores de cada primitivo declarado en una hoja. */
function primitivosDe(string $css): array
{
    $css = (string) preg_replace('#/\*.*?\*/#s', '', $css);
    preg_match_all('/(--hf-p-[a-z0-9-]+)\s*:\s*([^;}]+)/', $css, $m, PREG_SET_ORDER);

    $out = [];
    foreach ($m as [, $nombre, $valor]) {
        $out[$nombre][] = trim($valor);
    }

    return $out;
}

dataset('hojas del paquete', [
    'hefesto-ui.css' => [fn () => cssHefestoUi()],
    'hefesto-ui-filament.css' => [fn () => cssHefestoUiFilament()],
]);

it('cada primitivo se declara una sola vez por hoja, en :root, y es un #rrggbb', function (Closure $hoja) {
    $css = $hoja();
    $primitivos = primitivosDe($css);

    expect(count($primitivos))->toBe(55);

    foreach ($primitivos as $nombre => $valores) {
        expect($valores)->toHaveCount(1, "{$nombre} se declara más de una vez: un primitivo no cambia con el tema.");
        expect($valores[0])->toMatch('/^#[0-9a-f]{6}$/', "{$nombre} no es un #rrggbb en minúsculas.");
        expect($nombre)->toMatch('/^--hf-p-[a-z]+-\d{1,4}$/', "{$nombre} no sigue --hf-p-<familia>-<paso>.");
        expect(invariantesDeCss($css))->toHaveKey($nombre, "{$nombre} no está en un :root sin media.");
    }
})->with('hojas del paquete');

it('las dos hojas declaran los mismos primitivos con los mismos valores', function () {
    $ui = primitivosDe(cssHefestoUi());
    $filament = primitivosDe(cssHefestoUiFilament());

    ksort($ui);
    ksort($filament);

    expect($filament)->toBe($ui);
});

it('ningún semántico de tema queda con un hexadecimal suelto', function () {
    foreach (bloquesDeTema() as $clave => $b) {
        $sueltos = array_keys(array_filter(
            $b['declaraciones'],
            fn (string $valor, string $nombre): bool => ! preg_match('/^--hf-(p|t|brand)-/', $nombre)
                && (bool) preg_match('/^#[0-9a-fA-F]{3,8}$/', $valor),
            ARRAY_FILTER_USE_BOTH
        ));

        expect($sueltos)->toBe([], "«{$clave}»: estos semánticos siguen con hexadecimal directo.");
    }
});

it('todo primitivo que lee un bloque existe y ninguno queda sin uso', function (Closure $hoja) {
    $css = (string) preg_replace('#/\*.*?\*/#s', '', $hoja());
    $primitivos = array_keys(primitivosDe($css));

    preg_match_all('/var\(\s*(--hf-p-[a-z0-9-]+)/', $css, $m);

    foreach (array_unique($m[1]) as $leido) {
        expect(in_array($leido, $primitivos, true))->toBeTrue("Se lee {$leido}, que la hoja no declara.");
    }

    foreach ($primitivos as $primitivo) {
        expect(in_array($primitivo, $m[1], true))->toBeTrue("{$primitivo} no lo usa nadie.");
    }
})->with('hojas del paquete');
```

**Test (escribirlo primero) — `tests/ContrasteDePaletaTest.php`:**

```php
<?php

/*
 * Cada par que la interfaz pinta, medido sobre la paleta RESUELTA de cada bloque
 * (kit-linea-original, tarea 3). WCAG 2.2 AA: 4,5:1 texto, 3:1 límite de
 * control, borde de estado e indicador de foco. El peligro y el coral miden
 * ~1:1 entre sí: los separa el matiz, y eso también se mide.
 */

const SUPERFICIES_DE_PALETA = ['bg', 'surface', 'surface-2', 'surface-3', 'panel'];
const ESTADOS_DE_PALETA = ['ok', 'warn', 'danger', 'info'];

/** Exige $minimo entre dos tokens resueltos de un bloque. */
function exigirContraste(string $clave, string $delante, string $detras, float $minimo): void
{
    $a = colorDeTema($clave, $delante);
    $b = colorDeTema($clave, $detras);

    expect($a !== null && $b !== null)->toBeTrue("«{$clave}»: no se resuelven --hf-{$delante} / --hf-{$detras}.");

    $r = ratioContraste((string) $a, (string) $b);

    expect($r >= $minimo)->toBeTrue(sprintf('«%s»: --hf-%s (%s) sobre --hf-%s (%s) mide %.2f:1, bajo %.1f:1.', $clave, $delante, $a, $detras, $b, $r, $minimo));
}

it('en pantalla, texto 4,5:1 y límites 3:1 sobre las cinco superficies', function () {
    foreach (bloquesDeTema() as $clave => $b) {
        if ($b['tema'] === 'papel') {
            continue;
        }

        foreach (SUPERFICIES_DE_PALETA as $superficie) {
            foreach (['text', 'muted', 'hint', 'accent', 'accent-strong', 'ok-fg', 'warn-fg', 'danger-fg', 'info-fg'] as $texto) {
                exigirContraste($clave, $texto, $superficie, 4.5);
            }

            foreach (['field-border', 'overlay-border', 'focus', 'ok-border', 'warn-border', 'danger-border', 'info-border'] as $limite) {
                exigirContraste($clave, $limite, $superficie, 3.0);
            }
        }
    }
});

it('en pantalla, lo que va encima de un relleno y lo que va sobre un fondo de estado', function () {
    foreach (bloquesDeTema() as $clave => $b) {
        if ($b['tema'] === 'papel') {
            continue;
        }

        exigirContraste($clave, 'on-accent', 'accent', 4.5);
        exigirContraste($clave, 'on-accent', 'accent-strong', 4.5);
        exigirContraste($clave, 'on-danger', 'danger-fg', 4.5);
        exigirContraste($clave, 'text', 'accent-soft', 4.5);
        exigirContraste($clave, 'accent', 'accent-soft', 4.5);
        exigirContraste($clave, 'logo-plate-fg', 'logo-plate', 4.5);

        foreach (ESTADOS_DE_PALETA as $estado) {
            foreach ([$estado.'-fg', 'text', 'muted', 'hint'] as $texto) {
                exigirContraste($clave, $texto, $estado.'-bg', 4.5);
            }

            exigirContraste($clave, $estado.'-border', $estado.'-bg', 3.0);
        }
    }
});

it('en papel, todo texto 4,5:1 sobre la hoja y el acento sirve como texto y como relleno', function () {
    foreach (bloquesDeTema() as $clave => $b) {
        if ($b['tema'] !== 'papel') {
            continue;
        }

        foreach (['text', 'muted', 'hint', 'accent', 'accent-strong', 'ok-fg', 'warn-fg', 'danger-fg', 'info-fg'] as $texto) {
            exigirContraste($clave, $texto, 'bg', 4.5);
        }

        foreach (['border', 'overlay-border', 'ok-border', 'warn-border', 'danger-border', 'info-border'] as $limite) {
            exigirContraste($clave, $limite, 'bg', 3.0);
        }

        exigirContraste($clave, 'on-accent', 'accent', 4.5);
        exigirContraste($clave, 'on-danger', 'danger-fg', 4.5);
    }
});

it('el peligro se separa del coral por matiz, al menos 30 grados, en los dos temas', function () {
    foreach (bloquesDeTema() as $clave => $b) {
        if ($b['tema'] === 'papel') {
            continue;
        }

        $peligro = (string) colorDeTema($clave, 'danger-fg');
        $acento = (string) colorDeTema($clave, 'accent');
        $d = distanciaDeMatiz(matizOklch($peligro), matizOklch($acento));

        expect($d >= 30.0)->toBeTrue(sprintf('«%s»: peligro %s y acento %s están a %.1f° de matiz: se confunden.', $clave, $peligro, $acento, $d));
    }
});

it('el respaldo del foco se ve sobre los fondos extremos de la paleta', function () {
    foreach (['#ffffff', '#eeeee5', '#e5e8dc', '#101110', '#1f211e'] as $fondo) {
        expect(ratioContraste('#767676', $fondo) >= 3.0)->toBeTrue("El respaldo #767676 no llega a 3:1 sobre {$fondo}.");
    }
});
```

**Test (escribirlo primero) — `tests/PeligroNoSoloColorTest.php`:**

```php
<?php

use Illuminate\Support\Facades\Blade;

/*
 * El peligro y el acento miden ~1:1 entre sí (1,04 en oscuro, 1,23 en claro):
 * un error NUNCA puede depender del color (WCAG 1.4.1, DESIGN §10). Registro
 * cerrado: todo componente que pinta con un token de peligro dice cómo lo
 * comunica sin color. Un componente nuevo que use el token sin entrar acá falla.
 * Lo que no se puede ver en el fuente (la cifra junto a una barra o un gráfico
 * en tono de peligro, la franja de la fila con su texto) lo mide el banco de la
 * tarea 6 y `npm run a11y:vitrina`.
 */

const PORTADOR_DE_PELIGRO = [
    'agenda-horas' => 'texto', 'ajustes-cuenta' => 'texto', 'alert' => 'icono', 'badge' => 'texto',
    'button' => 'texto', 'chart-bar' => 'texto', 'chart-donut' => 'texto', 'checkbox' => 'texto',
    'checkbox-group' => 'texto', 'combobox' => 'texto', 'data-table' => 'forma', 'date-input' => 'texto',
    'diff-campos' => 'texto', 'dropdown-item' => 'texto', 'error-summary' => 'texto', 'file-dropzone' => 'texto',
    'input' => 'texto', 'kpi' => 'texto', 'otp-input' => 'texto', 'pantalla-bloqueo' => 'texto', 'progress' => 'texto',
    'radio-group' => 'texto', 'record-item' => 'texto', 'ring' => 'texto', 'rut-input' => 'texto',
    'select' => 'texto', 'sesion-guardia' => 'texto', 'sortable-table' => 'forma', 'stat' => 'texto',
    'stepper' => 'texto', 'switch' => 'texto', 'textarea' => 'texto', 'timeline' => 'texto',
    'toast-host' => 'icono',
];

/** El HTML visible: sin el <style> del @once (LECCIÓN 1) ni etiquetas. */
function textoVisibleDePeligro(string $html): string
{
    $html = (string) preg_replace('#<style\b[^>]*>.*?</style>#s', '', $html);

    return trim((string) preg_replace('/\s+/', ' ', strip_tags($html)));
}

it('el registro nombra exactamente a los componentes que pintan con un token de peligro', function () {
    $usan = [];

    foreach (glob(__DIR__.'/../resources/views/components/*.blade.php') ?: [] as $vista) {
        $fuente = (string) preg_replace(['/\{\{--.*?--\}\}/s', '#/\*.*?\*/#s'], '', (string) file_get_contents($vista));

        if (preg_match('/--hf-danger-|--hf-field-border-error/', $fuente)) {
            $usan[] = basename($vista, '.blade.php');
        }
    }

    sort($usan);
    $registro = array_keys(PORTADOR_DE_PELIGRO);
    sort($registro);

    expect($usan)->toBe($registro, 'El registro de peligro no coincide con los componentes que leen el token.');
    expect(array_unique(PORTADOR_DE_PELIGRO))->each->toBeIn(['texto', 'icono', 'forma']);
});

it('donde hay una prop de peligro, el render lleva palabra o icono además del color', function (string $blade, string $texto, bool $icono) {
    $html = Blade::render($blade);

    expect(textoVisibleDePeligro($html))->toContain($texto);

    if ($icono) {
        expect((string) preg_replace('#<style\b[^>]*>.*?</style>#s', '', $html))->toContain('<svg');
    }
})->with([
    'alert' => ['<x-hefesto::alert tone="danger" title="Error: no se guardó">Revise el RUT.</x-hefesto::alert>', 'Error: no se guardó', true],
    'badge' => ['<x-hefesto::badge tone="danger">Rechazado</x-hefesto::badge>', 'Rechazado', false],
    'button' => ['<x-hefesto::button variant="danger">Eliminar</x-hefesto::button>', 'Eliminar', false],
    'dropdown-item' => ['<x-hefesto::dropdown-item tone="danger">Eliminar registro</x-hefesto::dropdown-item>', 'Eliminar registro', false],
    'input' => ['<x-hefesto::input name="rut" label="RUT" error="El RUT no es válido" />', 'El RUT no es válido', false],
]);
```

**Verificación:**

- Rojo: `bash $S/verificar.sh kit-linea-original 3 --rojo 'vendor/bin/pest tests/TokensEsperadosTest.php tests/TokensEnCapasTest.php tests/ContrasteDePaletaTest.php'`
  → fallan las tres (paleta 0.2.1, sin primitivos, peligro y acento a <30° no aplica aún pero el texto `hint`
  claro del panel y otros pares viejos se listan). `PeligroNoSoloColorTest` puede salir verde desde el principio:
  es un candado, se dice en el commit.
- Verde: `bash $S/verificar.sh kit-linea-original 3 'test ! -e .venv-a11y && vendor/bin/pest tests/TokensEsperadosTest.php tests/TokensEnCapasTest.php tests/ContrasteDePaletaTest.php tests/PeligroNoSoloColorTest.php tests/FocoVisibleTest.php tests/HojaImprimibleTest.php tests/ImpresionGanaAlTemaTest.php tests/ContrasteMensajeErrorTest.php tests/CalendarioFechaMinimaTest.php'`
  → 0 fallos (las cuatro nuevas y las cinco adaptadas). La suite completa la corre el CI del PR.

**Criterios de aceptación:** las cuatro pruebas nuevas en verde y ninguna aserción debilitada (los umbrales 4,5 y 3
no se bajan en ninguna prueba existente; la suite completa la confirma el CI del PR); `git diff` del panel no toca reglas de cromo.

## Tarea 4 — Tipografía del sistema, tokens de la línea y marca coral

**Archivos:** `resources/css/hefesto-ui.css`, `resources/css/hefesto-ui-filament.css` (solo `:root{`, `.dark {` y
papel), `resources/css/hefesto-ui-tailwind.css`, `resources/views/components/brand-logo.blade.php`,
`src/Filament/HefestoPanel.php`, `tests/Helpers/PaletaEsperada.php` (agrega `label-color` y `heading-muted` a los
tres temas), `tests/TipografiaYMarcaTest.php` (nuevo), `tests/HefestoPanelTest.php:66` (título),
`tests/GeneraVitrinaTest.php:765` (comentario), `DESIGN.md`, `README.md`, `CHANGELOG.md`.

**Contrato:**

- `--hf-font-sans` y `--hf-font-mono` (decisión 6) **una vez** en el `:root` invariante de `hefesto-ui.css`; se
  quitan de los bloques de tema. En el panel: `--hf-font-sans: inherit` se queda y `--hf-font-mono` pasa a la pila
  nueva. `--hf-topbar-h: 56px` una vez en el `:root` invariante; sale de los bloques de tema (el panel ya tiene
  una sola declaración en `:root{` y la del `.dark {` se quita).
- Tokens nuevos, en las dos hojas:
  - invariantes en `:root`: `--hf-label-font: var(--hf-font-mono)`, `--hf-label-size: 12px`,
    `--hf-label-tracking: 0.08em`, `--hf-label-case: uppercase`, `--hf-fs-display: clamp(2rem, 1.25rem + 3.2vw,
    3.5rem)` (32 → 56 px), `--hf-fs-page-title: clamp(1.5rem, 1.2rem + 1.2vw, 2rem)` (24 → 32 px),
    `--hf-lh-display: 1.05`, `--hf-tracking-display: -0.02em`, `--hf-brand-on-dark`.
  - por tema y papel (decisión 7): `--hf-label-color: var(--hf-hint)` y `--hf-heading-muted: var(--hf-muted)`.
- Marca (decisión 5), en las dos hojas, como alias de primitivos: primary `coral-400`, dark `gris-950`, accent
  `coral-300`, ember `coral-700`, gold `ambar-300`, on-dark `gris-50`. En el panel, `--hf-brand-dark` deja de leer
  `--hf-t-acero-d` y lee el primitivo.
- `brand-logo.blade.php:43`: respaldos `var(--hf-brand-dark, #101110)` y `var(--hf-brand-accent, #ff916f)`; el
  glifo `fill="var(--hf-brand-on-dark, #f0f0e8)"` en vez de `#ffffff`. Nada más del componente.
- `HefestoPanel.php`: `PRIMARIO = '#ff744b'`; respaldos de `FRANJA` `#aa3717`, `#ff744b`, `#f2b441`; el PHPDoc
  dice «coral de la marca». Filament elige el tono legible de la paleta generada (`Color::findShade()`); la prueba
  comprueba que existe un tono con 4,5:1 contra blanco y contra `#101110`. Si `findShade` no existe en el
  `vendor/` instalado, `bloqueo.md`.
- `hefesto-ui-tailwind.css:30`: `--color-hf-border-strong: var(--hf-border-2)`.
- `DESIGN.md` (punto f del pedido):
  - §1: «los seis `--hf-brand-*`»; el ejemplo `#0f766e` de `:16` pasa a «un color escrito dentro de un componente».
  - §2: «Son N.» con N = el conteo real que calcula la prueba (65 esperado: 53 de hoy + `wordmark` + `brand-on-dark` + 5
    `label-*` + `heading-muted` + 4 de escala); tabla al día con todos, incluidos `--hf-field-border`,
    `--hf-field-border-error`, `--hf-overlay-border`, `--hf-scrim`; marca con hex y contraste (decisión 5).
  - Sección nueva «Las tres capas»: primitivos `--hf-p-<familia>-<paso>` (invariantes, una vez por hoja, iguales en
    las dos), semánticos `--hf-*` (alias por tema; un alias de un token de tema se declara en cada bloque, decisión
    7), y variables de componente con **prefijo propio del componente** (`--mdt-*`, `--mst-*`, `--sb-w`, `--mpop-*`;
    nunca `--hf-`).
  - En «Las tres capas», la regla del acento: **no existen `--hf-accent-fg` ni `--hf-accent-display`**;
    `--hf-accent` sirve para texto, controles y la palabra destacada del titular en los dos temas (crema `#aa3717`
    ≥ 5,17:1 sobre las cuatro superficies, oscuro `#ff744b` ≥ 6,07:1); un segundo acento de texto se descarta
    porque diverge (decisión 9).
  - `--hf-wordmark` en la tabla con la nota «decorativo: WCAG 1.4.3 no aplica al texto puramente decorativo; el
    elemento lleva `aria-hidden="true"` y la marca se nombra en otro lugar accesible» (decisión 8).
  - Sección nueva «La línea»: etiqueta de sección (mono, mayúsculas, `--hf-label-*`), titular de dos líneas
    (segunda en `--hf-heading-muted`), escala de sitio (`--hf-fs-display`, `--hf-fs-page-title`; el kit llegaba a
    24 px), y la regla del peligro (decisión 4).
  - §5: cifras del respaldo `#767676` contra los fondos nuevos.
- `README.md:95-97,112,134-135`: marca coral/casi negro/crema, pila del sistema, sin teal ni ámbar.
- `CHANGELOG.md` `### Cambiado` (rompe la apariencia: tipografía de sistema, barra de 56 px en oscuro, marca
  coral) y `### Agregado` (tokens nuevos).

**Test (escribirlo primero) — `tests/TipografiaYMarcaTest.php`:**

```php
<?php

use Filament\Support\Colors\Color;
use Hefesto\Ui\Filament\HefestoPanel;

/*
 * Tipografía, tokens de la línea y marca de hefesto-studio.cl
 * (kit-linea-original, tarea 4).
 */

const PILA_SANS = 'ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif';
const PILA_MONO = 'ui-monospace, SFMono-Regular, Menlo, Consolas, "Liberation Mono", "Courier New", monospace';

/** Todos los archivos de texto de una carpeta del paquete. */
function archivosDeLaLinea(string $carpeta): array
{
    $base = __DIR__.'/../'.$carpeta;
    $iterador = new RecursiveIteratorIterator(new RecursiveDirectoryIterator($base, FilesystemIterator::SKIP_DOTS));
    $out = [];

    foreach ($iterador as $archivo) {
        if ($archivo->isFile() && preg_match('/\.(css|php|js|ts|tsx|md)$/', $archivo->getFilename())) {
            $out[] = $archivo->getPathname();
        }
    }

    return $out;
}

/** Valor crudo de una declaración en el :root invariante de una hoja. */
function invarianteCrudo(string $css, string $nombre): ?string
{
    foreach (reglasDeHoja($css) as $r) {
        if ($r['media'] === null && $r['selector'] === ':root') {
            $d = declaracionesDe($r['cuerpo']);

            if (array_key_exists($nombre, $d)) {
                return $d[$nombre];
            }
        }
    }

    return null;
}

it('el paquete no nombra ni carga fuentes web', function () {
    $culpables = [];

    foreach ([...archivosDeLaLinea('resources'), ...archivosDeLaLinea('src')] as $archivo) {
        $texto = (string) file_get_contents($archivo);

        if (preg_match('/DM Sans|DM Mono|IBM Plex|@font-face|fonts\.googleapis|fonts\.bunny|@import\s+url\(/i', $texto)) {
            $culpables[] = str_replace(__DIR__.'/../', '', $archivo);
        }
    }

    foreach (['DESIGN.md', 'README.md'] as $doc) {
        if (preg_match('/DM Sans|DM Mono|IBM Plex/', (string) file_get_contents(__DIR__.'/../'.$doc))) {
            $culpables[] = $doc;
        }
    }

    expect($culpables)->toBe([], 'Nombran o cargan fuentes web: '.implode(', ', $culpables));
});

it('la tipografía y la barra superior son invariantes: una vez, en :root', function () {
    $ui = cssHefestoUi();

    expect(invarianteCrudo($ui, '--hf-font-sans'))->toBe(PILA_SANS);
    expect(invarianteCrudo($ui, '--hf-font-mono'))->toBe(PILA_MONO);
    expect(invarianteCrudo($ui, '--hf-topbar-h'))->toBe('56px');
    expect(invarianteCrudo(cssHefestoUiFilament(), '--hf-font-sans'))->toBe('inherit');
    expect(invarianteCrudo(cssHefestoUiFilament(), '--hf-font-mono'))->toBe(PILA_MONO);

    foreach (bloquesDeTema() as $clave => $b) {
        foreach (['--hf-font-sans', '--hf-font-mono', '--hf-topbar-h'] as $nombre) {
            expect($b['declaraciones'])->not->toHaveKey($nombre, "«{$clave}» redeclara {$nombre}: es invariante.");
        }
    }
});

it('los tokens de la línea existen en las dos hojas', function (string $hoja) {
    $css = $hoja === 'ui' ? cssHefestoUi() : cssHefestoUiFilament();

    expect(invarianteCrudo($css, '--hf-label-font'))->toBe('var(--hf-font-mono)');
    expect(invarianteCrudo($css, '--hf-label-size'))->toBe('12px');
    expect(invarianteCrudo($css, '--hf-label-tracking'))->toBe('0.08em');
    expect(invarianteCrudo($css, '--hf-label-case'))->toBe('uppercase');
    expect(invarianteCrudo($css, '--hf-fs-display'))->toBe('clamp(2rem, 1.25rem + 3.2vw, 3.5rem)');
    expect(invarianteCrudo($css, '--hf-fs-page-title'))->toBe('clamp(1.5rem, 1.2rem + 1.2vw, 2rem)');
    expect(invarianteCrudo($css, '--hf-lh-display'))->toBe('1.05');
    expect(invarianteCrudo($css, '--hf-tracking-display'))->toBe('-0.02em');
})->with(['ui', 'filament']);

it('la etiqueta usa el hint y la segunda línea el atenuado de SU bloque, no los de la raíz', function () {
    foreach (bloquesDeTema() as $clave => $b) {
        expect($b['declaraciones']['--hf-label-color'] ?? null)->toBe('var(--hf-hint)', "«{$clave}» no declara --hf-label-color en el bloque.");
        expect($b['declaraciones']['--hf-heading-muted'] ?? null)->toBe('var(--hf-muted)', "«{$clave}» no declara --hf-heading-muted en el bloque.");
        expect(colorDeTema($clave, 'label-color'))->toBe(colorDeTema($clave, 'hint'));
        expect(colorDeTema($clave, 'heading-muted'))->toBe(colorDeTema($clave, 'muted'));
    }
});

it('la marca es coral y casi negro en las dos hojas, y lo que va encima se lee', function (string $hoja) {
    $css = $hoja === 'ui' ? cssHefestoUi() : cssHefestoUiFilament();
    $inv = invariantesDeCss($css);
    $color = fn (string $t): ?string => colorEnDeclaraciones($inv['--hf-brand-'.$t] ?? null, $inv, $inv);

    expect([
        'primary' => $color('primary'), 'dark' => $color('dark'), 'accent' => $color('accent'),
        'ember' => $color('ember'), 'gold' => $color('gold'), 'on-dark' => $color('on-dark'),
    ])->toBe([
        'primary' => '#ff744b', 'dark' => '#101110', 'accent' => '#ff916f',
        'ember' => '#aa3717', 'gold' => '#f2b441', 'on-dark' => '#f0f0e8',
    ]);

    expect(ratioContraste('#f0f0e8', '#101110'))->toBeGreaterThanOrEqual(7.0);
    expect(ratioContraste((string) colorResuelto('color-mix(in srgb, #f0f0e8 70%, #101110)', ''), '#101110'))->toBeGreaterThanOrEqual(4.5);
    expect(ratioContraste('#ff916f', '#101110'))->toBeGreaterThanOrEqual(4.5);
})->with(['ui', 'filament']);

it('el logo neutro y la franja del panel caen a la marca nueva sin la hoja publicada', function () {
    $logo = (string) file_get_contents(__DIR__.'/../resources/views/components/brand-logo.blade.php');

    expect($logo)->toContain('var(--hf-brand-dark, #101110)')
        ->toContain('var(--hf-brand-accent, #ff916f)')
        ->toContain('fill="var(--hf-brand-on-dark, #f0f0e8)"')
        ->not->toContain('#223b59')
        ->not->toContain('#feaf84');

    $panel = (string) file_get_contents(__DIR__.'/../src/Filament/HefestoPanel.php');

    expect($panel)->toContain('var(--hf-brand-ember,#aa3717)')
        ->toContain('var(--hf-brand-primary,#ff744b)')
        ->toContain('var(--hf-brand-gold,#f2b441)');
    expect(HefestoPanel::PRIMARIO)->toBe('#ff744b');
});

it('Filament encuentra un tono legible en la paleta coral, sobre claro y sobre oscuro', function () {
    $paleta = Color::hex(HefestoPanel::PRIMARIO);

    expect(Color::findShade($paleta, '#ffffff'))->not->toBeNull('Ningún tono de la paleta coral llega a 4,5:1 sobre blanco.');
    expect(Color::findShade($paleta, '#101110', shouldStartFromDarkest: false))->not->toBeNull('Ningún tono llega a 4,5:1 sobre #101110.');
});

it('DESIGN.md dice el número real de tokens y los nombra a todos', function () {
    $design = (string) file_get_contents(__DIR__.'/../DESIGN.md');
    $css = (string) preg_replace('#/\*.*?\*/#s', '', cssHefestoUi());

    preg_match_all('/(--hf-(?!p-)[a-z0-9-]+)\s*:/', $css, $m);
    $tokens = array_values(array_unique($m[1]));

    expect(preg_match('/Son (\d+)\./', $design, $n))->toBe(1);
    expect((int) $n[1])->toBe(count($tokens), 'DESIGN.md §2 no dice el número real de tokens.');

    foreach ($tokens as $token) {
        expect($design)->toContain('`'.$token.'`');
    }

    expect($design)->toContain('Las tres capas')->toContain('--hf-p-');
});

it('no existen tokens de acento paralelos: --hf-accent cubre texto, controles y titular', function () {
    foreach (['ui' => cssHefestoUi(), 'filament' => cssHefestoUiFilament()] as $hoja => $css) {
        expect((bool) preg_match('/--hf-accent-(fg|display)\s*:/', $css))
            ->toBeFalse("{$hoja}: declara --hf-accent-fg o --hf-accent-display; usar --hf-accent (decisión 9).");
    }

    foreach (bloquesDeTema() as $clave => $b) {
        if ($b['tema'] === 'papel') {
            continue;
        }

        foreach (['bg', 'surface', 'surface-2', 'surface-3'] as $superficie) {
            expect(ratioContraste((string) colorDeTema($clave, 'accent'), (string) colorDeTema($clave, $superficie)))
                ->toBeGreaterThanOrEqual(4.5, "«{$clave}»: --hf-accent no sirve como texto normal sobre --hf-{$superficie}.");
        }
    }
});

it('--hf-wordmark existe en cada bloque y todo componente que lo pinte lo oculta a la tecnología asistiva', function () {
    foreach (bloquesDeTema() as $clave => $b) {
        expect($b['declaraciones'])->toHaveKey('--hf-wordmark', "«{$clave}» no declara --hf-wordmark.");
    }

    // Decorativo (WCAG 1.4.3 no aplica) SOLO si no comunica: el elemento que lo lee lleva aria-hidden="true".
    // Hoy ningún componente lo usa; la prueba queda armada para el primero que lo haga.
    $infractores = [];

    foreach (glob(__DIR__.'/../resources/views/components/*.blade.php') ?: [] as $vista) {
        $fuente = (string) preg_replace('/\{\{--.*?--\}\}/s', '', (string) file_get_contents($vista));

        if (! str_contains($fuente, '--hf-wordmark')) {
            continue;
        }

        preg_match_all('/<[a-z][^>]*--hf-wordmark[^>]*>/is', $fuente, $etiquetas);
        $clases = [];
        preg_match_all('/\.([a-z][a-z0-9_-]*)[^{}]*\{[^}]*--hf-wordmark/i', $fuente, $clases);

        foreach ($etiquetas[0] as $etiqueta) {
            if (! str_contains($etiqueta, 'aria-hidden="true"')) {
                $infractores[] = basename($vista).': '.$etiqueta;
            }
        }

        foreach ($clases[1] as $clase) {
            if (! preg_match('/<[a-z][^>]*class="[^"]*\b'.preg_quote($clase, '/').'\b[^"]*"[^>]*aria-hidden="true"|<[a-z][^>]*aria-hidden="true"[^>]*class="[^"]*\b'.preg_quote($clase, '/').'\b/is', $fuente)) {
                $infractores[] = basename($vista).': .'.$clase.' sin aria-hidden="true"';
            }
        }

        if ($etiquetas[0] === [] && $clases[1] === []) {
            $infractores[] = basename($vista).': lee --hf-wordmark de una forma que la prueba no sabe seguir';
        }
    }

    expect($infractores)->toBe([], 'La marca gigante decorativa tiene que llevar aria-hidden="true": '.implode(' | ', $infractores));
});

it('la hoja de Tailwind no lee tokens que no existen', function () {
    $tailwind = (string) file_get_contents(__DIR__.'/../resources/css/hefesto-ui-tailwind.css');

    preg_match_all('/var\(\s*(--hf-[a-z0-9-]+)/', $tailwind, $m);

    foreach (array_unique($m[1]) as $token) {
        expect((bool) preg_match('/'.preg_quote($token, '/').'\s*:/', cssHefestoUi()))->toBeTrue("hefesto-ui-tailwind.css lee {$token}, que no está declarado.");
    }
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh kit-linea-original 4 --rojo 'vendor/bin/pest tests/TipografiaYMarcaTest.php'`.
- Verde: `bash $S/verificar.sh kit-linea-original 4 'vendor/bin/pest tests/TipografiaYMarcaTest.php tests/TokensEsperadosTest.php tests/HefestoPanelTest.php'`
  → 0 fallos (`GeneraVitrinaTest` solo cambia un comentario: lo corre el CI).

**Criterios de aceptación:** pruebas en verde; `TokensEsperadosTest` verde con las dos filas nuevas en la tabla;
`HefestoPanelTest` verde sin cambiar más que el título del caso.

## Tarea 5 — «Forja» con la línea: la misma paleta, cromo sin literales y sin animaciones de vitrina

**Archivos:** `resources/css/hefesto-ui-filament.css` (cabecera, `--hf-t-*` y cromo), `tests/TemaForjaTest.php`
(nuevo), `tests/TemaFilamentTest.php:196-210`, `tests/FocoDelPanelFilamentTest.php` (de #18), `DESIGN.md` §4,
`CHANGELOG.md`.

**Contrato:**

- Cabecera `:1-6`: «Tema Filament de Hefesto — «Forja»» (la cadena `Tema Filament de Hefesto` se conserva por
  `GeneraVitrinaTest.php:933`), barra lateral casi negra con acento coral.
- Los 18 `--hf-t-*` **conservan el nombre** (DESIGN: no se renombra) y pasan a alias de primitivos: `brasa`
  coral-400 · `brasa-br` coral-300 · `acero` coral-400 · `acero-d` coral-800 · `tinta-d` gris-950 · `oro` y
  `oro-br` ambar-300 · `cobre` coral-600 · `cielo` azul-300 · `carmin` rosa-700 · `verde` verde-300 · `ember`
  coral-700 · `papel` crema-200 · `papel-2` crema-300 · `borde` oliva-300 · `tinta` oliva-900 · `sb-txt` gris-50 ·
  `sb-mut` gris-400. Se **agregan** `--hf-t-sb-1` gris-920, `--hf-t-sb-2` gris-940, `--hf-t-sb-3` gris-950,
  `--hf-t-sb-label` gris-500, `--hf-t-sb-foco` coral-400, `--hf-t-sb-activo` coral-950. Con esto la franja de
  `.fi-topbar::before` (`--hf-t-ember`/`--hf-t-acero`/`--hf-t-oro`, que `FranjaDeMarcaTest.php:56` exige por
  nombre) queda coral profundo / coral / ámbar, igual que `brand-stripe`.
- Cromo (`:203-294`, `:347-363`, `:397-399`, `:516-555` y lo que #18 agregó en `:296-345`): ningún hexadecimal fuera de `:root{` y del papel,
  salvo `#000` del fondo del `<video>`; ningún tono acero/brasa viejo, tampoco en `rgba()` (sombras a
  `rgba(16,17,16,…)` o `rgba(0,0,0,…)`, brillos a `rgba(255,116,75,…)`). Concretamente: degradado de la barra
  `var(--hf-t-sb-1) → var(--hf-t-sb-2) → var(--hf-t-sb-3)`; cabecera y bordes de la barra con `--hf-t-sb-*`;
  rótulo de grupo mono en mayúsculas con `--hf-t-sb-label` y `--hf-label-*` (sin el tick brillante); textos de
  ítem, hover y pie con `--hf-t-sb-txt`/`--hf-t-sb-mut` (los `#fff` salen); ítem activo con fondo
  `var(--hf-t-sb-activo)`, borde interior `var(--hf-t-brasa)` y franja izquierda `var(--hf-t-brasa)`; badge
  `var(--hf-t-oro)` con texto `var(--hf-t-tinta-d)`; barra superior `var(--hf-surface)` y borde `var(--hf-border)`;
  `.fi-body`/`.fi-main`/`.fi-simple-layout` `var(--hf-bg)`; tarjetas `var(--hf-surface)`; títulos de página, de
  KPI y de sección `var(--hf-text)`; encabezado de tabla `var(--hf-muted)` con `--hf-label-*`; pestaña activa
  `var(--hf-accent-strong)` en los dos modos; foco de campo `var(--hf-focus)`; FilePond claro con
  `--hf-surface-2`, `--hf-border`, `--hf-text`, `--hf-muted` (el botón de acción `var(--hf-brand-on-dark)`).
  Toda regla clara que siga con un literal mantiene su contraparte `.dark` (`TemaFilamentTest.php:34`, DESIGN §4).
- **Sin animaciones de vitrina:** fuera `@keyframes hf-fall`, la entrada escalonada y su guardia de movimiento
  reducido (`:381-391`); fuera los `filter: drop-shadow(…)` del escudo (`:214`, `:253`) y el `box-shadow` brillante
  del tick y de la franja activa. Se quedan las transiciones de color de 160 ms de los ítems (no son vitrina y ya
  respetan `prefers-reduced-motion` vía `--hf-dur` donde aplica).
- **Foco de la barra lateral (#18) re-medido:** las tres reglas `.fi-sidebar … :focus-visible` pasan de
  `var(--hf-t-cielo)` a `var(--hf-t-sb-foco)` (coral, 6,48:1 contra el tono más claro del degradado; el cielo nuevo
  `#7fb2ff` también llegaría, 8,01, pero rompe la línea). Los siete contornos con `var(--hf-focus)` no cambian: en
  el panel claro el foco es `#aa3717` (5,17 mín. sobre crema) y en oscuro `#ff744b` (6,07). En
  `tests/FocoDelPanelFilamentTest.php` el segundo `it` (`:56-70`; la expresión de `:59` y el mensaje de `:63`) exige
  `var(--hf-t-sb-foco)` y su mensaje dice coral; nada más de esa prueba cambia. Los comentarios del bloque de #18
  (`hefesto-ui-filament.css:296-317` y `:328-339`) dejan de decir acero/cielo y sus cifras (7,52; 9,16; 1,15;
  6,03) pasan a las de este plan; las reglas `:318-327` no cambian.
- `TemaFilamentTest.php:196-210` pasa a «el tema del panel no anima la entrada»: ninguna `@keyframes` y ninguna
  propiedad `animation` en la hoja.
- `DESIGN.md` §4: «para superficies oscuras, `--hf-t-sb-txt`, `--hf-t-sb-mut` y `--hf-t-brasa-br` (coral claro)».
- `CHANGELOG.md` `### Cambiado`: «**Rompe la apariencia:** el tema de panel «Forja» pasa a la línea (crema, casi
  negro, coral) y pierde la entrada escalonada. El foco de la barra lateral pasa de `--hf-t-cielo` a
  `--hf-t-sb-foco` (coral, 6,48:1 contra el tono más claro del degradado).»

**Test (escribirlo primero) — `tests/TemaForjaTest.php`:**

```php
<?php

/*
 * Tema «Forja» con la línea de hefesto-studio.cl (kit-linea-original, tarea 5):
 * barra lateral casi negra en los dos modos, acento coral, sin literales de la
 * paleta acero y sin animaciones de vitrina.
 */

const TONOS_ACERO_DE_FORJA = [
    '#293d59', '#1b2c3e', '#151f2f', '#182638', '#23374f', '#19293c', '#eff6fc', '#3a2a05', '#f8fafc',
    '#e2e8f0', '#0f172a', '#64748b', '#334155', '#44566c', '#22364e', '#172231', '#feaf84', '#fdcab1',
    '#91c5f3', '#161e2a', '#0c131a', 'rgba(34,54,78', 'rgba(254,175,132', 'rgba(234,176,44',
];

const T_DE_FORJA = [
    'brasa' => 'coral-400', 'brasa-br' => 'coral-300', 'acero' => 'coral-400', 'acero-d' => 'coral-800',
    'tinta-d' => 'gris-950', 'oro' => 'ambar-300', 'oro-br' => 'ambar-300', 'cobre' => 'coral-600',
    'cielo' => 'azul-300', 'carmin' => 'rosa-700', 'verde' => 'verde-300', 'ember' => 'coral-700',
    'papel' => 'crema-200', 'papel-2' => 'crema-300', 'borde' => 'oliva-300', 'tinta' => 'oliva-900',
    'sb-txt' => 'gris-50', 'sb-mut' => 'gris-400', 'sb-1' => 'gris-920', 'sb-2' => 'gris-940',
    'sb-3' => 'gris-950', 'sb-label' => 'gris-500', 'sb-foco' => 'coral-400', 'sb-activo' => 'coral-950',
];

function forjaSinComentarios(): string
{
    return (string) preg_replace('#/\*.*?\*/#s', '', cssHefestoUiFilament());
}

/** Color resuelto de un --hf-t-* o --hf-p-* del panel. */
function colorDeForja(string $nombre): ?string
{
    $inv = invariantesDe('filament');

    return colorEnDeclaraciones('var('.$nombre.')', $inv, $inv);
}

it('no sobrevive ningún tono de la paleta acero, tampoco en rgba()', function () {
    $css = strtolower(str_replace(' ', '', forjaSinComentarios()));

    foreach (TONOS_ACERO_DE_FORJA as $tono) {
        expect(str_contains($css, $tono))->toBeFalse("Sobrevive {$tono} en el tema del panel.");
    }
});

it('los --hf-t-* conservan su nombre y son alias de primitivos', function () {
    $inv = invariantesDe('filament');

    foreach (T_DE_FORJA as $t => $primitivo) {
        expect($inv['--hf-t-'.$t] ?? null)->toBe('var(--hf-p-'.$primitivo.')', "--hf-t-{$t} no es var(--hf-p-{$primitivo}).");
    }

    preg_match_all('/(--hf-t-[a-z0-9-]+)\s*:/', forjaSinComentarios(), $m);
    $declaradosEnRaiz = array_filter(array_count_values($m[1]), fn (int $n): bool => $n > 0);

    foreach (array_keys(T_DE_FORJA) as $t) {
        expect($declaradosEnRaiz)->toHaveKey('--hf-t-'.$t);
    }
});

it('fuera de :root y del papel, el cromo no escribe hexadecimales', function () {
    $permitidos = ['.filepond--root.has-video-preview video' => ['#000']];
    $infractores = [];

    foreach (reglasDeHoja(cssHefestoUiFilament()) as $r) {
        if ($r['media'] === 'print' || $r['selector'] === ':root') {
            continue;
        }

        preg_match_all('/#[0-9a-fA-F]{3,8}\b/', $r['cuerpo'], $m);
        $sobra = array_values(array_diff(array_map('strtolower', $m[0]), $permitidos[$r['selector']] ?? []));

        if ($sobra !== []) {
            $infractores[] = $r['selector'].' → '.implode(' ', $sobra);
        }
    }

    expect($infractores)->toBe([], 'El cromo del panel escribe colores literales: '.implode(' | ', $infractores));
});

it('el tema del panel no anima la entrada', function () {
    $css = forjaSinComentarios();

    expect((bool) preg_match('/@keyframes\b/', $css))->toBeFalse('El tema todavía declara un @keyframes.');
    expect((bool) preg_match('/(^|[;{\s])animation(-[a-z]+)?\s*:/', $css))->toBeFalse('El tema todavía anima algo.');
    expect(str_contains($css, 'drop-shadow('))->toBeFalse('El escudo todavía lleva resplandor.');
});

it('la barra lateral se lee y su foco se ve contra cada tono del degradado', function () {
    $css = forjaSinComentarios();

    expect(preg_match('/\.fi-sidebar,\s*\.fi-sidebar-nav\s*\{([^}]*)\}/', $css, $regla))->toBe(1);
    preg_match_all('/var\((--hf-t-sb-[123])\)/', $regla[1], $m);

    expect($m[1])->toBe(['--hf-t-sb-1', '--hf-t-sb-2', '--hf-t-sb-3'], 'El degradado de la barra no lee los tres tonos.');

    foreach ($m[1] as $tono) {
        $fondo = (string) colorDeForja($tono);

        foreach (['--hf-t-sb-txt' => 4.5, '--hf-t-sb-mut' => 4.5, '--hf-t-sb-label' => 4.5, '--hf-t-sb-foco' => 3.0] as $delante => $minimo) {
            $r = ratioContraste((string) colorDeForja($delante), $fondo);
            expect($r >= $minimo)->toBeTrue(sprintf('%s sobre %s (%s) mide %.2f:1, bajo %.1f:1.', $delante, $tono, $fondo, $r, $minimo));
        }
    }

    $activo = (string) colorDeForja('--hf-t-sb-activo');
    expect(ratioContraste((string) colorDeForja('--hf-t-sb-txt'), $activo))->toBeGreaterThanOrEqual(4.5);
    expect(ratioContraste((string) colorDeForja('--hf-t-sb-foco'), $activo))->toBeGreaterThanOrEqual(3.0);
    expect(ratioContraste((string) colorDeForja('--hf-t-tinta-d'), (string) colorDeForja('--hf-t-oro')))->toBeGreaterThanOrEqual(4.5);
});

it('el foco de la barra lateral usa el coral de la barra', function (string $selector) {
    $css = forjaSinComentarios();

    expect((bool) preg_match('/'.preg_quote($selector, '/').'[^{]*\{[^}]*outline\s*:\s*3px\s+solid\s+var\(--hf-t-sb-foco\)\s*!important/', $css))
        ->toBeTrue("`{$selector}` no dibuja el foco con --hf-t-sb-foco.");
})->with([
    '.fi-sidebar .fi-sidebar-item-btn:focus-visible',
    '.fi-sidebar .fi-sidebar-group-btn:focus-visible',
    '.fi-sidebar .fi-icon-btn:focus-visible',
]);

it('las anclas de las otras pruebas del panel siguen en su lugar', function () {
    $css = cssHefestoUiFilament();

    expect($css)->toContain('Tema Filament de Hefesto')->toContain(':root{')->toContain("\n.dark {");
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh kit-linea-original 5 --rojo 'vendor/bin/pest tests/TemaForjaTest.php'`.
- Verde: `bash $S/verificar.sh kit-linea-original 5 'vendor/bin/pest tests/TemaForjaTest.php tests/TemaFilamentTest.php tests/FocoDelPanelFilamentTest.php'`
  → 0 fallos. `FranjaDeMarcaTest`, `MovimientoReducidoEnPanelTest` e `ImpresionGanaAlTemaTest` (regresión) los
  corre el CI con la suite completa.

**Criterios de aceptación:** pruebas en verde; `git diff` de la hoja del panel no toca `:root{` salvo los `--hf-t-*`
ni el papel; la prueba de #18 cambia en una sola expresión regular y su mensaje.

## Tarea 6 — Medido en el navegador: dos hojas × temas, oscuro con cualquier preferencia, 1440 y 390 px

**Archivos:** `tests/LineaOriginalNavegadorTest.php` (nuevo), `tests/navegador/linea-original.py` (nuevo),
`.github/workflows/bancos-navegador.yml` (**solo** una línea en `paths:`, junto a las del grupo `bancos` de
`:24-48`, en orden alfabético: `      - 'tests/LineaOriginalNavegadorTest.php'`), `README.md` (una línea en la sección
de accesibilidad, `:376-381`), `CHANGELOG.md`.

Patrón para el lanzamiento y los motores (cumplen los candados de #22): `tests/navegador/selector-tema.py:66,70,580`
(`from lanzamiento import motores_activos, opciones_de_lanzamiento`, `NAVEGADORES = motores_activos(("chromium",
"firefox"))`, `.launch(**opciones_de_lanzamiento(nav))`) y `tests/SelectorDeTemaTest.php:5,563` (grupo `bancos` y
conteo con `motoresDeBancos()`); para el armado del panel con el CSS real de Filament y la medición del foco,
`tests/navegador/foco-del-panel.py` + `tests/FocoDelPanelNavegadorTest.php` (de #18) y
`tests/navegador/boton-estados.py` (LECCIONES 9-10) — **sin copiar** su lanzamiento: `foco-del-panel.py:280` hace
`.launch()` pelado y `FocoDelPanelNavegadorTest` no está en el grupo `bancos` (no cumplen #22; ver «Notas del
arquitecto (2-dic)»). Banco estático en `build/linea-original/` (ignorado por git); se salta sin
`.venv-a11y/bin/python` o sin `vendor/filament/filament/dist/theme.css` (en GitHub, `--fail-on-skipped` convierte
ese salto en rojo). Sin Livewire: ninguno de los componentes del banco depende de una petición. El banco no usa
`press("Enter")` para navegar.

**`linea-original.py <dir> --capturas <dir>` mide, y cada medición imprime una línea `OK …` o falla:**

0. Lanzamiento: `NAVEGADORES = motores_activos(("chromium", "firefox"))` y cada navegador con
   `getattr(pw, motor).launch(**opciones_de_lanzamiento(motor))` (sin GPU, sin 3D/WebGL y con movimiento reducido por
   omisión, `tests/navegador/lanzamiento.py`); ningún `.launch(` sin esas opciones ni otra lista de motores. Hacia
   `develop` el workflow corre solo Chromium: la parte de Firefox se mide en los PR hacia `main` y a mano.
1. Chromium, por cada página × ancho (1440×900 y 390×844) × esquema de color del contexto:
   - `ui-raiz.html` (sin activador) → `--hf-bg` y el fondo computado del `<body>` son `rgb(16, 17, 16)` con
     `color_scheme` `"no-preference"`, `"dark"` **y `"light"`**: el oscuro es la marca aunque el sistema prefiera
     claro (decisión 1).
   - `ui-sistema.html` (`data-hf-theme="system"`) → `rgb(238, 238, 229)` con `"light"`; `rgb(16, 17, 16)` con
     `"dark"` y `"no-preference"`. `ui-sistema-con-oscuro.html` (`data-hf-theme="system" class="dark"`) con
     `"light"` → oscuro (la exclusión del `:where()`).
   - `ui-oscuro-explicito.html` (`data-hf-theme="dark"`) con `"light"` → oscuro. `ui-claro-explicito.html`
     (`data-hf-theme="light"`) y `ui-claro-clase.html` (`class="light"`) con `"dark"` y `"no-preference"` → crema.
   - `ui-anidado.html` (raíz sin atributo, una sección `.dark` y otra `[data-theme="light"]`): con `"light"` y con
     `"dark"`, la raíz y la sección `.dark` oscuras y la sección `[data-theme="light"]` crema.
   - `filament-claro.html` (sin `.dark`) → `--hf-bg` crema; `filament-oscuro.html` (`class="dark"`) → oscuro; en las
     dos la barra lateral es oscura (`#191b19` arriba).
   - Contraste **medido en el render** (colores computados, compuestos sobre el primer fondo opaco hacia arriba): texto
     del cuerpo, `--hf-muted`, la etiqueta de sección, la segunda línea del titular, el enlace en `--hf-accent`, el
     texto del botón primario y del de peligro sobre su relleno, título y cuerpo del aviso de peligro sobre su fondo,
     la insignia de peligro, el mensaje de error del campo ≥ 4,5:1; el borde del campo contra su superficie ≥ 3:1. En
     el panel: etiqueta de ítem, rótulo de grupo y texto del ítem activo de la barra ≥ 4,5:1; texto del
     `<x-filament::button>` primario sobre su relleno ≥ 4,5:1 (lo elige Filament).
   - El aviso de peligro tiene un `<svg>` visible y el texto «Error:»; el campo con error tiene `aria-invalid="true"`
     y su mensaje en texto.
   - Foco por teclado con foco explícito (LECCIÓN 10): `focus()` en el elemento anterior y `Tab`; el botón primario,
     el campo y (en el panel) el ítem de la barra muestran `outline` de 3 px cuyo color mide ≥ 3:1 contra el fondo que
     lo rodea.
   - Tipografía: el `font-family` computado del `<body>` empieza por `ui-sans-serif` en `ui-*`; ninguna entrada de
     `performance.getEntriesByType('resource')` termina en `.woff`, `.woff2`, `.ttf` u `.otf`.
   - A 390 px: `document.documentElement.scrollWidth <= innerWidth` (sin desborde). Sin errores de consola.
   - Impresión: `page.emulate_media(media="print")` en `ui-raiz.html` con `"dark"`, en `ui-sistema.html` con
     `"light"` y en `ui-claro-clase.html` →
     `--hf-bg` `rgb(255, 255, 255)` y texto `rgb(0, 0, 0)`.
   - `reduced_motion="reduce"` en `filament-oscuro.html`: `animation-name` de `.fi-section` es `none`; y con
     `reduced_motion="no-preference"` **explícito** en el contexto (el lanzamiento común fuerza «reduce» por omisión),
     también `none`: no hay animación.
2. Firefox, `ui-raiz` y `ui-sistema` con `"light"` y `"dark"`, y las páginas con activador explícito
   (`ui-oscuro-explicito`, `ui-claro-explicito`, `filament-*`), en los dos anchos: fondos, contraste del texto y del
   botón, y foco del botón. `"no-preference"` se mide solo en Chromium (el único donde el plan conoce la emulación;
   si el constructor comprueba que Firefox también la emula, la agrega). Con la decisión de César no es un caso
   especial: sin activador, oscuro con cualquier preferencia.
3. Capturas (solo Chromium) `--capturas/<página>-<ancho>-<esquema>.png`. Cada contexto y cada navegador se cierran
   en un `finally`; un `TimeoutError` cuenta como fallo; la salida termina con `TOTAL OK <n>`.

**Test (escribirlo primero) — `tests/LineaOriginalNavegadorTest.php`:**

```php
<?php

use Illuminate\Support\Facades\Blade;

uses()->group('bancos');

/*
 * LA LÍNEA ORIGINAL, MEDIDA EN EL NAVEGADOR (kit-linea-original, tarea 6).
 *
 * Las pruebas de texto resuelven la paleta de la hoja; lo que no pueden ver es
 * qué bloque GANA en un navegador real (oscuro con CUALQUIER preferencia, crema con
 * «Sistema» solo con el SO en claro, el activador explícito, el papel sobre todo) ni el
 * contraste ya compuesto. Banco estático en build/linea-original/ (ignorado por
 * git), recorrido por tests/navegador/linea-original.py. Se SALTA —no se finge—
 * sin .venv-a11y/bin/python o sin el CSS compilado de Filament.
 */

function pythonDeLaLinea(): ?string
{
    $ruta = __DIR__.'/../.venv-a11y/bin/python';

    return is_executable($ruta) ? $ruta : null;
}

function cssDeFilamentParaLaLinea(): ?string
{
    $ruta = __DIR__.'/../vendor/filament/filament/dist/theme.css';

    return is_file($ruta) ? (string) file_get_contents($ruta) : null;
}

/** Los componentes reales del banco, rendidos con Blade. */
function contenidoDeLaLinea(): string
{
    return Blade::render(
        '<p id="v-etiqueta" style="margin:0;font-family:var(--hf-label-font);font-size:var(--hf-label-size);letter-spacing:var(--hf-label-tracking);text-transform:var(--hf-label-case);color:var(--hf-label-color)">Panel de ventas</p>'
        .'<h1 id="v-titular" style="margin:0;font-size:var(--hf-fs-page-title);line-height:var(--hf-lh-display);letter-spacing:var(--hf-tracking-display);color:var(--hf-text)">Tu negocio, ordenado.<br><span id="v-segunda" style="color:var(--hf-heading-muted)">Sin planillas sueltas.</span></h1>'
        .'<p id="v-cuerpo" style="color:var(--hf-text)">Texto de cuerpo. <span id="v-atenuado" style="color:var(--hf-muted)">Texto atenuado.</span> <a id="v-enlace" href="#" style="color:var(--hf-accent)">Ver detalle</a></p>'
        .'<a id="v-antes" href="#">Antes</a> '
        .'<x-hefesto::button id="v-primario">Guardar</x-hefesto::button> '
        .'<x-hefesto::button id="v-peligro" variant="danger">Eliminar</x-hefesto::button>'
        .'<x-hefesto::alert id="v-aviso" tone="danger" title="Error: no se guardó">Revise el RUT e intente de nuevo.</x-hefesto::alert>'
        .'<x-hefesto::badge id="v-insignia" tone="danger">Rechazado</x-hefesto::badge>'
        .'<x-hefesto::input id="v-campo" name="rut" label="RUT" error="El RUT no es válido" />'
    );
}

function paginaDeLaLinea(string $titulo, string $atributosHtml, string $cuerpo, string $hojas): string
{
    return '<!doctype html><html lang="es"'.$atributosHtml.'><head><meta charset="utf-8">'
        .'<meta name="viewport" content="width=device-width,initial-scale=1"><title>'.e($titulo).'</title>'
        .$hojas
        .'<style>body{margin:0;padding:24px;background:var(--hf-bg);color:var(--hf-text);font-family:var(--hf-font-sans);}'
        .'section{padding:16px;margin-block:12px;background:var(--hf-surface);}</style>'
        .'</head><body>'.$cuerpo.'</body></html>';
}

it('genera el banco en build/linea-original/', function () {
    $cssFilament = cssDeFilamentParaLaLinea();

    if ($cssFilament === null) {
        $this->markTestSkipped('Sin vendor/filament/filament/dist/theme.css el banco del panel no se puede armar: se salta, no se finge.');
    }

    $dir = __DIR__.'/../build/linea-original';

    if (! is_dir($dir)) {
        mkdir($dir, 0775, true);
    }

    $ui = '<style>'.cssHefestoUi().'</style>';
    $panel = '<style>'.$cssFilament.'</style><style>'.cssHefestoUiFilament().'</style>';
    $contenido = contenidoDeLaLinea();
    $barra = '<aside class="fi-sidebar fi-sidebar-open"><nav class="fi-sidebar-nav"><ul class="fi-sidebar-nav-groups">'
        .'<li class="fi-sidebar-group"><div class="fi-sidebar-group-label">Ventas</div><ul class="fi-sidebar-group-items">'
        .'<li class="fi-sidebar-item fi-active"><a id="p-activo" class="fi-sidebar-item-btn" href="#"><span class="fi-sidebar-item-label">Inicio</span></a></li>'
        .'<li class="fi-sidebar-item"><a id="p-lateral" class="fi-sidebar-item-btn" href="#"><span class="fi-sidebar-item-label">Clientes</span></a></li>'
        .'</ul></li></ul></nav></aside>';
    $controles = Blade::render('<x-filament::button id="p-primario">Guardar</x-filament::button>');
    $cuerpoPanel = '<div class="fi-layout">'.$barra.'<div class="fi-main-ctn" style="display: flex; opacity:1;"><main class="fi-main"><section class="fi-section">'
        .$controles.$contenido.'</section></main></div></div>';

    $paginas = [
        'ui-raiz' => paginaDeLaLinea('raíz', '', '<section>'.$contenido.'</section>', $ui),
        'ui-oscuro-explicito' => paginaDeLaLinea('oscuro explícito', ' data-hf-theme="dark"', '<section>'.$contenido.'</section>', $ui),
        'ui-sistema' => paginaDeLaLinea('sistema', ' data-hf-theme="system"', '<section>'.$contenido.'</section>', $ui),
        'ui-sistema-con-oscuro' => paginaDeLaLinea('sistema con oscuro', ' data-hf-theme="system" class="dark"', '<section>'.$contenido.'</section>', $ui),
        'ui-claro-explicito' => paginaDeLaLinea('claro explícito', ' data-hf-theme="light"', '<section>'.$contenido.'</section>', $ui),
        'ui-claro-clase' => paginaDeLaLinea('claro por clase', ' class="light"', '<section>'.$contenido.'</section>', $ui),
        'ui-anidado' => paginaDeLaLinea('anidado', '', '<section id="s-oscura" class="dark">'.$contenido.'</section><section id="s-clara" data-theme="light">Crema anidado</section>', $ui),
        'filament-claro' => paginaDeLaLinea('panel claro', ' class="fi"', $cuerpoPanel, $panel),
        'filament-oscuro' => paginaDeLaLinea('panel oscuro', ' class="fi dark"', $cuerpoPanel, $panel),
    ];

    foreach ($paginas as $nombre => $html) {
        file_put_contents($dir.'/'.$nombre.'.html', $html);
    }

    foreach ($paginas as $nombre => $html) {
        $escrito = (string) file_get_contents($dir.'/'.$nombre.'.html');

        foreach (['v-etiqueta', 'v-segunda', 'v-primario', 'v-peligro', 'v-insignia', 'v-campo'] as $id) {
            expect(str_contains($escrito, 'id="'.$id.'"'))->toBeTrue("El banco {$nombre} no trae #{$id}.");
        }
    }

    expect((string) file_get_contents($dir.'/filament-oscuro.html'))->toContain('id="p-lateral"')->toContain('id="p-primario"');
});

it('en Chromium y Firefox: tema que gana, contraste en el render, foco, tipografía y papel', function () {
    $python = pythonDeLaLinea();

    if ($python === null || cssDeFilamentParaLaLinea() === null) {
        $this->markTestSkipped('Sin .venv-a11y (npm run a11y:instalar) o sin el CSS de Filament no hay banco: se salta, no se da por hecho.');
    }

    $lineas = [];
    $codigo = 0;

    exec(
        escapeshellarg($python).' '.escapeshellarg(__DIR__.'/navegador/linea-original.py').' '
        .escapeshellarg(__DIR__.'/../build/linea-original').' '
        .'--capturas '.escapeshellarg(__DIR__.'/../build/linea-original/capturas').' 2>&1',
        $lineas,
        $codigo,
    );

    $salida = implode("\n", $lineas);

    expect($codigo)->toBe(0, "El banco de la línea original falló:\n".$salida);
    expect((bool) preg_match('/TOTAL OK (\d+)/', $salida, $m))->toBeTrue("El banco no informó su total:\n".$salida);
    // 60 mediciones por motor como mínimo (120 con los dos): nunca un número fijo de navegadores (LECCIÓN 19).
    expect((int) $m[1])->toBeGreaterThanOrEqual(60 * count(motoresDeBancos()), "El banco midió muy poco:\n".$salida);

    // Las capturas las saca Chromium; el workflow siempre lo incluye.
    if (in_array('chromium', motoresDeBancos(), true)) {
        foreach (['ui-raiz-1440-no-preference', 'ui-raiz-390-light', 'ui-sistema-390-light', 'ui-sistema-1440-dark', 'ui-claro-clase-390-dark', 'filament-oscuro-1440-dark', 'filament-claro-390-light'] as $captura) {
            expect(is_file(__DIR__.'/../build/linea-original/capturas/'.$captura.'.png'))->toBeTrue("Falta la captura {$captura}.");
        }
    }
});

/*
 * Candado estático (regla del 2-dic): el constructor no abre navegador y el
 * job `ci.yml` no instala .venv-a11y, así que ahí el caso anterior se salta; lo
 * corre `bancos-navegador.yml` en el PR, con --fail-on-skipped. Esto sí corre
 * siempre: el banco existe, mide lo que el plan pide, lanza como exige #22
 * (BancosDeNavegadorEnCiTest), se cierra solo, dispara el workflow y el README
 * lo nombra. Sin la tarea 6, falla.
 */
it('el banco de la línea original existe, mide lo pedido y se cierra solo (candado estático)', function () {
    $ruta = __DIR__.'/navegador/linea-original.py';

    expect(is_file($ruta))->toBeTrue('Falta tests/navegador/linea-original.py.');

    $py = (string) file_get_contents($ruta);

    foreach (['firefox', 'color_scheme', 'no-preference', 'emulate_media', 'reduced_motion', 'scrollWidth', 'getEntriesByType', 'TimeoutError', 'finally', 'TOTAL OK', '--capturas'] as $pieza) {
        expect(str_contains($py, $pieza))->toBeTrue("linea-original.py no contiene «{$pieza}».");
    }

    // Lanzamiento común y motores filtrados por HF_BANCOS_MOTORES (los candados de #22, para este archivo).
    expect(preg_match('/^from lanzamiento import motores_activos, opciones_de_lanzamiento$/m', $py))->toBe(1);
    expect(preg_match_all('/\.launch\(/', $py))->toBeGreaterThan(0)
        ->toBe(preg_match_all('/\.launch\(\*\*opciones_de_lanzamiento\(/', $py));
    expect(preg_match_all('/\(\s*"chromium"\s*,\s*"firefox"\s*\)/', $py))->toBeGreaterThan(0)
        ->toBe(preg_match_all('/motores_activos\(\(\s*"chromium"\s*,\s*"firefox"\s*\)\)/', $py));

    // Este archivo está en el grupo bancos y su cambio dispara el workflow.
    expect(preg_match("/^uses\\(\\)->group\\('bancos'\\);$/m", (string) file_get_contents(__FILE__)))->toBe(1);
    expect((string) file_get_contents(__DIR__.'/../.github/workflows/bancos-navegador.yml'))
        ->toContain("- 'tests/LineaOriginalNavegadorTest.php'");

    foreach (['ui-raiz', 'ui-sistema', 'ui-sistema-con-oscuro', 'ui-oscuro-explicito', 'ui-claro-explicito', 'ui-claro-clase', 'ui-anidado', 'filament-claro', 'filament-oscuro'] as $pagina) {
        expect(str_contains($py, $pagina))->toBeTrue("linea-original.py no recorre la página {$pagina}.");
    }

    expect((string) file_get_contents(__DIR__.'/../README.md'))->toContain('tests/navegador/linea-original.py');
});
```

La línea del `README.md` (sección de accesibilidad) nombra el banco con su ruta literal
`tests/navegador/linea-original.py`.

**Verificación:**

- Rojo: `bash $S/verificar.sh kit-linea-original 6 --rojo 'test ! -e .venv-a11y && vendor/bin/pest tests/LineaOriginalNavegadorTest.php'` →
  falla el candado estático (el script no existe, el workflow no nombra la prueba y el README no lo nombra); el caso
  de navegador se salta.
- Verde: `bash $S/verificar.sh kit-linea-original 6 'test ! -e .venv-a11y && vendor/bin/pest tests/LineaOriginalNavegadorTest.php tests/MotoresDeBancosTest.php tests/BancosDeNavegadorEnCiTest.php'` →
  «genera el banco» y el candado estático en verde; el caso de navegador **se salta** localmente (esperado: sin
  `.venv-a11y` no se abre Chromium) y no cuenta como medido.
- `tests/BancosDeNavegadorEnCiTest.php` **no** entra en el verde local: por lectura, en la base `a8b973f` ya falla
  por #18 (`FocoDelPanelNavegadorTest` lanza `.venv-a11y/bin/python` sin `uses()->group('bancos')` y
  `foco-del-panel.py:280` hace `.launch()` sin `opciones_de_lanzamiento` ni `motores_activos`), no por este plan. El
  candado estático de `LineaOriginalNavegadorTest` comprueba las mismas reglas para el archivo nuevo. Ver «Notas del
  arquitecto (2-dic)».
- `FocoDelPanelNavegadorTest`, `BotonEstadosNavegadorTest`, `SelectorDeTemaTest` (caso de navegador) y
  `npm run a11y:vitrina` no se corren en local.

**Criterios de aceptación:** el banco y su prueba quedan escritos completos; el candado estático y la generación
del banco en verde; `git diff .github/` es exactamente una línea agregada en `paths:` de `bancos-navegador.yml`;
ninguna página del banco enlaza una fuente web. `TOTAL OK` ≥ `60 * count(motoresDeBancos())`, las capturas de
Chromium y cero pruebas saltadas se exigen en el job `Bancos de navegador` del PR (Chromium hacia `develop`); no se
exigen capturas locales.

## Verificación final (regla del 2-dic: en local nada de suites, PHPStan completo, builds ni navegador)

**Constructor (local):**

- Antes: `command -v red-team-fuzzer && command -v universal-pattern-detector`; si falta alguno, se escribe
  `.superpowers/minimax/kit-linea-original/bloqueo.md` con el nombre del que falta y no se sigue.
- `bash $S/verificar.sh kit-linea-original final 'vendor/bin/pint --test'` → limpio.
- `bash $S/verificar.sh kit-linea-original final 'red-team-fuzzer .'` → sin hallazgo alto.
- `bash $S/verificar.sh kit-linea-original final 'universal-pattern-detector --with-semgrep .'` → sin hallazgo alto.

**Arquitecto (remoto, tras publicar la rama y abrir el PR contra `develop`: es el #25, en borrador):**

El número real (#25) quedó puesto antes de sellar (LECCIONES 21 y 23).

- `bash $S/verificar.sh kit-linea-original final 'gh pr checks 25 -R buguenocesar92/hefesto-laravel-ui --watch --interval 300 && test "$(gh pr view 25 -R buguenocesar92/hefesto-laravel-ui --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks 25 -R buguenocesar92/hefesto-laravel-ui --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping"'`
  → al menos un check y todos en bucket `pass` o `skipping` (un `cancel` no vale aunque salga 0; una lista vacía
  tampoco), con el `headRefOid` del PR igual a `git rev-parse HEAD`. HEAD empujado antes; esperar a que aparezcan los
  checks; un rojo remoto solo con checks terminados; al pedir el merge, el log del final muestra la lista de checks.
- Los checks son dos workflows: `ci.yml` (`ubuntu-24.04` o el Xeon según `RUNNER_CI`: `composer install`,
  `pint --test`, `phpstan analyse --memory-limit=1G`, `npm ci` y `vendor/bin/pest` completo, donde los casos de
  navegador se saltan por falta de `.venv-a11y`) y `bancos-navegador.yml` (`ubuntu-24.04`, se dispara porque el PR
  toca `resources/**`, `tests/Helpers/**` y archivos del grupo: `vendor/bin/pest --group=bancos --fail-on-skipped`
  con Chromium hacia `develop`). Así `LineaOriginalNavegadorTest`, `SelectorDeTemaTest` (con su `sin-cookie.html`),
  `AgendaDeHorasTest`, `AnilloDeAvanceTest` y el resto de los bancos miden la paleta nueva en el render. Firefox se
  mide al llevar `develop` a `main`.

**Criterios de aceptación del plan:** la paleta resuelta es la tabla esperada en los dos temas de las dos hojas; el
oscuro existe una vez y gana sin activador con cualquier preferencia del sistema; el crema gana con los tres
activadores explícitos y con «Sistema» (`data-hf-theme="system"`) solo si el SO prefiere claro; el
papel gana siempre; ningún token se renombró ni se borró; ninguna aserción existente se debilitó; el banco del
render queda escrito, su candado estático en verde y el job `Bancos de navegador` del PR en verde sin pruebas
saltadas.

## Prohibiciones del entorno

- Motor de pruebas fijo: Pest con Testbench y SQLite en memoria (`tests/TestCase.php:76-79`). No se usa MariaDB,
  Postgres ni ningún servicio externo, ni se cambia esa configuración.
- Prohibido usar `docker` o `podman` de cualquier forma (este plan no trae `## Docker permitido`).
- Prohibido inspeccionar procesos, contenedores o servicios ajenos (`ps`, `pgrep`, `docker inspect`, `systemctl`
  sobre lo que no lanzó el propio constructor).
- Prohibido leer `.env`, variables de entorno, credenciales o llaves (de este repo, de otros repos, servicios o
  usuarios); `HF_BANCOS_MOTORES` no se fija ni se lee a mano en local.
- `verificacion.txt` es de solo anexar: solo lo escribe `verificar.sh`; nunca se edita a mano.
- En local, solo el test puntual de cada tarea, siempre por `verificar.sh` con el comando literal de esa tarea:
  sin suite completa, sin PHPStan completo, sin builds (`npm run …`), sin `carga-segura`, sin navegador ni
  Playwright, sin `npm run a11y:instalar` ni crear `.venv-a11y` (los bancos corren en GitHub).
- Si alguna verificación del plan pareciera exigir algo de lo anterior, se escribe `bloqueo.md` con el motivo y no se
  sigue con esa tarea.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Fuera de alcance

- **Versión y tag:** la entrada queda bajo `## [Sin publicar]`; este cambio sale como **v0.3.0** (último tag
  v0.2.1; cambio visible = menor en 0.x). No se edita `composer.json` ni se crea tag: el tag lo pone César tras el
  merge verificado. Los consumidores apilan sobre `>=0.3.0`.
- **Trabajo ya en develop que este plan no edita:** `src/Support/CssSeguro.php`, `tests/EstilosEnLineaGuardaTest.php`
  y sus hermanas, `spinner`, `data-table`, `sortable-table`, `otp-input`, `skeleton` y el bloque `CssSeguro::medida`
  de `app-shell.blade.php:10-18` (la tarea 2 toca solo `theme`, el comentario `:20-29`, `:31` y la meta `:35`; no
  interpola nada nuevo dentro de un `style`, que es lo que vigila `EstilosEnLineaGuardaTest`). `otp-input` entra al
  registro de `PeligroNoSoloColorTest` sin editarse. Tampoco se tocan `tests/BancosDeNavegadorEnCiTest.php`,
  `tests/navegador/lanzamiento.py`, `tests/Helpers/MotoresDeBancos.php` ni nada del workflow salvo la línea de
  `paths:` de la tarea 6.
- **#18 apilado:** `tests/FocoDelPanelNavegadorTest.php` y `tests/navegador/foco-del-panel.py` no se editan (son de
  #18; su adaptación a #22 es de esa rama). De #18, este plan solo cambia lo que dice la tarea 5
  (`hefesto-ui-filament.css:296-345` y el segundo `it` de `FocoDelPanelFilamentTest`).
- **Planes hermanos que hay que re-sellar después** (no se reescriben acá; valores que cambian):
  - `plan-kit-foco-marca.md`: su tarea 1 sobra (este plan ya declara `--hf-brand-on-dark`, con `#f0f0e8`, no
    `#e8f1f2`); sus cifras 9,95/10,73:1 pasan a 16,52:1 en las dos hojas y al 70 % 8,39:1; su respaldo literal pasa a
    `#f0f0e8`; el separador del pie con `var(--hf-brand-primary)` ahora es coral (`#ff744b`), decisión de César; el
    problema del foco sobre la marca cambia: en oscuro `--hf-focus` coral mide 7,08:1 sobre `#101110`, en crema
    `#aa3717` mide 2,95:1 (sigue haciendo falta su re-apuntado).
  - `plan-kit-contraste-estados.md`: A1 medía `4,17`/`4,44:1` con `#1c2333`/`#181e2a` y el peligro viejo; con
    `#ff6fae` sobre `#2e1220` el par mide 6,65:1 y `danger-fg` sobre las superficies 6,29 mín. Sus cifras (4,75; 5,06;
    1,01–1,99 de la estrella) y sus anclas por comentario (si las usa) se rehacen sobre `bloquesDeTema()`.
  - `plan-kit-tacto-44.md`: el borde del botón fantasma con `--hf-field-border` pasa a 3,47:1 (oscuro) y 3,12:1
    (crema) de mínimo; sigue ≥ 3:1, cambian solo sus números.
  - `plan-kit-cimientos-boton-SELLADO.md`: sus contrastes medidos del botón (ámbar/teal) cambian; re-sellar.
- La densidad (`plan-kit-densidad-acotada.md`, después de este), movimiento por propósito y tema persistido en
  cookie (decisiones 6 y 7 de la spec).
- La lectura de la cookie `hf-tema` en el servidor y su ruta POST: son del **anfitrión** y no cambian (el paquete no
  tiene middleware, provider ni helper que la lea, y no se crean). Ningún anfitrión necesita cambios; no hace falta
  un plan `kit-tema-cookie`.
- El componente que pinte la marca gigante del pie con `--hf-wordmark` (probablemente `brand-footer`): este plan
  solo declara el token y arma la prueba del `aria-hidden`; quien lo construya entra en esa prueba sin tocarla.
- `brand-bar.blade.php` y `brand-footer.blade.php` (los toma `plan-kit-foco-marca`), los literales neutros de
  `dashboard-shell:49`, `switch:93` y las máscaras de `auth-shell:35`/`error-page:26`.
- Fijar `defaultThemeMode` del panel desde el plugin, `/design-sync` y republicar el artifact (los corre César).
- `npm run a11y:vitrina` sigue sin job de CI; este plan no lo crea. Los bancos `tests/navegador/*.py` sí corren en
  GitHub desde #22 (Chromium hacia `develop`; Firefox hacia `main` y a mano).
- El constructor no hace push, PR ni merge (los hace el arquitecto tras la tarea final). Commit local por tarea con
  `git commit --only -- <rutas>`, Conventional Commits en español (`feat(tokens): …`, `test: …`), sin atribución a
  ninguna IA. `.githooks/` y `.env` no se tocan. `CHANGELOG.md` solo bajo `## [Sin publicar]`. `vendor/` del
  worktree es prestado: no se actualiza ni se commitea.

## Notas del arquitecto (2-dic)

Crítica del plan: no es zona sensible (tokens de CSS, plantillas del tema y bancos de prueba; sin auth, datos ni
endpoints); se sella con ARQ_CRITICA_PLAN=0 (regla del coordinador del 2-dic). Base del sellado: 32d7385 (develop
e85293d + #18 con su Tarea 3).

Choques de la base nueva con el alcance, anotados sin decidir:

1. **(Resuelto 3-dic) #18 ya cumple los candados de #22:** su Tarea 3 (slug filament-foco-visible-r3, commit
   7c4267d) se trajo con el merge 32d7385; `tests/BancosDeNavegadorEnCiTest.php` da 15/15 en esta base y se agregó al
   verde de la tarea 6. Texto original de la nota: **#18 no cumple los candados de #22.** Por lectura de `a8b973f`: `tests/FocoDelPanelNavegadorTest.php` contiene
   `.venv-a11y/bin/python` sin `uses()->group('bancos');`, `tests/navegador/foco-del-panel.py:279-280` elige motores
   con `--navegadores` y lanza con `.launch()` pelado (sin `from lanzamiento import …`), y ninguno de los dos está en
   `paths:` de `bancos-navegador.yml`. Así fallan en `tests/BancosDeNavegadorEnCiTest.php` «toda prueba que lanza un
   banco … está en el grupo bancos», «todo banco de tests/navegador lo lanza alguna prueba del grupo bancos» y «todo
   banco lanza su navegador con las opciones comunes» (y, si se agrupa, «todo archivo del grupo bancos dispara el
   workflow»). Es independiente de este plan, pero deja rojo `ci.yml` del PR de esta rama mientras se apile #18 sin
   adaptar. Opciones: adaptar #18 en su rama a #22 y re-traerlo antes de construir (entonces agregar
   `tests/BancosDeNavegadorEnCiTest.php` al verde de la tarea 6 al re-sellar), o esperar a que #18 entre a develop
   adaptado. Este plan no toca esos archivos.
2. **El banco de la tarea 6 ya no queda «pendiente»:** con #22 corre en GitHub y con `--fail-on-skipped`. Eso exige
   una línea en `.github/workflows/bancos-navegador.yml` (el plan decía «no toca CI»); se agregó al alcance de la
   tarea 6 porque `BancosDeNavegadorEnCiTest` la exige. El umbral `TOTAL OK` pasó de 120 fijo a
   `60 * count(motoresDeBancos())` (mismo 120 con dos motores) y se cambió `--disable-webgl` del borrador por las
   opciones comunes de `lanzamiento.py` (`--disable-3d-apis`, reducción de movimiento forzada); por eso «sin la
   preferencia» de movimiento se mide con `reduced_motion="no-preference"` explícito.
3. **Todos los bancos medirán la paleta nueva en el PR** (antes no corrían en ningún CI). Por lectura, solo
   `selector-tema.py:76` fija colores de tema (lo cambia la tarea 3) y solo `avisos-flotantes.py:239` fuerza
   `data-hf-theme`; los demás miden contraste computado. Si algún banco ajeno cae por la paleta en el job del PR, es
   un hallazgo real de contraste, no del banco.
4. **`SelectorDeTemaTest.php:563`:** el conteo `6 * count(motoresDeBancos())` pasa a `8 * …` por la página
   `sin-cookie.html`; y `paginas` de `selector-tema.py:564` se arma desde `ORDEN`, que es el orden de los radios, así
   que la página nueva se agrega aparte (detallado en la tarea 2).
5. **`otp-input` (#20) lee `--hf-danger-*`:** el registro cerrado de `PeligroNoSoloColorTest` pasa de 33 a 34
   componentes (`'otp-input' => 'texto'`).

PLAN_LISTO
