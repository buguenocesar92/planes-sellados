# Plan: ci-reglas-6-fragmentos (el fragmento 2 de reglas roza el techo de 30 minutos)

## Diagnóstico
- `.github/workflows/ci-cd.yml:288` reparte `tests/reglas` en 5 fragmentos (`FRAGMENTOS: "5"` en `:345`, reparto por
  resto `NR % n == f % n` en `:348`) con `timeout-minutes: 30` por fragmento (`:291`).
- Con 5 fragmentos, el 2 se lleva los dos archivos más lentos: `tests/reglas/grillaPresupuesto.rules.test.js`
  (~40 s por test, un minuto entero entre líneas del log) y `tests/reglas/mutacionesPresupuesto.rules.test.js`.
  Duración del fragmento 2: #169 29 min (12:54→13:23), #176 29,5 min (10:52→11:22); los otros cuatro, 4 a 14 min.
  En #175 (run 46292114716) se canceló dos veces por el techo (18:31→19:01 y 19:45→20:20), sin que la PR toque reglas.
- Con 6 fragmentos (simulado con el mismo `awk` sobre la lista ordenada) quedan separados: grillaEnRango → 1,
  grillaPresupuesto → 2, coherenciaPresupuesto → 3, mutacionesPresupuesto → 4, equivalenciaPresupuesto → 6;
  16/16/16/16/16/15 archivos. No se sube el techo: sigue siendo la protección contra un emulador colgado.
- El candado es `app/tests/unit/ciPoliticaRunners.test.js`: `const FRAGMENTOS = 5;` (`:27`), tests 7g, 7h, 7i
  (`:361-377`), que leen el workflow real. Documentación: `docs/ci-y-despliegue.md:153-170`.

## Patrones de diseño (Refactoring Guru)
¿La solución amerita un patrón de diseño? **No**, porque es cambiar una constante de reparto en el workflow y su candado.
Patrón: ninguno (https://refactoring.guru/design-patterns)
Regla de conveniencia: «subir el número de fragmentos de una matriz no justifica una abstracción nueva».

## Tarea 1: candado en 6 fragmentos y los presupuestos lentos separados (rojo primero)
Archivo: `app/tests/unit/ciPoliticaRunners.test.js`.
- `const FRAGMENTOS = 6;` (`:27`) y los títulos de 7g/7h dicen «6 fragmentos».
- Test nuevo, justo después de 7h:
  ```js
  it("7j. los dos archivos de reglas más lentos (presupuesto de grilla y de mutaciones) no caen en el mismo fragmento", () => {
    const guion = guionDelReparto(WORKFLOW);
    expect(guion).not.toBe("");
    const lentos = ["tests/reglas/grillaPresupuesto.rules.test.js", "tests/reglas/mutacionesPresupuesto.rules.test.js"];
    const fragmentoDe = (archivo) =>
      Array.from({ length: FRAGMENTOS }, (_, i) => i + 1).filter((f) => archivosDelFragmento(guion, f).includes(archivo));
    const [a, b] = lentos.map(fragmentoDe);
    expect(a).toHaveLength(1);
    expect(b).toHaveLength(1);
    expect(a[0]).not.toBe(b[0]);
  });
  ```
- Rojo (con el workflow todavía en 5): `verificar.sh ci-reglas-6-fragmentos 1 --rojo 'env -C app npx vitest run tests/unit/ciPoliticaRunners.test.js'`
  debe salir distinto de 0 (falla 7g por `FRAGMENTOS: "6"` y 7j porque en 5 ambos caen en el fragmento 2).

## Tarea 2: el workflow y la documentación en 6
- `.github/workflows/ci-cd.yml`: `fragmento: [1, 2, 3, 4, 5, 6]` (`:288`), `FRAGMENTOS: "6"` (`:345`), y los
  comentarios de `:280-284` y `:338` dicen 6 en vez de 5 (agregar en `:280` una frase: «con 5, el fragmento que se
  llevaba los dos archivos de presupuesto rozaba los 30 minutos (#169, #176) y se cortó en #175»). Nada más cambia en
  el workflow: ni el techo, ni el `awk`, ni los otros jobs.
- `docs/ci-y-despliegue.md:153-170`: «matriz de 6 fragmentos», `[1, 2, 3, 4, 5, 6]`, `NR % 6`, «entre los 6», «si
  pasan los 6», y una línea con el motivo (la misma frase de arriba).
- Verde: `verificar.sh ci-reglas-6-fragmentos 2 'env -C app npx vitest run tests/unit/ciPoliticaRunners.test.js'`
  y `verificar.sh ci-reglas-6-fragmentos 2 'actionlint .github/workflows/ci-cd.yml'`, ambos con salida 0.
- Antes de los comandos, si no existe `app/node_modules`: `env -C app npm ci` (sin carga-segura: el constructor ya
  corre dentro).

Commits: Tarea 1 `git commit --only -- app/tests/unit/ciPoliticaRunners.test.js` «test(ci): el candado exige 6
fragmentos de reglas y los dos presupuestos lentos en fragmentos distintos»; Tarea 2
`git commit --only -- .github/workflows/ci-cd.yml docs/ci-y-despliegue.md` «ci(reglas): 6 fragmentos; con 5 el que
llevaba los dos presupuestos rozaba el techo de 30 minutos».

## Verificación final
`verificar.sh ci-reglas-6-fragmentos final` con:
- `env -C app npm run test:unit`
- `actionlint .github/workflows/ci-cd.yml`
- `red-team-fuzzer .`
- `universal-pattern-detector --with-semgrep .`

## Fuera de alcance
- Los tests de reglas en sí (no se aceleran aquí), el techo `timeout-minutes`, otros jobs, `src/`, reglas, push.

PLAN_LISTO
