# seg-registrar-incidente-r7 — el botón «Registrar incidente» es rojo profundo también en oscuro

Worktree `/home/cesar/ai-worktrees/seg-registrar-incidente`, rama `feature/registrar-incidente-sala`, base = HEAD actual. Sin push. Decisión de César (30-nov, vía dev-ec, tras la parada de diseño).

## Diagnóstico

- El botón usa `<Boton variante="peligro">` (`resources/js/consola/components/sala/BarraDeSala.tsx:270`).
- En oscuro, `peligro` toma un tono rosado (`#ff8195`, ver `resources/css/consola.css:252`) que comparten los textos de error y otros usos de peligro.
- César pidió un botón **rojo** en ambos temas, con:
  - contraste AA del texto: 4,5:1;
  - **3:1 del botón contra el fondo** de la barra (WCAG 1.4.11).
- En claro ya cumple: `#a3132a` con texto blanco, 7,8:1.
- No hay que cambiar el rosado de los errores ni la variante `peligro` en general: solo este botón.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: es un token de color y una variante de botón.

## Tarea 1 — Token propio del botón de registro

1. **Tests primero (rojo):**
   - **(r1, Vitest)** El botón «Registrar incidente» usa la variante o clase nueva (por ejemplo `variante="registrar"` o la clase `boton-registrar`), no `peligro`. Los otros botones de peligro no cambian.
   - **(r2, Pest o Vitest, sobre `resources/css/consola.css`)** Los tokens `--consola-registrar-bg`, `--consola-registrar-txt` y, si hace falta, `--consola-registrar-borde` existen en claro **y** en oscuro (`[data-tema="oscuro"]` o el selector que use el archivo para el tema).
     - En oscuro, el fondo es un **rojo**: tono entre 345° y 10° y saturación ≥ 60 %, **no** rosado (luminosidad ≤ 45 %).
     - Agregar en el test un cálculo de contraste WCAG con una función pequeña: texto sobre fondo del botón ≥ 4,5:1 en ambos temas.
     - Contra el fondo de la barra en oscuro, el botón llega a 3:1, sea por el fondo del botón o por un borde de 2 px (`--consola-registrar-borde`) con ≥ 3:1 contra la barra.
2. **Implementación:**
   - Tokens nuevos en `consola.css`, con sus contrastes calculados en el comentario, como el resto del archivo.
   - La variante del botón en `components/ui/Boton.tsx`, o la clase, siguiendo el patrón del archivo.
   - En `BarraDeSala.tsx`, el botón pasa a la variante nueva.
   - No tocar `peligro`.

Verificación:
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-registrar-incidente-r7 1 [--rojo] '~/bin/carga-segura seg-regin-vitest -- npx vitest run resources/js/consola/components/sala resources/js/consola/components/ui resources/js/consola/pages/Sala.test.tsx'`
- `verificar.sh seg-registrar-incidente-r7 1 '~/bin/carga-segura seg-regin-tsc -- npx tsc --noEmit'`

Si r2 es un test Pest:
- `verificar.sh seg-registrar-incidente-r7 1 '~/bin/carga-segura seg-reginc-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-registrar-incidente <archivo>'`

Commit: `fix(sala): «Registrar incidente» en rojo profundo también en oscuro, con contraste AA y 3:1 contra la barra`.

## Verificación final

- `verificar.sh seg-registrar-incidente-r7 final '<el Vitest de la Tarea 1>'`
- `verificar.sh seg-registrar-incidente-r7 final '~/bin/carga-segura seg-regin-tsc -- npx tsc --noEmit'`
- `verificar.sh seg-registrar-incidente-r7 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano. Repetir un comando fallido **idéntico**. Una corrida en rojo se registra **solo** con `--rojo`.

## Fuera de alcance

La variante `peligro`, los textos de error, la lista vacía de Pendientes en móvil (carril aparte), push, PR y merge.

## Crítica del plan

Ajuste visual acotado por decisión de César; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
