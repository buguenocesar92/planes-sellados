# BORRADOR — DISEÑO

# API fina de integración de pagos sobre los stored procedures de Tesorería de CAS Chile

Fecha: 2026-12-06 · Entidad: Municipalidad de Graneros · Estado: propuesta para decisión de César. Solo diseño: sin código de producción, sin conexiones a ningún SQL Server, sin lectura de cuerpos de SP ni de binarios de CAS, sin contacto con `192.168.1.43`.

## 0. Fuentes revisadas (solo lectura local) y límites del documento

- `~/Dev/proyectos/arquitectura_y_especificaci_n_compilador_cas_a_hefesto.md`: confirma que `TES_EncabezadoIngresosDiarios_Inserta` y `SP_PROCESO_PAGO_AUTOMATICO_INTERNET` son los SP oficiales de Tesorería, y que el desarrollo trabaja contra un clon `caschile-test`, nunca contra producción.
- `~/Dev/reports/muni/diseno-vlan-corte-cas-20261206.md`: el servidor de integración de pagos vive en la VLAN 10 SRV-CRITICOS; este diseño debe coordinarse con él.
- `~/Dev/muni/ferias-api-graneros` (consumidor previsto): Laravel 13 / PHP 8.5, persistencia en Firestore (REST), sin cliente SQL Server. `docs/PLAN-ESCRITURA-VENTA-BACKEND.md` declara que la venta hoy se escribe desde el cliente y que **«No se modifica Webpay»**. No encontré código de Transbank ni de MercadoPago en `app/`, `config/`, `routes/` ni `docs/` de ese repo; solo existe `app/Ferias/AgendaPagos.php` (agenda de bloques de pago, no cobro). Es decir, el cobro con pasarela hoy ocurre fuera de este repo (por verificar con César dónde).
- **Especificación de parámetros: no encontrada.** Busqué `*PAGOS_CAS*` en `~/Dev`, `~/Descargas` y `~/Downloads` (sin resultados) y revisé `~/Dev/proyectos/*.md` (ninguno trae parámetros de los SP). `API_REST_PAGOS_CAS.md` está en Google Drive y no me es accesible. **No se inventa ninguna firma**: todas las secciones de parámetros quedan como «[pendiente: parámetros desde API_REST_PAGOS_CAS.md]».

## 1. Alcance y no-alcance (decisión de César)

**Decisión de César:** no se replica, no se porta y no se mejora nada de CAS.

Dentro del alcance, y solo esto: una capa fina que **llama** a los SP ya identificados, con un usuario SQL de mínimo privilegio:

| SP | Uso previsto |
|---|---|
| `OIN_EncabezadoOrdenIngreso_Inserta` | Crear la orden de ingreso (giro) |
| `SP_PROCESO_CORRELATIVO_PAGO` | Obtener correlativo de pago (una sola vez por pago) |
| `TES_EncabezadoIngresosDiarios_Inserta` | Encabezado del ingreso diario |
| `TES_DetalleIngresosDiarios_InsertarLinea` | Líneas del ingreso diario |
| `TES_DetallePagoTransbank_Insertar` | Detalle del pago por Transbank |
| `SP_PROCESO_PAGO_AUTOMATICO_INTERNET` | Proceso de pago automático por internet |
| Otros `TES_*` | Solo los que se identifiquen y documenten expresamente (lista cerrada) |

Fuera del alcance (prohibido):
- Reimplementar reglas de negocio, cálculo de deuda, correlativos, contabilidad o imputación de CAS.
- Leer o consultar tablas de CAS (ni `SELECT` a tablas de personas ni de tesorería); cualquier lectura que se necesite debe venir de un SP documentado, no de SQL directo.
- Modificar, parchar o «mejorar» SP, tablas o ejecutables de CAS.
- Usar `sa` o cualquier cuenta con más permisos que `EXECUTE` sobre la lista cerrada.
- Migrar datos, sincronizar maestros de contribuyentes o construir un espejo de CAS.
- La migración de CAS hacia Hefesto (decisión aparte de César; no se mezcla aquí).

## 2. Compuerta legal G1 (previa a cualquier trabajo sobre el cuerpo de un SP)

Antes de **leer el cuerpo** de cualquier SP (`sp_helptext`, scripts de esquema, decompilación, comparación con binarios) debe cumplirse G1:

1. Revisión del contrato vigente con CAS Chile: licencia, cláusulas de ingeniería inversa, confidencialidad, derecho a integrar por la base de datos y a que terceros llamen sus SP.
2. Revisión de la Ley 17.336 (propiedad intelectual): el esquema, los SP y su lógica son obra protegida; una integración por interfaz es distinta de reproducir la lógica.
3. Registro escrito de la conclusión (quién, cuándo, resultado) y autorización explícita de César.

Consecuencia de diseño: **este diseño se basa únicamente en la firma pública o documentada de los SP** (nombre, parámetros, códigos de retorno según API_REST_PAGOS_CAS.md o documentación entregada por CAS). Si algún comportamiento no está documentado (p. ej. qué hace ante un duplicado), se pregunta a CAS por escrito; no se deduce del cuerpo. Mientras G1 no esté cerrada, nadie abre cuerpos de SP.

## 3. Arquitectura

### 3.1 Dónde vive: recomendación

| Opción | Pros | Contras |
|---|---|---|
| A. Módulo dentro de `ferias-api-graneros` | Menos piezas | Mezcla pagos de Tesorería con ferias; el repo habla Firestore y hoy no tiene SQL Server; habría que dar acceso al 1433 a un servicio con superficie pública (inscripción pública); cualquier compromiso de ferias alcanzaría la cuenta de Tesorería; otros sistemas de Graneros no podrían reutilizarlo |
| B. **Isla nueva** (servicio Laravel propio) | Superficie mínima y aislada; única pieza autorizada a hablar con el 1433; reutilizable por ferias y por futuros sistemas; firewall de una sola IP; auditoría y despliegue independientes | Un servicio más que operar |

**Recomendación: B, isla nueva** (nombre sugerido `pagos-tes-graneros`), desplegada en la VLAN 10 SRV-CRITICOS, municipal (AncondaWeb), generada con el scaffold con `entidad: muni`. `ferias-api-graneros` pasa a ser un **cliente** más del servicio (servicio-a-servicio), sin conocer SQL Server. Razón principal: reducir a un único host el origen autorizado hacia el 1433 de CAS, lo que encaja con la regla de corte del diseño de VLAN.

### 3.2 Componentes

- Laravel (versión según `composer.json` del scaffold vigente; no asumir). Sin UI pública; solo API JSON y un panel Filament interno de solo lectura para conciliación (opcional, fase 2).
- Conexión `sqlsrv` dedicada, nombre sugerido `cas_tes`, sin ejecutar SQL libre: una clase por SP (adaptador) con parámetros tipados y una lista cerrada de SP permitidos. Ninguna ruta construye texto SQL desde la entrada del cliente.
- Base propia de la isla (MariaDB) para: idempotencia, estado de operaciones, auditoría y conciliación. Nunca se escribe estado propio en la base de CAS.
- Colas Redis/Horizon para conciliación y reintentos de confirmación.
- Driver `pdo_sqlsrv` / ODBC: verificar versión soportada con PHP del scaffold [pendiente: confirmar al construir].

### 3.3 Usuario SQL de mínimo privilegio

- Un login/usuario dedicado, **solo `GRANT EXECUTE` sobre cada SP de la lista cerrada**; `DENY SELECT/INSERT/UPDATE/DELETE` explícito sobre el resto; sin `db_datareader`, sin `sysadmin`, nunca `sa`. Sin permisos sobre tablas de personas.
- Lo debe crear el proveedor o el administrador del SQL de CAS; esta capa no se auto-otorga permisos.
- Si un SP necesita internamente leer tablas, eso corre bajo el dueño del SP (cadena de propiedad) y no requiere permisos de lectura para el usuario; si resultara que sí los requiere, se escala a CAS antes de ampliar permisos [pendiente: confirmar con CAS].
- Credencial en `.env` / Infisical, rotable, distinta por ambiente (sandbox vs producción). Cifrado de transporte (TLS) hacia el SQL si CAS lo soporta [verificar con CAS].

### 3.4 Red

- Único origen permitido hacia el 1433 de CAS: la IP del servidor de integración (VLAN 10). Regla de firewall puntual, con registro; el resto de la red ya queda fuera por el corte descrito en `diseno-vlan-corte-cas-20261206.md`. Coordinar la regla con ese diseño: «integración de pagos → CAS:1433» ya figura como excepción esperada.
- Entrada: el servicio solo acepta tráfico de los sistemas clientes autorizados (ferias, pasarela vía callback firmado, ver 5); detrás de un proxy inverso, TLS 1.2+.
- Salida: Transbank y MercadoPago solo si el servicio verifica ahí el estado de transacciones (ver 4.3); destinos fijos por configuración, nunca por parámetro del cliente (SSRF).

## 4. Endpoints mínimos

Todos bajo `/api/v1`, JSON, autenticados servicio-a-servicio (sección 5). Los campos y los códigos de retorno de los SP son [pendiente: parámetros desde API_REST_PAGOS_CAS.md]; abajo solo se fija el contrato propio de la isla.

### 4.1 `POST /ordenes-ingreso` — crear orden de ingreso (giro)

- Cabecera obligatoria `Idempotency-Key` (UUID v4 generado por el cliente) además de un `referencia_externa` estable del cliente (p. ej. id de la inscripción de feria).
- Entrada: identificación del contribuyente y conceptos a girar según el SP `OIN_EncabezadoOrdenIngreso_Inserta` [pendiente: parámetros desde API_REST_PAGOS_CAS.md]. El monto y el concepto los valida CAS; la isla no recalcula tarifas ni deuda.
- Salida: `orden_id_propio`, identificador de orden devuelto por CAS, estado `giro_creado`.

### 4.2 `POST /pagos` — registrar pago confirmado por la pasarela

- Cabecera obligatoria `Idempotency-Key`; referencia a la orden y a la transacción de la pasarela (`buy_order`/token de Transbank o id de pago de MercadoPago).
- **El cliente nunca afirma que se pagó.** Antes de llamar a los SP, la isla confirma el pago contra la pasarela (consulta de estado a la API del proveedor con credenciales propias, o webhook con firma verificada). Solo con estado «aprobado» y monto igual al de la orden se continúa. Se compara monto y moneda con lo guardado al crear la orden.
- Secuencia lógica, dentro de una sola transacción explícita hacia CAS [pendiente: confirmar con CAS el orden y la transaccionalidad de estos SP]: correlativo (`SP_PROCESO_CORRELATIVO_PAGO`) → encabezado (`TES_EncabezadoIngresosDiarios_Inserta`) → líneas (`TES_DetalleIngresosDiarios_InsertarLinea`, una por línea) → detalle Transbank (`TES_DetallePagoTransbank_Insertar`, solo si la pasarela es Transbank) → proceso automático (`SP_PROCESO_PAGO_AUTOMATICO_INTERNET`, si corresponde).
- Salida: estado `pago_registrado` y los identificadores devueltos por CAS.

### 4.3 `GET /pagos/{referencia}` y `GET /ordenes-ingreso/{id}` — consultar estado

- Lee **solo la base propia** de la isla (estado, marcas de tiempo, identificadores de CAS ya devueltos). No consulta tablas de CAS.
- Estados: `recibido`, `giro_creado`, `pago_confirmado_pasarela`, `pago_registrado`, `pendiente_revision` (error ambiguo), `fallido`.

### 4.4 Idempotencia (obligatoria)

Tabla propia `idempotencia` (en la base de la isla, no en CAS):

- Clave única `(cliente, endpoint, idempotency_key)`; guarda hash del cuerpo, estado, respuesta y códigos devueltos por CAS.
- Misma clave y mismo cuerpo → se devuelve la respuesta original, **sin llamar de nuevo a CAS**. Misma clave y cuerpo distinto → `422`/`409`.
- Segunda restricción independiente: unicidad de `transaccion_pasarela` (y de `referencia_externa` por orden), para que dos claves distintas no registren la misma transacción.
- **Nunca se consume un segundo correlativo:** se reserva la fila de idempotencia (estado `en_proceso`, con candado) **antes** de llamar a `SP_PROCESO_CORRELATIVO_PAGO`, y se escribe el resultado inmediatamente después, en la misma unidad lógica.
- Caso peligroso: la llamada a CAS pudo ejecutarse pero la respuesta se perdió (timeout). Regla: ante un timeout el estado pasa a `pendiente_revision` y **no se reintenta a ciegas**; el reintento primero consulta, por un SP o consulta documentada de CAS [pendiente: parámetros desde API_REST_PAGOS_CAS.md], si el pago ya existe por referencia. Si CAS no ofrece forma documentada de saberlo, el reintento automático queda desactivado y se resuelve en conciliación (ver pregunta 7.5).
- Retención de claves: al menos 90 días [definir con César].

### 4.5 Transacción explícita y reintentos seguros

- `BEGIN TRANSACTION` explícita en la conexión `cas_tes`, `COMMIT` solo si todos los SP devolvieron éxito, `ROLLBACK` ante cualquier fallo; timeout corto y bloqueo con tiempo máximo. Si algún SP hace su propio commit interno, la atomicidad no es garantizable desde fuera [pendiente: confirmar con CAS]; en ese caso el diseño pasa a «saga con compensación manual» y el estado `pendiente_revision` es obligatorio.
- Reintentos solo para errores demostrablemente previos a la ejecución (conexión rechazada, deadlock con rollback confirmado), con backoff y tope. Nunca para timeouts posteriores al envío.
- Un único worker por referencia (candado por `referencia_externa`) para evitar carreras.

### 4.6 Conciliación diaria

- Job nocturno que compara, por día: pagos aprobados en la pasarela (reporte/consulta de la API del proveedor) contra operaciones de la isla `pago_registrado` y contra las referencias confirmadas por CAS.
- Discrepancias (pagado en pasarela y no registrado; registrado y no aprobado; montos distintos; duplicados) se listan en un informe y en una alerta (Telegram con solo conteos, sin PII). Ninguna corrección automática hacia CAS: la resuelve una persona de Tesorería.
- La conciliación contra CAS usa solo lo que la isla ya guardó de las respuestas de los SP; si hiciera falta un reporte de CAS, se pide como SP documentado [pendiente].

## 5. Seguridad

- **Autenticación servicio-a-servicio:** preferencia mTLS entre ferias y la isla (certificados por cliente, rotación anual); alternativa HMAC-SHA256 sobre método, ruta, marca de tiempo, `Idempotency-Key` y hash del cuerpo, con ventana de ±5 min y nonce para evitar repetición. Un secreto distinto por cliente; autorización por cliente a endpoints concretos.
- Callbacks/webhooks de pasarela: verificación de firma o, cuando la pasarela no firma, **reconsulta del estado a la API del proveedor** (no se confía en el cuerpo recibido).
- **Throttle** por cliente y por IP, y tope bajo de pagos por minuto; respuesta `429`.
- **Validación estricta** de entrada (Form Request / Data classes); montos como enteros en pesos CLP; sin SQL dinámico; parámetros solo por binding.
- **Sin PII en logs:** el RUT se registra pseudonimizado (HMAC con clave de la isla, no reversible desde el log); nunca nombres, direcciones, tarjetas ni tokens de pasarela completos. Los errores de SQL se registran sin valores de parámetros. Sentry/Telescope con scrubbing.
- **Ley 21.719:** minimización (la isla guarda solo referencia, RUT pseudonimizado, monto, estados e ids de CAS; el RUT en claro solo transita hacia el SP si el SP lo exige y no se persiste); base de licitud y finalidad documentadas (cobro de obligaciones municipales); plazo de retención definido; pseudonimización antes de cualquier servicio externo; trazabilidad de acceso. Datos personales sensibles que sí se persistan: cifrado `EncryptedSeguro`.
- **Auditoría append-only:** tabla `auditoria_pagos` sin `UPDATE`/`DELETE` para el usuario de la aplicación (permisos de base de datos), con hash encadenado por fila; registra quién (cliente), qué SP, resultado, duración e `Idempotency-Key`, sin PII. Respaldo y retención según política.
- **Secretos:** `.env`/Infisical para la credencial SQL, claves HMAC, certificados y credenciales de pasarela; nunca en repo, logs ni ejemplos. Credenciales de sandbox y producción separadas.
- Amenazas a revisar al construir: IDOR (un cliente consultando órdenes de otro), manipulación de monto, repetición de callbacks, SSRF (destinos fijos), exfiltración por mensajes de error, escalamiento por SP que acepte SQL dinámico (a consultar con CAS).
- Cumplimiento PCI: la isla **no** recibe ni guarda datos de tarjeta; solo identificadores de transacción.

## 6. Plan de pruebas

1. **Unitarias y de contrato (sin SQL Server):** cada adaptador de SP contra un doble de prueba que valida el nombre del SP, los parámetros y el mapeo de códigos de retorno; idempotencia (misma clave dos veces = una llamada), cuerpo distinto con misma clave, candado concurrente, timeout → `pendiente_revision`; HMAC/mTLS, throttle, redacción de PII en logs, inmutabilidad de la auditoría.
2. **Clon de solo esquema en sandbox:** hoy **no existe** ningún clon `caschile-test` en el Xeon. Crearlo requiere **decisión de César**, y debe ser **solo esquema, sin datos reales** (sin copias de tablas de personas), y sujeto a G1 (el esquema es obra protegida: no se materializa sin cerrar la compuerta). Allí se probará: permisos del usuario EXECUTE-only (que `SELECT` directo falle), transaccionalidad real (rollback), comportamiento ante duplicados, y que la secuencia de SP produce un ingreso consistente con datos sintéticos. Sin G1 cerrada y sin clon, esta fase queda bloqueada.
3. **Pasarelas en sandbox:** Transbank (ambiente de integración) y MercadoPago (credenciales de prueba): pago aprobado, rechazado, abandonado, callback duplicado, callback falso, reconsulta de estado, diferencia de monto. Con datos ficticios.
4. **Integración con ferias:** contra el sandbox, con el cliente de `ferias-api-graneros` firmando las peticiones.
5. **Conciliación:** corrida diaria simulada con discrepancias sembradas.
6. **Seguridad:** `auditoria-seguridad` y escáneres sobre el diff; prueba de jailbreak no aplica (no hay LLM).
7. **Producción:** nada contra `192.168.1.43` hasta que el piloto con montos mínimos esté acordado por escrito con CAS y Tesorería; la primera salida en modo «sombra» (solo conciliar, sin escribir) si CAS lo permite.

## 7. Riesgos y preguntas abiertas para César

Riesgos:
- R1. **Contrato y Ley 17.336:** llamar SP de un tercero con una cuenta distinta de las suyas puede estar restringido contractualmente. G1 es bloqueante.
- R2. **Atomicidad desconocida:** si los SP hacen commit interno o dependen de estado de sesión, el rollback no es posible y el riesgo de pagos a medias aumenta.
- R3. **Falta de forma documentada de consultar si un pago ya existe** (sin `SELECT` directo): complica el reintento seguro y la conciliación.
- R4. **Soporte y garantía:** CAS podría declarar fuera de soporte una integración no oficial, o cambiar un SP sin aviso. Se necesita contrato de cambios.
- R5. Dinero real: un error aquí duplica o pierde ingresos municipales; la conciliación manual de Tesorería es parte del diseño, no opcional.
- R6. Dependencia de la VLAN: si el corte de red se aplica antes de que exista la regla de la isla, el cobro se detiene.
- R7. Falta la especificación de parámetros; todo el contrato interno depende de ella.

Preguntas abiertas:
1. ¿Dónde está hoy la integración Webpay/MercadoPago que usa ferias (no está en `ferias-api-graneros`)? ¿Se reutiliza o se reemplaza por esta isla?
2. ¿Autoriza César crear el clon `caschile-test` de solo esquema en el Xeon, y quién cierra G1 (contrato con CAS y Ley 17.336) antes de eso?
3. ¿Quién puede copiarme `API_REST_PAGOS_CAS.md` a una ruta local para completar los parámetros?
4. ¿Acepta César la recomendación de isla nueva (`pagos-tes-graneros`) y su nombre?
5. ¿CAS puede indicar por escrito: transaccionalidad de cada SP, cómo detectar un pago ya registrado y los códigos de retorno?
6. ¿Quién crea el usuario EXECUTE-only en el SQL de CAS (proveedor o personal municipal) y con qué proceso de rotación?
7. ¿mTLS o HMAC como mecanismo principal (recomiendo mTLS)?
8. ¿Qué pasarelas entran en la primera fase (Transbank, MercadoPago o ambas) y qué otros SP `TES_*` entran en la lista cerrada?
9. ¿Quién en Tesorería atiende la conciliación diaria y qué horario/umbral de alerta se define?
10. ¿Plazos de retención de idempotencia, auditoría y datos pseudonimizados bajo la Ley 21.719?
