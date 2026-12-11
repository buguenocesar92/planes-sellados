## Revisión de instrumentos-v2, ronda 1

Revisé el diff contra el plan sellado, tarea por tarea. Todo lo que pide el plan está hecho y no encontré nada que bloquee la aprobación.

**Tarea 1 (test actualizado).** `scripts/verificar-instrumentos.sh` es copia de `aceptacion.sh`: `cmp` sale con 0 y el archivo está versionado. La corrida en rojo da 19 fallas, todas esperables antes del cambio. El test sí comprueba el comportamiento pedido:
- las frases ancla;
- que ya no aparezca «R-11 a R-15»;
- la versión 0.2 y la fila de historial, en el Markdown y en el PDF;
- los puntajes de R-16 y R-17 (`| 3 | 4 | 12 Alto |`) y la fila Alto exacta de 14.3;
- que 14.4 tenga exactamente 4 filas y no traiga cantidades ni fechas.

**Tarea 2 (Riesgos).**
- R-16 y R-17 están en 14.1 con los valores literales del plan, y en 14.2 con descripción, controles, opción, residual y tratamiento literales.
- R-13 cambió de nombre en 14.1 y su detalle en 14.2 agrega el caso H-3; sus puntajes no cambiaron. R-15 agrega H-2 en 14.2.
- Las dos menciones de «R-11 a R-15» pasaron a «R-11 a R-17».
- El párrafo de 14.3 tiene la frase nueva sobre R-16 y R-17, y la fila Alto está exacta.
- La tabla 14.4 tiene las 4 filas con el riesgo, el estado y lo pendiente que fija el plan. La celda pendiente de H-1 y el punto 11 de Decisiones pendientes coinciden letra a letra con el plan, y la lección de H-4 está literal.
- En 14.4 no hay cifras, nombres ni fechas de cierre.

**Tarea 3 (DRP).** La lección nueva está en 13.1. Describe el caso H-4, trae la regla literal con «si no puede comprobar la copia, avisa» y remite a R-17. Ambos documentos quedaron en versión 0.2 con su fila de historial.

**Tarea 4 (estado y verificación final).**
- La línea del comando de PDF en `ESTADO.md` dice «--version 0.1 (0.2 para DRP y Riesgos)».
- Las palabras quedaron en 4.832 para el DRP y 5.242 para Riesgos (tope: 5.300). Las páginas, en 15 y 14 (tope: 16).
- El conteo de «[verificar]» de Riesgos sube de 19 a 21, lo que cuadra con las dos marcas nuevas.
- El test completo da `RESULTADO: OK (6 instrumentos)`. Los dos escáneres de seguridad no reportan hallazgos.
- Lo que dice `verificacion.txt` calza con el diff: no veo que la evidencia contradiga los cambios.

**Seguridad y alcance.**
- En los documentos no aparecen secretos, rutas, nombres de sistemas o cuentas, ni detalles explotables.
- Solo cambiaron los archivos que nombra el plan, más los PDF regenerados.
- No hay push.

**Observación, sin bloquear.** La sección 14.4 tiene unas 180 a 200 palabras y el plan presupuesta 150 o menos. Casi todo ese texto lo exige el propio plan de forma literal; solo la celda pendiente de H-1 suma unas 32 palabras. Los topes que sí importan se cumplen: 5.242 palabras y 14 páginas.

Queda una pregunta para el coordinador, como dice el plan: si los volcados sin cifrar (H-1) deben evaluarse como posible brecha de datos personales según la Ley N° 21.719. Hoy está marcado con «[verificar]» en el documento.

VEREDICTO: APROBADO
