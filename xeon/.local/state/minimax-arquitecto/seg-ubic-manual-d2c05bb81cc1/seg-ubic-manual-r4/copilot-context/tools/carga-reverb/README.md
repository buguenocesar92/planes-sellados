# Prueba de carga de Reverb

Backlog: `docs/superpowers/backlog/2026-09-23-sala-y-ecosistema-ideas.md:167`. Diseño completo:
`docs/superpowers/specs/2026-09-27-carga-reverb-design.md`.

Simula **N operadores** conectados a la sala (`/consola/sala`) y **M patrullas** reportando
posición en rondas, y mide cuánto tarda Reverb en entregar cada evento a cada operador (p50/p95/p99)
y cuántos errores hubo. Sólo corre en `local` o `testing` — misma barrera que `php artisan demo:turno`.

## Cómo correrla

Desde el checkout del repo, con el `docker-compose` de desarrollo arriba:

```
docker compose -f docker-compose.yml -p seguridad-nivelar exec app \
  php artisan carga:reverb --operadores=5 --patrullas=8 --rondas=4 --ritmo=15
```

- `--operadores` (1–30, por defecto 5): cuántos "operadores de sala" simulados escuchan.
- `--patrullas` (1–50, por defecto 8): cuántos móviles reportan posición.
- `--rondas` (1–100, por defecto 4): cuántas veces reporta cada móvil.
- `--ritmo` (segundos, 1–120, por defecto 15 — el intervalo real de la app de terreno): baja este
  número para una corrida corta de prueba; el valor por defecto ya es el real, así que una corrida
  con los valores por defecto tarda aproximadamente `rondas × ritmo` segundos más el margen de
  arranque y de cierre.
- `--limpiar`: borra cualquier resto de una corrida anterior (usuarios `carga+operador-N@…` y
  móviles `CARGA-N`) y termina, sin generar carga.
- `--conservar`: no borra los operadores ni los móviles de esta corrida al terminar (para
  inspeccionarlos a mano en el panel o en la base). La corrida siguiente sin `--conservar` los
  borra igual.

El comando lee la configuración de Reverb que ya usa el resto del sistema
(`config/broadcasting.php`). Sólo si la app no escucha en el puerto 8000 (un `artisan serve` de
desarrollo, por ejemplo) se indica dónde firmar los canales con
`CARGA_REVERB_AUTH_URL=http://127.0.0.1:PUERTO/broadcasting/auth`.

Para que la cifra sea la de la sala real, el comando tiene que correr con la MISMA cola que la app
(`QUEUE_CONNECTION=redis` y Horizon o un `queue:work` arriba): los eventos de posición son
`ShouldBroadcast`, o sea que pasan por la cola. Con `QUEUE_CONNECTION=sync` se mide sólo el despacho
y Reverb, sin la cola.

## Qué hace por dentro

1. El comando artisan crea N usuarios de demo con el rol `operador` (el mismo permiso que exige
   `Broadcast::channel('central')`) y una sesión web cada uno (`SesionDeOperador`), y M vehículos de
   demo.
2. Arranca `medir-latencia.mjs` como proceso hijo. Ese script usa `laravel-echo` + `pusher-js` —ya
   están en `package.json`, no se agregó ninguna dependencia— para abrir N conexiones reales a
   Reverb, cada una autenticada con SU sesión web (cookie cifrada y token CSRF), la misma que un
   navegador tendría tras iniciar sesión y pasar el MFA. No puede ser un token de Sanctum: los
   canales de la central se firman sólo con el guard `web` (`routes/channels.php`,
   `CanalesPorTokenSoloDeTerreno`), y con un token cada `/broadcasting/auth` daba 403.
3. En cuanto el script avisa que los N operadores están suscritos al canal `central`, el comando
   hace que los M vehículos reporten posición (`Vehiculo::registrarPosicion()`, el mismo método
   que usa la app de terreno) en rondas, cada `--ritmo` segundos.
4. El comando anota, por cada posición, el instante justo antes y justo después de llamar a
   `registrarPosicion()`; cada operador anota cuándo recibió cada evento. Al terminar (todas las
   entregas esperadas llegaron, o se acabó el tiempo), el comando cruza ambas listas y calcula
   p50/p95/p99 (`App\Support\CargaReverb\Percentiles`) de la latencia total y de sus dos tramos:
   el despacho en PHP y lo que pasa después (cola, Reverb, red). `actualizado_en` no sirve para
   medir: viaja en segundos enteros y sumaba hasta un segundo a cada muestra; el resumen lo sigue
   mostrando sólo como referencia.
5. El comando borra los operadores, sus sesiones y los móviles de la corrida (salvo `--conservar`).

## Por qué el cliente que mide es Node y no PHP

Medir la LLEGADA de un evento por WebSocket necesita mantener una conexión abierta y reaccionar a
lo que llega — justo lo que un cliente Pusher/Reverb hace, y que PHP no trae de fábrica ni en este
proyecto ni en el ecosistema (Livewire/Filament son server-rendered). En vez de escribir un cliente
WebSocket a mano en PHP, se reusa el que YA existe en el repo y ya está probado en producción: el
mismo par `laravel-echo`/`pusher-js` que usa la sala (`resources/js/consola/sala/echo.ts`) y, más
cerca de este caso —un cliente sin sesión de navegador—, la app de terreno
(`resources/app-terreno/tiempo-real.js`). Node ya está en la imagen `app` (Octane/FrankenPHP no lo
necesita para servir, pero `npm run build` sí corre ahí durante el build): `docker compose exec app
node -v` lo confirma. Cero dependencias nuevas, ni en `composer.json` ni en `package.json`.

## Por qué se conecta a `reverb:8080`, no al host que usa el navegador

El comando y el script Node corren DENTRO del contenedor `app` (el mismo proceso que sirve Octane
en el puerto 8000, publicado al host en `127.0.0.1:8060` en este checkout). Desde ahí, el Reverb de
desarrollo se alcanza directo por el nombre del servicio de `docker-compose.yml`, `reverb`, puerto
`8080` — el mismo host/puerto que ya usa el propio Laravel para PUBLICAR eventos
(`config('broadcasting.connections.reverb.options')`, `REVERB_SERVER_CONNECT_HOST`/`_PORT`). El
navegador real, en cambio, entra por `config('broadcasting.connections.reverb.cliente')`
(`REVERB_HOST`/`REVERB_PORT`, el puerto publicado al host, distinto en cada checkout): eso es lo
que usa `resources/js/consola/sala/echo.ts` para una pestaña de verdad, pero un cliente que corre
en el MISMO contenedor que Reverb no necesita pasar por el host público. Verificado a mano antes de
escribir el comando: `docker compose exec app node -e "require('net').createConnection(8080,
'reverb', ...)"` conecta, y `curl -X POST http://127.0.0.1:8000/broadcasting/auth` con un token de
un usuario de demo devolvió `200` con la firma del canal cuando el endpoint aún aceptaba tokens
comodín; hoy la firma va con la sesión web del operador simulado y su token CSRF.

## Qué NO mide

- No abre un navegador ni React: es tráfico de servidor a servidor. La UI de la sala se verifica
  aparte (Playwright, `revisor-a11y`).
- No genera incidentes ni asignaciones, sólo `vehiculo.posicion` (lo que pide el ítem del backlog).
  Si hace falta medir el canal de incidentes, el mismo patrón (plan JSON + `medir-latencia.mjs`)
  se extiende cambiando `evento`/`canal` en el plan; no hay nada de esto específico de posición
  salvo la generación de la carga en el comando artisan.
- No mide con el Reverb de producción ni con la latencia de red real hacia un navegador: mide la
  capacidad de Reverb mismo y del despacho de eventos del servidor, con la varianza de red interna
  del `docker-compose` de desarrollo.
