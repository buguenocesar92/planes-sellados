Revisé el plan, los 6 commits y el diff completo. También contrasté `verificacion.txt` con el código y lo leí dentro de `firestore.rules` y `useFirestore.js`. **No encontré nada que bloquee: el resultado es APROBADO.**

**Lo que se pidió en cada tarea está hecho**
- **Tarea 1 (atribución de una venta):** `firestore.rules:231-235`. Ya no se puede cambiar, agregar ni borrar `vendedorUid` de una venta existente. Anular con `venta: null` sigue permitido, pero exige ticket. Los tests cubren lo que pide el plan: (a) un vendedor no se atribuye una venta ajena, (b) no puede borrar la atribución, (c) el pago, el seguimiento y la anulación pasan, (d) un admin tampoco puede reasignar. Antes del cambio, 3 de estos tests fallaban; después pasan.
- **Tarea 2 (una sola fecha de venta, `config/dia`):** la jornada se abre en `config/dia` y la regla falla cerrado si no está abierta (`firestore.rules:121-128`, `:178`, `:346`). Solo `devs` y `admin` pueden escribirla, y cualquier usuario activo puede leerla (`:385-390`). En el cliente, la venta lee `config/dia` dentro de la misma transacción (`useFirestore.js:1291-1293`). El panel muestra el aviso, y solo admin y devs ven el botón para abrir la jornada. Están los cuatro casos de test del plan, los fixtures se ajustaron y la documentación quedó escrita.
- **Tarea 3 (migración de fichas):** por defecto solo copia a ferias donde haya una venta a ese RUT. El modo permisivo exige `--sin-verificar-ventas --confirmar` y avisa. Ante un error se imprime solo `error.code`, también en el `catch` de `main`. Hay tests de cada punto.
- **Tarea 4 (ids con tilde o ñ):** el ticket acepta ids de hasta 80 caracteres sin `/` ni coma, o ids de grilla completos. Se mantienen el tope de 1 a 50 puestos y el control `join/split`. Tests: `artesanía_1`, `ñuñoa_2` y el id de grilla más largo se emiten y se anulan; los ids con `/`, coma, más de 80 caracteres, vacíos o no texto fallan.
- **Tarea 5 (Historial):** se quitó la generación del código en la bitácora; la decisión está explicada en el commit y en el comentario 14.
- **Tarea 6 (puestos duplicados):** los puestos se deduplican conservando el orden, antes de aplicar el tope de 50. Hay tests.
- **Tarea 7 (verificación final), según la salida de MiniMax:**
  - `npm run test:unit`: 361 tests en verde.
  - `npm run test:reglas`: 182 tests en verde.
  - `npm run build` termina bien.
  - Tests del seed: 29 en verde y 4 saltados (los de emulador); con emulador, 4 en verde.
  - Pruebas adversariales: 31 en verde, corridas en una copia con `config/dia` sembrado. Es razonable, porque sin jornada abierta ahora toda venta falla por diseño.
  - Hay un commit por tarea, y los que tocan reglas dicen PROVISIONAL.

**Desviaciones aceptables, que no exigen cambios**
- **Ventas antiguas sin `vendedorUid`:** el plan pedía que `vendedorUid` existiera siempre en un update. La implementación solo impide tocarlo, porque las ventas antiguas no lo tienen y exigirlo bloquearía su seguimiento de pago. Conviene anotarlo en la documentación.
- **Abrir la jornada en la primera hora del día:** `jornadaValida` (`firestore.rules:142`) sigue usando `esHoyEnChile`. Durante la primera hora local, un admin todavía podría abrir la jornada con la fecha de ayer. Aun así, sigue habiendo una sola fecha válida a la vez, y el cliente siempre escribe la de hoy.
- **Reasignar en dos pasos:** con ticket se puede pasar un puesto a `disponible` y volver a venderlo con el uid propio. Eso cuenta como venta nueva: consume cupo, exige jornada abierta y queda atribuida. Es lo mismo que anular y revender.

**Detalles menores**
- `GestionPuestos.jsx:1167`: el comentario «Quita el parámetro de la URL de asignación» quedó encima de `handleAbrirJornada`; corresponde a `cancelarAsignacion`, más abajo.
- **Test de Historial más débil:** `historialSinCodigo.test.js:826` ahora solo revisa que no esté el `import`. Lo compensa el test de render, que comprueba que no se llama a `useCodigoAutorizacion`.
- **Tests de emulador del seed:** la primera corrida se agotó a los 5 s (por el aviso `MetadataLookupWarning` de firebase-admin) y pasó al repetirla con `--testTimeout=60000`. Parece un problema del entorno, pero no es la salida tal como la espera el plan.
- **Cuenta desactualizada en la documentación:** `docs/hardening-2026-10-27.md` sigue diciendo «25 tests» del seed; ahora son 29.

VEREDICTO: APROBADO
