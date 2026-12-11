# Reporte — jsdom 31: el test de reduced-motion acepta la serialización de selectores

Rama: `bugfix/claude-jsdom31-20261204` (worktree `/home/cesar/ai-worktrees/vp-jsdom31`)
Base: `446caaef` (Merge branch 'develop' into dependabot/npm_and_yarn/app/develop/jsdom-31.0.1)
Commit: `727eb21c` — `test(a11y): reduced-motion acepta la serialización de selectores de jsdom 31`

## Objetivo

La PR de Dependabot (jsdom 30.1.3 → 31.0.1, solo dev) rompía un único test:
`app/tests/unit/movimientoReducido.test.js`, «aplica a todos los elementos y a sus ::before/::after».
`global.css` no cambia; lo que cambia es cómo jsdom 31 serializa `selectorText`: el selector `*::before`
se devuelve como `::before`, que es la forma canónica del CSSOM, porque el `*` implícito se omite.

## Diff

```diff
--- a/app/tests/unit/movimientoReducido.test.js
+++ b/app/tests/unit/movimientoReducido.test.js
@@ -34,7 +34,9 @@ describe("prefers-reduced-motion global", () => {

   it("aplica a todos los elementos y a sus ::before/::after", () => {
     const regla = Array.from(reglaMedia.cssRules).find((r) => r.selectorText);
-    const selectores = regla.selectorText.split(",").map((s) => s.trim());
+    // jsdom 31 serializa `*::before` como `::before` (el `*` implícito se omite, como en el CSSOM): se
+    // normaliza para aceptar ambas formas sin dejar de exigir los tres selectores.
+    const selectores = regla.selectorText.split(",").map((s) => s.trim().replace(/^::/, "*::"));
     expect(selectores).toEqual(expect.arrayContaining(["*", "*::before", "*::after"]));
   });
```

Un solo archivo, una sola línea de lógica. `global.css` y cualquier otro test quedan intactos
(`Fuera de alcance` del plan).

## Versión de jsdom

`app/node_modules/jsdom/package.json` → `"version": "31.0.1"` (exit 0).
Node de trabajo: `v22.23.4` (`app/package.json` exige `>=22.23.4`), con
`PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH`.

## Salida del rojo (antes del cambio)

```
 ❯ tests/unit/movimientoReducido.test.js (4 tests | 1 failed) 75ms
   ❯ prefers-reduced-motion global (4)
     × aplica a todos los elementos y a sus ::before/::after 14ms

AssertionError: expected [ '*', '::before', '::after' ] to deeply equal ArrayContaining{…}
  [
    "*",
    "::before",
    "::after",
-   "*::before",
-   "*::after",
  ]
```

Es la salida exacta que el plan exigía (`[ '*', '::before', '::after' ]`): confirma que la causa es la
serialización de jsdom 31 y no otra cosa.

## Salida de la mutación (el test sigue exigiendo los tres selectores)

Se quitó temporalmente `*::after` del selector de reduced-motion en `app/src/styles/global.css`
(`@media (prefers-reduced-motion: reduce) { *, *::before { … } }`) y se corrió el test focal:

```
AssertionError: expected [ '*', '*::before' ] to deeply equal ArrayContaining{…}
  [
    "*",
    "*::before",
-   "*::after",
  ]
```

El test falla sin `*::after`: la normalización no lo vuelve permisivo. Después se restauró el CSS con
`git checkout -- app/src/styles/global.css`; `git diff --stat` mostró solo el test y
`git diff -- app/src/styles/global.css` quedó vacío. Nada de `global.css` se commiteó.

## Salida del verde

```
 ❯ tests/unit/movimientoReducido.test.js (4 tests | 1 failed) →  Test Files  1 passed (1)
                                                                     Tests  4 passed (4)
```

## Suite unitaria completa

```
 Test Files  563 passed | 1 skipped (564)
      Tests  6232 passed | 6 skipped (6238)
   Duration  669.95s
```

0 archivos fallidos. Criterio del plan (`salida 0 y 0 archivos fallidos`) cumplido.

**Nota sobre una primera corrida en rojo.** La primera ejecución de la suite completa falló con 1 archivo
fallido, `tests/unit/publicacionArbolFinal.test.js` («no tiene cambios sin commitear»): ese test exige
`git status --porcelain --untracked-files=all` vacío, y el cambio del plan todavía no estaba commiteado.
No era un defecto del cambio sino el orden (suite antes del commit). Se commiteó (`727eb21c`) y se repitió
la suite, esta vez con el árbol limpio: verde con los mismos 564 archivos. La marca roja y la verde usan el
mismo par (tarea, comando).

## Hallazgos de los escáneres

Sobre el diff (base `446caaef`):

| Escáner | Alcance | Hallazgos | Exit |
|---|---|---|---|
| `red-team-fuzzer --base 446caaef .` | 1 archivo | 0 ALTO, 0 MEDIO | 0 |
| `universal-pattern-detector --with-semgrep --base 446caaef .` | 0 archivos | 0 ALTO, 0 MEDIO, 0 BAJO | 0 |

Sobre el repo completo (línea base, para contraste):

| Escáner | Alcance | Hallazgos | Exit |
|---|---|---|---|
| `red-team-fuzzer .` | 28 archivos | 0 ALTO, 0 MEDIO | 0 |
| `universal-pattern-detector --with-semgrep .` | 5 archivos | 0 ALTO, 0 MEDIO, 10 BAJO | 0 |

Los 10 BAJO son heredados y preexistentes, todos en archivos que este plan no toca
(`app/src/components/FormularioInscripcion.jsx`, `app/src/components/Inscritos.jsx`,
`app/src/lib/exportarInscritos.js`, `app/src/lib/inscritosPdf.js`: clases masivas y métodos extensos).
Ninguno corresponde al archivo modificado; sobre el diff no hay hallazgos de ningún nivel.

## Estado final

- Rama `bugfix/claude-jsdom31-20261204`, commit único `727eb21c`, árbol limpio.
- Sin push, sin PR, sin despliegue (fuera del alcance del plan).
- `bloqueo.md` no existe: no hubo bloqueo que reportar.
