# seg-tel-r3-boton-r2 — Cerrar el botón registrar en la franja de llamada con la regla de contraste vigente

Worktree `/home/cesar/ai-worktrees/seg-tel-r3`, base = HEAD actual. En el árbol de trabajo están los cambios **sin commit** de la ronda anterior (`seg-tel-r3-boton`): `estiloRegistrar.ts`, `BarraLlamadaEntrante.tsx` y `BarraDeSala.registrar.test.tsx`. Son correctos y se conservan.

## Diagnóstico y decisión del arquitecto (responde a `seg-tel-r3-boton/reporte.md`)

WCAG 2.2 1.4.11 exige 3:1 para lo que **identifica** el componente. En la franja clara de llamada (`--muni-danger-bg: #f7dde1`), el **relleno** del botón (`bg-registrar`, #c8102e) da 4,59:1 y basta para identificarlo. El borde de 2 px está para la barra oscura, donde el relleno no alcanza.

`resources/js/consola/botonRegistrarContraste.test.ts` ya formula esa regla: «el botón (por fondo o por su borde de 2 px) ≥ 3:1 contra la barra». Por lo tanto **no es una excepción**: se aplica la misma regla a la franja de llamada. No se crean tokens.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No. Es extender un test existente con un par más.

## Tarea 1

1. En `botonRegistrarContraste.test.ts`, agregar casos para la **franja de llamada** (`--muni-danger-bg`), en claro y en oscuro.
   - Exigir que `max(contraste(bg-registrar, franja), contraste(borde-registrar, franja)) >= 3`.
   - Exigir que el texto sobre el botón tenga ≥ 4,5:1, como ya hace el test.
   - En oscuro, `--muni-danger-bg` es `color-mix(in srgb, #ff8195 18%, var(--marca-superficie-oscura))`. Resolverlo en el test con mezcla lineal por canal en sRGB (18 % y 82 %) y con el valor de `--marca-superficie-oscura` leído del mismo CSS. Esa función de mezcla se prueba sola con un caso conocido, por ejemplo 50 % de #000000 y #ffffff da #808080 (±1).
2. Si algún caso queda por debajo de 3:1, **detenerse** y reportar los valores en `reporte.md`. No tocar el CSS.
3. Commit con los cambios de la ronda anterior más el test: `fix(sala): «Registrar desde esta llamada» usa la variante registrar del diseño vigente`.

Verificación:
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-tel-r3-boton-r2 1 '~/bin/carga-segura seg-r3-vitest -- npx vitest run resources/js/consola'`
- `verificar.sh seg-tel-r3-boton-r2 1 '~/bin/carga-segura seg-r3-tsc -- npx tsc --noEmit'`

## Verificación final

- `verificar.sh seg-tel-r3-boton-r2 final '~/bin/carga-segura seg-r3-vitest -- npx vitest run resources/js/consola'`
- `verificar.sh seg-tel-r3-boton-r2 final '~/bin/carga-segura seg-r3-tsc -- npx tsc --noEmit'`
- `verificar.sh seg-tel-r3-boton-r2 final 'red-team-fuzzer .'`
- `verificar.sh seg-tel-r3-boton-r2 final 'universal-pattern-detector --with-semgrep .'`

Reglas:
- Comandos en primer plano.
- Repetir un comando fallido idéntico.
- **Nunca** editar `verificacion.txt`.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Al terminar, nada sin commitear fuera de `.superpowers/`.

## Fuera de alcance

`Boton.tsx`, los tokens de CSS, el backend, push, PR y merge.

## Crítica del plan

Decisión de accesibilidad del arquitecto sobre una regla ya vigente en el repo. Se sella con ARQ_CRITICA_PLAN=0 y revisa Opus.

PLAN_LISTO
