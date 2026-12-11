---
paths:
  - 'app/Http/Controllers/ConsultaDeFolioController.php'
  - 'app/Http/Controllers/DenunciaCiudadanaController.php'
  - 'app/Http/Controllers/ExportarHistoricoController.php'
  - 'app/Http/Controllers/UbicacionPublicaController.php'
  - 'app/Privacidad/**'
  - 'config/privacidad.php'
---

# Canal ciudadano: identificar sin exponer

## La consulta de folio pide el RUT COMPLETO

El folio es correlativo: con los últimos cuatro dígitos son 10.000 combinaciones, suficiente
para confirmar que «el RUT terminado en X denunció algo» — y eso es riesgo de represalia
sobre el denunciante. Devuelve **solo el estado**.

## Todos los fallos responden EXACTAMENTE igual

Folio inexistente, RUT que no calza, ambos: el mismo cuerpo, carácter por carácter. Un
mensaje distinto por caso es un oráculo de enumeración. Hay una prueba que los compara.

**Gotcha al escribir esa prueba:** comparar `getContent()` en crudo pasa al correr el
archivo solo y **falla en la suite completa**, porque una vez que Livewire arrancó en el
proceso inyecta su hoja y su guion en toda respuesta HTML, con `nonce` y `data-csrf` nuevos
cada vez. Hay que normalizar (quitar `<script>`, `<style>`, `nonce=`, `data-csrf=`) y
comparar lo que ve el visitante. Un fallo que solo aparece con la suite completa parece
intermitencia y no lo es.

## La exportación no lleva denunciante ni descripción

Columnas declaradas **una a una**, nunca `SELECT *` (un campo nuevo en la tabla se colaría
solo), sin escribir a disco, y las celdas de fórmula neutralizadas. Cuidado al neutralizar:
en Graneros lat/lng son negativas y empiezan con `-`; **excluye los valores numéricos** o el
CSV sale con las coordenadas arruinadas.

## Toda página pública lleva throttle

Cada visita anónima abría una sesión sin límite (medido: 20 peticiones, 20 sesiones). El
limitador `lectura-publica` cubre las páginas públicas y hay un candado que **hace fallar la
suite si aparece una ruta pública nueva sin throttle**. No lo esquives añadiendo la ruta a
una excepción.

Y ese throttle depende de que `TrustProxies` no sea comodín: con `at: '*'` cualquiera manda
una `X-Forwarded-For` distinta por petición, se salta el límite y envenena el `ip_hash` con
el que se traza quién denunció — trazabilidad que exige la Ley 21.719.

## ARCOP y cese de tratamiento se propagan al maestro

`PropagaRectificacionAlMaestro` y `PropagaSupresionAlMaestro`: una supresión que solo borra
acá deja el dato vivo en el ecosistema y la respuesta al titular pasa a ser falsa.
