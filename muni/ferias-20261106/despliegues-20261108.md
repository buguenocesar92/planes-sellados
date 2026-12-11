# Despliegues 8-nov: API ferias (entrega 4), sitio web (/ferias), panel venta-puestos (TOTP + citas)

Autorización de César: «te doy permisos de desplegar todo», AUTORIZAR_MAIN=1 del owner.
Sin valores de .env, secretos, tokens ni datos personales en este registro.

## Línea base (09:20 UTC)
- API app-ferias: `.ultimo-sha-desplegado` = 1ff83168 (entrega 3). APLICAR_MIGRACIONES=false.
- Web app-web: frankenphp/worker en `paginaweb-graneros:98eafb28` (main). `migrate:status --pending` → sin pendientes. APLICAR_MIGRACIONES=false.
- Front venta-puestos: run de deploy 42465798860 (workflow_dispatch, main b1ae367f) en curso.

## Prerrequisitos revisados
- API #41 + #42: sin migraciones, sin config/.env.example, sin workflows/Docker/composer. Sin variables nuevas.
- Web develop→main: 65 commits (correo institucional muni-shared, symfony, #139 y #140). Trae **1 migración**
  `2026_10_29_120000_seudonimizar_el_correo_de_los_ingresos_fallidos` (datos, irreversible por diseño, Ley 21.719;
  el deploy respalda la base con `backup:run --only-db` antes). Variables nuevas con default en código:
  `FERIAS_API_URL` (default = URL de producción), `MUNI_CORREO_SISTEMA/UNIDAD` (comentadas). No se toca el .env cifrado.

## Bitácora
| Hora UTC | Paso | Resultado |
|---|---|---|
| 09:16–09:18 | CI #41/#42 | gitleaks/Trivy exit 22 (curl) y «Could not setup PHP 8.5»: descargas de github.com releases con 504 (infra). Reintento con `gh run rerun --failed` (42466383775, 42466383829, 42466607443) |
| 09:20–09:30 | CI #41/#42/#140 | segundo intento también rojo en pasos de instalación (Setup PHP, Instalar gitleaks/Trivy, npm): `github.com/.../releases/download` devolvía **HTTP 504** desde el Xeon sin proxy (githubstatus sin incidente). Ningún fallo de código |
| 09:30 | reintento | descargas de releases 200 ×3 → `gh run rerun --failed` en 42466383775, 42466383829, 42466607443, 42466607320 (API) y 42466616905, 42466616823 (web) |
| 09:34 | front deploy previo | run 42465798860 (workflow_dispatch, main b1ae367f) **success**, deploy hosting+reglas incluido |
| 09:35–09:57 | CI API/web 3er intento | rojo otra vez en Setup PHP / Instalar Trivy / gitleaks: `releases/download` sigue en **504** desde el Xeon y desde el VPS municipal (x-github-edge-region brazilsouth). Incidente de GitHub, no del código |
| 09:56 | venta-puestos #37 (TOTP) | mergeada a main por el otro proceso: MERGED 09:56:38Z, oid `63beca3030db094eab614dc4d609c5281511ae1f`; CI PR 42466116152 success; CI push main 42469295556 en curso |
| 09:58 | venta-puestos #38 | PR feature/claude-citas-pago-20261108 → main creada (merge en espera de la API) |
| 10:37 | reintento 4 | releases/download 200 estables (6 sondeos seguidos de gitleaks y Trivy) → rerun --failed en 42466383829, 42466607443, 42466607320, 42466616905, 42466616823 |
| 10:45 | CI | gitleaks/Trivy ya pasan; **Setup PHP 8.5** sigue cayendo (php-builder releases 503/504 intermitente). venta-puestos #38 CI 42469363897 **verde** (Tests, Build). Reintento automático de fallos de infraestructura (solo pasos de instalación) en API y web |
| 11:03 | web #140 → develop | MERGED, oid `04e9400c318b5da9ffc1622fe56cbff2c8fb8499` (CI 42466616905/42466616823 verde tras reintentos de Setup PHP). Release develop→main: se reutiliza la PR abierta **#137** (head 04e9400c), título y comentario actualizados |
| 11:06 | API #41 → develop | CI 42466383829 (a5) + 42466383775 verdes; MERGED 11:06:47Z, oid `e12ae7b1a0693ddcfe9640b29c1eff32bb284157` (el proceso que esperaba no alcanzó a mergearla) |
| 11:06 | API #42 → develop | CI 42466607320 + 42466607443 verdes; MERGED 11:06:52Z, oid `70d99e73c118c2eaa5cc08482df7eb741086e5df` |
| 11:08 | API release | PR **#43** develop (70d99e73) → main; 28 archivos, sin migraciones/config/workflows/composer |
| 11:19 | web release #137 | CI 42474003454/42474008433/42474008377 verde; `APLICAR_MIGRACIONES=true` (solo este deploy); merge con AUTORIZAR_MAIN=1: MERGED 11:19:52Z, oid `255f000302f58348846c6feb9f96ce2612198efe` |
| 11:23 | API release #43 | CI 42474331603/42474331510 verde; merge con AUTORIZAR_MAIN=1: MERGED 11:23:51Z, oid `f9240f0ef21c8d76fc8c893a1db51a57f9cccea9`; APLICAR_MIGRACIONES=false |
| 11:35 | API CI main | CI 42475566827 + Secretos 42475566835 success (f9240f0e) |
| 11:40 | API Despliegue | run **42476375320** (workflow_run) success, intento 1 (imagen + instalar) |
| 11:41 | API verificación isla | `.ultimo-sha-desplegado` = `f9240f0ef21c8d76fc8c893a1db51a57f9cccea9`; frankenphp y worker healthy en esa imagen; `migrate:status --pending` sin pendientes; `route:list --path=citas-pago` 4 rutas |
| 11:41 | API humo | /up **200**; `GET /api/v1/ferias?estado=abierta` **200** con 2 ferias: «8 de Diciembre 2026» (con descripción) y «Formulario temporal»; «FERIA DE INVIERNO» **ya no aparece** (antes sí). GET/POST `/citas-pago`, POST `/asignar`, POST `/reasignar` → **401** sin token (antes 404) |
| 11:41 | venta-puestos #38 → main | CI 42469363897 verde (incluye TOTP en la base); merge con AUTORIZAR_MAIN=1 + ARQ_PERMITIR_PROVISIONAL=1: MERGED 11:41:23Z, oid `50211ba67a729a3dd311a27ad0b6a04bbae7d154` |
| 11:33 | web CI main | CI 42475266960 + Secretos 42475266767 success (255f0003) |
| 11:43 | web Despliegue | run **42476180311** (workflow_run) success: «Backup completed!» → migración pendiente detectada → `migrate --force` con APLICAR_MIGRACIONES=true |
| 11:43 | web variable | `APLICAR_MIGRACIONES` vuelta a **false** (11:43:20Z) |
| 11:44 | web verificación isla | `.ultimo-sha-desplegado` = `255f000302f58348846c6feb9f96ce2612198efe`; frankenphp/worker/redis healthy en esa imagen; migración `seudonimizar…` Ran [batch 38]; filas `ingreso fallido` con `"cuenta"` en claro: **0**, con `cuenta_hash`: 8; logs 10 min sin error/exception |
| 11:46 | web humo en vivo (Playwright, chromium) | https://www.municipalidadgraneros.cl/ferias **200** a 1440×900 y 390×844: tarjetas «8 de Diciembre 2026» y «Formulario temporal» (2 artículos), sin «FERIA DE INVIERNO»; H1 top 126 px vs borde inferior del header fijo 102 px (escritorio) y 198 vs 174 (móvil): **no queda bajo el header**; consola sin errores/avisos ni violaciones CSP. Capturas en el scratchpad de la sesión |
| 12:05 | venta-puestos CI main | push 42476847802 (50211ba6) success (Tests, Build). Sin otro deploy del front en curso; 8385 libre |
| 12:06 | venta-puestos deploy | `gh workflow run ci-cd.yml --ref main` → run **42478609833** (workflow_dispatch, 50211ba6) |
| 12:07 | venta-puestos sync | PR **#39** main → develop creada (merge-tree sin conflictos) |
| 12:30 | venta-puestos deploy | run 42478609833 **success** a la primera (Tests, Build, «Desplegar en Firebase (hosting + reglas)»); sin choque de puerto 8385 |
| 12:31 | front humo | https://ferias.municipalidadgraneros.cl: `/`, `/dashboard/`, `/formularios/`, `/gestion-puestos/`, `/historial/`, `/inscripcion/`, `/inscripcion/Bn1qSWPiSiHbYQ6pD5TQ`, `/inscritos/`, `/presentacion/`, `/reportes/`, `/usuarios/` → **200**; `last-modified` 12:29:52Z (antes 09:32:32Z); bundles JS: «citas-pago» presente en 1 (antes 0), TOTP en 3 (antes 1) |
| 12:53 | venta-puestos sync | #39 CI verde (Tests, Build); MERGED a develop 12:53:21Z, oid `58a9539ecc29ba91becf7c16a3f39fa5bc36bbd8`; rama main intacta |

## Resultado
- **API** entrega 4 en producción: #41 + #42 → develop → #43 → main `f9240f0e`, deploy 42476375320. Sin migraciones, APLICAR_MIGRACIONES=false todo el tiempo.
- **Sitio web** en producción: #140 → develop → release #137 → main `255f0003`, deploy 42476180311 con respaldo + migración de seudonimización; APLICAR_MIGRACIONES volvió a false. `FERIAS_API_URL` no se tocó (basta el default de `config/ferias.php`).
- **Panel venta-puestos**: TOTP (#37, `63beca30`) + citas de pago (#38, `50211ba6`) publicados con run 42478609833 (hosting + reglas); develop sincronizado (#39).
- Ningún fallo de código. Lo único que frenó fue GitHub: `releases/download` con 504/503 entre 09:16 y ~11:00 (gitleaks, Trivy, setup-php 8.5), resuelto con reintentos de solo pasos de instalación.

## Pendientes
- Probar las citas de pago de punta a punta con un usuario real del panel (token Sanctum + `gestion_ferias`): solo se verificó el 401 sin token y que el bundle trae el cliente.
- Probar el alta de TOTP con una cuenta real en producción (no se tocó ninguna cuenta).
- Web: los respaldos anteriores a la migración conservan el correo en claro de los ingresos fallidos; borrarlos es decisión operativa aparte (lo dice la propia migración).
- No se creó tag ni release en ninguno de los tres repos (mismo procedimiento que las entregas anteriores). La API sigue sin sincronizar main→develop (como en las entregas 1–3).
- Capturas de /ferias (1440 y 390) solo en el scratchpad de la sesión; no se hizo el barrido WCAG completo (claro/oscuro, teclado).

## Entrega 5 (API: inscripción rechaza feria terminada)
Autorizado por César («te doy permisos de desplegar todo», AUTORIZAR_MAIN=1). Sin migraciones, config, workflows ni composer (5 archivos); APLICAR_MIGRACIONES=false.

| Paso | Resultado |
|---|---|
| PR #44 → develop | CI run 42489527215 (Pint+Pest, Playwright, Trivy) + 42489527179 (gitleaks) verde; MERGED 14:30:42Z, oid `e23f387c7ed244b9cddc3311e599abe69812395c` |
| PR #45 develop → main | CI 42490172200 + 42490172199 verde; merge con AUTORIZAR_MAIN=1 (sin --delete-branch): MERGED 14:40:45Z, oid `997bee9c6d2bf3c17bd97b91f93232d94090f9c6` |
| CI main | Secretos 42490987005 success. CI 42490988599: Playwright E2E falló en intento 1 porque el runner efímero (xeon-ci-2) murió a mitad del paso de accesibilidad (paso sin conclusión; infra, no código) → el Despliegue 42492364378 quedó `skipped`. `gh run rerun --failed` → intento 2 success |
| Despliegue | run **42493109267** (workflow_run tras el rerun) success, intento 1 |
| Isla | `.ultimo-sha-desplegado` = `997bee9c…`; frankenphp y worker healthy en esa imagen; `migrate:status --pending` → «No pending migrations» |
| Humo | `/up` 200; `GET /api/v1/ferias?estado=abierta` 200 con 2 ferias («8 de Diciembre 2026», «Formulario temporal»); `https://ferias-graneros.web.app/inscripcion/Bn1qSWPiSiHbYQ6pD5TQ` 200. No se enviaron inscripciones |

Pendiente: sin tag/release ni sync main→develop (igual que entregas 1–4).

## Despliegue final (API entrega 6 + sitio: ferias en portada y buscador)
Autorizado por César («te doy permisos de desplegar todo», AUTORIZAR_MAIN=1). Sin migraciones en ninguno de los dos diffs → APLICAR_MIGRACIONES=false en ambos repos todo el tiempo (web: false desde 11:43:20Z; API: false desde 2026-11-07).

### Línea base (17:35 UTC)
- API isla: `.ultimo-sha-desplegado` = `997bee9c…`; `config('ferias.tenant_estricto')` = `true`.
- Web isla: `.ultimo-sha-desplegado` (`/srv/app-web/repo`) = `255f0003…`. Playwright en vivo: `/` y `/buscar?q=diciembre` sin tarjetas de feria (esperado), `/ferias` con 2 tarjetas; sin desborde ni errores de consola.
- **Planificador de Laravel en producción web: NO EXISTE.** Contenedores: frankenphp (`octane:start`), worker (`queue:work`), redis, mariadb; ningún `schedule:work`/`schedule:run` en compose, crontab de root/app-web, `/etc/cron.d` ni timers de systemd. Evidencia: los respaldos de `backup:run` (programado 01:30 diario) solo existen en fechas de deploy (2-oct, 7-oct, 20-oct, … 8-nov 11:41), no a diario. Consecuencia: `ferias:vigilar-catalogo` no correrá; la portada guardada (caché de página de 1 día) puede tardar hasta 24 h en reflejar un cambio del catálogo de la API. Pre-existente: tampoco corren `backup:*` diario, `backup:monitor`, `sitio:importar-galeria`, `sitio:revisar-enlaces` ni `queue:prune-failed`.
- Caída de la API: `CatalogoDeFerias::abiertasCon` captura toda excepción y cae al último catálogo bueno (24 h) y luego a los formularios locales; la portada no se rompe.

| Paso | Resultado |
|---|---|
| API PR #46 → develop | CI verde (Pint+Pest, Playwright, Trivy, gitleaks); MERGED 17:39:33Z, oid `c5e9871ff0383b912b4a33d77fcf5115d8587fe3`. 3 archivos, sin migraciones/config/workflows/composer |
| API PR #47 develop → main | CI 42506072902 + Secretos 42506072887 verdes; merge con AUTORIZAR_MAIN=1 (sin --delete-branch): MERGED 17:56:04Z, oid `8f3e908459e65fce78c18e2b8a121808de876fd2` |
| Web PR #141 → develop | CI 42506014259 + 42506014526 verdes; MERGED 17:51:21Z, oid `7074629f7b1bb87f11da3ff2d446a94ec26b2b46`. 20 archivos, sin migraciones/config/workflows/Docker/composer |
| Web PR #142 develop → main | CI 42507032222/42507048972/42507049029 verdes; merge con AUTORIZAR_MAIN=1 (sin --delete-branch): MERGED 18:05:41Z, oid `0af93f7ee8ca547bad0dc762caf7ea2be62194dc` |
| 18:00 API CI main | CI 42507415508 + Secretos 42507415573 success (8f3e9084) |
| 18:15 API Despliegue | run **42508713065** (workflow_run) success, intento 1 |
| 18:16 API isla | `.ultimo-sha-desplegado` = `8f3e908459e65fce78c18e2b8a121808de876fd2`; frankenphp/worker healthy en esa imagen; «No pending migrations»; `config('ferias.tenant_estricto')` = **true** (sin tocar); logs 10 min sin error |
| 18:16 API humo | `https://api-ferias.municipalidadgraneros.cl/up` 200; `/api/v1/ferias?estado=abierta` 200 con «8 de Diciembre 2026» y «Formulario temporal»; `https://ferias-graneros.web.app/inscripcion/Bn1qSWPiSiHbYQ6pD5TQ` 200. Sin inscripciones enviadas |

### Cambio de instrucciones de César (≈18:15): «ahora no es momento de publicar nada; tiene que ser dinámico desde el panel web»
Llegó con #141 ya en develop y #142 ya en main. Acciones:

| Hora UTC | Paso | Resultado |
|---|---|---|
| 18:17 | bloquear el deploy web | `gh run cancel` de la CI de main **42508233647** (cancelled) → Despliegue **42509262142** quedó `skipped` (sus 3 jobs). Producción sigue en `255f0003` (verificado `.ultimo-sha-desplegado`). Comentario en #142 explicando la pausa |
| 18:20 | apagar la API de ferias en el sitio | Respaldo `/srv/app-web/repo/.env.bak-ferias-20261108T182038Z` y `.env.host.bak-ferias-20261108T182038Z` (600, app-web). En `.env` y `.env.host`: se quitó cualquier línea `FERIAS_API_URL=` y se dejó `FERIAS_API_URL=` (vacía), reescribiendo en el mismo inodo. En frankenphp y worker: copia `.env.host`→`/app/.env` (lo que hace el entrypoint), `config:cache`, `octane:reload`, `queue:restart`. `config('ferias.api_url')` = `''` en ambos |
| 18:21 | cachés | `Cache::forget('ferias:catalogo-abierto')`, `forget('ferias:catalogo-abierto:ultimo-bueno')` y `Cache::tags(['paginas-publicas'])->flush()` → true. No se borró ningún dato de la base |
| 18:23 | verificación en vivo (Playwright, 1440×900 y 390×844) | `/ferias` 200: «Por ahora no hay inscripciones abiertas.», 0 tarjetas, sin «8 de Diciembre 2026» ni «Formulario temporal»; `/` y `/buscar?q=diciembre` 200 sin ferias; sin desborde, consola sin errores/avisos ni CSP; `/up` 200; logs frankenphp 15 min sin error |

**Reversión** (cuando César decida volver a leer la API): restaurar los respaldos
(`cp -p .env.bak-ferias-20261108T182038Z .env` y lo mismo con `.env.host`, en el mismo inodo con `cat … >`), repetir
copia a `/app/.env` + `config:cache` + `octane:reload` + `queue:restart` y limpiar la etiqueta `paginas-publicas`.

### Pendientes del despliegue final
- **El apagado NO es persistente.** El deploy re-materializa `.env`/`.env.host` desde `secretos-graneros/web-graneros/produccion.enc.env` (sops); ahí no está `FERIAS_API_URL`, así que el próximo deploy vuelve al default de `config/ferias.php` (URL de la API). Para que dure hay que agregar `FERIAS_API_URL=` al archivo cifrado (cambio en el repo de secretos, no hecho).
- **main del sitio (`0af93f7e`) ya contiene #141** (portada/buscador con el catálogo + `ferias:vigilar-catalogo`). Cualquier deploy futuro lo publica. Si la decisión es definitiva: PR de revert del merge #142/#141 en main y develop.
- Sin planificador de Laravel en la isla web (ver línea base): ni `ferias:vigilar-catalogo` ni los respaldos diarios corren.
- API: sin tag/release ni sync main→develop (igual que entregas 1–5).

## Apagado 2 (8-nov, ≈21:20 UTC)
Autorizado por César (urgente): nada de ferias publicado sin aprobarlo en el panel. Sin valores de `.env` ni secretos en este registro; no se borró ningún dato de la base.

**Causa de la reactivación.** La CI de main **42508233647** (cancelada a las 18:17, intento 1) fue **re-ejecutada** (intento 2, iniciado 18:21:51Z, actor `muni-graneros`, success 18:32:25Z). Su éxito disparó por `workflow_run` el **Despliegue 42510512791** (18:32:27Z → 18:49:40Z, success, main `0af93f7e`): `materializar.sh` reescribió `.env`/`.env.host` desde `produccion.enc.env` (sin `FERIAS_API_URL`) → `config/ferias.php` volvió al default (URL de la API). Producción quedó en `0af93f7e` (incluye #141: portada y buscador con el catálogo). Verificado a las 21:20: `config('ferias.api_url')` **activa** en frankenphp y worker.

| Hora UTC | Paso | Resultado |
|---|---|---|
| 21:21 | apagado en la isla | Respaldos `/srv/app-web/repo/.env.bak-ferias-20261108T212106Z` y `.env.host.bak-ferias-20261108T212106Z` (600, app-web). `FERIAS_API_URL=` vacía (una sola línea) en `.env` y `.env.host`, mismo inodo (151307004 y 141215710). frankenphp y worker: `.env.host`→`/app/.env` (escrito en el mismo archivo, www-data 600), `config:cache`, `octane:reload`, `queue:restart`. `config('ferias.api_url')` = vacía en ambos |
| 21:21 | cachés | `Cache::forget('ferias:catalogo-abierto')`, `forget('ferias:catalogo-abierto:ultimo-bueno')`, `Cache::tags(['paginas-publicas'])->flush()` → true, true, true |
| 21:22 | verificación en vivo (curl sin caché) | `/ferias` 200 «no hay inscripciones abiertas», `/` 200, `/buscar?q=diciembre` 200: 0 apariciones de «8 de Diciembre 2026», «Formulario temporal» y `tarjeta-feria`; `/up` 200; logs frankenphp/worker 10 min: 0 error/exception |
| 21:23 | apagado persistente | secretos-graneros: hotfix `hotfix/claude-ferias-api-apagada-web` (desde main) con `sops edit` no interactivo: agrega `FERIAS_API_URL=` (vacía) a `web-graneros/produccion.enc.env`; diff = solo esa clave + `sops_lastmodified`/`sops_mac`, ningún otro valor cambia; descifra con MAC válido. Commit `af4f189`, PR **#28** → main MERGED 21:23:53Z, oid `9ee956c47980a09e809a1cc160951887b83d6d93` (el repo no tiene workflows: no despliega). Reintegración a develop: PR **#29** (abierta) |
| 21:25 | comprobación en la isla | `/srv/app-web/secretos` (RUTA_SECRETOS) `origin/HEAD` = `9ee956c`; descifrado con la llave de app-web: `FERIAS_API_URL=` vacía presente → el próximo despliegue materializa el apagado |

**Despliegues en cola o programados (21:25):** ningún run queued/waiting/in_progress de Despliegue. Solo CI de PR a develop (#144 planificador, #145 panel de ferias), que no despliegan. Único cron del repo: «Limpieza de GHCR» (domingos 05:17, no despliega). No se disparó ningún despliegue.

**Reversión** (cuando César apruebe volver a leer la API): quitar `FERIAS_API_URL` de `web-graneros/produccion.enc.env` (o ponerle la URL) por PR en secretos-graneros y desplegar; o en caliente, restaurar `.env.bak-ferias-20261108T212106Z`/`.env.host.bak-…` con `cat … >` + copia a `/app/.env` + `config:cache` + `octane:reload` + `queue:restart` + flush de `paginas-publicas` (se revertiría en el siguiente despliegue mientras siga la variable vacía en el cifrado).

**Pendientes**
- Averiguar qué proceso re-ejecutó la CI cancelada 42508233647 (el «reintento automático de fallos de infraestructura» de la mañana es candidato): mientras exista, cancelar una CI de main no basta para frenar un deploy.
- main del sitio sigue con #141; el apagado depende solo de `FERIAS_API_URL` vacía.
- PR #29 (reintegración a develop de secretos-graneros) sin mergear.
- Si se usa el panel de secretos (`bin/panel.sh bajar web-graneros`), cargar ahí también `FERIAS_API_URL` vacía o el bajado la eliminaría.
