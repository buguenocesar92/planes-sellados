# Backlog final: sistema de ferias de Graneros (8-nov-2026)

Objetivo de César: «que quede terminado todo el sistema completo mañana o el martes».
Repos: panel `muni-graneros/venta-puestos` (`origin/main` 91cef5b), API `muni-graneros/ferias-api-graneros`
(contenido de main = `origin/develop` e23f387; el `origin/main` local está desactualizado en f9240f0, anterior a la
entrega 5 `997bee9`), sitio `muni-graneros/paginaweb-graneros` (`origin/main` 255f000).
Fuentes: INFORME-CIERRE.md, RUNBOOK-DESPLIEGUE.md §7 y deudas, despliegue*/**, ops/**, auditoria-*.md,
manual/v3/pendientes.md, catalogo-funcional*.md, planes/** (secciones «Fuera de alcance»), release-notes/**.

Leyenda: Esfuerzo S (≤2 h), M (medio día), L (1–2 días). «Decisión» = requiere a César, con la pregunta exacta.

## Excluido (fase 2, en activación ahora)
`usuariosServidor` (cierra M-3 de funciones), modo estricto por municipio (backfill de tenant, listado de ferias por
municipio, preflight `--estricto`, 83 pruebas de reglas en rojo de la integración), MFA exigida en funciones/API
(`*_EXIGIR_MFA`, `FERIAS_LEGACY_FIREBASE_AUTH=false`).

## P0: bloquea operar la feria de diciembre o es riesgo de seguridad/datos

| ID | Ítem | Repo | Esf. | Depende de | Decisión de César |
|---|---|---|---|---|---|
| P0-1 | **Abrir/cerrar inscripciones borra la configuración del formulario de la feria.** `Inscritos.jsx:370` hace `setDoc` sin `merge` sobre `inscripciones_publicas/{id}` y borra las claves que escribe la API (`ConfiguracionFormulario::CLAVES`: comunas, cupo, preguntas, plazo). Las reglas (`firestore.rules:1524`, `hasOnly` sobre el documento resultante) además rechazan el `merge` de `GestionFerias.jsx:843` y el lote de desactivar (`:1051`): en una feria configurada, editarla no actualiza el formulario y desactivarla falla. **Plan escrito: `vp-espejo-config-preservada`.** | venta-puestos | M | — | No |
| P0-2 | **[HECHO 8-nov: PUBLIC_API_AUTH_MODO=sanctum desplegado b1ae367]** Formularios y Citas de pago no funcionan en producción: `PUBLIC_API_AUTH_MODO=firebase` → el cliente corta con `sanctum_requerido` (manual v3, C.1). Pasar a `sanctum` exige segundo factor a cada operador (el intercambio lo pide en el servidor). | venta-puestos (variable + deploy) | S | MFA enrolada (fase 2) | «¿Cambiamos `PUBLIC_API_AUTH_MODO` a `sanctum` en la misma ventana en que se exige MFA a los operadores, o antes, aceptando que quien no tenga MFA pierda Formularios y Citas hasta enrolarse?» |
| P0-3 | Prueba real del formulario público: App Check 200 en Chrome real y un envío con RUT ficticio (los vecinos lo usan desde el 9-nov). | ops (César) | S | — | No (es una acción de César, no una decisión) |
| P0-4 | Cantidades reales de sectores: «Molino zona no numerada» 12, «Estacionamientos» 8 y «Ambulantes» 15 son del ejemplo del repo, no de la Municipalidad (INFORME §2). Se corrigen con «Sectores y puestos» (`adminGuardarSectores`). | datos prod | S | — | «¿Cuántos puestos reales tienen “Molino zona no numerada”, “Estacionamientos” y “Ambulantes” en la feria del 8 de diciembre de 2026?» |
| P0-5 | Alerta de presupuesto GCP (Blaze activo sin alerta) y confirmar tarifa SMS (USD 0,03 no leída en tabla). | ops GCP | S | — | «¿Qué monto mensual en USD dispara la alerta de presupuesto de `ferias-graneros` y a qué correos llega?» |
| P0-6 | Runner de CI de venta-puestos lanzado con `nohup` desde una sesión: sus jobs (incluido Dependabot) heredan `ANTHROPIC_AUTH_TOKEN`, `TELEGRAM_BOT_TOKEN`, etc. Relanzar como servicio con entorno limpio (como `actions-runner-muni.service`) y rotar los tokens. | ops Xeon | S | — | «¿Autorizas rotar ahora los tokens expuestos al runner (corta las sesiones activas de Claude, Telegram y Gemini que los usan)?» |
| P0-7 | Firestore sin PITR ni protección contra borrado; `usuariosServidor` y la venta en servidor escriben con Admin SDK y se saltan las reglas (RUNBOOK §7). Si el checklist de fase 2 ya lo incluye, se descarta. | ops GCP | S | antes de cerrar fase 2 | «¿Activamos PITR (7 días, con costo adicional de almacenamiento) y la protección contra borrado en la base de `ferias-graneros`?» |
| P0-8 | Escritura sin explicar en la feria 2024 «Feria del 8 de Diciembre» (8-nov 00:13 UTC, no pasó por el panel). Revisar Cloud Audit Logs / `historial` y decidir si hay que rotar algo. | ops | S | — | No |

## P1: completa lo prometido a César y Daniel

| ID | Ítem | Repo | Esf. | Depende de | Decisión de César |
|---|---|---|---|---|---|
| P1-1 | **Feriados de Chile en el generador de días hábiles de citas**: `citasPago.js:36` cuenta de lunes a viernes; el 8-dic (Inmaculada Concepción) cae en la ventana de citas de la feria de diciembre. **Plan escrito: `vp-citas-feriados`.** | venta-puestos | S | — | No |
| P1-2 | **Inscritos: «Cita de pago» en el CSV y respuestas del formulario en el detalle.** El CSV (`inscritos.js:122`) no trae la cita aunque la tabla la muestra (`Inscritos.jsx:801`). Las respuestas a las preguntas configurables se guardan en el documento (`NormalizadorInscripcion.php:236`), pero ninguna pantalla las muestra (`DetalleInscrito.jsx:127-152`). **Plan escrito: `vp-inscritos-cita-respuestas`.** | venta-puestos | M | después de P0-1 (mismos archivos) | No (las respuestas en el CSV sí requieren decisión, ver P1-15) |
| P1-3 | Crear feria desde plantilla no copia `equivalenciasProcedencia` (`plantillaFeria.js:155-171`, lista blanca): una feria nueva copiada de «8 de Diciembre 2026» deja a los forasteros sin precio (venta bloqueada, falla segura). Copiarla en `crearFeriaDesdePlantilla` (Admin SDK) validando con `equivalenciasProcedencia.js`. | venta-puestos (funciones) | S-M | — | No |
| P1-4 | Pantalla «Textos y correos» por feria. La API ya existe (`routes/ferias.php:210-223`: `configuracion/textos`, `plantillas/{evento}`, `vista-previa`, habilidad `ferias:configurar`). El panel no tiene pantalla ni alcance `CONFIGURAR` en `apiAuth.js:20`. La vista previa va en `iframe sandbox srcdoc`. | venta-puestos | L | P0-2 | No |
| P1-5 | Configurar comunas, plazo, cupo y preguntas de **ferias normales** desde el panel: hoy solo los formularios sin feria lo permiten; las ferias normales siguen con `ferias:formulario-configurar` (artisan). | API + venta-puestos | L | P0-1, P0-2 | No |
| P1-6 | Página «Seguridad de la cuenta»: ver factores, agregar respaldo (TOTP/SMS) y quitar un factor, con reautenticación. Hoy la inscripción solo aparece cuando la MFA es obligatoria (`useAuth.js:30-34`). Salió de `mfa-totp/plan.md` «Fuera de alcance». | venta-puestos | M | fase 2 (MFA) | No |
| P1-7 | **[HECHO 8-nov: TOTP habilitado por REST, verificado]** Habilitar TOTP en Identity Platform (el script del 8-nov se corrió sin `--con-totp`; el panel ofrece la app y hoy responde «aún no está habilitada»). Se descarta si la fase 2 lo incluye. | ops GCP | S | — | No |
| P1-8 | Procedimiento de recuperación de cuenta con MFA (teléfono o app perdidos): runbook + script Admin SDK con registro en bitácora. | venta-puestos docs/ops | S | P1-7 | «¿Quién autoriza resetear el segundo factor de un funcionario: solo tú o también Daniel?» |
| P1-9 | Venta validada en servidor (`PUBLIC_VENTAS_SERVIDOR`, `ventaServidor` por feria). Si se activa: TTL/retención y límite de frecuencia en `operaciones_venta` (RUNBOOK §7). | venta-puestos | M | P0-7 | «¿La feria del 8 de diciembre vende con validación en el servidor (`ventaServidor=true`) o con el camino actual del navegador?» |
| P1-10 | Contrato de permisos: alias `configurar_ferias` (auditoría API H1), `exportar_contacto` por rol (ningún rol fijo lo trae), regenerar el JSON de paridad API↔panel. | API + venta-puestos | S | decisión | «¿`configurar_ferias` debe conceder también Formularios y Citas (como hoy) o solo la configuración de la feria? ¿Qué roles exportan datos de contacto: solo admin con el permiso marcado, o también superadmin/devs?» |
| P1-11 | Inventariar y revocar 2 de las 3 claves vivas de `firebase-adminsdk-fbsvc`. | ops GCP | S | — | No |
| P1-12 | Borrar respaldos del sitio con el correo en claro de ingresos fallidos y los `.env.bak-20261107` / `.env.host.bak-20261107` de la API. | ops VPS | S | — | «¿Desde qué fecha borramos los respaldos del sitio anteriores a la seudonimización (8-nov) y los `.env.bak` de la API?» |
| P1-13 | Pruebas con cuenta real: citas de punta a punta, alta de TOTP, aviso de asignación por el camino legacy (registros del 7 y 8-nov). | ops | S | P0-2, P1-7 | No |
| P1-14 | Entregables: manual v3 sin «(borrador)», con capturas reales (hoy 14 con API simulada y 3 ilustraciones) y video funcional final. | reports | M | P0-2, P1-13 | «¿Entregamos el manual en PDF el martes aunque Citas y Formularios aparezcan con capturas simuladas, o esperamos a tenerlos en producción?» |
| P1-15 | Respuestas del formulario en la exportación CSV (aparte de P1-2, que solo las muestra en pantalla). | venta-puestos | S | P1-2 | «¿El CSV de inscritos debe incluir las respuestas a las preguntas del formulario (más datos personales en un archivo que sale del sistema) o basta con verlas en el detalle?» |
| P1-16 | Largo mínimo de contraseña (hoy 6) y proteger al último `devs` (no desactivarlo ni bajarle el rol). | venta-puestos | S | — | «¿Fijamos 12 caracteres como mínimo para las contraseñas del panel?» |

## P2: mejoras

| ID | Ítem | Repo | Esf. | Depende de | Decisión de César |
|---|---|---|---|---|---|
| P2-1 | Copiar `citasPago` (desplazando las fechas) al crear desde plantilla (hoy la feria nace sin citas, `citas-pago/plan-front.md`). | venta-puestos + API (dueña de `citasPago`) | M | — | No |
| P2-2 | `ConfirmacionController` no revisa si la feria terminó (`ConfirmacionController.php:133-151`); la ventana la acota `confirmarAntesDe` (`:272`). Si terminó, mostrar una página propia y no pasar a `pendiente`. | API | S | — | No |
| P2-3 | Citas: reenviar el correo al cambiar horario o lugar; mostrar la cita en el formulario público; editor de `pagoFechaLimite`/`reasignaSinPago`. | API + venta-puestos | M | P0-2 | «¿Al cambiar el horario o el lugar de las citas se reenvía el correo a todos los citados?» |
| P2-4 | Botón «Restaurar esta versión» de la tarifa (hoy hay que volver a escribir los valores; manual v3 §4.1). | venta-puestos | M | — | No |
| P2-5 | Textos: restaurar una versión, historial por endpoint y registrar qué versión salió en cada envío (`api-textos-notificaciones` «Fuera de alcance»). | API | M | P1-4 | No |
| P2-6 | Bitácora: migrar las 25 escrituras de `registrarHistorial` del navegador a funciones y cerrar el `create` del cliente. La API todavía no escribe eventos en `historial`. | venta-puestos + API | L | — | No |
| P2-7 | Exigir permisos granulares también en las reglas de escritura directa (hoy un admin sin el permiso puede escribir saltándose la pantalla, salvo venta/usuarios por servidor). | venta-puestos | L | — | No |
| P2-8 | Filtrar por municipio el listado de `usuarios` (hoy un admin lista todos). Bloquea agregar un 2.º municipio. | venta-puestos | M | modo estricto | No |
| P2-9 | Catálogo de sectores: ubicaciones especiales vendibles, cascada de renombre a `precios`/`agendaPagos`, límite `numeroPuesto` 100000 vs `idDeGrilla` 9999. | venta-puestos | M | — | No |
| P2-10 | Rótulo de rol inconsistente (Superadmin / Devs / Administrador según la pantalla). | venta-puestos | S | — | No |
| P2-11 | Duración absoluta de la sesión del panel (hoy solo el token de 480 min de la API). | venta-puestos | S | — | «¿Cerramos la sesión del panel a las 8 horas aunque haya actividad?» |
| P2-12 | Limpieza de copias en el formulario de origen tras vincular (M-3 sin-feria): `ferias:formulario-limpiar-vinculado` existe pero no está programado (`routes/console.php`). | API | S | — | «¿Cuántos días se conservan los datos del formulario de origen después de vincularlo a una feria?» |
| P2-13 | Sitio: banner de la feria desde el panel o la API; portada y buscador leen solo `FormularioEmbebido`; barrido WCAG de /ferias (claro, oscuro, teclado). | paginaweb-graneros | M | — | No |
| P2-14 | Higiene: sincronizar main→develop de la API, tags/releases, PR #129 de dependencias, shield 4.2.0 vs permission 8, política de Artifact Registry, `docs/deploy-produccion.md` vs IAM real + Workload Identity, unificar los 4 clientes de funciones del panel. | API, venta-puestos, ops | M | — | No |
| P2-15 | Claves `categorias`, `preciosCategorias`, `administradores` en las 21 ferias (limpieza a medias, despliegue-front §6.1). | datos prod | S | — | «¿Borramos `categorias`, `preciosCategorias` y `administradores` de las ferias antiguas, o se conservan como historial?» |
| P2-16 | B-1 sin-feria: carrera entre confirmar y vincular (riesgo conocido documentado). | API | M | — | No |
| P2-17 | `allowedDomains` de Identity Platform incluye `.web.app`/`.firebaseapp.com` (el RUNBOOK §0.5 recomendaba un solo origen). | ops GCP | S | — | «¿Dejamos solo `ferias.municipalidadgraneros.cl` como dominio autorizado de inicio de sesión?» |

## Ya hecho (descartado tras comparar con el código)
- Formulario sin feria asignable: API #33, `GestionFormularios.jsx`, `VincularFormulario.jsx`.
- Campos configurables en el formulario público: `FormularioInscripcion.jsx:935`, `ConstructorPreguntas.jsx`.
- Comunas, plazo y cupo configurables para formularios sin feria: `ConfiguracionFormulario.php:27`, `EditorFormulario.jsx`.
- Matriz dinámica con versiones: `tarifas.js`, `GestionFerias.jsx:948-995`; matriz definitiva cargada (39 reglas, v5).
- Catálogo de sectores (`CatalogoSectores.jsx`, `adminGuardarSectores`); plantillas (`CopiarFeria.jsx`, 2 funciones); permisos granulares (`permisos.js`); equivalencia de procedencia (código y datos aplicados).
- Reportes (`Reportes.jsx`; B-2: `evaluarFrecuencia` en `reportes.js:90`); bitácora (`ConsultaBitacora.jsx` + funciones).
- Correos: confirmar, confirmada, puesto asignado, recordatorio, `CitaDePagoAsignada`. Citas de pago: código publicado (falta P0-2).
- MFA TOTP/SMS en el panel (#37); Blaze activo con 10 funciones.
- Inscripción rechaza una feria terminada (API #44/#45, `InscripcionController.php:262`).
- Auditorías cerradas en código:
  - sin-feria A-1, M-1, M-2, B-3, B-5, B-6 (`api-sinferia-endurecimiento`);
  - API H2 (`PermisosFerias.php:176`), H3 (`GestionFormularios.php:612`), H4 (`ConfiguracionFormulario.php:488`), H5 (`\z`);
  - funciones M-1 (`functions/src/config.js:11`), B-4 (RUT parcial), B-5 (prefijo `plantillas:`);
  - M-2: existe `tests/reglas/historialReservado.rules.test.js`; conviene confirmar su cierre en el informe.
- Puertos del emulador en CI (#40). Deuda provisional `revision-rama-2026-11-03` retirada.

## Orden sugerido (lunes y martes)
1. Lunes por la mañana: P0-3, P0-4, P0-5 y P0-6 (acciones y decisiones de César), en paralelo con el plan P0-1.
2. Lunes por la tarde: P1-1 y P1-2 (planes escritos); P0-2 junto con la MFA de fase 2.
3. Martes: P1-3, P1-6, P1-7, P1-13, P1-14; P1-4 y P1-5 si P0-2 ya está activo.
