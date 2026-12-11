# Despliegue sin corte y ambiente de ensayo — seguridad-graneros

Borrador de diseño, 2026-11-17. Solo lectura: `origin/develop` (16519cd1), VPS `graneros`, corridas de `imagen.yml`.
Marcas: **[V]** verificado (leído o medido hoy) · **[I]** inferido (razonado, sin ejecutar) · **[P]** a probar antes de confiar.

## 1. Estado real

### 1.1 Cómo despliega hoy cada pieza [V] (`.github/workflows/imagen.yml`, job `desplegar`, paso «Desplegar y verificar»)

| Pieza | Qué hace el despliegue | Efecto |
|---|---|---|
| Base de datos | `mariadb-dump` → `respaldos/` (8,8 MB hoy), luego `migrate:status --pending=3` y `migrate --force` con la imagen NUEVA en un `compose run`, solo si la variable `APLICAR_MIGRACIONES=true` | Migra ANTES de levantar el código nuevo: el código viejo ya convive con el esquema nuevo |
| transcriptor / vision | `compose build` en el VPS, después de migrar y antes del `up` | 3–5 s con caché; **13 min 24 s** el 16-nov |
| app (Octane) | `up -d --force-recreate app worker reverb`: destruye el único contenedor y crea otro. El entrypoint espera MariaDB, corre Shield, `schedule-monitor:sync`, `storage:link`, `config:cache`, `route:cache`, `filament:optimize` y recién entonces arranca Octane | Corte HTTP completo mientras tanto |
| Después del `up` | `shield:generate`, 4 seeders idempotentes, `config/route/view/event:cache`, `permission:cache-reset`, `octane:reload` | Segundo micro-reinicio de los workers PHP |
| worker (Horizon + `schedule:work` bajo supervisord) | Recreado y, ~35 s después, `compose restart worker reverb` | Dos reinicios por despliegue |
| reverb | Igual: recreado y vuelto a reiniciar | **Dos cortes de WebSocket por despliegue** |
| redis | Solo se recrea si cambió la clave (pasó el 16-nov) | — |
| Vuelta atrás | Trampa `EXIT`: `git reset` al SHA anterior + `up --force-recreate` con la imagen anterior | Otro corte igual; no revierte el esquema |

Otros hechos leídos [V]:
- `docker-compose.yml` fija `container_name` y un puerto por servicio (`127.0.0.1:8050` app, `8051` reverb): hoy **no se puede** escalar ni tener dos `app`.
- Ningún servicio declara `stop_grace_period`: Docker mata a los 10 s. El `stopwaitsecs=3600` de supervisord (pensado para no cortar «un aviso de pánico a media entrega») **no tiene efecto**. El 16-nov recrear el worker tardó 11,1 s = llegó al SIGKILL [I: por el tiempo]. Los trabajos tienen `timeout` de 60 a 300 s (`config/horizon.php`).
- Sesiones, caché y colas ya están en Redis en producción (`docker-compose.prod.yml`); la clave y la base son compartidas. El despliegue ya no vacía la caché.
- Los assets van DENTRO de la imagen (`COPY --from=assets … public/build`): al cambiar de imagen desaparecen los archivos con hash de la versión anterior; una pestaña abierta que pida un trozo viejo recibe 404 [I].
- El Caddy del host (v2.11.4, solo módulos estándar) tiene un único upstream por ruta y ninguna política de reintento: contenedor abajo = 502 inmediato. `/etc/caddy/Caddyfile` lo edita root a mano; el runner de despliegue corre como `app-seguridad` y no puede recargarlo.
- La documentación del repo no promete «zero downtime» en ninguna parte (búsqueda en `docs/`, `README.md`, `CLAUDE.md`).

### 1.2 Cuánto dura el corte (logs de `gh run view --log` + `docker inspect`) [V]

| Corrida | Paso completo | App: de «Recreate» a «healthy» | Reverb: 1.er corte | Reverb: 2.º corte |
|---|---|---|---|---|
| 30-oct (40991513773) | 104 s | **≤ 18 s** (02:32:45,9 → 02:33:04,2) | 5,3 s + arranque | ≤ 3,6 s |
| 5-nov (42033576329) | 133 s | **≤ 25 s** (13:44:53,7 → 13:45:18,7) | 8,3 s + arranque | ≤ 3,4 s |
| 16-nov (43935110648) | 906 s | **≤ 37 s** (19:22:28,4 → 19:23:05,1; también Redis) | ~18 s | reinicio a las 19:23:25 |

- Son cotas superiores: «healthy» se sondea cada 3 s y depende del healthcheck de Docker. El corte HTTP real es **entre ~13 y ~37 s** por despliegue, más el parpadeo del `octane:reload` [I].
- El 16-nov la migración corrió a las 19:08:57 y el código nuevo sirvió desde las 19:22:46: **el código viejo trabajó 13 min 49 s sobre el esquema nuevo**. Hoy ya existe la convivencia de versiones, solo que sin reglas.
- **Log de Caddy (`/var/log/caddy/seguridad.log`): no sirve para medir el corte.** En las cuatro ventanas de despliegue hubo **0 peticiones** registradas; el tráfico es de 4 a 2.808 peticiones/día (lo normal: decenas a cientos). Los únicos 502 del archivo son 10 del 2-oct. El corte existe pero nadie lo «vio» en el log: cayó en horas sin uso.

### 1.3 Recursos [V]

| | RAM | CPU | Disco |
|---|---|---|---|
| VPS | 15 GB; 11 usados, **4 GB disponibles**, 1 GB ya en swap | 12 núcleos, carga 1,0 | 115 GB libres de 200 |
| Xeon | 62 GB; **19 GB disponibles** | 72 hilos | 164 GB libres (82 % usado); 117 contenedores corriendo |

Consumo de la isla: transcriptor 3,3 GB · worker 664 MB (tope 896) · app 256 MB (tope 1 GB) · mariadb 179 MB · vision 113 MB · reverb 82 MB · osrm 22 MB · redis 12 MB. Un segundo `app` temporal cuesta ~260–400 MB: **cabe**.

### 1.4 Healthchecks [V]
app `curl /up` (30 s, `start_period` 180 s) · reverb `curl :8080/up` · worker `pgrep 'artisan horizon'` (no mira `schedule:work`) · redis `PING` autenticado · transcriptor y vision: sí (de su Dockerfile) · **mariadb y osrm: ninguno**. El despliegue además hace `curl` a `URL_SALUD` (`http://127.0.0.1:8050/up`) y comprueba que el HTML publique `reverb-key` y `reverb-host`.

## 2. App HTTP sin corte

### 2.1 Opciones

| | A. Azul/verde, dos `app` y Caddy con salud activa | B. Réplicas con `compose --scale` | C. `octane:reload` sin recrear |
|---|---|---|---|
| Corte esperado | ~0 (ver 2.5) | ~0 si funcionara | 1–2 s [I] |
| Qué exige | 2 servicios, 2 puertos, un cambio único en el Caddy del host | Quitar `container_name` y puerto fijo, un proxy dentro de la isla o `docker-rollout`; compose no hace recambio escalonado nativo | Sacar el código de la imagen (carpeta de versiones + enlace simbólico) |
| Imagen inmutable probada en CI | Se conserva | Se conserva | **Se pierde**: lo que corre ya no es lo que el CI arrancó y revisó |
| Cubre cambio de PHP/base/vendor | Sí | Sí | No |
| Vuelta atrás | Segundos: el color anterior sigue ahí | Re-escalar la imagen anterior | Cambiar el enlace |
| Veredicto | **RECOMENDADA** | Descartada: más piezas para el mismo resultado | Descartada: contradice el modelo de entrega |

### 2.2 Recomendada (A): piezas

**Idea central:** el Caddy del host conoce los dos puertos de forma permanente y manda el tráfico al primero que esté sano. El despliegue nunca toca el Caddy: solo enciende un color y apaga el otro. No hace falta root en cada despliegue.

**Caddy del host** (cambio único, a mano, con `caddy validate` antes) — reemplaza el `reverse_proxy 127.0.0.1:8050 {` del bloque `handle`:
```
reverse_proxy 127.0.0.1:8050 127.0.0.1:8052 {
    lb_policy first            # un solo color sirve a la vez: sin vaivén entre versiones
    lb_try_duration 30s        # sin upstream sano, la petición ESPERA en vez de dar 502
    lb_try_interval 250ms
    health_uri /up
    health_interval 2s
    health_timeout 2s
    health_passes 2
    health_fails 1
    # … los header_up / header_down actuales, sin cambios
}
```
[P] Si la app redirige `/up` a https, el chequeo activo vería un 301: probar en ensayo y, si pasa, añadir `health_headers` con `X-Forwarded-Proto https`. [P] Sintaxis validada contra la 2.11.4 antes de recargar.

**Compose** (`docker-compose.prod.yml`): `app` se convierte en dos servicios idénticos con ancla YAML:
- `app-azul`: `container_name: seguridad-graneros-app-frankenphp-azul`, `ports: 127.0.0.1:8050:8000`, `image: ${APP_IMAGE_AZUL}`.
- `app-verde`: `…-verde`, `127.0.0.1:8052:8000`, `image: ${APP_IMAGE_VERDE}` (8052 está libre [V]).
- Ambos: `stop_grace_period: 40s` (Octane tiene `max_execution_time` 30 s) y volumen nuevo `seguridad-graneros_assets` (2.4).
- Las dos imágenes vigentes se guardan en `.despliegue.env` (no secreto, junto a `.ultimo-sha-desplegado`) y el color que sirve en `.color-activo`.

**Entrypoint** (`docker/docker-entrypoint.prod.sh`): añadir `view:cache` y `event:cache` antes de Octane (hoy los corre el workflow después, contra el contenedor ya sirviendo) y copiar los assets al volumen.

**Workflow** — nueva secuencia del paso:
1. Guardas actuales (orden, clave de Redis), respaldo, `pull`.
2. `build transcriptor vision` **solo si** `git diff --quiet $SHA_ANTERIOR $SHA -- transcriptor vision` dice que cambiaron, y **antes** de migrar (reduce la convivencia de 14 min a ~1 min).
3. Migración (solo aditiva, 2.3) con la imagen nueva.
4. `up -d --no-deps app-<inactivo>` con la imagen nueva; `esperar_sano` + `curl 127.0.0.1:<puerto>/up`.
5. Dentro del color nuevo, todavía sin tráfico: Shield, seeders, `permission:cache-reset`, comprobación de `reverb-meta`. Si algo falla: se apaga el color nuevo y **producción nunca se enteró**.
6. Esperar 6 s (dos sondeos de Caddy) y `compose stop` del color viejo: Caddy pasa el tráfico al sano. El contenedor viejo queda detenido, no borrado.
7. Worker y Reverb (sección 3). Escribir `.color-activo`, `.ultimo-sha-desplegado`.
- Desaparecen `--force-recreate` sobre `app`, el `octane:reload` y el `restart worker reverb`. `CONTENEDOR_APP` y `$EJEC` pasan a depender del color.

### 2.3 Migraciones: expandir / contraer
Regla: **toda migración debe poder correr con la versión anterior del código todavía sirviendo.**
- Permitido en la misma entrega que el código: tabla nueva, columna nueva anulable o con valor por defecto, índice nuevo (en tablas grandes, `ALGORITHM=INPLACE, LOCK=NONE`).
- Prohibido en la misma entrega: borrar o renombrar columna o tabla, cambiar tipo, añadir `NOT NULL` sin valor por defecto, restricción que el código viejo viole.
- Un renombre son tres entregas: (1) añadir la nueva y escribir en ambas, (2) rellenar y leer de la nueva, (3) borrar la vieja. El relleno de datos va en un comando o job, no en la migración.
- Candado en CI: un test que falle si una migración nueva contiene `dropColumn|renameColumn|dropIfExists|->change()` sin el comentario `// contraer: el código que la usaba salió en <versión>`.
- `APLICAR_MIGRACIONES` se mantiene como compuerta humana. Volver el código atrás sigue sin revertir el esquema: con migraciones aditivas no hace falta.

### 2.4 Sesiones, caché y assets
- Sesiones/caché/colas: ya compartidas en Redis [V]; las dos versiones leen lo mismo. Regla nueva: quien cambie la forma de un valor cacheado o de un job en cola cambia también su clave/clase (el job viejo en cola lo ejecutará el worker nuevo).
- Assets: volumen `seguridad-graneros_assets` montado en `public/build/assets`. La imagen guarda su copia en otra ruta y el entrypoint hace `cp -n` al volumen; poda de archivos con más de 30 días. Así cualquiera de los dos colores sirve los trozos con hash de la versión anterior. `manifest.json` sigue saliendo de cada imagen.
- Inertia (consola) detecta el cambio de versión y recarga la página en la siguiente navegación; `lb_policy first` evita que eso ocurra en vaivén [I].

### 2.5 Vuelta atrás y lo que no es cero
- Durante ~10 min el color viejo queda **detenido pero intacto**: volver es `compose start` del viejo + `stop` del nuevo (sin `pull`, ~15–20 s de arranque sin corte, porque el nuevo sigue sirviendo hasta que el viejo esté sano). Disparo manual con SHA anterior: igual que hoy.
- No es cero [I]: una petición ya en curso de más de 40 s se corta; una escritura (POST) que salga por una conexión viva justo cuando el color viejo cierra puede dar un 502 (ventana de milisegundos). Aceptable; se mide en ensayo.

## 3. Worker y Reverb

### 3.1 Worker (Horizon)
- No conviene tener dos maestros Horizon a la vez (lo dice el propio `supervisord.conf`): el recambio es **parar drenando y arrancar**.
- Cambios: `stop_grace_period: 330s` en `worker` (mayor que el `timeout` máximo de 300 s); el despliegue corre `horizon:terminate` y espera a que el contenedor salga solo; luego `up -d --no-deps worker` con la imagen nueva. Un solo reinicio, no dos.
- Qué se pierde: nada. Los trabajos se acumulan en Redis y se procesan al volver. **Demora**: lo que tarde el trabajo en curso (normalmente segundos; hasta 5 min si hay una transcripción) + ~15 s de arranque. Un aviso encolado en esa ventana sale con ese retraso. `schedule:work` puede saltarse un minuto [I].
- Mejora posterior: separar `schedule:work` en su propio servicio para que no caiga con Horizon.

### 3.2 Reverb
- **No puede ser cero.** Reverb guarda las conexiones en memoria de un solo proceso: reemplazarlo las cierra todas. Lo que sí se puede: que ocurra pocas veces, dure poco y no se pierda estado.
- Qué hace hoy el cliente [V, leyendo `resources/js/consola/sala/echo.ts` y `useSalaEnVivo.ts`]: pusher-js reconecta solo; la sala muestra «conectando» y solo pasa a contingencia (consulta `GET /consola/sala/estado` cada 10 s) si lleva **más de 10 s** sin conexión. Solo si llegó a «caído» pide reconciliar al volver. **Defecto:** un corte de menos de 10 s —el caso típico de un despliegue— reconecta **sin reconciliar**: los eventos emitidos en ese hueco se pierden en silencio hasta el siguiente evento. El panel Filament (`echo.js`, `mapa.js`, `aviso-denuncia.js`) no tiene reconciliación alguna. Además el servidor pausa la emisión 30 s tras una caída (`broadcasting.pausa_tras_caida_segundos`) [V el valor; I el efecto sobre el despliegue].
- Recomendado (reinicio corto y poco frecuente):
  1. Quitar el segundo reinicio: **de dos cortes a uno**.
  2. Reiniciar Reverb **solo si cambió lo que él carga**: `git diff --quiet $SHA_ANTERIOR $SHA -- composer.lock config/reverb.php config/broadcasting.php Dockerfile docker/`. La mayoría de las entregas quedaría con **cero cortes de WebSocket**. Reverb no ejecuta el código de la app para autorizar canales (eso es HTTP) [I].
  3. Cliente: reconciliar en **toda** reconexión, no solo tras «caído» (una consulta con retardo aleatorio). Lo mismo en el mapa y el aviso de denuncia del panel.
  4. Caddy: `lb_try_duration 10s` en la ruta `@reverb` para que el intento de reconexión espere al proceso en vez de recibir 502.
- Descartado por ahora: segundo proceso Reverb con `REVERB_SCALING_ENABLED` y traspaso. Los clientes igual se desconectan una vez; solo acorta el hueco de ~5 s a ~1 s, a cambio de dos puertos y pub/sub. Con decenas de clientes no lo vale.

## 4. Ambiente de ensayo

**Recomendación: en el Xeon, con datos de demostración.**
- Por qué no en el VPS: quedan 4 GB y ya hay swap; el ensayo completo sin transcriptor cuesta ~1,2 GB reales (topes: ~3,7 GB) y con transcriptor +3,3 GB. Competiría por memoria con la central de emergencias y compartiría Caddy y runner. Un ensayo que tumba producción es peor que no tenerlo.
- Por qué datos de demostración: `laravel-anonimizacion` **no anonimiza bases** [V, su README]: enmascara RUT/teléfono/correo en textos que salen a servicios externos y no detecta nombres ni direcciones. Una «copia anonimizada» exigiría una herramienta nueva y un error deja datos de vecinos en una máquina personal. El repo ya trae `DemoContextoSeeder`, `DemoLimpieza` y `VehiculosSeeder`. Regla: **ningún volcado de producción sale del VPS**.
- Isla: proyecto compose `seguridad-ensayo` con el **mismo** par de archivos de producción y el mismo script azul/verde (el ensayo también ensaya el despliegue). Volúmenes y red propios, puertos 8250/8251/8252, etiqueta `xeon.conservar=true` (la poda horaria borra contenedores de prueba de más de 24 h). transcriptor/vision: apagados o con modelo chico.
- Secretos propios: `APP_KEY`, claves de Reverb y de Redis distintas de producción, en `seguridad/ensayo.enc.env` del repo de secretos. Correo en `log`, sin proveedores reales de notificación ni tokens de producción.
- Despliegue automático: `ensayo.yml` con `workflow_run` del CI en `develop` → construye `ghcr.io/…:develop-<sha>` → job en un runner propio del Xeon (etiqueta `ensayo`, lanzado con `env -i`), environment `ensayo` sin revisor, migraciones siempre aplicadas, `migrate:fresh` + seeders demo a pedido.
- Dominio y acceso [P]: `ensayo-seguridad.municipalidadgraneros.cl`. El APK de prueba solo acepta `https://*.municipalidadgraneros.cl` o localhost [V, `tools/fijar-servidor-terreno.mjs`]. Propuesta: bloque en el Caddy del VPS, restringido con `remote_ip` a la VPN (`10.8.0.0/24`) y a la red de Tailscale, que reenvía al Xeon por Tailscale (el VPS ya tiene `tailscale0` [V]). Falta confirmar que los clientes de la VPN lleguen a ese nombre por el túnel; si no, hace falta DNS interno o certificado por DNS-01 (el Caddy actual no trae ese módulo [V]).
- Teléfono de prueba: `apk.yml` ya acepta `variante=prueba` y `servidor=<url>` [V]. Pero el APK de prueba usa el **mismo** `applicationId` que el de producción [V, `android/app/build.gradle`]: no conviven en un teléfono. O teléfono dedicado, o añadir `applicationIdSuffix ".ensayo"` y otro nombre/ícono.
- Costo: ~1,5–2 GB de RAM y ~10 GB de disco en el Xeon; +1 bloque en el Caddy del VPS.
- Riesgos: el Xeon no es 24/7 (reinicios, CI, poda) → el ensayo puede estar caído y hay que avisarlo en vez de bloquear entregas; el VPS pasa a depender de Tailscale para ese nombre (solo ese); alguien podría confundir ensayo con producción → franja visible «ENSAYO» y color distinto en la app.

## 5. ¿Sirve para los demás sistemas?
Sí. El mismo `--force-recreate`/`up -d` + `octane:reload` aparece en los workflows de despliegue de 11 repos más [V, por búsqueda]: atencionvecino, control-acceso, discapacidad, dispositivos, ferias-api, licencias, paginaweb, plataforma (3 servicios), rrhh, web y el propio scaffold (`desplegar.yml`, con `container_name` fijo igual).
Qué cambiaría en `scaffold-laravel-filament-pwa`:
- `docker-compose.prod.yml`: `app-azul`/`app-verde`, `stop_grace_period`, volumen de assets; `PUERTO_BASE` y `PUERTO_BASE+2` en `scaffold.json`.
- `desplegar.yml`: el paso de despliegue pasa a un script versionado y probado con bats (`deploy/desplegar-azul-verde.sh`) en vez de 480 líneas de bash dentro del YAML; cada repo solo declara nombres y puertos.
- Entrypoint con todas las cachés antes de Octane; fragmento de Caddy documentado; test candado de migraciones en `laravel-muni-candados`.
- Sistemas sin tiempo real ni colas críticas solo necesitan la sección 2. Los que hoy no despliegan solos (6 solo construyen imagen) lo reciben al adoptar el script.

## 6. Plan por etapas (cada una se despliega y se revierte sola)

| # | Etapa | Qué cambia | Esfuerzo | Cómo se revierte |
|---|---|---|---|---|
| 0 | Amortiguar | Caddy del host: `lb_try_duration 30s` en app y 10 s en Reverb, con el upstream único de hoy. Convierte el 502 en espera | 0,5 día | Restaurar el Caddyfile anterior |
| 1 | Dejar de dañar | Quitar el `restart worker reverb` duplicado; `stop_grace_period` en worker y app; `horizon:terminate`; construir transcriptor/vision antes de migrar y solo si cambiaron; reconciliar en toda reconexión | 1–2 días | Revertir el PR |
| 2 | Ensayo | Isla en el Xeon, `ensayo.yml`, datos demo, dominio, APK de prueba | 3–5 días | Apagar la isla; no toca producción |
| 3 | Azul/verde | Compose, entrypoint, volumen de assets, script nuevo, Caddy con dos upstreams. Primero en ensayo, midiendo con un sondeo de 5 peticiones/s durante el recambio | 3–4 días | Caddy vuelve a un upstream y el workflow al paso anterior (el puerto 8050 no cambia) |
| 4 | Reverb condicional + candado de migraciones | Reinicio solo si cambió lo que carga; test de migraciones en CI | 1–2 días | Revertir el PR |
| 5 | Scaffold y demás islas | Script compartido; adopción repo por repo | 2–3 días + 0,5–1 por repo | Por repo |

Riesgos del plan:
- El Caddy del host es único para las 10 islas: un error de sintaxis las afecta a todas. `caddy validate` y copia previa siempre.
- La API de administración de Caddy escucha en `127.0.0.1:2019` [V]: cualquier usuario local —también los dueños de isla— podría reconfigurar el proxy [I, no probado]. Conviene `admin off` o un socket Unix con permisos, independiente de este proyecto.
- Azul/verde duplica la memoria de `app` unos minutos: con 4 GB libres cabe, pero no si se montara además el ensayo en el VPS.
- El script de despliegue actual tiene mucha lógica delicada (clave de Redis, guarda de orden, trampa de vuelta atrás): hay que portarla con pruebas, no reescribirla de memoria.
- Sin tráfico en las ventanas de despliegue no hay medición pasiva: la prueba de «sin corte» tiene que ser un sondeo sintético, y debe quedar como paso del propio despliegue.

## Decisiones para el dueño

1. **¿Dónde vive el ensayo?** (a) Xeon con entrada por el Caddy del VPS — *recomendado*; (b) en el VPS, sin transcriptor, aceptando menos margen de memoria en producción; (c) ampliar la RAM del VPS y ponerlo ahí.
2. **¿Con qué datos?** (a) Solo datos de demostración — *recomendado*; (b) copia anonimizada de producción, que exige construir una herramienta de anonimización de base (hoy no existe) y dejarla solo en el VPS.
3. **¿Cuánto invertir en Reverb?** (a) Un reinicio corto y solo cuando haga falta + reconciliación siempre — *recomendado*; (b) segundo proceso con traspaso (más piezas, el hueco baja de ~5 s a ~1 s).
4. **¿Las migraciones aditivas pasan a ser regla con candado en CI?** (a) Sí, y `APLICAR_MIGRACIONES` sigue manual en producción — *recomendado*; (b) sí, y además se aplican solas cuando el candado pasa; (c) no, y se acepta una ventana de mantención para entregas con migración.
5. **¿El teléfono de prueba?** (a) Teléfono dedicado con el APK de prueba — *recomendado para empezar*; (b) añadir un sufijo al identificador de la app para que ensayo y producción convivan en el mismo teléfono (cambio en Android, ~0,5 día).
