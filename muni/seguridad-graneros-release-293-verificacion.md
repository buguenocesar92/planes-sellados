# seguridad-graneros: verificación en vivo de la release #293 (laravel-muni-mfa 1.26.1)

Fecha: 2026-11-23, alrededor de las 16:25 -03. Tarea de solo lectura: no hubo cambios, reruns ni merges, y no se tocó APLICAR_MIGRACIONES.
Sha de main: `c5f75699ea48f6964bc5f529109a15d58acb6e86`

## CI/CD
- CI 45198237380: **success**. Terminó a las 19:07:30Z, tras unas 4 h en cola por contienda de slots en el Xeon. «¿Este árbol ya pasó el CI?» salió en verde, así que se saltaron Pest, Playwright y E2E.
- Imagen y despliegue 45245620927 (workflow_run, mismo sha): **success**, de 19:07:37Z a 19:16:52Z. Sus dos jobs, construir y publicar la imagen e instalar en el VPS, salieron en verde.

## Puntos
1. **OK**. Contenedores e imagen. En `~/repo`, HEAD y `.ultimo-sha-desplegado` son c5f7569. frankenphp, worker, worker-lento y reverb corren `ghcr.io/muni-graneros/seguridad-graneros:c5f75699…`, todos healthy y levantados entre 19:15Z y 19:16Z. vision, transcriptor y redis están healthy. mariadb y osrm figuran como «Up 18 hours» sin healthcheck definido; eso viene de antes y no lo trajo este despliegue.
   La etiqueta OCI `revision` de la imagen dice 26505a0… y no corresponde a ningún commit del repo; probablemente se hereda de la imagen base. Ese valor no sirve para identificar la versión desplegada.
2. **OK**. `/up` responde **204**, tanto en local (127.0.0.1:8050) como en el dominio público. Es lo esperado: `bootstrap/app.php:54` define `/up` con `response()->noContent()`, así que no da 200.
3. **OK**. `migrate:status` no muestra migraciones pendientes. La última es `2026_11_21_000001_crear_canales_mfa_confirmados`, en estado Ran.
4. **OK**. `vendor/composer/installed.json` registra `muni-graneros/laravel-muni-mfa v1.26.1` (ref 088a31efb6ec).
5. **OK**. Config `muni-mfa`:
   - Topes: `intentos_por_dia.maximo=30` (el paquete publica 10), `intentos_por_minuto=5`, `fallos_por_codigo=5`, `reenvios` 3/300 s, `envios_por_ventana` 5/1800 s, y topes de WhatsApp por cuenta, por número y global.
   - Política propia: el middleware `AddCspHeaders:App\Support\Csp\PoliticaDelPanel`; además `ajustes.rol=administrador`.
   - `/mfa/ajustes` sin sesión responde **302 → /login**, tanto en local como en el dominio público. No da 500.
6. **OK, con una nota**. Logs:
   - `storage/logs` (laravel.log, worker.log, schedule.log): 0 ERROR, CRITICAL o Exception desde las 19:00Z. laravel.log no se escribe desde las 01:38Z.
   - `docker logs --since 19:14Z`: 0 en todos los contenedores salvo frankenphp, que tiene 3 líneas `ERROR server is not registered, you must first call frankenphp.Init() with the WithServer() option.` Salieron a las 19:16:13, 19:16:14 y 19:16:15Z, durante el reinicio del despliegue, y no se repitieron después. Lo leo como algo transitorio del arranque de Octane, pero no lo confirmé.
