# seguridad-graneros: el ingreso con huella respeta la geocerca (PR propio, tras la integración 10)

Estado: especificado, sin construir. Toca autenticación y APK. Rama nueva desde el develop que contenga la integración 10.

## Problema
`HuellaIngresoController::ingresar()` y `resolver()` emiten el token sin llamar a `IngresoEnLaZona::revisar()`. El ingreso con contraseña sí lo hace (`TokenTerrenoController`, bloque `ConfiguracionDeGeocerca::encendida()`). Mientras tanto, una guarda de encendido impide tener los dos interruptores a la vez.

## Servidor
1. `ingresar()`: con la geocerca encendida valida `acepta_geocerca`, `latitud`, `longitud` y `precision_m` con las mismas reglas que el ingreso con contraseña (extraer las reglas y la decisión a un solo lugar, sin copiarlas).
2. Sin `acepta_geocerca`: 426 de actualizar, antes de consumir el reto.
3. Sin ubicación: 422 `sin_ubicacion`, antes de consumir el reto. Imprecisa: no rechaza, igual que hoy.
4. Fuera de comuna: se decide ANTES de la transacción y se aplica sólo DESPUÉS de una firma válida, para no decirle a quien no tiene la llave si la credencial existe. Responde 422 `fuera_de_comuna`, registra `login_fuera_de_comuna` con la distancia y sin coordenadas, no emite token y no borra la credencial. El reto queda consumido.
5. Orden: el candado de la credencial sigue siendo la primera consulta de la transacción; la lectura del interruptor va antes.
6. La ubicación es declarada por el cliente, igual que con contraseña: no es una prueba de presencia. No entra en la firma en este PR; si se quiere atarla al reto, es otra decisión.

## App (APK nueva)
- El ingreso con huella pide la ubicación (`ubicacion-de-ingreso.ts`) y manda `acepta_geocerca` y la posición, como `api.js` en el ingreso con contraseña. Permiso negado: mensaje «Activa la ubicación para iniciar sesión» y la contraseña sigue a la vista.
- `CapacidadDeLaApp`: caso nuevo para «huella con geocerca», con la versión de la release que lo traiga (posterior a 1.3.10 si ésa ya se publicó). El 426 nombra esa versión.

## Retiro de la guarda
`NoConviveCon` se quita en el mismo PR y se reemplaza, en los dos brazos, por la versión publicada que trae el caso nuevo.

## Tests de aceptación
- Dentro de la zona: 200 y token. Fuera con firma buena: 422, sin token, bitácora con distancia y sin coordenadas, credencial intacta.
- Fuera con firma mala o credencial inexistente: respuesta idéntica a la de hoy (`noValida`), sin revelar la zona.
- Sin `acepta_geocerca`: 426 y el reto sigue sirviendo. Sin ubicación: 422 y el reto sigue sirviendo.
- Geocerca apagada: el cuerpo actual sigue entrando sin ubicación.
- Concurrencia: revocar la credencial durante un ingreso sigue llevándose el token emitido.
- Escenario de terreno con la app real: entrar con huella dentro y fuera.

## Cierre
Zona sensible: revisión Antigravity y confirmación de otro arquitecto, `/security-review`, APK verificada en teléfono real.
