Sigo esperando al agente que resume `verificacion.txt`; con su resultado emito el veredicto.

Pido cambios: el código cumple el plan, pero faltan las capturas del diálogo y el registro de la suite web de la Tarea 7 no está a nombre de esa tarea.

**Código contra el plan (Tareas 3 a 7):**
- **Tarea 3 (función que crea el puesto extra):** quedó como pide el plan. El segundo factor ahora sale de `EXIGIR_MFA`, como en las demás funciones administrativas; cambiar el precio heredado exige `editar_matriz`; la transacción revisa en una sola lectura si ya existe un extra o un puesto de la grilla con el mismo id; y el cálculo de cobertura de precio vive en una función compartida, con su copia regenerada.
- **Tarea 4 (reglas):** ningún cliente puede crear un puesto extra (`allow create: if false`). El `update` suma solo la condición que impide tocar `creadoPor` y `motivo`. `avisos_admin` quedó con el texto exacto del plan, y los cuatro tests existentes se cambiaron solo en las líneas indicadas.
- **Tarea 5 (panel):** el diálogo, la llamada a la función y el reemplazo masivo cumplen lo pedido. Hay una clave de idempotencia por apertura del diálogo y el navegador ya no escribe `puesto_agregado`. `agregarNuevoPuesto` y la rama de código de autorización del admin al agregar ya no existen.
- **Tarea 6 (avisos):** `extrasSinPrecio`, `AvisoPreciosFaltantes`, `AvisosAdminFeria` y `useAvisosAdmin` cumplen el plan, y la suscripción a los avisos solo se abre con `editar_feria`. El fixture que cambia `"final"` por `233` es válido y está explicado en el commit `11c4b68d`.
- **Tarea 7:** los cuatro tests quedaron como pide el plan.
- **Seguridad:** no encontré IDOR, inyección, SSRF ni secretos. El cliente no puede crear extras ni avisos, y en un aviso solo puede agregar su propio uid a `leidoPor`.
- **Alcance:** no hay cambios fuera de lo pedido.

**Verificaciones:** los tres comandos que salieron en rojo en la revisión 1 (suite web de la Tarea 5 y de la 6, y el vitest de la Tarea 5) se repitieron y salen con 0, así que nada de esa revisión sigue pendiente. Cada tarea tiene su rojo esperado y su verde, y no queda ningún bloque abierto. La verificación final está en verde:
- unitarios web: 6116 tests verdes y 6 omitidos;
- unitarios de funciones: 441 de 441;
- integración con emulador: 217 de 217;
- reglas de Firestore, suite completa: 1240 de 1240;
- build: 0;
- `red-team-fuzzer` y `universal-pattern-detector`: ningún hallazgo alto ni medio;
- `git status --short`: vacío.

Corrijan esto:

1. **`.superpowers/minimax/puesto-extra-precio/verificacion.txt`, criterio de aceptación de la Tarea 5 (`plan.md:937`).**
   - **Qué está mal:** no hay capturas del diálogo «Agregar puesto extra». `reporte.md:20-22` dice que no se tomaron porque la batería de tests ocupaba la máquina, pero eso ya no es así: la batería final terminó verde. Además, el plan pide que las rutas o la razón queden en `verificacion.txt`, no en el reporte.
   - **Corrección esperada:** levantar el panel con emuladores (`npm run dev` más la siembra) y tomar con chrome-devtools o playwright:
     - el diálogo en escritorio y en móvil;
     - el diálogo de solo lectura y el editable;
     - el caso sin precio base;
     - el foco atrapado y el cierre con Esc;
     - los avisos «Puestos extra agregados» y «Precios sin configurar» en `GestionPuestos`.

     Registrar las rutas `.png` en `verificacion.txt` con `verificar.sh puesto-extra-precio 5 '<comando que las genera o ls de las rutas>'`. Si el panel de verdad no tiene modo oscuro, decirlo ahí mismo en una línea, con la evidencia: `! git grep -n "dark:" app/src/components/DialogoAgregarPuestoExtra.jsx app/src/components/GestionPuestos.jsx`.

2. **`verificacion.txt:31628`, registro de la Tarea 7 (`plan.md:1131-1133`).**
   - **Qué está mal:** el plan pide registrar con la etiqueta de la Tarea 7 los dos comandos. Solo el vitest de los cuatro archivos (`:31614`) quedó así; `env -C app npm run test:unit` quedó como `tarea=final`.
   - **Corrección esperada:** volver a correr `bash $S/verificar.sh puesto-extra-precio 7 'env -C app npm run test:unit'` (con timeout largo, porque la suite pasa los 10 minutos) y que salga 0.

VEREDICTO: CAMBIOS

Esta espera ya no hacía falta: el resumen de `verificacion.txt` llegó antes y la revisión de la ronda 2 ya está entregada. No hay nada nuevo que revisar.

El código cumple el plan y todas las verificaciones terminan en 0. Quedan dos pendientes:

1. **Capturas de la Tarea 5:** no hay capturas del diálogo «Agregar puesto extra» ni de los dos avisos. Hay que tomarlas y anotar sus rutas en `verificacion.txt` con `verificar.sh … 5`. Si el panel no tiene modo oscuro, hay que dejarlo dicho ahí mismo, con la evidencia `! git grep -n "dark:" …`.
2. **Registro de la Tarea 7:** `env -C app npm run test:unit` quedó registrado como `tarea=final`, no como Tarea 7. Hay que volver a correrlo con `verificar.sh puesto-extra-precio 7 'env -C app npm run test:unit'` y un timeout largo.

VEREDICTO: CAMBIOS
