# seguridad-graneros — release del 17-nov-2026

**En producción:** `25bd0416` (PR #265 → develop, PR #266 → main). Despliegue: run 44193809720, éxito, 19:59.

## Qué salió
- Segundo factor del paquete común `laravel-muni-mfa` 1.25.2: correo, autenticador, passkey, códigos de recuperación.
- Recorrido en el mapa sin trazo cruzado (carrera de `Http::pool`), caché v3.
- API de terreno: cupos separados (rastro / acciones), rastro por lotes, `Retry-After`; el cierre de turno ya no se bloquea.
- Evidencia en el panel: audio con transcripción en el procedimiento; procedimientos en incidente y turno.
- Usuarios: cambiar roles cierra sesiones; patrullero excluyente; pantalla web `/app-de-terreno`.
- CI: excepción puntual de `npm audit` para GHSA-fc5q-39xc-vjpf (picomatch), vence el 2026-12-17.

## Verificado en producción
- Contenedores app, worker y reverb sanos en la imagen `25bd0416`; 0 errores en el log tras el despliegue.
- 5 migraciones aplicadas, 0 pendientes; `APLICAR_MIGRACIONES` devuelta a `false`.
- Assets de Filament 5.11.3 iguales a los del vendor en la imagen.
- Corte medido con sonda externa cada segundo: 502 entre 19:58:14 y 19:58:35 (~21 s) y un 500 a las 19:58:53.
- Caddy del VPS: retirado `header_down Set-Cookie … Secure` del bloque de seguridad (la app ya marca `secure`);
  respaldo `/etc/caddy/Caddyfile.antes-quitar-cookie-seguridad-20261117200303`.
- No probado por el arquitecto: ingreso completo con una cuenta real (el código llega al correo del usuario) y passkey.

## Pendiente
- APK 1.3.7 (los arreglos de la app solo llegan con APK nuevo).
- Segundo release: candados de seguridad (fotos por recurso, último administrador, no-store), seguimiento del rastro,
  pantalla del patrullero con código y tema, desvincular funcionario, alertas, escenarios de terreno, despliegue con
  menos corte, evidencia sin señal, rescate de ramas viejas.
- `HEALTH_TO_ADDRESS` sin definir en producción: las alertas de salud están mudas.
- Planes y diseños: `~/Dev/reports/muni/seguridad-planes-20261117/`.

## Segundo despliegue del día (21:35) — candados de seguridad

**En producción:** `321e5953` (PR #267 → develop, PR #268 → main). Sin migraciones. Contenedores sanos.
Corte medido: 502 entre 21:34:58 y 21:35:11 (~13 s).
Trae: fotos de terreno autorizadas por recurso, último administrador protegido en el modelo, `no-store` en las páginas
del segundo factor, `/admin` lleva a su inicio a quien no entra al panel, enlace a métodos de verificación en la barra de
la sala, aviso de alertas sin destinatario.

## Tercer despliegue — 18-nov 09:50

- PR #272 a `develop` (reemplaza a #269, #270 y #271) y PR #273 a `main`; producción en `d3bc5031`.
- Contenido: recorrido (rastro sin bloquear el cierre, seguimiento, lote concurrente), roles excluyentes y pantalla del patrullero, ajustes y tema, desvinculación de funcionario, alertas técnicas etapa 1.
- Migraciones aplicadas: `crear_ajustes`, `lectura_unica_en_posiciones_vehiculo`, `agregar_desvinculado_en_a_users`. `APLICAR_MIGRACIONES` volvió a `false`.
- Corte medido con sonda de 1 s: 502 entre 09:50:16 y 09:50:39 (unos 23 s) y un 500 aislado a las 09:51:02.
- Verificado después: contenedores sanos, 0 errores en el registro, `/`, `/denuncia` y `/admin/login` en 200, 518 posiciones conservadas.
- Sin probar por mí: un ingreso completo con segundo factor y la desvinculación en producción.

## Cuarto despliegue — 19-nov 01:29

- PR #274 → `develop` (d1d72104), PR #275 → `main` (df0b51af). Imagen `df0b51af` en app, worker y reverb, los tres `healthy`.
- Contenido: denuncia con botón de emergencia y fotos de alta resolución, callejero (328 calles cargadas), sala al día (reconciliación y franja de patrullas), segundo factor de la app de terreno (interruptor `segundo-factor-de-terreno` apagado), ajustes del botón de emergencia (interruptor `boton-de-emergencia` encendido).
- Sin migraciones. `APLICAR_MIGRACIONES` siguió en `false`.
- Corte medido con sonda de 1 s: 502 de 01:29:06 a 01:29:29 (unos 24 s) y un 500 aislado a las 01:29:52.
- Verificado después: `/up` 204, `/denuncia` 200, `/login` 200, 0 migraciones pendientes, 0 trabajos fallidos en la última hora, sin `production.ERROR` en el log del día.
- Retraso del despliegue: el CI estuvo detenido unas tres horas porque la ruta IPv4 del Xeon hacia PyPI se degradó (30 KB/s contra 9 MB/s por IPv6) y la caché de dependencias del CI no cubre pip; los trabajos «Transcriptor» y «Vision» se cancelaban a los 10 min. Se relanzaron cuando la red se recuperó (01:08).
- Etiqueta `v1.3.7` creada sobre `df0b51af`; `apk.yml` en curso. Falta `sincronizar-apk-vps.yml -f tag=v1.3.7 -f version_code=10307`.

### Hallazgo al verificar

En producción el interruptor `denuncia-en-react` está **apagado** desde el 2-oct: `/denuncia` sirve el formulario Blade sin JavaScript. Ahí el botón de emergencia lleva a una página que pide la dirección escrita (no pide GPS) y el campo de dirección no autocompleta. La ubicación por GPS, el selector plegable de tipo de hecho y el autocompletado solo existen en la versión React. `consola-react` también está apagado (solo decide si Despacho, Mapa y Resumen de Filament remiten a la sala).
- APK 1.3.7 (10307) sincronizada al servidor el 19-nov ~01:50: `/api/terreno/version` la ofrece como actualización no obligatoria.

## Quinto despliegue (R5) — 19-nov 08:54

- PR #276 → `develop` (f9ff646a), PR #277 → `main` (7ecf66b9). Imagen `7ecf66b9` en app, worker y reverb, los tres `healthy`.
- Contenido: vista única del caso, teléfono identificado (interruptor `exigir-telefono-identificado` apagado), método fuerte para administradores (interruptor `metodo-fuerte-para-administradores` apagado; Horizon ahora exige `mfa.fuerte`), escenarios de terreno en el CI, evidencia sin señal en la app.
- Migración `crear_dispositivos_de_terreno` aplicada por el workflow con `APLICAR_MIGRACIONES=true` solo para esa corrida (vuelta a `false`). 0 pendientes.
- Primer intento (08:16) cancelado sin tocar producción: el `docker push` a GHCR se colgó 27 min en la última capa (ruta IPv4 degradada del Xeon). Segundo intento correcto.
- Corte medido: 502 de 08:54:29 a 08:54:45 (~17 s) y dos 500 a las 08:55:06.
- Verificado: `/up` 204, `/denuncia` 200, `/login` 200, `POST /api/terreno/token` sin credenciales 422 (no 500), `/horizon` sin sesión 302, 0 trabajos fallidos, sin `production.ERROR` en el log del día.

## Sexto despliegue (R6) — 19-nov 15:12

- PR #278 → `develop` (96673caf), PR #279 → `main` (98a4f0ea). App, worker y reverb `healthy` con la imagen nueva.
- Contenido: vigilancia de avisos (`/salud/avisos`, 404 sin secreto), tablero ampliado (apagado), trazabilidad de lecturas y purgas apagadas, pulido de sala y denuncia con tema oscuro, sugerencia de mismo hecho (apagada), ayuda en pantalla, poda diaria del historial de Salud.
- Migraciones aplicadas por el workflow con `APLICAR_MIGRACIONES=true` solo en esa corrida (vuelta a `false`): `crear_descartes_de_mismo_hecho`, `indice_de_tipo_y_hora_en_incidentes`. 0 pendientes.
- El primer CI de `main` cayó porque la VM del runner perdió la conexión mientras el Xeon estaba sin memoria (contenedores de prueba acumulados); se repitió en verde.
- Corte medido: 502 de 15:11:52 a 15:12:10 (~18 s) y un 500 a las 15:12:36. Cinco «000» sueltos entre 14:57 y 15:11 fueron de la conexión de la sonda (antes del cambio de contenedores).
- Verificado: `/up` 204, `/denuncia` 200, `/login` 200, 0 trabajos fallidos. El historial de Salud (789.307 filas) se poda en la primera corrida de las 02:10.

## Séptimo despliegue (R7) — 20-nov 12:40

- PR #280 → `develop`, PR a `main` (396361fa). Despliegue con menos corte: `worker-lento` separado para transcripción y visión; app, worker, worker-lento y reverb `healthy`.
- Integró el parche CVE-2026-126714 que otra sesión había desplegado (#281/#282). Sin migraciones.
- Corte medido: 502 de 12:40:12 a 12:40:23 (~11 s, antes ~18-24 s) y un 500 a las 12:41:07. Los «000» sueltos son de la conexión de la sonda.
- El primer intento del 19-nov se detuvo porque el contador de pruebas del README quedó desfasado tras integrar R6; corregido en la rama.

## R8 en producción (22-nov, 00:41)

- PR #285 develop → main mergeada (`7dff7d5ea250389c70c8e62baa54d6e1369a1efd`). CI de main: rojo 3 veces por timeouts de Vitest con el Xeon cargado; verde al relanzar.
- «Imagen y despliegue» run 44978918290: el intento 1 falló en la construcción de la imagen sin log disponible (runner caído); el intento 2 terminó en `success`.
- Migración `2026_11_19_090000_agregar_reportero_a_turnos` aplicada (217 ms). `APLICAR_MIGRACIONES` vuelto a `false`.
- Sonda de `/up`: 18 respuestas no-204 (502 y un 500) entre 00:39 y 00:40, durante el cambio de contenedor; después 204.
- Todos los interruptores nuevos quedan en su valor por defecto (apagados). APK 1.3.8 pendiente de la prueba en terreno.
- R9 encolada a continuación (sin migraciones).

## R9 en producción (22-nov, 10:30)

- Release #290 develop → main mergeada (`8909f8ed37bda1bc991c55357a19fbe6ad19be30`). Sin migraciones.
- Antes: el CI de main de la #288 falló 3 veces en `publico-denuncia-pwa.spec.ts:199` (8 combinaciones, `a (paso 0)`): choque entre el enlace «Saltar al formulario» (`z-50`, encima de la cabecera) y una prueba que contaba cualquier solapamiento como tapado. Arreglo `foco-salto-denuncia` (#289): la prueba mide «tapado» como WCAG 2.4.11 y exige que el enlace se vea y reciba el primer Tab; se probó que falla con el enlace en `z-10` (Blade y React). Revisado por Claude y Antigravity (Flash); plan criticado por DeepSeek (objeción de forma respondida con evidencia).
- La #288 se cerró y se reemplazó por la #290: la compuerta no deja mergear a develop con una release abierta.
- «Imagen y despliegue» run 45026578592: intento 1 falló en «Publicar la imagen»; intento 2 `success`.
- Sonda `/up`: 14 respuestas 502/500 durante el cambio de contenedor (10:2x) y 7 timeouts aislados de 1 s entre 10:1x y 11:1x; después 204.
- Interruptores nuevos apagados (`incidentes-en-tiempo-real`, `iconos-de-vehiculos`). La unidad systemd del simulacro de respaldos no se instaló.
