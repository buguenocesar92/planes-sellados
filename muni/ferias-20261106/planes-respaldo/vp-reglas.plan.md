# Plan: certificar las Rules de la integración (83 fallos → 0) sin relajar seguridad

Worktree: `/home/cesar/Dev/muni/.worktrees/vp-reglas-20261106`, rama `feature/claude-reglas-certificacion-20261106`
(nace en `9201592`, punta de la integración `feature/minimax-integracion-origin-main-2026-11-05`).

Instrucciones al constructor:
- Lee COMPLETO el diagnóstico `/home/cesar/Dev/reports/muni/ferias-20261106/diagnostico-reglas-83.md` (grupos A–F con
  archivo:línea). Es la especificación de qué tocar.
- Emulador: el 127.0.0.1:8380 lo ocupa un contenedor ajeno; NO lo detengas ni modifiques `app/firebase.test.json`.
  Usa una config temporal FUERA del repo con puertos libres (ejemplo funcional: `/tmp/claude-1000/vp-venta-servidor/emu-exec.sh`)
  y envuelve con `flock /tmp/claude-1000/emulador-ferias.lock`. Escribe tu envoltorio en `/tmp/claude-1000/vp-reglas/emu-exec.sh`.
  Comando de suite: `bash /tmp/claude-1000/vp-reglas/emu-exec.sh firestore "vitest run tests/reglas --no-file-parallelism"` (desde `app/`).
- `cd app && npm ci` si faltan dependencias.
- Registra cada verificación con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-reglas <N|final> [--rojo] '<cmd>'`.
- Commits por tarea con `git commit --only -- <rutas>`, en español, convencionales, sin atribución a IA.
- **Prohibido relajar reglas** salvo lo que dice la Tarea 2. Prohibido compactaciones globales (la `e47f021` se revirtió).

## Diagnóstico

- Base `9201592`: `test:reglas` = 83 fallos de 877. `origin/main` (producción) = 689/689 verde.
- 81 fallos nacen en `f13ba2a` («Endurece las reglas…»): compuerta de id de grilla (`app/firestore.rules:913-914`) y
  atribución obligatoria `vendedorUid` (`:876-879`). El cliente real (`registrarVentasConCupo`, `useFirestore.js:1947`)
  ya cumple ambas; los tests no (grupo A, 67).
- Regresión real: `personas` (`app/firestore.rules:1147-1155`): `update` exige `ventaRespaldaFichaMigrada` (`:1384-1404`,
  solo `origen == null`) y `delete` quedó solo para devs; el cliente borra/reescribe fichas como operador
  (`GestionPuestos.jsx:422`, `:2079`, `:2105`) → falla en silencio y deja PII de ventas anuladas (grupo B, 10).
  `main` tenía `allow delete: if esRol(['devs']) || (operaFeria(feriaId) && fichaObsoleta(feriaId, rutId));`.
  Además `f13ba2a` añadió `esRol(['devs']) ||` en `create` (`:1148`), bypass que contradice el anti-envenenamiento S3.
- Tests desactualizados: C `userSessions.rules.test.js:46-49`; D `cuposCodigos.rules.test.js:150-155` y
  `hallazgosCodex.rules.test.js:175-190`; E `inscripciones.rules.test.js:60` (usuario sin `municipioId`).
- F: `mutacionesPresupuesto` mide `-1` porque la escritura base se niega por fixtures; el presupuesto real de la venta
  nueva con la compuerta **no está medido**.
- Tests «se rechaza» de `equivalenciaPresupuesto.rules.test.js:309-335` pasan por la razón equivocada.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**, es corrección de fixtures de prueba y de una regla puntual.

## Tarea 1 — Fixtures del grupo A, C, D y E (sin tocar `firestore.rules`)

Archivos: los helpers y tests listados en el diagnóstico §5 puntos 1, 4, 5 y 6 (`compradores.rules.test.js:70`,
`inscripciones.rules.test.js:60,152`, `equivalenciaPresupuesto.rules.test.js:121`, y los equivalentes en
`firestore.rules.test.js`, `endurecimiento`, `reservas`, `feriaInactiva`, `cupoNoPierdeClaves`, `presupuestoCodigo`,
`compradoresSinCodigo`, `personasPorFeria` A1.3, `userSessions`, `cuposCodigos`, `hallazgosCodex`).
Reglas:
- Toda venta de fixture lleva `vendedorUid` = uid de quien escribe; ids de puesto de grilla `<sector>_<n>` (n ≥ 1) y
  sin campo `id` en el documento.
- C: el borrado ajeno de una sesión fresca **falla**; pasan dueño, admin y sesión vencida.
- D: lote de ≤10 claves pasa; 11 falla.
- E: sembrar `municipioId: "municipio-a"` en los usuarios que operan `f2`.
- `equivalenciaPresupuesto.rules.test.js:309-335`: cada caso «se rechaza» agrega un **control positivo** con la misma
  fixture válida que pasa (`assertSucceeds`) y luego la variante con el campo inválido (`assertFails`), para que el
  rechazo se deba al campo probado.
Verificación: `verificar.sh vp-reglas 1 '<suite>'` → solo quedan los fallos del grupo B (10) y F (2) o menos; registra
la lista.
Commit: `test(reglas): fixtures atribuidas y de grilla como escribe el cliente real`.

## Tarea 2 — Regla `personas` como en producción, sin bypass de devs

Archivo: `app/firestore.rules` bloque `match /personas/{rutId}` dentro de ferias (`:1145-1156`).
Estado exacto pedido:
```
      match /personas/{rutId} {
        allow get: if operaFeria(feriaId);
        allow list: if false;
        allow create: if operaFeria(feriaId) && fichaFeriaValida(rutId)
          && ventaRespaldaFicha(feriaId, rutId, request.resource.data);
        allow update: if operaFeria(feriaId)
          && request.resource.data.diff(resource.data).affectedKeys().hasOnly(['nombrePersona', 'rut', 'telefono', 'email', 'origen', 'actualizado', 'actualizadoPor'])
          && request.resource.data.get('actualizado', null) == request.time
          && request.resource.data.get('actualizadoPor', null) == request.auth.uid
          && (ventaRespaldaFicha(feriaId, rutId, request.resource.data)
              || ventaRespaldaFichaMigrada(feriaId, rutId, request.resource.data));
        allow delete: if esRol(['devs']) || (operaFeria(feriaId) && fichaObsoleta(feriaId, rutId));
      }
```
(verifica que `fichaObsoleta` y `ventaRespaldaFicha` existen con esas firmas; si `fichaObsoleta` no existe en la rama,
tráela de `origin/main` tal cual). Test nuevo en `app/tests/reglas/personasPorFeria.rules.test.js` (agregar):
```js
describe("regresión f13ba2a: ficha personas", () => {
  it("el operador de la feria borra una ficha obsoleta (venta anulada)", async () => {
    // fixture: feria f1, vendedor v1 asignado, ficha personas/<rutId> con origen, y la venta que la respaldaba anulada
    // → assertSucceeds(deleteDoc(...)) como v1
  });
  it("el operador NO borra una ficha vigente (respaldada por una venta activa)", async () => {
    // → assertFails(deleteDoc(...)) como v1
  });
  it("una ficha con origen se actualiza cuando una venta la respalda", async () => {
    // → assertSucceeds(updateDoc(... nombrePersona nuevo, actualizado: serverTimestamp(), actualizadoPor: v1))
  });
  it("devs no crea fichas sin venta que las respalde (anti-envenenamiento S3)", async () => {
    // → assertFails(setDoc(...)) como devs, sin venta
  });
});
```
El constructor completa los cuerpos usando los helpers del mismo archivo (mismas fixtures que los tests A1/S3).
Verificación: rojo antes de cambiar la regla (`--rojo`), verde después. Commit:
`fix(reglas): el operador vuelve a limpiar fichas obsoletas y devs no crea fichas sin venta`.

## Tarea 3 — Medir el presupuesto real de expresiones

- Ajustar fixtures de `app/tests/reglas/mutacionesPresupuesto.rules.test.js` y `app/tests/reglas/helpers/presupuesto.js`
  a `vendedorUid` + grilla (diagnóstico §5.2).
- Correr y registrar la tabla de holgura (`verificar.sh vp-reglas 3 '<suite solo mutacionesPresupuesto>'`).
- Criterio: **todos** los caminos de venta nueva y el lote de 10 con holgura ≥ 10 repeticiones. Si alguno queda < 10:
  aplicar SOLO la corrección mínima del diagnóstico (evaluar `idDeGrilla` una vez con `let`), re-medir; si sigue < 10,
  escribir `bloqueo.md` con la tabla medida y detenerte (decide el arquitecto).
- Commit: `test(reglas): mide la holgura real con fixtures válidas`.

## Tarea 4 — Verificación final

- `verificar.sh vp-reglas final '<suite completa de reglas>'` → **0 fallos**.
- `verificar.sh vp-reglas final 'cd app && npm run test:unit'` → 0 fallos.
- `verificar.sh vp-reglas final 'cd app && npm run build'` (revisa cómo exige `PUBLIC_USAR_EMULADORES`).
- `verificar.sh vp-reglas final 'red-team-fuzzer .'` y `'universal-pattern-detector --with-semgrep .'` → exit 0.
- Reporte corto en `.superpowers/minimax/vp-reglas/reporte.md` con la tabla de holgura final.

## Fuera de alcance

- Compactar reglas globalmente; tocar el camino de venta salvo la corrección mínima de la Tarea 3.
- Venta por Cloud Function (slug `vp-venta-servidor`).
- Datos de producción (el preflight está en `vp-auth-exchange`).

PLAN_LISTO
