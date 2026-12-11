# venta-puestos — vp-reglas-tenant (reglas aisladas por municipio y sin autoautorización)

Rama `bugfix/claude-vp-reglas-tenant-20261110` · worktree `~/Dev/muni/.worktrees/vp-reglas-tenant-20261110`
· base `9025c0b` · plan `.superpowers/minimax/vp-reglas-tenant/plan.md` (sellado; **v3**, dos re-plans del
arquitecto: Codex, rondas 2 y 4).

**Revisión del arquitecto: APROBADO** (Codex, ronda 5, salida 0). Sin pendientes en la cola de provisionales. Hubo
cuatro rondas previas con re-planes del plan (v2 en la ronda 2, v3 en la ronda 4); el plan v3 es el que manda.

**Todo queda en local**: sin push, sin PR, sin `firebase deploy` de reglas y sin Telegram (fuera de alcance del plan).

## Qué quedó

| Tarea | Qué | Commit |
| --- | --- | --- |
| 1 | Lecturas con PII y tarifas solo del municipio de la feria; el `alcalde` deja de leer las colecciones raíz pre-S38 | `e2f24d0` |
| 2 | Escrituras de inscripciones y del espejo público solo del municipio de la feria | `6874a7a` |
| 3 | Sin autoautorización (con o sin interruptor) y sin consumo de códigos de otro municipio | `be2d876` |
| revisión 1 | Correcciones del arquitecto (Codex, ronda 1) | `041ccb2` |
| revisión 2 | Tarifa huérfana: la regla exacta del plan v2 + la feria tiene que existir para comparar municipio | `28c1ac9`, `2ed50cb` |
| revisión 3 | Restauración exacta de los dos archivos que el plan v3 prohibía modificar | `50eeacc` |

### Tarea 1 — lecturas

- `compradores`: se cae el atajo `|| esRol(['admin'])`. Ahora se lee con `operaFeria(feriaId)`: el admin y el
  `devs` de **su** municipio y el vendedor asignado. El `alcalde` ya no leía y sigue sin leer.
- `ventas_anuladas`: el respaldo guarda la venta completa (con RUT, teléfono y correo en las ventas legadas). Se lee
  solo desde el municipio de la feria.
- `tarifas`: `allow read: if esRol(['devs', 'admin', 'alcalde']) && mismoMunicipioPropio(feriaId);` — exactamente
  como pide el plan v2. Una tarifa **huérfana** (la feria fue borrada) no tiene tenant verificable: no la lee nadie,
  ni su autor (`por`) ni `devs`.
- Colecciones raíz `puestos` y `puestos_extra` (pre-S38, sin municipio, con la PII de la venta en el documento): el
  `alcalde` deja de leerlas. El panel las escuchaba sin feria, con callback de error vacío: no se rompe.

### Tarea 2 — escrituras

- `inscripciones` (`update` y `delete`): exigen el mismo criterio que su `read` (municipio de la feria y modo
  estricto). Antes, un admin de otro municipio cambiaba el estado o borraba inscripciones ajenas, y en modo estricto
  una feria sin municipio la gestionaba cualquiera.
- `inscripciones_publicas` (el espejo del formulario): el municipio va **después** de `espejoPublicoBienFormado`,
  que ya garantiza que la feria existe (`mismoMunicipio` lee la feria con `get(...).data`).

### Tarea 3 — autoautorización

- Se borra `separacionDeFunciones()`: la regla rechaza **siempre** que quien emite un código lo consuma, con o sin el
  interruptor `configuracion/autorizacion`. El panel ya lo rechazaba desde S2; la regla cierra el atajo del SDK.
  El documento `configuracion/autorizacion` se conserva por compatibilidad, pero ya no cambia nada
  (`docs/deploy-produccion.md` §5 actualizado: sin «decisión pendiente» y con la consecuencia operativa de que cada
  feria necesita dos personas).
- Un código **ligado** a un puesto solo lo consume quien opera esa feria (mismo criterio que su lectura): antes un
  admin de otro municipio podía quemar un código ajeno.

## Verificación (en `verificacion.txt`)

Las cuatro verificaciones del plan v3, con sus comandos exactos, en verde:

| Tarea v3 | Verificación | Resultado |
| --- | --- | --- |
| 1 | `lecturasTenant` (10 tests, con la tarifa huérfana para autor y `devs`) | 10/10 |
| 2 | `inscripcionesTenant` (8 tests) | 8/8 |
| 3 | Prueba estructural del texto documental | OK |
| 4 | Prueba estructural de `rf04Tarifas` restaurado | OK |

Además:

- Unitarios de la app: **3.916 en verde** (353 archivos, 1 omitido).
- Funciones: unitarios **279** + integración **133** (20 y 13 archivos).
- Build: 11 páginas.
- Presupuesto de 1.000 expresiones: `presupuestoCodigo` y `mutacionesPresupuesto` en verde. La holgura queda en la
  línea base (camino con código 26, anulación 59, venta nueva 54; pisos en 20): la comprobación de que la feria
  existe va en `mismoMunicipioPropio` y no en `mismoMunicipio` porque el camino caliente de la venta no puede gastar
  una lectura más (con el chequeo global la holgura bajaba a 21 y reventaba el lote que crea la feria con su tarifa).
- `red-team-fuzzer .`: 0 ALTO / 0 MEDIO. `universal-pattern-detector --with-semgrep .`: 0 ALTO / 0 MEDIO (64 BAJOS
  heredados del repo).

### Lo que queda en rojo, y por qué (decisión del plan v3)

**La suite de reglas tiene UN caso en rojo**: `rf04Tarifas.rules.test.js` → «borrar la feria y recrearla con el mismo
id no borra ni reescribe el rastro». Ese caso borra la feria y después lee la tarifa **con las reglas puestas**; con la
regla corregida esa lectura se deniega (sin feria no hay tenant verificable), así que el caso no puede pasar.

El plan v3 lo asume explícitamente (sección «Cambios al plan»): la Tarea 4 se verifica **estructuralmente** (el
archivo queda restaurado al estado base) y la verificación funcional del aislamiento la hacen las suites de tenant
(`lecturasTenant`, `inscripcionesTenant`, que están en verde). La consecuencia técnica: **borrar una feria deja su
rastro de tarifas ilegible con las reglas puestas** (se puede leer con el Admin SDK, como hace el test).

## Desviaciones del plan (y por qué)

1. **`mismoMunicipioPropio` exige que la feria exista**. Sin esa comprobación, `mismoMunicipio` se libra del error de
   evaluación de `get(...).data` en la rama `r == 'devs'` y `devs` leía la tarifa huérfana de otro tenant (el caso que
   el plan v2 quiere cerrar). Va acotada a ese predicado (no al compartido) por el presupuesto de expresiones.
2. **`docs/minimizacion-pii-compradores.md` quedó con el texto base** (el plan v1 pedía cambiarlo; el plan v3 lo
   prohíbe). Ese texto hoy **ya no describe lo que las reglas hacen**: dice que lo leen «`admin` y `devs`», cuando en
   realidad lo leen `devs`, el `admin` de su municipio y el vendedor asignado, y el `admin` de otro municipio no lo
   lee. Es deuda documental: corregirlo necesita que el plan lo autorice.
3. **`strixCierreS2.rules.test.js`**: el plan (T3 del v1) manda cambiar el uid **consumidor** del caso que falla, nunca
   la expectativa; se cambió «autorizador» por «otro». Quien emite el código ya no lo consume, con el interruptor
   apagado o ausente: eso lo prueban `autoautorizacion` (nuevo) y `endurecimiento` (el caso que el plan sí autoriza
   cambiar).

## Lo que quedó fuera de alcance

- Push, PR, merge, `firebase deploy` de reglas y Telegram: todo en local.
- Correr `seed/migrar-compradores.mjs` y encender `configuracion/minimizacion.ventaSinPII`: es lo que saca de verdad la
  PII legada de la `venta` que el alcalde lee (operación de datos con doble llave; la decide César).
- `modificar:sobrescribir` no evalúa `ventaPiiPermitida` (presupuesto de 1.000 expresiones): puede reintroducir PII en
  la `venta` aun con el interruptor encendido. Queda anotado, no se toca.
- `match /historial` (lectura global de admin/alcalde) y `config/dia` (documento único para todo el sistema): fuera de
  alcance por el plan.
- La API Laravel (`ferias-api-graneros`) y el frontend: el panel ya cumple (consulta solo la feria abierta y rechaza el
  código propio).

## Pendiente que se le deja a César

1. **El caso de `rf04Tarifas` en rojo**: si prefieres la suite en verde, la salida es cambiar ELEGIR una de las dos:
   (a) que la regla vuelva a permitir leer la tarifa huérfana a su autor (el bypass que el plan v2 descartó), o (b) que
   se autorice modificar ese test (lo que el plan v3 prohíbe). Con la regla actual, no caben las dos cosas.
2. **`docs/minimizacion-pii-compradores.md` desactualizado**: dice que lo leen «`admin` y `devs`» y ya no es así.
3. **Un admin sin `municipioId` sobre una feria CON municipio** pierde la lectura de compradores y las escrituras de
   inscripciones (es el mismo criterio que ya tenía el `read` de inscripciones). En producción los perfiles y las
   ferias tienen `municipioId` tras el respaldo de tenant.
4. **Un `admin` sin municipio propio puede seguir leyendo las colecciones raíz** `puestos`/`puestos_extra`: no tienen
   municipio con el cual comparar (son pre-S38). Se cerraría migrándolas o derivándolas a `ferias/{id}/`.
5. `docs/integracion-pr6-ensayo-2026-10-29.md` (ensayo del 2026-10-29) sigue diciendo, en su guía de resolución de
   conflictos de fusión, que hay que mantener la cláusula `!(separacionDeFunciones() && ...)`, que ya no existe. Se
   restauró el archivo sin tocar (el plan no lo contempla): la nota queda como deuda documental.
