VEREDICTO: CAMBIOS

# Crítica del plan `auditoria-frontera-rls` (hefesto-scaffold, base a62d497a)

Revisado contra la base del worktree y contra `vendor/` del checkout principal (livewire v4.4.8 y filament v5.10.1,
las mismas versiones que el lock). El diagnóstico de S1 y S3 es correcto: comprobé
`EnsureVpnOrTunnelAccess.php:25-53`, `AppServiceProvider.php:241-266`, `routes/web.php:74-81`, `routes/api.php:25-32`,
`AdminPanelProvider.php:211-212`, `bootstrap/app.php:144-146`, `presets/inertia-react/archivos/routes/consola.php:158-176`
y `001_init.sql:28-65`. Las dos trampas también son ciertas: `PersistentMiddleware.php:217-233` compara
`Str::before($value, ':') == $iValue`, y `vpn.admin` resuelve al modo `api`. `makeFakeRequest()` (`:142-171`) duplica el
request con su `server`, así que `REMOTE_ADDR` llega al middleware que se reaplica y los tests miden lo que dicen medir.
`TrustProxies::at(config('proxies.confiables'))` (`AppServiceProvider.php:227-229`) impide falsear la IP con
`X-Forwarded-For`.

## BLOQUEANTE

### B1. La frontera todavía se salta por otra ruta: `/filament/exports/{export}/download` y `/filament/imports/{import}/failed-rows/download`, y ningún test lo impediría

- Dónde: Tarea 1 («Comportamiento exacto»), «Fuera de alcance». Código:
  `vendor/filament/actions/routes/web.php:9-18` (grupo `filament.actions`) y
  `vendor/filament/actions/src/ActionsServiceProvider.php:35` (`middlewareGroup('filament.actions', ['web'])`).
- Qué falla: Filament registra esas dos rutas fuera del panel, solo con `web`. No pasan por
  `EnsureVpnOrTunnelAccess:admin` ni por el middleware persistente, porque son GET normales y no actualizaciones de
  Livewire. `DownloadExport` autoriza contra el usuario de la sesión, y con una cookie robada ese usuario es el mismo.
- Escenario: un sistema generado usa `ExportAction`, que es lo habitual en Filament. Con `HEFESTO_ADMIN_VPN_ONLY=true`
  y una cookie robada, desde Internet se descarga el CSV/XLSX exportado (`GET /filament/exports/{id}/download`) aunque
  `/admin` responda 403. Es el mismo vector que el plan cierra para `/api/onboarding` y `/consola/eventos`. Hoy el
  scaffold no usa exportadores (`grep` en `app/` vacío), pero la ruta existe en todo proyecto generado.
- Fondo: el plan cierra la frontera punto por punto y no deja ninguna invariante que vigile una ruta nueva (de un
  paquete o de un sistema derivado) que nazca con `auth` y sin frontera.
- Corrección: (a) en `AppServiceProvider::boot()`, que corre después de los providers de paquetes,
  `app('router')->pushMiddlewareToGroup('filament.actions', EnsureVpnOrTunnelAccess::class.':admin')`; (b) un caso nuevo
  en `FronteraVpnDelBackofficeTest` que recorra `Route::getRoutes()` y exija `EnsureVpnOrTunnelAccess:admin` en toda
  ruta cuyo `gatherMiddleware()` incluya `auth`, `Authenticate` (de Laravel o de Filament) o `mfa`. Las excepciones van
  en una lista explícita y comentada: `salir`, la ruta de actualización de Livewire (cubierta por el persistente) y las
  APIs headless (tienen su propia frontera). Con eso, «no se puede saltar por otra ruta» queda probado y no supuesto.

## MENOR

### M1. RLS: el rechazo en ambos sentidos queda a medias en la contraprueba
- Dónde: Tarea 3, test `quien sale de la organización…` (plan:730-742).
- La contraprueba comprueba que el miembro edita y borra exactamente 1 fila, pero no comprueba cuál. Agregar: tras el
  update del miembro, que la fila del ex miembro conserve su `title` (leído como superusuario después de
  `reset role`, o contando `where title = 'del ex miembro'` desde el miembro, que la ve). Agregar también un tercer
  usuario, miembro solo de OTRA organización, que vea 0 filas y afecte 0 en update y delete. Así se prueba el aislamiento
  entre organizaciones, que es lo que el cascarón promete, y no solo la salida de un miembro.

### M2. La revisión puede rechazar el propio motor de la Tarea 3
- Dónde: «Aislamiento del constructor» (plan:813-814) frente a `pest-con-postgres.sh:12,24-25,47`.
- El script contiene `docker inspect`, `docker run` y `POSTGRES_PASSWORD`/`PORTABILIDAD_PGSQL_PASSWORD`. La revisión
  busca `docker`, `inspect` y `_PASSWORD` en logs y en `verificacion.txt`. Si `verificar.sh` guarda salida o comando,
  aparecen. Agregar en esa sección una línea explícita: el script del arquitecto es la excepción autorizada, y solo se
  invoca con el comando literal del plan.

### M3. El test funcional de la consola no corre antes del merge
- Dónde: Tarea 2. `generador.yml` genera `inertia-react` solo en push o manual (plan:92-93). En el PR solo corre el
  candado de texto. Dejarlo escrito en el CHANGELOG o en la nota del PR («verificado solo por candado hasta el push a
  develop») y revisar el run de `generador.yml` después del merge, antes de cualquier release.

### M4. Convivencia de las dos pruebas de PostgreSQL
- Dónde: verificación final paso 3. `MigracionesPortablesTest` corre `migrate:fresh` y `migrate:reset` sobre la misma
  base. Si alguna migración de paquete crea una tabla `public.records` u `organizations`, el `create table if not exists`
  de `001_init.sql` reutilizaría una tabla ajena y el test RLS fallaría por un motivo ajeno. Hoy no ocurre. Para que no
  dependa del orden, que el test RLS cree y use un esquema propio (`create schema rls_mvp_<random>` dentro de la
  transacción) o compruebe antes que esas tablas no existen.

## NOTA

- N1. Livewire no reaplica nada si `memo.path` ya no resuelve a una ruta (`PersistentMiddleware.php:205-215`, `return
  null`): un snapshot viejo de una página del panel renombrada o retirada, firmado con la misma `APP_KEY`, se procesa
  sin frontera, sin `auth` persistente y sin MFA. Es un comportamiento del framework, no de este plan, y exige un
  snapshot legítimo previo. Vale una línea en `.ai/rules/middleware-del-panel.md`: al retirar una página del panel,
  rotar la `APP_KEY` o mantener la ruta.
- N2. La prioridad de middleware de Laravel puede correr `auth` antes que la frontera en subida y previsualización. El
  resultado (403 o 401/redirect) no cambia la protección y los tests usan un usuario autenticado. Sin acción.
- N3. Reglas del flujo: 3 tareas, TDD con rojo y verde por tarea, carga-segura, `## Fuera de alcance` y `PLAN_LISTO`
  presentes. `--fail-on-skipped` evita el verde por omisión en la Tarea 3.
