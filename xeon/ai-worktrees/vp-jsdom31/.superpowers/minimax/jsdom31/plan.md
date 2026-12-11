# Plan: el test de reduced-motion acepta la serialización de jsdom 31 (venta-puestos #183)

## Objetivo
La PR #183 de Dependabot (jsdom 30.1.3→31.0.1, solo dev) rompe un único test:
`app/tests/unit/movimientoReducido.test.js`, «aplica a todos los elementos y a sus ::before/::after».
`global.css` no cambia. Cambia cómo jsdom 31 serializa `selectorText`: el selector `*::before` lo devuelve como
`::before`, que es la forma canónica del CSSOM, porque el `*` implícito se omite. El test tiene que aceptar las dos
formas sin dejar de exigir los tres selectores. Este plan lo autoriza el arquitecto, como pide la cabecera del test.

## Diagnóstico
- CI de la PR (run 47354889310, «Tests unitarios»): `AssertionError: expected [ '*', '::before', '::after' ] to deeply
  equal ArrayContaining{…}`. Es 1 archivo fallido de 564.
- `app/tests/unit/movimientoReducido.test.js:36-39` compara los selectores literales `["*", "*::before", "*::after"]`.

## Patrones de diseño (Refactoring Guru)
No aplica: es una normalización de una línea dentro de un test.

## Entorno
- Node 22.23.4 (lo exige `app/package.json`): todo comando de node, npm o npx va con `PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH`.
- Primero `PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH npm ci --prefix app` (el worktree no trae `node_modules`).
- Sin Docker, sin push ni PR. No tocar `.env`, `.githooks` ni `~/.claude`. No escribir fuera del worktree.
- Commit: `git -c core.fsmonitor=false commit --only -m "test(a11y): reduced-motion acepta la serialización de selectores de jsdom 31" -- app/tests/unit/movimientoReducido.test.js`. Sin atribución a IA.
- Toda verificación va con
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh jsdom31 <1|final> [--rojo] '<comando>'`.
  `verificacion.txt` es de solo anexar.

## Tarea 1: normalizar el `*` implícito antes de comparar

### Cambio (es el test de aceptación)
En `app/tests/unit/movimientoReducido.test.js`, reemplazar la línea
`const selectores = regla.selectorText.split(",").map((s) => s.trim());` por:
```js
    // jsdom 31 serializa `*::before` como `::before` (el `*` implícito se omite, como en el CSSOM): se
    // normaliza para aceptar ambas formas sin dejar de exigir los tres selectores.
    const selectores = regla.selectorText.split(",").map((s) => s.trim().replace(/^::/, "*::"));
```
La aserción `expect(selectores).toEqual(expect.arrayContaining(["*", "*::before", "*::after"]))` no se toca.

### Verificación (en este orden)
1. Versión instalada:
   `verificar.sh jsdom31 1 'grep -m1 -F "\"version\": \"31.0.1\"" app/node_modules/jsdom/package.json'`. Tiene que salir 0.
2. Rojo, ANTES del cambio:
   `verificar.sh jsdom31 1 --rojo 'bash -c "cd app && PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH npx vitest run tests/unit/movimientoReducido.test.js"'`.
   Solo vale si la salida contiene `[ '*', '::before', '::after' ]`.
3. Hacer el cambio. Verde: el mismo comando del paso 2, sin `--rojo`.
4. Rojo por mutación, para probar que el test sigue exigiendo los tres selectores:
   - quitar temporalmente `*::after` del selector de reduced-motion en `app/src/styles/global.css`;
   - registrar `verificar.sh jsdom31 1 --rojo 'bash -c "cd app && PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH npx vitest run tests/unit/movimientoReducido.test.js --reporter=dot"'`,
     que tiene que fallar;
   - restaurar con `git checkout -- app/src/styles/global.css`, y que `git diff --stat` muestre solo el test.
5. Suite unitaria completa, en segundo plano (tarda unos 11 minutos):
   `verificar.sh jsdom31 1 'bash -c "cd app && PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH timeout 1500 npx vitest run tests/unit"'`. Criterio: salida 0
   y 0 archivos fallidos. Si falla otro test, se detiene y lo reporta en `bloqueo.md` sin tocarlo.

### Commit
`test(a11y): reduced-motion acepta la serialización de selectores de jsdom 31`

## Verificación final
- `verificar.sh jsdom31 final 'red-team-fuzzer --base 446caaef .'`
- `verificar.sh jsdom31 final 'universal-pattern-detector --with-semgrep --base 446caaef .'`
- `.superpowers/minimax/jsdom31/reporte.md` con: diff, versión de jsdom, salida del rojo, de la mutación y del verde,
  resultado de la suite completa y hallazgos de los escáneres.

## Fuera de alcance
`global.css` y cualquier otro test.

## Respuesta a la crítica (opus, ronda 1)
Apliqué 1, 2, 3, 4, 5, 7 y 8. La 6 es un falso positivo: `--base` existe en los dos escáneres (verificado con
`--help` en esta sesión). Se sella con `ARQ_CRITICA_PLAN=0`, porque gemini está vetado y Codex no tiene cupo.

PLAN_LISTO
