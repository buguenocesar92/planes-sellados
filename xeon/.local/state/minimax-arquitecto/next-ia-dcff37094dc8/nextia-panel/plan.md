# Plan · next-ia · panel Filament: avatar local y kit Hefesto UI con la identidad Next-IA

Repo: `/home/cesar/Dev/personal/next-ia` · rama `feature/minimax-landing-visual` · **sin remoto: no hay push, PR ni merge**.
Entidad: Hefesto. Kit: `hefesto/laravel-ui ^0.3` (en `filament-admin/vendor/hefesto/laravel-ui/`).
Constructor: subagente Claude Sonnet (MiniMax sin cuota; decisión de César, 10-dic). Arquitecto, crítico y revisor: Claude Opus.
v9: incorpora las 3 objeciones de la ronda 5. v8: incorpora las 5 objeciones de la ronda 4. v7: incorpora las 8 objeciones de la ronda 3 (todas verificadas). v6: incorpora las 8 objeciones de la crítica de ronda 2 de `nextia-panel` (dos citas de la 8 eran falsas; ver Tarea final). v5: incorpora además las 12 objeciones de la cuarta crítica. v4: reescrito entero con las 44 objeciones de las tres críticas de Opus; no quedan textos «originales» ni reemplazados.

Este plan es la mitad «panel» del antiguo `nextia-completar` (dividido tras cinco rondas de crítica). Solo toca `filament-admin/`.
**Orden: 1 → 2 → final.** La landing va en el slug `nextia-completar`.

## Diagnóstico (10-dic 14:30, medido)

- MiniMax dejó (proceso muerto, marcador huérfano) 12 archivos modificados sin commitear y 6 sin rastrear. En local verde:
  `npx vitest run` 66/66, `npx astro check` 0 errores, `node scripts/contrast.mjs` 36/36.
- `node scripts/verificar-visual.mjs`: 42 comprobaciones, **2 FAIL**: `[2c]` latencia de interacción mediana 1.416 ms (límite 200;
  `astro-front/scripts/verificar-visual.mjs:675-689`) y `[4] Red · build configurado` «(url no parseable) (2×)», 3 peticiones fallidas.
- Panel: 37 verdes, **3 rojos** en `filament-admin/tests/Feature/SinPeticionesATercerosTest.php:176,189,207` (archivo **sin rastrear**).
  `app/Filament/AvatarProviders/AvatarLocalProvider.php` (sin rastrear) no está conectado: el panel pide `https://ui-avatars.com/api/?name=<cuenta>`
  (cesión a un tercero, Ley 21.719). `svg()` interpola `{$iniciales}` sin escapar. `tests/Feature/ProbeTest.php` es una sonda de depuración;
  `DumpHtmlTest.php` está borrado en el working tree (era depuración; el borrado queda).
- `astro-front/public/` tiene: raíz, `brand/`, `fondos/`, `texturas/`, `video/`. Sin referencia en `src/`: `brand/next-ia-logo-navbar.svg`
  (dibuja «Next-IA» y «Powered by Hefesto»), `brand/next-ia-logo-vertical.svg`, `brand/*.png` (320×88 y 480×640), `fondos/malla.svg`,
  `video/hero-loop.{mp4,webm}`, `video/hero-poster.webp`. En uso: `fondos/aurora.svg` (`FondoAurora.astro:30`), `texturas/grano.webp`
  (`FondoAurora.astro:38`), `video/cinta-*` (`SeccionCine.astro`), `favicon.svg`, `og-image.png`.
- Vídeo: `src/scripts/video.ts:14-18` ya usa `querySelectorAll('video[data-loop-cine], video#loop-cine')` y reproduce al entrar en vista
  (`:30-48`). `SeccionCine.astro:14-33` es el patrón (sin `autoplay`, `preload="none"`, póster, velo encima).
- `Encabezado.astro:21-32`: el enlace de inicio es `a[href="#contenido"]` con `Monograma` y dos `<span>` («Next-IA», «Powered by Hefesto»).
- `FranjaMarca.astro:16-25`: `aria-hidden`, tres `<i>` con hex en `style` inline.
- Kit en el panel. `HefestoPanel` (`HefestoPanel.php:80-83`) registra su hoja con `renderHook(PanelsRenderHook::STYLES_AFTER)` contra
  `vendor/hefesto-ui/filament.css` (en `public/vendor`, ignorado por `filament-admin/.gitignore:28-31`). Fuente del CSS:
  `vendor/hefesto/laravel-ui/resources/css/hefesto-ui-filament.css`. Ahí:
  - dos franjas: la de `HefestoPanel` (`HefestoPanel.php:34-36,105-108`) con `--hf-brand-ember/primary/gold`, y `.fi-topbar::before`
    (`:266`) con `--hf-t-ember/acero/oro`;
  - barra lateral y cabecera con degradado fijo `!important` (`:203-212`, `#293d59 → #1b2c3e → #151f2f`);
  - ítem activo `rgba(254,175,132,…)` con `!important` (`:236-244`); rótulos y contadores `--hf-t-oro*` (`:218`, `:246`);
    resplandor brasa (`:214`, `:253`); `.fi-body` `#eff6fc` (`:272`); foco de la barra `--hf-t-cielo` (`:343`);
    `--hf-surface-3: var(--hf-t-papel-2)` (`:36`); bloque `.dark` en `:141-200`; tokens de impresión en `@media print` (`:576-634`).
  - Pie de la barra: `<x-hefesto::brand-logo>` + `config('hefesto-ui.brand.name')` (`HefestoPanel.php:110-116`), dibujado a 28×28
    `object-fit:contain`. Config del kit: `env('HEFESTO_UI_BRAND_NAME', env('APP_NAME', …))` (`vendor/hefesto/laravel-ui/config/hefesto-ui.php:22,26`);
    tag de publicación `hefesto-ui-config` (`HefestoUiServiceProvider.php:31`); el logo pasa por `asset(ltrim($ruta,'/'))` (`brand-logo.blade.php:22`).
- `AdminPanelProvider.php:5-21` no importa `PanelsRenderHook`. `CuposFundadores` es un `StatsOverviewWidget` de Filament: no se toca.
- Paleta Next-IA (`astro-front/scripts/paleta.json`): `--hf-bg #0e1629`, `--hf-surface #162038`, `--hf-accent #f97316`, `--hf-ia #06b6d4`,
  `--hf-text #f8fafc`, `--hf-muted #94a3b8`. Sobre superficie clara: `#c2410c` y `#0e7490`.

## Patrones de diseño (Refactoring Guru)

**No.** Cableado, uso de assets y un tema por variables CSS; el kit ya resuelve la variación por tokens.

## Reglas para el constructor (obligatorias)

1. Leer cada archivo citado antes de tocarlo. Versiones: `filament-admin/composer.json`, `astro-front/package.json`.
2. TDD por tarea: tests → `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh nextia-panel <N> --rojo '<comando>'`
   (debe salir ≠ 0) → mínimo → `verificar.sh nextia-panel <N> '<comando>'` verde → commit.
   Todas las tareas de este plan tienen fase roja.
3. Commit con el mensaje y las rutas **exactas** que da cada tarea. Antes: `git status --porcelain`; ninguna ruta de la tarea puede quedar fuera.
   Los archivos **nuevos** (sin rastrear) se añaden primero con `git add -- <solo las rutas nuevas de la tarea>` (nunca `git add .`); luego
   `git commit --only -m "<mensaje>" -- <rutas>`. Un archivo que nunca estuvo rastreado y se borra no se nombra en el commit. Sin atribución a IA.
4. Prohibido: `--no-verify`, `*_OMITIR`, Docker, editar `verificacion.txt` a mano, cambiar umbrales/ventanas/repeticiones del arnés,
   tocar el repo del kit, push/PR/merge, tocar `plan.md` o `critica-plan.md`.
5. Si un test del plan resulta imposible o contradictorio: **parar y reportar**, no reinterpretar.
6. Dependencias nuevas: versión fijada y `npm audit --omit=dev` en el reporte.

## Tarea 1 · Panel: avatar local conectado y escapado, sin sondas

**Pasos**
1. `AdminPanelProvider.php`: `->defaultAvatarProvider(\App\Filament\AvatarProviders\AvatarLocalProvider::class)`.
1b. `AvatarLocalProvider`: añadir `public const LUMINOSIDAD = 30;` y en `color()` usar `sprintf('hsl(%d, 45%%, %d%%)', (int) $tono, self::LUMINOSIDAD)`
    (hoy el literal `35%` en `AvatarLocalProvider.php:65`).
2. `AvatarLocalProvider::svg()`: `$e = htmlspecialchars($iniciales, ENT_XML1 | ENT_QUOTES, 'UTF-8')`; usar `$e` en `aria-label` y en `<text>`.
3. Borrar `tests/Feature/ProbeTest.php`.
4. `tests/Pest.php` (`:42`, `:53`, `:64`): hoy `usuarioAdmin(): User` no recibe parámetros y PHP descarta en silencio el argumento de
   `SinPeticionesATercerosTest.php:185` (`usuarioAdmin(['name' => 'Juana Pérez'])`), así que el nombre sale al azar de la factory y `toContain('JP')`
   (`:189`) fallaría aunque el avatar esté bien. Cambiar las tres funciones a `function usuarioX(array $atributos = []): User` con
   `User::factory()->create($atributos)` (`usuarioAdmin`, `usuarioOperador`, `usuarioSinPermisos`); el resto de cada función queda igual.

**Tests de aceptación** (`SinPeticionesATercerosTest.php`)
Los tests 2, 3 y 4 construyen el SVG **sin BD ni ayudantes**, así:
`$svg = base64_decode(\Illuminate\Support\Str::after((new AvatarLocalProvider)->get(new \App\Models\User(['name' => '…'])), 'base64,'), true);`
(`name` está en `$fillable`, `app/Models/User.php:32-36`).
1. (rojos hoy) Los 3 casos existentes (el de `:185-189` pasa a ser verificable gracias al paso 4).
2. (rojo hoy) Nombre `& <`: el SVG decodificado es XML válido (`libxml_use_internal_errors(true); expect(simplexml_load_string($svg))->not->toBeFalse()`)
   y contiene `&amp;&lt;` dentro de `<text>` y dentro del valor de `aria-label`.
3. (rojo hoy) Nombre `"a b`: XML válido y `(string) simplexml_load_string($svg)['aria-label']` vale `"B`.
4. (regresión) Nombre vacío → `?`.
5. (rojo hoy) Para los 256 valores del primer byte del hash (tono `h = (int) (b/255*360)`, igual que el código), el contraste de `#ffffff` contra `hsl(h,45%,L)` convertido a RGB
   (conversión HSL→RGB en PHP puro dentro del test, con L leída del código vía una constante pública `AvatarLocalProvider::LUMINOSIDAD`) es ≥ 4,5. Además, un caso de extremo a extremo construye el SVG con `(new AvatarLocalProvider)->get(new \App\Models\User(['name'=>'Ana']))`,
   `base64_decode` y comprueba que el `fill` del `<rect>` es `hsl(…, 45%, 30%)`. Nada de métodos privados.
   Además, para los tres nombres fijos `'Ana'`, `'Juana Pérez'` y `''`, el `fill` del `<rect>` decodificado es **exactamente**
   `sprintf('hsl(%d, 45%%, 30%%)', (int) (hexdec(substr(md5(mb_strtolower($n)), 0, 2)) / 255 * 360))` (fórmula de hoy en `AvatarLocalProvider.php:63`;
   así, cambiar el byte del hash o el rango no pasa en verde).

**Verificación:** `env -C filament-admin php artisan config:clear && env -C filament-admin php artisan test --compact && env -C filament-admin vendor/bin/phpstan analyse --no-progress --memory-limit=1G`
(igual que `composer test`/`composer stan`, `composer.json:64-68`: sin `config:clear`, una config cacheada ignora `DB_DATABASE=:memory:` de `phpunit.xml:28` y `RefreshDatabase` (`tests/Pest.php:22`) vaciaría `database/database.sqlite`)
**Commit:** `fix(panel): el avatar se dibuja en el panel y el nombre de la cuenta deja de viajar a ui-avatars.com`
`-- filament-admin/app/Providers/Filament/AdminPanelProvider.php filament-admin/app/Filament/AvatarProviders/AvatarLocalProvider.php filament-admin/tests/Feature/SinPeticionesATercerosTest.php filament-admin/tests/Feature/DumpHtmlTest.php filament-admin/tests/Pest.php` (`ProbeTest.php` nunca estuvo rastreado: se borra y no se nombra)

## Tarea 2 · Panel: el kit Hefesto UI con la identidad y los colores de Next-IA

**Pasos**
0. `cmp filament-admin/public/vendor/hefesto-ui/filament.css filament-admin/vendor/hefesto/laravel-ui/resources/css/hefesto-ui-filament.css`: el panel sirve la copia
   publicada (`HefestoPanel.php:82`, ignorada por `.gitignore:31`) y los tests leen la fuente. Hoy (10-dic) son idénticas. Si difieren:
   `env -C filament-admin php artisan vendor:publish --tag=hefesto-ui-filament --force` (ruta ignorada, no entra en ningún commit) y anotarlo en el reporte.
1. Crear `filament-admin/public/css/next-ia/tema.css` (versionado). **Todo el contenido de `tema.css` va dentro de un único `@media screen { … }`**:
   los dos bloques de tokens (`:root` y `.dark`) y también todas las reglas por selector (barra lateral, cabecera, `.fi-body`, `.fi-simple-layout`,
   ítem activo, resplandor). Así no pisa el bloque `@media print` del kit (`hefesto-ui-filament.css:576-786`; tokens en `:576-634`, y `html, body, .dark .fi-body…`
   con `!important` en `:647-658`). Fuera de ese `@media screen` solo pueden ir comentarios. Regla: los **valores de custom properties** son hex literales; las
   **reglas por selector** copian el selector exacto del kit y llevan `!important` donde el original lo lleva.
   - `:root`, custom properties:
     `--hf-brand-primary:#162038; --hf-brand-dark:#0e1629; --hf-brand-accent:#f97316; --hf-brand-ember:#c2410c; --hf-brand-gold:#06b6d4;`
     `--hf-t-brasa:#f97316; --hf-t-brasa-br:#fb923c; --hf-t-acero:#162038; --hf-t-acero-d:#0e1629; --hf-t-oro:#06b6d4; --hf-t-oro-br:#22d3ee;`
     `--hf-t-ember:#c2410c; --hf-t-cielo:#22d3ee; --hf-t-sb-txt:#f8fafc; --hf-t-sb-mut:#cbd5e1;`
     `--hf-accent:#c2410c; --hf-accent-strong:#9a3412; --hf-accent-soft:#ffedd5; --hf-on-accent:#ffffff; --hf-focus:#0e7490;`
     (Así las dos franjas usan los mismos tres colores: ember `#c2410c`, centro `#162038`, oro `#06b6d4`.)
   - `.dark`, custom properties: `--hf-accent:#f97316; --hf-accent-strong:#fb923c; --hf-accent-soft:#431407; --hf-on-accent:#0e1629; --hf-focus:#06b6d4;`
     y siempre `--hf-bg:#0e1629; --hf-surface:#162038;` (el bloque `.dark` del kit está en `:141-200` y los define en `:151-152`).
   - `:root` añade `--hf-bg:#f8fafc;` (el kit usa `#eff6fc` en `:33`).
   - Reglas por selector: las de `:203-212` (barra lateral y cabecera) con `background: linear-gradient(180deg, #162038, #0e1629) !important;`;
     las de `:236-244` (ítem activo) con el mismo valor del kit cambiando `rgba(254,175,132,` por `rgba(249,115,22,` (y `!important` igual que el kit);
     las de `:214` y `:253` (resplandor) con el mismo cambio de `rgba`; en el ítem activo (`:237`) también `rgba(234,176,44,` → `rgba(6,182,212,`;
     `.fi-sidebar-header` (`:211`): `box-shadow` con `rgba(249,115,22,.55)` en vez de `rgba(254,175,132,.55)`; los `border-*` con `#23374f`, `#19293c`,
     `#182638` (`:205`, `:209-210`) → `#0e1629`; `.fi-body` (`:272`) y `.fi-simple-layout` (`:397`, login) con `#f8fafc`. Todas con `!important` donde el kit lo lleva.
     Leer las líneas reales del archivo del kit antes de escribir; si los números cambiaron, buscar por selector.
2. `AdminPanelProvider.php`: añadir `use Filament\View\PanelsRenderHook;` y, después de `->plugin(HefestoPanel…)`:
   `->renderHook(PanelsRenderHook::STYLES_AFTER, fn (): string => '<link rel="stylesheet" href="'.e(asset('css/next-ia/tema.css').'?v='.filemtime(public_path('css/next-ia/tema.css'))).'">')`.
   (`asset_versionado` no existe en `filament-admin/app`; solo el kit lo consulta con `function_exists`, `HefestoPanel.php:135`. El `?v=filemtime` invalida la caché.)
3. `env -C filament-admin php artisan vendor:publish --tag=hefesto-ui-config`; en `filament-admin/config/hefesto-ui.php` poner los literales
   `'name' => 'Next-IA'` y `'logo' => 'img/next-ia-monograma.svg'` (sin `env()`). Copiar `astro-front/public/favicon.svg` a
   `filament-admin/public/img/next-ia-monograma.svg`.
4. No tocar `CuposFundadores` ni `colors()`.

**Tests de aceptación** (`filament-admin/tests/Feature/TemaNextIaTest.php`; todos rojos hoy). Ayudantes en el test:
Todas las funciones globales del archivo llevan prefijo `tema` (`temaReglas`, `temaNormalizar`, `temaContraste`, `temaResolver`, …): Pest carga todo
`tests/Feature` en el mismo proceso y `SinPeticionesATercerosTest.php` ya declara funciones globales; ningún otro archivo de `tests/` puede declarar esos nombres.
`temaReglas(css, origen)`: analizador por **profundidad de llaves** (no regex `selector{cuerpo}`), que todos los tests (4, 5, 7, 8, 9b) y `temaResolver()` usan:
- quita los comentarios `/*…*/` antes de nada;
- ignora por completo los bloques `@keyframes` (`:382`), `@page` (`:571`), `@media print` (`:576-786`) y `@media (prefers-reduced-motion…)` (`:135-137`, `:391`);
- del kit lee solo las reglas de **nivel superior**; de `tema.css`, solo las reglas **directas** dentro de su único `@media screen`;
- el `:root` del kit es únicamente el bloque de nivel superior (`:7-125`), nunca el `:root` de reduced-motion;
- compara selectores normalizados: espacios colapsados a uno y sin espacios alrededor de las comas; la lista de selectores entera es una unidad (no se parte).
`temaContraste(a,b)` (fórmula WCAG en PHP puro) y `temaResolver(token, bloque)`: fusiona las custom properties del bloque (`:root` o `.dark`) del kit
(`base_path('vendor/hefesto/laravel-ui/resources/css/hefesto-ui-filament.css')`) con las del mismo bloque de `tema.css` (gana `tema.css`),
resuelve `var(--x)` de forma recursiva y falla con mensaje claro si llega a algo que no es hex. Reproduce la cascada real: los cuatro bloques
tienen especificidad 0,1,0 y aplican al mismo `<html>`, y `tema.css` se carga después del kit. Por eso:
- `temaResolver(token, ':root')` usa el mapa fusionado kit `:root` ← tema `:root` (gana el de la derecha);
- `temaResolver(token, '.dark')` usa el mapa fusionado kit `:root` ← kit `.dark` ← tema `:root` ← tema `.dark` (gana el último que declara el token).
Los `var()` se resuelven **sobre ese mapa ya fusionado** (el kit usa `var(--hf-t-cielo)` dentro de `.dark`, `:168,175`).
Los bloques de `tema.css` se leen dentro de `@media screen`; los del kit, fuera de `@media print`.
1. HTML de `/admin` (usuario admin): existe `<link … css/next-ia/tema.css…>` y su posición es mayor que la del `<link>` que contiene `vendor/hefesto-ui/filament.css`.
2. En `tema.css` (`:root`): cada `--hf-brand-*` es un hex de `{#0e1629,#162038,#f97316,#c2410c,#06b6d4,#0e7490,#f8fafc,#94a3b8}`; ningún
   `--hf-t-*` vale `#feaf84`, `#44566c`, `#eab02c`, `#dd7f4b`, `#91c5f3`, `#22364e` ni `#293d59`.
3. Franjas iguales: `temaResolver(--hf-brand-ember)==temaResolver(--hf-t-ember)`, `temaResolver(--hf-brand-primary)==temaResolver(--hf-t-acero)`,
   `temaResolver(--hf-brand-gold)==temaResolver(--hf-t-oro)`.
4. `!important`: toda regla de `tema.css` cuyo selector exista en el kit con `!important` en la misma propiedad, también lo lleva; y
   `tema.css` no contiene `rgba(254,175,132` ni `#293d59`.
5. Contraste (valores resueltos; nada hardcodeado en el test). Tonos del degradado: tomar la regla de `tema.css` cuyo selector, normalizando espacios,
   normalizado es igual a `normalizar('.fi-sidebar, .fi-sidebar-nav')` (misma normalización de `temaReglas`; falla con mensaje claro si no existe), y extraer los hex (`#rgb` o `#rrggbb`) de su declaración `background`. El test falla si hay menos de 2 hex
   o si el valor contiene `var(`. «Tono más claro» = el hex de **mayor** luminancia relativa WCAG; «tono más oscuro» = el de **menor**:
   | bloque | texto / indicador | fondo | mínimo |
   |---|---|---|---|
   | `:root` | `--hf-t-sb-txt` | tono más claro del degradado | 4,5 |
   | `:root` | `--hf-t-sb-mut` | tono más claro del degradado | 4,5 |
   | `:root` | `--hf-t-cielo` | tono más claro del degradado | 3 |
   | `:root` | `--hf-on-accent` | `--hf-accent` | 4,5 |
   | `:root` | `--hf-accent` | `#ffffff` | 4,5 |
   | `:root` | `--hf-focus` | `#ffffff` | 3 |
   | `:root` | `--hf-focus` | `--hf-surface-3` | 3 |
   | `:root` | `--hf-brand-accent` | `--hf-brand-dark` | 4,5 |
   | `:root` | `--hf-t-oro-br` (rótulo de grupo, `:218`) | tono más claro del degradado | 4,5 |
   | `:root` | `#3a2a05` (contador, `:246`) | `--hf-t-oro` | 4,5 |
   | `:root` | `--hf-t-sb-txt` | tono más oscuro del degradado | 4,5 |
   | `.dark` | `--hf-on-accent` | `--hf-accent` | 4,5 |
   | `.dark` | `--hf-accent` | `temaResolver(--hf-surface, .dark)` | 4,5 |
   | `.dark` | `--hf-focus` | `temaResolver(--hf-surface, .dark)` | 3 |
6. Config: `$cfg = require base_path('config/hefesto-ui.php'); expect($cfg['brand']['name'])->toBe('Next-IA'); expect($cfg['brand']['logo'])->toBe('img/next-ia-monograma.svg');`
   y en el texto del archivo la regex `/'name'\s*=>\s*env\(/` y la equivalente para `logo` no tienen coincidencias.
7. Media queries: `tema.css`, quitados los comentarios, consiste en un único `@media screen { … }` y nada más (ninguna regla ni declaración fuera de él);
   no hay `@media print`. `temaResolver()` lee los
   bloques de `tema.css` dentro de `@media screen` y los del kit fuera de `@media print`.
8. Restos: por cada regla del kit (fuera de `@media print`) cuya declaración contenga `rgba(254,175,132`, `rgba(234,176,44`, `#293d59`, `#23374f`,
   `#19293c`, `#1b2c3e`, `#151f2f`, `#182638` o `#eff6fc`, `tema.css` tiene una regla con el mismo selector y la misma propiedad (con `!important` si el
   kit lo lleva) y sin esos valores. Una regla de `tema.css` dentro de `@media screen` cuenta como «la misma regla» (p. ej. el `:root` del kit con `#eff6fc` en `:33`).
9b. Cascada oscura: todo token `--hf-*` que esté declarado en el `:root` de `tema.css` **y** en el `.dark` del kit está redeclarado en el `.dark` de `tema.css`
   (si no, en oscuro ganaría el valor claro de `tema` `:root` sobre el `.dark` del kit, p. ej. `--hf-on-accent:#ffffff` sobre `#f97316`).
9. GET `/admin` sin tocar la config: extraer con regex el bloque `<div class="hf-sidebar-foot">…</div>`; su `<b>` vale exactamente `Next-IA`,
   contiene `src="…/img/next-ia-monograma.svg"` y no contiene `Hefesto`.

**Verificación:** `env -C filament-admin php artisan config:clear && env -C filament-admin php artisan test --compact && env -C filament-admin vendor/bin/phpstan analyse --no-progress --memory-limit=1G`
(igual que `composer test`/`composer stan`, `composer.json:64-68`: sin `config:clear`, una config cacheada ignora `DB_DATABASE=:memory:` de `phpunit.xml:28` y `RefreshDatabase` (`tests/Pest.php:22`) vaciaría `database/database.sqlite`)
**Commit:** `feat(panel): el kit Hefesto UI lleva la identidad y la paleta de Next-IA`
`-- filament-admin/public/css/next-ia/tema.css filament-admin/config/hefesto-ui.php filament-admin/public/img/next-ia-monograma.svg filament-admin/app/Providers/Filament/AdminPanelProvider.php filament-admin/tests/Feature/TemaNextIaTest.php`

## Tarea final

`verificar.sh nextia-panel final '<cmd>'`, una vez por comando: `env -C filament-admin php artisan config:clear && env -C filament-admin php artisan test --compact` ·
`env -C filament-admin vendor/bin/phpstan analyse --no-progress --memory-limit=1G` ·
`red-team-fuzzer filament-admin/app filament-admin/config filament-admin/public/css/next-ia filament-admin/tests` ·
`universal-pattern-detector --with-semgrep filament-admin/app filament-admin/config filament-admin/public/css/next-ia filament-admin/tests`
(nunca sobre `vendor/` ni `node_modules/`). Un hallazgo alto en un archivo que este plan **no** tocó se reporta, pero no bloquea; en uno que sí tocó, se corrige.

**Capturas del panel** (`/admin` y `/admin/login`, escritorio 1440×900 y móvil 390×844, claro y oscuro) en `filament-admin/docs/capturas/`, con playwright.
Entorno aislado, nunca la BD del `.env`. **Los pasos 1 a 7 van en un único script `$(mktemp -d)/capturas.sh`, fuera del repo, que se ejecuta con una sola
llamada a `bash`** (cada llamada a la herramienta Bash del constructor abre un shell nuevo: las variables exportadas y el PID no sobreviven entre llamadas).
El script empieza con `set -euo pipefail`, genera `PANEL_PASS` por dentro, elige `PUERTO` libre **antes del paso 1**, y tras lanzar el servidor hace
`trap 'kill "$PID" 2>/dev/null; rm -f "$DB_DATABASE"' EXIT`. Lanza el script de Playwright como proceso hijo.
1. `export DB_CONNECTION=sqlite DB_URL= DB_DATABASE="$(mktemp --suffix=.sqlite)" CACHE_STORE=array SESSION_DRIVER=file QUEUE_CONNECTION=sync PANEL_PASS="$(openssl rand -base64 24)" APP_URL="http://127.0.0.1:$PUERTO" ASSET_URL= SESSION_SECURE_COOKIE=false`.
   (`DB_URL=` vacío porque la conexión sqlite lo lee y manda sobre `DB_DATABASE`, `config/database.php:37`; `APP_URL` del `.env.example:5` es `localhost:8000`
   y rompería 5d; con `SESSION_SECURE_COOKIE=true` el login por HTTP no persiste.)
1b. `env -C filament-admin php artisan config:clear` (con la config cacheada, las `DB_*` exportadas no se leen). Después, guardia:
   antes de migrar, `[ "$(env -C filament-admin php artisan tinker --execute='echo config("database.connections.sqlite.database");')" = "$DB_DATABASE" ] && [ -z "$(env -C filament-admin php artisan tinker --execute='echo (string) config("database.connections.sqlite.url");')" ] || exit 1`.
   (Comprobar solo `database.default = sqlite` no basta: el panel ya usa SQLite por defecto, `config/database.php:20`, y `database/database.sqlite` existe.)
2. `env -C filament-admin php artisan migrate --force && env -C filament-admin php artisan db:seed --class=RolesPermisosSeeder --force && env -C filament-admin php artisan db:seed --class=PostulantesDemoSeeder --force`.
   **Nunca** `--seed` ni `db:seed` sin `--class`: `DatabaseSeeder.php:24` llama a `AdminUserSeeder`, que crea la cuenta real con la contraseña del `.env`.
3. `env -C filament-admin php artisan tinker --execute='$u=\App\Models\User::create(["name"=>"Capturas","email"=>"capturas@example.test","password"=>getenv("PANEL_PASS")]); $u->syncRoles([\App\Permissions\Permisos::ROL_ADMIN]);'`
   (igual que `app/Console/Commands/CrearAdmin.php:48`).
4. Servir en segundo plano, con las variables del paso 1 exportadas y el directorio de trabajo en `public/` (`server.php:3` usa `getcwd()` y hace
   `require_once $publicPath.'/index.php'` en `:23`):
   `env -C filament-admin/public php -S 127.0.0.1:<puerto libre> ../vendor/laravel/framework/src/Illuminate/Foundation/resources/server.php`.
5. Script de Playwright: vive en `$(mktemp -d)`, **fuera del repo**, y no instala nada. Corrección a la crítica (falso con evidencia): `astro-front/node_modules`
   **no** tiene `playwright` ni `@playwright/*` (`ls` falla). Hay copias en la caché de npx (`~/.npm/_npx/*/node_modules/playwright`, 1.61.1–1.66.0-alpha) y
   Chromium en `~/.cache/ms-playwright`. El script carga Playwright con el mismo procedimiento que `astro-front/scripts/verificar-visual.mjs:218-275`
   (`resolverPlaywright`: `PLAYWRIGHT_MODULE` o caché de npx, vía `createRequire`), sin `npm install`. Entra con `capturas@example.test` y
   `process.env.PANEL_PASS` (la contraseña nunca se escribe en un archivo ni se imprime). Formulario de `/admin/login` (`statePath('data')`,
   `vendor/filament/filament/src/Auth/Pages/Login.php:311,403,413`): llenar `input[type="email"]` y `input[type="password"]` y pulsar `button[type="submit"]`
   (selectores por tipo, no por etiqueta: el texto depende de `APP_LOCALE`, `config/app.php:81`). Si un selector no aparece en 10 s, salir ≠ 0 sin capturar.
5b. Modo oscuro: `page.addInitScript(() => localStorage.setItem('filament:theme:mode', 'dark'))` antes de navegar. Segunda corrección a la crítica: la clave
   no es `theme` sino `filament:theme:mode` (`vendor/filament/filament/resources/views/components/layout/base.blade.php:104,108,114`); el panel arranca en
   `ThemeMode::Light` (`AdminPanelProvider.php:51`) y no desactiva el modo oscuro. Claro: `localStorage.setItem('filament:theme:mode', 'light')`.
5c. `/admin/login` se captura antes del login (contexto sin sesión); `/admin`, después. Nombres fijos en `filament-admin/docs/capturas/`:
   `{admin|login}-{escritorio|movil}-{claro|oscuro}.png`, **8 archivos**; si falta alguno, no hay commit.
5d. Comprobaciones en el navegador (el script de Playwright sale ≠ 0 si alguna falla, y entonces no hay commit):
   - la respuesta de `css/next-ia/tema.css` es 200;
   - en `/admin`, `getComputedStyle(document.querySelector('.fi-sidebar')).backgroundImage` contiene `rgb(22, 32, 56)` y no contiene `rgb(41, 61, 89)`;
   - en claro, `getComputedStyle(document.querySelector('.fi-body')).backgroundColor === 'rgb(248, 250, 252)'`; en oscuro, `'rgb(14, 22, 41)'`
     (en oscuro gana `.dark .fi-body { background-color: var(--hf-bg) !important }` del kit, `:427`, especificidad 0,2,0, con `--hf-bg:#0e1629` de `tema.css`);
   - `page.on('request')`: para cada petición cuyo `new URL(req.url()).protocol` sea `http:` o `https:`, `hostname === '127.0.0.1'` (ui-avatars u otro
     tercero = fallo); los demás protocolos (`data:`, `blob:`, `about:`) se ignoran.
6. Tras enviar el login: `page.url()` termina en `/admin` (no en `/admin/login`) y ya no hay `input[type="password"]` en la página; si no, salir ≠ 0.
   La cuenta `capturas@example.test` solo existe en la BD temporal, así que entrar con ella prueba que el servidor usa esa BD (junto con la guardia de 1b).
   (No se usa el `mtime` de la BD: el login solo lee, la sesión va a archivo y la caché a memoria, así que SQLite no cambiaría el archivo.)
7. Al terminar: matar el servidor por PID y borrar `$DB_DATABASE` (lo hace el `trap`). El script imprime `DB_DATABASE` y `PUERTO` (no la contraseña).
8. Cierre comprobable, registrado con `verificar.sh nextia-panel final` (con los valores impresos en 7): `test ! -e "<DB_DATABASE>"` y
   `! ss -ltn | grep -q ":<PUERTO> "`.

Commit `docs(panel): capturas del panel con la identidad Next-IA` `-- filament-admin/docs/capturas` (con `git add -- filament-admin/docs/capturas` antes;
antes del commit, `ls filament-admin/docs/capturas/*.png | wc -l` debe dar 8 con los nombres de 5c).
`git status --porcelain -- filament-admin` vacío al final (salvo ignorados).

## Fuera de alcance

`astro-front/` (va en `nextia-completar`), el repo `hefesto-laravel-ui`, push/PR/merge/despliegue, `CuposFundadores`, `colors()`, el modelo de datos del panel.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica de Opus (el máximo que autorizó César). Las 3 objeciones de la ronda 5 eran de datos o seguridad, no menores:
la guardia de la BD de capturas no distinguía la BD real de desarrollo (`DB_URL`, `database.sqlite`), faltaba fijar `APP_URL` y `SESSION_SECURE_COOKIE`,
y la verificación no hacía `config:clear` (`RefreshDatabase` podía vaciar `database/database.sqlite`) ni usaba `--memory-limit=1G`. **Las tres están aplicadas
en v9** (Tarea final, pasos 1 y 1b; comandos de verificación de las Tareas 1 y 2 y de la final), con las citas verificadas en `filament-admin/`. No queda ninguna
objeción abierta. Lo único sin crítica es el texto de esas tres correcciones, que es mecánico (variables de entorno y comandos copiados de `composer.json`).
Se sella con `ARQ_CRITICA_PLAN=0` porque una sexta ronda excede lo autorizado.

PLAN_LISTO
