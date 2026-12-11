# Catálogo del tratamiento de datos personales — `seguridad-graneros`

**Sistema:** central de despacho de la Dirección de Seguridad Pública (Municipalidad de Graneros).
**Fecha:** 2026-12-05.
**Estado:** borrador técnico para la firma municipal. **Este documento no declara nada.**
**Base:** `origin/develop` @ `6faed614`, más la rama `origin/docs/decisiones-5dic` (`a454fcc0`) para el registro de decisiones.

> El RAT (Registro de Actividades de Tratamiento) de este sistema **hoy no existe**: `PRIVACIDAD_RAT_APROBADO` está vacía, `Database\Seeders\FinalidadesPrivacidadSeeder` no siembra ninguna finalidad y `php artisan privacidad:diagnostico` lo dice con todas sus letras. Este catálogo es el insumo que hoy falta: **qué dato se trata, en qué tabla, con qué plazo y con qué cifrado**. La base de licitud y el plazo los firma el municipio (punto 18 del registro de decisiones).

### Las cifras de un vistazo

| | |
|---|---|
| Datos personales catalogados | **61** |
| …con plazo de conservación declarado | **28** (los otros 33, sin plazo o con el mecanismo apagado) |
| …con base de licitud mapeada a una finalidad del RAT | **29** (los otros 32, sin base declarada o sólo en borrador) |
| Plazos de seguridad/auditoría/operación (no son datos) | **14** |
| Finalidades que el RAT debe declarar | **10** = 2 que el código ya tiene + 8 que el sistema ya ejecuta y el RAT no declara |
| Huecos | **33** = 17 ya registrados por el municipio + **16 que este catálogo agrega** |
| Tablas consideradas | 76 del repo + 11 `privacidad_*` del paquete compartido |

---

## 1. Alcance y método

### 1.1 Qué cubre

Todo lo que el sistema **persiste** sobre personas, en el servidor de la isla `app-seguridad`: los datos del denunciante, los de los funcionarios, los de la actuación de seguridad pública, los del canal PWA del vecino, la evidencia (fotos, audio, capturas) y el módulo de privacidad que el paquete compartido trae.

### 1.2 Cómo se armó (reproducible)

| Paso | Qué se leyó | Para qué |
|---|---|---|
| 1 | `database/migrations/**` (121 archivos) + `database/seeders/**` | El **esquema real**: qué tabla existe, qué columna y de qué tipo, qué índice, qué es generado |
| 2 | `app/Models/**` (`casts()`, `$fillable`, `@property`) | Qué está **cifrado en reposo** y qué no. El cast es la verdad: una columna `text` sin cast está en claro |
| 3 | `config/*.php` | Los **plazos y finalidades ya declarados**: `privacidad`, `despacho`, `vecino`, `avisos`, `trazabilidad`, `consola`, `consulta`, `health`, `schedule-monitor`, `backup`, `indices` |
| 4 | `app/Console/Commands/**` + `routes/console.php` (498 líneas) | Los **mecanismos de purga** y el cron completo: qué se borra, con qué plazo, y qué **no** se borra nunca |
| 5 | `app/Privacidad/**` + `vendor/muni-graneros/laravel-muni-shared/src/Privacidad/**` | El **módulo de privacidad**: finalidades, base de licitud, bitácora, tabla de solicitudes, cargadas del solicitante |
| 6 | `docs/privacidad/**` (2 docs) + `docs/superpowers/analisis/2026-09-21-*` (2 docs) | Lo **ya decidido** (22 puntos) y lo **pendiente de decidir** |
| 7 | `app/Services/Publico/`, `app/Http/Controllers/**`, `app/Jobs/**`, `app/Providers/AppServiceProvider.php` | **Quién escribe** cada columna y **quién la lee** |

Todo se leyó con `git show origin/develop:<ruta>`: el checkout local está atrasado en 6 commits.

### 1.3 Los límites de este inventario (qué puede quedar fuera)

Esto es lo que **no** cubre el catálogo, y hay que saberlo antes de usarlo como si fuera completo:

1. **El paquete compartido `muni-graneros/laravel-muni-shared` (v1.27.3 en `composer.lock`).** Trae 11 tablas `privacidad_*` (finalidades, bitácora, solicitudes, consentimientos, bloqueos, chargers, textos, informaciones, decisiones automatizadas, encargados). Se usan desde este repo pero **no las define este repo**. Aquí se listan sus columnas porque guardan dato personal, pero su esquema y su retencion son del paquete: cambian con la version, no con este repositorio.
2. **Sistemas hermanos del ecosistema.** `control-acceso-graneros` (`persons.rut`, `device_users.rut` — el punto 20 los nombra), `atencionvecino` (tiene la misma acreditación de edad; su residuo histórico en `privacidad_bitacora` **no se puede medir** desde aquí, porque el comando de medición es de la aplicación y no del paquete), `discapacidad-graneros`, `feria`. **Este catálogo no los cubre.**
3. **El maestro de personas** (`PERSONAS_API_URL`): es el **encargado** declarado. Lo que el maestro retiene de lo que este sistema le manda **no es responsabilidad de este sistema**, pero sí lo es el envío (`sincronizacion_maestro`).
4. **Servicios Docker externos al proceso Laravel**: `config('transcriptor.url')` (transcribe el audio de terreno), `config('vision.url')` (detecta caras y difumina), `config('despacho.osrm_url')` (ruteo), `Muni\Shared\Geocoder` (Nominatim, tercero). Se anotan en la tabla cuando el dato del titular viaja.
5. **El navegador del vecino y el fabricante de su navegador**: el `endpoint` push viaja al host permitido (Google, Mozilla, Apple, Microsoft). El punto 11.2 del registro de decisiones deja abierta la pregunta de si hay acuerdo de encargo.
6. **El cliente Android de terreno** (`android/app/src/**`): el sello de captura, el GPS y la huella se producen en el aparato. Este catálogo describe lo que **llega al servidor**.
7. **Los respaldos**: el dump `.sql` de cada respaldo contiene el 100 % del esquema y de los datos, y `config/backup.php` **no excluye ninguna tabla**. El catálogo trata el dump como un contenedor, no como una tabla.
8. **La base de desarrollo**: los residuos que el propio repo documenta (`docs/superpowers/analisis/2026-09-21-brechas-tres-aplicaciones.md` §F) no son producción y no se inventariaron.
9. **Lo que vive fuera de la base**: logs de Laravel, colas de Redis, caché. No se midió su contenido.

---

## 2. Inventario por dato

Convenciones:

- **Cifrado**: `Sí` = `Muni\Shared\Casts\EncryptedSeguro` (AES-256-CBC con `APP_KEY`); `Sí (nativo)` = cast `encrypted` de Laravel; `HMAC` = no es cifrado, es un índice ciego (hash con clave, no reversible sin la clave, pero vulnerable a fuerza bruta si el espacio de valores es chico); `hash` = hash no reversible; **No** = texto en claro.
- **Base de licitud**: se escribe la que **declara el sistema hoy**. Donde no hay ninguna, se dice **no declarada** — no se inventa ninguna.
- **Plazo**: el que está en el código/config hoy. Los marcados `PROVISORIO` son defaults deliberados que el propio código califica como no aprobados.

### 2.A — El titular: el vecino que denuncia

| # | Dato | Tabla.columna | Quién escribe | Quién lee | Base de licitud | Plazo | Cifrado | Notas |
|---|---|---|---|---|---|---|---|---|
| D-01 | RUT normalizado | `incidentes.reportante_rut_norm` | `app/Services/Publico/RegistroDeDenunciaCiudadana.php:283` | `app/Support/Publico/BuscadorDeAviso.php:47-65` (comparación en PHP con `hash_equals`); panel vía `IndiceDeRut` | `atencion_despacho` — `funcion_legal` (RAT **no aprobado**) | 180 d PROVISORIO (`despacho.denuncia_conservacion_dias`) | **Sí** (`EncryptedSeguro`) | Vector de IV aleatorio: no se puede cruzar por SQL. El RUT sigue siendo **obligatorio en toda denuncia** (punto 4, abierto) |
| D-02 | RUT, índice ciego | `incidentes.reportante_rut_indice` | `app/Models/Incidente.php:217-227`; `app/Console/Commands/IndexarRutsDeDenunciantes.php:53-56` | Búsqueda por RUT del panel y la consola | Ídem D-01 | 180 d (se anula junto con D-01) | **HMAC-SHA256** con clave **dedicada** `INDICE_RUT_CLAVE` (`app/Support/Indices/IndiceDeRut.php:31-40`; `config/indices.php:9`) | Espacio de ~30 millones de RUT: por eso la clave es dedicada y rotable, no `APP_KEY` |
| D-03 | RUT en claro | `personas.nro_documento` | `app/Console/Commands/RellenarPersonasDesdeIncidentes.php:97-101`; `app/Providers/AppServiceProvider.php:1102-1104` (observador `Persona::saved`) | `app/Support/Publico/BuscadorDeAviso.php`; maestro de personas; `app/Privacidad/VerificacionPresencialCedula.php:42` | `sincronizacion_maestro` + `atencion_despacho` — `funcion_legal` | **Sin plazo**: la retención del espejo (`privacidad.retencion_espejo_dias`) está **apagada** (`config/privacidad.php:80`) | **No — en claro, con índice UNIQUE** | **Hueco H-01.** Decisión deliberada (UNIQUE + matching + upsert al maestro): el docblock de `database/migrations/2026_08_17_210000_crear_personas.php:32-40` lo explica. Es el dato personal **más expuesto en reposo** del sistema |
| D-04 | RUT normalizado derivado | `personas.nro_documento_norm` | Columna GENERADA STORED (`2026_08_17_210000:61-63`) | Búsquedas por documento | Ídem D-03 | Ídem D-03 | **No — en claro, indexada** | Se regenera al anonimizar (`app/Models/Persona.php:288`) con el centinela `ANON-{id}` |
| D-05 | Nombres y apellidos | `personas.nombres`, `personas.apellidos` | `RellenarPersonasDesdeIncidentes.php:100` (derivado de `reportado_por`); maestro | Maestro; `App\Privacidad\BuscadorDePersonas` | Ídem D-03 | Ídem D-03 | **Sí** | Sin índice FULLTEXT (el texto está cifrado). Nunca se rellenan desde el maestro: el write-through es de una sola vía |
| D-06 | Teléfono | `personas.telefono` | `RellenarPersonasDesdeIncidentes.php:101` | Maestro | Ídem D-03 | Ídem D-03 | **Sí** | |
| D-07 | Nombre libre del denunciante | `incidentes.reportado_por` | `RegistroDeDenunciaCiudadana` (campo del formulario público) | Ficha del incidente (panel y sala) | `atencion_despacho` | 180 d PROVISORIO | **Sí** | Es texto libre: puede contener el nombre de un tercero |
| D-08 | Teléfono del denunciante | `incidentes.reportante_telefono` | `RegistroDeDenunciaCiudadana.php:277` (y `:204` en la emergencia ciudadana) | Ficha del incidente | `atencion_despacho` | 180 d PROVISORIO | **Sí** | |
| D-09 | Correo del denunciante | `incidentes.reportante_correo` | `RegistroDeDenunciaCiudadana.php:278` — **sólo si marcó la casilla** | Ficha; `app/Services/Vecino/` (aviso al vecino) | `atencion_despacho`; la casilla es **consentimiento** para la finalidad "avisarle del estado de SU aviso" (punto 8) | 180 d PROVISORIO, **sin plazo propio a propósito** (se purga con D-08) | **Sí** | `aviso_correo_consentido_en` + `aviso_correo_version` guardan la prueba del consentimiento (punto 8) |
| D-10 | Índice ciego del correo | `incidentes.reportante_correo_indice` | `app/Models/Incidente.php:217-227` | Búsqueda de avisos por correo | Ídem D-09 | 180 d | **HMAC-SHA256 con `APP_KEY`** (`app/Support/Vecino/IndiceDeCorreo.php:17`) | **Hueco H-06**: usa `APP_KEY`, la misma del cifrado AES. Espacio de correos = fuerza bruta por diccionario. El punto 11.4 ya declara este riesgo residual |
| D-11 | IP del denunciante (seudónimo) | `incidentes.ip_hash` | `RegistroDeDenunciaCiudadana.php:284` / `:204`; `huellaDeIp()` en `:303-306` | Detección de abuso y de emergencia repetida (`:316-317`) | `atencion_despacho` (el pseudónimo es para el mismo fin) | 180 d PROVISORIO (se anula a NULL) | **HMAC-SHA256 con `APP_KEY`** | **Hueco H-06**: mismo problema que D-10. El comentario del código (`:299-302`) dice que el HMAC "alcanza para detectar abuso sin conservar un dato que ubica a una persona en su casa" — con `APP_KEY` eso es discutible |
| D-12 | Fecha de nacimiento | `personas.fecha_nacimiento` | `app/Filament/Pages/AcreditarEdadArcop.php:180` (`forceFill`) | Módulo ARCOP (¿es menor de edad?) | **no declarada** — la acreditación en el mesón es la que el punto 15/16 del registro describe, sin base escrita | **Sin plazo** (la fila `personas` no vence) | **No — en claro, `date`** | Dato **sensible** por la Ley 21.719 (fecha de nacimiento). **Hueco H-05**: base de licitud y plazo sin declarar |
| D-13 | Tipo de documento | `personas.tipo_documento` | Default `'RUN'` (`app/Models/Persona.php:65-67`) | Maestro | `sincronizacion_maestro` | Sin plazo | No | `string(10)`, default `RUN`. El punto 16 validó contra enum el tipo de documento **de la acreditación**, que es otro campo |

### 2.B — El incidente y la actuación

| # | Dato | Tabla.columna | Quién escribe | Quién lee | Base de licitud | Plazo | Cifrado | Notas |
|---|---|---|---|---|---|---|---|---|
| D-14 | Relato de la denuncia | `incidentes.descripcion` | `RegistroDeDenunciaCiudadana.php` (campo del formulario); también la emergencia ciudadana genera una descripción con la precisión GPS | Sala y panel | `atencion_despacho` | **Sin plazo**: el incidente no se borra nunca | **No — en claro** | Texto libre: puede contener nombres, RUT o teléfonos de terceros. **Hueco H-02** |
| D-15 | Dirección del hecho | `incidentes.direccion` | `RegistroDeDenunciaCiudadana.php` (campo del formulario) | Sala, panel, `reconocerCalleAlGuardar()` | `atencion_despacho` | **Sin plazo** — la anonimización de los 180 d **no la toca** (`app/Console/Commands/AnonimizarDenunciantes.php:123`: "dirección no se toca (otra decisión)") | **No — en claro** | Puede ser el domicilio del denunciante. **Hueco H-03** |
| D-16 | Geolocalización del hecho | `incidentes.latitud`, `incidentes.longitud` | `RegistroDeDenunciaCiudadana.php` (GPS del navegador del ciudadano) | Sala, mapa, mapa de calor | `atencion_despacho` | 180 d PROVISORIO: tras la anonimización se **redondean a 3 decimales** (`app/Models/Incidente.php:881-885`) | No | La geocodificación de la dirección a un tercero (`Nominatim`) tiene su propia decisión pendiente (punto 8, adenda) |
| D-17 | Calle reconocida | `incidentes.calle_id` | `Incidente::reconocerCalleAlGuardar()` | Sala, panel | `atencion_despacho` | 180 d PROVISORIO (se anula a NULL) | No | |
| D-18 | Motivo de cancelación | `incidentes.motivo_cancelacion` | Panel (operador) | Ficha | `atencion_despacho` | Sin plazo | **No — texto libre** | |
| D-19 | Folio correlativo | `incidentes.folio` | `Incidente::siguienteFolio()` (contador con lock) | El ciudadano, la sala, el panel | No es dato personal (referencia a un hecho) | Sin plazo | No | |
| D-20 | Papelera | `incidentes.deleted_at` | `app/Filament/Resources/Incidentes/` (sólo administrador, motivo obligatorio) | Todos los Eloquent (excluye borrados); SQL crudo tiene que filtrar a mano | `atencion_despacho` | **El plazo no se reinicia ni se suspende** por borrar (punto 13) | No | La bitácora (`activity_log`, canal `papelera`) guarda quién, folio y motivo; **nada del reportante** |
| D-21 | Nota interna del incidente | `incidente_notas.nota` | Panel y sala (`origen` = `central` \| `vecino`) | Ficha | `atencion_despacho` | **Sin plazo** | **No — texto libre en claro** | **Hueco H-02**. Se documentó que el origen `vecino` es un mensaje del vecino |
| D-22 | Relato del procedimiento | `procedimientos.relato` | `App\Models\Procedimiento::registrarDesdeElPanel()` | Ficha del procedimiento | `atencion_despacho` (descrita dentro de la finalidad, no como finalidad propia) | **Sin plazo** | **No — texto libre en claro** | Al editar desde el panel, `relato`, `direccion`, `latitud` y `longitud` se enmascaran con `[editado]` (`app/Filament/Resources/Procedimientos/Pages/EditProcedimiento.php:101,113-119`) |
| D-23 | Observación de paso | `procedimiento_pasos.observacion` | Panel | Ficha del procedimiento | Ídem D-22 | Sin plazo | No — texto libre | |

### 2.C — El funcionario municipal (dato laboral del propio municipio)

| # | Dato | Tabla.columna | Quién escribe | Quién lee | Base de licitud | Plazo | Cifrado | Notas |
|---|---|---|---|---|---|---|---|---|
| D-24 | Nombre y correo del funcionario | `users.name`, `users.email` | Panel (Filament), alta manual | Toda la app | **no declarada** — el RAT no declara ninguna finalidad | **Sin plazo**: `users` no se purga nunca | No | |
| D-25 | Domicilio del funcionario | `users.direccion` | `app/Filament/Resources/UserResource.php` | Panel | **no declarada** | Sin plazo | No | `string(255)`. No está en las columnas que el sistema usa operativamente |
| D-26 | Ubicación declarada por el funcionario | `users.latitud`, `users.longitud` | `app/Filament/Resources/UserResource.php` | Panel | **no declarada** | Sin plazo | No | `string(255)` |
| D-27 | Secreto TOTP | `users.app_authentication_secret` | `app/Models/User.php:339` (cast) | MFA | **no declarada** | Sin plazo | **Sí (nativo, `encrypted`)** | |
| D-28 | Chat de Telegram | `users.telegram_chat_id` | **nadie**: la columna existe (`2026_11_16_000001_agregar_telegram_chat_id_a_users.php:26`) y no hay ni un uso en `app/` | nadie | **no declarada** | Sin plazo | **No — el docblock promete AES-256-GCM y no hay cast** | **Hueco H-05**. Hay que verificar si el cifrado ocurre en el servicio que lo consume |
| D-29 | IP y agente del navegador en sesión | `sessions.ip_address`, `sessions.user_agent` | Laravel (`SESSION_DRIVER=database`, `.env.example:141`) | Nadie (salvo el soporte); quedan en la base | **no declarada** | **Sin plazo: `session:prune` NO está agendado** | **No — IP en claro** | **Hueco H-04**. `SESSION_ENCRYPT=false` (`.env.example:143`), así que `sessions.payload` tampoco va cifrado |
| D-30 | Token de sesión | `sessions.payload` | Laravel | Laravel | **no declarada** | Sin plazo | No | |
| D-31 | Rastro GPS del funcionario | `posiciones_vehiculo.latitud`, `.longitud`, `.user_id`, `.bateria`, `.precision_m`, `.registrado_en` | App de terreno (API de patrullero) | Sala (mapa, dotación), geocerca | **Declarada como dato personal de un trabajador municipal** en `config/despacho.php:305-313`; la base legal no está escrita | **30 d** (`DESPACHO_RASTRO_DIAS`) — **decidido y documentado** | No | Lo poda `vehiculos:purgar-rastro` (`app/Console/Commands/PurgarRastroVehiculos.php:51-54`) |
| D-32 | Última posición conocida del vehículo | `vehiculos.ultima_lat`, `.ultima_lng`, `.ultima_bateria` | App de terreno | Sala | Ídem D-31 | **Sin plazo** (no lo cubre ninguna purga) | No | **Hueco H-12** |
| D-33 | Posición del funcionario en tabla legacy | `patrullas.ultima_lat`, `.ultima_lng`, `patrullas.user_id` | Legacy (la migración `2026_07_30_200000` migró los datos a `vehiculos`/`turnos` pero **no borra la tabla**) | Nadie | Ídem D-31 | **Sin plazo** | No | **Hueco H-12** |
| D-34 | Observaciones de turno y ronda | `turnos.observaciones`, `rondas.observaciones` | Panel | Sala, panel | **no declarada** | Sin plazo | No — texto libre | |
| D-35 | Nota de traspaso de turno | `notas_de_novedades.contenido` | Consola (sala) | Sala | **no declarada** | **90 d** en base (`config/consola.php:30`) + **37 d de respaldos = hasta 127 d** (punto 12) | **Sí** (`app/Models/NotaDeNovedades.php:44`) | El punto 12 lo declara como cifrado desde el 2026-09-28. La bitácora `sala-novedades` registra quién publicó y cuándo, **nunca el texto** |
| D-36 | Dispositivo de terreno (qué aparato entra a la app) | `dispositivos_de_terreno.identificador_hash`, `.etiqueta`, `.version_de_la_app`, `.primer_uso_en`, `.ultimo_uso_en`, `.revocado_en` | `app/Http/Controllers/Api/HuellaInscripcionController.php:191,229-250`; `app/Filament/Resources/UserResource.php:558` | Panel (Filament), control de revocación | **no declarada** (punto 14.1: "también es dato personal") | **Apagada**: `TELEFONOS_DE_TERRENO_CONSERVAR_DIAS` sin valor (`config/trazabilidad.php:24`). Los **revocados nunca se borran** (decisión fija) | `identificador_hash` = SHA-256; `etiqueta` = texto libre | **Hueco H-09** |
| D-37 | Credencial de huella (par del Smartphone) | `credenciales_de_huella.identificador`, `.clave_publica`, `.huella_de_clave`, `.nivel`, `.inscrita_en`, `.ultimo_uso_en`, `.vence_en` | `app/Http/Controllers/Api/HuellaInscripcionController.php:250` | `app/Http/Controllers/Api/HuellaIngresoController.php:131-197` | **no declarada** | Sin plazo (se borra al revocar el token o el dispositivo: `app/Support/Terreno/Huella/CredencialesDeHuella.php:129-130`) | No (clave pública, no biometría) | **El servidor NO trata datos biométricos**: el aparato comprueba la huella y al servidor llega la clave pública. Punto 14.1 |
| D-38 | Token de API de terreno | `personal_access_tokens.token`, `.dispositivo_de_terreno_id`, `.credencial_de_huella_id`, `.segundo_factor_en` | Login de terreno | Autenticación | **no declarada** | **7 d** tras vencer (`sanctum:prune-expired --hours=168`, `routes/console.php:139`) | Hash SHA-256 (Laravel) | `token` nunca en claro |
| D-39 | Credencial WebAuthn (passkey) | `passkeys.name`, `.credential_id`, `.data` | Panel de usuario | Autenticación | **no declarada** | Sin plazo | No (`data` es la clave pública) | |
| D-40 | MFA del funcionario | `mfa_recovery_codes.code_hash`, `mfa_dispositivos_confiables.hash`, `.etiqueta`, `mfa_canales_confirmados.huella_destino`, `.base_licitud`, `.version_consentimiento`, `mfa_settings.actualizado_por` | `app/Http/Controllers/` y panel | Autenticación | **no declarada** (`base_licitud` es la del *canal*, no la del tratamiento) | Sin plazo | Hash / HMAC | `mfa_canales_confirmados.base_licitud` y `.version_consentimiento` son la **prueba del consentimiento** del canal MFA |

### 2.D — El canal PWA del vecino

| # | Dato | Tabla.columna | Quién escribe | Quién lee | Base de licitud | Plazo | Cifrado | Notas |
|---|---|---|---|---|---|---|---|---|
| D-41 | Token de dispositivo del vecino | `vecino_dispositivos.token_hash` | `app/Models/VecinoDispositivo.php:215-227` (`emitirORotar`) | Toda la PWA | **BORRADOR** — el punto 11.1 propone que el acto de vincular sea el consentimiento | **90 d** sin uso (`config/vecino.php:28`, literal en config, sin env) | HMAC-SHA256 (`app/Support/Vecino/TokenDeDispositivo`) | Token de 256 bits; **nunca se guarda el token**, sólo su HMAC |
| D-42 | Vínculo teléfono ↔ aviso | `vecino_dispositivo_incidente.dispositivo_id`, `.incidente_id`, `.vinculado_en`, `.via` | `VecinoDispositivo::vincular()` (`app/Models/VecinoDispositivo.php:77`) | PWA, sala | Ídem D-41 | **180 d** tras el cierre del incidente (`despacho.denuncia_conservacion_dias`) | No | Tope de 3 teléfonos por aviso (`config/vecino.php:48`) |
| D-43 | Suscripción push del vecino | `vecino_suscripciones_push.endpoint`, `.endpoint_hash`, `.clave_p256dh`, `.clave_auth`, `.host`, `.version_aviso`, `.consentido_en` | `app/Http/Controllers/Vecino/PushController.php` | PWA | **BORRADOR** — consentimiento explícito y separado (punto 11.2) | **Cascada** con el dispositivo (90 d): `foreignId('dispositivo_id')->unique()->constrained(...)->cascadeOnDelete()` (`2026_09_24_303000:22`) | `endpoint`, `clave_p256dh`, `clave_auth`: **Sí** (`app/Models/SuscripcionPush.php:42-44`); `endpoint_hash`: HMAC | `version_aviso` + `consentido_en` = prueba de qué texto aceptó. El `endpoint` sólo se acepta si su host está en la lista blanca (`config/vecino.php:74-83`): el fabricante del navegador, no un proveedor del municipio |
| D-44 | Enlace mágico | `vecino_enlaces_magicos.token_hash`, `.correo_indice`, `.vence_en`, `.usado_en` | `app/Services/Vecino/ServicioDeEnlaceMagico.php:63-73` | PWA | **BORRADOR** (punto 11.4) | **1 d** tras vencer (`PurgarDatosDelVecino.php:50,68`); el token vence en 15 min (`config/vecino.php:35`) | HMAC | Un solo uso |
| D-45 | Respuesta al cierre del aviso | `respuestas_del_vecino.respuesta`, `.calificacion`, `.comentario`, `.quiere_felicitar`, `.ip_hash`, `.editable_hasta`, `.moderacion`, `.moderado_por_user_id` | `app/Http/Controllers/Vecino/RespuestaAlCierreController.php` | Jefatura (`app/Filament/Widgets/SatisfaccionDelVecino.php`), panel | **BORRADOR** — participación voluntaria (punto 11.3) | La fila vive lo que el incidente; a los **180 d** la purga **anula** `comentario` e `ip_hash` (no borra la fila) para conservar el agregado (`PurgarDatosDelVecino.php:52-54,70`) | `comentario`: **Sí** (`app/Models/RespuestaDelVecino.php:53`); `ip_hash`: HMAC | Editable por el vecino 7 días (`config/vecino.php:39`) |
| D-46 | Baja del correo en el canal | `vecino_bajas_correo.correo_indice` | `app/Http/Controllers/Vecino/BajaDeCorreoController.php` | nobody (lista de exclusión) | **BORRADOR** | **Sin plazo** — ninguna purga la toca | HMAC (`IndiceDeCorreo`) | **Hueco H-11** |
| D-47 | Código de comprobante | `codigos_de_consulta.hash`, `.canal` | `app/Services/Publico/EmisorDeCodigoDeConsulta.php` | Consulta pública del folio | `atencion_despacho` (mismo acto) | **180 d** (se borran con la anonimización: `AnonimizarDenunciantes.php:143-145`) | HMAC + UNIQUE (`2026_11_30_120000:26`) | Canje: `config/consulta.php:17` = 90 días desde el corte |
| D-48 | Enlace de ubicación de un solo uso | `enlaces_ubicacion.token_hash`, `.ip_hash`, `.expira_en`, `.usado_en`, `.creado_por_user_id` | `app/Services/Ubicacion/GestorEnlacesUbicacion.php:50` | Operador que lo pide | `atencion_despacho` (el punto 19 del enum lo describe **dentro** de `atencion_despacho`) | Vencidos no usados: **30 d** hardcodeado (`AnonimizarDenunciantes.php:163`); los usados, con la anonimización | HMAC | Token de un solo uso, 15 min (`config/despacho.php:273`) |
| D-49 | Registro de avisos al vecino | `registro_avisos_vecino.incidente_id`, `.canal`, `.momento`, `.resultado` | `app/Models/RegistroDeAvisoAlVecino.php` | Panel | `atencion_despacho` | **12 meses** (`config/vecino.php:61`) | — | **Sin datos personales por diseño** (canal, momento, resultado) |

### 2.E — La evidencia (fotos, audio, capturas)

| # | Dato | Tabla.columna | Quién escribe | Quién lee | Base de licitud | Plazo | Cifrado | Notas |
|---|---|---|---|---|---|---|---|---|
| D-50 | Foto de cierre de incidente | `incidentes.foto_cierre_path`, `.foto_cierre_sha256` | App de terreno (`/resolver`) | Ficha del incidente | `atencion_despacho` (evidencia de una actuación) | **180 d** (`config/despacho.php:495-502`, `CARPETA_INCIDENTES`) | El **archivo no va cifrado** (disco `privado`, `config/filesystems.php:40-46`); el binario se re-codifica sin EXIF (`app/Services/Terreno/FotoDeTerreno.php:321`) | Baja de 365 a 180 días en el punto 10 |
| D-51 | Fotos del procedimiento | `procedimiento_fotos.ruta`, `.sha256`, `.capturado_en`, `.descripcion`, `.latitud`, `.longitud`, `.patente_leida`, `.patente_confianza`, `.patente_confirmada`, `.ruta_difuminada`, `.caras_difuminadas`, `.tomada_por_user_id` | App de terreno | Ficha del procedimiento | `atencion_despacho` | **180 d** (`CARPETA_PROCEDIMIENTOS`) | Archivo no cifrado; `descripcion` y `patente_*` en claro | **Sube de 30 a 180 días** (punto 10) — es lo que Jurídica tiene que confirmar. La `patente_confirmada` está indexada (`2026_11_24_120100`) |
| D-52 | Fotos del vecino | `incidente_fotos.ruta`, `.sha256`, `.origen`, `.como_llego`, `.ruta_difuminada`, `.caras_difuminadas`, `.subida_por_user_id` | `RegistroDeDenunciaCiudadana.php:111`; `app/Jobs/DifuminarFotoDeIncidente` | Ficha del incidente | `atencion_despacho` | **180 d** (`CARPETA_ADJUNTAS`) | Archivo no cifrado; `como_llego` es texto libre | `ruta_difuminada` es la copia con las caras difuminadas (servicio de visión) |
| D-53 | Fotos del odómetro | `turno_vehiculos.foto_apertura_path`, `.foto_apertura_lat`, `.foto_apertura_lng`, `.foto_cierre_path`, `.foto_cierre_lat`, `.foto_cierre_lng`, `.foto_cierre_sha256` | App de terreno (apertura/cierre de turno) | Detalle del turno | **Administración** (control de combustible) — **no es la misma base que la evidencia de una actuación** (punto 6) | **365 d** (`CARPETA_ODOMETROS`) | Archivo no cifrado | **La foto del odómetro lleva la coordenada dentro**, que sobrevive al plazo del rastro GPS (punto 6: "decisión distinta, hay que tomarla explícitamente") |
| D-54 | Captura del NVR (cámara) | `capturas_de_camara.ruta`, `.sha256`, `.camara`, `.canal`, `.codigo_evento`, `.capturado_en`, `.bytes`, `.purgado_en` | API de cámaras (`app/Http/Controllers/Api/CamaraController.php`) | Ficha del incidente | `atencion_despacho` | **7 d** (descartada) / **180 d** (confirmada) (`config/despacho.php:573-576`) | Archivo no cifrado | La fila **no se borra** al purgar el archivo: queda `ruta`=NULL + `purgado_en` (registro de borrado) |
| D-55 | Audio de intervención | `audios_de_terreno.ruta`, `.sha256`, `.grabacion_id`, `.tipo`, `.duracion_ms`, `.capturado_en`, `.retenido_hasta`, `.retenido_motivo`, `.destino`, `.interrumpido`, `.motivo_interrupcion` | App de terreno | Ficha del incidente | **No declarada**: el interruptor `grabacion-de-terreno` está **apagado** y el punto 7 deja las ocho decisiones abiertas | **180 d PROPUESTA** (`config/despacho.php:527-530`, `CARPETA_AUDIOS`); **dictados 1 d** | **Sí — el archivo va cifrado en disco** con `Crypt::encryptString` y prefijo (`app/Services/Terreno/AudioDeTerreno.php:115-142`) | El marco legal (`docs/superpowers/analisis/2026-09-21-marco-legal-grabacion-audio.md`) lo analiza; la base legal «está en la ley, no en una interpretación», pero **el acto administrativo no está hecho**. La fila sobrevive al archivo (sello de borrado) |
| D-56 | Transcripción del audio | `transcripciones.texto`, `.modelo`, `.version_motor`, `.idioma`, `.confianza_media`, `.ultimo_error` | `app/Jobs/TranscribirAudioDeTerreno.php` (envía el audio a `config('transcriptor.url')`) | Ficha | Ídem D-55 | 180 d PROPUESTA (se anula a NULL con la purga del audio: `PurgarRastroVehiculos.php:189`) | **Sí** (`app/Models/Transcripcion.php:74`) | El **audio sale del municipio** hacia el servicio de transcripción: es un tratamiento con destinatario. **Hueco H-13** |

### 2.F — El módulo de privacidad (paquete compartido, no este repo)

| # | Dato | Tabla.columna | Quién escribe | Quién lee | Base de licitud | Plazo | Cifrado | Notas |
|---|---|---|---|---|---|---|---|---|
| D-57 | Detalle de la solicitud ARCOP | `privacidad_solicitudes.detalle` | `Muni\Shared\Privacidad\Modelos\Solicitud` | Panel ARCOP | El ARCOP es el ejercicio de derechos: la base es la ley (21.719 el 15-10-2027; hoy 19.628) | Sin plazo: **el módulo es append-only, no hay ningún `DELETE`** | **Sí** (`CifradoCast`, que **truena** si el MAC no valida) | |
| D-58 | Fundamento de la resolución | `privacidad_solicitudes.fundamento_resolucion` | Quien resuelve (panel) | Panel | Ídem D-57 | Sin plazo | **Sí** (`CifradoCast`) | |
| D-59 | Evidencia de identidad | `privacidad_solicitudes.verificacion_identidad` (JSON) | `app/Privacidad/VerificacionPresencialCedula.php:51`; `app/Filament/Pages/AcreditarEdadArcop.php` | Panel | Ídem D-57 | Sin plazo | **Sí** (`CifradoCast:array`) | **Desde el 2026-12-05 ya NO guarda el hash del RUN** (punto 15): queda `coincide_con_documento_registrado` + el funcionario que acreditó. El tipo de documento lo valida el servidor contra enum (punto 16) |
| D-60 | Bitácora de evidencia | `privacidad_bitacora.datos` (JSON), `.evento`, `.titular_*`, `.user_id`, `.ocurrido_en` | `Muni\Shared\Privacidad\BitacoraEnBaseDeDatos::registrar()` | Panel de auditoría | La evidencia de un acto de tratamiento: base legal del registro | **Sin plazo** — **append-only con trigger `BEFORE UPDATE`** | **NO — JSON en claro** | **Hueco H-07**: es donde quedó el residuo del RUN entre el 24-08 y el 04-12 (punto 19) y donde no se puede borrar nada. El guardián `RunEnLaBitacora` (paquete 1.27.3) ya impide que vuelva a entrar un RUN |
| D-61 | Consentimientos y bloqueos | `privacidad_consentimientos.*`, `privacidad_bloqueos.motivo`, `.levantado_motivo` | Módulo del paquete | Panel | Cada consentimiento tiene su `medio` y su `version_texto` | Sin plazo | `motivo`/`levantado_motivo`: **Sí**; `ip_hash`: **sha256 pelado, no cifrado** | `privacidad_consentimientos.ip_hash` usa `hash('sha256', $ip)` a secas (paquete, `Consentimientos.php:112`) |

---

## 3. Los plazos que no son de datos personales (seguridad, auditoría, operación)

Estos plazos no son «conservación de datos de personas» en el sentido del RAT, pero **sí son conservaciones de información que la ley y la seguridad municipal miden**, y por eso se declaran aparte. Todos están implementados y **funcionan**; los que están apagados lo están a propósito.

| # | Qué | Dónde | Plazo | Mecanismo | Estado |
|---|---|---|---|---|---|
| S-01 | **Bitácora de auditoría general** (`activity_log`, todos los canales) | `activity_log` | **365 d** | `activitylog:clean --force` diario 00:45 (`routes/console.php:155`); techo del paquete `spatie/laravel-activitylog` (`delete_records_older_than_days` = 365) | Activo. **Su columna `properties` (JSON sin cifrar) puede llevar datos personales copiados**: ver H-08 y H-16 |
| S-02 | **Bitácora del canal `vecino`** | `activity_log`, canal `vecino` | **180 d** (sigue `despacho.denuncia_conservacion_dias`) | `activitylog:clean vecino --days=<vecino.bitacora_dias> --force` diario 01:25 (`routes/console.php:266`); `config/vecino.php:56` | Activo; **a ratificar por Jurídica** |
| S-03 | **Registro de lecturas de fichas** (quién abrió qué incidente, desde qué pantalla) | `activity_log`, canal `lecturas` (`app/Support/Trazabilidad/RegistroDeLecturas.php:39`) | **Techo 365 d** (por S-01). Plazo propio: **apagado** | `lecturas:purgar` diario 00:50 (`routes/console.php:180`); `LECTURAS_CONSERVAR_DIAS` sin valor (`config/trazabilidad.php:21`) | **Apagado** — falta la base de licitud y el plazo (punto 14) |
| S-04 | **Bitácora de privacidad** (evidencia de las solicitudes ARCOP) | `privacidad_bitacora` | **Sin plazo** | Trigger `BEFORE UPDATE` que impide alterar el hecho (`InmutabilidadEnBaseDeDatos.php:165-166`) | Append-only. **Nunca se purga** |
| S-05 | **Registro del vigilante de tareas** | `monitored_scheduled_task_log_items` | **30 d** | `model:prune --model=MonitoredScheduledTaskLogItem` diario 02:00 (`routes/console.php:403`); `config/schedule-monitor.php:16` | Activo |
| S-06 | **Historial de comprobaciones de salud** | `health_check_result_history_items` | **5 d** | `model:prune --model=HealthCheckResultHistoryItem` diario 02:10 (`routes/console.php:424`); `config/health.php:18` | Activo. **Nota**: la configuración promete 5 días y hasta hace poco nadie lo podaba (la tabla llegó a 758.000 filas / 129 MB) |
| S-07 | **Trabajos fallidos de cola** | `failed_jobs.payload`, `.exception` | **30 d** | `queue:prune-failed --hours=720` diario (`routes/console.php:217`) | Activo. El `payload` serializa el trabajo completo: **puede arrastrar modelos con PII** (Hueco H-14) |
| S-08 | **Tokens de API vencidos** | `personal_access_tokens` | **7 d** tras vencer | `sanctum:prune-expired --hours=168` diario (`routes/console.php:139`) | Activo |
| S-09 | **Notificaciones internas** | `notifications.data` | **90 d** | `avisos:purgar` diario 00:15 (`routes/console.php:96`); `config/avisos.php:131` | Activo |
| S-10 | **Registro de avisos al vecino** | `registro_avisos_vecino` | **12 meses** | `model:prune` diario 02:10 (`routes/console.php:437`); `config/vecino.php:61` | Activo |
| S-11 | **Entregas del reporte diario** | `entregas_reporte_diario.destinatario_hash` | **90 d** | `model:prune` diario 02:20 (`routes/console.php:484`); `App\Models\EntregaDelReporteDiario::DIAS_DE_CONSERVACION` | Activo |
| S-12 | **Respaldo de la base** | dumps `.sql` de `spatie/laravel-backup` | **37 d** = 7 (`keep_all_backups_for_days`) + 30 (`keep_daily_backups_for_days`), **sumados** | `backup:clean` diario 01:00 (`routes/console.php:19`); `config/backup.php:365,372` | Activo. **El dump no excluye ninguna tabla**: contiene el RUT en claro (D-03), las IP de sesión (D-29) y los índices HMAC. El respaldo va cifrado (`BACKUP_ARCHIVE_PASSWORD`) |
| S-13 | **Caché y sesiones web** | `cache`, `cache_locks`, `sessions` | **Sin plazo** | `cache:prune` y `session:prune` **no están agendados** | **Hueco H-04** (para `sessions`) |
| S-14 | **Cola de trabajos** | `jobs`, `job_batches` | **Sin plazo** | Sólo se poda `failed_jobs` (S-07): `queue:prune` y `queue:prune-batches` no están agendados | Hueco menor |

**El punto que hay que declarar y hoy no está declarado:** el **plazo efectivo** de cualquier dato purgado es *plazo de base + 37 días de respaldo* (punto 12 del registro de decisiones). El RAT tiene que decir «90 días y hasta 127 contando respaldos», no «90 días».

---

## 4. Las finalidades que el RAT debe declarar

### 4.1 Lo que el código declara hoy (sólo si el municipio abre la puerta)

`Database\Seeders\FinalidadesPrivacidadSeeder` siembra **dos** finalidades, y **sólo** si `config('privacidad.rat_aprobado')` es verdadero — es decir, si `PRIVACIDAD_RAT_APROBADO=1` está en el `.env` de la isla (`config/privacidad.php:163`). Hoy está vacía: **no se siembra ninguna**.

| Código | Nombre | Base de licitud | Norma habilitante | Plazo | Categorías | Encargado | Accesoria |
|---|---|---|---|---|---|---|---|
| `atencion_despacho` | Recepción y despacho de avisos de seguridad pública | `funcion_legal` | Ley N° 18.695, LOC de Municipalidades, art. 4 letra j) (mod. Ley N° 21.802) | **6 meses** — PROVISORIO (es el 180 d de `despacho.denuncia_conservacion_dias` expresado en meses). Efecto buscado: mientras corra, **impide toda supresión a petición** sobre esta finalidad | Identificación, Contacto | Maestro de Personas (sólo en `sincronizacion_maestro`) | No |
| `sincronizacion_maestro` | Sincronización con el maestro de personas | `funcion_legal` | Ley N° 18.695, LOC de Municipalidades, art. 4 letra c) | **Ninguno declarado** — a propósito: «no conserva a nadie por sí sola» | Identificación, Contacto | **Maestro de Personas** (rol `encargado`) — **sin contrato firmado en archivo** (`contrato_path` = null, a propósito) | No |

Fuente: `app/Privacidad/FinalidadDelSistema.php:40,43` (los dos `case`) y `database/seeders/FinalidadesPrivacidadSeeder.php:110-160` (los valores exactos).

**Lo que el código NO declara, y que el RAT debería** (fuente: `app/Privacidad/FinalidadDelSistema.php:17-25`, que lo dice explícitamente — el enum es deliberadamente corto porque el repo sólo sabe mapear dos):

- **No hay finalidad de «comunicaciones»**: este sistema no manda correos ni SMS al denunciante (verificado: `grep "::notify(" app/` no devuelve nada sobre `Persona`). El correo al vecino (D-09) entra en `atencion_despacho`.
- **La geocodificación de la dirección** queda descrita **dentro** de `atencion_despacho`, no como finalidad propia.
- **El write-through al maestro** (`SincronizarPersonaAlMaestro`, que se dispara desde el observador `Persona::saved` en `AppServiceProvider.php:1102`) es la segunda y última finalidad.
- El candado de cese (`App\Privacidad\CeseDeTratamiento::queCesa()`, líneas 71-80) dice exactamente qué cesa y qué no: **sólo deja de empujar al maestro**; **no** oculta al denunciante en la ficha, **no** borra nada, **no** afecta el historial de avisos.

### 4.2 Las finalidades que el sistema HACE hoy y el RAT todavía no declara

Estas no están en el enum ni en el seeder. El RAT que se firme tiene que cubrirlas o el municipio tiene que declarar por escrito que no son finalidades (lo que no es defendible: el sistema las trata).

| # | Actividad de tratamiento | Base de licitud (estado) | Plazo (estado) | Dónde está |
|---|---|---|---|---|
| F-01 | **Seguimiento del aviso desde un teléfono sin cuenta** (PWA del vecino) | **BORRADOR** — se propone que el acto de vincular (folio + RUT completo) sea el consentimiento. Jurídica debe confirmar si alcanza o hace falta casilla aparte | 90 d sin uso (teléfono); el vínculo con el aviso, 180 d tras el cierre | Punto 11.1; D-41, D-42 |
| F-02 | **Avisos push al vecino** | **BORRADOR** — consentimiento explícito y **separado**, revocable | Cascada del dispositivo (90 d) | Punto 11.2; D-43 |
| F-03 | **Respuesta y felicitación al cierre** | **BORRADOR** — participación voluntaria | La fila vive con el incidente; a los 180 d se anulan `comentario` e `ip_hash` | Punto 11.3; D-45 |
| F-04 | **Aviso por correo al vecino** (casilla del formulario de denuncia) | **Consentimiento explícito** del propio vecino (casilla marcada) — es lo único que hoy se declara de esta finalidad | 180 d (el mismo del teléfono y el RUT, sin plazo propio a propósito) | Punto 8; D-09 |
| F-05 | **Grabación de audio por intervención** | **No declarada.** El marco legal dice que la base legal «está en la ley» (art. 161-A CP y Ley 21.802), pero **falta el acto administrativo** | 180 d **propuesta** (misma que Ley 21.802); interruptor `grabacion-de-terreno` **apagado** | Punto 7; D-55, D-56 |
| F-06 | **Registro de lecturas de fichas** (la conducta de quien mira: el sujeto es el **funcionario**) | **No declarada** — el punto 14 lo pregunta sin respuesta | **Apagado** (`LECTURAS_CONSERVAR_DIAS` sin valor); techo 365 d por la bitácora general | Punto 14; S-03 |
| F-07 | **Teléfonos de terreno** (qué aparato entró con qué cuenta) | **No declarada** | **Apagado**; los revocados nunca se borran | Punto 14.1; D-36 |
| F-08 | **Nota de traspaso de turno** (texto libre del operador) | **No declarada** | 90 d en base, **hasta 127 d** contando respaldos | Punto 12; D-35 |
| F-09 | **Presencia en la sala de operaciones** | **No aplica**: no se persiste. La presencia (nombre y rol del funcionario conectado) existe mientras el navegador está abierto y desaparece al cerrarse | Sin plazo porque no hay conservación | Punto 9 |
| F-10 | **Rastro GPS del funcionario** | Declarado en el `config` como dato personal de un trabajador municipal (`config/despacho.php:305-313`), pero **la base legal no está escrita** | **30 d**, plazo decidido y documentado | D-31 |

**Total: el RAT debe declarar 2 finalidades hoy declaradas en código + 8 más que el sistema ya ejecuta (F-01 a F-08) = 10 finalidades.** F-09 y F-10 son los bordes: F-09 no es un tratamiento persistente; F-10 tiene plazo pero no base escrita.

### 4.3 Lo que además tiene que ir en el RAT y no está en ninguna parte

- **Responsable del tratamiento**: quién es formalmente (la Municipalidad completa o la Dirección de Seguridad Pública). Sin eso, el aviso de privacidad del formulario de denuncia está incompleto (punto 2).
- **Delegado de protección de datos**: `PRIVACIDAD_DELEGADO` está vacía; tiene que ser **una persona con nombre y cargo**, no un buzón (punto 18).
- **Encargados**: el Maestro de Personas (falta contrato firmado) y, pendiente de decidir, el fabricante del navegador para el push (punto 11.2) y el transcriptor/vision (Hueco H-13).
- **Destinatarios**: el servicio de push (Google/Mozilla/Apple/Microsoft), el transcriptor, el visionador, Nominatim.
- **Transferencias internacionales**: los servicios de push son todos enquistados en empresas de EE. UU.; el punto 11.2 lo deja abierto.
- **Plazos efectivos** con los 37 días de respaldo.
- **La ley que rige hoy** (19.628) y la que va a regir (21.719, el 15-10-2027) — punto 21.

---

## 5. Los huecos: lo que el municipio tiene que decidir

Ordenados por lo que aprieta. La columna «Dueño» es la que el propio registro de decisiones asigna; donde el registro no cubre el punto, es una propuesta de este catálogo y hay que validarla.

### 5.1 Huecos ya registrados por el municipio (puntos del registro de decisiones)

| # | Hueco | Qué hay que decidir | Dueño | Doc |
|---|---|---|---|---|
| H-A | **El RAT no declara nada** | Firmar los cuatro campos del borrador; poner `PRIVACIDAD_RAT_APROBADO=1` y `PRIVACIDAD_DELEGADO` en el `.env` de la isla; redesplegar | César con Asesoría Jurídica | Punto 18 |
| H-B | **El delegado no está designado** | Nombre y cargo de una persona | Secretaría Municipal / Dirección de Seguridad Pública | Punto 18 |
| H-C | **El contrato con el encargado (Maestro de Personas) no existe** | Firmar contrato; la fecha queda en blanco a propósito hasta entonces | Secretaría Municipal | Punto 18 |
| H-D | **El plazo de la identidad del denunciante (180 d) es provisorio** | El plazo real (¿por tipo de hecho? ¿prescripción? ¿estadística?) | Secretaría Municipal / Jurídica con la Dirección | Punto 1 |
| H-E | **El plazo de las fotos de evidencia (180 d) es una propuesta** | Confirmar o corregir los tres números (180 incidente/procedimiento, 365 odómetro) | Dirección de Seguridad Pública con Jurídica | Puntos 6 y 10 |
| H-F | **El aviso de privacidad del formulario no cita responsable ni base legal** | Redacción legal | Asesoría Jurídica con la Dirección | Punto 2 |
| H-G | **El buzón ARCOP puede no tener quién lo lea** | Quién queda responsable de contestarlo | Administración municipal / Dirección | Punto 3 |
| H-H | **El RUT sigue siendo obligatorio en toda denuncia** | Si debe ser obligatorio sólo en los avisos que necesitan identificar a alguien (minimización) | Dirección de Seguridad Pública con Jurídica | Punto 4 |
| H-I | **El alcance del cese frente a la excepción de seguridad pública** | Cuánto puede ceder una oposición o supresión sobre un incidente ya despachado | Asesoría Jurídica con la Dirección | Punto 5 |
| H-J | **La base de licitud de la geocodificación a Nominatim no está fijada** | Si el interés legítimo o la base contractual alcanzan para mandar la dirección de un vecino a un tercero; y si conviene un geocodificador propio | Asesoría Jurídica + Dirección | Punto 8 (adenda) |
| H-K | **La relación con el fabricante del navegador (push)**: ¿acuerdo de encargo o no? | Decidirlo | Asesoría Jurídica | Punto 11.2 |
| H-L | **El registro de lecturas de fichas**: base, plazo, acceso y aviso al funcionario | Las cinco preguntas del punto 14 | Dirección con Jurídica; Secretaría para la base | Punto 14 |
| H-M | **Los teléfonos de terreno**: base, plazo y qué pasa con los revocados | Las tres preguntas del punto 14.1 | Dirección con Jurídica | Punto 14.1 |
| H-N | **El residuo histórico del RUN en `privacidad_bitacora`** (24-08 a 04-12), y cómo medir el de `atencionvecino` | Decidir la remediación (acto con Jurídica, no un commit) y el alcance de la medición | Dirección con Jurídica | Punto 19 |
| H-O | **El cifrado en reposo del RUT en las tablas de gestión** | Decidirlo y resolver el índice y las búsquedas por RUT | Dirección con Jurídica + equipo técnico de `control-acceso-graneros` | Punto 20 |
| H-P | **El riesgo residual de la ventana de anonimización** (dos límites declarados: un solo evento en el día, y una ventana de milisegundos) | Asumirlo o pedir un cambio al paquete | Dirección con Jurídica | Punto 17 |
| H-Q | **No hay evaluación de impacto (EIPD)** | Quién la escribe y para cuándo, con la 21.719 entrando en vigor el 15-10-2027 | César, con Jurídica | Punto 21 |

### 5.2 Huecos que este catálogo agrega (no estaban en el registro de decisiones)

| # | Hueco | Detalle | Dueño (propuesto) |
|---|---|---|---|
| **H-01** | **El RUT en claro en `personas`** | `personas.nro_documento` (UNIQUE) y `personas.nro_documento_norm` (indexada) guardan el RUT **completo en claro**, con nombre y teléfono cifrados al lado. La decisión es deliberada y documentada (`2026_08_17_210000:32-40`), pero el RAT tiene que **declarar que ese dato no está cifrado** y decidir si se acepta. El punto 20 lo nombra pero lo manda al plano de «decidir el cifrado» sin mencionar que el espejo de personas es donde el RUT vive en claro en **este** sistema | Dirección con Jurídica (continuidad del punto 20) + equipo técnico |
| **H-02** | **El texto libre en claro** | Al menos 9 columnas de texto libre guardan datos que el sistema **no sabe** si son personales: `incidentes.descripcion` (D-14), `incidente_notas.nota` (D-21), `procedimientos.relato` (D-22), `procedimiento_pasos.observacion` (D-23), `turnos.observaciones` y `rondas.observaciones` (D-34), `infracciones.detalle`, `derivaciones.motivo`, `mantenciones_vehiculo.nota`, `correcciones_de_odometro.motivo`, `audios_de_terreno.retenido_motivo`, `incidente_fotos.como_llego`, `procedimiento_fotos.descripcion`. Una nota de turno puede contener «el vecino de Av. Central 500 volvió a llamar»: es un dato personal, no un dato de sistema. **No hay ninguna base declarada para ninguno de ellos** | Dirección con Jurídica |
| **H-03** | **`incidentes.direccion` nunca se purga** | La anonimización de los 180 días anonimiza *quién* denuncia pero **no la dirección**, y la dirección de un aviso de un vecino es su domicilio (`AnonimizarDenunciantes.php:123` lo dice: "dirección no se toca (otra decisión)"). El punto 5 (alcance del cese) no la menciona | Dirección con Jurídica |
| **H-04** | **`sessions` con IP en claro y sin purga** | `SESSION_DRIVER=database` (`.env.example:141`) y `SESSION_ENCRYPT=false` (`:143`). La tabla guarda `ip_address`, `user_agent` y el `payload` de sesión **sin cifrar**, y **`session:prune` no está agendado**: las sesiones web de los funcionarios se acumulan indefinidamente. Es la fuga más directa que no aparece en el registro de decisiones | Equipo técnico (configuración + agendado) + Jurídica (declaración) |
| **H-05** | **Columnas que la migración promete cifrar y el código no cifra** | (a) `users.telegram_chat_id`: el docblock de `2026_11_16_000001:7-13` dice «cifrado con AES-256-GCM, no el número», pero `App\Models\User::casts()` **no declara cast** y no hay un solo uso en `app/`. (b) `personas.fecha_nacimiento`: **dato sensible** por la Ley 21.719, en claro, con **base de licitud y plazo sin declarar**. (c) `users.direccion` y `users.latitud/longitud`: en claro, sin plazo | Equipo técnico (a, c) + Dirección con Jurídica (b) |
| **H-06** | **Los HMAC de IP y de correo usan `APP_KEY`** | `incidentes.ip_hash` (D-11), `incidentes.reportante_correo_indice` (D-10), `respuestas_del_vecino.ip_hash` (D-45) y `enlaces_ubicacion.ip_hash` (D-48) usan `hash_hmac('sha256', …, config('app.key'))`. El RUT sí tiene clave dedicada y rotable (`INDICE_RUT_CLAVE`); estos cuatro no. Con `APP_KEY` filtrada, el espacio de IPs y de correos se fuerza bruta. `APP_KEY` es además la del cifrado AES: una sola clave para todo | Equipo técnico (clave dedicada por clase de dato) + Jurídica (riesgo residual) |
| **H-07** | **`privacidad_bitacora.datos` es JSON sin cifrar y append-only** | Es la evidencia legal del módulo, con trigger que impide el `UPDATE`. El punto 19 ya mide el residuo del RUN (0 en esta isla). Lo que falta es la **declaración** de que esta columna guarda datos en claro de forma irreversible, y el guardia `RunEnLaBitacora` sólo cubre el RUN — **no** el teléfono, el nombre ni el domicilio que alguien escribiera ahí | Dirección con Jurídica |
| **H-08** | **`activity_log.attribute_changes` nunca se escribe, pero `properties` sí, y en claro** | La migración `2026_11_14_090000` adoptó la columna que el propio `spatie/laravel-activitylog` 5.1.5 define en su modelo `Activity` (cast `collection`); el paquete sólo la llena si se llama `->withChanges([...])`, y **el repo no lo hace ni una vez** (verificado con grep sobre `app/`). El riesgo real no es esa columna: es **`properties`**, que sí se escribe en todas partes y **copia texto libre en claro**. Ver H-16 | Equipo técnico |
| **H-09** | **`vecino_bajas_correo.correo_indice` sin plazo** | Es el índice HMAC de los correos que se dieron de baja del canal. No lo borra ninguna purga. Es de tamaño pequeño, pero es un HMAC de correo de persona identificable | Equipo técnico + Dirección |
| **H-10** | **`PurgarLecturas.php:61` lee una clave de configuración que no existe** | `config('activitylog.clean_after_days')` no está en ningún config (el repo no tiene `config/activitylog.php`; el del paquete sólo trae `delete_records_older_than_days`). Devuelve `null` → `(int) null = 0` → el aviso «el plazo supera el de toda la bitácora» **nunca se muestra**. No borra de más (S-01 manda), pero es un candado que no candea | Equipo técnico |
| **H-11** | **`privacidad_solicitudes` no está protegida contra `UPDATE`/`DELETE`** | A diferencia de `privacidad_bitacora` y `privacidad_textos`, que sí tienen trigger `BEFORE UPDATE`, la tabla de solicitudes ARCOP **no tiene ninguno**, y es la que guarda la evidencia de identidad cifrada (D-59). El cifrado protege la confidencialidad, no la integridad | Equipo técnico + Jurídica |
| **H-12** | **Tablas legacy con ubicación de funcionarios y sin purga** | `patrullas.ultima_lat/ultima_lng/user_id` y `patrulla_turnos.user_id` (tablas de la migración `2026_07_29_172751/172753`) **nunca se borran**: los datos se migraron a `vehiculos`/`turnos` pero las tablas viejas siguen vivas y con su índice. `vehiculos.ultima_lat/lng` tampoco lo cubre ninguna purga. El rastro GPS tiene 30 días; estas no | Equipo técnico |
| **H-13** | **El audio sale del municipio hacia el transcriptor** | `app/Jobs/TranscribirAudioDeTerreno.php` manda el audio al servicio `config('transcriptor.url')`, y `DifuminarFotoDeIncidente` manda las fotos a `config('vision.url')`. No hay ningún destinatario declarado, ni contrato, ni base de licitud para esa transferencia. La transcripción resultante **se guarda cifrada** en `transcripciones.texto`, pero el audio que sale es **voz de terceros** | Dirección con Jurídica + equipo técnico (auditar qué sale y con qué protección) |
| **H-14** | **`failed_jobs.payload` puede arrastrar PII** | El `payload` serializa el trabajo completo; si un job llevaba un modelo con datos cifrados, al serializar **se descifran**. La purga es a 30 días (S-07), pero durante ese mes hay PII descifrada en una tabla sin cifrar | Equipo técnico |
| **H-15** | **`notas_de_novedades` es «append-only» sólo por convención** | La migración la documenta como «log de sólo insertar» (`2026_09_27_140000:14`) pero **no hay trigger**: nada impide un `UPDATE` o un `DELETE` por SQL. La bitácora de privacidad sí tiene trigger; esta no | Equipo técnico |
| **H-16** | **La bitácora de auditoría copia texto libre en claro, y el enmascaramiento es una lista de campos, no una regla** | `activity_log.properties` es JSON sin cifrar, se conserva **365 días** (S-01) y `activity_log` **no es append-only**. Dos escrituras copian texto libre del funcionario tal cual: `app/Http/Controllers/AudioPrivadoController.php:127-128` guarda el `motivo` y el **`destinatario`** de la entrega de una copia de audio de terreno (string libre de hasta 255 caracteres: puede ser un nombre, un correo o un teléfono), y `app/Filament/Resources/UserResource.php:1147` guarda el `motivo` de una revocación de acceso. El enmascaramiento que sí existe es **por lista de campos**: `app/Filament/Resources/Procedimientos/Pages/EditProcedimiento.php:101` enmascara con `[editado]` exactamente cuatro campos (`relato`, `direccion`, `latitud`, `longitud`) — hoy son los cuatro personales de `procedimientos`, pero **cualquier columna personal que se agregue a esa tabla entraría en claro a la bitácora** sin que nadie lo note. Lo bueno: `app/Filament/Resources/Incidentes/Pages/EditIncidente.php:302` anota sólo el **nombre** de las columnas cambiadas, nunca los valores | Equipo técnico (lista de campos → regla) + Dirección con Jurídica (declarar la copia de texto libre en la bitácora) |

### 5.3 Resumen de los huecos por dueño

| Dueño | Huecos |
|---|---|
| **Asesoría Jurídica + Dirección de Seguridad Pública** | H-A, H-D, H-E, H-F, H-H, H-I, H-J, H-K, H-N, H-P, H-Q, H-01, H-02, H-03, H-05(b), H-07, H-13 |
| **Secretaría Municipal / Dirección** | H-B, H-C, H-G, H-L (parcial), H-M (parcial) |
| **César** | H-A (firma), H-Q (encargo) |
| **Equipo técnico** | H-04 (con Jurídica), H-05(a,c), H-06, H-08, H-09, H-10, H-11 (con Jurídica), H-12, H-14, H-15, H-16 (con Jurídica) |

---

## Apéndice A — Consultas SQL de solo lectura para repetir la medición

Todas son `SELECT`. Ninguna escribe. Ejecutar contra la base de la isla con un usuario de sólo lectura. Devuelven **conteos y agregados**, nunca valores personales: el propósito es dimensionar, no extraer.

```sql
-- A.1  Incidentes con identidad del denunciante (cuántos quedan vivos)
SELECT
    COUNT(*)                                             AS incidentes,
    SUM(reportante_rut_norm IS NOT NULL)                 AS con_rut,
    SUM(reportante_telefono IS NOT NULL)                 AS con_telefono,
    SUM(reportante_correo IS NOT NULL)                   AS con_correo,
    SUM(reportado_por IS NOT NULL)                       AS con_nombre,
    SUM(ip_hash IS NOT NULL)                             AS con_ip_hash,
    SUM(persona_id IS NOT NULL)                          AS con_persona
FROM incidentes
WHERE deleted_at IS NULL;

-- A.2  Antigüedad de la identidad que el sistema conserva (¿cuánto falta para los 180 días?)
SELECT
    CASE
        WHEN resuelto_at IS NULL THEN 'sin_resolver'
        WHEN TIMESTAMPDIFF(DAY, resuelto_at, NOW()) <= 180 THEN 'dentro_de_plazo'
        ELSE 'fuera_de_plazo_pendiente_de_anonimizar'
    END                                                  AS estado,
    COUNT(*)                                             AS filas
FROM incidentes
WHERE deleted_at IS NULL
GROUP BY estado;

-- A.3  El espejo de personas: el RUT en claro (D-03) y su distribución
SELECT
    COUNT(*)                                             AS personas,
    SUM(nombres IS NOT NULL)                             AS con_nombres,
    SUM(apellidos IS NOT NULL)                           AS con_apellidos,
    SUM(telefono IS NOT NULL)                            AS con_telefono,
    SUM(fecha_nacimiento IS NOT NULL)                    AS con_fecha_nacimiento,
    SUM(nro_documento LIKE 'ANON-%')                     AS ya_anonimizadas
FROM personas
WHERE deleted_at IS NULL;

-- A.4  Texto libre: cuántas filas hay que revisar para detectar PII en claro
--      (NO devuelve el texto: sólo la cuenta y el promedio de longitud)
SELECT
    'incidentes.descripcion'                             AS columna,
    COUNT(*)                                             AS filas,
    ROUND(AVG(CHAR_LENGTH(descripcion)))                 AS largo_medio
FROM incidentes
UNION ALL
SELECT 'incidente_notas.nota', COUNT(*), ROUND(AVG(CHAR_LENGTH(nota))) FROM incidente_notas
UNION ALL
SELECT 'procedimientos.relato', COUNT(*), ROUND(AVG(CHAR_LENGTH(relato))) FROM procedimientos
UNION ALL
SELECT 'turnos.observaciones', COUNT(*), ROUND(AVG(CHAR_LENGTH(observaciones))) FROM turnos
UNION ALL
SELECT 'notas_de_novedades.contenido', COUNT(*), ROUND(AVG(CHAR_LENGTH(contenido))) FROM notas_de_novedades;

-- A.5  Detección de un RUT en texto libre (sugerencia de revisión, no extracción).
--      Devuelve sólo el id y el conteo de coincidencias: nunca el texto.
SELECT id, COUNT(*) AS coincidencias_rut
FROM incidente_notas
WHERE nota REGEXP '(^|[^0-9])[0-9]{1,2}[.]?[0-9]{3}[.]?[0-9]{3}[-]?[0-9]{1,2}([^0-9]|$)'
GROUP BY id
HAVING coincidencias_rut > 0
LIMIT 100;

-- A.6  Sesiones web: IP en claro y sin purga (H-04)
SELECT
    COUNT(*)                                             AS sesiones,
    COUNT(DISTINCT ip_address)                           AS ips_distintas,
    MIN(created_at)                                      AS mas_antigua,
    MAX(updated_at)                                      AS mas_reciente
FROM sessions;

-- A.7  ¿Cuánta sesión web sobrevive a 365 días?
SELECT COUNT(*) AS sesiones_mayores_a_365_dias
FROM sessions
WHERE created_at < (NOW() - INTERVAL 365 DAY);

-- A.8  Rastro GPS y su antigüedad frente al plazo de 30 días
SELECT
    COUNT(*)                                             AS lecturas,
    SUM(registrado_en < (NOW() - INTERVAL 30 DAY))       AS fuera_de_plazo,
    MIN(registrado_en)                                   AS mas_antigua
FROM posiciones_vehiculo;

-- A.9  Ubicación de funcionarios en tablas sin purga (H-12)
SELECT 'vehiculos' AS tabla, COUNT(*) AS filas_con_posicion
FROM vehiculos WHERE ultima_lat IS NOT NULL
UNION ALL
SELECT 'patrullas (legacy)', COUNT(*) FROM patrullas WHERE ultima_lat IS NOT NULL;

-- A.10  PWA del vecino: qué sobrevive y qué no
SELECT
    (SELECT COUNT(*) FROM vecino_dispositivos)                      AS dispositivos,
    (SELECT COUNT(*) FROM vecino_suscripciones_push)                AS suscripciones_push,
    (SELECT COUNT(*) FROM vecino_enlaces_magicos)                   AS enlaces_magicos,
    (SELECT COUNT(*) FROM vecino_bajas_correo)                      AS bajas_correo,
    (SELECT COUNT(*) FROM respuestas_del_vecino WHERE comentario IS NOT NULL) AS comentarios_vivos,
    (SELECT COUNT(*) FROM respuestas_del_vecino WHERE ip_hash IS NOT NULL)    AS con_ip_hash;

-- A.11  Suscripciones push: ¿coinciden con dispositivos vivos? (huérfanas = H-11)
SELECT COUNT(*) AS suscripciones_sin_dispositivo
FROM vecino_suscripciones_push s
LEFT JOIN vecino_dispositivos d ON d.id = s.dispositivo_id
WHERE d.id IS NULL;

-- A.12  El módulo de privacidad: el residuo del RUN (punto 19)
SELECT
    evento,
    COUNT(*)                                             AS filas,
    SUM(JSON_EXTRACT(datos, '$.documento') IS NOT NULL) AS con_numero_de_documento,
    SUM(JSON_EXTRACT(datos, '$.run_hash') IS NOT NULL)   AS con_run_hash,
    SUM(JSON_EXTRACT(datos, '$.run') IS NOT NULL)        AS con_run
FROM privacidad_bitacora
GROUP BY evento;

-- A.13  Texto cifrado: ¿queda algo descifrado por un cifrado roto?
--      EncryptedSeguro degrada: si no descifra, devuelve el valor crudo.
--      Una fila que empiece por 'eyJpdiI6' está cifrada; otra cosa, no.
SELECT
    'incidentes.reportante_rut_norm'                    AS columna,
    SUM(reportante_rut_norm LIKE 'eyJpdiI6%')            AS cifradas,
    SUM(reportante_rut_norm IS NOT NULL
        AND reportante_rut_norm NOT LIKE 'eyJpdiI6%')     AS sin_cifrar
FROM incidentes
UNION ALL
SELECT 'personas.nombres',
    SUM(nombres LIKE 'eyJpdiI6%'),
    SUM(nombres IS NOT NULL AND nombres NOT LIKE 'eyJpdiI6%')
FROM personas
UNION ALL
SELECT 'notas_de_novedades.contenido',
    SUM(contenido LIKE 'eyJpdiI6%'),
    SUM(contenido IS NOT NULL AND contenido NOT LIKE 'eyJpdiI6%')
FROM notas_de_novedades;

-- A.14  Evidencia: inventario por tipo y antigüedad.
--      Cada tipo tiene su propio plazo, así que se mide por separado.
--      (foto de incidente y de procedimiento: 180 d · odómetro: 365 d · captura NVR: 7/180 d · audio: 180 d)
SELECT 'fotos_de_procedimiento' AS tipo, COUNT(*) AS filas,
       SUM(capturado_en IS NULL OR capturado_en < (NOW() - INTERVAL 180 DAY)) AS fuera_de_plazo
FROM procedimiento_fotos
UNION ALL
SELECT 'fotos_del_vecino', COUNT(*),
       SUM(created_at IS NULL OR created_at < (NOW() - INTERVAL 180 DAY))
FROM incidente_fotos
UNION ALL
SELECT 'capturas_de_camara', COUNT(*),
       SUM(capturado_en IS NULL OR capturado_en < (NOW() - INTERVAL 180 DAY))
FROM capturas_de_camara
UNION ALL
SELECT 'audios_de_terreno', COUNT(*),
       SUM(capturado_en IS NULL OR capturado_en < (NOW() - INTERVAL 180 DAY))
FROM audios_de_terreno
UNION ALL
SELECT 'foto_cierre_de_incidente', COUNT(*),
       SUM(resuelto_en IS NULL OR resuelto_en < (NOW() - INTERVAL 180 DAY))
FROM incidentes
WHERE foto_cierre_path IS NOT NULL;

-- A.14.b  ¿Quedan audios sin purgar whose transcripción ya se anuló? (consistencia del par)
SELECT
    COUNT(*)                                             AS audios,
    SUM(purgado_en IS NULL)                              AS sin_purgar,
    SUM(purgado_en IS NOT NULL AND ruta IS NOT NULL)     AS purgados_con_ruta_sin_borrar
FROM audios_de_terreno;
```

```sql
-- A.15  La bitácora de auditoría: canales y antigüedad (S-01, S-02, S-03)
SELECT
    log_name,
    COUNT(*)                                             AS filas,
    MIN(created_at)                                      AS mas_antigua,
    SUM(created_at < (NOW() - INTERVAL 365 DAY))         AS ya_pasadas_de_365
FROM activity_log
GROUP BY log_name
ORDER BY filas DESC;

-- A.16  ¿La bitácora guarda datos personales copiados? (punto 13, H-08, H-16)
--      Cuenta las filas cuyo JSON menciona un campo de contacto. No los devuelve.
SELECT
    COUNT(*)                                             AS filas_con_dato_de_contacto,
    SUM(properties LIKE '%ip_hash%')                     AS con_ip_hash,
    SUM(properties LIKE '%dispositivo_id%')              AS con_dispositivo,
    SUM(attribute_changes IS NOT NULL)                   AS con_cambios_de_atributos
FROM activity_log;

-- A.16.b  Texto libre dentro de la bitácora (H-16): `destinatario` y `motivo`
--      se guardan en claro al entregar o revocar. Cuenta, no devuelve.
SELECT
    log_name,
    event,
    COUNT(*)                                             AS filas
FROM activity_log
WHERE properties LIKE '%destinatario%'
   OR properties LIKE '%motivo%'
   OR properties LIKE '%relato%'
   OR properties LIKE '%direccion%'
GROUP BY log_name, event
ORDER BY filas DESC;

-- A.16.c  Un RUT o un teléfono escrito en el texto libre de la bitácora.
--      Sólo el conteo de coincidencias: nunca el texto.
SELECT
    log_name,
    COUNT(*)                                             AS filas_con_rut
FROM activity_log
WHERE properties REGEXP '(^|[^0-9])[0-9]{1,2}[.]?[0-9]{3}[.]?[0-9]{3}[-]?[0-9]{1,2}([^0-9]|$)'
GROUP BY log_name
ORDER BY filas_con_rut DESC;

-- A.17  Contenedores que también guardan datos personales
SELECT
    (SELECT COUNT(*) FROM failed_jobs WHERE created_at < (NOW() - INTERVAL 30 DAY)) AS fallidos_por_purgar,
    (SELECT COUNT(*) FROM jobs)                                                        AS jobs_en_cola,
    (SELECT COUNT(*) FROM job_batches)                                                AS lotes,
    (SELECT COUNT(*) FROM cache)                                                       AS entradas_de_cache,
    (SELECT COUNT(*) FROM password_reset_tokens)                                       AS tokens_de_reset;

-- A.18  Respaldos: el dump contiene el RUT en claro (S-12)
--      Sólo cuenta; no lee el contenido.
SELECT
    disk,
    COUNT(*)                                             AS respaldos,
    MIN(created_at)                                      AS mas_antiguo,
    MAX(created_at)                                      AS mas_reciente,
    SUM(size)                                            AS bytes
FROM backups
GROUP BY disk;
```

### Apéndice B — Los dos ficheros que hay que tener abiertos al mismo tiempo

- **`docs/privacidad/decisiones-del-municipio.md`** — 22 puntos. Los 15 a 22 son de la ronda del 5-dic (rama `origin/docs/decisiones-5dic`, commit `a454fcc0`; **no están todavía en `develop`**).
- **`docs/privacidad/borrador-rat-seguridad.md`** — el borrador del RAT, con los cuatro campos por decidir.

Este catálogo **no repite** el contenido de esos dos documentos: los cita. Lo que aporta es la columna que les falta: **qué columna, en qué tabla, quién la escribe, con qué cifrado**.

---

*Documento generado el 2026-12-05 contra `origin/develop` @ `6faed614` y `origin/docs/decisiones-5dic` @ `a454fcc0`. Sin datos personales reales: sólo esquema, tipos y conteos.*
