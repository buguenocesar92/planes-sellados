# Recetario del kit hefesto-laravel-ui (HTML estático)

Fuente: `origin/develop` @ 3a36de6 de `/home/cesar/Dev/personal/hefesto-laravel-ui` (no el working tree, que está en `plan/hefesto-laravel-ui`).
Vistas: `resources/views/components/<nombre>.blade.php`. Tokens: `resources/css/hefesto-ui.css`.

Convenciones de este archivo:
- El bloque `html` es lo que el componente emite, con el `style` en línea ya resuelto. Se quitaron los atributos de Alpine/Livewire (`x-data`, `@click`, `:class`, `wire:*`); donde cambian el aspecto se indica.
- El bloque `css` es el `<style>` del `@once` del componente, literal, sin comentarios y con `@@media` → `@media`. Cada bloque se pega UNA vez por página.
- `.hf-sr` (solo lector de pantalla) y `.hf-num` se repiten en varios componentes a propósito (DESIGN §7); basta declararlas una vez.
- El kit no carga fuentes: `hefesto-ui.css` no trae `@font-face` ni `@import`. Las familias son `'DM Sans'`/`'DM Mono'` (claro) e `'IBM Plex Sans'`/`'IBM Plex Mono'` (oscuro), con `system-ui`/`ui-monospace` de respaldo.

## Tokens (resources/css/hefesto-ui.css)

```css
[x-cloak] { display: none !important; }

/* Marca: invariantes, iguales en claro y oscuro */
:root {
    --hf-brand-primary: #44566c;
    --hf-brand-dark: #223b59;
    --hf-brand-accent: #feaf84;
    --hf-brand-ember: #dd7f4b;
    --hf-brand-gold: #eab02c;
}

/* Claro (por omisión) */
:root {
    --hf-bg: #f5f6f8;
    --hf-surface: #ffffff;
    --hf-surface-2: #f5f6f8;
    --hf-surface-3: #eceef2;
    --hf-panel: #ffffff;
    --hf-text: #1a1d24;
    --hf-muted: #5a6070;
    --hf-hint: #656c79;
    --hf-border: #e0e3ea;
    --hf-border-2: #c8ccd6;
    --hf-field-border: #7b849c;
    --hf-field-border-error: var(--hf-danger-fg);
    --hf-overlay-border: #7b849c;
    --hf-scrim: #0a0e14;
    --hf-accent: #0f766e;
    --hf-accent-strong: #115e59;
    --hf-accent-soft: #f0fdfa;
    --hf-on-accent: #ffffff;
    --hf-ok-fg: #0f7a5a;
    --hf-ok-bg: #e2f5ee;
    --hf-ok-border: #0f7a5a;
    --hf-warn-fg: #8a5a00;
    --hf-warn-bg: #fef3dc;
    --hf-warn-border: #8a5a00;
    --hf-danger-fg: #b03030;
    --hf-on-danger: #ffffff;
    --hf-danger-bg: #fdeaea;
    --hf-danger-border: #b03030;
    --hf-info-fg: #1f5fb0;
    --hf-info-bg: #e6effb;
    --hf-info-border: #1f5fb0;
    --hf-radius: 10px;
    --hf-radius-lg: 14px;
    --hf-radius-sm: 7px;
    --hf-shadow: 0 1px 2px rgba(16, 24, 40, 0.04), 0 2px 8px rgba(16, 24, 40, 0.06);
    --hf-shadow-md: 0 4px 16px rgba(16, 24, 40, 0.10);
    --hf-shadow-lg: 0 12px 32px rgba(16, 24, 40, 0.14);
    --hf-ring: 0 0 0 3px color-mix(in srgb, var(--hf-accent) 30%, transparent);
    --hf-focus: #0f766e;
    --hf-ease: cubic-bezier(0.22, 1, 0.36, 1);
    --hf-dur: 160ms;
    --hf-dur-slow: 600ms;
    --hf-font-sans: 'DM Sans', system-ui, sans-serif;
    --hf-font-mono: 'DM Mono', ui-monospace, monospace;
    --hf-topbar-h: 56px;
    --hf-glow: none;
    --hf-logo-plate: #ffffff;
    --hf-logo-plate-fg: #0b0f14;
}

/* Oscuro: se aplica con [data-hf-theme="dark"], [data-theme="dark"], .dark
   y con @media screen and (prefers-color-scheme: dark) sobre
   :root:not([data-hf-theme="light"]):not([data-theme="light"]):not(.light).
   Radios, easing y duraciones NO cambian. */
[data-hf-theme="dark"], [data-theme="dark"], .dark {
    --hf-bg: #0b0f14;
    --hf-surface: #111620;
    --hf-surface-2: #181e2a;
    --hf-surface-3: #1c2333;
    --hf-panel: #1c2333;
    --hf-text: #e2e8f4;
    --hf-muted: #7a8ba8;
    --hf-hint: #7c8daa;
    --hf-border: #2a3347;
    --hf-border-2: #3a4560;
    --hf-field-border: #5f719d;
    --hf-field-border-error: var(--hf-danger-fg);
    --hf-overlay-border: #5f719d;
    --hf-scrim: #0a0e14;
    --hf-accent: #f59e0b;
    --hf-accent-strong: #d97706;
    --hf-accent-soft: #2d1d00;
    --hf-on-accent: #0b0f14;
    --hf-ok-fg: #22c55e;
    --hf-ok-bg: #0d2d1a;
    --hf-ok-border: #166534;
    --hf-warn-fg: #f59e0b;
    --hf-warn-bg: #2d1d00;
    --hf-warn-border: #92400e;
    --hf-danger-fg: #ef4444;
    --hf-on-danger: #0b0f14;
    --hf-danger-bg: #2d0d0d;
    --hf-danger-border: #991b1b;
    --hf-info-fg: #3b82f6;
    --hf-info-bg: #0d1a2d;
    --hf-info-border: #1e3a5f;
    --hf-shadow: 0 1px 2px rgba(0, 0, 0, 0.3), 0 2px 8px rgba(0, 0, 0, 0.35);
    --hf-shadow-md: 0 8px 24px rgba(0, 0, 0, 0.45);
    --hf-shadow-lg: 0 16px 40px rgba(0, 0, 0, 0.55);
    --hf-ring: 0 0 0 3px color-mix(in srgb, var(--hf-accent) 35%, transparent);
    --hf-focus: #f59e0b;
    --hf-font-sans: 'IBM Plex Sans', system-ui, sans-serif;
    --hf-font-mono: 'IBM Plex Mono', ui-monospace, monospace;
    --hf-topbar-h: 52px;
    --hf-glow: 0 0 6px currentColor;
    --hf-logo-plate: #cecfd0;
    --hf-logo-plate-fg: #0b0f14;
}

@media (prefers-reduced-motion: reduce) {
    :root { --hf-dur: 0ms; --hf-dur-slow: 0ms; }
}
```

## button

Props: `variant` primary|ghost|subtle|danger (def. primary) · `size` sm|md|lg (def. md) · `href` (rinde `<a>`) · `icon` (HTML crudo antes del texto) · `disabled` · `loading`.

| size | padding | font-size |
|---|---|---|
| sm | `6px 12px` | `12.5px` |
| md | `9px 16px` | `13.5px` |
| lg | `11px 20px` | `15px` |

| variant | background | color | border-color | hover (solo `@media (hover:hover)`) |
|---|---|---|---|---|
| primary | `--hf-accent` | `--hf-on-accent` | transparent | bg `--hf-accent-strong` + `--hf-shadow` |
| ghost | transparent | `--hf-text` | `--hf-border` | bg `--hf-surface-2`, borde `--hf-border-2` |
| subtle | `--hf-surface-2` | `--hf-text` | transparent | bg `--hf-surface-3` |
| danger | `--hf-danger-bg` | `--hf-danger-fg` | `--hf-danger-border` | bg `--hf-danger-fg`, color `--hf-on-danger` |
| disabled / `.hf-btn--inactivo` | `--hf-surface-3` | `--hf-muted` | (la de la variante) | sin sombra, `cursor:not-allowed` |

Sin alto fijo: el alto sale de `line-height:1` + padding + borde 1px (md ≈ 13.5 + 18 + 2 = 33.5px). Ícono: 15×15, gap 7px.

```html
<!-- md primary, con ícono. Para otra variante cambia la clase hf-btn--*; para otro tamaño, el final del style (tabla). -->
<button type="button" class="hf-btn hf-btn--primary" style="display:inline-flex;align-items:center;justify-content:center;gap:7px;font-family:var(--hf-font-sans);font-weight:600;line-height:1;cursor:pointer;border-radius:var(--hf-radius-sm);border:1px solid transparent;text-decoration:none;transition:background var(--hf-dur) var(--hf-ease),border-color var(--hf-dur) var(--hf-ease),transform var(--hf-dur) var(--hf-ease),box-shadow var(--hf-dur) var(--hf-ease);padding:9px 16px;font-size:13.5px;">
    <span class="hf-btn__icon" aria-hidden="true"><svg>…</svg></span>
    Guardar
</button>

<!-- con href: mismo style, etiqueta <a href="…" class="hf-btn hf-btn--ghost" style="…"> (sin type) -->

<!-- disabled: -->
<button type="button" class="hf-btn hf-btn--primary hf-btn--inactivo" aria-disabled="true" disabled style="…mismo…">Guardar</button>

<!-- loading: lo de disabled + aria-busy="true" y el spinner como primer hijo -->
<button type="button" class="hf-btn hf-btn--primary hf-btn--inactivo" aria-disabled="true" disabled aria-busy="true" style="…mismo…"><span class="hf-btn__spinner" aria-hidden="true"></span>Guardando</button>
```

```css
.hf-btn:focus-visible { outline: 3px solid var(--hf-focus, var(--hf-accent, #767676)); outline-offset: 2px; box-shadow: var(--hf-ring); }
.hf-btn:active { transform: translateY(1px); }
.hf-btn__icon { display: inline-flex; }
.hf-btn__icon svg { width: 15px; height: 15px; }
.hf-btn--primary { background: var(--hf-accent); color: var(--hf-on-accent); }
.hf-btn--ghost { background: transparent; color: var(--hf-text); border-color: var(--hf-border); }
.hf-btn--subtle { background: var(--hf-surface-2); color: var(--hf-text); }
.hf-btn--danger { background: var(--hf-danger-bg); color: var(--hf-danger-fg); border-color: var(--hf-danger-border); }
@media (hover: hover) {
    .hf-btn--primary:hover { background: var(--hf-accent-strong); box-shadow: var(--hf-shadow); }
    .hf-btn--ghost:hover { background: var(--hf-surface-2); border-color: var(--hf-border-2); }
    .hf-btn--subtle:hover { background: var(--hf-surface-3); }
    .hf-btn--danger:hover { background: var(--hf-danger-fg); color: var(--hf-on-danger); }
}
.hf-btn:disabled, .hf-btn.hf-btn--inactivo { cursor: not-allowed !important; background: var(--hf-surface-3); color: var(--hf-muted); box-shadow: none; transform: none; }
.hf-btn--cargando { cursor: progress !important; }
a.hf-btn.hf-btn--inactivo { pointer-events: none; }
.hf-btn__spinner { display: none; flex: none; width: 1em; height: 1em; border: 2px solid currentColor; border-right-color: transparent; border-radius: 50%; }
.hf-btn[aria-busy="true"] .hf-btn__spinner, .hf-btn--cargando .hf-btn__spinner { display: inline-block; animation: hf-btn-giro var(--hf-dur-slow, 600ms) linear infinite; }
@keyframes hf-btn-giro { to { transform: rotate(360deg); } }
@media (forced-colors: active) {
    .hf-btn:disabled, .hf-btn.hf-btn--inactivo { color: GrayText; border-color: GrayText; }
}
@media (prefers-reduced-motion: reduce) {
    .hf-btn[aria-busy="true"] .hf-btn__spinner, .hf-btn--cargando .hf-btn__spinner { animation: none; }
}
```

## card

Props: `title`, `subtitle`, `flush` (sin padding interno); slot `actions`. El `<header>` solo existe si hay `title` o `actions`.

```html
<section class="hf-card" style="background:var(--hf-surface);border:1px solid var(--hf-border);border-radius:var(--hf-radius-lg);box-shadow:var(--hf-shadow);overflow:hidden;transition:box-shadow var(--hf-dur) var(--hf-ease);">
    <header style="display:flex;align-items:center;justify-content:space-between;gap:12px;padding:14px 18px;border-bottom:1px solid var(--hf-border);">
        <div style="min-width:0;">
            <h3 style="margin:0;font-family:var(--hf-font-sans);font-size:14px;font-weight:700;color:var(--hf-text);">Título</h3>
            <p style="margin:2px 0 0;font-size:12px;color:var(--hf-muted);">Subtítulo</p>
        </div>
        <div style="display:flex;gap:8px;flex-shrink:0;"><!-- slot actions --></div>
    </header>
    <div style="padding:18px;"><!-- slot; con flush: style="" --></div>
</section>
```

```css
.hf-card:hover { box-shadow: var(--hf-shadow-md); }
```

## badge

Props: `tone` neutral|ok|warn|danger|info (def. neutral) · `dot` (def. true). Sin bloque de estilos.

| tone | color (fg) y punto | background | border |
|---|---|---|---|
| neutral | `var(--hf-muted)` | `var(--hf-surface-3)` | `var(--hf-border)` |
| ok | `var(--hf-ok-fg)` | `var(--hf-ok-bg)` | `var(--hf-ok-border)` |
| warn | `var(--hf-warn-fg)` | `var(--hf-warn-bg)` | `var(--hf-warn-border)` |
| danger | `var(--hf-danger-fg)` | `var(--hf-danger-bg)` | `var(--hf-danger-border)` |
| info | `var(--hf-info-fg)` | `var(--hf-info-bg)` | `var(--hf-info-border)` |

```html
<span style="display:inline-flex;align-items:center;gap:6px;padding:3px 9px;font-family:var(--hf-font-mono);font-size:11px;font-weight:600;line-height:1;letter-spacing:.02em;border-radius:999px;color:var(--hf-ok-fg);background:var(--hf-ok-bg);border:1px solid var(--hf-ok-border);">
    <span aria-hidden="true" style="width:6px;height:6px;border-radius:50%;background:var(--hf-ok-fg);box-shadow:var(--hf-glow);"></span>
    Al día
</span>
```

```css
/* sin bloque de estilos */
```

## alert

Props: `tone` info|ok|warn|danger (def. info) · `title` · `icon` (nombre del catálogo ok|warn|danger|info, o slot con SVG propio) · `role` (sin valor por omisión). Sin bloque de estilos.

| tone | fg (ícono, título y cuerpo) | background | border |
|---|---|---|---|
| ok | `var(--hf-ok-fg)` | `var(--hf-ok-bg)` | `var(--hf-ok-border)` |
| warn | `var(--hf-warn-fg)` | `var(--hf-warn-bg)` | `var(--hf-warn-border)` |
| danger | `var(--hf-danger-fg)` | `var(--hf-danger-bg)` | `var(--hf-danger-border)` |
| info | `var(--hf-info-fg)` | `var(--hf-info-bg)` | `var(--hf-info-border)` |

Glifo por tono (16×16, viewBox 20, stroke 1.8): ver «Íconos propios del kit» → alert-ok / alert-warn / alert-danger / alert-info.

```html
<div style="display:flex;gap:11px;padding:12px 14px;border-radius:var(--hf-radius);background:var(--hf-warn-bg);border:1px solid var(--hf-warn-border);border-left-width:3px;color:var(--hf-text);font-family:var(--hf-font-sans);font-size:13px;line-height:1.5;">
    <span class="hf-alert__icono" aria-hidden="true" style="flex-shrink:0;width:16px;height:16px;margin-top:1px;color:var(--hf-warn-fg);"><svg viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="1.8" width="16" height="16"><path d="M10 3.2L18 17H2L10 3.2z" stroke-linejoin="round"/><path d="M10 8.2v4M10 14.4v.2" stroke-linecap="round"/></svg></span>
    <div style="min-width:0;">
        <div class="hf-alert__titulo" style="font-weight:700;color:var(--hf-warn-fg);margin-bottom:2px;">Título</div>
        <div class="hf-alert__cuerpo" style="color:var(--hf-warn-fg);">Texto del aviso.</div>
    </div>
</div>
```

```css
/* sin bloque de estilos */
```

## kpi

Props: `value`, `label`, `tone` neutral|ok|warn|danger|info, `hint`. Sin bloque de estilos.
`$accent` (franja izquierda y cifra): neutral `var(--hf-text)` · ok `var(--hf-ok-fg)` · warn `var(--hf-warn-fg)` · danger `var(--hf-danger-fg)` · info `var(--hf-info-fg)`.

```html
<div style="position:relative;padding:16px 18px;background:var(--hf-surface);border:1px solid var(--hf-border);border-radius:var(--hf-radius);box-shadow:var(--hf-shadow);min-width:130px;">
    <span aria-hidden="true" style="position:absolute;left:0;top:10px;bottom:10px;width:3px;border-radius:0 2px 2px 0;background:var(--hf-danger-fg);"></span>
    <div style="font-family:var(--hf-font-mono);font-variant-numeric:tabular-nums;font-size:28px;font-weight:700;line-height:1.05;color:var(--hf-danger-fg);padding-left:8px;">37</div>
    <div style="margin-top:4px;padding-left:8px;font-family:var(--hf-font-sans);font-size:12px;font-weight:500;color:var(--hf-muted);text-transform:uppercase;letter-spacing:.04em;">Morosas</div>
    <div style="margin-top:2px;padding-left:8px;font-size:11px;color:var(--hf-hint);">hint opcional</div>
</div>
```

```css
/* sin bloque de estilos */
```

## stat

Props: `value`, `label`, `tone` (mismo mapa `$accent` que kpi), `delta`, `deltaDir` up|down|null, `spark` (serie), `hint`.
Color de la variación: up `var(--hf-ok-fg)` · down `var(--hf-danger-fg)` · sin dirección `var(--hf-muted)`. Texto oculto: up «subió », down «bajó ».
Minilínea: viewBox `0 0 100 28`; por punto `x = i/(n-1)*100`, `y = 26 - ((v-min)/(max-min))*24` (2 decimales); `d = "M x0,y0 L x1,y1 L …"`.
`id` del rótulo: `hf-stat-<slug del label>-rotulo`.

```html
<div class="hf-stat" role="group" aria-labelledby="hf-stat-ventas-del-mes-rotulo" style="position:relative;padding:16px 18px;background:var(--hf-surface);border:1px solid var(--hf-border);border-radius:var(--hf-radius);box-shadow:var(--hf-shadow);min-width:170px;transition:box-shadow var(--hf-dur) var(--hf-ease),transform var(--hf-dur) var(--hf-ease);">
    <div style="display:flex;align-items:flex-start;justify-content:space-between;gap:12px;">
        <div style="min-width:0;">
            <div class="hf-num" style="font-size:26px;font-weight:700;line-height:1.05;color:var(--hf-text);">1.284</div>
            <div id="hf-stat-ventas-del-mes-rotulo" style="margin-top:5px;font-size:11px;font-weight:600;color:var(--hf-muted);text-transform:uppercase;letter-spacing:.04em;">Ventas del mes</div>
        </div>
        <span class="hf-stat__delta hf-num" style="color:var(--hf-ok-fg);">
            <svg aria-hidden="true" width="12" height="12" viewBox="0 0 12 12"><path d="M6 1.5 11 10.5H1Z" fill="currentColor"/></svg>
            <span class="hf-stat__sr">subió </span>12 %
        </span>
        <!-- down: <svg aria-hidden="true" width="12" height="12" viewBox="0 0 12 12"><path d="M6 10.5 1 1.5h10Z" fill="currentColor"/></svg> y «bajó » -->
    </div>
    <svg viewBox="0 0 100 28" preserveAspectRatio="none" style="width:100%;height:26px;margin-top:10px;overflow:visible;" aria-hidden="true">
        <path d="M0,26 L25,14 L50,18 L75,8 L100,2 L100,28 L0,28 Z" fill="var(--hf-text)" opacity="0.08" />
        <path d="M0,26 L25,14 L50,18 L75,8 L100,2" fill="none" stroke="var(--hf-text)" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" vector-effect="non-scaling-stroke" />
    </svg>
    <div style="margin-top:6px;font-size:11px;color:var(--hf-hint);">hint opcional</div>
</div>
```

```css
.hf-stat .hf-num { font-family:var(--hf-font-mono); font-variant-numeric:tabular-nums; }
.hf-stat__delta { display:inline-flex; align-items:center; gap:3px; font-size:11.5px; font-weight:600; white-space:nowrap; }
.hf-stat__delta svg { flex:none; }
.hf-stat__sr { position:absolute; width:1px; height:1px; padding:0; margin:-1px; overflow:hidden; clip-path:inset(50%); white-space:nowrap; border:0; }
.hf-stat:hover { box-shadow: var(--hf-shadow-md); transform: translateY(-1px); }
@media (prefers-reduced-motion:reduce) { .hf-stat { transition:none !important; } }
```

## ring

Props: `value`, `max` (100), `size` (96 px), `tone` accent|ok|warn|danger|info (def. accent), `label`, `showValue` (true).
Color: accent `var(--hf-accent)` · ok `var(--hf-ok-fg)` · warn `var(--hf-warn-fg)` · danger `var(--hf-danger-fg)` · info `var(--hf-info-fg)`.
Geometría: `r=42`, `stroke-width=8`, `circ = 2π·42 = 263.89378290154`, `stroke-dashoffset = circ·(1 − pct/100)`. Cifra central: `font-size = round(size/4.5)` px (96 → 21px); el «%» va a `.5em`.

```html
<!-- 64 %, size 96, tone accent: offset = 263.89378290154 × 0.36 = 95.001761844555 -->
<div class="hf-ring" style="display:inline-flex;flex-direction:column;align-items:center;gap:8px;">
    <div role="progressbar" aria-valuenow="64" aria-valuemin="0" aria-valuemax="100" aria-valuetext="64 %" aria-label="Avance" style="position:relative;width:96px;height:96px;">
        <svg aria-hidden="true" focusable="false" viewBox="0 0 100 100" style="width:100%;height:100%;transform:rotate(-90deg);">
            <circle cx="50" cy="50" r="42" fill="none" stroke="var(--hf-surface-3)" stroke-width="8"/>
            <circle class="hf-ring__arco" cx="50" cy="50" r="42" fill="none" stroke="var(--hf-accent)" stroke-width="8" stroke-linecap="round" stroke-dasharray="263.89378290154" stroke-dashoffset="95.001761844555" style="transition:stroke-dashoffset var(--hf-dur-slow, 600ms) var(--hf-ease);"/>
        </svg>
        <div aria-hidden="true" style="position:absolute;inset:0;display:grid;place-items:center;">
            <span style="font-family:var(--hf-font-mono);font-variant-numeric:tabular-nums;font-size:21px;font-weight:700;color:var(--hf-accent);">64<span style="font-size:.5em;">%</span></span>
        </div>
    </div>
    <span aria-hidden="true" style="font-family:var(--hf-font-sans);font-size:12px;font-weight:600;color:var(--hf-muted);text-align:center;">Avance</span>
</div>
```

```css
@media (prefers-reduced-motion:reduce) { .hf-ring__arco { transition:none !important; } }
```

## progress

Props: `value`, `max` (100), `tone` accent|ok|warn|danger|info (mismo mapa de color que ring), `label`, `showValue` (false). La cabecera solo existe si hay `label` o `showValue`. Barra de 7px.

```html
<div>
    <div style="display:flex;justify-content:space-between;align-items:baseline;gap:8px;margin-bottom:6px;">
        <span style="font-family:var(--hf-font-sans);font-size:12px;font-weight:600;color:var(--hf-muted);">Uso del plan</span>
        <span style="font-family:var(--hf-font-mono);font-size:12px;font-variant-numeric:tabular-nums;color:var(--hf-text);">64%</span>
    </div>
    <div role="progressbar" aria-valuenow="64" aria-valuemin="0" aria-valuemax="100" aria-label="Uso del plan" style="height:7px;border-radius:999px;background:var(--hf-surface-3);overflow:hidden;">
        <div class="hf-progress__relleno" style="height:100%;width:64%;border-radius:999px;background:var(--hf-accent);transition:width var(--hf-dur-slow, 600ms) var(--hf-ease);"></div>
    </div>
</div>
```

```css
@media (prefers-reduced-motion:reduce) { .hf-progress__relleno { transition:none !important; } }
```

## chart-donut

Props: `segments` ([label, value, tone? | color?]), `size` (150), `thickness` (18, en unidades del viewBox 100), `total`, `centerLabel`.
Color por tono: accent `var(--hf-accent)` · ok `var(--hf-ok-fg)` · warn `var(--hf-warn-fg)` · danger `var(--hf-danger-fg)` · info `var(--hf-info-fg)` · muted `var(--hf-border-2)`.
Geometría: `r = 50 − thickness/2` (18 → 41), `circ = 2π·r` (41 → 257.61), por segmento `len = circ·valor/suma`, `stroke-dasharray="len (circ−len)"`, `stroke-dashoffset = −(suma de los len anteriores)`, todo a 2 decimales. Cifra central: `font-size = round(size/5.5)` px (150 → 27px). Sin `stroke-linecap` (extremos rectos).

```html
<!-- segmentos 60 / 30 / 10, size 150, thickness 18 → r 41, circ 257.61 -->
<div style="display:inline-flex;align-items:center;gap:20px;flex-wrap:wrap;">
    <div style="position:relative;width:150px;height:150px;flex-shrink:0;">
        <svg aria-hidden="true" focusable="false" viewBox="0 0 100 100" style="width:100%;height:100%;transform:rotate(-90deg);">
            <circle cx="50" cy="50" r="41" fill="none" stroke="var(--hf-surface-3)" stroke-width="18"/>
            <circle class="hf-donut__arco" cx="50" cy="50" r="41" fill="none" stroke="var(--hf-ok-fg)" stroke-width="18" stroke-dasharray="154.57 103.04" stroke-dashoffset="0" style="transition:stroke-dasharray var(--hf-dur-slow, 600ms) var(--hf-ease);"/>
            <circle class="hf-donut__arco" cx="50" cy="50" r="41" fill="none" stroke="var(--hf-warn-fg)" stroke-width="18" stroke-dasharray="77.28 180.33" stroke-dashoffset="-154.57" style="transition:stroke-dasharray var(--hf-dur-slow, 600ms) var(--hf-ease);"/>
            <circle class="hf-donut__arco" cx="50" cy="50" r="41" fill="none" stroke="var(--hf-danger-fg)" stroke-width="18" stroke-dasharray="25.76 231.85" stroke-dashoffset="-231.85" style="transition:stroke-dasharray var(--hf-dur-slow, 600ms) var(--hf-ease);"/>
        </svg>
        <div style="position:absolute;inset:0;display:grid;place-items:center;text-align:center;">
            <span style="font-family:var(--hf-font-mono);font-variant-numeric:tabular-nums;font-size:27px;font-weight:700;color:var(--hf-text);line-height:1;">100</span>
        </div>
    </div>
    <div style="display:flex;flex-direction:column;gap:8px;">
        <div style="display:flex;align-items:center;gap:9px;font-family:var(--hf-font-sans);font-size:12.5px;">
            <span aria-hidden="true" style="width:10px;height:10px;border-radius:3px;background:var(--hf-ok-fg);flex-shrink:0;box-shadow:var(--hf-glow);"></span>
            <span style="color:var(--hf-muted);flex:1;">Pagadas</span>
            <span style="font-family:var(--hf-font-mono);font-variant-numeric:tabular-nums;font-weight:600;color:var(--hf-text);">60</span>
        </div>
        <!-- una fila igual por segmento -->
    </div>
</div>
```

```css
@media (prefers-reduced-motion:reduce) { .hf-donut__arco { transition:none !important; } }
```

## chart-bar

Props: `data` ([label, value, tone?] o números), `height` (160 px), `tone` (def. accent; mismo mapa que ring), `labels` (true).
Alto de cada barra: `round(valor/máximo·100, 1)%`. Barra: ancho 100 % con `max-width:38px`, radio `5px 5px 0 0`, relleno en degradado del color a su 55 %.

```html
<div class="hf-chartbar" style="display:flex;flex-direction:column;">
    <div style="display:flex;align-items:flex-end;gap:8px;height:160px;padding-top:8px;">
        <div style="flex:1;display:flex;flex-direction:column;justify-content:flex-end;align-items:center;height:100%;min-width:0;" title="Ene: 40">
            <span class="hf-chartbar__val">40</span>
            <div class="hf-chartbar__bar" style="height:50%;background:linear-gradient(180deg,var(--hf-accent),color-mix(in srgb,var(--hf-accent) 55%,transparent));"></div>
        </div>
        <div style="flex:1;display:flex;flex-direction:column;justify-content:flex-end;align-items:center;height:100%;min-width:0;" title="Feb: 80">
            <span class="hf-chartbar__val">80</span>
            <div class="hf-chartbar__bar" style="height:100%;background:linear-gradient(180deg,var(--hf-accent),color-mix(in srgb,var(--hf-accent) 55%,transparent));"></div>
        </div>
    </div>
    <div style="display:flex;gap:8px;margin-top:8px;">
        <span style="flex:1;text-align:center;font-family:var(--hf-font-sans);font-size:10.5px;color:var(--hf-muted);white-space:nowrap;overflow:hidden;text-overflow:ellipsis;min-width:0;">Ene</span>
        <span style="flex:1;text-align:center;font-family:var(--hf-font-sans);font-size:10.5px;color:var(--hf-muted);white-space:nowrap;overflow:hidden;text-overflow:ellipsis;min-width:0;">Feb</span>
    </div>
</div>
```

```css
.hf-chartbar__bar { width:100%; max-width:38px; border-radius:5px 5px 0 0; transition:height var(--hf-dur-slow, 600ms) var(--hf-ease); }
@media (prefers-reduced-motion:reduce) { .hf-chartbar__bar { transition:none !important; } }
.hf-chartbar__val { font-family:var(--hf-font-mono); font-variant-numeric:tabular-nums; font-size:11px; font-weight:600; color:var(--hf-muted); margin-bottom:5px; }
```

## timeline

Prop `items`: cada uno `title`, `tone?`, `toneLabel?`, `time?`/`datetime?`, `description?`, `actor?`, `detail?`, `detailLabel?`, `current?`.
`--dot` por tono (def. accent): accent `var(--hf-accent)` · ok `var(--hf-ok-fg)` · warn `var(--hf-warn-fg)` · danger `var(--hf-danger-fg)` · info `var(--hf-info-fg)` · muted `var(--hf-border-2)`.
Píldora de tono (`.hf-tl__tone`, SIEMPRE gris neutro: el color va solo en el punto): solo se emite si el ítem declara `tone` o `toneLabel`. Texto por omisión: ok «Conforme» · warn «Con observación» · danger «Rechazado» · info «Informativo» · accent «En curso» · muted «Sin efecto». Solo el primer ítem con `current` lleva `aria-current="step"` (punto relleno, título 700).

```html
<ol role="list" class="hf-timeline">
    <li class="hf-tl__item">
        <span class="hf-tl__dot" aria-hidden="true" style="--dot:var(--hf-ok-fg);"></span>
        <div class="hf-tl__content">
            <div class="hf-tl__head">
                <span class="hf-tl__tone">Conforme</span>
                <span class="hf-tl__title">Pago recibido</span>
                <time class="hf-tl__time" datetime="2026-11-28T10:15">28-11-2026 10:15</time>
            </div>
            <p class="hf-tl__desc">Descripción opcional.</p>
            <p class="hf-tl__actor">Registrado por Ana Pérez</p>
            <details class="hf-tl__detail">
                <summary class="hf-tl__summary">Ver el detalle del cambio</summary>
                <p class="hf-tl__diff">estado: pendiente → pagado</p>
            </details>
        </div>
    </li>
    <li class="hf-tl__item" aria-current="step">
        <span class="hf-tl__dot" aria-hidden="true" style="--dot:var(--hf-accent);"></span>
        <div class="hf-tl__content">
            <div class="hf-tl__head">
                <span class="hf-tl__title">En preparación</span>
            </div>
        </div>
    </li>
</ol>
```

```css
.hf-timeline { list-style:none; margin:0; padding:0; font-family:var(--hf-font-sans); }
.hf-tl__item { position:relative; display:flex; gap:14px; padding-bottom:18px; }
.hf-tl__item:not(:last-child)::before { content:""; position:absolute; left:6px; top:16px; bottom:0; width:2px; background:var(--hf-border); }
.hf-tl__dot { flex-shrink:0; width:14px; height:14px; margin-top:3px; border-radius:50%; background:var(--hf-surface); border:2px solid var(--dot); box-shadow:0 0 0 3px color-mix(in srgb,var(--dot) 15%,transparent),var(--hf-glow); z-index:1; }
.hf-tl__content { min-width:0; padding-bottom:2px; }
.hf-tl__head { display:flex; align-items:baseline; gap:10px; flex-wrap:wrap; }
.hf-tl__title { font-size:13.5px; font-weight:600; color:var(--hf-text); }
.hf-tl__time { font-family:var(--hf-font-mono); font-size:11px; color:var(--hf-hint); }
.hf-tl__desc { margin:3px 0 0; font-size:12.5px; color:var(--hf-muted); line-height:1.5; }
.hf-tl__tone { flex-shrink:0; padding:1px 7px; border-radius:999px; font-family:var(--hf-font-mono); font-size:10.5px; font-weight:600; letter-spacing:.02em; line-height:1.5; color:var(--hf-muted); background:var(--hf-surface-3); border:1px solid var(--hf-border); }
.hf-tl__actor { margin:3px 0 0; font-size:12px; color:var(--hf-hint); }
.hf-tl__item[aria-current="step"] .hf-tl__title { font-weight:700; }
.hf-tl__item[aria-current="step"] .hf-tl__dot { background:var(--dot); box-shadow:0 0 0 4px color-mix(in srgb,var(--dot) 28%,transparent),var(--hf-glow); }
.hf-tl__detail { margin:5px 0 0; }
.hf-tl__summary { display:inline-block; min-height:24px; padding:3px 7px; margin-left:-7px; border-radius:var(--hf-radius-sm); font-size:12px; font-weight:600; color:var(--hf-accent-strong); cursor:pointer; transition:background var(--hf-dur) var(--hf-ease); }
.hf-tl__summary:hover { background:var(--hf-surface-3); }
.hf-tl__summary:focus-visible { outline:3px solid var(--hf-focus, var(--hf-accent, #767676)); outline-offset:2px; }
.hf-tl__diff { margin:5px 0 0; padding:7px 9px; border-radius:var(--hf-radius-sm); background:var(--hf-surface-2); border:1px solid var(--hf-border); font-family:var(--hf-font-mono); font-size:11.5px; color:var(--hf-muted); line-height:1.55; white-space:pre-wrap; overflow-wrap:anywhere; }
```

## stepper

Props: `steps` (strings o [label, hint?, state?, href?]), `current` (índice desde 0), `orientation` horizontal|vertical, `navName`, `label`.
Estado por paso: `state` explícito (done|active|todo|error|skipped) o, si falta, `i < current` → done · `i == current` → active · resto → todo.
Marcador (28×28, borde 2px): done → check (fondo acento) · error → equis · skipped → guion y borde punteado · active/todo → número (`i+1`).
Texto de estado: done «Completado» · active «Paso actual» · todo «Pendiente» · error «Con errores» · skipped «Omitido». Visible (`.hf-step__estado`) solo en error y skipped; en el resto lleva además `.hf-step__sr`.
Un paso que no es el actual y tiene `href` envuelve marcador + cuerpo en `<a href class="hf-step__ctrl">` (o `<button type="submit" class="hf-step__ctrl" formnovalidate name value>` con `navName`); ahí el marcador pierde el `aria-hidden`.

```html
<ol class="hf-stepper" aria-label="Avance del pedido">
    <li class="hf-step hf-step--done">
        <span class="hf-step__marker" aria-hidden="true">
            <svg aria-hidden="true" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2" width="12" height="12"><path d="M3.5 8.5l3 3 6-6.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
        </span>
        <span class="hf-step__body">
            <span class="hf-step__label">Datos</span>
            <span class="hf-step__estado hf-step__sr">Completado</span>
        </span>
    </li>
    <li class="hf-step hf-step--active" aria-current="step">
        <span class="hf-step__marker" aria-hidden="true"><span class="hf-step__num">2</span></span>
        <span class="hf-step__body">
            <span class="hf-step__label">Pago</span>
            <span class="hf-step__estado hf-step__sr">Paso actual</span>
            <span class="hf-step__hint">Ayuda opcional</span>
        </span>
    </li>
    <li class="hf-step hf-step--todo">
        <span class="hf-step__marker" aria-hidden="true"><span class="hf-step__num">3</span></span>
        <span class="hf-step__body">
            <span class="hf-step__label">Confirmación</span>
            <span class="hf-step__estado hf-step__sr">Pendiente</span>
        </span>
    </li>
    <!-- error:   <li class="hf-step hf-step--error"> marcador con <svg aria-hidden="true" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2" width="12" height="12"><path d="M4.5 4.5l7 7M11.5 4.5l-7 7" stroke-linecap="round"/></svg> y <span class="hf-step__estado">Con errores</span> -->
    <!-- skipped: <li class="hf-step hf-step--skipped"> marcador con <svg aria-hidden="true" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2" width="12" height="12"><path d="M4 8h8" stroke-linecap="round"/></svg> y <span class="hf-step__estado">Omitido</span> -->
</ol>
<!-- vertical: <ol class="hf-stepper hf-stepper--v"> -->
```

```css
.hf-stepper { list-style:none; margin:0; padding:0; display:flex; gap:0; font-family:var(--hf-font-sans); }
.hf-step { flex:1; display:flex; align-items:center; gap:10px; position:relative; min-width:0; }
.hf-step:not(:last-child)::after { content:""; flex:1 1 16px; min-width:16px; height:2px; margin-right:10px; background:var(--hf-border); }
.hf-step--done:not(:last-child)::after { background:var(--hf-accent); }
.hf-step__marker { position:relative; z-index:1; flex-shrink:0; width:28px; height:28px; border-radius:50%; display:grid; place-items:center; border:2px solid var(--hf-border); background:var(--hf-surface); color:var(--hf-muted); transition:all var(--hf-dur) var(--hf-ease); }
.hf-step__num { font-family:var(--hf-font-mono); font-size:12px; font-weight:600; }
.hf-step__body { display:flex; flex-direction:column; min-width:0; }
.hf-step__label { font-size:12.5px; font-weight:600; color:var(--hf-muted); white-space:nowrap; overflow:hidden; text-overflow:ellipsis; }
.hf-step__hint { font-size:11px; color:var(--hf-hint); }
.hf-step--active .hf-step__marker { border-color:var(--hf-accent); color:var(--hf-accent); box-shadow:var(--hf-ring); }
.hf-step--active .hf-step__label { color:var(--hf-text); }
.hf-step--done .hf-step__marker { border-color:var(--hf-accent); background:var(--hf-accent); color:var(--hf-on-accent); }
.hf-step--done .hf-step__label { color:var(--hf-text); }
.hf-step--error .hf-step__marker { border-color:var(--hf-danger-fg); background:var(--hf-danger-bg); color:var(--hf-danger-fg); }
.hf-step--error .hf-step__label { color:var(--hf-text); }
.hf-step--skipped .hf-step__marker { border-style:dashed; border-color:var(--hf-border-2); color:var(--hf-muted); }
.hf-step__estado { font-size:10.5px; font-weight:800; letter-spacing:.06em; text-transform:uppercase; color:var(--hf-muted); }
.hf-step--error .hf-step__estado { color:var(--hf-danger-fg); }
.hf-step__sr { position:absolute; width:1px; height:1px; padding:0; margin:-1px; overflow:hidden; clip-path:inset(50%); white-space:nowrap; border:0; }
.hf-step__ctrl { box-sizing:border-box; flex:0 1 auto; display:flex; align-items:center; gap:10px; min-width:0; min-height:44px;
    padding:2px 6px; margin:0 -6px; background:none; border:0; border-radius:var(--hf-radius-sm);
    font-family:inherit; font-size:inherit; color:inherit; text-align:left; text-decoration:none; cursor:pointer;
    transition:background var(--hf-dur) var(--hf-ease); }
.hf-step__ctrl:hover { background:var(--hf-surface-2); }
.hf-step__ctrl:hover .hf-step__label { color:var(--hf-text); }
.hf-step__ctrl:focus-visible { outline:3px solid var(--hf-focus, var(--hf-accent, #767676)); outline-offset:2px; box-shadow:var(--hf-ring); }
.hf-stepper--v { flex-direction:column; gap:4px; }
.hf-stepper--v .hf-step { flex:none; align-items:flex-start; padding-bottom:14px; }
.hf-stepper--v .hf-step:not(:last-child)::after { position:absolute; left:13px; top:28px; bottom:0; width:2px; height:auto; min-width:0; margin:0; }
.hf-stepper--v .hf-step__body { padding-top:4px; }
.hf-stepper--v .hf-step__ctrl { align-items:flex-start; }
@media (prefers-reduced-motion:reduce) {
    .hf-step__marker, .hf-step__ctrl { transition:none; }
}
```

## sidebar

Props: `width` (`240px`), `breakpoint` (def. 900 → media query `max-width: 899.98px`), `label` («Navegación principal»). El contenido es el slot: el componente NO trae marca ni cabecera; se arma con `nav-section` + `nav-item` (o `nav-menu`).
Escritorio: columna en flujo, `width:var(--sb-w)`, borde derecho 1px; el interior es `position:sticky;top:0;height:100vh;overflow-y:auto;padding:16px 12px;gap:2px`.
Móvil (< 900px): `position:fixed;inset:0 auto 0 0;z-index:150`, fuera de pantalla con `translateX(-100%)` + `visibility:hidden`; abierta lleva `.hf-sb--open`, `role="dialog"` y `aria-modal="true"`, atrapa el foco y cierra con Esc. La abre la hamburguesa del `dashboard-shell`.

```html
<aside id="hf-sidebar" role="navigation" aria-label="Navegación principal" tabindex="-1" class="hf-sb" style="--sb-w:240px;">
    <!-- en móvil abierta: class="hf-sb hf-sb--open" role="dialog" aria-modal="true" -->
    <div class="hf-sb__inner">
        <!-- slot: nav-section / nav-item / nav-menu -->
    </div>
</aside>
```

```css
.hf-sb { flex-shrink:0; width:var(--sb-w); background:var(--hf-surface); border-right:1px solid var(--hf-border); }
.hf-sb:focus-visible { outline:3px solid var(--hf-focus, var(--hf-accent, #767676)); outline-offset:-3px; }
.hf-sb__inner { position:sticky; top:0; display:flex; flex-direction:column; gap:2px; height:100vh; overflow-y:auto; padding:16px 12px; }
@media (max-width: 899.98px) {
    .hf-sb { position:fixed; inset:0 auto 0 0; z-index:150; transform:translateX(-100%); visibility:hidden;
        transition:transform var(--hf-dur) var(--hf-ease), visibility 0s linear var(--hf-dur);
        box-shadow:var(--hf-shadow-lg);
        border-right-color:var(--hf-overlay-border, var(--hf-border)); }
    .hf-sb--open { transform:translateX(0); visibility:visible; transition:transform var(--hf-dur) var(--hf-ease), visibility 0s; }
}
```

## nav-item

Props: `href`, `icon` (SVG crudo, se fuerza a 18×18), `active`, `badge`.

```html
<a href="/panel" aria-current="page" class="hf-nav-item hf-nav-item--active">
    <span aria-hidden="true" class="hf-nav-item__icon"><svg>…</svg></span>
    <span style="flex:1;min-width:0;">Inicio</span>
    <span class="hf-nav-item__badge">3</span>
</a>
<!-- inactivo: <a href="…" class="hf-nav-item "> sin aria-current -->
```

```css
.hf-nav-item { display:flex; align-items:center; gap:11px; padding:9px 11px; border-radius:var(--hf-radius-sm);
    font-family:var(--hf-font-sans); font-size:13.5px; font-weight:500; color:var(--hf-muted); text-decoration:none;
    transition:background var(--hf-dur) var(--hf-ease),color var(--hf-dur) var(--hf-ease); }
.hf-nav-item:hover { background:var(--hf-surface-2); color:var(--hf-text); }
.hf-nav-item:focus-visible { outline:3px solid var(--hf-focus, var(--hf-accent, #767676)); outline-offset:-2px; box-shadow:var(--hf-ring); }
.hf-nav-item--active { background:var(--hf-accent-soft); color:var(--hf-accent); font-weight:600; }
.hf-nav-item__icon { display:inline-flex; flex-shrink:0; width:18px; height:18px; }
.hf-nav-item__icon svg { width:18px; height:18px; }
.hf-nav-item__badge { font-family:var(--hf-font-mono); font-size:10.5px; font-weight:600; padding:1px 7px; border-radius:999px;
    background:var(--hf-surface-3); color:var(--hf-muted); }
.hf-nav-item--active .hf-nav-item__badge { background:var(--hf-accent); color:var(--hf-on-accent); }
```

## nav-section

Prop `title`. Sin bloque de estilos.

```html
<div style="margin:14px 0 4px;">
    <div style="padding:0 11px 6px;font-family:var(--hf-font-mono);font-size:10px;font-weight:600;letter-spacing:.08em;text-transform:uppercase;color:var(--hf-hint);">Cuenta</div>
    <div style="display:flex;flex-direction:column;gap:2px;"><!-- nav-item… --></div>
</div>
```

```css
/* sin bloque de estilos */
```

## nav-grupo

Props: `titulo`, `abierto` (false), `icono` (SVG crudo, 18×18). Sección plegable; el chevron (14×14) gira 90° abierto. `id` base: `hf-navg-<titulo saneado>-<6 hex de sha1>`.

```html
<!-- abierto -->
<div class="hf-navg hf-navg--abierto" id="hf-navg-Pedidos-a1b2c3">
    <button type="button" id="hf-navg-Pedidos-a1b2c3-btn" class="hf-navg__btn" aria-controls="hf-navg-Pedidos-a1b2c3-panel" aria-expanded="true">
        <span aria-hidden="true" class="hf-navg__icono"><svg>…</svg></span>
        <span class="hf-navg__rotulo">Pedidos</span>
        <svg class="hf-navg__chevron" viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="1.8" width="14" height="14" aria-hidden="true"><path d="M7 5l5 5-5 5" stroke-linecap="round" stroke-linejoin="round"/></svg>
    </button>
    <div id="hf-navg-Pedidos-a1b2c3-panel" class="hf-navg__panel" role="group" aria-labelledby="hf-navg-Pedidos-a1b2c3-btn">
        <div class="hf-navg__inner"><!-- slot --></div>
    </div>
</div>
<!-- cerrado: class="hf-navg", aria-expanded="false" y el panel con atributo inert -->
```

```css
.hf-navg { display:flex; flex-direction:column; }
.hf-navg__btn { display:flex; align-items:center; gap:11px; width:100%; min-height:36px; padding:9px 11px; border:none;
    border-radius:var(--hf-radius-sm); background:transparent; cursor:pointer; text-align:left;
    font-family:var(--hf-font-sans); font-size:13.5px; font-weight:500; color:var(--hf-muted);
    transition:background var(--hf-dur) var(--hf-ease),color var(--hf-dur) var(--hf-ease); }
.hf-navg__btn:hover { background:var(--hf-surface-2); color:var(--hf-text); }
.hf-navg__btn:focus-visible { outline:3px solid var(--hf-focus, var(--hf-accent, #767676)); outline-offset:-2px; box-shadow:var(--hf-ring); }
.hf-navg--abierto > .hf-navg__btn { color:var(--hf-text); }
.hf-navg__icono { display:inline-flex; flex-shrink:0; width:18px; height:18px; }
.hf-navg__icono svg { width:18px; height:18px; }
.hf-navg__rotulo { flex:1; min-width:0; overflow:hidden; text-overflow:ellipsis; white-space:nowrap; }
.hf-navg__chevron { flex-shrink:0; transition:transform var(--hf-dur) var(--hf-ease); }
.hf-navg--abierto .hf-navg__chevron { transform:rotate(90deg); }
.hf-navg__panel { display:grid; grid-template-rows:0fr; visibility:hidden;
    transition:grid-template-rows var(--hf-dur) var(--hf-ease),visibility 0s linear var(--hf-dur); }
.hf-navg--abierto > .hf-navg__panel { grid-template-rows:1fr; visibility:visible;
    transition:grid-template-rows var(--hf-dur) var(--hf-ease),visibility 0s; }
.hf-navg__inner { overflow:hidden; min-height:0; display:flex; flex-direction:column; gap:2px; }
```

## nav-menu

Props: `items` (árbol), `actual` (clave de la página actual), `label`. Nodo: `etiqueta`, `href`, `icono`, `clave`, `badge`, `badgeLabel`, `items`, `tipo` (titulo|grupo|enlace; por omisión grupo si tiene hijos, si no enlace), `abierto`, `activo`, `ver`.
Compone `nav-item` (enlace) y `nav-grupo` (grupo, abierto si un hijo está activo). `id` base: `hf-navm-<6 hex de sha1(label)>`; cada nodo `<base>-<i>`. Necesita además el CSS de nav-item y nav-grupo.

```html
<nav class="hf-navm" aria-label="Navegación principal" id="hf-navm-ab12cd">
    <ul class="hf-navm__lista">
        <!-- tipo enlace -->
        <li>
            <a href="/panel" aria-current="page" class="hf-nav-item hf-nav-item--active">
                <span aria-hidden="true" class="hf-nav-item__icon"><svg>…</svg></span>
                <span style="flex:1;min-width:0;">
                    <span class="hf-navm__fila">
                        <span class="hf-navm__rotulo">Inicio</span>
                        <span class="hf-navm__badge">3</span>
                    </span>
                </span>
            </a>
        </li>
        <!-- tipo titulo -->
        <li class="hf-navm__seccion">
            <span class="hf-navm__titulo" id="hf-navm-ab12cd-1-t">Cuenta</span>
            <ul class="hf-navm__sub" aria-labelledby="hf-navm-ab12cd-1-t">
                <li><a href="/facturas" class="hf-nav-item "><span style="flex:1;min-width:0;"><span class="hf-navm__fila"><span class="hf-navm__rotulo">Facturas</span></span></span></a></li>
            </ul>
        </li>
        <!-- tipo grupo -->
        <li>
            <div class="hf-navg hf-navg--abierto" id="hf-navm-ab12cd-2">
                <button type="button" id="hf-navm-ab12cd-2-btn" class="hf-navg__btn" aria-controls="hf-navm-ab12cd-2-panel" aria-expanded="true">
                    <span class="hf-navg__rotulo">Pedidos</span>
                    <svg class="hf-navg__chevron" viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="1.8" width="14" height="14" aria-hidden="true"><path d="M7 5l5 5-5 5" stroke-linecap="round" stroke-linejoin="round"/></svg>
                </button>
                <div id="hf-navm-ab12cd-2-panel" class="hf-navg__panel" role="group" aria-labelledby="hf-navm-ab12cd-2-btn">
                    <div class="hf-navg__inner">
                        <ul class="hf-navm__sub hf-navm__sub--grupo">
                            <li><!-- nav-item como arriba --></li>
                        </ul>
                    </div>
                </div>
            </div>
        </li>
    </ul>
</nav>
<!-- badge con badgeLabel: <span class="hf-navm__badge" aria-hidden="true">3</span><span class="hf-navm__sr">3 pendientes</span> -->
```

```css
.hf-navm { display:block; }
.hf-navm__lista, .hf-navm__sub { list-style:none; margin:0; padding:0; display:flex; flex-direction:column; gap:2px; }
.hf-navm__seccion { margin:14px 0 4px; display:block; }
.hf-navm__seccion:first-child { margin-top:0; }
.hf-navm__titulo { display:block; padding:0 11px 6px; font-family:var(--hf-font-mono); font-size:10px; font-weight:600;
    letter-spacing:.08em; text-transform:uppercase; color:var(--hf-hint); }
.hf-navm__sub--grupo { margin:2px 0 2px 18px; padding-left:10px; border-left:1px solid var(--hf-border); }
.hf-navm__fila { display:flex; align-items:center; gap:8px; min-width:0; }
.hf-navm__rotulo { flex:1; min-width:0; overflow:hidden; text-overflow:ellipsis; white-space:nowrap; }
.hf-navm__badge { margin-left:auto; flex-shrink:0; font-family:var(--hf-font-mono); font-size:10.5px; font-weight:600;
    padding:1px 7px; border-radius:999px; background:var(--hf-surface-3); color:var(--hf-muted); }
.hf-nav-item--active .hf-navm__badge { background:var(--hf-accent); color:var(--hf-on-accent); }
.hf-navm:focus-visible { outline:3px solid var(--hf-focus, var(--hf-accent, #767676)); outline-offset:-3px; }
.hf-navm__sr { position:absolute; width:1px; height:1px; padding:0; margin:-1px; overflow:hidden; clip-path:inset(50%); white-space:nowrap; border:0; }
```

## app-shell

Armazón SIN barra lateral: documento completo con `topbar` fija arriba y un `<main>` centrado.
Props: `theme` (light|dark|null = seguir al sistema), `title`, `system`, `subtitle`, `status` online|degraded|offline, `maxWidth` (`1200px`). Slots: `head`, `topbar` (contenido extra a la derecha), default.
Layout: `body{margin:0}` · topbar `position:sticky;top:0;z-index:100;height:var(--hf-topbar-h)` (56px claro / 52px oscuro) · `main` con `max-width:1200px;margin:0 auto;padding:24px 16px 48px`. Sin comportamiento móvil propio (no hay columna lateral).
Emite además `<x-hefesto::skip-link />` (enlace «saltar al contenido», primero del body) y `<x-hefesto::reverb-meta />` en el head: no se copiaron acá.

```html
<!DOCTYPE html>
<html lang="es"><!-- con theme: data-hf-theme="light|dark" -->
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="color-scheme" content="light dark"><!-- theme fijo: "light" o "dark" -->
    <title>Rentas</title>
    <style>/* ver bloque css */</style>
</head>
<body>
    <!-- skip-link -->
    <!-- topbar: ver ## topbar -->
    <main id="hf-contenido" tabindex="-1" style="max-width:1200px;margin:0 auto;padding:24px 16px 48px;scroll-margin-top:var(--hf-topbar-h);">
        <!-- slot -->
    </main>
</body>
</html>
```

```css
*, *::before, *::after { box-sizing: border-box; }
body { margin: 0; background: var(--hf-bg); color: var(--hf-text); font-family: var(--hf-font-sans); }
a { color: var(--hf-accent); }
```

## dashboard-shell

Armazón CON barra lateral. Props: `theme`, `title`, `system` («Panel»), `subtitle`, `status`, `user` (nombre para el avatar; null lo oculta). Slots: `head`, `sidebar` (ahí va `<x-hefesto::sidebar>`), `topbar` (extra a la derecha, antes del badge), default.

Estructura:
- `body` es `display:flex; min-height:100vh` → [`aside.hf-sb` 240px] + [`.hf-ds__col` `flex:1; min-width:0`, columna].
- `.hf-ds__top`: `position:sticky; top:0; z-index:40; height:var(--hf-topbar-h)` (56 / 52px); `padding:0 18px; gap:12px`; fondo `--hf-surface`, borde inferior 1px. Orden: hamburguesa (solo móvil) · bloque sistema/subtítulo · espaciador `flex:1` · slot `topbar` · badge de estado · avatar md (32px) · franja de marca de 5px pegada arriba (`position:absolute; top:0`, DENTRO del header; se oculta si la página tiene `.hf-brand-bar`).
- `.hf-ds__main`: `flex:1; padding:24px; max-width:1280px; width:100%; margin:0 auto`.
- OJO: la cabecera del dashboard NO lleva la placa del logo ni usa `<x-hefesto::topbar>`; el nombre del sistema va como texto (13px/700).

Móvil (< 900px, lo decide el `sidebar`): la columna lateral sale del flujo (`position:fixed`, z-index 150, desplazada fuera); aparece la hamburguesa (44×44, `margin-left:-10px`); al abrir, un velo `.hf-ds__scrim` (`position:fixed; inset:0; z-index:140; background:rgba(10,14,20,.5)`) se teletransporta al `<body>` y cierra con clic. En escritorio la hamburguesa y el velo no se muestran (`x-show`/`x-cloak`): en estático, omitirlos u ocultarlos con una media query propia.

Badge de estado: online → tone ok «En línea» · degraded → warn «Degradado» · offline → danger «Caído».

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="color-scheme" content="light dark">
    <title>Panel</title>
    <style>/* ver bloque css */</style>
</head>
<body>
    <!-- skip-link -->
    <!-- slot sidebar: <aside id="hf-sidebar" class="hf-sb" …> (ver ## sidebar) -->
    <div class="hf-ds__col">
        <header class="hf-ds__top">
            <!-- solo en móvil -->
            <button type="button" class="hf-ds__burger" aria-expanded="false" aria-controls="hf-sidebar" aria-label="Menú de navegación">
                <svg viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="1.8" width="20" height="20" aria-hidden="true"><path d="M3 6h14M3 10h14M3 14h14" stroke-linecap="round"/></svg>
            </button>
            <div style="display:flex;flex-direction:column;line-height:1.2;min-width:0;">
                <span style="font-size:13px;font-weight:700;">Panel</span>
                <span style="font-size:11px;color:var(--hf-muted);">Subtítulo opcional</span>
            </div>
            <span style="flex:1;"></span>
            <!-- slot topbar -->
            <span style="display:inline-flex;align-items:center;gap:6px;padding:3px 9px;font-family:var(--hf-font-mono);font-size:11px;font-weight:600;line-height:1;letter-spacing:.02em;border-radius:999px;color:var(--hf-ok-fg);background:var(--hf-ok-bg);border:1px solid var(--hf-ok-border);"><span aria-hidden="true" style="width:6px;height:6px;border-radius:50%;background:var(--hf-ok-fg);box-shadow:var(--hf-glow);"></span>En línea</span>
            <span title="Ana Pérez" aria-label="Ana Pérez" style="display:inline-flex;align-items:center;justify-content:center;flex-shrink:0;width:32px;height:32px;border-radius:50%;overflow:hidden;font-family:var(--hf-font-sans);font-size:12.5px;font-weight:700;background:var(--hf-accent-soft);color:var(--hf-accent);border:1px solid var(--hf-border);">AP</span>
            <div role="presentation" aria-hidden="true" class="hf-brand-stripe hf-ds__franja" style="--franja-alto:5px;"><i style="border-top-color:var(--hf-brand-ember)"></i><i style="border-top-color:var(--hf-brand-primary)"></i><i style="border-top-color:var(--hf-brand-gold)"></i></div>
        </header>
        <main id="hf-contenido" tabindex="-1" class="hf-ds__main">
            <!-- slot -->
        </main>
    </div>
    <!-- solo en móvil con la barra abierta: <div class="hf-ds__scrim" aria-hidden="true"></div> -->
</body>
</html>
```

```css
*,*::before,*::after{ box-sizing:border-box; }
body{ margin:0; min-height:100vh; background:var(--hf-bg); color:var(--hf-text); font-family:var(--hf-font-sans); display:flex; }
.hf-ds__col{ flex:1; min-width:0; display:flex; flex-direction:column; }
.hf-ds__franja{ position:absolute; top:0; left:0; right:0; }
body:has(.hf-brand-bar) .hf-ds__franja{ display:none; }
.hf-ds__top{ position:sticky; top:0; z-index:40; height:var(--hf-topbar-h); display:flex; align-items:center; gap:12px; padding:0 18px; background:var(--hf-surface); border-bottom:1px solid var(--hf-border); }
.hf-ds__burger{ display:inline-flex; align-items:center; justify-content:center; min-width:44px; min-height:44px; margin-left:-10px; padding:6px; border:none; background:transparent; color:var(--hf-text); cursor:pointer; border-radius:var(--hf-radius-sm); transition:background var(--hf-dur) var(--hf-ease); }
.hf-ds__burger:hover{ background:var(--hf-surface-2); }
.hf-ds__burger:focus-visible{ outline:3px solid var(--hf-focus, var(--hf-accent, #767676)); outline-offset:2px; box-shadow:var(--hf-ring); }
.hf-ds__burger[x-cloak], .hf-ds__scrim[x-cloak]{ display:none !important; }
.hf-ds__main{ flex:1; padding:24px; max-width:1280px; width:100%; margin:0 auto; scroll-margin-top:var(--hf-topbar-h); }
.hf-ds__scrim{ display:block; position:fixed; inset:0; z-index:140; background:rgba(10,14,20,.5); }
```

## topbar

La barra de `app-shell` (el `dashboard-shell` trae la suya, ver arriba). Props: `system`, `subtitle`, `status` online|degraded|offline, `statusLabel`, `logo` (slot HTML), `franja` (true).
Sin logo, la placa muestra las TRES primeras letras del nombre de marca en mayúsculas («Hefesto» → `HEF`).
Layout: `position:sticky; top:0; z-index:100; height:var(--hf-topbar-h); padding:0 16px; gap:12px`. Placa del logo de 38px de alto, `padding:4px 10px`, radio sm.
Nota: la franja es `position:absolute` dentro del header y `position:sticky` lo convierte en su bloque contenedor.

```html
<header class="hf-topbar" style="position:sticky;top:0;z-index:100;height:var(--hf-topbar-h);display:flex;align-items:center;gap:12px;padding:0 16px;background:var(--hf-surface);border-bottom:1px solid var(--hf-border);">
    <div style="height:38px;display:flex;align-items:center;justify-content:center;padding:4px 10px;background:var(--hf-logo-plate, var(--hf-surface));border-radius:var(--hf-radius-sm);flex-shrink:0;">
        <span style="font-family:var(--hf-font-mono);font-weight:700;font-size:13px;color:var(--hf-logo-plate-fg, var(--hf-text));letter-spacing:-.02em;">HEF</span>
        <!-- o el slot logo, p. ej. el SVG de ## Logo -->
    </div>
    <div style="display:flex;flex-direction:column;line-height:1.2;min-width:0;">
        <span style="font-family:var(--hf-font-sans);font-size:13px;font-weight:700;color:var(--hf-text);white-space:nowrap;overflow:hidden;text-overflow:ellipsis;">Rentas</span>
        <span style="font-size:11px;color:var(--hf-muted);white-space:nowrap;overflow:hidden;text-overflow:ellipsis;">Organización Demo</span>
    </div>
    <span style="flex:1;"></span>
    <span style="display:inline-flex;align-items:center;gap:6px;padding:3px 9px;font-family:var(--hf-font-mono);font-size:11px;font-weight:600;line-height:1;letter-spacing:.02em;border-radius:999px;color:var(--hf-ok-fg);background:var(--hf-ok-bg);border:1px solid var(--hf-ok-border);"><span aria-hidden="true" style="width:6px;height:6px;border-radius:50%;background:var(--hf-ok-fg);box-shadow:var(--hf-glow);"></span>En línea</span>
    <!-- slot -->
    <div role="presentation" aria-hidden="true" class="hf-brand-stripe hf-topbar__franja" style="--franja-alto:5px;"><i style="border-top-color:var(--hf-brand-ember)"></i><i style="border-top-color:var(--hf-brand-primary)"></i><i style="border-top-color:var(--hf-brand-gold)"></i></div>
</header>
```

```css
.hf-topbar__franja { position: absolute; top: 0; left: 0; right: 0; }
body:has(.hf-brand-bar) .hf-topbar__franja { display: none; }
```

## brand-logo

Props: `size` (40, lado en px), `src`, `alt`. Con logo configurado (`config('hefesto-ui.brand.logo')` o `src`) emite un `<img>`; sin él, el yunque en SVG. Sin bloque de estilos.
`alt` por omisión: `config('hefesto-ui.brand.logo_alt')` o «Logo de {nombre}». Con `alt=""` el SVG lleva `aria-hidden="true" focusable="false"` en vez de `role="img"`.

```html
<!-- sin logo configurado (marca neutra del paquete) -->
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 40 40" width="40" height="40" role="img" aria-label="Logo de Hefesto" style="flex-shrink:0;display:block;"><rect width="40" height="40" rx="9" fill="var(--hf-brand-dark, #223b59)"/><rect x="6" y="31" width="28" height="3" rx="1.5" fill="var(--hf-brand-accent, #feaf84)"/><path d="M9 13h22l-4 6h-5v5h4v3H14v-3h4v-5h-5z" fill="#ffffff"/></svg>

<!-- con logo configurado -->
<img src="/img/logo.png" width="40" height="40" alt="Logo de Hefesto" style="flex-shrink:0;display:block;object-fit:contain;">
```

```css
/* sin bloque de estilos */
```

## brand-bar

Barra de marca sobre fondo `--hf-brand-dark`, encima de todo; emite después su propia franja. Props: `system`, `name`, `home`, `homeLabel`, `sticky` (false). Valores por omisión de config: nombre «Hefesto», `home_url` `/`, `home_label` «Ir al sitio principal». Logo a 26px, decorativo.
Interior: `max-width:1180px; padding:7px clamp(16px,3vw,26px); gap:10px`. Bajo 560px se oculta el enlace de vuelta.

```html
<div class="hf-brand-bar"><!-- sticky: class="hf-brand-bar hf-brand-bar--sticky" -->
    <div class="hf-brand-bar__in">
        <a href="/" class="hf-brand-bar__brand">
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 40 40" width="26" height="26" aria-hidden="true" focusable="false" style="flex-shrink:0;display:block;"><rect width="40" height="40" rx="9" fill="var(--hf-brand-dark, #223b59)"/><rect x="6" y="31" width="28" height="3" rx="1.5" fill="var(--hf-brand-accent, #feaf84)"/><path d="M9 13h22l-4 6h-5v5h4v3H14v-3h4v-5h-5z" fill="#ffffff"/></svg>
            <span class="hf-brand-bar__name">Hefesto</span>
        </a>
        <span class="hf-brand-bar__sep" aria-hidden="true">/</span>
        <span class="hf-brand-bar__sys">Panel de cliente</span>
        <span class="hf-brand-bar__spacer"></span>
        <!-- slot -->
        <a href="/" class="hf-brand-bar__back">Ir al sitio principal ↗</a>
    </div>
</div>
<div role="presentation" aria-hidden="true" class="hf-brand-stripe" style="--franja-alto:5px;"><i style="border-top-color:var(--hf-brand-ember)"></i><i style="border-top-color:var(--hf-brand-primary)"></i><i style="border-top-color:var(--hf-brand-gold)"></i></div>
```

```css
.hf-brand-bar { width:100%; background:var(--hf-brand-dark); color:#e8f1f2; font-family:var(--hf-font-sans); }
.hf-brand-bar--sticky { position:sticky; top:0; z-index:70; }
.hf-brand-bar__in { display:flex; align-items:center; gap:10px; max-width:1180px; margin:0 auto; padding:7px clamp(16px,3vw,26px); flex-wrap:wrap; }
.hf-brand-bar__brand { display:inline-flex; align-items:center; gap:9px; text-decoration:none; color:inherit; }
.hf-brand-bar__name { font-size:12.5px; font-weight:700; letter-spacing:-.01em; }
.hf-brand-bar__sep { opacity:.55; font-size:12.5px; }
.hf-brand-bar__sys { font-size:12.5px; font-weight:500; opacity:.85; }
.hf-brand-bar__spacer { flex:1; }
.hf-brand-bar__back { font-size:11.5px; font-weight:600; color:#e8f1f2; text-decoration:none; opacity:.8; transition:opacity var(--hf-dur) var(--hf-ease); white-space:nowrap; }
.hf-brand-bar__back:hover { opacity:1; text-decoration:underline; }
@media (max-width:560px) { .hf-brand-bar__back { display:none; } }
```

## brand-stripe

Franja de marca: TRES bandas iguales (brasa `--hf-brand-ember`, acero `--hf-brand-primary`, oro `--hf-brand-gold`), dibujadas con `border-top` (así imprime). Prop `height` (`5px`).

```html
<div role="presentation" aria-hidden="true" class="hf-brand-stripe" style="--franja-alto:5px;"><i style="border-top-color:var(--hf-brand-ember)"></i><i style="border-top-color:var(--hf-brand-primary)"></i><i style="border-top-color:var(--hf-brand-gold)"></i></div>
```

```css
.hf-brand-stripe { display: flex; width: 100%; height: var(--franja-alto, 5px); flex-shrink: 0; }
.hf-brand-stripe > i { flex: 1; border-top: var(--franja-alto, 5px) solid; }
```

## brand-footer

Props: `system`, `name`, `home`, `address`, `phone`, `email`, `text`; slot `links`. La columna «Contacto» solo sale si hay dirección, teléfono o correo; «Información» solo si hay `text`; «Enlaces» siempre (por omisión «Sitio principal»). Logo a 52px, decorativo. Empieza con su propia franja.

```html
<footer class="hf-brand-footer">
    <div role="presentation" aria-hidden="true" class="hf-brand-stripe" style="--franja-alto:5px;"><i style="border-top-color:var(--hf-brand-ember)"></i><i style="border-top-color:var(--hf-brand-primary)"></i><i style="border-top-color:var(--hf-brand-gold)"></i></div>
    <div class="hf-brand-footer__in">
        <div class="hf-brand-footer__brand">
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 40 40" width="52" height="52" aria-hidden="true" focusable="false" style="flex-shrink:0;display:block;"><rect width="40" height="40" rx="9" fill="var(--hf-brand-dark, #223b59)"/><rect x="6" y="31" width="28" height="3" rx="1.5" fill="var(--hf-brand-accent, #feaf84)"/><path d="M9 13h22l-4 6h-5v5h4v3H14v-3h4v-5h-5z" fill="#ffffff"/></svg>
            <div>
                <div class="hf-brand-footer__name">Hefesto</div>
                <div class="hf-brand-footer__sys">Panel de cliente</div>
            </div>
        </div>
        <div class="hf-brand-footer__cols">
            <div class="hf-brand-footer__col">
                <h4>Contacto</h4>
                <p>Dirección</p>
                <p><a href="tel:+56900000000">+56 9 0000 0000</a></p>
                <p><a href="mailto:contacto@example.com">contacto@example.com</a></p>
            </div>
            <div class="hf-brand-footer__col">
                <h4>Enlaces</h4>
                <p><a href="/">Sitio principal</a></p>
            </div>
            <div class="hf-brand-footer__col">
                <h4>Información</h4>
                <p>Párrafo del pie.</p>
            </div>
        </div>
    </div>
    <div class="hf-brand-footer__legal">
        <span>© 2026 Hefesto</span>
        <span>Panel de cliente</span>
    </div>
</footer>
```

```css
.hf-brand-footer { background:var(--hf-brand-dark); color:#d9e6e8; font-family:var(--hf-font-sans); }
.hf-brand-footer__in { display:flex; gap:clamp(24px,5vw,60px); max-width:1180px; margin:0 auto; padding:36px clamp(16px,3vw,26px) 28px; flex-wrap:wrap; }
.hf-brand-footer__brand { display:flex; align-items:center; gap:14px; }
.hf-brand-footer__name { font-size:15px; font-weight:800; color:#fff; letter-spacing:-.01em; }
.hf-brand-footer__sys { font-size:12.5px; opacity:.75; margin-top:2px; }
.hf-brand-footer__cols { display:grid; grid-template-columns:repeat(auto-fit,minmax(180px,1fr)); gap:26px; flex:1; min-width:260px; }
.hf-brand-footer__col { min-width:0; overflow-wrap:anywhere; }
.hf-brand-footer__col h4 { font-family:var(--hf-font-mono); font-size:11px; font-weight:700; letter-spacing:.08em; text-transform:uppercase; color:var(--hf-brand-accent); margin:0 0 10px; }
.hf-brand-footer__col p { font-size:12.5px; line-height:1.55; margin:0 0 6px; opacity:.85; }
.hf-brand-footer__col a { color:#d9e6e8; text-decoration:none; }
.hf-brand-footer__col a:hover { color:#fff; text-decoration:underline; }
.hf-brand-footer__legal { border-top:1px solid rgba(255,255,255,.12); }
.hf-brand-footer__legal { display:flex; justify-content:space-between; gap:12px; flex-wrap:wrap; max-width:1180px; margin:0 auto; padding:14px clamp(16px,3vw,26px); font-size:11.5px; opacity:.7; }
```

## page-header

Props: `title` (el único `<h1>`), `subtitle`, `eyebrow`; slots `migas` (encima del título) y `actions` (derecha). Sin bloque de estilos.

```html
<div style="display:flex;align-items:flex-end;justify-content:space-between;gap:16px;flex-wrap:wrap;margin-bottom:20px;">
    <div style="min-width:0;">
        <div class="hf-page-header__migas" style="margin-bottom:10px;min-width:0;"><!-- slot migas (solo si se pasa) --></div>
        <div style="font-family:var(--hf-font-mono);font-size:11px;font-weight:600;letter-spacing:.08em;text-transform:uppercase;color:var(--hf-accent);margin-bottom:6px;">Eyebrow</div>
        <h1 style="margin:0;font-family:var(--hf-font-sans);font-size:24px;font-weight:800;line-height:1.15;letter-spacing:-.02em;color:var(--hf-text);text-wrap:balance;">Título de la página</h1>
        <p style="margin:6px 0 0;font-size:14px;color:var(--hf-muted);max-width:60ch;line-height:1.5;">Subtítulo.</p>
    </div>
    <div style="display:flex;gap:10px;flex-shrink:0;"><!-- slot actions --></div>
</div>
```

```css
/* sin bloque de estilos */
```

## data-table

Props: `columns` (strings o [label, sort?, align?]), `empty` («Sin resultados para este filtro.»), `caption`, `label`, `stickyHeader`, `stickyColumn`, `maxHeight`, `densidad` (comoda|compacta), `selectable`, `sort`/`direction`/`sortUrl`/`wireSort`.
Las filas las escribe quien usa el componente, en el slot: `<tr data-hf-row>`; la franja de estado es `class="hf-row--danger"` (es la ÚNICA variante `hf-row--*` que existe: no hay `--warn`, `--ok` ni `--info`). Cifras y RUT: `<td class="hf-num">`.

| densidad | celda (padding) | cabecera (padding) |
|---|---|---|
| comoda (por omisión) | `8px 12px` | `9px 12px` |
| compacta (`.hf-dt--compact` o `<html data-hf-densidad="compacta">`) | `4px 8px` | `5px 8px` |

Texto: tabla 12.5px; `th` 11px/700 mayúsculas `letter-spacing:.03em` sobre `--hf-surface-2`. Contenedor con borde 1px y radio `--hf-radius`.
Columna con rótulo vacío → `<span class="hf-sr">Acciones</span>`. Cabecera ordenable: `aria-sort` + `<a class="hf-dt__sort">Rótulo<span aria-hidden="true" class="hf-dt__arrow hf-dt__arrow--on">↑</span></a>` (flecha `↑`/`↓` activa, `↕` inactiva).
El componente emite cuatro bloques de estilo: base (siempre), selección (solo `selectable`), cabecera/columna fija (solo `stickyHeader`, `stickyColumn` o `maxHeight`) y selección + columna fija. Abajo van los cuatro en ese orden, separados por una línea en blanco.

```html
<div class="hf-dt__scroll" tabindex="0" role="region" aria-label="Facturas"><!-- + hf-dt__scroll--head / hf-dt__scroll--col; con maxHeight: style="max-height:…;" -->
    <table class="hf-dt"><!-- + hf-dt--compact | hf-dt--comoda | hf-dt--pick -->
        <caption class="hf-sr">Facturas</caption>
        <thead>
            <tr>
                <th scope="col">Folio</th>
                <th scope="col">Cliente</th>
                <th scope="col" style="text-align:right;">Monto</th>
                <th scope="col">Estado</th>
                <th scope="col"><span class="hf-sr">Acciones</span></th>
            </tr>
        </thead>
        <tbody class="hf-data-body">
            <tr data-hf-row>
                <td class="hf-num">F-001284</td>
                <td>Comercial Andes</td>
                <td class="hf-num" style="text-align:right;">$ 128.400</td>
                <td><!-- badge tone ok --></td>
                <td><a href="#">Ver</a></td>
            </tr>
            <tr data-hf-row class="hf-row--danger">
                <td class="hf-num">F-001285</td>
                <td>Ferretería Sur</td>
                <td class="hf-num" style="text-align:right;">$ 64.900</td>
                <td><!-- badge tone danger --></td>
                <td><a href="#">Ver</a></td>
            </tr>
            <!-- sin filas: <tr><td colspan="5" style="text-align:center;padding:28px 12px;color:var(--hf-muted);">Sin resultados para este filtro.</td></tr> -->
        </tbody>
    </table>
</div>
```

```css
.hf-sr { position:absolute; width:1px; height:1px; padding:0; margin:-1px; overflow:hidden; clip-path:inset(50%); white-space:nowrap; border:0; }
.hf-dt__scroll { position:relative; overflow:auto; border:1px solid var(--hf-border); border-radius:var(--hf-radius); background:var(--hf-surface); }
.hf-dt__scroll:focus-visible { outline:3px solid var(--hf-focus, var(--hf-accent, #767676)); outline-offset:2px; }
.hf-dt { --mdt-cell-py:8px; --mdt-cell-px:12px; --mdt-head-py:9px; --mdt-head-px:12px; width:100%; border-collapse:collapse; font-family:var(--hf-font-sans); font-size:12.5px; }
.hf-dt th { text-align:left; white-space:nowrap; padding:var(--mdt-head-py, 9px) var(--mdt-head-px, 12px); font-family:var(--hf-font-sans); font-size:11px; font-weight:700; text-transform:uppercase; letter-spacing:.03em; color:var(--hf-muted); background:var(--hf-surface-2); border-bottom:1px solid var(--hf-border); }
.hf-data-body td, [data-hf-row] td { padding:var(--mdt-cell-py, 8px) var(--mdt-cell-px, 12px); border-bottom: 1px solid var(--hf-border); white-space: nowrap; color: var(--hf-text); }
.hf-dt--compact,
[data-hf-densidad="compacta"] .hf-dt { --mdt-cell-py:4px; --mdt-cell-px:8px; --mdt-head-py:5px; --mdt-head-px:8px; }
[data-hf-densidad="compacta"] .hf-dt--comoda { --mdt-cell-py:8px; --mdt-cell-px:12px; --mdt-head-py:9px; --mdt-head-px:12px; }
.hf-dt td a, .hf-dt td button { display:inline-flex; align-items:center; justify-content:center; min-height:24px; min-width:24px; }
@media (pointer: coarse) {
    .hf-dt td a, .hf-dt td button { min-height:44px; min-width:44px; }
}
[data-hf-row]:hover { background: var(--hf-surface-2); }
[data-hf-row].hf-row--danger { position: relative; }
[data-hf-row].hf-row--danger td:first-child { box-shadow: inset 3px 0 0 var(--hf-danger-fg); }
[data-hf-row].hf-row--danger td:first-child { color: var(--hf-danger-fg); font-weight: 600; }
.hf-num { font-family: var(--hf-font-mono); font-variant-numeric: tabular-nums; }
.hf-dt__sort { display:inline-flex; align-items:center; gap:5px; min-height:24px; padding:0; border:0; background:none; font:inherit; letter-spacing:inherit; text-transform:inherit; color:inherit; text-decoration:none; cursor:pointer; border-radius:4px; }
.hf-dt__sort:hover { color:var(--hf-text); }
.hf-dt__sort:focus-visible { outline:3px solid var(--hf-focus, var(--hf-accent, #767676)); outline-offset:2px; }
.hf-dt__arrow { font-family:var(--hf-font-mono); font-size:11px; opacity:.4; }
.hf-dt__arrow--on { opacity:1; }
@media print {
    .hf-dt__scroll { overflow:visible !important; border-radius:0; }
    .hf-dt thead { display:table-header-group; }
    [data-hf-row] { break-inside:avoid; }
    .hf-dt td { white-space:normal; }
    .hf-num { white-space:nowrap; }
    [data-hf-row].hf-row--danger td:first-child { box-shadow:none; border-left:3px solid var(--hf-danger-fg); padding-left:9px; }
    [data-hf-row].hf-row--danger td:first-child::before { content:"(*) "; font-family:var(--hf-font-mono); font-weight:700; }
}

.hf-dt__pick { width:1%; white-space:nowrap; text-align:center; }
.hf-dt--pick th.hf-dt__pick, .hf-dt--pick td:first-child:not([colspan]) {
    width:44px; min-width:44px; padding-left:0; padding-right:0; text-align:center; box-sizing:border-box; }
.hf-dt--pick [data-hf-row].hf-row--danger td:nth-child(2) { color: var(--hf-danger-fg); font-weight: 600; }
.hf-dt input[type="checkbox"][data-hf-pick], .hf-dt__pick-all {
    width:18px; height:18px; margin:3px; accent-color:var(--hf-accent); cursor:pointer; }
.hf-dt input[type="checkbox"][data-hf-pick]:focus-visible, .hf-dt__pick-all:focus-visible {
    outline:3px solid var(--hf-focus, var(--hf-accent, #767676)); outline-offset:2px; }
@media (pointer: coarse) {
    .hf-dt input[type="checkbox"][data-hf-pick], .hf-dt__pick-all { width:24px; height:24px; margin:10px; }
}

.hf-dt__scroll--head .hf-dt thead th { position:sticky; top:0; z-index:3; box-shadow: inset 0 -1px 0 var(--hf-border); }
.hf-dt__scroll--head .hf-dt td, .hf-dt__scroll--head .hf-dt th { scroll-margin-top: calc(var(--hf-topbar-h, 56px) + 40px); }
.hf-dt__scroll--col .hf-dt td:first-child { position:sticky; left:0; z-index:1; background:var(--hf-surface); box-shadow: inset -1px 0 0 var(--hf-border); }
.hf-dt__scroll--col .hf-dt thead th:first-child { position:sticky; left:0; z-index:4; background:var(--hf-surface-2); box-shadow: inset -1px 0 0 var(--hf-border); }
.hf-dt__scroll--col [data-hf-row]:hover td:first-child { background: var(--hf-surface-2); }
.hf-dt__scroll--col [data-hf-row].hf-row--danger td:first-child { box-shadow: inset 3px 0 0 var(--hf-danger-fg), inset -1px 0 0 var(--hf-border); }
.hf-dt__scroll--head.hf-dt__scroll--col .hf-dt thead th:first-child { box-shadow: inset 0 -1px 0 var(--hf-border), inset -1px 0 0 var(--hf-border); }
@media print {
    .hf-dt__scroll { max-height:none !important; overflow:visible !important; }
    .hf-dt thead th, .hf-dt td:first-child { position:static !important; }
    .hf-dt thead { display:table-header-group; }
}

.hf-dt__scroll--col .hf-dt--pick td:nth-child(2):not([colspan]) { position:sticky; left:44px; z-index:1; background:var(--hf-surface); box-shadow: inset -1px 0 0 var(--hf-border); }
.hf-dt__scroll--col .hf-dt--pick thead th:nth-child(2) { position:sticky; left:44px; z-index:4; background:var(--hf-surface-2); box-shadow: inset -1px 0 0 var(--hf-border); }
.hf-dt__scroll--col .hf-dt--pick td:first-child, .hf-dt__scroll--col .hf-dt--pick thead th:first-child { box-shadow:none; }
.hf-dt__scroll--col .hf-dt--pick [data-hf-row].hf-row--danger td:first-child { box-shadow: inset 3px 0 0 var(--hf-danger-fg); }
.hf-dt__scroll--col .hf-dt--pick [data-hf-row]:hover td:nth-child(2) { background: var(--hf-surface-2); }
.hf-dt__scroll--head.hf-dt__scroll--col .hf-dt--pick thead th:first-child { box-shadow: inset 0 -1px 0 var(--hf-border); }
.hf-dt__scroll--head.hf-dt__scroll--col .hf-dt--pick thead th:nth-child(2) { box-shadow: inset 0 -1px 0 var(--hf-border), inset -1px 0 0 var(--hf-border); }
@media print {
    .hf-dt--pick thead th:nth-child(2), .hf-dt--pick td:nth-child(2) { position:static !important; }
}
```

## sortable-table

Tabla que ordena y filtra en el navegador con Alpine. Props: `columns` ([key, label, align?, mono?, sortable?]), `rows` (arreglos por key; `_tone => 'danger'` marca la fila), `empty` («Sin resultados.»), `searchable`, `caption`, `selectable`, `densidad`.
Diferencias con data-table: clases `hf-st*`; celda cómoda `9px 12px` (no 8px); la fila de peligro es `class="hf-st__danger"` y su primera celda lleva `hf-st__first`; la columna `mono` va con estilo en línea (no `.hf-num`); la flecha activa se pinta en `--hf-accent`.

| densidad | celda | cabecera |
|---|---|---|
| comoda (por omisión) | `9px 12px` | `9px 12px` |
| compacta (`.hf-st--compact`) | `4px 8px` | `5px 8px` |

```html
<div>
    <!-- searchable -->
    <div style="margin-bottom:12px;position:relative;max-width:280px;">
        <label for="hf-st-1a2b3c4d-q" class="hf-sr">Buscar en la tabla</label>
        <input id="hf-st-1a2b3c4d-q" placeholder="Buscar…" class="hf-st__search">
    </div>
    <div style="position:relative;overflow-x:auto;border:1px solid var(--hf-border);border-radius:var(--hf-radius);background:var(--hf-surface);">
        <table class="hf-st"><!-- + hf-st--compact | hf-st--comoda -->
            <caption class="hf-sr">Pedidos</caption>
            <thead>
                <tr>
                    <th scope="col" style="text-align:left" class="hf-st__sortable" aria-sort="ascending">
                        <button type="button" class="hf-st__sort"><span>Folio</span><span class="hf-st__arrow hf-st__arrow--on" aria-hidden="true">↑</span></button>
                    </th>
                    <th scope="col" style="text-align:right" class="hf-st__sortable" aria-sort="none">
                        <button type="button" class="hf-st__sort"><span>Monto</span><span class="hf-st__arrow" aria-hidden="true">↕</span></button>
                    </th>
                    <th scope="col" style="text-align:left"><span>Estado</span></th><!-- sortable:false -->
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td class="hf-st__first" style="text-align:left;font-family:var(--hf-font-mono);font-variant-numeric:tabular-nums;">P-0001</td>
                    <td style="text-align:right;font-family:var(--hf-font-mono);font-variant-numeric:tabular-nums;">128.400</td>
                    <td style="text-align:left;">Pagado</td>
                </tr>
                <tr class="hf-st__danger">
                    <td class="hf-st__first" style="text-align:left;font-family:var(--hf-font-mono);font-variant-numeric:tabular-nums;">P-0002</td>
                    <td style="text-align:right;font-family:var(--hf-font-mono);font-variant-numeric:tabular-nums;">64.900</td>
                    <td style="text-align:left;">Vencido</td>
                </tr>
                <!-- sin filas: <tr><td colspan="3" style="text-align:center;padding:28px;color:var(--hf-muted);">Sin resultados.</td></tr> -->
            </tbody>
        </table>
    </div>
</div>
```

```css
.hf-sr { position:absolute; width:1px; height:1px; padding:0; margin:-1px; overflow:hidden; clip-path:inset(50%); white-space:nowrap; border:0; }
[x-cloak] { display:none !important; }
.hf-st { --mst-cell-py:9px; --mst-cell-px:12px; --mst-head-py:9px; --mst-head-px:12px; width:100%; border-collapse:collapse; font-family:var(--hf-font-sans); font-size:12.5px; }
.hf-st th { text-align:left; white-space:nowrap; padding:var(--mst-head-py, 9px) var(--mst-head-px, 12px); font-size:11px; font-weight:700; text-transform:uppercase; letter-spacing:.03em; color:var(--hf-muted); background:var(--hf-surface-2); border-bottom:1px solid var(--hf-border); }
.hf-st__sortable { user-select:none; }
.hf-st__sort { display:inline-flex; align-items:center; justify-content:center; gap:5px; min-height:24px; min-width:24px; padding:0 4px; margin:0 -4px; font:inherit; color:inherit; background:none; border:0; border-radius:var(--hf-radius-sm); cursor:pointer; transition:color var(--hf-dur) var(--hf-ease); }
.hf-st__sort:hover { color:var(--hf-text); }
.hf-st__sort:focus-visible { outline:3px solid var(--hf-focus, var(--hf-accent, #767676)); outline-offset:2px; }
.hf-st__arrow { font-family:var(--hf-font-mono); font-size:11px; color:var(--hf-muted); }
.hf-st__arrow--on { color:var(--hf-accent); font-weight:700; }
.hf-st td { padding:var(--mst-cell-py, 9px) var(--mst-cell-px, 12px); border-bottom:1px solid var(--hf-border); white-space:nowrap; color:var(--hf-text); }
.hf-st--compact,
[data-hf-densidad="compacta"] .hf-st { --mst-cell-py:4px; --mst-cell-px:8px; --mst-head-py:5px; --mst-head-px:8px; }
[data-hf-densidad="compacta"] .hf-st--comoda { --mst-cell-py:9px; --mst-cell-px:12px; --mst-head-py:9px; --mst-head-px:12px; }
.hf-st tbody tr { transition:background var(--hf-dur) var(--hf-ease); }
.hf-st tbody tr:hover { background:var(--hf-surface-2); }
.hf-st__danger td:first-of-type { box-shadow:inset 3px 0 0 var(--hf-danger-fg); }
.hf-st__danger .hf-st__first { color:var(--hf-danger-fg); font-weight:600; }
.hf-st__search { width:100%; padding:9px 12px; font-family:var(--hf-font-sans); font-size:13px; color:var(--hf-text); background:var(--hf-surface); border:1px solid var(--hf-field-border); border-radius:var(--hf-radius-sm); }
.hf-st__search:focus { outline:3px solid var(--hf-focus, var(--hf-accent, #767676)); outline-offset:2px; border-color:var(--hf-accent); box-shadow:var(--hf-ring); }
.hf-st__pick { width:1%; }
.hf-st__pick-hit { display:inline-flex; align-items:center; justify-content:center; width:24px; height:24px; cursor:pointer; }
.hf-st__pick-box { width:18px; height:18px; margin:0; accent-color:var(--hf-accent); cursor:pointer; }
.hf-st__pick-box:focus-visible { outline:3px solid var(--hf-focus, var(--hf-accent, #767676)); outline-offset:2px; }
.hf-st__bulk { display:flex; flex-wrap:wrap; align-items:center; gap:10px; margin-bottom:12px; padding:8px 12px; background:var(--hf-surface-2); border:1px solid var(--hf-border); border-radius:var(--hf-radius-sm); }
.hf-st__bulk-count { margin:0; font-family:var(--hf-font-sans); font-size:12.5px; font-weight:600; color:var(--hf-text); }
.hf-st__bulk-scope { margin:0; flex:1 1 100%; font-family:var(--hf-font-sans); font-size:11.5px; line-height:1.45; color:var(--hf-muted); }
.hf-st__bulk-clear { min-height:24px; padding:3px 9px; font-family:var(--hf-font-sans); font-size:12px; color:var(--hf-text); background:var(--hf-surface); border:1px solid var(--hf-field-border); border-radius:var(--hf-radius-sm); cursor:pointer; transition:background var(--hf-dur) var(--hf-ease); }
.hf-st__bulk-clear:hover { background:var(--hf-surface-3); }
.hf-st__bulk-clear:focus-visible { outline:3px solid var(--hf-focus, var(--hf-accent, #767676)); outline-offset:2px; }
@media print {
    .hf-st__pick, .hf-st__bulk { display:none !important; }
}
.hf-st td a, .hf-st td button { display:inline-flex; align-items:center; justify-content:center; min-height:24px; min-width:24px; }
@media (pointer: coarse) {
    .hf-st__sort { min-height:44px; min-width:44px; }
    .hf-st td a, .hf-st td button { min-height:44px; min-width:44px; }
    .hf-st__pick-hit { width:44px; height:44px; }
}
@media (forced-colors: active) {
    .hf-st__pick-box { accent-color:auto; }
}
```

## table-header

No se pidió, pero es la cabecera que acompaña a las tablas (título + conteo + búsqueda/filtros/acciones). Props: `title`, `level` (2), `total`, `filtered`, `unit` («resultados»), `countLabel`; slots `search`, `filters`, `actions`, default. Conteo: «12 de 340 resultados» o «340 resultados» (miles con punto).

```html
<div class="hf-th">
    <div class="hf-th__lead">
        <h2 class="hf-th__title">Facturas</h2>
        <p class="hf-th__count" role="status" aria-live="polite">12 de 340 resultados</p>
    </div>
    <div class="hf-th__search"><!-- slot search --></div>
    <div class="hf-th__filters"><!-- slot filters --></div>
    <div class="hf-th__actions"><!-- slot actions --></div>
    <div class="hf-th__extra"><!-- slot --></div>
</div>
```

```css
.hf-th { display:flex; flex-wrap:wrap; align-items:flex-end; gap:12px; margin:0 0 14px; padding:0 0 12px; border-bottom:1px solid var(--hf-border); font-family:var(--hf-font-sans); }
.hf-th__lead { display:flex; flex-direction:column; gap:2px; flex:1 1 200px; min-width:0; }
.hf-th__title { margin:0; font-size:15px; font-weight:700; line-height:1.25; color:var(--hf-text); }
.hf-th__count { margin:0; font-size:12.5px; color:var(--hf-muted); font-variant-numeric:tabular-nums; }
.hf-th__search { flex:1 1 240px; min-width:0; max-width:100%; }
.hf-th__filters { display:flex; flex-wrap:wrap; align-items:center; gap:8px; min-width:0; }
.hf-th__actions { display:flex; flex-wrap:wrap; align-items:center; gap:8px; min-width:0; margin-left:auto; }
.hf-th__extra { flex:1 1 100%; display:flex; flex-wrap:wrap; align-items:center; gap:8px; min-width:0; }
@media (max-width: 640px) {
    .hf-th__search, .hf-th__filters, .hf-th__actions { flex:1 1 100%; margin-left:0; }
}
```

## record-list / record-item

Lista de fichas (alternativa a la tabla en móvil). `record-list`: prop `label`; no emite nada si el slot viene vacío. `record-item`: props `href`, `tone` ok|warn|danger|info|accent|muted, `toneLabel`, `folio`, `folioLabel` («Folio»), `navegar`; slots `title`, `meta`, `actions`, default.
Banda izquierda de 3px `--mrec-banda`: ok `var(--hf-ok-fg)` · warn `var(--hf-warn-fg)` · danger `var(--hf-danger-fg)` · info `var(--hf-info-fg)` · accent `var(--hf-accent)` · muted `var(--hf-border-2)`; sin tono, `var(--hf-border)` y sin atributo `style`.
Píldora de tono (siempre gris neutro) con el mismo texto que timeline: ok «Conforme» · warn «Con observación» · danger «Rechazado» · info «Informativo» · accent «En curso» · muted «Sin efecto» (o `toneLabel`).
El título es `<a>` solo si hay `href`; si no, `<span class="hf-rec__titulo">`. Todo el CSS vive en el bloque de record-list (record-item no trae).

```html
<ul role="list" class="hf-rec" aria-label="Pedidos">
    <li class="hf-rec__item" style="--mrec-banda:var(--hf-warn-fg);">
        <div class="hf-rec__cuerpo">
            <div class="hf-rec__cabeza">
                <span class="hf-rec__tono">Con observación</span>
                <span class="hf-rec__folio hf-num"><span class="hf-rec__sr">Folio </span>P-0002</span>
            </div>
            <a class="hf-rec__titulo" href="/pedidos/2">Pedido de Ferretería Sur</a>
            <div class="hf-rec__meta">28-11-2026 · $ 64.900</div>
            <div class="hf-rec__extra"><!-- slot --></div>
        </div>
        <div class="hf-rec__acciones"><!-- slot actions --></div>
    </li>
    <li class="hf-rec__item">
        <div class="hf-rec__cuerpo">
            <span class="hf-rec__titulo">Sin tono ni enlace</span>
        </div>
    </li>
</ul>
```

```css
.hf-rec { list-style:none; margin:0; padding:0; display:flex; flex-direction:column; gap:10px;
    font-family:var(--hf-font-sans); }
.hf-rec__item { display:flex; flex-wrap:wrap; align-items:flex-start; gap:12px;
    padding:12px 14px; background:var(--hf-surface);
    border:1px solid var(--hf-border);
    border-left:3px solid var(--mrec-banda, var(--hf-border));
    border-radius:var(--hf-radius);
    box-shadow:var(--hf-shadow);
    transition:box-shadow var(--hf-dur) var(--hf-ease),background var(--hf-dur) var(--hf-ease); }
.hf-rec__item:hover { background:var(--hf-surface-2); box-shadow:var(--hf-shadow-md); }
.hf-rec__cuerpo { flex:1 1 16rem; min-width:0; }
.hf-rec__cabeza { display:flex; align-items:center; flex-wrap:wrap; gap:8px; }
.hf-rec__tono { flex-shrink:0; padding:1px 7px; border-radius:999px;
    font-family:var(--hf-font-mono); font-size:10.5px; font-weight:600; line-height:1.5;
    letter-spacing:.02em; color:var(--hf-muted); background:var(--hf-surface-3);
    border:1px solid var(--hf-border); }
.hf-rec__folio { font-size:11.5px; color:var(--hf-hint); overflow-wrap:anywhere; }
.hf-rec__titulo { display:block; margin:3px 0 0; font-size:14px; font-weight:600;
    line-height:1.35; color:var(--hf-text); overflow-wrap:anywhere; }
a.hf-rec__titulo { display:inline-flex; align-items:center; min-height:44px; min-width:44px;
    color:var(--hf-accent-strong); text-decoration:underline; text-underline-offset:3px; }
a.hf-rec__titulo:hover { color:var(--hf-accent); }
.hf-rec__titulo:focus-visible { outline:3px solid var(--hf-focus, var(--hf-accent, #767676));
    outline-offset:2px; border-radius:var(--hf-radius-sm);
    scroll-margin-top:calc(var(--hf-topbar-h) + 8px); }
.hf-rec__meta { margin:3px 0 0; font-size:12.5px; line-height:1.5; color:var(--hf-muted);
    overflow-wrap:anywhere; }
.hf-rec__extra { margin:6px 0 0; font-size:12.5px; line-height:1.5; color:var(--hf-muted); }
.hf-rec__acciones { display:flex; align-items:center; flex-wrap:wrap; gap:8px; margin-left:auto; }
.hf-rec__acciones a, .hf-rec__acciones button { display:inline-flex; align-items:center;
    justify-content:center; min-height:44px; min-width:44px; }
.hf-rec__sr { position:absolute; width:1px; height:1px; padding:0; margin:-1px; overflow:hidden;
    clip-path:inset(50%); white-space:nowrap; border:0; }
.hf-num { font-family: var(--hf-font-mono); font-variant-numeric: tabular-nums; }
@media (prefers-reduced-motion:reduce) { .hf-rec__item { transition:none !important; } }
@media print {
    .hf-rec__item { break-inside:avoid; box-shadow:none; }
    .hf-rec__acciones { display:none; }
}
```

## description-list

`description-list`: props `label`, `stacked` (false). Por omisión dos columnas desde 40em (`.hf-dl--dos`: rótulo `minmax(8rem,15rem)` + valor); con `stacked`, siempre apilada (`class="hf-dl"`).
`description-item`: props `label`, `mono` (agrega `.hf-num` al `<dd>`), `empty` («Sin dato»). Emite un par `<dt>`/`<dd>` suelto, sin envoltura.

```html
<dl class="hf-dl hf-dl--dos" aria-label="Datos de la cuenta">
    <dt>Razón social</dt>
    <dd>Comercial Andes SpA</dd>
    <dt>RUT</dt>
    <dd class="hf-num">76.123.456-7</dd>
    <dt>Teléfono</dt>
    <dd><span aria-hidden="true" style="color:var(--hf-muted);">—</span><span class="hf-sr">Sin dato</span></dd>
</dl>
```

```css
.hf-num { font-family:var(--hf-font-mono); font-variant-numeric:tabular-nums; }
.hf-sr { position:absolute; width:1px; height:1px; padding:0; margin:-1px; overflow:hidden; clip-path:inset(50%); white-space:nowrap; border:0; }
.hf-dl { display:grid; grid-template-columns:1fr; margin:0; font-family:var(--hf-font-sans); }
.hf-dl > dt { margin:0; padding:10px 0 0; font-size:12px; font-weight:600; line-height:1.35; color:var(--hf-muted); }
.hf-dl > dd { margin:0; padding:2px 0 10px; font-size:14px; line-height:1.45; color:var(--hf-text); border-bottom:1px solid var(--hf-border); overflow-wrap:break-word; min-width:0; }
.hf-dl > dd:last-child { border-bottom:0; padding-bottom:0; }
@media (min-width:40em) {
    .hf-dl--dos { grid-template-columns:minmax(8rem,15rem) 1fr; }
    .hf-dl--dos > dt { padding:10px 18px 10px 0; border-bottom:1px solid var(--hf-border); }
    .hf-dl--dos > dd { padding:10px 0; }
    .hf-dl--dos > dt:nth-last-child(2) { border-bottom:0; padding-bottom:0; }
    .hf-dl--dos > dd:last-child { padding-bottom:0; }
}
@media print {
    .hf-dl > dt { break-inside:avoid; break-after:avoid; page-break-inside:avoid; page-break-after:avoid; }
    .hf-dl > dd { break-inside:avoid; page-break-inside:avoid; }
}
```

## empty-state

Props: `title`, `description`, `icon` (SVG crudo), `mode` no-data|no-matches|null, `filter`, `actionHref`, `actionLabel`, `announce`; slots `actions`, default.

| mode | título por omisión | ícono | rótulo de la acción |
|---|---|---|---|
| null | «Sin resultados» | lupa | «Limpiar filtros» |
| no-matches | «Sin coincidencias» | lupa | «Limpiar filtros» |
| no-data | «Aún no hay registros» | bandeja | «Crear el primero» |

```html
<div style="display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;gap:10px;padding:48px 24px;"><!-- announce: role="status" aria-live="polite" -->
    <div aria-hidden="true" style="display:grid;place-items:center;width:52px;height:52px;border-radius:14px;background:var(--hf-surface-2);border:1px solid var(--hf-border);color:var(--hf-muted);">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" width="24" height="24"><path d="M3 13h4l1.6 2.6h6.8L17 13h4" stroke-linecap="round" stroke-linejoin="round"/><path d="M5.6 5h12.8l2.6 8v3.4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V13z" stroke-linejoin="round"/></svg>
    </div>
    <div style="font-family:var(--hf-font-sans);font-size:15px;font-weight:700;color:var(--hf-text);">Aún no hay registros</div>
    <p style="margin:0;max-width:44ch;font-size:13px;color:var(--hf-muted);line-height:1.5;">Descripción opcional.</p>
    <!-- con filter: -->
    <p style="margin:0;max-width:44ch;font-family:var(--hf-font-sans);font-size:13px;color:var(--hf-text);line-height:1.5;">Filtro aplicado: <span style="font-variant-numeric:tabular-nums;font-weight:600;">estado = vencido</span></p>
    <!-- slot default: -->
    <div style="max-width:60ch;font-size:13px;color:var(--hf-muted);line-height:1.5;"></div>
    <div style="display:flex;flex-wrap:wrap;justify-content:center;gap:10px;margin-top:6px;">
        <a href="/pedidos/crear" class="hf-empty__action">Crear el primero</a>
        <!-- slot actions -->
    </div>
</div>
```

```css
.hf-empty__action { display:inline-flex; align-items:center; justify-content:center; min-height:36px; padding:8px 16px; font-family:var(--hf-font-sans); font-size:13px; font-weight:600; color:var(--hf-text); text-decoration:none; background:var(--hf-surface); border:1px solid var(--hf-field-border); border-radius:var(--hf-radius-sm); transition:background var(--hf-dur) var(--hf-ease),border-color var(--hf-dur) var(--hf-ease); }
.hf-empty__action:hover { background:var(--hf-surface-2); border-color:var(--hf-accent); }
.hf-empty__action:focus-visible { outline:3px solid var(--hf-focus, var(--hf-accent, #767676)); outline-offset:2px; }
```

## segmented

Control segmentado de radios reales. Props: `name`, `options` ([valor => texto]), `value`, `label` (def. «Opciones»), `submitLabel` («Aplicar»), `autosubmit` (true). Sin `options`+`name`, el contenedor es `role="group"` y el contenido es el slot.
Ids: `<name>-<índice>`. El seleccionado lleva `hf-seg--on` (fondo `--hf-surface` + `--hf-shadow`). Con auto-envío, todo va dentro de `<div class="hf-seg-grupo">` (`display:contents`) junto a un botón de respaldo oculto.

```html
<div class="hf-seg-grupo">
    <div role="radiogroup" aria-label="Periodo" style="display:inline-flex;padding:3px;gap:2px;background:var(--hf-surface-2);border:1px solid var(--hf-border);border-radius:var(--hf-radius-sm);">
        <label for="periodo-0" class="hf-seg hf-seg--on">
            <input type="radio" id="periodo-0" name="periodo" value="mes" checked style="position:absolute;opacity:0;width:0;height:0;">
            <span class="hf-seg__txt">Mes</span>
        </label>
        <label for="periodo-1" class="hf-seg ">
            <input type="radio" id="periodo-1" name="periodo" value="anio" style="position:absolute;opacity:0;width:0;height:0;">
            <span class="hf-seg__txt">Año</span>
        </label>
    </div>
    <button type="submit" class="hf-seg-aplicar" style="display:none">Aplicar</button>
</div>
```

```css
.hf-seg-grupo { display:contents; }
.hf-seg-aplicar { display:inline-flex;align-items:center;justify-content:center;
    margin-inline-start:8px;vertical-align:middle;min-height:30px;min-width:24px;padding:6px 14px;
    font-family:var(--hf-font-sans);font-size:12.5px;font-weight:600;
    color:var(--hf-text);background:var(--hf-surface);border:1px solid var(--hf-border-2);
    border-radius:var(--hf-radius-sm);cursor:pointer;
    transition:background var(--hf-dur) var(--hf-ease),border-color var(--hf-dur) var(--hf-ease); }
.hf-seg-aplicar:hover { background:var(--hf-surface-2);border-color:var(--hf-accent); }
.hf-seg-aplicar:focus-visible { outline:3px solid var(--hf-focus, var(--hf-accent, #767676));outline-offset:2px; }
@media (pointer: coarse) {
    .hf-seg-aplicar { min-height:44px;min-width:44px; }
}
.hf-seg { display:inline-flex;align-items:center;justify-content:center;padding:6px 14px;
    font-family:var(--hf-font-sans);font-size:12.5px;font-weight:600;color:var(--hf-muted);
    border-radius:calc(var(--hf-radius-sm) - 2px);cursor:pointer;white-space:nowrap;
    transition:background var(--hf-dur) var(--hf-ease),color var(--hf-dur) var(--hf-ease); }
.hf-seg:hover { color:var(--hf-text); }
.hf-seg input:focus-visible ~ .hf-seg__txt { outline:3px solid var(--hf-focus, var(--hf-accent, #767676));
    outline-offset:2px;border-radius:2px; }
@supports selector(:has(*)) {
    .hf-seg input:focus-visible ~ .hf-seg__txt { outline-width:0; }
    .hf-seg:has(input:checked) { background:var(--hf-surface);color:var(--hf-text);box-shadow:var(--hf-shadow); }
    .hf-seg--on:has(input:not(:checked)) { background:transparent;color:var(--hf-muted);box-shadow:none; }
    .hf-seg:has(input:focus-visible) { outline:3px solid var(--hf-focus, var(--hf-accent, #767676));
        outline-offset:-2px;box-shadow:var(--hf-ring); }
}
.hf-seg--on { background:var(--hf-surface);color:var(--hf-text);box-shadow:var(--hf-shadow); }
```

## tabs

`tabs`: props `tabs` ([clave => etiqueta]), `default` (0), `id`, `label`, `activation` auto|manual. `id` del grupo por omisión: `hf-tabs-<8 hex de sha1>`. La pestaña activa lleva `hf-tab--on` (la pone Alpine; en estático, escribirla a mano) y una línea de 2px en `--hf-accent` sobre el borde inferior.
`tab-panel`: prop `index`; el panel inactivo queda oculto (`x-show`; en estático, `hidden`). Lleva `tabindex="0"` solo si su contenido no tiene nada enfocable. tab-panel no trae CSS propio (`.hf-tabpanel:focus-visible` está en el de tabs).

```html
<div id="hf-tabs-1a2b3c4d">
    <div role="tablist" aria-label="Secciones de la cuenta" style="display:flex;gap:2px;border-bottom:1px solid var(--hf-border);margin-bottom:16px;overflow-x:auto;">
        <button type="button" role="tab" id="hf-tabs-1a2b3c4d-tab-0" aria-controls="hf-tabs-1a2b3c4d-panel-0" aria-selected="true" tabindex="0" class="hf-tab hf-tab--on">Resumen</button>
        <button type="button" role="tab" id="hf-tabs-1a2b3c4d-tab-1" aria-controls="hf-tabs-1a2b3c4d-panel-1" aria-selected="false" tabindex="-1" class="hf-tab">Facturas</button>
    </div>
    <div role="tabpanel" id="hf-tabs-1a2b3c4d-panel-0" aria-labelledby="hf-tabs-1a2b3c4d-tab-0" class="hf-tabpanel" tabindex="0">
        <!-- slot -->
    </div>
    <div role="tabpanel" id="hf-tabs-1a2b3c4d-panel-1" aria-labelledby="hf-tabs-1a2b3c4d-tab-1" class="hf-tabpanel" tabindex="0" hidden>
        <!-- slot -->
    </div>
</div>
```

```css
.hf-tab { position:relative;padding:10px 14px;font-family:var(--hf-font-sans);font-size:13.5px;font-weight:600;
    color:var(--hf-muted);background:transparent;border:none;cursor:pointer;white-space:nowrap;
    transition:color var(--hf-dur) var(--hf-ease); }
.hf-tab:hover { color:var(--hf-text); }
.hf-tab:focus-visible { outline:3px solid var(--hf-focus, var(--hf-accent, #767676)); outline-offset:-2px; box-shadow:var(--hf-ring); border-radius:var(--hf-radius-sm); }
.hf-tab--on { color:var(--hf-accent); }
.hf-tab--on::after { content:"";position:absolute;left:8px;right:8px;bottom:-1px;height:2px;
    background:var(--hf-accent);border-radius:2px 2px 0 0; }
.hf-tabpanel:focus-visible { outline:3px solid var(--hf-focus, var(--hf-accent, #767676)); outline-offset:2px; box-shadow:var(--hf-ring); border-radius:var(--hf-radius-sm); }
```

## avatar

Props: `name`, `src`, `size` sm|md|lg, `tone` accent|neutral. Sin bloque de estilos. Iniciales: primera letra del primer y del último token, en mayúsculas.

| size | lado | font-size |
|---|---|---|
| sm | 26px | 10.5px |
| md | 32px | 12.5px |
| lg | 40px | 15px |

| tone | background | color |
|---|---|---|
| accent | `var(--hf-accent-soft)` | `var(--hf-accent)` |
| neutral | `var(--hf-surface-3)` | `var(--hf-text)` |

```html
<span title="Ana Pérez" aria-label="Ana Pérez" style="display:inline-flex;align-items:center;justify-content:center;flex-shrink:0;width:32px;height:32px;border-radius:50%;overflow:hidden;font-family:var(--hf-font-sans);font-size:12.5px;font-weight:700;background:var(--hf-accent-soft);color:var(--hf-accent);border:1px solid var(--hf-border);">AP</span>

<!-- con foto: sin background/color/border -->
<span title="Ana Pérez" aria-label="Ana Pérez" style="display:inline-flex;align-items:center;justify-content:center;flex-shrink:0;width:32px;height:32px;border-radius:50%;overflow:hidden;font-family:var(--hf-font-sans);font-size:12.5px;font-weight:700;"><img src="/foto.jpg" alt="Ana Pérez" style="width:100%;height:100%;object-fit:cover;"></span>
```

```css
/* sin bloque de estilos */
```

## input / field

`input`: props `label`, `name`, `type` (text), `error`, `hint`, `icon` (SVG crudo a la izquierda), `required`, `requiredText` («obligatorio»), `requiredTextVisible`. `id` = `hf-<name>`; ids de ayuda `hf-<name>-hint` y `hf-<name>-error`.
Medidas: campo `padding:10px 12px` (con ícono `padding-left:36px`), 13.5px, borde 1px `--hf-field-border` (error: `--hf-field-border-error`), radio sm. Etiqueta 12.5px/600. La zona de ayuda/error reserva siempre `min-height:15px`.
`field`: envoltura mínima de la filter-bar (`<label>` con rótulo en mayúsculas + control en el slot); sin bloque de estilos.

```html
<!-- input con etiqueta, ícono, obligatorio y ayuda -->
<div style="display:flex;flex-direction:column;gap:6px;">
    <label for="hf-correo" style="font-family:var(--hf-font-sans);font-size:12.5px;font-weight:600;color:var(--hf-text);">
        Correo<span aria-hidden="true" style="color:var(--hf-danger-fg);margin-left:2px;">*</span><span class="hf-sr"> obligatorio</span>
    </label>
    <div style="position:relative;display:flex;align-items:center;">
        <span aria-hidden="true" style="position:absolute;left:11px;display:inline-flex;color:var(--hf-muted);pointer-events:none;"><svg>…</svg></span>
        <input id="hf-correo" type="email" name="correo" required aria-describedby="hf-correo-hint" class="hf-input" style="width:100%;padding:10px 12px;padding-left:36px;font-family:var(--hf-font-sans);font-size:13.5px;color:var(--hf-text);background:var(--hf-surface);border:1px solid var(--hf-field-border);border-radius:var(--hf-radius-sm);transition:border-color var(--hf-dur) var(--hf-ease),box-shadow var(--hf-dur) var(--hf-ease);">
    </div>
    <div role="status" aria-live="polite" style="display:flex;flex-direction:column;gap:2px;min-height:15px;">
        <span id="hf-correo-hint" style="font-size:11.5px;line-height:15px;color:var(--hf-hint);">Texto de ayuda.</span>
    </div>
</div>

<!-- con error: el input lleva aria-invalid="true", aria-describedby="hf-correo-error" y border:1px solid var(--hf-field-border-error); en la zona de estado: -->
<span id="hf-correo-error" style="display:flex;align-items:flex-start;gap:4px;font-size:11.5px;line-height:15px;font-weight:600;color:var(--hf-danger-fg);background:var(--hf-danger-bg);border-radius:var(--hf-radius-sm);padding:2px 6px;">
    <svg aria-hidden="true" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.6" width="12" height="12" style="flex-shrink:0;margin-top:1px;"><path d="M8 2.5L15 14H1L8 2.5z" stroke-linejoin="round"/><path d="M8 6.5v3.2M8 11.8v.2" stroke-linecap="round"/></svg>
    <span>El correo no es válido.</span>
</span>

<!-- requiredTextVisible: <span class="hf-obl"> (obligatorio)</span> en vez del hf-sr -->

<!-- field -->
<label style="display:flex;flex-direction:column;gap:4px;">
    <span style="font-family:var(--hf-font-sans);font-size:11px;font-weight:600;color:var(--hf-muted);text-transform:uppercase;letter-spacing:.03em;">Estado</span>
    <!-- slot: el control -->
</label>
```

```css
.hf-sr { position:absolute; width:1px; height:1px; padding:0; margin:-1px; overflow:hidden; clip-path:inset(50%); white-space:nowrap; border:0; }
.hf-obl { font-weight:400; font-size:.92em; color:var(--hf-muted); }
.hf-input::placeholder { color: var(--hf-hint); }
.hf-input:focus { outline: 3px solid var(--hf-focus, var(--hf-accent, #767676)); outline-offset: 2px; border-color: var(--hf-accent); box-shadow: var(--hf-ring); }
.hf-input:disabled { background: var(--hf-surface-2); color: var(--hf-muted); cursor: not-allowed; }
```

## Logo

- NO hay logo oficial en el repo: ni SVG ni PNG en `resources/`, `docs/`, `workbench/` ni `ds-bundle/` (lo confirma la sesión dueña del repo y la búsqueda de `*logo*`/`*.svg` fuera de `vendor/`).
- `config/hefesto-ui.php` → `brand.logo` = `env('HEFESTO_UI_BRAND_LOGO')`, **null por omisión**: «null dibuja la marca neutra del paquete (un yunque sobre --hf-brand-dark)». `brand.logo_alt` null → «Logo de {name}».
- Nombre de marca por omisión: `brand.name` = `env('HEFESTO_UI_BRAND_NAME', env('APP_NAME', 'Hefesto'))` → **«Hefesto»**. Otros: `home_url` `/`, `home_label` «Ir al sitio principal», `footer_text` y contacto null.
- El yunque lo dibuja `resources/views/components/brand-logo.blade.php` (viewBox 40, 387 bytes). Tamaños en uso: 40 por omisión, 26 en brand-bar, 52 en brand-footer.
- En `topbar` no se usa el yunque por omisión: la placa muestra el texto `HEF` (tres primeras letras del nombre, mono 13px/700). `dashboard-shell` no muestra logo.

```html
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 40 40" width="40" height="40" role="img" aria-label="Logo de Hefesto" style="flex-shrink:0;display:block;"><rect width="40" height="40" rx="9" fill="var(--hf-brand-dark, #223b59)"/><rect x="6" y="31" width="28" height="3" rx="1.5" fill="var(--hf-brand-accent, #feaf84)"/><path d="M9 13h22l-4 6h-5v5h4v3H14v-3h4v-5h-5z" fill="#ffffff"/></svg>
```

## Íconos

El kit NO usa un set de íconos (ni Heroicons ni Lucide): cada vista dibuja su SVG en línea. No hay componente `<x-hefesto::icon>` ni invocación por nombre; los props `icon`/`icono` reciben el SVG crudo como cadena.
Convención de los SVG propios: `fill="none" stroke="currentColor"`, `stroke-linecap="round"` y `stroke-linejoin="round"` en los trazos; viewBox 16, 20 o 24 según el tamaño; `stroke-width` entre 1.5 y 2 (1.8 en viewBox 20, 1.6 en viewBox 24 y en los de 12px, 2 en los marcadores del stepper).
Tamaño que impone cada contenedor: `nav-item` y `nav-grupo` 18×18 · `button` 15×15 · `alert` 16×16 · `empty-state` 24×24 dentro de una placa de 52×52.

### Íconos propios del kit (literal, origin/develop)

```html
<!-- alert-ok / toast ok: círculo con check (alert.blade.php) -->
<svg viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="1.8" width="16" height="16"><circle cx="10" cy="10" r="7.5"/><path d="M6.6 10.3l2.3 2.3 4.6-4.9" stroke-linecap="round" stroke-linejoin="round"/></svg>
<!-- alert-warn: triángulo de advertencia (alert.blade.php) -->
<svg viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="1.8" width="16" height="16"><path d="M10 3.2L18 17H2L10 3.2z" stroke-linejoin="round"/><path d="M10 8.2v4M10 14.4v.2" stroke-linecap="round"/></svg>
<!-- alert-danger: octágono con equis (alert.blade.php) -->
<svg viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="1.8" width="16" height="16"><path d="M6.7 2.5h6.6l4.2 4.2v6.6l-4.2 4.2H6.7l-4.2-4.2V6.7z" stroke-linejoin="round"/><path d="M7.5 7.5l5 5M12.5 7.5l-5 5" stroke-linecap="round"/></svg>
<!-- alert-info: círculo con i (alert.blade.php) -->
<svg viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="1.8" width="16" height="16"><circle cx="10" cy="10" r="7.5"/><path d="M10 9.2v4.6M10 6.4v.2" stroke-linecap="round"/></svg>
<!-- error de campo: triángulo chico (input, select, textarea, checkbox, radio-group, switch, combobox) -->
<svg aria-hidden="true" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.6" width="12" height="12" style="flex-shrink:0;margin-top:1px;"><path d="M8 2.5L15 14H1L8 2.5z" stroke-linejoin="round"/><path d="M8 6.5v3.2M8 11.8v.2" stroke-linecap="round"/></svg>
<!-- check (stepper, paso completado) -->
<svg aria-hidden="true" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2" width="12" height="12"><path d="M3.5 8.5l3 3 6-6.5" stroke-linecap="round" stroke-linejoin="round"/></svg>
<!-- check (combobox, opción elegida) -->
<svg aria-hidden="true" viewBox="0 0 16 16" fill="none" stroke="var(--hf-accent)" stroke-width="2" width="13" height="13" style="flex-shrink:0;"><path d="M3 8.5l3.2 3.2L13 5" stroke-linecap="round" stroke-linejoin="round"/></svg>
<!-- equis (stepper, paso con error) -->
<svg aria-hidden="true" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2" width="12" height="12"><path d="M4.5 4.5l7 7M11.5 4.5l-7 7" stroke-linecap="round"/></svg>
<!-- guion (stepper, paso omitido) -->
<svg aria-hidden="true" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2" width="12" height="12"><path d="M4 8h8" stroke-linecap="round"/></svg>
<!-- cerrar / equis (modal, drawer) -->
<svg viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="1.8" width="16" height="16"><path d="M5 5l10 10M15 5L5 15" stroke-linecap="round"/></svg>
<!-- menú hamburguesa / bars-3 (dashboard-shell) -->
<svg viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="1.8" width="20" height="20" aria-hidden="true"><path d="M3 6h14M3 10h14M3 14h14" stroke-linecap="round"/></svg>
<!-- chevron derecha (nav-grupo; gira 90° al abrir) -->
<svg class="hf-navg__chevron" viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="1.8" width="14" height="14" aria-hidden="true"><path d="M7 5l5 5-5 5" stroke-linecap="round" stroke-linejoin="round"/></svg>
<!-- chevron derecha chico (breadcrumb, separador) -->
<svg viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.5" width="13" height="13"><path d="M6 4l4 4-4 4" stroke-linecap="round" stroke-linejoin="round"/></svg>
<!-- chevron abajo (accordion 15px stroke 1.8; select 14px stroke 1.6) -->
<svg viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.8" width="15" height="15" aria-hidden="true"><path d="M4 6l4 4 4-4" stroke-linecap="round" stroke-linejoin="round"/></svg>
<!-- lupa 24 (empty-state) -->
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" width="24" height="24"><circle cx="11" cy="11" r="7"/><path d="M21 21l-4.3-4.3" stroke-linecap="round"/></svg>
<!-- lupa 20 (command-palette) -->
<svg viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="1.6" width="15" height="15" aria-hidden="true"><circle cx="9" cy="9" r="6"/><path d="M18 18l-4.5-4.5" stroke-linecap="round"/></svg>
<!-- bandeja vacía (empty-state, modo no-data) -->
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" width="24" height="24"><path d="M3 13h4l1.6 2.6h6.8L17 13h4" stroke-linecap="round" stroke-linejoin="round"/><path d="M5.6 5h12.8l2.6 8v3.4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V13z" stroke-linejoin="round"/></svg>
<!-- reloj (sesion-guardia) -->
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" width="20" height="20" aria-hidden="true"><circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 2" stroke-linecap="round" stroke-linejoin="round"/></svg>
<!-- candado (pantalla-bloqueo) -->
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" width="17" height="17" aria-hidden="true"><rect x="5" y="11" width="14" height="9" rx="2"/><path d="M8 11V7.5a4 4 0 018 0V11" stroke-linecap="round"/></svg>
<!-- subir archivo (file-dropzone) -->
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" width="24" height="24"><path d="M12 16V4m0 0L8 8m4-4l4 4" stroke-linecap="round" stroke-linejoin="round"/><path d="M4 16v2a2 2 0 002 2h12a2 2 0 002-2v-2" stroke-linecap="round"/></svg>
<!-- copiar (pantalla-resultado) -->
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" width="15" height="15" aria-hidden="true"><rect x="9" y="9" width="11" height="11" rx="2"/><path d="M5 15H4a1 1 0 01-1-1V4a1 1 0 011-1h10a1 1 0 011 1v1" stroke-linecap="round"/></svg>
<!-- imprimir (pantalla-resultado) -->
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7" width="16" height="16" aria-hidden="true"><path d="M7 9V3.8h10V9" stroke-linejoin="round"/><rect x="3.5" y="9" width="17" height="7.5" rx="2"/><path d="M7 14.5h10v5.7H7z" stroke-linejoin="round"/></svg>
<!-- pantalla / dispositivo (ajustes-cuenta) -->
<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" width="18" height="18"><rect x="2.8" y="4.5" width="18.4" height="12" rx="2"/><path d="M8.5 20h7" stroke-linecap="round"/></svg>
<!-- triángulo arriba / abajo (stat, variación; relleno, no trazo) -->
<svg aria-hidden="true" width="12" height="12" viewBox="0 0 12 12"><path d="M6 1.5 11 10.5H1Z" fill="currentColor"/></svg>
<svg aria-hidden="true" width="12" height="12" viewBox="0 0 12 12"><path d="M6 10.5 1 1.5h10Z" fill="currentColor"/></svg>
```

De la lista pedida, el kit SOLO tiene equivalente propio de: magnifying-glass (lupa), check, check-circle (alert-ok), clock (reloj), exclamation-triangle (alert-warn), bars-3 (hamburguesa) y chevron-down. No existen en el kit: home, squares-2x2, shopping-bag, cube, credit-card, users, shield-check, chart-bar, question-mark-circle, lifebuoy, globe-alt, bell, arrow-right, arrow-top-right-on-square, document-text, cog-6-tooth. Las flechas de las tablas son caracteres (`↑ ↓ ↕`) y el enlace externo de brand-bar es el carácter `↗`.

### Anexo: Heroicons outline 24 (NO es parte del kit)

Está en `vendor/` solo porque Filament (dependencia de desarrollo, `filament/filament ^5.12.2`) arrastra `blade-ui-kit/blade-heroicons` (Heroicons ^2.2). Ningún componente del kit lo invoca. Va acá por si hace falta cubrir los íconos que el kit no dibuja; para que no desentonen con los propios, pasarlos por `nav-item` (los fuerza a 18×18) y considerar subir `stroke-width` de 1.5 a 1.6–1.8.
Ruta: `/home/cesar/Dev/personal/hefesto-laravel-ui/vendor/blade-ui-kit/blade-heroicons/resources/svg/o-<nombre>.svg` (prefijo `o-` = outline). Valores de origen: viewBox 24, `stroke-width="1.5"`, `stroke="currentColor"`, `fill="none"`, sin width/height.
Licencia: MIT. `vendor/blade-ui-kit/blade-heroicons/LICENSE.md` dice «The MIT License (MIT) — Copyright (c) Dries Vints» (el empaquetado Blade); los dibujos son Heroicons de Tailwind Labs, también MIT (ese LICENSE no viene en el vendor: no verificado acá).

```html
<!-- home -->
<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" aria-hidden="true" data-slot="icon"> <path stroke-linecap="round" stroke-linejoin="round" d="m2.25 12 8.954-8.955c.44-.439 1.152-.439 1.591 0L21.75 12M4.5 9.75v10.125c0 .621.504 1.125 1.125 1.125H9.75v-4.875c0-.621.504-1.125 1.125-1.125h2.25c.621 0 1.125.504 1.125 1.125V21h4.125c.621 0 1.125-.504 1.125-1.125V9.75M8.25 21h8.25"/></svg>
<!-- squares-2x2 -->
<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" aria-hidden="true" data-slot="icon"> <path stroke-linecap="round" stroke-linejoin="round" d="M3.75 6A2.25 2.25 0 0 1 6 3.75h2.25A2.25 2.25 0 0 1 10.5 6v2.25a2.25 2.25 0 0 1-2.25 2.25H6a2.25 2.25 0 0 1-2.25-2.25V6ZM3.75 15.75A2.25 2.25 0 0 1 6 13.5h2.25a2.25 2.25 0 0 1 2.25 2.25V18a2.25 2.25 0 0 1-2.25 2.25H6A2.25 2.25 0 0 1 3.75 18v-2.25ZM13.5 6a2.25 2.25 0 0 1 2.25-2.25H18A2.25 2.25 0 0 1 20.25 6v2.25A2.25 2.25 0 0 1 18 10.5h-2.25a2.25 2.25 0 0 1-2.25-2.25V6ZM13.5 15.75a2.25 2.25 0 0 1 2.25-2.25H18a2.25 2.25 0 0 1 2.25 2.25V18A2.25 2.25 0 0 1 18 20.25h-2.25A2.25 2.25 0 0 1 13.5 18v-2.25Z"/></svg>
<!-- shopping-bag -->
<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" aria-hidden="true" data-slot="icon"> <path stroke-linecap="round" stroke-linejoin="round" d="M15.75 10.5V6a3.75 3.75 0 1 0-7.5 0v4.5m11.356-1.993 1.263 12c.07.665-.45 1.243-1.119 1.243H4.25a1.125 1.125 0 0 1-1.12-1.243l1.264-12A1.125 1.125 0 0 1 5.513 7.5h12.974c.576 0 1.059.435 1.119 1.007ZM8.625 10.5a.375.375 0 1 1-.75 0 .375.375 0 0 1 .75 0Zm7.5 0a.375.375 0 1 1-.75 0 .375.375 0 0 1 .75 0Z"/></svg>
<!-- cube -->
<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" aria-hidden="true" data-slot="icon"> <path stroke-linecap="round" stroke-linejoin="round" d="m21 7.5-9-5.25L3 7.5m18 0-9 5.25m9-5.25v9l-9 5.25M3 7.5l9 5.25M3 7.5v9l9 5.25m0-9v9"/></svg>
<!-- credit-card -->
<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" aria-hidden="true" data-slot="icon"> <path stroke-linecap="round" stroke-linejoin="round" d="M2.25 8.25h19.5M2.25 9h19.5m-16.5 5.25h6m-6 2.25h3m-3.75 3h15a2.25 2.25 0 0 0 2.25-2.25V6.75A2.25 2.25 0 0 0 19.5 4.5h-15a2.25 2.25 0 0 0-2.25 2.25v10.5A2.25 2.25 0 0 0 4.5 19.5Z"/></svg>
<!-- users -->
<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" aria-hidden="true" data-slot="icon"> <path stroke-linecap="round" stroke-linejoin="round" d="M15 19.128a9.38 9.38 0 0 0 2.625.372 9.337 9.337 0 0 0 4.121-.952 4.125 4.125 0 0 0-7.533-2.493M15 19.128v-.003c0-1.113-.285-2.16-.786-3.07M15 19.128v.106A12.318 12.318 0 0 1 8.624 21c-2.331 0-4.512-.645-6.374-1.766l-.001-.109a6.375 6.375 0 0 1 11.964-3.07M12 6.375a3.375 3.375 0 1 1-6.75 0 3.375 3.375 0 0 1 6.75 0Zm8.25 2.25a2.625 2.625 0 1 1-5.25 0 2.625 2.625 0 0 1 5.25 0Z"/></svg>
<!-- shield-check -->
<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" aria-hidden="true" data-slot="icon"> <path stroke-linecap="round" stroke-linejoin="round" d="M9 12.75 11.25 15 15 9.75m-3-7.036A11.959 11.959 0 0 1 3.598 6 11.99 11.99 0 0 0 3 9.749c0 5.592 3.824 10.29 9 11.623 5.176-1.332 9-6.03 9-11.622 0-1.31-.21-2.571-.598-3.751h-.152c-3.196 0-6.1-1.248-8.25-3.285Z"/></svg>
<!-- chart-bar -->
<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" aria-hidden="true" data-slot="icon"> <path stroke-linecap="round" stroke-linejoin="round" d="M3 13.125C3 12.504 3.504 12 4.125 12h2.25c.621 0 1.125.504 1.125 1.125v6.75C7.5 20.496 6.996 21 6.375 21h-2.25A1.125 1.125 0 0 1 3 19.875v-6.75ZM9.75 8.625c0-.621.504-1.125 1.125-1.125h2.25c.621 0 1.125.504 1.125 1.125v11.25c0 .621-.504 1.125-1.125 1.125h-2.25a1.125 1.125 0 0 1-1.125-1.125V8.625ZM16.5 4.125c0-.621.504-1.125 1.125-1.125h2.25C20.496 3 21 3.504 21 4.125v15.75c0 .621-.504 1.125-1.125 1.125h-2.25a1.125 1.125 0 0 1-1.125-1.125V4.125Z"/></svg>
<!-- question-mark-circle -->
<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" aria-hidden="true" data-slot="icon"> <path stroke-linecap="round" stroke-linejoin="round" d="M9.879 7.519c1.171-1.025 3.071-1.025 4.242 0 1.172 1.025 1.172 2.687 0 3.712-.203.179-.43.326-.67.442-.745.361-1.45.999-1.45 1.827v.75M21 12a9 9 0 1 1-18 0 9 9 0 0 1 18 0Zm-9 5.25h.008v.008H12v-.008Z"/></svg>
<!-- lifebuoy -->
<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" aria-hidden="true" data-slot="icon"> <path stroke-linecap="round" stroke-linejoin="round" d="M16.712 4.33a9.027 9.027 0 0 1 1.652 1.306c.51.51.944 1.064 1.306 1.652M16.712 4.33l-3.448 4.138m3.448-4.138a9.014 9.014 0 0 0-9.424 0M19.67 7.288l-4.138 3.448m4.138-3.448a9.014 9.014 0 0 1 0 9.424m-4.138-5.976a3.736 3.736 0 0 0-.88-1.388 3.737 3.737 0 0 0-1.388-.88m2.268 2.268a3.765 3.765 0 0 1 0 2.528m-2.268-4.796a3.765 3.765 0 0 0-2.528 0m4.796 4.796c-.181.506-.475.982-.88 1.388a3.736 3.736 0 0 1-1.388.88m2.268-2.268 4.138 3.448m0 0a9.027 9.027 0 0 1-1.306 1.652c-.51.51-1.064.944-1.652 1.306m0 0-3.448-4.138m3.448 4.138a9.014 9.014 0 0 1-9.424 0m5.976-4.138a3.765 3.765 0 0 1-2.528 0m0 0a3.736 3.736 0 0 1-1.388-.88 3.737 3.737 0 0 1-.88-1.388m2.268 2.268L7.288 19.67m0 0a9.024 9.024 0 0 1-1.652-1.306 9.027 9.027 0 0 1-1.306-1.652m0 0 4.138-3.448M4.33 16.712a9.014 9.014 0 0 1 0-9.424m4.138 5.976a3.765 3.765 0 0 1 0-2.528m0 0c.181-.506.475-.982.88-1.388a3.736 3.736 0 0 1 1.388-.88m-2.268 2.268L4.33 7.288m6.406 1.18L7.288 4.33m0 0a9.024 9.024 0 0 0-1.652 1.306A9.025 9.025 0 0 0 4.33 7.288"/></svg>
<!-- globe-alt -->
<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" aria-hidden="true" data-slot="icon"> <path stroke-linecap="round" stroke-linejoin="round" d="M12 21a9.004 9.004 0 0 0 8.716-6.747M12 21a9.004 9.004 0 0 1-8.716-6.747M12 21c2.485 0 4.5-4.03 4.5-9S14.485 3 12 3m0 18c-2.485 0-4.5-4.03-4.5-9S9.515 3 12 3m0 0a8.997 8.997 0 0 1 7.843 4.582M12 3a8.997 8.997 0 0 0-7.843 4.582m15.686 0A11.953 11.953 0 0 1 12 10.5c-2.998 0-5.74-1.1-7.843-2.918m15.686 0A8.959 8.959 0 0 1 21 12c0 .778-.099 1.533-.284 2.253m0 0A17.919 17.919 0 0 1 12 16.5c-3.162 0-6.133-.815-8.716-2.247m0 0A9.015 9.015 0 0 1 3 12c0-1.605.42-3.113 1.157-4.418"/></svg>
<!-- magnifying-glass -->
<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" aria-hidden="true" data-slot="icon"> <path stroke-linecap="round" stroke-linejoin="round" d="m21 21-5.197-5.197m0 0A7.5 7.5 0 1 0 5.196 5.196a7.5 7.5 0 0 0 10.607 10.607Z"/></svg>
<!-- bell -->
<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" aria-hidden="true" data-slot="icon"> <path stroke-linecap="round" stroke-linejoin="round" d="M14.857 17.082a23.848 23.848 0 0 0 5.454-1.31A8.967 8.967 0 0 1 18 9.75V9A6 6 0 0 0 6 9v.75a8.967 8.967 0 0 1-2.312 6.022c1.733.64 3.56 1.085 5.455 1.31m5.714 0a24.255 24.255 0 0 1-5.714 0m5.714 0a3 3 0 1 1-5.714 0"/></svg>
<!-- check -->
<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" aria-hidden="true" data-slot="icon"> <path stroke-linecap="round" stroke-linejoin="round" d="m4.5 12.75 6 6 9-13.5"/></svg>
<!-- check-circle -->
<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" aria-hidden="true" data-slot="icon"> <path stroke-linecap="round" stroke-linejoin="round" d="M9 12.75 11.25 15 15 9.75M21 12a9 9 0 1 1-18 0 9 9 0 0 1 18 0Z"/></svg>
<!-- clock -->
<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" aria-hidden="true" data-slot="icon"> <path stroke-linecap="round" stroke-linejoin="round" d="M12 6v6h4.5m4.5 0a9 9 0 1 1-18 0 9 9 0 0 1 18 0Z"/></svg>
<!-- exclamation-triangle -->
<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" aria-hidden="true" data-slot="icon"> <path stroke-linecap="round" stroke-linejoin="round" d="M12 9v3.75m-9.303 3.376c-.866 1.5.217 3.374 1.948 3.374h14.71c1.73 0 2.813-1.874 1.948-3.374L13.949 3.378c-.866-1.5-3.032-1.5-3.898 0L2.697 16.126ZM12 15.75h.007v.008H12v-.008Z"/></svg>
<!-- arrow-right -->
<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" aria-hidden="true" data-slot="icon"> <path stroke-linecap="round" stroke-linejoin="round" d="M13.5 4.5 21 12m0 0-7.5 7.5M21 12H3"/></svg>
<!-- arrow-top-right-on-square -->
<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" aria-hidden="true" data-slot="icon"> <path stroke-linecap="round" stroke-linejoin="round" d="M13.5 6H5.25A2.25 2.25 0 0 0 3 8.25v10.5A2.25 2.25 0 0 0 5.25 21h10.5A2.25 2.25 0 0 0 18 18.75V10.5m-10.5 6L21 3m0 0h-5.25M21 3v5.25"/></svg>
<!-- bars-3 -->
<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" aria-hidden="true" data-slot="icon"> <path stroke-linecap="round" stroke-linejoin="round" d="M3.75 6.75h16.5M3.75 12h16.5m-16.5 5.25h16.5"/></svg>
<!-- chevron-down -->
<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" aria-hidden="true" data-slot="icon"> <path stroke-linecap="round" stroke-linejoin="round" d="m19.5 8.25-7.5 7.5-7.5-7.5"/></svg>
<!-- document-text -->
<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" aria-hidden="true" data-slot="icon"> <path stroke-linecap="round" stroke-linejoin="round" d="M19.5 14.25v-2.625a3.375 3.375 0 0 0-3.375-3.375h-1.5A1.125 1.125 0 0 1 13.5 7.125v-1.5a3.375 3.375 0 0 0-3.375-3.375H8.25m0 12.75h7.5m-7.5 3H12M10.5 2.25H5.625c-.621 0-1.125.504-1.125 1.125v17.25c0 .621.504 1.125 1.125 1.125h12.75c.621 0 1.125-.504 1.125-1.125V11.25a9 9 0 0 0-9-9Z"/></svg>
<!-- cog-6-tooth -->
<svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" aria-hidden="true" data-slot="icon"> <path stroke-linecap="round" stroke-linejoin="round" d="M9.594 3.94c.09-.542.56-.94 1.11-.94h2.593c.55 0 1.02.398 1.11.94l.213 1.281c.063.374.313.686.645.87.074.04.147.083.22.127.325.196.72.257 1.075.124l1.217-.456a1.125 1.125 0 0 1 1.37.49l1.296 2.247a1.125 1.125 0 0 1-.26 1.431l-1.003.827c-.293.241-.438.613-.43.992a7.723 7.723 0 0 1 0 .255c-.008.378.137.75.43.991l1.004.827c.424.35.534.955.26 1.43l-1.298 2.247a1.125 1.125 0 0 1-1.369.491l-1.217-.456c-.355-.133-.75-.072-1.076.124a6.47 6.47 0 0 1-.22.128c-.331.183-.581.495-.644.869l-.213 1.281c-.09.543-.56.94-1.11.94h-2.594c-.55 0-1.019-.398-1.11-.94l-.213-1.281c-.062-.374-.312-.686-.644-.87a6.52 6.52 0 0 1-.22-.127c-.325-.196-.72-.257-1.076-.124l-1.217.456a1.125 1.125 0 0 1-1.369-.49l-1.297-2.247a1.125 1.125 0 0 1 .26-1.431l1.004-.827c.292-.24.437-.613.43-.991a6.932 6.932 0 0 1 0-.255c.007-.38-.138-.751-.43-.992l-1.004-.827a1.125 1.125 0 0 1-.26-1.43l1.297-2.247a1.125 1.125 0 0 1 1.37-.491l1.216.456c.356.133.751.072 1.076-.124.072-.044.146-.086.22-.128.332-.183.582-.495.644-.869l.214-1.28Z"/> <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 1 1-6 0 3 3 0 0 1 6 0Z"/></svg>
```

## Clases globales

`resources/css/hefesto-ui.css` solo trae tokens, `[x-cloak]` y el bloque de impresión: NO define `.hf-num`, `.hf-row--*` ni la franja. Esas clases viajan en el bloque de estilos de cada componente (DESIGN §7), así que en HTML estático hay que pegarlas a mano:

```css
/* resources/css/hefesto-ui.css */
[x-cloak] { display: none !important; }

/* .hf-num — mono tabular para cifras, RUT y folios.
   Declarada en data-table, record-list, description-list (y date-input, rut-input, pii, file-dropzone). */
.hf-num { font-family: var(--hf-font-mono); font-variant-numeric: tabular-nums; }
/* stat la declara acotada: */
.hf-stat .hf-num { font-family:var(--hf-font-mono); font-variant-numeric:tabular-nums; }

/* .hf-sr — solo lector de pantalla (data-table, sortable-table, description-list, input, …) */
.hf-sr { position:absolute; width:1px; height:1px; padding:0; margin:-1px; overflow:hidden; clip-path:inset(50%); white-space:nowrap; border:0; }

/* Fila y franja de estado (data-table.blade.php). Solo existe la variante danger. */
.hf-data-body td, [data-hf-row] td { padding:var(--mdt-cell-py, 8px) var(--mdt-cell-px, 12px); border-bottom: 1px solid var(--hf-border); white-space: nowrap; color: var(--hf-text); }
[data-hf-row]:hover { background: var(--hf-surface-2); }
[data-hf-row].hf-row--danger { position: relative; }
[data-hf-row].hf-row--danger td:first-child { box-shadow: inset 3px 0 0 var(--hf-danger-fg); }
[data-hf-row].hf-row--danger td:first-child { color: var(--hf-danger-fg); font-weight: 600; }
/* con selectable, la celda en rojo es la segunda (la primera es la casilla): */
.hf-dt--pick [data-hf-row].hf-row--danger td:nth-child(2) { color: var(--hf-danger-fg); font-weight: 600; }

/* Equivalente en sortable-table */
.hf-st__danger td:first-of-type { box-shadow:inset 3px 0 0 var(--hf-danger-fg); }
.hf-st__danger .hf-st__first { color:var(--hf-danger-fg); font-weight:600; }

/* Franja de marca (brand-stripe.blade.php): tres bandas */
.hf-brand-stripe { display: flex; width: 100%; height: var(--franja-alto, 5px); flex-shrink: 0; }
.hf-brand-stripe > i { flex: 1; border-top: var(--franja-alto, 5px) solid; }
/* dentro de las cabeceras va pegada arriba y se oculta si hay brand-bar */
.hf-topbar__franja { position: absolute; top: 0; left: 0; right: 0; }
body:has(.hf-brand-bar) .hf-topbar__franja { display: none; }
.hf-ds__franja{ position:absolute; top:0; left:0; right:0; }
body:has(.hf-brand-bar) .hf-ds__franja{ display:none; }
```

Inconsistencia del repo a tener presente: DESIGN.md §9 y un comentario de `hefesto-ui-filament.css` hablan de un «cinturón institucional de siete colores», pero `brand-stripe` en develop dibuja TRES bandas (brasa, acero, oro) y no hay ninguna clase de «cinturón» de siete colores en las vistas ni en `hefesto-ui.css`. Para el panel de cliente vale la de tres.

## Reglas de composición

DESIGN.md es un contrato de tokens y no una guía de maquetación: no fija escala de espaciado ni retícula. Lo que sí se desprende de él y de los armazones:

1. Ningún color literal en un componente: todo sale de `var(--hf-*)`; excepciones `transparent`, `currentColor`, `inherit` y los cinco `--hf-brand-*` (solo franjas y fondos, nunca texto sobre superficie clara).
2. Firma del sistema (DESIGN §9): franja de estado en el borde de la fila (`<tr data-hf-row class="hf-row--danger">`, no una insignia suelta), cifras/RUT en mono tabular (`.hf-num`) y la franja de marca en las bandas, no en el texto.
3. Un solo `<h1>` por pantalla, el de `page-header`: 24px/800, `line-height:1.15`, `letter-spacing:-.02em`; eyebrow mono 11px/600 mayúsculas en `--hf-accent`; subtítulo 14px `--hf-muted`, máx. 60ch; `margin-bottom:20px`.
4. Jerarquía tipográfica en uso: h1 24/800 · título de tabla 15/700 · título de tarjeta 14/700 · cuerpo 13–13.5px · tabla 12.5px · cabecera de tabla y rótulos 11px/700 mayúsculas · mono 10–11px para sellos y secciones de menú. Cifras: kpi 28px, stat 26px (mono, 700).
5. Lienzo: `dashboard-shell` → `main` con `padding:24px`, `max-width:1280px`; `app-shell` → `max-width:1200px`, `padding:24px 16px 48px`; barra superior de 56px (52px en oscuro); barra lateral de 240px con `padding:16px 12px`.
6. Radios: 7px controles (`--hf-radius-sm`), 10px kpi/stat/alert/tablas (`--hf-radius`), 14px tarjetas (`--hf-radius-lg`), 999px píldoras. Sombras: `--hf-shadow` en reposo, `--hf-shadow-md` al pasar el puntero.
7. Espaciados que repiten los componentes: tarjeta 18px (cabecera `14px 18px`), kpi/stat `16px 18px`, alert `12px 14px`; separación entre KPI en el ejemplo del README: `gap:12px` con `margin-bottom:18px`.
8. Densidad: tabla cómoda por omisión (celda `8px 12px`); la compacta (`4px 8px`) se elige por tabla o con `<html data-hf-densidad="compacta">`.
9. El estado nunca va solo en color: siempre texto, forma o `aria-current` (por eso las píldoras de tono de timeline/record-item son grises y llevan texto).
10. Foco = `outline:3px solid var(--hf-focus)` con `outline-offset:2px` (−2px en ítems de menú y pestañas); toda transición usa `var(--hf-dur)`/`var(--hf-ease)`, y los avances (ring, donut, progress, barras) `var(--hf-dur-slow)`. Tema: claro en `:root`; oscuro con `data-hf-theme="dark"`, `.dark`, `data-theme="dark"` o la preferencia del sistema; `data-hf-theme="light"` lo congela.

## ds-bundle

`ds-bundle/` no está versionado (no existe en `origin/develop`; es una carpeta sin seguimiento del working tree, creada el 30-nov). `_ds_needs_recompile` es un marcador de 24 bytes (`{"by":"design-sync-cli"}`) que deja la herramienta de sincronización de diseño (`design-sync-cli` / `cc-design-sync`) para señalar que el paquete debe recompilarse.
`_ds_bundle.js` tiene 0 componentes porque esa herramienta empaqueta bibliotecas de componentes React/JS (`"shape":"package"`, `.pkg-entry.mjs` vacío, `storybookStatic: null`, `exported: []`) y este kit es Blade: no hay nada que exportar a `window.HefestoUi`. Lo único con contenido es `_ds_bundle.css` (24 KB, los tokens); el README del bundle lo dice tal cual: «All 0 components are the real upstream code».
