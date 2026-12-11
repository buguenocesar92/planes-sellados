# Prueba de carga de Reverb — diseño (2026-09-27)

**Sistema:** seguridad-graneros (CAD municipal). **Origen:** backlog
`docs/superpowers/backlog/2026-09-23-sala-y-ecosistema-ideas.md:167` — «Pruebas de carga de
Reverb con N operadores y M patrullas reportando cada 15 s». **Alcance:** una herramienta de
diagnóstico, sólo local/testing, sin superficie ni interruptor Pennant.

## 1. Qué y por qué

La sala (`/consola/sala`) depende de Reverb para todo lo que se mueve sin recargar: posición de
móviles, incidentes, asignaciones. Antes de sumar operadores reales a una central concurrida no
hay forma de saber si Reverb entrega a tiempo con **N** pestañas abiertas y **M** móviles
reportando GPS cada 15 s (el ritmo real de la app de terreno). Esta herramienta genera esa carga
contra un Reverb real (el del `docker-compose` de desarrollo) y mide:

- **Latencia de entrega**: desde que el servidor marca la posición (`ultima_actualizacion`, el
  mismo instante que graba `Vehiculo::registrarPosicion()`) hasta que cada operador conectado la
  recibe por WebSocket. Se reporta en p50/p95/p99.
- **Errores**: fallos de autenticación o de conexión de un operador simulado, y entregas que
  nunca llegaron (se esperan N × M × rondas mensajes; lo que falta a ese total es una entrega
  perdida). Se suma, como diagnóstico aparte, lo que quede en el log del servidor bajo «No se
  pudo emitir el aviso en vivo» (`App\Support\AvisoEnVivo::registrarFallo()`) durante la corrida:
  un fallo ahí es Reverb o Redis cayéndose del lado del que publica, no sólo del que escucha.

No mide UI ni React: es tráfico de servidor a servidor (el «operador» simulado es un cliente
WebSocket, no un navegador). La sala real se sigue verificando con Playwright cuando haga falta.

## 2. Por qué un comando artisan + un script Node, y no algo nuevo

- La generación de carga (abrir N usuarios de demo, M móviles, y llamar
  `Vehiculo::registrarPosicion()` en rondas) es dominio del propio sistema: pasa por los mismos
  servicios que usaría la app de terreno, así que **el comando artisan es el orquestador**, con la
  misma barrera que `demo:turno` (`App\Console\Commands\SimuladorDeTurno`): sólo `local` o
  `testing`, sin `--force`.
- Medir la LLEGADA de un evento por WebSocket necesita un cliente que se suscriba a un canal
  privado de Reverb. PHP no trae uno; **no se agrega ninguna librería nueva**. `laravel-echo`
  (`^2.4`) y `pusher-js` (`^8.6`) ya están en `package.json` — son los mismos paquetes que usa
  `resources/js/consola/sala/echo.ts` y, más cerca de este caso, `resources/app-terreno/tiempo-real.js`
  (un cliente sin sesión de navegador, autenticado con un token de Sanctum en el encabezado, que es
  exactamente lo que necesita un operador simulado). Por eso el cliente que escucha es
  `tools/carga-reverb/medir-latencia.mjs`, un script Node que reutiliza esos dos paquetes tal
  cual, con Node como único runtime (ya instalado en la imagen `app`, comprobado con
  `docker compose exec app node -v`).
- El comando arranca el script como proceso hijo (`Illuminate\Support\Facades\Process`, parte del
  framework, no una dependencia nueva), espera a que los N operadores estén conectados y
  suscritos, genera las rondas de posición, y al terminar lee el resumen que el script imprime
  por stdout. La salida final —p50/p95/p99 y errores— la imprime el comando artisan, que es lo
  que pide el encargo.

## 3. Autenticación del operador simulado

El canal `central` (`routes/channels.php`) exige `$user->can('view_any_incidente')`. Cada
operador simulado es un usuario de demo con el rol `Roles::OPERADOR` (mismo criterio que el
usuario central de `demo:turno`) y un token personal de Sanctum
(`$usuario->createToken('carga-reverb', ['carga-reverb'])`). El script Node firma
`/broadcasting/auth` con `Authorization: Bearer <token>`, sin cookie de sesión — el mismo patrón
que ya usa la app de terreno. Esto además evita el segundo factor: `TwoFactorAuthentication`
exime explícitamente a una sesión autenticada por `PersonalAccessToken` (ver el docblock de esa
clase), que es justamente el mecanismo pensado para clientes sin navegador, no un atajo nuevo.

Verificado a mano antes de escribir el comando (`curl -X POST /broadcasting/auth` con un token de
un usuario de demo real): `200 OK` con la firma del canal, sin 419 ni 401. El detalle completo
(incluida la razón por la que hay que conectarse a `reverb:8080` desde dentro del contenedor
`app`, y no al host público que usa el navegador) queda en el README de `tools/carga-reverb/`.

## 4. Datos que crea y cómo se limpian

- **N usuarios operador**: `carga+operador-{n}@seguridad.test` (dominio reservado RFC 2606, igual
  que `demo:turno`), rol `Roles::OPERADOR`, contraseña al azar que nadie usa, con un token
  Sanctum que el comando revoca al terminar.
- **M vehículos**: `CARGA-{n}`, sin turno ni dotación — el canal `central` recibe la posición de
  cualquier móvil, con o sin turno abierto, así que no hace falta abrir turnos ni crear
  patrulleros para esta prueba.
- Prefijo `carga+`/`CARGA-` distinto del `demo+`/`DEMO-` de `demo:turno`: las dos herramientas
  conviven en el mismo entorno sin que `--limpiar` de una borre lo que dejó la otra.
- El comando limpia SIEMPRE al terminar (usuarios, tokens y vehículos de la corrida), salvo
  `--conservar` (para inspeccionar el estado a mano). `--limpiar` solo, sin generar carga, borra
  cualquier resto de una corrida anterior — mismo criterio de seguridad que `demo:turno --limpiar`:
  nunca toca una fila que no lleve la marca.

## 5. Datos personales (Ley 21.719)

Los usuarios operador y los móviles son ficticios, igual que en `demo:turno`; no hay un solo dato
de una persona real. El script Node no guarda nada en disco: las muestras de latencia viven en
memoria del proceso y se imprimen agregadas (percentiles), nunca una traza por evento con datos
identificables. El token de Sanctum se genera, se usa y se revoca dentro de la misma corrida.

## 6. Accesibilidad

No aplica: es una herramienta de línea de comandos sin superficie web ni Filament.

## 7. Qué mide, en números

- `--operadores` (N, 1–30, por defecto 5): pestañas de sala simuladas.
- `--patrullas` (M, 1–50, por defecto 8): móviles reportando posición.
- `--rondas` (por defecto 4): cuántas veces cada móvil reporta.
- `--ritmo` (segundos entre rondas, por defecto 15 — el intervalo real de la app de terreno);
  configurable para no esperar minutos en una corrida de prueba, documentado como desvío
  deliberado del valor real.
- Salida: p50/p95/p99 en milisegundos, entregas esperadas vs. recibidas, errores de conexión o
  autenticación del lado del operador, y fallos de emisión del lado del servidor (si el log los
  registró durante la corrida).
