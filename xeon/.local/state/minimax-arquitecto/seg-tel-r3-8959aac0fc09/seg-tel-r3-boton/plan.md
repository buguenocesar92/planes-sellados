# seg-tel-r3-boton — «Registrar desde esta llamada» usa la variante `registrar` que trajo develop

Worktree `/home/cesar/ai-worktrees/seg-tel-r3`, rama `release3/telefonia-app`, base = HEAD actual. Sin push: lo hace el arquitecto.

## Diagnóstico

El merge de develop (`f1185047`) dejó 1 test de Vitest en rojo: `resources/js/consola/components/sala/BarraDeSala.registrar.test.tsx:94-110`, «comparte las mismas clases de color rojo con la barra de llamada». Las dos ramas cambiaron cosas distintas:
- **develop:**
  - agregó en `components/ui/Boton.tsx:19,53` la variante `registrar`: `border-2! border-borde-registrar bg-registrar text-sobre-registrar …`, con contraste documentado en `:46-47`;
  - `BarraDeSala.tsx` pasó a usar `variante="registrar"`.
- **telefonía (F3):**
  - `components/sala/estiloRegistrar.ts:4` fija `CLASES_DE_COLOR_REGISTRAR = CLASES_POR_VARIANTE.peligro`;
  - `BarraLlamadaEntrante.tsx:92` usa `variante="peligro"`;
  - el test exige que los dos botones compartan las clases de `peligro`.

**Decisión del arquitecto:** manda develop, que es el diseño más nuevo y trae su contraste medido. La intención del test (que los dos botones de registrar se vean iguales) se mantiene.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No. Es alinear una constante y una variante con el diseño vigente.

## Tarea 1

1. `estiloRegistrar.ts`: `CLASES_DE_COLOR_REGISTRAR = CLASES_POR_VARIANTE.registrar`.
2. `BarraLlamadaEntrante.tsx`: el botón «Registrar desde esta llamada» usa `variante="registrar"`.
3. El test: `expect(clasesDeColor).toBe(CLASES_POR_VARIANTE.registrar)`. El resto de las aserciones no cambia. Buscar otros usos de `CLASES_DE_COLOR_REGISTRAR` y ajustar solo lo necesario.
4. **Contraste:** el borde `borde-registrar` debe tener 3:1 contra el fondo de la franja de llamada (`bg-peligro-fondo`), en claro y en oscuro.
   - Si el repo tiene un test de contraste de tokens de la consola (buscar con `grep -rn "registrar" tests/js resources/js/consola/**/*.test.*`), agregarle el par `borde-registrar` / `peligro-fondo` en los dos temas.
   - Si no lo tiene, calcularlo y anotarlo en `reporte.md` con los valores hex de `resources/css/consola.css`.
   - Si no llega a 3:1, **detenerse** y reportarlo. No inventar un token.

Verificación:
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-tel-r3-boton 1 '~/bin/carga-segura seg-r3-vitest -- npx vitest run resources/js/consola'`
- `verificar.sh seg-tel-r3-boton 1 '~/bin/carga-segura seg-r3-tsc -- npx tsc --noEmit'`

Rojo: el test ya está en rojo. Registrarlo primero con `--rojo` usando el comando de Vitest, idéntico.

Commit: `fix(sala): «Registrar desde esta llamada» usa la variante registrar del diseño vigente`.

## Verificación final

- `verificar.sh seg-tel-r3-boton final '~/bin/carga-segura seg-r3-vitest -- npx vitest run resources/js/consola'`
- `verificar.sh seg-tel-r3-boton final '~/bin/carga-segura seg-r3-tsc -- npx tsc --noEmit'`
- `verificar.sh seg-tel-r3-boton final 'red-team-fuzzer .'`
- `verificar.sh seg-tel-r3-boton final 'universal-pattern-detector --with-semgrep .'`

Reglas:
- Comandos en primer plano.
- Repetir un comando fallido idéntico.
- **Nunca** editar `verificacion.txt`.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Nada sin commitear fuera de `.superpowers/`.

## Fuera de alcance

`Boton.tsx`, los tokens de CSS, el backend, push, PR y merge.

## Crítica del plan

Arreglo de un choque de merge con decisión del arquitecto. Se sella con ARQ_CRITICA_PLAN=0 y revisa Opus.

PLAN_LISTO
