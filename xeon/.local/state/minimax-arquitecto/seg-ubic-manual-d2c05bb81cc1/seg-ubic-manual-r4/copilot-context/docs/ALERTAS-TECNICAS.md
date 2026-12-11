# Alertas técnicas (etapa 1)

Para quien mantiene el servidor. Objetivo: que el sistema avise antes que el usuario.

El 17-nov-2026 la API de terreno respondió 360 veces 429 en minutos y un móvil en turno estuvo 38 minutos sin reportar posición. Nadie se enteró hasta que lo dijo el usuario. Esta etapa cubre ese caso con lo que ya existe: revisiones de Spatie Health dentro de la aplicación, sin tocar el host.

## Qué se revisa (cada minuto)

| Revisión | De dónde sale el dato | Aviso | Falla |
|---|---|---|---|
| `RespuestasDeTerreno` | Contador en caché que suma cada 429 y 5xx de las rutas `api.patrullero.*` y `api.terreno.*` (sólo nombre de ruta y código), ventana de 5 min | 20 respuestas 429, o 2 respuestas 5xx | 100 respuestas 429, 5 respuestas 5xx, o **1** respuesta 429 al cerrar turno o en el pánico |
| `MovilesCallados` | Turnos abiertos en estado disponible o en camino, y la última posición de su móvil | 1 móvil callado 10 min o más | 2 o más a la vez |
| `ReverbVivo` | `GET /up` de Reverb por la red interna (2 s) | — | no contesta |
| `ColaDeAvisos` | Latido del worker y `failed_jobs` de 15 min | 1 trabajo fallido | sin latido 5 min, o 10 trabajos fallidos |
| `EsperaDeAvisos` | La cola `avisos` en Redis: cuántos trabajos hay listos y hace cuánto se encoló el primero (sólo la fecha; el contenido no se lee) | no se pudo medir | un aviso listo lleva 30 s o más sin que nadie lo tome |
| `CupoDeEmergencia` | Contador en caché de los avisos del botón «Emergencia» rechazados por cupo **global** agotado, ventana de 5 min (sólo el conteo). Con el interruptor `boton-de-emergencia` apagado no aplica | — | 1 rechazo |
| `DestinatarioDeAlertas` | La configuración del correo de salud | correo apagado o sin destinatario | — |
| `SimulacroDeRespaldo` | La constancia más nueva del simulacro de restauración | nunca se hizo, más de 35 días u observaciones | el último simulacro falló |

Las revisiones que ya existían (base, Redis, disco, Horizon, planificador, OSRM, transcriptor, visión) también pasan por el avisador.

### Por qué esos umbrales

- **429**: el 17-nov una patrulla que volvió de 38 minutos sin cobertura mandó 468 posiciones en 8 segundos y 347 fueron rechazadas. Con el cupo actual (300 por minuto) esa misma ráfaga deja 168 rechazos: el umbral de falla (100) queda por debajo. Una app al día manda lotes y no debería ver ningún 429, por eso el aviso parte en 20.
- **Rutas críticas**: ese día hubo 3 rechazos en «Cerrar turno». Uno solo ya es falla.
- **Móvil callado**: la app reporta cada 15 a 20 segundos y la sala recibe su propio aviso a los 20 minutos. Con 10 minutos, el aviso técnico del 17-nov habría salido 26 minutos antes de que terminara el silencio. No se alerta por turnos fuera de servicio ni en sitio, y un turno recién abierto tiene su plazo completo.

Son un punto de partida: revisarlos a las dos semanas con los datos reales.

## Cómo avisa (y cómo evita el ruido)

- Avisa **una vez al abrir**, **una al agravarse** (de aviso a falla) y **una al cerrar**. No avisa cada minuto.
- Abre y cierra sólo cuando el mismo estado se repite en **2 corridas seguidas** (2 minutos). Una revisión que parpadea no avisa.
- Las revisiones que cambian en la misma corrida van en **un solo mensaje**.
- Mientras una alerta sigue abierta, el recordatorio es el correo de Spatie Health, a lo más uno por hora.
- **Silencio de despliegue**: al arrancar el contenedor se llama `php artisan alertas-tecnicas:silenciar` (10 minutos por omisión, máximo 30). Durante el silencio las revisiones siguen corriendo y guardando su resultado; sólo calla el aviso. A mano: `php artisan alertas-tecnicas:silenciar 15`.

## Por dónde avisa

1. **Bitácora** del panel (canal `alertas-tecnicas`): siempre.
2. **Correo**: al mismo destinatario del correo de salud. Sale en el acto, no por la cola.
3. **Panel**: una franja para quien está de turno cuando la alerta afecta la operación, y la fila «Alertas técnicas» en «Salud del sistema».
4. **Mensajería: apagada y sin implementar.** Ver abajo.

## Sondeo externo de la cola de avisos (`GET /salud/avisos`)

Las revisiones de arriba corren en el planificador, que vive en el mismo contenedor que Horizon. Si ese contenedor muere, tampoco corre `health:check`: no hay revisión, no hay avisador y `/salud` sirve una foto vieja. Por eso existe un punto que **se calcula en el momento, en el contenedor web**, para que lo consulte alguien desde fuera del servidor.

```bash
curl -s -o /dev/null -w '%{http_code}\n' -H "X-Secret-Token: $ALERTAS_TECNICAS_SONDEO_TOKEN" https://<host>/salud/avisos
```

| Código | `estado` | Qué significa |
|---|---|---|
| 200 | `bien` | Horizon corre y ningún aviso listo espera 30 s o más |
| 200 | `no_aplica` | La cola no va por Redis (no debería verse en producción) |
| 503 | `espera` | Un aviso listo lleva 30 s o más en la cola `avisos` |
| 503 | `horizon_en_pausa` | Horizon está en pausa: nada sale hasta `horizon:continue` |
| 503 | `horizon_caido` | No hay ningún maestro de Horizon corriendo |
| 503 | `sin_dato` | No se pudo leer Redis: no se puede afirmar que estén saliendo |
| 404 | — | Falta el secreto, es incorrecto, o el configurado tiene menos de 32 caracteres |

El cuerpo lleva `estado`, `pendientes`, `espera_segundos` y `limite_segundos`. Nada de los trabajos ni de personas.

- **Secreto propio**: `ALERTAS_TECNICAS_SONDEO_TOKEN`, distinto de `HEALTH_SECRET_TOKEN` (quien sondea desde afuera no recibe la llave del diagnóstico completo). Mínimo 32 caracteres; generarlo con `openssl rand -hex 32` y guardarlo en el repositorio de secretos municipal. **Sin la variable la ruta responde 404**: nace cerrada.
- **Tope**: 30 consultas por minuto por conexión. Un sondeo por minuto sobra.
- **Qué mide y qué no**: la espera es la edad del primer trabajo listo de la cola. No cuenta los que ya tomó un worker ni los diferidos. Un trabajo reintentado conserva su fecha original: si el sondeo lo encuentra en la cabeza de la cola puede dar un 503 suelto; por eso quien sondea debe alertar con **dos fallas seguidas**, no con una.

### Runbook: quién sondea (pendiente de decisión del dueño)

Este repositorio no puede sondearse a sí mismo desde afuera. Falta decidir **qué equipo municipal, fuera del VPS, corre el sondeo cada minuto y a quién avisa**. Requisitos de quien lo haga:

1. Estar fuera del VPS de producción (si está adentro, cae junto con lo que vigila) y ser un equipo o servicio **de la Municipalidad** (no uno personal ni de otra entidad).
2. Consultar una vez por minuto con el secreto en la cabecera, por HTTPS, y alertar ante dos respuestas seguidas distintas de 200 (incluye el tiempo de espera agotado: el sitio caído también es una falla).
3. Guardar el secreto fuera de este repositorio y no escribirlo en sus registros.

Mientras no exista, la vigilancia de la cola depende sólo de las revisiones internas.

## Qué queda mudo hoy

- **El correo de alertas**: `HEALTH_TO_ADDRESS` no está definida en producción (decisión pendiente del dueño). Hasta que lo esté, **ninguna alerta técnica sale del sistema**: ni las de esta página ni el correo de Spatie Health. Lo que sí funciona sin ella: la bitácora del panel (canal `alertas-tecnicas`), la franja para quien está de turno (incluye `EsperaDeAvisos` y `CupoDeEmergencia`) y «Salud del sistema». Es decir, hoy se entera quien tiene el panel abierto, y nadie más.
- **El sondeo externo**: mientras no se defina `ALERTAS_TECNICAS_SONDEO_TOKEN` ni quién sondea, si el contenedor del worker muere completo no avisa nadie: la franja «Los avisos no están saliendo» del panel es lo único que lo muestra.
- **Mensajería**: apagada y sin implementar (ver abajo).

## Qué nunca viaja en un aviso (Ley 21.719)

Sólo estados, nombres de revisión, nombres de ruta, códigos de móvil y conteos. Nunca coordenadas, nombres de personas, correos, RUT, direcciones IP, patentes ni tokens. Además de cómo están escritos los mensajes, todo resumen pasa por un saneador antes de salir.

## Variables (sólo nombres)

Obligatorias para que el correo de alertas llegue:

- `HEALTH_NOTIFICATIONS_ENABLED` — encendida.
- `HEALTH_TO_ADDRESS` — la casilla técnica. Va en el repositorio de secretos municipal, no en este.

Si los avisos están encendidos y falta el destinatario, `app:preflight-despliegue` lo **avisa** («⚠ Alertas», código de salida 0) y **no falla**: la casilla técnica todavía no está decidida y un preflight que falla bloquearía todos los despliegues, también los arreglos de seguridad. «Salud del sistema» muestra la fila «Destinatario de las alertas» en atención y la revisión `DestinatarioDeAlertas` queda en aviso. Si se apagan a propósito, el preflight pasa diciéndolo y la revisión queda igualmente en aviso.

**Pendiente (endurecimiento):** cuando `HEALTH_TO_ADDRESS` esté definida en producción, el preflight pasará de avisar a **fallar** si los avisos están encendidos sin destinatario. El cambio va en `PreflightDespliegue::verificarDestinatarioDeAlertas()` y en los casos «avisa sin fallar» de `tests/Feature/Console/PreflightDespliegueTest.php`.

Opcionales (traen valor de fábrica):

- `ALERTAS_TECNICAS_429_AVISO`, `ALERTAS_TECNICAS_429_FALLA`, `ALERTAS_TECNICAS_5XX_FALLA`
- `ALERTAS_TECNICAS_MOVIL_CALLADO_MIN`
- `ALERTAS_TECNICAS_CONFIRMACIONES`
- `ALERTAS_TECNICAS_SILENCIO_DESPLIEGUE_MIN`
- `ALERTAS_TECNICAS_AVISOS_ESPERA_SEG` — segundos que un aviso listo puede esperar en la cola (30).

Para abrir el sondeo externo (sin ella la ruta responde 404):

- `ALERTAS_TECNICAS_SONDEO_TOKEN` — secreto propio de `GET /salud/avisos`, mínimo 32 caracteres. Va en el repositorio de secretos municipal.
- `RESPALDO_SIMULACRO_VIGILAR` — enciende la revisión del simulacro de restauración.
  Apagada por omisión: se enciende sólo después de instalar el temporizador y correr el
  primer simulacro a mano (`docs/RESPALDOS.md`).
- `RESPALDO_SIMULACRO_DIAS_MAXIMOS` — 35 por omisión.

## El canal de mensajería (pendiente de decisión del dueño)

El interruptor `ALERTAS_TECNICAS_MENSAJERIA_ACTIVA` existe y está **apagado**. `ALERTAS_TECNICAS_MENSAJERIA_DESTINO` nombra el destino (un grupo o canal), sin credencial. Encenderlo hoy **no envía nada**: la clase `CanalDeMensajeria` sólo deja una línea en el log.

Para activarlo hace falta, en este orden:

1. Que el dueño decida el canal. La recomendación del diseño es un bot y un grupo propios de la Municipalidad (no el bot personal que usa el CI), con la credencial en el repositorio de secretos municipal.
2. Un plan aparte que implemente `CanalDeMensajeria::enviar()` contra ese canal, con el host fijo en el código (el destino no lo decide una variable libre) y su variable de credencial.
3. Recién entonces, encender el interruptor.

## Qué no cubre esta etapa

- Lo que la aplicación no puede ver de sí misma: Octane caído, 502 o 503 del proxy, el sitio o el VPS abajo, el certificado por vencer. Eso necesita el lector del log de Caddy en el host y un sondeo desde afuera (etapas siguientes).
- Los 429 y 5xx de rutas sin nombre o que no son de terreno.
