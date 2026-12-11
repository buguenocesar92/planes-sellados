# Diagnóstico: 83 fallos de `test:reglas` en la rama de integración (ferias)

- Fecha: 2026-11-06
- Worktree: `/home/cesar/Dev/muni/.worktrees/vp-budget-fix-20261106`, rama `feature/minimax-integracion-origin-main-2026-11-05`, HEAD `9201592`
- Comparado con: `origin/main` = `b97336b` (merge-base `5f55e1b`)
- Emulador aislado: firestore 8395, hub 4495, logging 4595, sin UI, `flock /tmp/claude-1000/emulador-ferias.lock`. El contenedor del 8380 no se tocó.
- No se modificó ningún archivo versionado. Artefactos en `/tmp/claude-1000/diag-reglas/` (JSON de vitest, logs del emulador y variantes de reglas).

## Conclusión

**La hipótesis del presupuesto de 1.000 expresiones queda descartada para 81 de los 83 fallos.**

- Con los 17 archivos que fallan, corridos solos, el log del emulador no trae ni un mensaje `maximum of 1000 expressions`: 0 apariciones.
  Las 90 apariciones del log de la suite completa salen todas de `mutacionesPresupuesto.rules.test.js`, que rellena las reglas a propósito hasta encontrar dónde se cortan.
- El `evaluation error at L1042:34` (y los de L1130 y L1303) es el error genérico del emulador cuando el `create` se evalúa como `update`, o al revés. No viene del presupuesto.
- La compactación revertida (`e47f021`) no cambia nada: da los mismos 81 fallos que HEAD.
- El aislamiento por municipio (`9e0b2c1`, `178027f`, `d6abb8d`) tampoco explica los fallos. Las reglas de `9e0b2c1` dan 82 fallos y HEAD con `exists()` restaurado da los mismos 81 que HEAD.

**La causa es el commit `f13ba2a`, «Endurece las reglas: atribución de la venta, sesiones y formas de puesto» (2026-11-06 03:47).**
Con los tests de HEAD:

| Reglas | Fallos (17 archivos + aislamientoTenant) |
|---|---|
| HEAD `9201592` | 81 |
| HEAD con `exists()` en `mismoMunicipio` (= `178027f`) | 81 |
| `e47f021` (compactación) | 81 |
| `9e0b2c1` (tenant) | 82 (+1 de aislamiento) |
| `f13ba2a` (endurecimiento, sin tenant) | 82 (+1 de aislamiento) |
| `23b0199` (justo antes de `f13ba2a`) | **4** |
| HEAD sin la compuerta de creación | 64 |
| HEAD con la atribución vieja | 69 |
| HEAD sin las dos cosas | 14 |

Los 2 que faltan para llegar a 83 están en `mutacionesPresupuesto` y tienen la misma raíz (ver grupo F).

## 1. Los 83 fallos por mensaje literal

En HEAD hay 877 tests: 794 pasan y 83 fallan.

| Mensaje (texto del emulador / vitest) | N |
|---|---|
| `7 PERMISSION_DENIED: evaluation error at L1042:34 … L1303:34` (venta: puesto + cupo) | 27 |
| `promise rejected "FirebaseError: 7 PERMISSION_DENIED: fals…"` (equivalenciaPresupuesto / cliente real) | 19 |
| `evaluation error at L1148:26, L1150:26` (crear/actualizar ficha `personas`) | 6 |
| `evaluation error at L1016:21, L1042:34, L1130:34, L1136:24, L1303:34` (venta + comprador) | 5 |
| `… L1056:26, L1057:26, L1130:34 …` (venta en `puestos_extra` + comprador) | 3 |
| `evaluation error at L1042:34, L1130:34, L1303:34` | 3 |
| `Error: Expected request to fail, but it succeeded.` | 3 |
| `evaluation error at L1155:26` (borrar ficha) | 3 |
| `evaluation error at L1042:34, L1140:26, L1303:34` (venta con reserva) | 3 |
| `… L1042:34, L1130:34` (lote de 10) | 2 |
| `… L1042:34, L1130:34, L1140:26, L1303:34` (feria activa) | 2 |
| otras combinaciones de L1042, L1056/1057, L1130, L1131, L1136, L1303 | 4 |
| `AssertionError: expected '7 PERMISSION_DENIED: \nfalse for 'cr…' to match /1000 expressions/` | 1 |
| `Service call error. Function: [getAfter]` (corte del lote, S49 H6) | 1 |
| `evaluation error at L1625:24 for 'delete'` (user_sessions) | 1 |

Por archivo: equivalenciaPresupuesto 20, personasPorFeria 11, firestore.rules 9, compradoresSinCodigo 8, compradores 6, endurecimiento 4, presupuestoCodigo 4, reservas 4, aceptacionS44 3, feriaInactiva 3, inscripciones 2, mutacionesPresupuesto 2, ventaAccionesAutorizadas 2, cupoNoPierdeClaves 1, cuposCodigos 1, hallazgosCodex 1, sobrescrituraCompradores 1, userSessions 1.
La lista completa test por test está en `/tmp/claude-1000/diag-reglas/groups.txt` (por mensaje) y en `atribucion.json` (por causa).

## 2. `origin/main` (producción)

Se creó un worktree desacoplado en `/tmp/claude-1000/diag-reglas/main` sobre `b97336b`, se corrió `npm ci` y la suite completa.
Resultado: **689 de 689 en verde, 0 fallos.** `main` tiene 43 archivos de test y la rama 53. Al terminar, el worktree se eliminó con `git worktree remove` y `prune`.

`main` no tiene la compuerta de creación ni la atribución obligatoria. Tampoco tiene el aislamiento por municipio. En `main` el operador sí puede borrar una ficha obsoleta.

## 3. Commits que introducen los fallos

`git log 5f55e1b..HEAD -- app/firestore.rules` en la primera línea de historia: `f025564`, `23b0199`, `f13ba2a`, `9e0b2c1`, `178027f`, `d6abb8d`, `e47f021`, `f74a841`.
Las reglas de HEAD son idénticas a las de `d6abb8d` (`f74a841` revierte `e47f021`). Desde `f13ba2a`, los tests solo cambiaron en `aislamientoTenant`.

Se biseccionó cambiando solo `firestore.rules` sobre los tests de HEAD:

- **`f13ba2a`: 78 fallos nuevos.** Las dos piezas que pesan son:
  - **(a) La compuerta de creación** en `escrituraPuesto`, `app/firestore.rules:913-914`: `request.method != 'create' || puestoNuevoDeGrilla(...) / extraNuevoDisponible(...)`, con `idDeGrilla` en :314-318 y `puestoNuevoDeGrilla` en :321-327.
  - **(b) La atribución estricta** en `ventaAtribuida`, `app/firestore.rules:876-879`: `v.get('vendedorUid','') == request.auth.uid`. Antes era `!('vendedorUid' in v) || …`.
  - Quitando solo (a) se arreglan 17 tests, quitando solo (b) se arreglan 12, y otros 38 necesitan quitar las dos.
  - Del mismo commit salen además el bloque `personas` (:1144-1156, 10 fallos) y `user_sessions` (:1625-1627, 1 fallo).
- **Antes de `f13ba2a`: 2 fallos** (cuposCodigos y hallazgosCodex). Siguen fallando en `23b0199`.
- **`9e0b2c1` (tenant): 1 fallo más** en HEAD, el de `inscripciones` «feria sin limiteDiario», que tiene además la causa (b).

## 4. Diagnóstico por grupo

### A. Venta sin `vendedorUid` y/o con id que no es de grilla: 67 tests. Son tests desactualizados, no un defecto de la regla.

Las fixtures escriben la venta directamente, sin `venta.vendedorUid`. Además usan ids que no son de grilla, como `"p1"`, `"2"`, `m_0` (número 0), `"x1"`, `"e1"`, o añaden claves que `puestoNuevoDeGrilla` no permite (`id`, ver `equivalenciaPresupuesto.rules.test.js:120-122`).
El cliente real cumple las dos condiciones:

- pone `vendedorUid: uid` en `src/hooks/useFirestore.js:2006`;
- arma el id como `${prefijo}_${numero}` (`useFirestore.js:156`) y el extra como `<sector>_<n>` con exactamente las 5 claves que exige `extraNuevoDisponible` (`useFirestore.js:1140-1152`).

`panelVentas.rules.test.js:164-179` vende por `registrarVentasConCupo` con `molino_1` y pasa en HEAD. Los tests siguientes no.

- Solo (b): `compradores.rules.test.js:64-77` (helper sin `vendedorUid`, 5 tests), `presupuestoCodigo` 2, `reservas` 1, `inscripciones.rules.test.js:152` (helper `venta`), `firestore.rules.test.js` 1, `personasPorFeria` A1.3, `compradoresSinCodigo` 1.
- Solo (a): `equivalenciaPresupuesto.rules.test.js:23` (`PUESTO.id = "p1"`, 5 tests con el cliente real), `compradoresSinCodigo.rules.test.js:327,338` (`m_${i}` desde 0), `aceptacionS44` 3, `presupuestoCodigo` 2, `sobrescrituraCompradores` 1, `compradores` 1 (extra) y `ventaAccionesAutorizadas` 1 (lote de 10).
- Ambas: `equivalenciaPresupuesto.rules.test.js:116-127` (`loteHostil`: `id`, `"p1"` y sin `vendedorUid`; 16 tests de Tarea 8 y 9), `firestore.rules.test.js:148-166` y Tarea 2 (8), `endurecimiento` 4, `reservas` 3, `feriaInactiva` 3, `compradoresSinCodigo` 3, `cupoNoPierdeClaves` 1 y `ventaAccionesAutorizadas` 1.

Ojo, además: los `it.each` de Tarea 9 «venta nueva con X **se rechaza**» (`equivalenciaPresupuesto.rules.test.js:309-335`) hoy pasan **por la razón equivocada**. Los niega la compuerta o la atribución, no `identidadValida`. Esa cobertura está perdida aunque salgan en verde.

### B. Ficha `personas`: 10 tests. Es una regla que niega lo que el cliente necesita: regresión funcional frente a producción.

Regla de HEAD en `app/firestore.rules:1147-1155`:

- `update` exige `ventaRespaldaFichaMigrada`, que en :1384-1404 pide `resource.data.origen == null`. Una ficha que ya tiene `origen`, o sea todas las que se crean hoy, **no se puede actualizar nunca**.
- `delete` queda **solo para devs**. `main` permitía `operaFeria && fichaObsoleta`.

El cliente borra la ficha obsoleta como operador (`src/components/GestionPuestos.jsx:422` y :2079) y la reescribe con `setDoc` (:2105). Las dos cosas fallan en silencio: el `permission-denied` se traga o sale como aviso.
Consecuencias: quedan fichas con PII de ventas anuladas o corregidas, en contra de la minimización de la Ley 21.719, y la ficha no se refresca.

Tests afectados: `personasPorFeria.rules.test.js:126-130` (crear y actualizar), A1 (:156-170), S2, Codex 2 (×4) y S3 «lo que un admin guarda».

Caso aparte: «admin y devs también necesitan la venta» (`:138-142`). `f13ba2a` añadió `esRol(['devs']) ||` en `create` (:1148), así que devs crea fichas sin venta que las respalde. Es una relajación deliberada del commit que contradice el anti-envenenamiento S3 y lo que hace `main`.

### C. `user_sessions`: 1 test. El test está desactualizado: hay dos tests que se contradicen.

La regla (`app/firestore.rules:1625-1627`) deja borrar solo al dueño, a admin y devs, o una sesión con más de 10 minutos. Es lo que pide OBS-2 y lo que exige `firestore.rules.test.js` («otro activo solo lee»). Ese test falla con las reglas de `23b0199`.
`userSessions.rules.test.js:46-49` espera que un vendedor borre una sesión ajena y fresca. Ese test es el viejo.

### D. Lote de varias claves del cupo: 2 tests. Tests desactualizados, anteriores a `f13ba2a`.

`cuposCodigos.rules.test.js:150-155` y `hallazgosCodex.rules.test.js:175-190` exigen que un lote de 2 o 10 puestos se rechace («una clave por escritura»).
La regla (`app/firestore.rules:443-448`, `anadidas.size() <= 10`) y el cliente (`MAX_PUESTOS_POR_VENTA = 10`, `registrarVentasConCupo` vende el lote en una transacción) permiten hasta 10 claves. `firestore.rules.test.js` («un lote no añade más de 10 claves») también.

### E. Tenant: 1 test, que además tiene la causa (b).

`inscripciones.rules.test.js:60` siembra `ferias/f2` con `municipioId: "municipio-a"`, pero el usuario admin no tiene `municipioId`. Por eso `mismoMunicipio` (`app/firestore.rules:70-83`) lo niega.
Es un test desactualizado frente al aislamiento por municipio. **Riesgo de despliegue:** si en producción hay ferias con `municipioId` y cuentas admin o vendedor sin él, el gate de tenant las deja fuera.

### F. `mutacionesPresupuesto`: 2 tests. Mismo origen que A; el presupuesto queda sin medir.

La tabla de holgura da `-1` en todos los caminos de venta nueva porque la escritura base ya se niega sin relleno: el corte es `PERMISSION_DENIED … false for 'create'` y no `1000 expressions`. Las fixtures no traen `vendedorUid` ni ids de grilla.
**El presupuesto de la venta nueva con la compuerta no está medido.** Solo con HEAD sin la compuerta y sin la atribución el lote de 10 con PII, tarifa y minimización entra.
Dato aparte: el «camino con código (modificación)» tiene holgura 26, por debajo del criterio de 30. Hay que vigilarlo, pero no causa ninguno de los 83 fallos.

## 5. Corrección mínima recomendada por grupo (sin compactar globalmente)

1. **A (67): corregir los tests, no las reglas.** Mantener (a) y (b): las dos coinciden con lo que ya escribe el cliente y cierran ventas no atribuidas y puestos fantasma.
   - Añadir `vendedorUid: <uid de quien escribe>` en los helpers de venta: `compradores.rules.test.js:70`, `inscripciones.rules.test.js:152`, `equivalenciaPresupuesto.rules.test.js:121` y los equivalentes de firestore, endurecimiento, reservas, feriaInactiva, cupoNoPierdeClaves, presupuestoCodigo y compradoresSinCodigo.
   - Usar ids de grilla (`<sector>_<n>`, n ≥ 1) y quitar `id` del documento.
   - En Tarea 9, verificar que los casos «se rechaza» fallan por el campo que prueban: control positivo con la misma fixture.
   - Hoy, el cliente que sigue escribiendo ventas pasa estas reglas (panelVentas en verde). No hay que relajar nada para él.
   - Cuando las ventas nuevas vayan por la Cloud Function con `ventaServidor`, estas reglas siguen sirviendo para la vía del cliente mientras conviva.
2. **F: re-medir el presupuesto con las fixtures corregidas, antes de tocar las reglas.**
   - Ajustar las fixtures de `mutacionesPresupuesto` y `helpers/presupuesto.js` a `vendedorUid` y grilla.
   - Re-medir el lote de 10 con PII y reservas (`compradoresSinCodigo.rules.test.js:321-345` con `m_1..m_10`).
   - Si entonces aparece `1000 expressions`, el costo lo pone la compuerta (`idDeGrilla` hace `split` dos veces por puesto). La corrección mínima sería evaluar `idDeGrilla` una sola vez con `let`, y validarla con este mismo test de mutaciones.
3. **B (10): corregir la regla `personas`** (`app/firestore.rules:1147-1155`):
   - devolver `allow delete: if esRol(['devs']) || (operaFeria(feriaId) && fichaObsoleta(feriaId, rutId));` como en `main`;
   - en `update`, aceptar también una ficha con `origen` cuando `ventaRespaldaFicha(feriaId, rutId, request.resource.data)` se cumple. Hoy solo acepta la migración legacy;
   - decidir si devs puede crear fichas sin venta (el bypass de :1148). Lo recomendado es quitarlo y volver a S3.
   - Los tests de `personasPorFeria` ya fijan ese contrato.
4. **C (1): actualizar `userSessions.rules.test.js:46-49`.** Que el borrado ajeno de una sesión fresca falle y que pasen el del dueño, el de admin y el de una sesión vencida. La regla se queda como está.
5. **D (2): actualizar `cuposCodigos.rules.test.js:150-155` y `hallazgosCodex.rules.test.js:186-188`** para que un lote de ≤10 claves pase y uno de 11 falle, igual que la regla :443-448 y el cliente.
6. **E (1): sembrar `municipioId: "municipio-a"`** en los usuarios que operan `f2` en `inscripciones.rules.test.js`, o usar otra feria sin municipio. Antes del merge, revisar los datos de producción: cuentas sin `municipioId` frente a ferias con `municipioId`.

## Pendiente o sin verificar

- No se midió el presupuesto del lote de 10 con la compuerta y fixtures válidas.
  El test temporal para medirlo lo bloqueó el hook de arquitecto: la sesión de Claude no escribe código. Es lo primero que conviene medir tras corregir las fixtures (punto 2).
- Las variantes se corrieron sobre los 17 archivos que fallan más `aislamientoTenant`. `mutacionesPresupuesto` solo se corrió en HEAD (suite completa) y en `main`.
- Efecto lateral de correr la suite en el worktree de origen: se reescribieron `app/firestore-debug.log` y `.superpowers/minimax/s44-lote-s38/mutaciones.txt`, ambos ignorados por git. `git status` está limpio.
