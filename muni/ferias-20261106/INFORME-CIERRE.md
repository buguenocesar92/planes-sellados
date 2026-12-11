# Informe de cierre: ferias de Graneros (6 al 8 de noviembre de 2026)

Preparado el 8-nov-2026 con los registros de despliegue y operación de esta carpeta. No incluye datos personales ni secretos.
Hora de los despliegues en UTC salvo que se indique. Lo que las fuentes no confirman va marcado **[por confirmar]**.

## Resumen

Los cuatro sistemas quedaron en producción y verificados con pruebas HTTP y navegador automatizado. No hubo retrocesos. La matriz de precios definitiva está cargada en «8 de Diciembre 2026». Quedan sin activar la venta validada en servidor, la exigencia de segundo factor y el modo estricto por municipio (fase 2). El freno de los despliegues fue una caída de descargas de GitHub (09:16 a ~11:00 del 8-nov), no el código.

## 1. Qué quedó en producción

| Sistema | Qué se publicó | PR y commit | Fecha verificada |
|---|---|---|---|
| **Panel venta-puestos** (ferias.municipalidadgraneros.cl) | Hotfix del formulario público solo para forasteros (comuna con autocompletado, Graneros rechazada) | PR #23, `1131cea3` | 7-nov, deploy 09:04 |
| | Release de la integración del panel (permisos granulares, reportes, bitácora, plantillas, sectores, pestañas) | PR #25 (según RUNBOOK), base `7b32432` | 7 y 8-nov; run 42428823317 (hosting, reglas, índices) |
| | Segundo factor TOTP | PR #37, `63beca30` | 8-nov, publicado 12:30 |
| | Citas de pago | PR #38, `50211ba6` (sincronizado a develop con #39, `58a9539e`) | 8-nov, run 42478609833; 11 rutas del panel responden 200 |
| **Cloud Functions / Blaze** (southamerica-west1) | Plan Blaze activo; 10 funciones publicadas (venta, usuarios, equivalencias, sectores, plantillas, crear feria desde plantilla, bitácora y reportes) | Publicación manual del owner (el CI falló una vez por red); re-dispatch en verde run 42436099847 | 8-nov, ~01:45 a 02:16 |
| **API ferias-api-graneros** | Entrega 1: sin feria, forasteros, Sanctum | PR #33, `85840a36` | 7-nov |
| | Entrega 2: sincronización, textos y contenido de feria | PR #34 y #35, `f54cb41c` | 7-nov |
| | Entrega 3: formularios admin, endurecimiento, contrato de permisos; modo estricto apagado | PR #40, `1ff83168` | 7-nov |
| | Entrega 4: citas de pago y ajuste de listado | PR #41 y #42, release #43, `f9240f0e`; deploy 42476375320 | 8-nov, 11:40 |
| **Sitio paginaweb-graneros** (/ferias) | Correo institucional, actualización de dependencias, migración de seudonimización | PR #140, release #137, `255f0003`; deploy 42476180311 | 8-nov, 11:43 |

Verificaciones relevantes: la API responde 200 y las rutas nuevas rechazan con 401 sin token; /ferias muestra solo «8 de Diciembre 2026» y «Formulario temporal» (ya no «FERIA DE INVIERNO») en escritorio y móvil, sin errores de consola. No se crearon tags ni releases en GitHub.

## 2. Datos operados en producción

| Operación | Detalle | Respaldo |
|---|---|---|
| **Limpieza de claves** en 21 ferias (campo `id` redundante que bloqueaba el despliegue de reglas) | El respaldo previo existe (7-nov 21:13) y el despliegue de reglas posterior pasó el chequeo. El registro de ejecución no está en las fuentes **[por confirmar]**. Quedaba pendiente la decisión sobre otras claves (`categorias`, `preciosCategorias`, `administradores`) **[por confirmar]** | `ops/respaldos/limpieza-claves-ferias/ferias-20261107.json` |
| **Matriz definitiva** en «8 de Diciembre 2026» (8-nov) | 39 reglas, versión de tarifas 5; sectores versión 2 (Molino 1000, Tranque 233, Molino zona no numerada 12, Estacionamientos 8, Ambulantes 15); equivalencias Otra Comuna = Público General y Local = Residentes Graneros. Cotizaciones de prueba correctas, sin ventas escritas | `ops/respaldos/feria-wtRy7JllD8EOFrES4tRX-pre-matriz-20261108.json` y `matriz-wtRy7JllD8EOFrES4tRX-20261108.json` |
| **Borrado de PRUEBA-2-NOV** (8-nov, autorizado por César) | 11 documentos borrados y verificados; quedan 24 ferias | `ops/respaldos/feria-oUDExFzjY4gzn7fjFfy6-20261108-040525.json.age` (cifrado; contiene datos personales, no copiar) |
| **Seudonimización del sitio** (8-nov) | Correo de ingresos fallidos reemplazado por hash: 0 filas con dato en claro, 8 con hash. Irreversible por diseño (Ley 21.719) | Respaldo de base automático del deploy; **conserva el correo en claro**: su borrado es decisión aparte. Ruta **[por confirmar]** |
| **Respaldo de tenant (municipio)** | No figura en las fuentes: el backfill del municipio en ferias y usuarios no se ha hecho | **[por confirmar]** |
| Feria 2024 «Feria del 8 de Diciembre» | No se modificó (respaldada por precaución) | `ops/respaldos/feria-mTwb5cs6QcjQB0xjRb2X-20261108.json` |

Dato sin explicar: la feria 2024 tuvo una escritura el 8-nov 00:13 UTC que no pasó por el panel. Conviene revisarla.

## 3. Seguridad

**Auditorías**
- **API entrega 3**: 2 medios (alias `configurar_ferias` concede formularios; el modo estricto no cubre algunas rutas), 2 bajos, 1 informativo. El endurecimiento (PR #38) se desplegó en la entrega 3. Estado de H1 (decisión del alias) **[por confirmar]**.
- **Formulario sin feria**: 1 alto (cupo agotable con altas falsas), 3 medios (cupo con inscritos previos, datos sensibles Ley 21.719 en lista negra, datos duplicados tras vincular) y 6 bajos. Estado de cada uno **[por confirmar]**; la API 1 y 2 pasaron revisión de seguridad que corrigió dos fallos de tenant antes de publicar.
- **Funciones y reglas (etapa 2)**: sin críticos ni altos. M-1 (protección del emulador en 5 ramas), M-2 (bitácora falsificable por el cliente) y M-3 (un admin cambia ferias asignadas de cualquier usuario) abiertos. M-3 se cierra al encender `usuariosServidor`.

**Runner con tokens heredados.** El ejecutor de CI de venta-puestos se lanzó desde una sesión de trabajo y sus jobs, incluidos los de Dependabot, heredan variables con tokens. Pendiente: relanzarlo como servicio con entorno limpio y rotar esos tokens (rotación no registrada **[por confirmar]**).

**Identity Platform.** Aplicado el 8-nov: actualización irreversible, SMS permitido solo a Chile (+56), MFA por SMS habilitada pero no exigida. Login con clave sigue funcionando. TOTP está en el panel (#37); su activación en Identity Platform no consta **[por confirmar]**. Prueba con número +54/+1 y enrolamiento de César pendientes.

**Otros:** 3 claves vivas de la cuenta de despliegue, sin presupuesto de alerta creado, sin PITR ni protección contra borrado en Firestore.

## 4. Pendientes de César

1. Abrir el formulario en Chrome real y confirmar App Check (200) y un envío de prueba (el 9-nov lo usan los vecinos). Arreglo de inscripción en feria terminada: **[por confirmar]**.
2. Confirmar las cantidades de sectores (12, 8, 15 son del ejemplo del repo, no de la Municipalidad).
3. Entrar siempre a «8 de Diciembre 2026», no a «Feria del 8 de Diciembre».
4. Probar citas de pago y alta de TOTP con una cuenta real.
5. Enrolar MFA (prueba +54/+1 rechazado) y verificar el re-login con código.
6. Crear alerta de presupuesto, definir quién la revisa y reconfirmar la tarifa de SMS (USD 0,03 por mensaje, no leída en tabla).
7. Decidir el alias `configurar_ferias`, `exportar_contacto` por rol y la unificación del contrato de permisos.
8. Relanzar el runner con entorno limpio y rotar los tokens.
9. Decidir cuándo borrar los respaldos de base del sitio con correos en claro y los `.env.bak-20261107` de la API.
10. Entregables finales: video funcional **[por confirmar]**, manual PDF (el vigente es v2; v3 en borrador, sin capturas reales) **[por confirmar]**.
11. Puertos de CI del emulador (8380 ocupado por contenedor ajeno; el hotfix usa 8385) **[por confirmar]** si queda definitivo.

## 5. Fase 2

Requisitos: las 83 pruebas de reglas en rojo de la rama de integración deben estar resueltas **[por confirmar]** (las fuentes las dan como bloqueo previo) y los 10 usuarios deben tener MFA enrolada.

1. **Interruptor `usuariosServidor`** (cierra M-3). Orden: App Check verificado en Chrome real (5.5), una sesión `devs` pone `configuracion/funciones = {usuariosServidor: true}`. Prueba: guardar un usuario desde la pantalla da 200 y queda en bitácora. Reversión: poner `false`.
2. **MFA exigida.** Enrolar a todos; luego variables `*_EXIGIR_MFA` y `PUBLIC_EXIGIR_MFA_OPERADORES`; en la API `FERIAS_LEGACY_FIREBASE_AUTH=false`. Antes, activar PITR y protección contra borrado.
3. **Venta en servidor.** `PUBLIC_VENTAS_SERVIDOR=true`, nuevo despliegue, probar con `ventaServidor=true` en una feria de prueba y luego feria por feria. Reversión instantánea: `ventaServidor=false`.
4. **Modo estricto por municipio.** Respaldo y backfill del tenant (workflow `backfill-tenant`: simulación y luego aplicar, solo owner), filtro del listado por municipio, preflight `--estricto` sin errores y recién ahí `FERIAS_TENANT_ESTRICTO=true`. Bloquea agregar un segundo municipio hasta cerrarse.

## 6. Deudas técnicas abiertas

- Modo compatibilidad de tenant (25 ferias y 5 usuarios sin municipio).
- Hallazgos de auditoría sin cierre confirmado (sección 3).
- API sin sincronizar main con develop; PR #129 de dependencias pendiente (runner perdido) y shield 4.2.0 por conflicto con permission 8.
- Aprobación provisional `revision-rama-2026-11-03` por re-verificar o archivar.
- `operaciones_venta` sin retención ni límite de frecuencia; contrato de permisos por regenerar tras el cambio final.
- Documentación de despliegue (`docs/deploy-produccion.md`) no coincide con los roles reales; migrar a cuenta de despliegue dedicada con Workload Identity.
- Accesibilidad: sin barrido WCAG completo de /ferias; capturas del manual por grabar.
- Supabase descartado: las ramas `claude-supabase-migracion` no se construyeron.
