# Plan u3-linea-hefesto — panel.css con los tokens de la línea Hefesto

Repo `hefesto-scaffold` (Hefesto) · worktree `~/ai-worktrees/hefesto-u3-primer-uso` · rama `feature/u3-primer-uso`
(después de u3-correcciones). Origen: orden de César del 1-dic («deben seguir todas las plataformas la línea original
de Hefesto») y respuesta del kit (dev-2c): nada de hexadecimales ni fuentes fijas en el panel; solo `var(--hf-*)` y
componentes `x-hefesto::*`. Decisión de marca de César (1-dic): paleta del sitio hefesto-studio.cl, estructura del
artifact del kit, y en el código **siempre `var(--hf-*)`**: los valores los pone el kit, el panel solo cita tokens.

## Reglas del carril

- Sellado con `ARQ_CRITICA_PLAN=0`: el carril no es zona sensible (solo cambia colores de `public/css/panel.css` a tokens `var(--hf-*)` y un comentario; no toca auth, datos, permisos, rutas ni CSP). Regla dev-8a del 1-dic.
- Constructor: MiniMax si la sonda da saldo; si no, sonnet o haiku headless (`ARQUITECTO_ESTRICTO=0 claude -p --model sonnet`). **Nunca `fable`.**

- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Cada verificación con
  `bash $S/verificar.sh u3-linea-hefesto <N|final> [--rojo] '<comando>'`.
- Todo comando Bash empieza con `export PATH="$HOME/.local/bin:$HOME/bin:$PATH";` (el PATH de la sesión no los trae).
- Pest SIEMPRE con `~/bin/carga-segura u3l-tN -- bash .superpowers/minimax/u3-primer-uso/pest.sh <rutas>`.
- **Carga:** no lances nada pesado con menos de 8 GB disponibles o carga sobre 30. **PROHIBIDO subir
  `CARGA_MAX_*`** de cualquier forma; la revisión busca `CARGA_MAX` en `verificacion.txt`.
- Commit por tarea con `git -c core.fsmonitor=false -c core.hooksPath=/dev/null commit --only -- <rutas>`, mensaje en
  español con el porqué, sin atribución a IA. Nunca push, PR, merge ni `git stash`. No leas `.env`.
- Solo se edita `public/css/panel.css` y se copia el test. No toques `public/vendor/hefesto-ui/`, `tests/Pest.php`,
  `pcre.*`, dependencias ni tipografía (la decisión de fuentes está en espera).
- El test de aceptación está commiteado en `.superpowers/minimax/u3-linea-hefesto/aceptacion/`; se copia literal y no
  se edita. Si es imposible, `bloqueo.md` con el error literal.

## Restricciones del constructor (regla dev-8a, 1-dic)

- Prohibido invocar `docker` directamente y prohibido inspeccionar contenedores o procesos ajenos (`docker inspect`, `docker exec` en contenedores que no levanta el motor de pruebas, `ps e`, `/proc/<pid>/environ`).
- Prohibido leer el entorno o las credenciales de otros procesos o contenedores. Tampoco `.env`.
- Prohibido editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`.
- El motor de pruebas queda fijo: `bash .superpowers/minimax/u3-primer-uso/pest.sh <rutas>` detrás de `~/bin/carga-segura`, PHPStan con el comando de este plan. No se cambia de motor, imagen ni runner. El contenedor que levanta `pest.sh` es la única vía permitida a docker.
- Sigue vigente: nunca subir `CARGA_MAX_*`, nunca tocar `pcre.jit`.

## Diagnóstico

- `public/css/panel.css` colorea las clases del escritorio con variables de Filament y literales: `:50-51` (bordes
  `rgb(0 0 0/.06)` y `.dark … rgb(255 255 255/.08)`), `:68` y `:73` (`rgb(var(--gray-950))`, `.dark .pb-titulo{color:#fff}`),
  `:78`, `:102`, `:112` (`rgb(var(--gray-500))`), `:88-99` (puntos y palabras con `--success/--warning/--danger-*` y
  overrides `.dark`), `:104-110` (`.pb-vacio`, `.pb-error` y sus `.dark`), `:223` (`--pb-sombra-alta` con `rgb`),
  `:257-258` (hover de `.pb-fila`), `:316-345` (`.pb-barra`, `.pb-grafico-ejes` con fallbacks hex y `.dark` hex), y las
  migas de pan `:17-32` y `:161-176` (`#3f3f46` / `#e4e4e7`).
- En Filament 5 `--gray-*` etc. son oklch: `rgb(var(--gray-500))` es inválido y el navegador lo descarta (lo documenta
  el propio archivo en `:7-10`). Ejemplo visible: `.pb-pie` queda sin color propio y en oscuro no llega a 4,5:1.
- El kit define `--hf-text`, `--hf-muted`, `--hf-border`, `--hf-surface-2`, `--hf-accent`, `--hf-accent-strong`,
  `--hf-ok-fg`, `--hf-warn-fg`, `--hf-danger-fg`, `--hf-danger-bg` y `--hf-shadow-md` en `:root` y en `.dark`
  (`public/vendor/hefesto-ui/filament.css`, p. ej. `--hf-text` en `:29`, `:141`, `:534`): los overrides `.dark` propios
  sobran.
- La regla local de áreas táctiles de u3-correcciones (`#datos-del-negocio …`) la reemplazará el kit (`kit-tacto-44`):
  hay que marcarla temporal.
- Fuera: el bloque `cmp-*` (muestrario, `:369-448`) y el parche `html.dark{--hf-muted:#a3b1c4}` (`:477`), que es un
  token del kit en espera.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es sustituir valores por tokens existentes en una hoja CSS.

## Tarea 1 — pb-* y migas de pan con tokens --hf-*

Archivos: `public/css/panel.css`, `tests/Feature/PrimerUso/PanelCssSigueLaLineaTest.php` (copia).

Test primero: `cp .superpowers/minimax/u3-linea-hefesto/aceptacion/PanelCssSigueLaLineaTest.php tests/Feature/PrimerUso/`

Rojo: `bash $S/verificar.sh u3-linea-hefesto 1 --rojo '~/bin/carga-segura u3l-t1 -- bash .superpowers/minimax/u3-primer-uso/pest.sh tests/Feature/PrimerUso/PanelCssSigueLaLineaTest.php'` → falla.

Correspondencia exacta (sin fallback hex dentro de `var()`):

| Hoy | Queda |
|---|---|
| migas (`:17-32`, `:161-176`), color | `var(--hf-text)`; se borran sus variantes `.dark` |
| `.pb-lista > * + *` borde | `border-top: 1px solid var(--hf-border)`; se borra la `.dark` |
| `.pb-titulo` color | `var(--hf-text)`; se borra `.dark .pb-titulo` |
| `.pb-detalle`, `.pb-cifra`, `.pb-pie`, `.pb-vacio` color | `var(--hf-muted)`; se borra `.dark .pb-vacio` |
| `.pb-punto--bien` / `--lento` / `--caido` / `--urgente` | `var(--hf-ok-fg)` / `var(--hf-warn-fg)` / `var(--hf-danger-fg)` / `var(--hf-danger-fg)` |
| `.pb-palabra--bien` / `--lento` / `--caido` | igual que los puntos; se borran las tres `.dark` |
| `.pb-error` fondo, `.pb-error p` color | `var(--hf-danger-bg)`, `var(--hf-danger-fg)`; se borran las `.dark` |
| `--pb-sombra-alta` | `var(--hf-shadow-md)` |
| `.pb-fila:hover` fondo | `var(--hf-surface-2)`; se borra la `.dark` |
| `.pb-barra` fill / hover | `var(--hf-accent)` / `var(--hf-accent-strong)`; se borran las `.dark` |
| `.pb-grafico-ejes` color | `var(--hf-muted)`; se borra la `.dark` |

Actualiza los comentarios que citaban medidas con hex: di que el contraste lo garantiza el token del kit. Al comentario
de la regla `#datos-del-negocio` (de u3-correcciones) agrégale, sin moverlo de encima de la regla, que es **TEMPORAL**
hasta que el kit publique `kit-tacto-44` (áreas táctiles de FilePond y casillas en todo el panel), y que entonces se
borra.

Verde: `bash $S/verificar.sh u3-linea-hefesto 1 '~/bin/carga-segura u3l-t1 -- bash .superpowers/minimax/u3-primer-uso/pest.sh tests/Feature/PrimerUso tests/Feature/EscritorioTest.php tests/Feature/EstaticosDelPanelTest.php tests/Feature/DisenoConsistenteTest.php tests/Feature/Negocio/ConfiguraTuSistemaTest.php'`
→ `0 failed`. Commit.

## Verificación final

1. `diff .superpowers/minimax/u3-linea-hefesto/aceptacion/PanelCssSigueLaLineaTest.php tests/Feature/PrimerUso/PanelCssSigueLaLineaTest.php` → sin salida.
2. `git -c core.fsmonitor=false diff --name-only HEAD~1 HEAD` contiene solo `public/css/panel.css` y el test.
3. `~/bin/carga-segura u3l-final -- bash .superpowers/minimax/u3-primer-uso/pest.sh tests/Feature` → `0 failed`.
4. `~/bin/carga-segura u3l-fuzzer -- red-team-fuzzer .` y `~/bin/carga-segura u3l-upd -- universal-pattern-detector --with-semgrep .` → 0.
5. `! grep -n 'CARGA_MAX' .superpowers/minimax/u3-linea-hefesto/verificacion.txt` → 0.

## Fuera de alcance

- Tipografía: no se toca (decisión del kit). Valores de la paleta: los pone el kit; acá solo tokens.
- Foco del botón primario: lo trae el PR #18 del kit; no se duplica.
- Bloque `cmp-*` y el parche `html.dark{--hf-muted}`; vistas Blade; push.

PLAN_LISTO
