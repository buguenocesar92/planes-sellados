# Plan: correcciones de copilot-review, serie doble opt-in, ronda 1

Repo `/home/cesar/Dev/muni/ferias-api-graneros`, rama `feature/claude-api-inscripciones` (ya integra versiones
nuevas + doble opt-in). Reglas: TDD, commit por tarea `git commit --only -- <rutas>`, español Conventional Commits,
sin Co-Authored-By, sin push. Verificación con `2>&1 | tee -a .superpowers/minimax/copilot-optin-r1/verificacion.txt`:
suite `make test` (contenedor con PHP 8.5.12), PHPStan **dentro del contenedor**
(`docker compose -f docker-compose.yml -f docker-compose.override.yml exec -T app ./vendor/bin/phpstan analyse --memory-limit=2G`;
en el host falla el platform check porque el Xeon tiene PHP 8.4), bats con `PATH=/usr/local/bin:/usr/bin:/bin bats tests/bats`.
No modificar aserciones de tests de aceptación existentes salvo lo que este plan indica.

## Tarea 1 — Bugs reales del repositorio Firestore
- `FirestoreRest.php:~219` confirmar: quitar `tokenHash` de `fields` y dejarlo en `updateMask` para que Firestore lo
  **elimine** (hoy queda `null`). Test con `Http::fake()` que inspeccione el cuerpo del commit: `tokenHash` en
  `updateMask.fieldPaths` y ausente de `fields`.
- `esChoque()` / `esPrecondicionFallida()` (`~523-550`): solo `ALREADY_EXISTS` / `FAILED_PRECONDITION` explícitos en
  `error.status` (o el código gRPC equivalente que da el emulador, documentado) cuentan como conflicto; cualquier otro
  400/409 se propaga como excepción. Tests con `Http::fake()` para: ALREADY_EXISTS → false; FAILED_PRECONDITION → false;
  400 INVALID_ARGUMENT → excepción; 409 ABORTED → excepción.
- Nuevo `tests/Unit/Ferias/FirestoreRestHttpTest.php` con `Http::fake()` (sin emulador) que cubra crear, confirmar y
  reservar/liberar notificación (camino feliz y conflicto). CI: agregar un job/paso que levante el emulador de Firestore
  (imagen o `firebase-tools` con Java) y corra `FirestoreRestTest` con `FIRESTORE_EMULATOR_HOST` (si el runner no lo
  permite, documentarlo en el workflow como paso condicionado a una variable y no fallar el CI por eso).

## Tarea 2 — El emulador nunca en producción
`config/ferias.php` lee `FIRESTORE_EMULATOR_HOST` → `ferias.emulador_host`. En el arranque (provider o el chequeo de
arranque de producción existente `App\Support\Seguridad\ArranqueDeProduccion`): si `app()->environment()` no es
`local`/`testing` y `ferias.emulador_host` no es vacío → excepción que impide arrancar con mensaje claro. Test: en
`production` con la config fijada → lanza; en `local` → no lanza.

## Tarea 3 — Notificar asignación robusto y sin UID en claro
- `InscripcionController` (~420-440): si `espejo()` u otro paso posterior a `reservarNotificacion` falla → liberar la
  reserva, responder 503 `{codigo:"servicio"}`; test que verifica que un segundo intento (con el espejo ya sano) envía.
- `registrarAviso()` (~490-510): en vez del `uid`, `hash_hmac('sha256', $uid, config('app.key'))` truncado a 16; test
  con `Log::spy()` que el uid no aparece.

## Tarea 4 — Token de confirmación fuera de la URL del servidor
- El enlace del correo pasa a `{APP_URL}/api/v1/inscripciones/confirmar#f={feriaId}&i={id}&t={token}` (fragmento: no
  viaja al servidor ni a proxies).
- `GET /api/v1/inscripciones/confirmar` (sin parámetros) devuelve la página Blade con un script inline mínimo (con el
  nonce/CSP que use el scaffold; si la CSP no admite inline, servir un `.js` propio) que copia `f,i,t` del fragmento a
  campos ocultos y luego hace `history.replaceState` para borrar el fragmento. Sin JS: mensaje "Activa JavaScript o
  copia el código" no necesario — mostrar instrucción simple.
- Cabeceras en ambas respuestas de confirmación: `Referrer-Policy: no-referrer`, `Cache-Control: no-store`.
- `POST` igual que hoy (cuerpo `f,i,t`). Logs de esas rutas sin query ni cuerpo.
- Actualizar `DobleOptInTest` SOLO en cómo se extrae el enlace: `enlaceDe()` pasa a leer
  `parse_url($n->enlace, PHP_URL_FRAGMENT)`; y el GET se hace a `/api/v1/inscripciones/confirmar` sin query. Agregar
  asserts: el enlace no tiene query (`parse_url(..., PHP_URL_QUERY)` null) y la respuesta GET trae
  `Referrer-Policy: no-referrer`.

## Tarea 5 — Aviso de privacidad (Ley 21.719) y su huella
- `resources/aviso-privacidad-v1.txt`: enumerar derechos de **acceso, rectificación, supresión, oposición y
  portabilidad**, con el procedimiento ("enviando una solicitud con tu RUT y el detalle de lo que pides a") y el canal
  `fomentoproductivo@municipalidadgraneros.cl` (Fomento Productivo, Municipalidad de Graneros; no inventar otros
  correos ni direcciones). Recalcular el hash
  (`AvisoPrivacidadTest` sigue comparando archivo ↔ constante).
- Asegurar que el doc guarda `avisoHash` (si ya lo hace el controlador, agregar un test que lo pruebe en el flujo
  completo con el valor exacto `AvisoPrivacidad::HASH_V1`).
- Escribir el texto final también en `docs/aviso-privacidad-v1.txt` para que el clon lo copie idéntico.

## Tarea 6 — Cobertura de tests faltante
- `AppCheckDeDesarrollo`: tests unitarios de todas las combinaciones (local+emulador → acepta `dev` y delega lo demás;
  local sin emulador; no local con emulador; delegación al verificador real con `Http::fake`).
- `VerificadoresJwtTest` caída del JWKS: usar un JWT con formato válido (tres segmentos base64url) y
  `Http::assertSentCount(1)`.
- `TextoSeguro`: tests de marcadores Markdown, barra invertida, saltos de línea y vacío.
- `ConfirmacionController`: fallo del repositorio al leer y al confirmar → página genérica, sin correo, sin cambio de
  estado.
- `ConfirmarInscripcion`: nombre de feria con `[x](https://evil.example)` no genera `href` externo.
- Comandos ajustados por Laravel 13.38 (`CodigoDeRescate`, `FeatureCommand`, `GeocodeAddresses`,
  `ProvisionEnvironment`): un test por comando con argumento válido y ausente/ inválido (lo mínimo que ejercite la
  conversión de tipo cambiada).

## Tarea 7 — Despliegue
- `desplegar-isla.sh`: si `.env` tiene `APP_IMAGE=` vacío, reemplazarlo por `APP_IMAGE=ferias-api:isla` (test bats).
- CI: paso que corre `docker compose -f docker-compose.yml -f docker-compose.prod.yml -f deploy/compose.isla.yml config -q`
  (con un `.env` de ejemplo) y `docker run --rm -v $PWD/deploy:/d caddy:2 caddy validate --config /d/Caddyfile.ferias-api --adapter caddyfile`
  (envolviendo el bloque en un Caddyfile mínimo si hace falta).
- `README-despliegue.md` (~181-192): transferir credencial y script a un directorio privado de root
  (`install -d -m 0700 /root/ferias-isla`), nunca `/tmp`; ejecutar la copia de ese directorio.

## Tarea 8 — Documentar la decisión sobre CORS
Comentario en `AppServiceProvider` (~138) y en `ConfirmacionController`: la confirmación no depende de CORS; la protege
el token secreto de un solo uso (hash en servidor, `hash_equals`, vencimiento, transición atómica) y no hay cambios de
estado por GET.

## Estado previo
Un intento anterior fue detenido por falta de memoria y dejó sin commitear cambios de la Tarea 1 en
`.github/workflows/ci.yml`, `app/Ferias/Firebase/FirestoreRest.php`, `tests/Feature/Ferias/ReservaCondicionalTest.php`
y el nuevo `tests/Unit/Ferias/FirestoreRestHttpTest.php`. Revisarlos contra este plan, completarlos y commitearlos como
Tarea 1 (no descartarlos sin revisar).

## Verificación
`make test`, PHPStan en el contenedor, bats, `composer audit` sin avisos.

## Fuera de alcance
Panel del clon (el texto del aviso lo sincroniza el orquestador), despliegue real.

PLAN_LISTO
