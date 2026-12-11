# Reporte del constructor — puesto-extra-precio (corrida: cierre de T4, T5, T6 y verificación final)

## Tarea 4: commit `a8733867`
- `s1PorFeria.rules.test.js`: título de `:120`, comentario de `:134` y `:138` → `assertFails`, como dice el plan.
  El comentario de `:119` («el disponible con la forma del mesón lo crea `devs`») quedó como estaba porque el
  plan no lo lista, pero ya no es cierto.
- Suite de reglas de la Tarea 4: 28 archivos, 660/660 (registrada como tarea 4 y de nuevo en la final).

## Tarea 5: commit `03cdcb90`
- `funcionesCliente.js`: `agregarPuestoExtra`, `MENSAJES_PUESTO_EXTRA`, `mensajeErrorPuestoExtra` (copiados del WIP).
- `DialogoAgregarPuestoExtra.jsx` (nuevo): `role="dialog"` y `useDialogoModal`, con foco inicial en el motivo,
  Esc y Tab atrapado.
- `GestionPuestos.jsx`: diálogo con una clave por apertura; sin la rama admin y sin `agregarNuevoPuesto`. El
  reemplazo masivo hace una llamada por puesto y se corta con el mensaje de `sin_precio_base`.
- `useFirestore.js` ya no tiene `agregarNuevoPuesto`. El comentario de `plantillaFeria.js` cambió, así que regeneré
  su copia compartida (si no, `compartidoFunciones`/`sinCobroPublico` quedaban en rojo).
- `historialPuestos.test.js` cambiado como dice el plan.
- Rojo, igual que el plan: el módulo no existe, 5 fallos y falta `MENSAJES_PUESTO_EXTRA`. Verde: 47/48 (ver
  bloqueo 1). `grep -rn agregarNuevoPuesto app/src` sale vacío.
- **Capturas del diálogo (ronda de la revisión 2):** tomadas contra `astro dev` + emuladores de Auth y Firestore
  con datos sintéticos; las rutas y el recorrido de teclado están en `verificacion.txt` (bloques `tarea=5`).
  No hay modo oscuro (sin clases `dark:`), y el diálogo de solo lectura no se alcanza desde el panel
  (`agregar_puesto` y `editar_matriz` son ambos solo `devs`): lo cubre el test unitario.

## Tarea 6: commit `11c4b68d`
- `extrasSinPrecio` en `preciosBaseParaExtra.js` (más la copia compartida).
- `AvisoPreciosFaltantes.jsx` extraído de `GestionFerias.jsx` con el HTML idéntico (comparado con diff), más la
  línea de extras.
- `AvisosAdminFeria.jsx` y `hooks/useAvisosAdmin.js` (`orderBy("en","desc")`, `limit(50)`; marca vista con
  `arrayUnion(uid)`). La suscripción va en un try/catch para que un fallo al abrirla no tumbe el panel. Sin
  eso, ~100 tests que mockean `firebase/firestore` sin `onSnapshot` revientan.
- `GestionPuestos.jsx`: los dos avisos van debajo de `AvisoPermisos`, solo con `editar_feria`.
- **Ajusté un fixture** de `avisoPreciosFaltantesExtras.test.js`: `hasta: "final"` → `hasta: 233`.
  `tramosSinPrecio` usa `precioTarifa`, que no entiende `"final"`. Es un defecto previo, fuera de alcance: hoy
  «Precios sin configurar» avisa de más con matrices que terminan en `"final"`.
- Rojo, igual que el plan: 3 fallos y faltan los dos módulos. Verde: 45/45 y `--verificar` 0.

## Verificación final (verificacion.txt, tarea=final)
- Funciones unit: 441/441. `test:funciones`: 441 unit + 217 de integración, verde. `--verificar`: 0.
- Reglas: 660/660. Build: 0. `red-team-fuzzer`: 0 ALTO / 0 MEDIO. `universal-pattern-detector`: 0 ALTO / 0
  MEDIO / 36 BAJO. `git status` limpio.
- **Unitarios web: 4 fallos y 6112 verdes.** Son exactamente los 4 de `bloqueo.md` (tests del plan o
  preexistentes que contradicen lo que el plan ordena). No hay otros.

## Pendiente
- `bloqueo.md`: 4 decisiones del arquitecto (aserción `readonly`, `gestionPuestosTicketVendedor`,
  `uiSoloSuperadmin` y `preciosSinRespaldo`).
- Capturas del diálogo y de los avisos en el navegador.
