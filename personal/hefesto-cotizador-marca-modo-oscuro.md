# Cotizador: marca Hefesto en el encabezado y modo oscuro AA — plan `marca-modo-oscuro`

Fecha: 2026-11-21. Entidad: Hefesto. Repo: `~/Dev/personal/hefesto-cotizador`, rama
`feature/claude-integracion-20261121` (main + `feature/claude-cotizador` + `fix/candados-hook-y-ci`;
`fix/cve-2026-126714-php-session` ya estaba en main, fusionado por otra sesión a las 12:36).

## Qué cambió (solo `frontend-astro/`)

- Encabezado: «Portal Institucional» → «Hefesto Cotizador»; títulos de portada y de recursos; pie sin
  mención a VPN/Tunnel/Headless; `<meta name="color-scheme" content="light dark">`.
- Modo oscuro: `@media (prefers-color-scheme: dark) :root:not([data-theme="light"])` y
  `:root[data-theme="dark"]`, con tokens semánticos nuevos (`--hf-on-accent`, `--hf-field-border`,
  `--hf-focus`, `--hf-topbar-*`). Los primitivos generados de `marca.css` quedan intactos.
- Arreglos AA también en modo claro: anillo de foco (era 1.8:1), bordes de campos (1.4:1 y 1.9:1),
  botón ghost en hover (4.2:1).
- Alcance funcional del cotizador sin cambios.

## Verificación

- `node --test frontend-astro/tests/*.test.mjs`: 18 pasan (6 nuevos que calculan el contraste de 25 pares
  en ambos modos); `tsc`, build (7 páginas), a11y estática y encabezados de todas las páginas en verde.
- `red-team-fuzzer` y `universal-pattern-detector --with-semgrep`: 0 ALTO, 0 MEDIO.
- Comprobación en navegador (Playwright): colores computados en claro, oscuro y forzado por `data-theme`;
  el foco por teclado se ve en oscuro.

## Revisión

Constructor: Codex (MiniMax no respondió). Ronda 1: CAMBIOS de las compuertas (faltaba el verde de la
Tarea 1, y el test se había copiado con dos mensajes distintos). Ronda 2: Codex **APROBADO** (salida 0).
