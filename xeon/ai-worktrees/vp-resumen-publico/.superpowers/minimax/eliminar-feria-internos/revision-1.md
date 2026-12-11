Revisión de `eliminar-feria-internos`, ronda 1: la implementación cumple el plan sellado y no hay ítems de cambio.

**Método.** Leí completos el plan, el diff y los commits, y `recalcularResumen` en el árbol. `verificacion.txt` tiene 33.737 líneas y no hay grep en esta sesión: lo barrieron por tramos seis subagentes (lectura visual), y yo confirmé directamente todas las marcas `### VERIFICAR` y los resúmenes de test que reportaron.

**Tarea 1 — `internos` en `SUBCOLECCIONES_SIN_HISTORIA`**
- `app/functions/src/ferias/nucleo.js:28-32`: `"internos"` va al final de la lista y el comentario nombra `rutaControl`. El núcleo no importa `resumen.js`.
- `adminEliminarFeria.test.js`: los siete cambios del plan están literales (imports, `CONTROL_RESUMEN`, `sinRestos`, siembra en `vacia` y `usada`, reemplazo de la línea 67, aserción en `usada`, dos casos nuevos). Los motivos esperados no cambiaron y los disparadores siguen encendidos.
- `eliminarFeria.test.js`: el caso unitario y su import son los del plan.
- `docs/deploy-produccion.md:972`: suma `internos` con la glosa pedida.

**Tarea 2 — el control no sobrevive a su feria**
- `app/functions/src/publico/resumen.js:172`: `refControl` sube junto a `ref` y `refFeria`, y se quita la declaración duplicada.
- `resumen.js:182-187` y `:231`: `tx.delete(refControl)` en las dos ramas de feria ausente, sin lecturas nuevas.
- `reclamarRecalculo`, `atenderCambio` e `index.js` quedaron intactos; el comentario de `rutaControl` está actualizado.
- `resumenRecalculo.test.js`: `CONTROL`, `borrar` y el `describe` de cinco casos son los del plan. Los casos 1 a 3 comprueban el borrado real y el 4 que una feria recreada conserva su control.

**Verificaciones contrastadas con el diff**

| Bloque | Líneas | Resultado |
|---|---|---|
| Tarea 1 rojo | 1–42 | exit=1; falla solo el unitario nuevo (`to include 'internos'`), 465/466 |
| Rojo de integración a mano | 43–114 | 18 fallos con `feria_con_historia` y motivos `['puestos','internos']` |
| Tarea 1 verde | 115–7475 | exit=0; unit 466/466, integración 269/269 |
| Tarea 2 rojo | 7476–7588 | exit=1; fallan exactamente los casos 1, 2 y 3 (13 pasan) |
| Tarea 2 verde | 7589–16158 | exit=0; unit 471/471, integración 269/269 |
| Final, corrida 1 | 16159–24690 | exit=0; 471 y 269 |
| Final, corrida 2 | 24691–33298 | exit=0; 471 y 269 |
| `red-team-fuzzer .` | 33299–33306 | exit=0; 0 ALTO, 0 MEDIO |
| `universal-pattern-detector --with-semgrep .` | 33307–33736 | exit=0; 0 ALTO, 0 MEDIO, 47 BAJO |

- **Consistencia:** los conteos cuadran con el diff (466 + 5 casos nuevos = 471) y las horas con los commits (08:14:21 y 08:17:52). No hay bloques anidados ni un «inicio» sin «fin».
- **Escáneres:** los 47 BAJO caen en archivos ajenos al diff y su número coincide con la línea base registrada.

**Seguridad.** No hay superficie nueva: ni entradas de cliente, ni rutas, ni reglas, ni secretos. Los borrados nuevos usan una ruta derivada del `feriaId` del propio disparador y van dentro de la transacción que re-lee la feria, así que una feria recreada no pierde su control. `internos` sigue cerrado por el `match /{document=**}` final.

**Alcance.** Son exactamente los seis archivos del plan, en dos commits con los mensajes pedidos y sin atribución a IA.

**Observaciones que no bloquean**
- El subagente que barrió el último tramo avisa de que `verificacion.txt:31546` trae un código de enrolamiento MFA impreso por el emulador (proyecto `demo-`, no es un secreto real). Yo no abrí esa línea; conviene no versionar ni compartir ese log.
- La suite corrió con reloj real por falta de libfaketime, fuera de la ventana 03:00–04:00 UTC, así que no afecta el resultado.

VEREDICTO: APROBADO
