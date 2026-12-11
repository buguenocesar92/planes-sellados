# Deuda de kits: token de servicio con alcance mínimo (6-dic)

Decisión de dev-8e (6-dic): estos kits quedan **fuera de la tanda de workflows n8n**. No se escribe ningún workflow
que use la cookie de sesión del admin. Primero cada kit necesita un **token de servicio** con estas condiciones:

- solo lectura, salvo lo que el workflow necesite escribir;
- revocable;
- guardado en `.env` y en los secretos de la isla, nunca en el repo.

| Kit | Hoy | Deuda |
|---|---|---|
| arriendos-odoo | Solo hay sesión web (cookie) | Usuario técnico de Odoo con API key y grupo de solo lectura de los modelos que se avisan |
| cotizaciones-odoo | Solo hay sesión web (cookie) | Igual que arriendos: API key de un usuario técnico con permisos mínimos |
| reservas | Solo hay cookie del admin | Token de servicio en la app con alcance de lectura de reservas |
| soporte | Solo hay cookie del admin | Token de servicio de lectura de tickets |
| taller | Solo hay cookie del admin (y tiene cobros) | Token de servicio de lectura; los cobros van en la tanda sensible |
| distribuidora-y-mantenciones | Solo hay cookie del admin | Token de servicio de lectura de pedidos y mantenciones |

Cuando un kit tenga su token, entra en una tanda n8n nueva con la plantilla sellada (`_carriles/n8n/generar.py`).
