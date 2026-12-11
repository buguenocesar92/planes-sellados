# Seguridad Graneros: runbook de encendidos

Fecha: 20-nov-2026. Para: César. Junta en un solo lugar **todos los interruptores** (Pennant) del sistema, con lo
que hay que hacer o decidir antes de encender cada uno.

**Cómo lo verifiqué.** Cada nombre sale de `config/features.php` en la rama donde vive, no de los planes:

- **En producción:** `main` en `396361fa` (R7, 20-nov 12:40). Es igual a `origin/develop` en este archivo.
- **R8:** `release/claude-integracion-8-20261120`, aún sin desplegar.
- **R9:** las ramas `feature/claude-posiciones-en-vivo-20261118`, `feature/claude-rendimiento-panel-y-denuncia-20261119`
  y `feature/claude-iconos-de-vehiculos-20261119`, todavía sin integrar.

No leí el estado real de producción: no hice consultas ni leí el `.env`. Lo que digo del estado actual sale del
informe de despliegues (`seguridad-graneros-release-20261117.md`). Para saberlo con certeza, el arquitecto corre
esta consulta de solo lectura. Si un interruptor no tiene fila, rige su valor por defecto:

```sql
SELECT name, value, updated_at FROM features ORDER BY name;
```

## Cómo se enciende y se apaga cualquiera

Lo corre el arquitecto, por la VPN, en el servidor de la isla:

```bash
ssh graneros
cd /srv/app-seguridad/repo          # como el usuario de la isla
PC="docker compose --env-file .env -f docker-compose.yml -f docker-compose.prod.yml"
$PC exec -T --user www-data app php artisan feature <nombre> encendida     # enciende
$PC exec -T --user www-data app php artisan feature <nombre> apagada       # apaga
$PC exec -T --user www-data app php artisan feature <nombre> por-defecto   # vuelve al valor de config/features.php
```

- Surte efecto **en la petición siguiente**, sin desplegar y sin tocar el `.env`.
- Vale **para todo el sistema**, no para una persona ni para un teléfono.
- **Cinco** de los interruptores se manejan también desde el panel, en «Interruptores del sistema» (solo el
  administrador, con motivo y con registro): `grabacion-de-terreno`, `segundo-factor-de-terreno`,
  `boton-de-emergencia`, `exigir-telefono-identificado` y `metodo-fuerte-para-administradores`. **Todos los demás
  van solo por comando**, así que su estado **no se ve en el panel**.

---

## 1. Resumen

Leyenda de «Dónde está»: **PROD** = ya en producción · **R8** = en la integración 8, sin desplegar · **R9** = en
ramas todavía sin integrar.

| Orden | Interruptor | Dónde está | Por defecto | Estado conocido en producción | Bloqueo para encender |
|---|---|---|---|---|---|
| — | `boton-de-emergencia` | PROD (R4) | **encendido** | Encendido | Ninguno. Ya está encendido. |
| 1 | `version-nueva-en-pantallas` | **R8** | apagado | No existe aún | Desplegar R8 |
| 2 | `tablero-de-gestion-ampliado` | PROD (R6) | apagado | Apagado | Avisar a Jefatura |
| 3 | `sugerencia-de-mismo-hecho` | PROD (R6) | apagado | Apagado | Ninguno técnico (la tabla ya existe) |
| 4 | `incidentes-en-tiempo-real` | **R9** | apagado | No existe aún | Integrar, desplegar y E2E en verde |
| 5 | `iconos-de-vehiculos` | **R9** | apagado | No existe aún | Integrar y desplegar |
| 6 | `medicion-de-terreno` | **R8** | apagado | No existe aún | R8 + APK 1.3.8 |
| 7 | `rastro-nativo-de-terreno` | **R9** | apagado | No existe aún | R9 + APK 1.3.8 + prueba en terreno |
| 8 | `rastro-nativo-captura` | **R9** | apagado | No existe aún | El 7 validado + prueba en teléfono |
| 9 | `un-reportero-por-turno` | **R9** | apagado | No existe aún | Migración + Redis + prueba con dos teléfonos + qué se le dice al patrullero |
| 10 | `metodo-fuerte-para-administradores` | PROD (R5) | apagado | Apagado | Que al menos 2 administradores registren su método |
| 11 | `segundo-factor-de-terreno` | PROD (R4) | apagado | Apagado | Flota con la APK que lo conoce + mínima subida + correo en terreno |
| 12 | `exigir-telefono-identificado` | PROD (R5) | apagado | Apagado | Flota con la APK que manda el identificador + consulta de control vacía |
| 13 | `cierre-por-inactividad` | **R8** | apagado | No existe aún | **Decisión del municipio:** plazo y exención de la sala |
| — | `denuncia-en-react` | PROD (anterior) | apagado | **Apagado desde el 2-oct** | Decisión de César, con revisión de accesibilidad |
| — | `consola-react` | PROD (anterior) | apagado | Apagado | Decisión de César: cierra Despacho, Mapa y Resumen de Filament |
| — | `mapas-del-panel` | PROD (anterior) | apagado | Apagado (decisión del 2-oct) | Queda apagado |
| — | `grabacion-de-terreno` | PROD (anterior) | apagado | Apagado | **Acto administrativo + Asesoría Jurídica** |
| — | `eventos-de-camaras` → `patente-por-foto` → `difuminado-de-caras` | PROD (anterior) | apagados | Apagados | Recursos del VPS; `difuminado-de-caras` además con Jurídica |
| — | `pwa-del-vecino` | PROD (anterior) | apagado | Apagado | Jurídica, VAPID, correo por Graph, pruebas en teléfono |
| — | `modo-demostracion` | PROD (anterior) | apagado | Apagado | **Nunca en producción** |

El orden va de menor a mayor riesgo y de menos a más dependencias. Los cinco primeros solo cambian pantallas de la
central y se apagan sin consecuencias. Del 6 al 9 tocan el GPS de los funcionarios. Del 10 al 13 pueden dejar a
alguien sin poder entrar.

---

## 2. Los interruptores nuevos de estas semanas, uno por uno

### `boton-de-emergencia`: PROD, nace encendido

- **Qué hace:** muestra el botón «Emergencia» en la denuncia ciudadana. Apagado, el botón no aparece y
  `POST /denuncia/emergencia` contesta «llama al número» sin crear ningún aviso.
- **Antes:** nada. Es el único interruptor que nace encendido.
- **Quién decide:** César, o quien administre el panel, si hay abuso.
- **Apagar:** desde el panel o con `… feature boton-de-emergencia apagada`.
- **Riesgo:** apagarlo deja al vecino sin el atajo. Mientras `denuncia-en-react` siga apagado, el botón lleva a una
  página que pide la dirección escrita, sin GPS.

### `version-nueva-en-pantallas`: R8

- **Qué hace:** después de un despliegue, la sala (y su mapa en otra ventana) muestra «Hay una versión nueva del
  sistema — Actualizar» y el operador elige cuándo. El muro (televisor) se recarga solo cuando no hay ningún aviso
  sin confirmar ni un pánico abierto, y además una vez cada madrugada.
- **Antes:** desplegar R8. Después de encender, recargar a mano una vez la sala, su mapa y el muro.
- **Quién decide:** César. Las horas y los plazos van en `CONSOLA_MURO_*` del `.env`.
- **Apagar:** `… feature version-nueva-en-pantallas apagada`. Rige desde la próxima carga de cada pantalla.
- **Riesgo:** bajo. Si el servidor cae justo durante la recarga del muro, el televisor queda en la página de error
  del navegador y hay que recargarlo a mano.

### `tablero-de-gestion-ampliado`: PROD

- **Qué hace:** suma al Tablero de gestión de Jefatura el tramo «hasta el cierre» (mediana y P90) y la advertencia
  de que la hora de llegada la declara la patrulla.
- **Antes:** avisar a Jefatura de que la llegada es una hora **declarada**, no comprobada con GPS. Los assets ya
  quedaron compilados en el despliegue R6.
- **Quién decide:** César, con Jefatura.
- **Apagar:** `… feature tablero-de-gestion-ampliado apagada`.
- **Riesgo:** bajo. Las etapas siguientes (mapa de concentración, informe mensual) van a colgar de este mismo
  interruptor. Medir tiempos «por turno o salida» identifica a funcionarios y necesita el visto bueno de Jurídica.

### `sugerencia-de-mismo-hecho`: PROD

- **Qué hace:** en la ficha de un aviso abierto en la sala, lista otros avisos del mismo tipo, cerca y recientes,
  que pueden ser el mismo hecho. Solo sugiere: no une ni cierra nada. El operador puede descartar la sugerencia y
  queda en la bitácora.
- **Antes:** la tabla `descartes_de_mismo_hecho` ya está creada (R6). Los umbrales están en `config/despacho.php`
  (`mismo_hecho`); cambiarlos exige desplegar.
- **Quién decide:** César, con la sala.
- **Apagar:** `… feature sugerencia-de-mismo-hecho apagada`. Los descartes ya hechos quedan guardados.
- **Riesgo:** bajo. Unir avisos (la etapa 2) necesita decisiones de César: qué ve el vecino, si se le avisa, quién
  une y cómo se deshace.

### `incidentes-en-tiempo-real`: R9

- **Qué hace:** la lista de incidentes del panel se pone al día al instante por Reverb, en vez de refrescarse cada
  30 s. Si la conexión en vivo se cae, vuelve sola al refresco de 30 s.
- **Antes:** integrar la rama, desplegar, E2E en verde y mirarlo funcionando en la central.
- **Quién decide:** César.
- **Apagar:** `… feature incidentes-en-tiempo-real apagada`.
- **Riesgo:** bajo. Cuando cae a 30 s **no lo muestra** en pantalla (no hay indicador «en vivo / sin conexión»).

### `iconos-de-vehiculos`: R9

- **Qué hace:** en los mapas de la central, cada móvil se dibuja como auto, moto o bicicleta, visto desde arriba y
  girado hacia donde avanza. No necesita migración ni APK nueva.
- **Antes:** integrar y desplegar. Los vehículos tienen que tener bien puesto su tipo en el registro.
- **Quién decide:** César.
- **Apagar:** `… feature iconos-de-vehiculos apagada`. Las pantallas lo toman al recargar.
- **Riesgo:** bajo. Es solo visual.

### `medicion-de-terreno`: R8

- **Qué hace:** la APK informa cuánto tarda en mostrar la primera pantalla y cuánto tardan sus acciones en llegar.
  Son solo números: sin persona, turno, patrulla, IP, modelo ni ubicación. No se guarda en la base: deja una línea
  `rendimiento-terreno` en el registro.
- **Antes:** R8 desplegado. Solo informan las APK 1.3.8 o posteriores.
- **Quién decide:** César. Sirve para la prueba en terreno.
- **Apagar:** `… feature medicion-de-terreno apagada`.
- **Riesgo:** muy bajo. Cuesta una petición por arranque.

### `rastro-nativo-de-terreno`: R9

- **Qué hace:** el recorrido del GPS lo guarda cifrado en el teléfono y lo sube Android directamente, en lotes cada
  5 s, aunque la pantalla esté apagada. La web y el lado nativo nunca envían a la vez.
- **Antes:** R9 desplegado. La flota con la APK 1.3.8 (las anteriores no traen el plugin y siguen por la web). La
  **prueba en terreno** aprobada (ver `seguridad-graneros-prueba-en-terreno-apk-1.3.8.md`): 95 % de los puntos con
  30 s o menos de atraso, sin huecos de más de 60 s y un consumo de batería razonable.
- **Quién decide:** César, con el resultado de la prueba.
- **Apagar:** `… feature rastro-nativo-de-terreno apagada`. Los teléfonos vuelven al camino web en la relectura
  siguiente del turno, sin reinstalar.
- **Riesgo:** medio. Apagarlo con patrullas **sin señal**: lo que el teléfono tenía guardado no sale y se borra al
  cerrar sesión. Se apaga con las patrullas con señal.

### `rastro-nativo-captura`: R9

- **Qué hace:** un servicio propio de Android sigue tomando el GPS aunque el sistema destruya la app o el
  patrullero la cierre desde recientes.
- **Antes:** `rastro-nativo-de-terreno` **encendido y validado**. La prueba en teléfono de cada marca de la flota.
- **Quién decide:** César. **El patrullero tiene que saber esto:** cerrar la app **ya no** apaga el reporte de su
  ubicación. Solo se apaga al cerrar sesión, al cerrarse el turno o al apagar el interruptor, y la notificación fija
  queda a la vista.
- **Apagar:** `… feature rastro-nativo-captura apagada`. La captura vuelve al plugin anterior sin tocar la subida
  nativa.
- **Riesgo:** medio, y es **laboral**: con un turno olvidado abierto, el teléfono sigue tomando posiciones. El tope
  es de 12 h y el servicio se detiene cuando el turno vuelve sin patrulla.

### `un-reportero-por-turno`: R9

- **Qué hace:** con dos teléfonos en el mismo móvil, reporta uno solo (el conductor, de entrada). El otro queda de
  reserva y toma el relevo si el primero se calla 45 s. Con un pánico abierto reportan los dos. Lo del teléfono de
  reserva **siempre se guarda** como evidencia (corrección M-1, ya aprobada); solo se deja de difundir a la sala.
- **Antes:**
  1. Aplicar `docs/migraciones/2026-11-19-reportero-en-turnos.sql.txt`.
  2. Confirmar que `CACHE_STORE` es Redis.
  3. Probarlo en terreno con dos teléfonos.
  4. Decidir los valores: `DESPACHO_REPORTERO_RELEVO_TRAS_S` (45), `DESPACHO_REPORTERO_VUELVE_AL_CONDUCTOR`
     (`true`) y `DESPACHO_REPORTERO_RETENCION_S` (120).
- **Quién decide:** César. Si se le avisa al patrullero que su teléfono está «de reserva», ese texto es información
  al trabajador sobre su ubicación: César y, si corresponde, Jurídica.
- **Apagar:** `… feature un-reportero-por-turno apagada`. En la petición siguiente vuelven a reportar los dos.
- **Riesgo:** medio. **Vale también para la flota con la APK vieja:** el servidor deja de difundir lo del segundo
  teléfono de **todas** las patrullas, aunque no tengan la 1.3.8. Además, un acompañante a pie lejos del vehículo
  puede quedarse con el relevo; exigir cercanía al móvil está pendiente de decisión.

### `metodo-fuerte-para-administradores`: PROD

- **Qué hace:** un administrador ya no puede confirmar su ingreso con el código por correo. Necesita aplicación
  autenticadora o passkey. Quien todavía no tiene ninguna entra con el correo durante un plazo de gracia y, vencido
  el plazo, solo para registrar una.
- **Antes:** cada administrador registra su método (ideal: dos) y guarda sus códigos de recuperación fuera del
  teléfono. **Al menos dos administradores** listos; el panel lo pide al encender.
- **Quién decide:** César. Plazo de gracia en `MFA_FUERTE_GRACIA_DIAS` (14 por omisión).
- **Apagar:** desde el panel o con `… feature metodo-fuerte-para-administradores apagada`. Los métodos registrados se
  conservan.
- **Riesgo:** medio. Mientras un administrador no registra su método, quien tenga su contraseña y su buzón puede
  registrar uno propio. Si se pierde el teléfono: código de recuperación o `php artisan panel:codigo-de-rescate
  <correo>`.

### `segundo-factor-de-terreno`: PROD

- **Qué hace:** la app de terreno pide un código (de la aplicación autenticadora, del correo o de recuperación)
  además de la contraseña, una vez cada 30 días por ingreso.
- **Antes, en orden:**
  1. Toda la flota con una APK que conozca el segundo paso. Según el informe de despliegues, eso llegó en la 1.3.7.
     Hay que verificarlo en la columna «Versión» del catálogo.
  2. Subir `TERRENO_VERSION_MINIMA` a esa versión, fuera del cambio de turno.
  3. Que cada patrullero reciba su correo institucional en terreno, o que tenga autenticador y códigos de
     recuperación.
- **Quién decide:** César.
- **Apagar:** desde el panel o con `… feature segundo-factor-de-terreno apagada`.
- **Riesgo:** **alto para la operación**. Una APK que no lo conoce recibe «actualiza la app» y no ingresa. Un
  patrullero bloqueado por el tope diario espera al día siguiente: el código de rescate sirve para el panel web, no
  para la app. No cierra las sesiones ya abiertas; para eso está `terreno:revocar-tokens`.

### `exigir-telefono-identificado`: PROD

- **Qué hace:** una app que no manda el identificador de instalación recibe «actualiza la app» y no ingresa.
- **Antes:**
  1. Una APK que mande el identificador. La 1.3.7 se etiquetó **antes** de R5, así que lo más probable es que la
     primera sea la **1.3.8**. Hay que confirmarlo.
  2. La flota actualizada.
  3. La **consulta de control** de `docs/DESPLIEGUE.md` («Teléfonos de la app de terreno») tiene que volver vacía.
  4. Subir `TERRENO_VERSION_MINIMA`.
- **Quién decide:** César.
- **Apagar:** desde el panel o con `… feature exigir-telefono-identificado apagada`.
- **Riesgo:** **alto**. Un teléfono cuyo Keystore no responde ingresa «sin identificar» y, con el interruptor
  encendido, no puede entrar.

### `cierre-por-inactividad`: R8

- **Qué hace:** la sesión web se cierra tras un rato sin actividad **humana**. Los refrescos automáticos de la sala,
  del panel y de Reverb ya no la mantienen viva. Antes de cerrar avisa con «¿Sigues ahí?».
- **Antes (decisiones):**
  1. El plazo general: `SESION_INACTIVA_MINUTOS`, 15 por omisión.
  2. **Qué pasa con la sala:** `SESION_INACTIVA_SALA_MINUTOS=0` la deja exenta (queda registrado); un valor mayor le
     da un plazo propio.
  3. Revisar los roles de cada puesto de sala y del **televisor del muro**. La exención va por rol: cuenta como sala
     quien tiene **solo** `operador`. Si la cuenta del televisor tiene cualquier otro rol encima, el televisor se
     cierra solo a la vista de todos.
  4. La anticipación del aviso: `SESION_INACTIVA_AVISO_SEGUNDOS`, 120.
- **Quién decide:** **el municipio** (César con la Dirección). La auditoría dejó un hallazgo medio sin resolver: la
  exención por rol deja sin tope a una cuenta `operador` **desde cualquier equipo**. Atarla al puesto o a la red de
  la sala, o ponerle un techo absoluto, necesita esa decisión.
- **Apagar:** `… feature cierre-por-inactividad apagada`.
- **Riesgo:** medio. Un operador que piensa frente a la pantalla sin tocar nada ve el aviso y, si no responde, vuelve
  a ingresar. No afecta a la app de terreno.

---

## 3. Interruptores anteriores, todavía apagados (para tenerlos a mano)

- **`denuncia-en-react`:** la denuncia ciudadana en React. Apagado desde el 2-oct: `/denuncia` sirve el formulario
  sin JavaScript. **Consecuencia que conviene decidir:** el GPS del botón de emergencia, el selector plegable de tipo
  de hecho y el autocompletado de dirección **solo existen en la versión React**. Antes de encenderlo: revisión de
  accesibilidad (Decreto 1/2015) y de la denuncia en un teléfono real. Decide César. Se apaga sin perder denuncias
  (el envío es el mismo en las dos versiones).
- **`consola-react`:** cierra para todos el Despacho, el Mapa y el Resumen de Filament; la sala queda como única
  superficie. Antes: Reverb publicado y la sala diciendo «En vivo». Decide César. Hay que anotar la fecha de
  encendido: el retiro definitivo de esas páginas no arranca antes de un mes.
- **`mapas-del-panel`:** apagado por decisión del 2-oct. Queda así.
- **`grabacion-de-terreno`:** bloqueado hasta que exista el **acto administrativo** (finalidad, base de licitud,
  plazo) y se pronuncie **Asesoría Jurídica**.
- **`eventos-de-camaras` → `patente-por-foto` → `difuminado-de-caras`:** en ese orden, según la RAM medida del VPS.
  `difuminado-de-caras`, solo con la respuesta de Jurídica.
- **`pwa-del-vecino`:** puertas legales con Jurídica, push (claves VAPID, decisión D-1), correo por Graph y pruebas
  en teléfono real.
- **`modo-demostracion`:** nunca en producción.

---

## 4. Interruptores que no son Pennant (van en el `.env` y exigen `config:cache`)

No se encienden con `php artisan feature`. Se cambian en `secretos-graneros` o en el `.env` del servidor y después
se corre `config:cache` (y `octane:reload` donde el runbook lo pide).

| Variable | Qué hace | Hoy | Bloqueo / quién decide |
|---|---|---|---|
| `HEALTH_TO_ADDRESS`, `HEALTH_NOTIFICATIONS_ENABLED` | A quién llegan las alertas técnicas por correo | **Sin definir: las alertas están mudas** | **César: el correo o el grupo de destino** |
| `ALERTAS_TECNICAS_SONDEO_TOKEN` | Abre `/salud/avisos` (sin él, responde 404) | Sin definir | César: quién corre el sondeo externo y a quién avisa |
| `LECTURAS_CONSERVAR_DIAS` | Purga por plazo del registro de quién abrió cada ficha | Apagada | **Jurídica: el plazo**. Antes de purgar, `--dry-run` |
| `TELEFONOS_DE_TERRENO_CONSERVAR_DIAS` | Purga los teléfonos sin uso | Apagada | **Jurídica: el plazo**. Además queda pendiente qué plazo les toca a los teléfonos **revocados** |
| `TERRENO_VERSION_MINIMA` | Por debajo de esta versión, la app recibe «actualiza la app» | No la leí | Subirla solo con toda la flota al día y fuera del cambio de turno. Desde 10305, cierra además la descarga pública de la APK |
| `TERRENO_DESCARGA_SOLO_INSCRITOS` | Fase 2 de la descarga de la APK | No la leí | Decisión operativa |
| `MFA_FUERTE_GRACIA_DIAS` | Días de gracia del método fuerte | 14 | César |
| `SESION_INACTIVA_MINUTOS`, `_AVISO_SEGUNDOS`, `_SALA_MINUTOS` | Plazos del cierre por inactividad (R8) | 15 / 120 / 0 | **Municipio: el plazo y la exención de la sala** |
| `RASTRO_LATIDO_S` | Una posición cada N segundos con el móvil detenido (R9) | 0, apagado | **Dirección**: cambia lo que la sala ve de una patrulla estacionada y suma filas al rastro |
| `DESPACHO_REPORTERO_*` | Plazos del relevo entre teléfonos (R9) | 45 / `true` / 120 | César |
| `DESPACHO_POSICION_DIFUSION_CADA_S` | Agrupa la difusión de posiciones a la sala | 0 (sugerido: 3) | La central |
| `DESPACHO_RASTRO_DIAS` | Plazo de la purga del recorrido GPS | 30 | Ya decidido; revisarlo con Jurídica junto a los demás plazos |

---

## 5. Decisiones pendientes que bloquean encendidos

| Decisión | Qué bloquea | De quién |
|---|---|---|
| Correo o grupo de destino de las alertas (`HEALTH_TO_ADDRESS`) | Que un fallo de la cola de avisos o del botón de emergencia avise a alguien. **Hoy no avisa a nadie.** | César |
| Quién corre el sondeo externo de `/salud/avisos` | La vigilancia de avisos desde fuera del VPS | César |
| Plazo del cierre por inactividad y exención de la sala (por rol, por puesto o por red; con techo o sin él) | `cierre-por-inactividad` | Municipio (César con la Dirección) |
| Plazos de retención: lecturas de fichas, teléfonos sin uso, teléfonos revocados, fotos, datos del denunciante | Las purgas por plazo | Asesoría Jurídica |
| **Si los teléfonos son municipales o personales** | Instalación silenciosa desde el catálogo (un teléfono personal siempre pide confirmación), inscribir teléfonos personales, mostrar batería y señal en la sala, y el alcance laboral de la captura propia | César y Jurídica |
| Qué se le dice al patrullero sobre su ubicación (teléfono «de reserva», «cerrar la app ya no detiene el reporte») | Encender para la flota `rastro-nativo-captura` y `un-reportero-por-turno` | César y, si corresponde, Jurídica |
| Latido con el vehículo detenido (`RASTRO_LATIDO_S`) | Que la sala vea «vivo» a un móvil estacionado | Dirección |
| `denuncia-en-react`: encender la versión React | GPS en la emergencia y autocompletado para el vecino | César |
| Grabación de audio: acto administrativo y Jurídica | `grabacion-de-terreno` | Dirección y Jurídica |
| Cifrar las fotos que esperan señal en el teléfono (hoy no se cifran) | Nada técnico. Es un riesgo abierto si se pierde un teléfono | César |
| Token de la app en claro en el almacenamiento del teléfono (anterior a este trabajo) | Nada técnico. Riesgo abierto | César |
| `android.useLegacyBridge` (GPS del camino web después de 5 min en segundo plano) | Sigue sin probar; importa solo como respaldo del camino nativo | César, con prueba en teléfono |
| Sumar los interruptores nuevos a «Interruptores del sistema» del panel | Que César vea y maneje desde el panel los que hoy van solo por comando | César |

---

## 6. Contradicciones y cosas que no calzan (encontradas al cruzar planes y código)

1. **«R8» quiere decir dos cosas distintas.** La integración 8 (`release/claude-integracion-8`) **no** trae la
   minificación R8 del APK: esa vive en `feature/claude-apk-r8-y-splash-20261119`, sin integrar. Conviene llamar a
   la minificación «APK minificado» para no confundirlas.
2. **La integración 8 tiene una fusión a medio hacer.** Hay una fusión de `feature/claude-rendimiento-consola-20261119`
   abierta, con 79 archivos preparados sin commit y sin marcador de sesión. Esa fusión trae el envío por lotes y el
   plugin `RastroNativo` (todavía inerte), pero **no** su interruptor: `rastro-nativo-de-terreno` vive en
   `posiciones-en-vivo`. Lo committeado de R8 todavía no tiene el envío por lotes. No toqué nada.
3. **La vuelta atrás del APK se contradice.** La sección general del runbook dice «vuelta atrás = reinstalar el APK
   anterior». La sección de R8 dice, con razón, que Android rechaza una versión menor y que hay que sacar una release
   nueva con número mayor. Manda la segunda.
4. **`un-reportero-por-turno` no es «solo para la APK nueva».** El runbook lo dice en letra chica, pero los planes lo
   presentan como una mejora de la APK. Encendido, el servidor cambia lo que difunde de **todas** las patrullas con
   dos teléfonos, sin importar su versión.
5. **Dos ventanas de envío.** El plan de lotes usa 12 s (camino web). El diseño nativo usa 5 s. No es un error: son
   los dos caminos. Pero el criterio de aceptación (95 % con 30 s o menos) se pensó para el nativo.
6. **El teléfono identificado no está en la 1.3.7.** Según las fechas del informe, la 1.3.7 se etiquetó (19-nov
   01:29) antes de desplegar R5 (08:54). `exigir-telefono-identificado` depende entonces, casi seguro, de la 1.3.8.
7. **Lo que el informe llama «trazabilidad y purgas apagadas» no son interruptores Pennant.** Son variables del
   `.env` (`LECTURAS_CONSERVAR_DIAS`, `TELEFONOS_DE_TERRENO_CONSERVAR_DIAS`). No aparecen en `config/features.php`
   ni en el panel.
8. **La mayoría de los interruptores no se ve en el panel.** Solo 5 de 23 están en «Interruptores del sistema»: 15 en
   producción, 3 en R8 y 5 en R9. El estado de los otros 18 solo se sabe con la consulta a la tabla `features`.
