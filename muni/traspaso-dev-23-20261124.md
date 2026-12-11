# Traspaso dev-23 → dev-b4 (24-nov-2026, ~13:30)

Scripts y logs en `S=/tmp/claude-1000/-home-cesar-Dev/dba8da93-e8ae-4c09-9c2f-be933bf9f5d6/scratchpad` (abajo, `$S/...`). Los planes de cada carril están sellados en `~/.local/state/minimax-arquitecto/<worktree>-<hash>/<slug>/`. No hay secretos en este documento.

## 1. En curso en este momento

**Serie MFA 1.26.2 + webauthn (`$S/release-1262b.sh`, pid 2020444, log `$S/release-1262b.log`)**
- Paginaweb: el release #183 se mergeó a main a las 12:49 (CI verde). La «Imagen y despliegue» está corriendo y el script espera que termine. Después registra la salud y deja `APLICAR_MIGRACIONES=false`.
- La serie queda **detenida antes de control-acceso**. Saqué la señal: el archivo `$S/autoriza-main-1262` ahora se llama `.pausado`, y el script se queda esperándolo.
  - **Se puede matar** apenas el log muestre `paginaweb-graneros: salud ...`.
  - Para retomar: `mv $S/autoriza-main-1262.pausado $S/autoriza-main-1262`, o hacer cada release a mano.
- Falta la verificación de solo lectura en paginaweb tras el deploy: `laravel-muni-mfa` v1.26.2 en el contenedor y `ReforzarSesionParaAjustes` en la ruta `mfa.ajustes`.
- La prueba de punta a punta la hace César con su cuenta: entrar con un solo factor y abrir `/mfa/ajustes` debe llevar a `/verificar-mfa`, sin 403.

**Orden de la serie (César):** paginaweb → control-acceso → dispositivos → rrhh → discapacidad. Seguridad va en la release propia de dev-b4, con #320.

Estado por repo (PR de 1.26.2 / PR de webauthn):

| Repo | 1.26.2 | webauthn | Siguiente paso |
|---|---|---|---|
| paginaweb | #181 en develop | #184 en develop | release #183 en main; deploy en curso |
| control-acceso | #170 en develop | #174 en develop | release (solo imagen) |
| dispositivos | #136 en develop | #139 abierto, CI pendiente | merge-verde lo mergea; luego release con deploy |
| rrhh | #123 en develop | #127 en develop | release (solo imagen) |
| discapacidad | #132 abierto (1.26.2 + webauthn en el mismo PR), CI pendiente | — | merge-verde lo mergea; luego release con deploy y el paso de respaldos (§4) |
| scaffold | — | #188 abierto, CI pendiente | merge-verde lo mergea (sin release) |
| seguridad | #296 en develop | #320 abierto, CI pendiente | lo integra dev-b4 en su release |

**Vigilantes de merge a develop** (`$S/merge-verde.sh`; mergean solo con todo verde y nunca tocan main):
- pid 1600289 → dispositivos #139
- pid 2020445 → discapacidad #132
- pid 1843396 → scaffold #188

Se pueden dejar corriendo o matar. Hay otros `merge-verde.sh` vivos (scaffold 183/185, discapacidad 133, dispositivos 137, feria 146, seguridad 305) que no lancé yo.

**Carril reanudación de la APK 1.3.8** (`$S/carril-ci.sh`, pid 950871, log `$S/c-apk-reanudacion.log`)
- Rama `bugfix/claude-apk-reanudacion-20261124`, worktree `/tmp/ai-worktrees/seguridad-reanudacion`, último commit d70b8d19.
- Hay 8 commits construidos: tiempo real con tope de 60 s y `reconectarYa`, cola con backoff de 2 a 60 s y respeto del 429, `catch` en `intentar()`, timeout de 15 s en broadcasting/auth, la cola por CapacitorHttp, el mensaje «sin conexión» separado del error del servidor, el E2E de emulador, y el test de 1 999 ms corregido por mí en el replan.
- PR #315 en **borrador**. El CI va 2 verdes y 4 pendientes. El script espera `ci-verde.sh`, que exige «Pint + Pest» y «E2E del APK en emulador Android» en pass, y después revisa con la cadena gemini, copilot, codex y claude.
- **Ojo:** este proceso se lanzó con Fable. Si la revisión pide cambios, la ronda de corrección va a fallar porque Fable no tiene cuota hasta el 29-nov. El script del archivo ya usa Opus, así que en ese caso hay que matarlo y relanzarlo así:
  `setsid nohup bash $S/carril-ci.sh /tmp/ai-worktrees/seguridad-reanudacion apk-reanudacion "fix(terreno): la app reconecta y vacía la cola al volver a primer plano o al recuperar la red"`.
- Va en la APK 1.3.8.

## 2. Carriles sellados que no se han construido (en orden de cola)

Todos salen de develop ef1f1e7f, usan worktrees limpios, tienen la base de test aislada por worktree con `seg-test.sh` y se sellaron sin la crítica de DeepSeek, que no tiene saldo. Con el flujo vigente: Opus para lo complejo o de seguridad, Sonnet para lo medio, Haiku para lo mecánico; revisa Antigravity y confirma Claude. Se lanzan con `$S/carril-ci.sh <worktree> <slug> "<título del PR>"`, que hace push, abre el PR en borrador, espera `ci-verde.sh` y revisa.

1. **Odómetro, fase 1** (`odometro`)
   - Rama `bugfix/claude-odometro-validacion-20261124`, worktree `/tmp/ai-worktrees/seguridad-odometro`. 6 tareas. Constructor sugerido: Sonnet.
   - El campo viene precargado con «Última lectura: N km».
   - El mínimo es la última lectura y solo se suman km.
   - Un salto sobre el tope se rechaza de plano (`odometro_salto_excede`). Lo autoriza solo `corregir_odometro` (supervisor, jefatura o administración), con motivo y activity_log.
   - `kilometraje_actual` es la referencia y se actualiza en cada apertura o cierre válido.
   - La edición manual se unifica en «Corregir lectura del odómetro». El campo del formulario queda de solo lectura.
   - Migración aditiva: 2 columnas de motivo en `turno_vehiculos`, la tabla `reinicios_de_odometro` y el permiso nuevo. Variable opcional `DESPACHO_ODOMETRO_SALTO_MAXIMO_KM=1000`.
   - Ajusta tests existentes: `JefaturaEditaLaFlotaTest` y `FlotaEnElFormularioDeVehiculoTest`.
2. **Odómetro, fase 2** (`odometro-evidencia`, mismo worktree)
   - Hay que volver a sellarlo sobre el HEAD de la fase 1 una vez construida.
   - Contraste con el GPS: si se desvía más de 30 % (con al menos 20 puntos y 2 km), pide motivo y marca para el supervisor.
   - Foto del tablero obligatoria al abrir y al cerrar, con cadena de custodia.
   - El OCR queda fuera.
   - Va detrás del interruptor `odometro-con-evidencia`, que nace **apagado**: la APK vigente no saca la foto de salida.
3. **F1, patrulla por ETA** (`eta-patrulla`)
   - Rama `feature/claude-eta-patrulla-20261124`, worktree `/tmp/ai-worktrees/seguridad-eta-patrulla`. Constructor sugerido: Sonnet.
   - Solo cubre lo que faltaba de `OsrmProximidad`:
     - caché de 30 s por par, con clave HMAC, y una pausa de 15 s tras una caída de OSRM;
     - excluir `DEMO-CARGA-*`, trayendo 3 archivos del PR #305, que sigue abierto;
     - el endpoint `sala.cercanas`, para que la sala no mida en línea recta en el navegador.
4. **F3, avisos repetidos** (`avisos-repetidos`)
   - Rama `feature/claude-avisos-repetidos-20261124`, worktree `/tmp/ai-worktrees/seguridad-avisos-repetidos`. Constructor sugerido: Sonnet.
   - `DetectorDeAvisosRepetidos` compartido: mismo tipo o afín, 200 m y 30 min, solo abiertos y dentro del alcance. Agrupar exige `confirmado: true` y deja activity_log. Sin migración.
   - Cambio visible: la ficha deja de proponer incidentes resueltos o agrupados, y la ventana baja de 60 a 30 min.
   - `vendor/` y `node_modules/` se copiaron de `seguridad-integracion-9`, porque `composer install` dio 404.
5. **Huella nativa 1.3.9** (`apk-huella`)
   - Worktree `/tmp/ai-worktrees/seguridad-huella`, rama `feature/claude-apk-huella-passkey-20261124`. Está **solo creado**: la spec quedó a medias porque César detuvo el subagente. No hay plan sellado.
   - Diseño pedido: BiometricPrompt nativo (BIOMETRIC_STRONG) y una clave en Android Keystore o StrongBox con `setUserAuthenticationRequired` e invalidación al enrolar una huella nueva. Se enrola desde una sesión con 2FA, con attestation, y se liga a `dispositivos_de_terreno`. El desafío se firma con un CryptoObject y el token sale con `segundo_factor_en`. Respaldo con contraseña + 2FA.
   - Revocación desde el panel, al perder el rol, al desvincular y al cambiar la contraseña. Plugin propio sobre `androidx.biometric`, o uno auditado. Sin WebAuthn en el WebView.
   - Constructor: Opus.

## 3. Hecho hoy (para el registro)

- Seguridad #303 (A-1, bypass del 2FA de terreno) y #304 (diálogo de actualización de la APK) se integraron vía #307 y están en producción en #308. Dev-b4 verificó el 401 con un token sin 2FA.
- `exigir-telefono-identificado` se apagó en producción a las 20:14 del 23-nov, con autorización de César en este chat. Queda en activity_log #150 como origen consola. El 2FA de terreno sigue encendido.
- Seguridad #296 (MFA 1.26.2) está en develop (ef1f1e7f). laravel-muni-mfa v1.26.2 está publicado (dev-b4).
- Informes en `~/Dev/reports/muni/`: `seguridad-graneros-release-293*.md`, `laravel-muni-mfa-mfa-1262.md`, `seguridad-graneros-apk-mfa-token.md`, `seguridad-graneros-apk-actualizacion.md` y `discapacidad-graneros-prueba-mfa-cesar.md`.

## 4. Pasos de despliegue que faltan

- **Releases de 1.26.2 + webauthn:** control-acceso, dispositivos, rrhh y discapacidad, en ese orden y de a uno (§1).
  - Ninguno trae migraciones del paquete. Igual el script revisa `main...develop` antes y solo enciende `APLICAR_MIGRACIONES` si hay migraciones.
  - Control-acceso y rrhh solo generan imagen. Control-acceso ya no tiene `RUTA_DESPLIEGUE` ni `URL_SALUD`: es el ítem 11, hecho.
- **Respaldos de discapacidad (ítem 14 de cierre):** después de su deploy hay que hacer cuatro cosas, en orden:
  1. Recrear app, worker y reverb como `app-inclusion` con `DOCKER_HOST=unix:///run/user/1004/docker.sock`, `COMPOSE_FILE=docker-compose.yml:docker-compose.prod.yml` y `up -d --wait --no-deps --force-recreate --pull never`.
  2. Revisar `/up`.
  3. Correr `php artisan backup:run --only-db` en el worker.
  4. Confirmar con `zipinfo` que el zip sale cifrado.

  Antes de eso: tinker en el worker hoy responde `pwd:false` (la app todavía no ve `BACKUP_ARCHIVE_PASSWORD`). El secreto ya está en `secretos-graneros` (PR #40).
- **Seguridad:** dev-b4 hace la release con #320 (webauthn + web-token). Después vienen, cada uno con su propio deploy, la reanudación 1.3.8, el odómetro fase 1 (migración, `APLICAR_MIGRACIONES=true`), F1 y F3.
- **APK 1.3.8:** César decidió no publicarla hasta probarla en un teléfono. Debe llevar las partes de la app de #303 (`mfa_requerido` y el pánico pendiente), #304 (el diálogo de actualización) y la reanudación.
  - Recién con la 1.3.8 en la flota se puede volver a encender `exigir-telefono-identificado`. Para eso la guarda de versión exige 10308.
  - La fase 2 del odómetro exige una APK que saque la foto de salida.

## 5. Decisiones y preguntas pendientes de César

- La APK 1.3.8 se publica solo después de probarla en un teléfono (decisión de César del 23-nov: «Esperar el arreglo»).
- La prueba de punta a punta del 403 de `/mfa/ajustes` la hace César con su cuenta (dev-b4, 24-nov).
- Ítem 10 de cierre, la isla de rrhh en el VPS: sigue sin decisión (A: crearla con `RUTA_DESPLIEGUE=/srv/app-rrhh/repo`; B: seguir solo con imagen).
- El odómetro fase 2 enciende `odometro-con-evidencia` solo cuando la flota tenga la APK que saca la foto.

## 6. Avisos

- El Xeon tuvo OOM el 23-nov. Regla: como máximo 1 constructor por chat, nada de suites completas ni emulador en local con `MemAvailable` bajo 8 GB, y la suite completa se verifica en el CI (`ci-verde.sh`).
- Antes de dar algo por verde, usar el código de salida de `gh pr checks` y comparar `headRefOid` con HEAD. Un `jq` propio dio un verde falso en #304; quedó anotado en memoria.
- Hoy el CI muni atiende solo venta-puestos, paginaweb y control-acceso (dev-b4). Los demás repos de la serie se suman a medida que avance.

## 7. Actualización 13:55: paginaweb en producción
- Deploy 1.26.2 + webauthn: «Despliegue» en verde, `/up` 200 y `APLICAR_MIGRACIONES=false`.
- Verificación en solo lectura en `web-graneros-app-frankenphp`: `laravel-muni-mfa` v1.26.2; la ruta `mfa.ajustes` lleva `ExigirAccesoAjustesMfa` y `ReforzarSesionParaAjustes`.
- Maté `release-1262b.sh` (pid 2020444). La serie sigue en control-acceso cuando dev-b4 lo decida.
- Falta que César haga la prueba de punta a punta con su cuenta.
