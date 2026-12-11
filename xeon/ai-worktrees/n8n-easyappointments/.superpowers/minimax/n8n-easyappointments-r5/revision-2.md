No reviso commits nuevos tras la revisión 1. Sus cuatro faltas (verificación en verde de las tareas 1 y 4, `red-team-fuzzer` y `universal-pattern-detector`) ya figuran en `verificacion.txt`, en las líneas 849, 1017, 1185 y 1193, con salida 0. El test coincide con el literal del plan, `kit.json` también, y el diff concuerda con lo que dicen las verificaciones. El `name:` que se quitó del checkout en `.github/workflows/ci.yml:16` lo exige el propio test, que pide la misma sangría de `- uses:`. Lo acepto.

Quedan pendientes estos puntos:

1. **`n8n/workflows/recordatorio-24h.json:63-93` no cumple el hallazgo (3) del plan.** El plan pide consultar con el filtro `date` de la API para el día de mañana. El workflow, en cambio, recorre todas las citas sin filtro ni orden y con un tope de 20 × 100. Si la instancia tiene más de 2.000 citas en su historial, las de mañana pueden quedar fuera de las páginas leídas. En ese caso n8n se detiene al llegar a `maxRequests` sin dar error, y los recordatorios se pierden sin que nadie se entere.
   - **Corrección:** en `queryParameters` de `Leer citas`, agregar `{"name": "date", "value": "={{ $now.plus({ days: $('Config').first().json.dias_antes }).toFormat('yyyy-MM-dd') }}"}`.
   - Mantener el `Filter` `Solo citas de mañana` como defensa y conservar la paginación con tope.
   - En `n8n/README.md:25`, agregar `date` a la fila de `appointments`.
   - En `n8n/README.md:29-32`, reemplazar el argumento «trabajan por día y no por hora», que justifica justamente lo contrario en un resumen diario. Hay que explicar que el recordatorio usa `date`, citando el controlador de la versión fijada, **1.6.0** (por ejemplo `https://github.com/alextselegidis/easyappointments/blob/1.6.0/application/controllers/api/v1/Appointments_api_v1.php`), y no solo el de 1.6.1.
   - Si en 1.6.0 no existe `date`, el README debe decirlo con esa URL. En ese caso, agregar `sort=-start` o el orden que la doc confirme, para que el tope no deje fuera las citas de mañana.

2. **`n8n/workflows/recordatorio-24h.json:118-138` y `:153` pueden exponer correos de otros clientes.** El `Filter` no exige que `customerId` exista. Si una cita llega con `customerId` nulo o vacío, la URL queda `.../api/v1/customers/` y devuelve la **lista** de clientes con `id,email`. El recordatorio de una cita ajena se enviaría entonces a todos ellos, lo que es una filtración de datos personales (Ley 21.719).
   - **Corrección:** agregar una tercera condición al `Filter` `Solo citas de mañana`, con `leftValue` `={{ $json.customerId }}` y operador `{"type": "number", "operation": "gt"}` contra `rightValue` `0`. Con eso la consulta de `Leer correo del cliente` siempre apunta a un solo cliente.

3. **`n8n/README.md:37-38` contradice a `reserva-nueva.json:93-94`.** El README dice en general que «la paginación termina cuando la respuesta viene vacía (`responseIsEmpty`)». Pero `reserva-nueva` termina con `paginationCompleteWhen: other` cuando `$response.body.length < 100`.
   - **Corrección:** indicar la condición de parada de cada workflow por separado: `reserva-nueva` para en la primera página con menos de 100 citas y `recordatorio-24h` para cuando la respuesta viene vacía. Cada una con su tope de páginas.

VEREDICTO: CAMBIOS
