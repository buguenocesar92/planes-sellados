# venta-puestos — resumen-feria-tiempo-real (resumen público de la feria en tiempo real)

Rama `feature/claude-resumen-tiempo-real-20261111` · worktree `~/Dev/muni/.worktrees/vp-resumen-tiempo-real-20261111`
· base `379ca67` (`origin/main`) · plan `.superpowers/minimax/resumen-feria-tiempo-real/plan.md` (sellado; **v1**, con
la reescritura de la Tarea 2 tras el diagnóstico de la carrera de borrado).

**Revisión del arquitecto: APROBADO** (Codex, ronda 2, salida 0). Sin pendientes en la cola de provisionales.

**Todo queda en local**: sin push, sin PR, sin merge, sin despliegue y sin Telegram (fuera de alcance del plan).

## Qué quedó

| Commit | Qué |
| --- | --- |
| `283c64b` | Proyección pública de la feria con solo agregados (`src/lib/resumenPublico.js` + copia para Functions) |
| `7e15616` | Recálculo con control de carrera y los cinco disparadores (`src/publico/resumen.js`, `src/index.js`) |
| `088a4fd` | Regla pública: el resumen se lee sin sesión y nadie lo escribe |
| `1055636` | La fecha del cupo de prueba ya no es la fecha fija de hoy |
| `5429e4e` | Tildes y nombres de test legibles |
| `1b74381` | El cierre del código compartido crece con el resumen público (31 entradas) |
| `fa162c0` | La carrera al borrar la feria ya no resucita el resumen |
| `923cfc1` | El log del recálculo lleva la duración |
| `2ec69df` | El test de cupos vuelve a la base sellada (archivo fuera de alcance) |
| `0fbc3e2` | El borrado del resumen comprueba la feria en la transacción (corrección de la ronda 1) |

11 archivos, +1.293/−2 líneas: `app/src/lib/resumenPublico.js`, `app/functions/compartido/resumenPublico.js`,
`app/functions/scripts/copiarCompartido.mjs`, `app/functions/src/publico/resumen.js`, `app/functions/src/index.js`,
`app/firestore.rules`, y sus tres suites (`app/functions/tests/unit/resumenPublico.test.js`,
`app/functions/tests/unit/resumenDisparadores.test.js`, `app/functions/tests/integracion/resumenPublico.test.js`,
`app/tests/reglas/resumenPublico.rules.test.js`) más el ajuste del conteo del cierre en
`app/tests/unit/compartidoFunciones.test.js`.

### El contrato publicado

`ferias/{feriaId}/publico/resumen` lleva solo agregados: totales y vendidos por sector, por rubro con su tope,
inscripción (abierta/abreEn/cierraEn), ubicación validada, citas de pago (solo la fecha) y `version: 1`. Nunca
RUT, teléfono, correo, nombre ni montos.

### La corrección de esta ronda (Tarea 2)

El borrado del resumen cuando la feria falta ya no es un `delete` suelto: va dentro de una transacción que vuelve a
leer la feria y el resumen, y solo borra si la feria **sigue** ausente. Con eso, una feria recreada entre la lectura
inicial y el borrado conserva el resumen nuevo (test `5b`).

## Verificación (en `verificacion.txt`)

| Verificación final | Resultado |
| --- | --- |
| `cd app && npm run test:unit` | 374 archivos, **4.122 en verde** (1 omitido) |
| `cd app && npm run test:funciones` | unitarios **321** + integración **144** (22 y 14 archivos) |
| `cd app && npm run test:reglas` | **1.037 en verde** (incluida la holgura de `mutacionesPresupuesto`) |
| `cd app && npm run build` | 11 páginas |
| `red-team-fuzzer .` | 0 ALTO / 0 MEDIO |
| `universal-pattern-detector --with-semgrep .` | 0 ALTO / 0 MEDIO (78 BAJO, los mismos de la línea base) |
| `git diff --check` | limpio |

Verificaciones por tarea (en verde, todas posteriores al último commit): `resumenPublico.test.js` y
`verificar-compartido` (Tarea 1), `emulators:exec` de la integración y `test:funciones` (Tarea 2),
`test:reglas` con el filtro del resumen y la suite completa (Tarea 3).

## Lo que había que corregir y cómo

- **La revisión 1 (ronda 1) pedía CAMBIOS por una verificación interrumpida**: el bloque de `test:funciones` había
  quedado sin su marca `fin` (el proceso se cortó a mitad). Se retiró el bloque huérfano —la cola está en
  `verificacion-interrumpida-1.log`— y se volvió a correr **en serie**, sin dos verificaciones a la vez: las marcas se
  anidan y el arquitecto las lee como interrumpidas. También se detuvieron los emuladores que quedaron vivos de esa
  corrida cortada (`firestore` en 8385 y el runtime de Functions), que occupied los puertos de la prueba.
- **La ronda anterior había dejado un `bloqueo-r5.md`**: el plan pedía dejar `compartidoFunciones.test.js` en 30
  entradas y a la vez mantener `resumenPublico.js` en el cierre de `copiarCompartido.mjs` — imposible, el cierre son
  31. El plan revisado ya lo autoriza de forma explícita («Fuera de alcance»: solo se admite `30 → 31` con su
  comentario), así que el punto quedó resuelto y no bloquea nada.

## Fuera de alcance (no se tocó)

- Web municipal y endpoint de API (otro repositorio), `registrarVenta`, grilla de puestos, validación de topes.
- Cualquier regla distinta de `ferias/{feriaId}/publico/{documento}`; `app/tests/reglas/cuposCodigos.rules.test.js`
  no tiene cambios.
- Pisos o tests de holgura S44; nombres, contratos, región, límites, frecuencia o filtros de los disparadores.
- `.env`, archivos sops, tokens, contraseñas, certificados y cualquier credencial.

## Nota para la puesta en producción

El documento se publica desde la Cloud Function con Admin SDK (no pasa por las reglas) y lo lee cualquiera sin sesión.
Antes de encenderlo en producción hay que revisar la **exposición**: el resumen es público por diseño, así que
conviene confirmar que el `nombre` de la feria, la `ubicacion` y las `citasPago` que se publican son los que la
municipalidad quiere hacer públicos.
