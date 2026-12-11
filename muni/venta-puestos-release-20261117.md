# venta-puestos — release 2026-11-17 (desplegado)

- PR #103 (`release/claude-panel-integracion-20261117`, commit cde14f7) → `main` 7a1c49ba; despliegue por
  `workflow_dispatch`, run 44200418348, terminado 21:41. Reemplazó a los PR #100, #101 y #102 (cerrados).
- Contenido: sin cobro por ayuda social (acción con código, casilla al vender, reportes con estado propio y monto
  eximido, filtro, «Sin cobro» a secas en el comprobante, coherencia en reglas y constancia inmutable `sin_cobro`);
  anular y corregir venta con el código de autorización dentro del diálogo («Usar este código», «Copiar código»,
  60 s, ya no se borra al cerrar el panel, diálogo en ventanas bajas, comprobante sin vendedor); formulario de
  inscripción (advertencia de correo mal escrito, pregunta al enviar, correo en la pantalla final, aviso de que una
  segunda inscripción no cambia datos, autocorrección de correo); «Corregir datos» y accesibilidad de «Corregir correo».
- Verificación previa: 5283 tests unitarios, funciones, copia compartida y build en local; 241 tests de reglas del sin
  cobro con emulador; CI del PR completo (reglas en 5 tandas); prueba en navegador contra emulador sobre cde14f7:
  «listo» (anular en una pestaña, varios puestos, corrección, operador sin facultad, sin cobro).
- Verificación en producción: los dos dominios sirven el JS nuevo (textos «Usar este código», «Sin cobro (ayuda
  social)», «Me equivoqué en el correo», acción `modificar:quitarSinCobro`); el job publicó hosting, reglas
  («released rules»), índices y funciones (actualizadas). API desplegada antes (ferias-api-graneros #85).
- No verificado en producción: una anulación real con el código en el diálogo (lo prueba César), la constancia del
  hash de reglas en el resumen del job (solo visible en la web del run), Firefox/Safari y lector de pantalla.
- Pendiente: PR #104 (segunda parte de anular/corregir, sin el cambio de datos obligatorios, revertido por regla de
  negocio); fuerza bruta de códigos por `get` (preexistente); filtro y defectos menores anotados en la sesión.

## Segundo despliegue (23:40) — PR #104, main 1590974e, run 44217702780
- Segunda parte de anular y corregir venta: el comprobante opera sobre el puesto clicado; aviso al anular una venta
  pagada; el rechazo dice la causa; el panel «Código de Seguridad» no muestra código sin puesto elegido; el código de
  la corrección se pide al guardar. Se revirtió «no obliga a completar lo que la venta no tenía» por regla de negocio
  de César (una venta siempre lleva RUT y datos básicos).
- Verificación: CI del PR completo, prueba en navegador contra emulador sobre 40f98e4 («listo»), y los textos nuevos
  servidos en los dos dominios tras el despliegue. No se hizo una operación real en producción.

## Tercer despliegue del panel — 18-nov-2026, 06:49

PR #105 (rama `release/claude-panel-integracion-3-20261118`, cabeza c9e9090) fusionado a `main` en 76c059bc; run de despliegue 44271347037 en verde (tests unitarios, de funciones y de reglas; build; hosting, reglas, índices y funciones).

- Correo del comprobante de una venta con ayuda social: sale al cerrar la cola del sin cobro; aplicar o quitar el sin cobro después reenvía el comprobante corregido.
- Comprobante (pantalla y PDF) y fiscalización: «Sin cobro (ayuda social)»; en venta sin cobro por completo «Total:» en vez de «Total a Pagar».
- Formulario de venta: $0 inmediato al marcar «Ayuda social».
- `/historial`: una sola lista con colores por tipo.
- Documentación de limitaciones corregida.

Evidencia: revisiones aprobadas de los cuatro planes; prueba en navegador contra emuladores sin defectos (informe y capturas en el scratchpad de la sesión, `t3-prueba/`); textos nuevos presentes en el JS servido por `ferias.municipalidadgraneros.cl` y `ferias-graneros.web.app`.

Sin probar: contenido real del correo y fiscalización contra la API real (simulada en la prueba); guardado exitoso de una corrección; el PR se fusionó con los tests de funciones y reglas del CI del PR aún en curso (el run de despliegue los corrió todos en verde).

Observaciones menores pendientes: dos notas casi iguales en el formulario con la casilla marcada; con la bandera activa `/historial` no tiene el buscador de texto ni los filtros por grupo de la lista antigua.

## Cuarto despliegue del panel — 18-nov-2026, 16:28

PR #106 (8d8a5587), #107 (5bf8e837) y #108 (`main` 36c2d78d). Run de despliegue 44371025489 en verde (aislamiento, unitarios, funciones, cinco grupos de reglas, build, hosting + reglas + índices + funciones).

- Formulario de venta: una sola nota «Ayuda social»; aviso «Falta el RUT…».
- Corrección de venta: aviso «Corrección guardada en el puesto N.» anunciado como estado.
- `/historial`: buscador de texto y botones de grupo; subtítulo y KPI «Acciones contadas».
- Catálogo de estilos por tipo de evento movido a `app/src/lib/estiloTipoEvento.js`.

Dos intentos previos fallaron por tests, no por el producto: (1) run 44356229630, test con fecha fija que venció el 18-nov 08:06 (preexistente; #107 congela el reloj); (2) run 44361156470, test de reglas que leía el catálogo en el archivo antiguo (regresión de f3215e5; #106 se fusionó sin esperar los tests de reglas del CI; #108 lo corrige, verificado rojo→verde con emulador).

Evidencia: los cuatro textos nuevos están en el JS servido por `ferias.municipalidadgraneros.cl` y `ferias-graneros.web.app` (43 archivos rastreados en cada dominio) y el texto retirado «La venta se registra con su tarifa y queda» ya no aparece.

Sin probar: los cambios de esta ronda en navegador real (solo tests y revisión). Pendiente: `reporteVentas.js:34` solo reconoce la máscara antigua de RUT; sincronizar `main` → `develop`.

## API — 18-nov-2026, 14:31 (ferias-api-graneros PR #87, `main` 013deef6)

- Vinculación automática de cuentas del panel al ingresar con segundo factor (`FERIAS_VINCULAR_IDENTIDAD_AUTOMATICA`, encendida); una fila revocada o inactiva nunca se reactiva.
- El correo del alta se valida antes de aceptarse.

Evidencia: salud «ok», `/up` 200; caso real el 18-nov 16:14: una cuenta creada el 16-nov quedó vinculada sola al ingresar (8 vínculos activos de 17 cuentas; antes 7). Auditoría de seguridad independiente: apto, con hallazgos bajos B-1 a B-5 sin corregir (B-1: borrar la fila ya no revoca, usar `--revoke`).

Pendiente: latido de salud tras desplegar (cosmético, plan `salud-latido-tras-despliegue` sin construir); 10 inscripciones del 12/13-nov en estado rechazado, 9 sin correo de confirmación (revisión humana); planes `codigo-fuerza-bruta` y plantillas por feria sin desplegar a propósito.

## Ronda de pendientes por el flujo rama → develop → release → main — 18/19-nov-2026

Causa de la divergencia: del 14 al 18-nov los arreglos y releases se fusionaron directo a `main` desde ramas `hotfix/` y `release/` sacadas de `main`, sin volver a `develop` (120 commits de atraso en el panel, 364 en la API). Corregido con PR `main` → `develop` (panel #109 y #113, API #88 y #91). Al cierre: `main` no tiene nada que `develop` no tenga, en ambos repos.

Panel (`main` 87c3fbee, run de despliegue 44443128115 en verde, 00:18):
- PR #111 → `develop`, release #112 → `main`: `esRutParcial` reconoce la máscara vigente; la columna «RUT (parcial)» ya no sale vacía en ventas anuladas. Vive en las funciones `reporteVentas` y `reporteExportar`, ambas con «Successful update operation».
- El release llevó también el script `limpiarClavesFerias` (PR #34, en `develop` desde el 8-nov); herramienta de línea de comandos.
- PR #110 (límite de intentos sobre códigos) en borrador, NO fusionar: la auditoría halló que apagado igual agrega una escritura y hasta 4 s de espera por validación, que encendido se elude sondeando la creación de códigos, y que faltan mediciones y TTL. Requiere rediseño (emitir códigos desde una Cloud Function).

API (`main` f9f00e17, desplegada 23:54, sin migraciones):
- PR #89 → `develop`, release #90 → `main`: revocar y habilitar identidades escriben siempre en la base y no se pierden por carreras; habilitar una revocada borra sus tokens; traza de vinculación aislada; correo sin IP entre corchetes ni bytes rotos; latido del vigilante tras vaciar la caché.
- Evidencia: CI en verde en el PR y en `main`; contenedores con la imagen f9f00e17 sanos; `/up` 200 y salud «ok» al minuto de desplegar; la ayuda de `--revoke` en producción trae el texto nuevo.
- Auditoría independiente: apto; sus dos observaciones bajas se corrigieron en la misma entrega (7dc4654).

Sin hacer: prueba en navegador de los cambios del panel; exportar un reporte real con una venta anulada; máscara anterior de RUT que admite cifras de más (preexistente); validadores de correo del lado del envío; plantillas por feria; exigir segundo factor en el panel; 10 inscripciones rechazadas del 12/13-nov.
