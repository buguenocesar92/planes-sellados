# hefesto-laravel-ui — pendientes de /design-sync (1-dic)

Fuente: `~/.local/state/design-sync/hefesto.pendientes` (17 entradas, 16 archivos distintos: `skeleton` figura dos veces).
`/design-sync` lo corre César. Conviene correrlo **después** de fusionar #17, #18 y el barrido de CSS seguro, para
sincronizar una sola vez; hoy solo el botón está en `develop`.

| # | Archivo del kit | De qué carril viene | ¿Ya está en develop? |
|---|---|---|---|
| 1 | `resources/views/components/button.blade.php` | ui-boton-estados (PR #12) | sí |
| 2 | `resources/views/components/skeleton.blade.php` | skeleton-css-seguro (PR #17, borrador) y barrido | no |
| 3 | `resources/css/hefesto-ui-filament.css` | filament-foco-visible (PR #18, borrador) | no |
| 4 | `resources/views/components/sidebar.blade.php` | barrido de CSS seguro (rama `bugfix/claude-style-css-seguro-barrido`, dev-77) | no |
| 5 | `resources/views/components/popover.blade.php` | ídem | no |
| 6 | `resources/views/components/app-shell.blade.php` | ídem | no |
| 7 | `resources/views/components/brand-stripe.blade.php` | ídem | no |
| 8 | `resources/views/components/dropdown.blade.php` | ídem | no |
| 9 | `resources/views/components/modal.blade.php` | ídem | no |
| 10 | `resources/views/components/drawer.blade.php` | ídem | no |
| 11 | `resources/views/components/data-table.blade.php` | ídem | no |
| 12 | `resources/views/components/ring.blade.php` | ídem | no |
| 13 | `resources/views/components/chart-donut.blade.php` | ídem | no |
| 14 | `resources/views/components/chart-bar.blade.php` | ídem | no |
| 15 | `resources/views/components/sortable-table.blade.php` | ídem | no |
| 16 | `resources/views/components/combobox.blade.php` | ídem | no |

Notas:
- Las rutas de la cola apuntan a `/tmp/ai-worktrees/...`, que se borró con el reinicio; lo que vale es el nombre del
  componente. Sincronizar desde `develop` una vez fusionado, no desde esas rutas.
- Se sumarán a la cola (carriles abiertos el 1-dic por dev-2c [e595f7] y dev-77): `otp-input` (A4), `rut-input`,
  `date-input`, `rating`, `segmented`, `selector-tema` (A1–A3), las dos hojas de tokens (`kit-tokens-base`) y el
  botón multistack (`kit-cimientos-boton`).
- El cambio del barrido es interno (validación de valores de `style`); salvo `skeleton`, no debería cambiar lo que
  se ve. El de #18 sí cambia lo visible (contorno de foco en el panel).
