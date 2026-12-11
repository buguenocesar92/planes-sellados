# seg-tel-f1f2 — telefonía 1511: registro de llamadas y API firmada para Asterisk (F1 + F2)

Worktree `/home/cesar/ai-worktrees/seg-telefonia`, rama `feature/telefonia-1511`. Parte de `feature/registrar-incidente-sala` y tiene fusionado `feature/telefonia-1511-lab-asterisk` (`infra/asterisk/`). Base = HEAD actual. Sin push: César ordenó no empujarla hasta que el release esté desplegado. Antes de empezar, leer la orden entera: `~/Dev/reports/muni/orden-telefonia-1511-20261130.md`.

## Diagnóstico

- **Lo que ya hace Asterisk** (`infra/asterisk/templates/extensions.conf.tpl:28-55`) es enrutar el 1511 localmente:
  - al entrar la llamada lanza en segundo plano `asterisk-hook.sh evento <call_id> <telefono_origen>`;
  - decide el destino (101/102) con el último horario bueno;
  - marca 20 s con failover;
  - al colgar lanza `asterisk-hook.sh finalizar <call_id> <telefono> <destino> <duracion>`.
- **Lo que falta en Asterisk:**
  - no hay evento «contestada», así que no se ven los estados timbrando → contestada → finalizada;
  - `finalizar` no informa si se contestó ni cuántos segundos se habló (`DIALSTATUS`, `CDR(billsec)`);
  - `evento` sale antes de decidir el destino.
- **La firma** (`infra/asterisk/scripts/lib-firma.sh`) es HMAC-SHA256 hex de `"<ts>.<nonce>.<METODO>.<ruta>.<cuerpo>"` con `TELEFONIA_HMAC_SECRETO`. Las cabeceras son `X-Timestamp` (epoch), `X-Nonce` (32 hex) y `X-Firma`. La ruta va con prefijo, sin host ni query (por ejemplo `/api/telefonia/evento`). Laravel debe recomponer exactamente esa cadena.
- **Rutas que llama Asterisk** con `TELEFONIA_URL_BASE` (por ejemplo `http://100.88.136.51:<puerto>/api/telefonia`):
  - `GET …/horario`;
  - `POST …/evento`;
  - `POST …/finalizar`;
  - `POST …/contestada`, nuevo en este plan.
- **Moldes a seguir en la app:**
  - ajustes editables con auditoría: `app/Support/Publico/TelefonoDeEmergencia.php` (tabla `ajustes`, caché, validación al guardar y al leer, `Activity` del cambio);
  - Data classes de la sala: `app/Data/Consola/Sala/`;
  - eventos en vivo: `app/Events/IncidenteCreado.php` (`ShouldBroadcastNow` + `ShouldDispatchAfterCommit`, canal privado `central`);
  - autorización del canal: `routes/channels.php`;
  - limitadores: `AppServiceProvider` y `config/`;
  - `RedDeOrigen`: `app/Support/Seguridad/RedDeOrigen.php`.
- **Base de datos:** MariaDB, así que `json`, no `jsonb`. PHP ^8.4. Tipos TS generados desde Data classes, nunca a mano.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: se reutilizan los moldes existentes (middleware, acción, evento, Data). No se introduce un patrón nuevo.

## Tarea 1 — Infra: hook «contestada» y finalizar con estado y segundos hablados

- `templates/extensions.conf.tpl`: `Dial(PJSIP/${DESTINO},20,U(sub-contestada-1511^${LLAMADA_ID}^${DESTINO}))`, en ambos `Dial`. La subrutina corre en el canal llamado al contestar, lanza `asterisk-hook.sh contestada <call_id> <telefono> <destino>` en segundo plano y hace `Return()`. **No bloquea** el puente.
- `sub-finalizar-1511` agrega dos argumentos:
  - el estado (`${DIALSTATUS}`: ANSWER, NOANSWER, BUSY, CANCEL, CHANUNAVAIL);
  - los segundos hablados (`${CDR(billsec)}`).
- `asterisk-hook.sh` acepta `contestada`, y en `finalizar` los campos opcionales `estado_marcacion` (lista blanca `[A-Z]`) y `segundos_hablados` (dígitos).
- **Tests bats** (`infra/asterisk/tests/hook.bats` y `dialplan.bats`):
  - `contestada` va en segundo plano;
  - `U(` en los dos `Dial`;
  - la subrutina termina en `Return()`;
  - el cuerpo de `finalizar` incluye los campos nuevos y sanea su contenido.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-tel-f1f2 1 [--rojo] 'bats infra/asterisk/tests'`

Commit: `feat(telefonia): hook al contestar y finalizar con estado y segundos hablados`.

## Tarea 2 — F1: modelo de datos y ajustes

**Archivos:**
- **Migración** `llamadas_1511`:
  - `id` ULID; `call_id` string único (el linkedid saneado);
  - `telefono_origen` (E.164 normalizado), cifrado con el cast `EncryptedSeguro` del repo, y `telefono_indice` (índice ciego HMAC, como `reportante_rut_indice` en `Incidente.php`) **indexado**, para buscar el historial sin descifrar;
  - `estado` (enum `EstadoLlamada1511`: `timbrando`, `contestada`, `no_contestada`, `finalizada`);
  - `destino_enrutado` (string corto) y `modo_enrutamiento` (enum `ModoEnrutamiento1511`: `horario`, `forzado_sala`, `forzado_guardia`, `respaldo`);
  - `incidente_id` (FK nullOnDelete);
  - `recibida_en`, `contestada_en`, `finalizada_en`, `duracion_segundos` y `segundos_hablados`;
  - `grabacion_path` nullable (hoy siempre null) y `metadata` json nullable, sin PII.
- `app/Models/Llamada1511.php` y la relación `llamadas1511()` en `Incidente`.
- `app/Support/TelefonoChileno.php` si no existe: búscalo con `grep -rn "class TelefonoChileno" app`. Si existe, se reutiliza para normalizar a E.164.
- **Ajustes «Telefonía 1511 y guardias»**, con el mismo mecanismo que `TelefonoDeEmergencia`:
  - `modo` (`horario`, `sala`, `guardia`);
  - horario semanal: franjas día/hora → `sala` o `guardia`, en America/Santiago;
  - `anexo_sala` (101) y `anexo_guardia` (102);
  - `grabar_llamadas` = **false** por defecto, solo lectura en esta fase;
  - con auditoría del cambio.

  Sin UI de edición en esta fase: se guardan por tinker o seeder de laboratorio.
- `config/telefonia.php`: `hmac_secreto` (env `TELEFONIA_HMAC_SECRETO`), `ventana_segundos` (60), `redes_permitidas` (env `TELEFONIA_REDES`, por defecto `127.0.0.1/32,100.64.0.0/10`) y límites de throttle. Las variables van a `.env.example` solo con su nombre.

**Tests (Pest):**
- la migración crea la tabla con su índice único;
- el teléfono queda cifrado en la columna cruda y el índice ciego permite buscar;
- el horario decide `sala` o `guardia` por día y hora en America/Santiago, incluido el cruce de medianoche;
- los modos forzados ganan;
- `grabar_llamadas` nace en false;
- un cambio de ajuste deja `Activity`.

Verificación: `verificar.sh seg-tel-f1f2 2 [--rojo] '~/bin/carga-segura seg-tel-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-telefonia tests/Feature/Telefonia'`

Commit: `feat(telefonia): llamadas del 1511 con teléfono cifrado, enrutamiento por horario y ajustes auditados`.

## Tarea 3 — F2: API firmada

**Archivos:**
- **Middleware `VerifyTelefoniaHmac`:**
  - la IP de origen debe estar en `redes_permitidas` (CIDR) → si no, 403;
  - exige las tres cabeceras;
  - `X-Timestamp` a ±60 s;
  - `X-Nonce` de 32 hex, **no repetido**: se guarda en caché con `Cache::add` durante la ventana más un margen; si ya existe → 401;
  - recompone `ts.nonce.METODO.ruta.cuerpo`, con la ruta tomada de `$request->getPathInfo()` con el prefijo tal como llega y el cuerpo crudo de `$request->getContent()`;
  - compara con `hash_equals`;
  - cualquier falla → **401 uniforme**, sin detalle.
- Limitador `telefonia` por red con `RedDeOrigen`.
- **Rutas** (`routes/api.php` o un archivo propio), sin sesión ni CSRF, con el middleware y el throttle:
  - `GET /api/telefonia/horario`;
  - `POST /api/telefonia/evento`;
  - `POST /api/telefonia/contestada`;
  - `POST /api/telefonia/finalizar`.
- **`Api/Telefonia1511Controller`:**
  - `horario` devuelve el JSON que entiende `decidir-destino.sh`. Leer `infra/asterisk/scripts/decidir-destino.sh` y respetar exactamente su formato.
  - Acciones `RegistrarEventoDeLlamada`: `evento` crea la fila `timbrando` de forma **idempotente** por `call_id` (con `Cache::lock` o un único insert con manejo de duplicado); `contestada` la pasa a `contestada` con su hora y destino; `finalizar` la pasa a `finalizada` o `no_contestada` con duración y segundos hablados. Las transiciones son monótonas: un evento atrasado no hace retroceder el estado.
- **Eventos** `Llamada1511Recibida` (una sola vez por `call_id`), `Llamada1511Contestada` y `Llamada1511Finalizada`: `ShouldBroadcastNow` y `ShouldDispatchAfterCommit`, en el canal privado de la sala (el mismo `central`, o uno nuevo autorizado por rol en `routes/channels.php`).
  - El payload es `Llamada1511Data`: id, estado, tiempos, destino, el teléfono **enmascarado** (+56 9 •••• 5678) y el historial resumido.
  - El número completo solo viaja en la Data cuando la Sala lo pide autenticada (F3).
- **Acción `HistorialDelNumero`:** últimas N llamadas y avisos del mismo número, buscados por índice ciego, con `HistorialDeNumeroData`.
- **`php artisan telefonia:simular-llamada {telefono} {--contestar} {--segundos=}`:** firma y llama a los endpoints, para el E2E y la demo sin Asterisk. Lee el secreto de la config y no lo imprime.

**Tests (Pest), en `tests/Feature/Telefonia`:**
- firma correcta → 200;
- firma alterada, timestamp fuera de ventana, nonce repetido (replay), cabecera faltante, IP fuera de las redes, y la firma de `/evento` usada en `/finalizar` → **401** o **403**, con cuerpo uniforme;
- `evento` dos veces con el mismo `call_id` deja **una** fila y emite **un** `Llamada1511Recibida` (`Event::fake`);
- secuencia evento → contestada → finalizar con estados, tiempos y segundos correctos;
- finalizar sin contestar → `no_contestada`;
- evento atrasado no retrocede el estado;
- `horario` devuelve el formato que `decidir-destino.sh` acepta (validar con el mismo `jq` del script si es práctico, o contra un fixture);
- **IDOR del canal:** un usuario sin rol de sala no se puede suscribir (como en `GateMfaBroadcastingTest`);
- el payload en vivo trae el teléfono enmascarado;
- el comando `telefonia:simular-llamada` crea la fila de punta a punta.

Verificación:
- `verificar.sh seg-tel-f1f2 3 [--rojo] '<Pest de tests/Feature/Telefonia>'`
- `verificar.sh seg-tel-f1f2 3 '~/bin/carga-segura seg-tel-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`

Commit: `feat(telefonia): API firmada del 1511 con anti-replay, estados idempotentes y eventos en vivo`.

## Tarea 4 — Docs

`CHANGELOG.md`, en «Sin publicar → Agregado», más `docs/DESPLIEGUE.md`:
- variables nuevas;
- migración;
- las redes permitidas en producción (solo la VLAN de voz);
- la grabación apagada hasta que Jurídica la valide.

Verificación: `verificar.sh seg-tel-f1f2 4 '~/bin/carga-segura seg-tel-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-telefonia tests/Feature/DocumentacionAlDiaTest.php'`

Commit: `docs(telefonia): despliegue y registro de cambios del 1511 (F1 y F2)`.

## Verificación final

- `verificar.sh seg-tel-f1f2 final 'bats infra/asterisk/tests'`
- `verificar.sh seg-tel-f1f2 final '<Pest de tests/Feature/Telefonia y tests/Feature/Consola>'`
- `verificar.sh seg-tel-f1f2 final '~/bin/carga-segura seg-tel-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-tel-f1f2 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

**Reglas:**
- No subir `CARGA_MAX_TRABAJOS`.
- Comandos en primer plano.
- Repetir un comando fallido **idéntico**.
- Una corrida en rojo se registra **solo** con `--rojo`.
- Citar solo archivos que existan.
- Nunca leer ni crear `.env` reales; nunca imprimir secretos.
- **No tocar el contenedor `asterisk-1511` en ejecución:** César lo está usando. Los cambios de plantillas se prueban con bats, sin recrear.

## Fuera de alcance

F3 (la Sala en React), la UI de ajustes, la grabación, el troncal GTD, el entorno local para César (lo arma el arquitecto), push, PR y merge.

## Crítica del plan

Feature con zona sensible (API pública firmada y datos personales). Se sella con ARQ_CRITICA_PLAN=0 por la urgencia de César. La revisión de código pasa por dos casas.

PLAN_LISTO
