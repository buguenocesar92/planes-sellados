# Crítica del plan `n8n-homebox-r5`

Lo revisé contra el código real. `compose.yaml:32` coincide con lo que dice el plan: `homebox:0.26.2-rootless@sha256:a41a…`. Los literales encajan con el test: el JSON da 10 nodos encadenados, el `Config` lleva solo literales, la URL queda anclada en `Config` y hay 16 tests. Quedan tres objeciones. Solo la primera cambia el comportamiento del workflow; las otras dos corrigen una nota falsa y un test que puede dar falso verde.

1. **El filtro de fecha puede correrse un día según la zona horaria de la instancia (correctitud).**
   - El problema está en la línea 827 del JSON y en la 573 del test. `$today` usa la zona del workflow (`settings.timezone: America/Santiago`), pero `DateTime.fromISO($json.warrantyExpires)` toma la zona por defecto de Luxon, que es la de la instancia (`GENERIC_TIMEZONE`) y no la del workflow.
   - Ejemplo: con la instancia en UTC, `fromISO('2026-12-10')` da 00:00Z y `$today` da 03:00Z. Una garantía que vence **hoy** no entra en el aviso, aunque el plan dice avisar de las que vencen «≥ hoy».
   - Hay que comparar fechas como texto `YYYY-MM-DD` en lugar de instantes. Cambiar el `leftValue`, igual en los dos lugares, por:
     `={{ $json.lifetimeWarranty !== true && /^\\d{4}-\\d{2}-\\d{2}$/.test($json.warrantyExpires ?? '') && $json.warrantyExpires >= $today.toISODate() && $json.warrantyExpires <= $today.plus({ days: $('Config').first().json.dias_aviso }).toISODate() }}`
   - Agregar al README que la ventana se calcula en días calendario de `America/Santiago`, sin importar `GENERIC_TIMEZONE`.

2. **Una nota de seguridad es falsa: `encodeURIComponent` no frena el `..` (líneas 1037-1038).**
   - El plan dice que con `encodeURIComponent` «un id con `../` o `?` no cambie la ruta». Pero `encodeURIComponent('..')` devuelve `..` sin codificar, y `/api/v1/entities/..` se normaliza a `/api/v1/`.
   - El riesgo real es bajo: el host está fijo en `Config`, el método es GET y la API es del propio cliente. Aun así, la nota no es cierta.
   - Corrección mínima, sin tocar la cadena de nodos: reescribir la nota como «evita que `/` o `?` del id cambien la ruta; un id `.`/`..` no se neutraliza (Homebox usa UUID; la API es de confianza)».
   - Alternativa: agregar en la línea 827 la condición `/^[0-9a-f-]{36}$/i.test($json.id)`, que es el formato UUID que usa Homebox. Como el `Filter` va **después** de `Detalle entidad`, ese chequeo no protege la ruta. Si se quiere protección real, hay que poner la validación antes del detalle, lo que cambia la cadena y el test. Recomiendo la corrección de la nota.

3. **El test de la tabla de endpoints da verde aunque falte la fila del listado (líneas 483-484).**
   - `filas.find((l) => l.includes(ruta) …)` busca la ruta como subcadena. Con `ruta = '/api/v1/entities'`, la fila de `/api/v1/entities/{id}` también calza, así que borrar la fila del listado no hace fallar el test.
   - Corrección: `const fila = filas.find((l) => l.split('|')[1]?.trim() === ruta && /https:\/\/(?!docs\.n8n\.io)/.test(l));`.
   - Las dos filas literales de la línea 1053-1054 ya cumplen esa forma, porque la ruta va sola en la primera celda.

CRITICA: OBJECIONES
