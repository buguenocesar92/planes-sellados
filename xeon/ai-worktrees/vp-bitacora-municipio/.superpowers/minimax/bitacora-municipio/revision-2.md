Ya revisé el diff completo, los tres commits y `verificacion.txt` contra el plan sellado. Mi conclusión: no hay cambios que pedir.

**Tarea 1 (reglas).** En `app/firestore.rules:1989` la lectura de `historial` queda como `allow read: if esRol(['devs'])`, con el comentario de tres líneas que pide el plan. La regla de escritura no cambia y siguen prohibidos editar y borrar. El test nuevo `historialMunicipio.rules.test.js` es idéntico al del plan. Los ajustes en `firestore.rules.test.js` y `sesionRevocada.rules.test.js` son los indicados, incluida la revocación de `dev` para que el test siga probando la revocación y no solo el rol. La prueba falla antes del arreglo por la razón correcta (2 fallos, 2 pasan, igual a lo que midió el arquitecto) y después pasan 73 de 73.

**Tarea 2 (`src/lib/resumenBitacora.js`).**
- Es un módulo puro, sin importar Firebase, y no entra en la lista `ENTRADAS` del script que copia código compartido a las funciones.
- Pide páginas de `{ tamano, cursor }` en ese orden y recorta al límite.
- `completo` se calcula como dice el plan y los errores se propagan sin `try/catch`.
- El test coincide con el del plan: falla porque el módulo no existe y después pasan 7 de 7.

**Tarea 3 (`Historial.jsx`, `useFirestore.js` y tests).**
- **Lecturas retiradas:** ya no existen `useHistorial`, `obtenerHistorialCompleto` ni sus funciones auxiliares. Se fueron también el import `limit`, la lista antigua y el exportador CSV del navegador.
- **KPI:** salen de `cargarResumenBitacora(llamarFuncion)`, en un `useEffect` ubicado antes de los `return` tempranos. Se descarta la respuesta si el componente ya se desmontó.
- **Pantalla:** mientras cargan muestran `"…"` y `aria-busy`. Si la función falla, la sección no se pinta. La pantalla ya no espera ninguna lectura para salir de «Cargando historial...».
- **Lo que debía conservarse sigue:** `configTipo`, `tipoConfig`, `filtros`, `filtrarPorTipo` y `filtrarHistorial`. `registrarHistorial` no cambió.
- **Tests:** los siete tests existentes se modificaron como dice el plan. Hay un ajuste que el plan no detalla: el test «tipo fuera del catálogo» pasó a usar la tarjeta. Era necesario porque la lista que usaba ya no existe, y no quita cobertura.
- **Resultado:** el test nuevo es idéntico al del plan; fallan sus 5 casos antes del cambio y después pasan 145 de 145 en los 18 archivos.

**Verificación final** (según `verificacion.txt`, cotejado con el diff):

| Verificación | Resultado |
|---|---|
| `test:unit` | 6135 pasan, 6 omitidos |
| `copiarCompartido --verificar` | coincide |
| `npm run build` | sin errores |
| Reglas de historial (9 archivos) | 107 de 107 |
| `red-team-fuzzer` | 0 altos, 0 medios |
| `universal-pattern-detector` | 0 altos, 0 medios, 30 bajos de archivos grandes ya existentes |

Todos los bloques tienen su inicio y su fin, y los comandos son exactamente los del plan.

**Seguridad y alcance.**
- Los commits tocan solo los 16 archivos del plan. No se tocan las funciones ni `bitacoraConsultar`.
- No hay secretos en el código.
- El aislamiento por municipio queda del lado del servidor: el navegador ya no decide qué registros lee.
- Cierra el problema de fondo (IDOR): un admin o alcalde ya no puede leer con el SDK la bitácora de otro municipio.
- La revisión anterior no dejó pendientes, así que no hay nada repetido.

Hay un detalle que no pude comprobar: si `orderBy` u otro import de `firebase/firestore` quedó sin uso en `useFirestore.js`. No lo pude buscar porque la búsqueda en archivos está desactivada en esta sesión. Si quedara alguno sería un import muerto, sin efecto en el comportamiento, y el build pasa igual.

VEREDICTO: APROBADO
