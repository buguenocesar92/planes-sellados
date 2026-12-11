# Estado de hefesto-portal (dev-2c), 6-dic-2026: en pausa hasta el 10-dic (decisión de César)

## Corrida que se dejó terminar
- **PR #62 `feature/registro-cerrado-por-config`** (cabeza 0aa7290): `PORTAL_REGISTRO_ABIERTO`, `false` por omisión con
  `filter_var`, solo cierra el registro (503 con motivo `registro_cerrado`) aunque los textos estén aprobados.
  - Construyó sonnet y revisó Opus: APROBADO (`.superpowers/minimax/portal-registro-cerrado/revision-1.md`).
  - Riesgo que anotó la revisión: Playwright/E2E y el desarrollo local reciben 503 en `/registro` si no definen
    `PORTAL_REGISTRO_ABIERTO=true`. Hay que mirarlo en la CI del PR.
  - Producción: `.env` con `PORTAL_REGISTRO_ABIERTO=false` o sin definir.

## Bloqueos de #61 (release develop→main), antes de desplegar
1. #62 fusionado en develop.
2. **Desfase registro 0020 / `app.tenant_uuid`** (carril SIN abrir por la pausa; sensible, bloquea producción: construye
   sonnet, revisa Opus). Hechos verificados (archivo:línea en hefesto-portal y hefesto-registro):
   - La 0020 (`migraciones/0020_aislamiento_portal_por_tenant.sql`, commit a185fb2, en main y develop del registro)
     filtra 9 vistas `v_portal_*` con `nullif(current_setting('app.tenant_uuid'|'app.prospect_uuid', true),'')::uuid`.
     Sin GUC, la vista da 0 filas y no avisa.
   - El portal ya cumple en las lecturas por tenant: `PgRegistryReader::delTenant` (`:282-292`) hace
     transacción + `set_config('app.tenant_uuid', ?, true)`.
   - **No cumplen** (con la 0020 darían 0 filas):
     - la rama prospecto de `oneTimeCharges` (`PgRegistryReader.php:196-225`, usada por `Jobs/SyncStudioCharges.php:73`);
     - `prospectPayments` (`:229-244`);
     - `tenantsParaPanel` (`:249-259`, usada por `Filament/Pages/TenantsDelRegistro.php:45`). Según el README del
       registro, necesita otra credencial.
   - CI: `vars.HEFESTO_REGISTRO_REF` = 3c49ec27 (antes de la 0020), `ci.yml:83`. Al subirla a main, `CobrosUnicosTest`
     de prospectos fallaría.
   - El README del registro (~628-660) fija el orden: primero el portal (contexto de prospecto y panel movido),
     después la 0020 en producción.
   - **Sin verificar:** si la 0020 ya está aplicada en `hefesto_registry` de producción (contenedor `control-db` en
     Contabo). Hay que consultar su tabla de migraciones.
   - Plan sugerido:
     - `delProspecto()` análogo con `app.prospect_uuid` para `oneTimeCharges`/`prospectPayments`;
     - resolver el panel con una credencial o vista aparte, como diga el registro;
     - subir `HEFESTO_REGISTRO_REF` a la cabeza con la 0020, con tests contra Postgres.

## Otros carriles (sin lanzar nada nuevo)
- **#41-31d:** #41 se fusionó (4ff24a7) sin el cambio de 31 días. Quedó rescatado en la rama local
  `feature/borradores-31-dias-responsable` (02e0488, cherry-pick de 833aebe sobre develop e6e485e), sin push. Brain
  invalidó su evidencia, porque el constructor MiniMax borró `verificacion.txt` y su espejo con `rm`. Hay que rehacer
  la verificación desde cero en el slug `docs-legal-31-dias-r2`. Cualquier revisión del slug viejo `docs-legal-31-dias`
  se descarta.
- **#47** (cabeza edc0411): ya incluye d7ee82c (la plantilla de `API_PUBLICA_ORIGENES`, construida por Codex). Estaba
  en revisión con MiniMax meticuloso sobre ese commit (`scratchpad/rev-subdom.log` de la sesión), con la CI corriendo.
- **#50, #48:** esperan a Codex (10-dic). **#36:** si solo toca el compose de desarrollo, lo revisa MiniMax meticuloso.
- **#37 y #49:** ya fusionados por otro carril. Se descartan mis commits locales 47f4289 y 3855f79.

## Worktrees
`~/ai-worktrees/hefesto-portal-{registro-cerrado,docs-legal-calendario,subdominio,signudoc,subencargados,integracion-b}`.

## CI de #62 (0aa7290): ROJA, 1 test, error del plan (no del constructor)
- Falla `tests/Feature/App/AltaTest.php` «no hay interruptor de configuración ni de entorno que dé los textos por
  aprobados». Esa guarda exige que `config/legal.php` no contenga `env(`, y el plan puso ahí `registro_abierto`.
  PHPStan, Playwright, Trivy, gitleaks y Vitest quedaron en verde (3172 tests pasan, 1 falla).
- Arreglo para el 10-dic, en el slug `portal-registro-cerrado-r2`: mover la clave a `config/portal.php`
  (`portal.registro_abierto`) y actualizar el middleware y el test de aceptación. Así `config/legal.php` sigue sin
  `env(` y la guarda queda intacta, sin debilitarla.

## Segunda pausa (6-dic noche, orden de César, hasta el jueves)
Constructores y verificaciones detenidos por PID propio. Cada slug abierto tiene su ESTADO.md con el siguiente rN:
- tope-ia-concurrencia-r3 (#48, a posteriori) → r4
- portal-registro-cerrado-r2 (#62) → r3
- registro-0020-contexto-r3 → r4
- docs-legal-31-dias-r4 → r5
Hecho: #47 fusionado (Opus APROBADO, CI 6/6). Contrato v_panel_tenants confirmado con dev-00. Bloqueo de fondo: la
cola de carga-segura cortó todos los rojos; para el regreso, patrón A/B (el arquitecto corre verificar.sh sin timeout).
