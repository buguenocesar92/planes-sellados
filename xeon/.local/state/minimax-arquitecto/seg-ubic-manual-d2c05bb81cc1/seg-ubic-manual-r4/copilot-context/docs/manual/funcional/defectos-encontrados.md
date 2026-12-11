# Defectos encontrados al grabar el tutorial y escribir los manuales (2026-09-29)

Levantados con datos ficticios en local, contra develop. No se corrigieron en el trabajo del tutorial: son de producto y quedan para decidir. Evidencia (capturas) en los reportes de la sesión; los manuales por rol ya advierten los que afectan al usuario.

## Grupo público-vecino
1. Sala no se actualiza sola cuando el afectado comparte ubicación (GestorEnlacesUbicacion::registrar sin evento).
2. /ubicacion/{token} sin estilos (falta .sp-scope en ubicacion/solicitar.blade.php; tokens --sp-* en publico.css:43).
3. Mapa de /denuncia en blanco sin aviso si falla estilo de teselas (error por evento MapLibre, no try/catch MapaConPin.tsx:~98).
4. Tarjeta sin coordenadas oculta la dirección escrita (TarjetaDeIncidente.tsx:115).
5. Portada dice teléfono opcional; formulario lo exige.
6. Denuncia ciudadana ofrece tipo «Detección de cámara».
7. Textos: «botón de abajo» (está arriba); FAQ sin 1402 y nombre de botón distinto; «Respuestas De Vecinos»; voseo «copialo/Mandáselo».
## Mapa funcional (lectura de código)
- Sala muestra «Resolver…» en asignado/aceptado pero el servidor solo acepta desde en_sitio; resolver desde la sala no pide desenlace.
- Manuales atrasados (plantillas de cierre, avisos de territorio, borrar respuesta al cierre).
- Tipos de incidente: manual dice jefatura configura SLA; RolesSeeder solo supervisor/admin.
- «Anulado» de procedimiento sin acción; verificación de inventario sin pantalla; consola-operador flag sin uso; apoyo solo en panel.
## Entorno
- Horizon memory_limit 64 → corregido a4fcd8d (falta documentar HORIZON_MEMORY_LIMIT en .env.example).
## Grupo APK (terreno)
1. APK no puede retomar un procedimiento en curso (GET /api/patrullero/turno no lo trae; sin ruta GET, routes/api.php 84-97).
2. Aviso «Grabando · esta intervención queda registrada» se rompe a 412 px y «Detener» lo tapa.
3. Tras detener: «1 tramos guardados; se enviarán solos…» aunque ya subió; plural roto (turno.ts:413).
4. Cierre/apertura de turno y disponibilidad no llegan en vivo a la sala (sin evento en app/Events).
5. POST /api/terreno/token con throttle:credenciales 50/día por cuenta: grabaciones/sondas pueden bloquear.
6. Panel: «Observacion» sin tilde en ficha de procedimiento.
Clips reales (scrcpy) pendientes: notificación bloqueado, navegación externa, «Turno activo»/permiso siempre, vibración pánico, grabación cifrada real + bip, dictado real, patente sugerida (vision), cámaras reales.
## Grupo sala
1. CONFIRMADO: «Resolver…» en incidente Aceptado → servidor rechaza «Un incidente en estado "Aceptado" no puede pasar a "Resuelto".» (evidencia scratchpad/evidencia/resolver-desde-aceptado-rechazado.png).
2. Cola obsoleta en la tarjeta tras asignación automática por cola (store.ts reductor incidente/asignado no limpia en_cola_de) — evidencia cola-obsoleta-tras-asignacion-automatica.png.
Pendiente seeder: borrar la nota de novedades que publica c17b.
## Grupo panel
- «Generar contraseña segura» nunca aparece (choque revealable()/suffixAction).
- Jefatura sin Editar/Crear en Móviles (contradice JEF-03): no carga vencimientos/kilometraje.
- Combustible: formulario generado sin ajustar (selects con id, «Cargado por» numérico, etiquetas en inglés).
- Inventario: enum sin etiquetas («Danado», «DeBaja»); Tipos de procedimiento «Codigo», «Created at».
- Títulos Filament en Title Case («Tipos De Incidente», etc.).
- Escritorio: «Sin datos suficientes» se parte en dos líneas.
- /consola/eventos: fechas ISO crudas, sujeto «User #10», sin motivo de revocación.
- Auditoría ordena por id aunque el encabezado es Fecha.
- Validación nativa en inglés («Please fill out this field.») en Ver original y Descartar.
- Local: faltan PRIVACIDAD_SISTEMA y PRIVACIDAD_DISCO_EVIDENCIA en .env → ARCOP vacío y create 500 (DiscoEvidenciaNoConfigurado).
## demo-engine
- acercarA no centra en Filament y deja media pantalla en blanco en la sala (grupos usaron enfocar/soltar propios).
- «Salir del dispositivo» no pide confirmación y borra lo pendiente de señal (PantallaDeTurno.tsx).

## Estado

Los identificadores numeran la lista de arriba por grupo, en orden: `PV` público-vecino, `MF` mapa funcional,
`ENT` entorno, `APK` terreno, `SALA` sala, `PAN` panel, `DE` demo-engine, `DN` decisiones que se agregaron al
cerrar. Estados posibles: **resuelto en develop (commit)** · **bloqueado: archivo de la sesión de auditoría** ·
**pendiente: decisión de negocio** · **pendiente** (sin commit todavía al momento de llenar la tabla). La tabla
se llenó con `git log` de develop al terminar el grupo «varios»; los demás grupos commitean en paralelo, así que
la sesión que integra la refresca al final.

Refrescada el 2026-09-29 por la sesión en la nube, sobre la rama local `fix/defectos-tutorial` (desde develop 1999f6d, sin push). Los hashes sin «en develop» son de esa rama.

| Id | Defecto | Estado |
|----|---------|--------|
| PV-1 | Sala no se actualiza cuando el afectado comparte ubicación | resuelto (1df8b8a): evento `UbicacionDelAfectadoRecibida` por `central`, la sala mueve el pin en vivo |
| PV-2 | `/ubicacion/{token}` sin estilos | resuelto en develop (a7ba1d5); el `.sp-scope` sí existe en `UbicacionMapa.tsx`. Diseño de la tarjeta Blade: 5f7df0f |
| PV-3 | Mapa de `/denuncia` en blanco sin aviso si fallan las teselas | resuelto en develop (6793b65) |
| PV-4 | Tarjeta sin coordenadas oculta la dirección escrita | resuelto en develop (b41fa94) |
| PV-5 | Portada dice teléfono opcional; el formulario lo exige | resuelto (59f0917): la portada dice que se piden RUT y teléfono |
| PV-6 | Denuncia ciudadana ofrece «Detección de cámara» | resuelto en develop (7d4c5b4) |
| PV-7 | Textos (botón de abajo, FAQ sin 1402, Title Case, voseo) | resuelto: botón de abajo (aa2b5bb), FAQ con 1402 y «Denunciar» (1b99054), voseo (803616d), Title Case (bb86a6e, 25c51e9) |
| MF-1 | Sala ofrece «Resolver…» antes de `en_sitio`; no pide desenlace | resuelto: «Resolver…» sólo en En sitio (ce27ae7, ya en develop) y desenlace desde la sala (dbbd4fe) |
| MF-2 | Manuales atrasados | resuelto en develop (3523493): los manuales viejos avisan en su primera línea que los reemplazan los de `docs/manual/roles/`; no se borraron (decisión de César) |
| MF-3 | Manual dice que jefatura configura el SLA de los tipos | resuelto en develop (3523493): el manual viejo que lo decía quedó marcado como reemplazado; `roles/jefatura.md` y `roles/supervisor.md` ya dicen supervisor y administrador |
| MF-4a | Procedimiento «Anulado» sin acción | pendiente: decisión de negocio — la acción viviría en `app/Filament/Resources/Procedimientos/**`, archivo de la sesión de auditoría; antes hay que decidir quién anula, con qué motivo y si es reversible |
| MF-4b | Verificación de inventario sin pantalla | pendiente: decisión de negocio — no es un defecto sino una feature nueva (qué se verifica, cada cuánto, quién firma) |
| MF-4c | Interruptor `consola-operador` sin uso | resuelto en develop (25c3f79): retirado de `config/features.php`; un candado en `InterruptoresDeFeaturesTest` exige que toda feature declarada la lea algún código. Si en producción alguien la tocó, queda una fila huérfana en la tabla `features` que no hace nada |
| MF-4d | Sumar/liberar apoyo solo en el panel | pendiente: decisión de negocio — llevarlo a la sala o a la app es una feature, no un arreglo |
| ENT-1 | `HORIZON_MEMORY_LIMIT` sin documentar en `.env.example` | pendiente: el permiso del agente impide leer y editar `.env.example`; línea a agregar en la sección Horizon, comentada (vacía, `(int)` daría 0): `# HORIZON_MEMORY_LIMIT=128`, con la razón: techo del supervisor maestro; con 64 Horizon se reiniciaba en bucle (código 12) |
| APK-1 | La APK no retoma un procedimiento en curso | resuelto (f480f56): `GET /api/patrullero/procedimientos/en-curso` y la app lo retoma al arrancar |
| APK-2 | Aviso de grabación se rompe a 412 px; «Detener» lo tapa | resuelto en develop (ded229a) |
| APK-3 | Aviso tras detener y plural roto | resuelto en develop (539c999) |
| APK-4 | Cierre/apertura de turno y disponibilidad no llegan en vivo a la sala | resuelto (01c72b0): evento `TurnoActualizado` desde `TurnoObserver` y `disponibilidad()` |
| APK-5 | `throttle:credenciales` 50/día aplicado al token de la APK | pendiente: decisión de negocio — es un compromiso de seguridad: subir el límite abre fuerza bruta sobre credenciales; separar un limitador propio para el token exige decidir su cuota |
| APK-6 | «Observacion» sin tilde en la ficha de procedimiento | resuelto (251cd93): no estaba bloqueado, la rama de auditoría no toca `ProcedimientoInfolist.php` |
| SALA-1 | «Resolver…» desde Aceptado lo rechaza el servidor | resuelto: ce27ae7 (ya en develop) y desenlace en dbbd4fe |
| SALA-2 | Cola obsoleta en la tarjeta tras asignación automática | resuelto en develop (2e17201) |
| SALA-3 | Seeder: borrar la nota de novedades que publica c17b | resuelto en develop (b675b97) |
| PAN-1 | «Generar contraseña segura» no aparece | resuelto en develop (879d752): el botón sí se dibujaba; faltaba su nombre accesible en español |
| PAN-2 | Jefatura sin Editar/Crear en Móviles | resuelto en develop (0975028): jefatura edita móviles; crear y borrar no, por decisión |
| PAN-3 | Formulario de combustible sin ajustar | resuelto (e5d663b) |
| PAN-4 | Inventario y tipos de procedimiento sin etiquetas | resuelto (655b7ce) |
| PAN-5 | Títulos Filament en Title Case | resuelto (bb86a6e; modales de Filament en 25c51e9) |
| PAN-6 | «Sin datos suficientes» partido en dos líneas | resuelto (d0b6610) |
| PAN-7 | `/consola/eventos`: fechas ISO, «User #10», sin motivo | resuelto en develop: sujeto y motivo 35a63da, fechas 881ec3d |
| PAN-8 | Auditoría ordena por id bajo el encabezado Fecha | resuelto (c50027c) |
| PAN-9 | Validación nativa en inglés en Ver original y Descartar | resuelto: Descartar y Cancelar (852d022), Ver original (9d8592f) |
| PAN-10 | Faltan `PRIVACIDAD_SISTEMA` y `PRIVACIDAD_DISCO_EVIDENCIA` en el `.env` local | pendiente: decisión de negocio — es configuración del `.env` local de César, que ningún agente lee ni edita; el código ya falla explícito (`DiscoEvidenciaNoConfigurado`) |
| DE-1 | `acercarA` no centra en Filament | pendiente: vive en el repo demo-engine, fuera de este |
| DE-2 | «Salir del dispositivo» sin confirmación borra lo pendiente | resuelto (39dd5d4; también sin turno en 8b645ce) |
| APK-7 | Volver a «disponible» desde la APK no despachaba lo que el turno tenía en cola (encontrado al hacer APK-4) | resuelto (5668abb) |
| DN-1 | Widget ARCOP visible solo para el administrador | pendiente: decisión de negocio — mostrarlo a otros roles es una decisión de política de acceso a datos personales (Ley 21.719), no un defecto |
| DN-2 | Teselas locales | pendiente: decisión de negocio — es infraestructura (`docker/teselas/preparar-teselas.sh`): descargar y servir las teselas en el VPS municipal, con su costo de disco |
