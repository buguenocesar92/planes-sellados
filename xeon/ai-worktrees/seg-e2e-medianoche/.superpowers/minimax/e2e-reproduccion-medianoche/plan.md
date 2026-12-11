# Plan: E2E de reproducción frágil cerca de la medianoche

## Diagnóstico
`e2e/tests/consola-reproduccion.spec.ts:197` hace `page.getByText(alInicio, { exact: true })` en modo estricto.
En el CI de #377 (28-nov 00:36) el texto «27/11 23:41» resolvió a 2 elementos:
1) `<span class="text-sm font-bold tabular-nums text-texto">` (lectura del reproductor, la que el test quiere)
2) `<span class="tabular-nums text-atenuado">` dentro de la región `getByLabel('Historial del incidente')`
Cuando la hora de inicio del recorrido coincide con la de un evento del historial, el test falla. No es un bug de la app.

## Patrones de diseño (Refactoring Guru)
No amerita patrón: es un localizador de un test de una línea; ningún patrón reduce complejidad aquí.

## Tarea 1
Cambiar SOLO la línea 197 para que el localizador excluya el historial del incidente, sin depender de clases CSS:
```ts
  // El historial del incidente puede mostrar la misma hora que el inicio del recorrido.
  await expect(
    page.getByText(alInicio, { exact: true }).filter({ visible: true })
      .and(page.locator(':not([aria-label="Historial del incidente"] *)')),
  ).toBeVisible();
```
Si la API `.and()`/`filter({visible})` no existe en la versión de @playwright/test de `package.json`, usar en su lugar
`page.getByText(alInicio, { exact: true }).first()` con el mismo comentario (la lectura del reproductor va antes que el historial en el DOM).
Test de aceptación: el propio test sigue verde y ya no puede resolver a 2 elementos cuando hay un evento a la misma hora.
Verificación: `npx tsc --noEmit -p e2e` si existe tsconfig en e2e; si no, `npx playwright test --list e2e/tests/consola-reproduccion.spec.ts` (debe listar sin errores de sintaxis).
Commit: `git commit --only -m "fix(e2e): la lectura del reproductor no choca con el historial a la misma hora" -- e2e/tests/consola-reproduccion.spec.ts`

## Fuera de alcance
Cualquier otro archivo, la vista Blade, otros tests.

PLAN_LISTO
