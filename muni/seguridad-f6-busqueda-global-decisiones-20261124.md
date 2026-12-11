# F6 búsqueda global (seguridad-graneros): decisiones antes de especificar

El levantamiento se hizo el 24-11 sobre develop ef1f1e7f. Hay cuatro hechos que cambian el pedido original.

1. **El RUT del incidente no tiene índice ciego, y el código rechaza esa idea de forma explícita.** El comentario está en `DenunciaCiudadanaController.php:28-37`: un índice determinista convierte al RUT en un identificador estable. `incidentes.reportante_rut_norm` está cifrado con IV aleatorio, así que hoy no se puede buscar con SQL.
2. **`personas.nro_documento` y `nro_documento_norm` guardan el RUT en claro** (migración `2026_08_17_210000_crear_personas.php:60-63`). Es así a propósito, para el emparejamiento con el maestro. El ARCOP ya busca ahí con `LIKE 'prefijo%'` (`app/Privacidad/BuscadorDePersonas.php`).
3. **La patente no está en el incidente.** Solo aparece en `vehiculos.patente`, que es la flota municipal, y en `procedimiento_fotos.patente_confirmada`. En ese segundo caso la migración dice «no se busca por patente en la v1». No hay patente de infractor.
4. **La dirección está en claro y sin índice.** Un `LIKE '%…%'` recorre la tabla completa.

La pimienta del índice de correo que ya existe es `app.key` (`app/Support/Vecino/IndiceDeCorreo.php`). Con unos 30 millones de RUT posibles, si se filtra esa clave el HMAC del RUT se invierte en segundos, y rotar `APP_KEY` rompe los índices sin avisar.

## Recomendación (opción A)

- **RUT.** Se agrega `incidentes.reportante_rut_indice` como HMAC-SHA256 con una clave **dedicada** (`INDICE_RUT_CLAVE`, distinta de `APP_KEY`), más un comando de reindexado y su borrado en las dos anonimizaciones (`AnonimizarDenunciantes` y `Persona`).
  - La búsqueda exige un RUT completo con dígito verificador válido, sin prefijos.
  - Tiene un limitador propio de 10 por minuto por usuario y respuesta uniforme.
  - Queda registrada en `activity_log` (canal `busquedas`) con el tipo de término y la cantidad de resultados. Nunca se guarda el RUT ni su HMAC.
  - **Esto revierte la decisión del controlador**, así que lo tiene que aprobar César.
- **Personas.** F6 no busca en `personas`, que sigue siendo materia del ARCOP.
- **Folio.** Exacto o por prefijo. Hoy ya funciona en la búsqueda global de Filament (`$recordTitleAttribute = 'folio'`).
- **Dirección.** Usa `LIKE 'prefijo%'` sobre un `direccion_norm` en claro con índice, o un FULLTEXT. El paso natural es esperar a F9, el catálogo de calles, y buscar por la calle del catálogo.
- **Patente.** Por ahora se busca solo en `procedimiento_fotos.patente_confirmada` y lleva al incidente de ese procedimiento. Esto revierte la nota «v1 no busca por patente», así que también requiere a César.
- **Consola.** Tendrá un endpoint de búsqueda en el servidor con alcance, `permite()` y throttle, y un atajo Ctrl+K. Hoy `atajos.ts:145` ignora Ctrl, así que hay que agregar una rama nueva para esa tecla.

## Preguntas para César

1. ¿Agregamos el índice ciego HMAC del RUT, revirtiendo la decisión de `DenunciaCiudadanaController`, con una clave dedicada?
2. ¿La patente se busca en las fotos de procedimientos (`patente_confirmada`)?
3. ¿La dirección espera a F9 o se hace ahora con prefijo?

## Decisiones de César (24-11, en el chat del arquitecto)

1. RUT: **sí**, índice ciego HMAC con clave dedicada `INDICE_RUT_CLAVE`, RUT completo con DV, throttle propio y activity_log sin el RUT.
2. Patente: **sí**, por `procedimiento_fotos.patente_confirmada`.
3. Dirección: **esperar a F9**.

dev-b4 lo dejó en espera por prioridad (ferias, release de seguridad): todavía no se especifica.
