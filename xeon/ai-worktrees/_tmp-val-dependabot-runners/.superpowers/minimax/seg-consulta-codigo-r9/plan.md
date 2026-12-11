# seg-consulta-codigo-r9 — el e2e de teclado de /consultar sigue el formulario de código único

Worktree `/home/cesar/ai-worktrees/seg-consulta-codigo`, rama `feature/consulta-por-codigo` (PR #403), base = HEAD actual (f707f773). Sin push: lo hace el arquitecto.

## Diagnóstico

- El CI de #403 (run 46519072099, Playwright E2E 1/2) falla en `e2e/tests/publico-accesibilidad.spec.ts:422`, en los dos casos «la consulta de folio se completa solo con el teclado (con el RUT / con el código de consulta)»: `expect(page.locator('#folio')).toBeFocused()` → element(s) not found.
- El test (líneas 413-455 aprox.) recorre el formulario **viejo**: folio → RUT → código → botón. Este PR deja `/consultar` con **un solo campo**, el código de seguimiento, y el canje folio + RUT vive en `/consultar/recuperar`.
- Hay que adaptar el test sin perder lo que prueba: que el flujo entero se complete con el teclado, sin saltar nada visible.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: se adapta un test e2e.

## Tarea 1 — Recorridos de teclado del diseño nuevo

1. **Antes de escribir:** leer la vista real del formulario de `/consultar` y la de `/consultar/recuperar`: los `id` de los campos, si llevan `autofocus` y el nombre del botón. Usarlos tal cual.
2. **Reemplazar el bucle `for (const camino of ['rut','codigo'])` por dos tests:**
   - **(k1)** «la consulta con el código se completa solo con el teclado» en `/consultar`:
     - el campo del código llega enfocado (si tiene `autofocus`) o con un Tab, según la vista;
     - se escribe un código con el formato vigente;
     - Tab lleva al botón y Enter envía: se espera el POST, como hace hoy el test.
     - Conservar la comprobación final que ya tenga el test viejo después del envío.
   - **(k2)** «el canje con folio y RUT se completa solo con el teclado» en `/consultar/recuperar`: el mismo recorrido con folio → RUT → botón.
     - Si el canje está cerrado en el entorno de e2e porque no hay corte vigente, el test fija el corte con el mecanismo que ya usen los tests del repo, por ejemplo un seeder o un endpoint de pruebas. Si no hay forma limpia, se salta con `test.skip(cond, 'motivo')` documentando por qué, y se anota en `reporte.md`.
3. Actualizar el comentario del bloque, líneas 413-418, al diseño nuevo.
4. Buscar con `grep -rn "#folio\|#rut" e2e/tests` otros e2e que asuman el formulario viejo de `/consultar` y adaptarlos igual. Listarlos en el commit.

Verificación:
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo-r9 1 'cd e2e && npx tsc --noEmit -p .'`
- `verificar.sh seg-consulta-codigo-r9 1 'cd e2e && npx playwright test --list tests/publico-accesibilidad.spec.ts'`

**No** se exige correr Playwright completo en local, porque necesita la app levantada: el CI lo corre.

Commit: `test(e2e): los recorridos de teclado de /consultar siguen el código único y el canje con folio y RUT`.

## Verificación final

- `verificar.sh seg-consulta-codigo-r9 final 'cd e2e && npx tsc --noEmit -p .'`
- `verificar.sh seg-consulta-codigo-r9 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

Comandos en primer plano. Repetir un comando fallido **idéntico**. **Nunca** editar `verificacion.txt` a mano.

## Fuera de alcance

Código de la app, otros tests no relacionados, push, PR y merge.

## Crítica del plan

Adaptación de un e2e al diseño ya aprobado; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
