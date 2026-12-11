# Valores efectivos de configuración en producción (2026-11-21)

Lectura de solo consulta en `graneros` (AnacondaWeb). No se leyó ningún `.env`, `.env.host`, secreto ni volcado de entorno:
cada valor salió de `config('<clave>')` dentro del contenedor, con Laravel arrancado (un script PHP enviado por stdin a
`docker exec -i <contenedor> php`, sin escribir archivos). Solo se imprimieron enteros o booleanos. No se reinició ni se
cambió nada.

Regla del código nuevo: un valor vacío, `0`, negativo, booleano o menor que 1 vuelve al valor por omisión del plan; un
entero válido mayor o igual a 1 se mantiene.

## paginaweb-graneros (`app-web`, contenedor `web-graneros-app-frankenphp`, imagen `paginaweb-graneros:ddb4c01`)

Config cacheada: sí (frankenphp). El worker (`web-graneros-app-worker`, sin caché) da los mismos valores.

| clave | valor en producción | valor con el código nuevo | ¿cambia? |
|---|---|---|---|
| `seguridad.intentos_por_cuenta` (`SEGURIDAD_INTENTOS_POR_CUENTA`, omisión 5) | 5 | 5 | no |
| `seguridad.intentos_por_origen` (`SEGURIDAD_INTENTOS_POR_ORIGEN`, omisión 20) | 20 | 20 | no |
| `session.lifetime` (`SESSION_LIFETIME`, omisión 120) | 120 | 120 | no |

## discapacidad-graneros (`app-inclusion`, contenedor `discapacidad-graneros-frankenphp`)

Config cacheada: sí. El worker (`discapacidad-graneros-worker`, que es quien usa `services.llm.timeout`) da los mismos valores.

| clave | valor en producción | valor con el código nuevo | ¿cambia? |
|---|---|---|---|
| `seguridad.intentos_por_cuenta` (omisión 5) | 5 | 5 | no |
| `seguridad.intentos_por_origen` (omisión 20) | 20 | 20 | no |
| `session.lifetime` (omisión 120) | 120 | 120 | no |
| `services.llm.timeout` (`LLM_TIMEOUT`, omisión 90) | 90 | 90 | no |

## dispositivos-graneros (`app-dispositivos`, contenedor `dispositivos-graneros-app-frankenphp`, imagen `67d6d16`)

Config cacheada: sí. El worker (`dispositivos-graneros-app-worker`) da los mismos valores.

| clave | valor en producción | valor con el código nuevo | ¿cambia? |
|---|---|---|---|
| `seguridad.ancho_maximo_de_imagen` (`SEGURIDAD_ANCHO_MAXIMO_IMAGEN`, omisión 2000) | 2000 | 2000 | no |
| `seguridad.subida_maxima_kb` (`SEGURIDAD_SUBIDA_MAXIMA_KB`, omisión 20480) | 20480 | 20480 | no |
| `seguridad.filtraciones.espera_segundos` (`SEGURIDAD_FILTRACIONES_ESPERA`, omisión 3) | 3 | 3 | no |
| `session.lifetime` (omisión 120) | 120 | 120 | no |
| `seguridad.codigos_por_ventana` (`SEGURIDAD_CODIGOS_POR_VENTANA`, omisión 5) | 5 | 5 | no |
| `seguridad.ventana_de_codigos_en_minutos` (`SEGURIDAD_VENTANA_CODIGOS_MINUTOS`, omisión 30) | 30 | 30 | no |
| `seguridad.intentos_por_cuenta` (omisión 5) | 5 | 5 | no |
| `seguridad.intentos_por_origen` (omisión 20) | 20 | 20 | no |

## Sistemas sin despliegue en `graneros` (no se pudieron consultar)

Usuarios `app-*` del servidor: `app-web`, `app-inclusion`, `app-atencion`, `app-secretos`, `app-analitica`, `app-seguridad`,
`app-vault`, `app-dispositivos`, `app-accesos`, `app-escaneo`, `app-ferias`. Ninguno corre estos sistemas:

| sistema | plan(es) | motivo |
|---|---|---|
| feria-graneros | `plan-feria-espera-webpay.md`, `plan-feria-topes-seguros.md` | `app-ferias` corre `ferias-api-graneros`, no `feria-graneros`; no hay otro contenedor de feria-graneros |
| licencias-graneros | `plan-licencias-vigencias-con-piso.md`, `plan-licencias-purgas-seguras.md` | ningún contenedor en el servidor |
| rrhh-graneros | `plan-rrhh-topes-seguros.md` | ningún contenedor en el servidor |
| credenciales-graneros | `plan-credenciales-bitacora-encendida.md`, `-limitar-intentos.md`, `-purgas-seguras.md`, `-integrar-develop.md` | ningún contenedor en el servidor |
| control-acceso-graneros | `plan-control-acceso-auditoria-protegida.md`, `-purgas-seguras.md` | `app-accesos` existe pero `docker ps -a` está vacío (solo hay `runner/` en su home) |

Claves que habría que revisar en esos sistemas cuando se desplieguen (sacadas de los planes):

- feria-graneros: `services.transbank.timeout` (30), `session.lifetime` (120), `seguridad.intentos_por_cuenta` (5), `seguridad.intentos_por_origen` (20).
- licencias-graneros: `licencias.validacion.vigencia_certificados.certificado_residencia` (60), `.certificado_mtt` (90),
  `asistente.timeout` (120), `asistente.top_k` (3), `asistente.cache_ttl` (86400), `asistente.throttle` (10),
  `asistente.memoria_vueltas` (4), `asistente.voz.timeout` (30), `licencias.retencion.documentos_meses` (12),
  `licencias.recordatorios.abandono_aviso_dias` (7), `licencias.recordatorios.abandono_cierre_dias` (30),
  `seguridad.intentos_por_cuenta` (5), `seguridad.intentos_por_origen` (20).
- rrhh-graneros: `seguridad.intentos_por_cuenta` (5), `seguridad.intentos_por_origen` (20), `activitylog.clean_after_days` (365).
- credenciales-graneros: `activitylog.enabled` (true), `activitylog.clean_after_days` (hoy fijo en 365; el plan lo pasa a
  `ACTIVITYLOG_CLEAN_AFTER_DAYS`, cuyo valor no se puede ver sin leer el entorno), `seguridad.limitar_intentos` (true en producción),
  `mfa.enabled` (true), `seguridad.codigos_por_ventana` (5), `seguridad.ventana_de_codigos_en_minutos` (30),
  `seguridad.registros_por_minuto` (3), `seguridad.dias_de_retencion_de_fotos_pendientes` (30), `seguridad.intentos_por_cuenta` (5),
  `seguridad.intentos_por_origen` (20).
- control-acceso-graneros: `activitylog.enabled` (true), `activitylog.delete_records_older_than_days` (365),
  `privacidad.comandos_terminados_dias` (30), `privacidad.vencimiento_comando_sin_ack_horas` (48),
  `privacidad.marcaciones_dias` (730), `privacidad.volcado_crudo_dias` (30), `seguridad.intentos_por_cuenta` (5),
  `seguridad.intentos_por_origen` (20).

## Límites de esta lectura

- Un valor efectivo de `1` no se puede distinguir entre `X=1` y `X=true`; no apareció ningún `1` en las claves revisadas.
- Se leyó la configuración de la imagen desplegada hoy. Si los PR traen claves nuevas que el `config/*.php` de esa imagen no
  tiene, su valor de producción solo se conocerá tras el despliegue.

## 22-nov: releases a main

- paginaweb-graneros: release #175 → main `522c4b25`, desplegado 21:15 (run 45084401604), 4 migraciones de MFA 1.26 (lote 45), `/up` 200, `APLICAR_MIGRACIONES=false`. Incidente propio: el script de release dio el despliegue por terminado antes del `workflow_run` «Despliegue» y devolvió la variable a `false`; la repuse en `true` antes de que el run arrancara y la bajé a mano al terminar. Script corregido.
- dispositivos-graneros: release #133 abierta, detenida antes del merge por la ventana del VPS (22:00). Prerrequisito verificado: `MFA_TOPE_DIARIO` no definida, tope efectivo 30.
- licencias-graneros #161 → main `7332e5f8` (solo imagen). feria ya estaba en main (#141, otra sesión).
- Paquetes: laravel-muni-shared `v1.24.1` (main `dee8de13`), laravel-muni-acceso `v0.1.1` (develop `f9d7d9ba`); laravel-muni-mfa no se taggeó (#24 ya salió en v1.26.0).

## atencionvecino (`app-atencion`, `atencionvecino-app-frankenphp`), 23-nov 01:5x

Config cacheada: sí. `services.mensajeria.timeout` 10, `services.personas_api.timeout` 5, `services.registro_accesos.timeout` 5, `services.firma.timeout` 15, `clave.vigencia_minutos` 30: todos iguales a la omisión. El arreglo `timeouts-con-piso` (PR a develop) no cambia ningún valor en vivo.

## web-graneros: topes de intentos (23-nov)

Falso positivo del barrido: `config/seguridad.php:39,41` ya usaban `VariableDeEntorno::enteroPositivo` en `origin/develop`. El carril `timeouts-con-piso` solo dejó un ajuste de test (9 líneas) y evidencia en `.superpowers/`; la rama `bugfix/claude-timeouts-con-piso-20261123` NO se publicó.
