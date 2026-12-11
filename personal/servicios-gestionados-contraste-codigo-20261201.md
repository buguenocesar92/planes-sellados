# Servicios gestionados: contraste de la spec con el código (1-dic-2026)

Spec contrastada: `hefesto-scaffold` worktree `servicios-gestionados`,
`docs/superpowers/specs/2026-11-30-servicios-gestionados-design.md` (§3, §7.2–§7.8, §8, §11).

Solo lectura, con `git show` / `git grep` / `git ls-tree`. No se ejecutó nada, no se leyó ningún `.env` ni valor de sops.

## Commits leídos

| Repo | Ref | Commit | Fecha |
|---|---|---|---|
| hefesto-scaffold | `origin/develop` | `a62d497aa966e27734c01b855bd912628aacaee0` | 28-nov |
| infra-contabo | `origin/main` (rama por omisión) | `3f3bf5572ce989fe62ddbaa6eb7007d17e58a6ce` | 23-nov |
| infra-contabo | `origin/feature/hefesto-desplegar` | `8b13d6d0e0a7fb9b94e997a9077db784ee382f5f` | 30-nov |
| hefesto-laravel-shared | commit fijado por `composer.lock` del scaffold (v0.1.0) | `0446d4a5bdb3e28c5c30aee0ba16b363a0d5fe3a` | — |
| hefesto-laravel-ui | commit fijado por `composer.lock` del scaffold (v0.1.0) | `d4c1566f90e0da2921279c5171b15d1eea1615ed` | — |

**infra-contabo no tiene `origin/develop`.** Solo existe `origin/main`. `hefesto desplegar` no está en `main`: vive en
`origin/feature/hefesto-desplegar`, 65 commits por delante de `main`, sin PR visible en las refs locales. Todo lo del
punto 8 sale de esa rama; el modelo de isla (rol `islas`) sí está en `main` y se cita desde ahí.

No se hizo `git fetch`: las refs remotas son las que había en disco.

## Resumen

| # | Punto | La spec supone | El código tiene | Veredicto |
|---|---|---|---|---|
| 1 | Cuenta-cliente U7 | guard `cliente`, `cuenta.tenant = membresia` (§7.3, §7.4); §3 dice «sin construir» | Nada: no hay `config/auth.php`, ni guard, ni rutas ni modelos de cliente | **No existe** (coincide con §3) |
| 2 | Cobro R1 | `pag_planes`, fila de plan versionada, prorrateo, mora (§7.5); §3 dice «borrador» | Nada: ninguna tabla `pag_*`, ni suscripciones, ni eventos | **No existe** (coincide con §3) |
| 3 | Cumplimiento / ARCOP | contrato `BuscaTitulares` en el panel Blade `hefesto/laravel-arcop-panel`; conector con buscar/exportar/suprimir (§3, §8.2) | `BuscaTitulares` existe pero en `hefesto/laravel-shared`, busca en el Eloquent local y no es un contrato de conector; el panel montado es el Filament de `hefesto/laravel-ui` | **Existe con otro nombre y otro alcance** |
| 4 | Multi-tenant | `tenant_id` y «scope global de tenant» (§7.2) | Nada en la app PHP; solo la cabecera `X-Hefesto-Tenant` del gateway Go | **No existe** |
| 5 | Proveedor OIDC | no hay (§3, §7.4) | No hay: ni en `composer.json` ni en `composer.lock` | **Coincide** |
| 6 | `svc_`, `/agente/v1`, catálogo | nombres nuevos (§7.2) | Ninguno existe; hay homónimos del generador | **No existe** (libres) |
| 7 | Versiones | Inertia + React para el dashboard (§7.2) | PHP ^8.4, Laravel 13.42, Filament 5.11, Livewire 4.4.8; Inertia y React solo dentro del preset `inertia-react` | **Coincide en parte** |
| 8 | `hefesto desplegar` | despliega la instancia; carriles «en ramas locales, sin push» (§3, §7.1, §7.2) | Solo `--solo-preparar` y `--proyecto`; `--aplicar/--cortar/--retirar` no están; una isla = un repo = un proyecto compose; ya está en origin | **Existe con otro alcance** |
| 9 | Ejecutor que consulta al núcleo | proceso que hace pull (`POST /agente/v1/tomar`) (§7.2) | No hay pull. Hay un despachador por push (n8n → mTLS) del modelo de tenants | **No existe** |
| 10 | Respaldos y monitoreo | respaldo diario por instancia con clave por cliente, restauración semanal, sondeo por instancia (§7.7) | restic a R2, repo y clave por isla, restauración semanal por isla (solo en la rama); Uptime Kuma por servidor, no por isla | **Existe con otro nombre** (restic, no Kopia) |

---

## A. hefesto-scaffold (`origin/develop`, a62d497)

### 1. Cuenta-cliente «U7»

**La spec supone** (§3 fila 4, §7.3 «Usuarios y roles», §7.4): guard `cliente`, `cuenta.tenant = membresia|fijo`,
proveedor OIDC montado sobre ese guard. §3 ya dice que está «sin construir».

**El código tiene:**
- No existe `config/auth.php` (el directorio `config/` no lo trae): la app usa los guards por omisión de Laravel.
- `git grep` de `auth:cliente`, `cuenta.tenant`, `membresia`, `CuentaCliente`, `guard…cliente` sobre `app config routes
  bootstrap generador presets packages schemas`: cero resultados.
- Modelos: `User`, `Persona`, `HeadlessApiToken`, `HeadlessRebuildOutbox`, `Onboarding*` (`app/Models/`).
- Middleware: `AcotarVidaDeSesion`, `EnsureVpnOrTunnelAccess`, `FronteraDeRol`, `TwoFactorAuthentication` y otros
  (`app/Http/Middleware/`); ninguno de cliente.
- Rutas: `routes/web.php:52-75` (salir, verificar MFA), `routes/api.php:25-75` (onboarding, API headless, salud),
  `routes/sitio.php:29-32`. Único panel: Filament `admin` (`app/Providers/Filament/AdminPanelProvider.php`).
- La rama `origin/feature/cuenta-cliente-al-nucleo-spec` (b33f9e07) solo añade
  `docs/superpowers/specs/2026-11-29-cuenta-cliente-al-nucleo-design.md`.

**Veredicto: no existe.** Coincide con §3. Todo nombre de U7 que use esta spec es de otra spec, no de código.

### 2. Cobro recurrente «R1»

**La spec supone** (§3 fila 5, §7.5): `pag_planes`, complemento como «fila de plan versionada (`svc-agenda`)»,
prorrateo «con la regla de R1», mora que dispara suspensión.

**El código tiene:**
- `git grep` de `pag_planes`, `pag_[a-z_]+`, `suscripci`, `Suscripcion`, `PagoAprobado`, `mora` sobre `app config routes
  database generador presets packages schemas tests`: cero resultados.
- Las 12 migraciones de `database/migrations/` son usuarios, caché, colas, permisos, bitácora de actividad, onboarding,
  personas, features y headless. Ninguna de cobro.
- La rama `origin/feature/cobro-dte-spec` (e079dd7c) solo añade dos specs (`cobro-recurrente` y `dte-intercambiable`).
- Lo único con forma de «plan» que existe en código está en infra-contabo: `basico | intermedio | premium`, con tope
  de recursos por plan (`islas/_presets.yml:30-33` en la rama `hefesto-desplegar`).

**Veredicto: no existe.** No hay tabla, modelo ni evento (pago aprobado, mora, baja) contra el que engancharse.

### 3. Módulo Cumplimiento / ARCOP

**La spec supone** (§3 fila 6, §8.2): panel Blade `hefesto/laravel-arcop-panel` con contrato `BuscaTitulares`; un
«conector» por servicio con tres operaciones (buscar titular, exportar, suprimir); evidencia «en la bitácora del
módulo Cumplimiento».

**El código tiene:**

Contrato, en `hefesto/laravel-shared` (no en el paquete del panel Blade):
`src/Privacidad/Contratos/BuscaTitulares.php:30-48`

```php
namespace Hefesto\Shared\Privacidad\Contratos;

interface BuscaTitulares
{
    /** @return array<int|string, string> clave del titular => etiqueta visible */
    public function buscar(string $termino): array;

    public function encontrar(int|string $clave): (Model&TitularDeDatos)|null;
}
```

- `encontrar()` devuelve un **modelo Eloquent** que además implementa `TitularDeDatos`
  (`src/Privacidad/Contratos/TitularDeDatos.php:13-64`: `titularNombre`, `titularDocumento`,
  `exportarDatosPersonales`, `purgarDatosSensibles`, `anonimizar`, `camposRectificables`, `fechaNacimientoTitular`).
  Un titular que vive en la API de Chatwoot o listmonk no es un modelo Eloquent: este contrato no sirve de conector.
- `hefesto/laravel-ui` reexporta el contrato sin cambios:
  `src/Filament/Privacidad/Contratos/BuscaTitulares.php` (`interface BuscaTitulares extends ContratoDelModulo {}`).
- Cómo se registra hoy, uno solo por sistema:
  - `app/Providers/AppServiceProvider.php:63` — `$this->app->bind(BuscaTitulares::class, BuscadorDePersonas::class);`
  - `app/Providers/Filament/AdminPanelProvider.php:203-204` — `PanelArcopPlugin::make()->titulares(BuscadorDePersonas::class)`
  - Implementación: `app/Privacidad/BuscadorDePersonas.php:25-71` (busca en la tabla `personas`).
- Lo más parecido a un conector hacia sistemas externos, también de enlace único (`app()->bound(...)`, no un registro
  de varios):
  - `Contratos/PropagaSupresion.php:57` — `propagar(TitularDeDatos $titular, string $documento): ResultadoDePropagacion`
  - `Contratos/PropagaRectificacion.php:41` — `propagar(Model $titular, array $cambios): ResultadoDePropagacion`
  - Uso: `src/Privacidad/PropagacionDeSupresion.php:39,69`, `src/Privacidad/Rectificaciones.php:188,195`.
- Bitácora: tabla `privacidad_bitacora`
  (`database/migrations/2026_08_13_000002_create_privacidad_bitacora_table.php:16-26`: `sistema`, `evento`, morph
  `titular`, `datos` json, `user_id`, `ocurrido_en`); clase `Hefesto\Shared\Privacidad\Bitacora`
  (`src/Privacidad/Bitacora.php:38`, `registrarConstancia(string $evento, array $datos)` en `:540`); contrato
  `RegistroDeEvidencia::registrar(string $evento, array $datos, ?Model $titular = null): void`
  (`Contratos/RegistroDeEvidencia.php:10`).
- Panel montado en develop: `Hefesto\Ui\Filament\Privacidad\PanelArcopPlugin` (Filament, `ID = 'panel-arcop'`,
  `src/Filament/Privacidad/PanelArcopPlugin.php:42`). `hefesto/laravel-arcop-panel` no está en `composer.json`.
- La rama `origin/feature/cumplimiento-spec` (6d8c27b5) solo añade su spec.

**Veredicto: existe con otro nombre y otro alcance.** `BuscaTitulares` es real, pero está en
`Hefesto\Shared\Privacidad\Contratos`, lo consume el plugin Filament y resuelve titulares locales. El «contrato de
conector» de §8.2 y de S6 no existe y hay que diseñarlo; no es una extensión trivial de `BuscaTitulares`. La bitácora
real es `privacidad_bitacora`, no una del «módulo Cumplimiento».

Límite: leí los paquetes en el commit que fija el lock del scaffold (v0.1.0), no su última versión. El repo
`hefesto-laravel-arcop-panel` existe en disco y no lo abrí.

### 4. Multi-tenant

**La spec supone** (§7.2): `svc_instancias` «con `tenant_id` y scope global de tenant»; §7.8.1 «toda consulta se
filtra por tenant».

**El código tiene:**
- En `app config routes database bootstrap`, la única aparición de «tenant» es
  `config/filament-shield.php:28` — `'tenant_model' => null`.
- `git grep` de `addGlobalScope`, `GlobalScope`, `BelongsToTenant`, `Scope implements` sobre `app packages generador
  presets`: cero resultados. No hay trait ni scope.
- El tenant solo existe en el borde: `gateway-go/internal/auth/tenant.go:8-30` valida la cabecera `X-Hefesto-Tenant`
  como UUID y la sesión v2 queda ligada a él. `docs/superpowers/arquitectura/nucleo-v6.md:520` aclara que la
  autorización «sigue en el backend». En `data-py`, `owner_of` devuelve el dueño o tenant (`data-py/README.md:243-259`).
- El generador solo deja un pendiente: `generador/Arquitectura/MotorDeRecomendacion.php:271-272` («Definir aislamiento
  por tenant, migraciones y pruebas anti-fuga»).
- Convención de prefijo de tabla por módulo: no encontré ninguna escrita (`git grep` de «prefijo … tabla» y
  `table prefix` sin resultados). De hecho, por nombre de migración: `privacidad_*` (en laravel-shared),
  `headless_api_tokens`, `headless_rebuild_outbox`, `onboarding_*`, `personas`, `features`.

**Veredicto: no existe.** No hay resolución de tenant, ni trait, ni scope global en el núcleo PHP. `svc_` como
prefijo no contradice nada, pero tampoco sigue una convención verificable.

### 5. Proveedor OIDC / OAuth2

**La spec afirma** (§3 fila 7, §7.4): no existe.

**El código tiene:** `composer.json` (require y require-dev completos) sin `laravel/passport`,
`league/oauth2-server`, `laravel/sanctum`, `laravel/socialite` ni paquete `openid`/`oidc`. `composer.lock` tampoco
(busqué esos nombres y `lcobucci/jwt`, `firebase/php-jwt`: cero). Las apariciones de «oidc» en el repo son de los
workflows de firma keyless (`.github/workflows/supply-chain.yml`, `base-images.yml`, `gateway-imagen.yml`) y documentos.

**Veredicto: coincide.**

### 6. Catálogo, servicios, instancias, órdenes, agente

**La spec supone** (§7.2, §7.3, §7.9): `servicios/<slug>.yml`, `svc_instancias`, `svc_accesos`,
`POST /agente/v1/tomar`, `POST /agente/v1/estado`, «el mismo transporte con arriendo del runner de Studio».

**El código tiene:**
- `git grep` de `svc_` y `agente/v1` en todo el árbol: cero resultados.
- No hay directorio `servicios/`.
- Homónimos por nombre de archivo, que no abrí: `generador/Consola/Catalogo.php`,
  `generador/Consola/ComandoCatalogo.php`, `tests/Generador/Nucleo/CatalogoTest.php`,
  `agent-harness/cli_anything_hefesto/bom_catalogo_ejemplo.json`. Son del generador; «Catálogo» ya es un nombre
  usado en `Generador\Consola`.
- «Arriendo», `lease`, `/tomar`, «encargo»: sin resultados relevantes en `app routes generador packages gateway-go
  schemas`. El «runner de Studio» y el «anexo de contratos de la plataforma unificada» no están en `origin/develop`
  (hay una rama `origin/feature/hefesto-studio-spec`, solo spec; no la leí).

**Veredicto: no existe.** Los nombres están libres. El transporte que la spec dice reutilizar tampoco existe como código.

### 7. Versiones reales

| Pieza | Declarado | Instalado (lock) | Fuente |
|---|---|---|---|
| PHP | `^8.4` | — | `composer.json` |
| Laravel | `^13.0` | v13.42.0 | `composer.json`, `composer.lock:3207` |
| Filament | `^5.10.1` | v5.11.0 | `composer.lock:1852` |
| Livewire | (transitivo) | v4.4.8 | `composer.lock:4587` |
| spatie/laravel-permission | (transitivo) | 7.4.2 | `composer.lock:7360` |
| Octane | `^2.15` | — | `composer.json` |
| Pest / PHPUnit | `^4.7` / `^12.0` | — | `composer.json` |
| Tailwind / Vite | `^4.3.3` / `^8.3.8` | — | `package.json` |
| Inertia | **no está** en la raíz | — | solo en el preset |
| React | **no está** en la raíz | — | solo en los presets |

Inertia y React entran al generar con `--frontend=inertia-react`. Lo que fija el preset, según su propia descripción
(`presets/inertia-react/preset.json:4`; no abrí `Preset.php`): `inertiajs/inertia-laravel ^3.3`, `@inertiajs/react` y
`@inertiajs/vite ^3.7`, `react` y `react-dom ^19.2`, `typescript ^5.9`, `spatie/laravel-data ^4.23`,
`spatie/laravel-typescript-transformer ^3.3`, `tightenco/ziggy ^2.6`. El preset `astro-react` trae `astro ^6 || ^7`
y `react ^19.2` (`presets/astro-react/archivos/frontend-astro/package.json:24-30`).

**Veredicto: coincide en parte.** Ojo con el alcance: el preset `inertia-react` es una **consola de operador** en
`/consola`, no un dashboard de cliente. El «Dashboard cliente (Inertia+React)» de §7.2 no tiene base en develop.

---

## B. infra-contabo

### 8. `hefesto desplegar`

**La spec supone** (§3 fila 3, §7.1 enfoque A, §7.2, §7.3): el ejecutor «corre `hefesto desplegar`» para levantar la
instancia; isla = usuario Linux + dockerd rootless + slice + base propia + secretos sops/age; una isla por cliente
con un proyecto compose por servicio; límite de memoria por contenedor; carriles «aprobados en ramas locales, sin push».

**El código tiene** (rama `origin/feature/hefesto-desplegar`, salvo donde digo `main`):

Dónde vive:
- `bin/hefesto:1-46` — despachador: `hefesto <sub>` ejecuta `scripts/hefesto-<sub>.sh` o `.py`.
- `scripts/hefesto-desplegar.sh` (447 líneas).
- Otros scripts `hefesto-*`: `asignar.sh`, `esquema.py`, `graduacion.py`, `islas-lista.py`, y sin extensión `estado`
  y `empaquetar`. `bin/hefesto:41` solo prueba `.sh` y `.py`: por lectura, `hefesto estado` y `hefesto empaquetar` no
  despachan (el Makefile llama a `scripts/hefesto-empaquetar` directo, `Makefile:250`). No lo ejecuté para confirmarlo.

Subcomandos y parámetros (`scripts/hefesto-desplegar.sh:2-11, 386-427`):
- `hefesto desplegar <slug> (--solo-preparar | --proyecto <ruta>) [--json] [--sin-pr]`
- `--solo-preparar`: crea el par age de la isla (privada en sops, pública en `islas/<slug>.age.pub`).
- `--proyecto <ruta>`: genera `islas/<slug>.yml` desde un proyecto **graduado de hefesto-scaffold**.
- `--aplicar`, `--cortar`, `--retirar`: **no disponibles**, salen con `NO_DISPONIBLE` («llega con el plan
  desplegar-comando-2», `:402-423`).
- Salidas 0/1/2/3/4 y JSON `hefesto-desplegar/v1` (`:39-53`).

Qué hace de verdad: **no despliega**. Escribe archivos en la rama `desplegar/<slug>`, hace commit, push y abre un PR
contra `main` (`:108-128`). El despliegue real lo hacen después una persona con `make apply` (Ansible) y
`isla-desplegar <etiqueta>` en el servidor.

Lo que `--proyecto` exige, y que un kit de terceros no cumple:
- `.scaffold-meta.json` con `esquema == 1` y `entidad == "hefesto"`, más `graduacion/graduacion.json` (`:279-286`).
- Imagen exactamente `ghcr.io/buguenocesar92/<slug>` (`:292`).
- Preset `completo` o `inertia-react`, con motor `mariadb` o `postgres` (`islas/_presets.yml:7-28`).
- Slug `^[a-z][a-z0-9]{2,19}$`, sin guiones (`:427`, `schemas/isla-v1.schema.json`).
- Dominio fijo `<slug>.hefesto-studio.cl` y `admin-<slug>.hefesto-studio.cl` (`:338-348`).

Modelo de isla (rol `islas`, `origin/main`):
- Usuario y grupo Linux propios: `roles/islas/tasks/isla.yml:16-32`; rango subuid/subgid propio `:42-51`.
- Slice: `roles/islas/templates/slice-isla.conf.j2` — `CPUQuota`, `MemoryMax`, `TasksMax` sobre `user-<uid>.slice`,
  «tope de TODA la isla»; también en caliente (`isla.yml:92-96`). Linger en `:100-103`.
- dockerd rootless por isla: `isla.yml:175` (daemon.json con su /24), `:184` (rootlesskit, slirp4netns), `:370-372`
  (`dockerd-rootless-setuptool.sh install`).
- Delegación de cgroups: `roles/islas/files/delegate:4` — `Delegate=cpu cpuset io memory pids`, instalado en
  `user@.service.d/delegate.conf` (`roles/islas/tasks/main.yml:55-56`).
- Base propia: es un contenedor del compose de la app (`<slug>-db`), no un servicio que cree el rol
  (`islas/_presets.yml:3-5`).
- Rangos: uid 2100-2199, puertos 18000-18999, subred `10.210.<n>.0/24`; los valores nunca se reutilizan
  (`islas/_asignaciones.yml:1-4`).

Varios proyectos compose por isla: **no**. `roles/islas/files/isla-desplegar:34` fija un solo directorio de proyecto
(`$HOME/repo`), con sus archivos compose en `:63` y un solo `--project-directory` en `:77`. La ficha de isla tiene un
`repo`, un `dominio` y un `smoke`. Además el paso 0b exige firma cosign contra el workflow `imagen.yml` del repo de la
isla y atestación SBOM (`isla-desplegar:6-15`); una imagen de terceros no la tiene, y la única salida es la excepción
`firma_saltar` con vencimiento.

Límites de memoria y CPU:
- Por isla: campo `recursos: {cpus, memoria, pids}` de la ficha, obligatorio en el esquema; por plan en
  `islas/_presets.yml:30-33` (básico 1 CPU / 2G, intermedio 2 / 4G, premium 4 / 8G).
- Por contenedor: no lo fija infra-contabo. Lo declara el compose de cada app (`mem_limit`, `cpus`, `pids_limit` en
  `docker-compose.endurecido.yml:143-209` del scaffold). La delegación de cgroups que lo permite en rootless está
  configurada en el repo; no verifiqué el servidor.

Secretos (mecanismo, sin valores):
- Viven en `group_vars/<servidor>/secretos.sops.yaml`, bajo `islas_secretos.<slug>.<VARIABLE>` (`.sops.yaml:4`).
- Los genera `scripts/isla-secretos.sh` en el equipo del operador, con `sops set --value-stdin`; nunca se imprimen.
- El rol los deja como archivos por consumidor, `0400`, con `no_log` (`roles/islas/tasks/secretos-archivo.yml:26-33`).
- El descifrado ocurre en el equipo del operador, no en el servidor.

Estado de publicación: los seis carriles (`desplegar-comando`, `-firma-canales`, `-paquete`, `-restauracion`,
`-tablero-costo`, `-vencimientos`) son ancestros de `origin/feature/hefesto-desplegar`. Están publicados en origin.

**Veredicto: existe con otro alcance.** El modelo de isla coincide. El comando no: prepara la ficha de una app propia
graduada y abre un PR; no levanta nada, no acepta imágenes de terceros, no admite varios proyectos compose y no tiene
`aplicar` ni `retirar`. La fila de §3 («sin push») quedó vieja.

### 9. Proceso ejecutor / agente

**La spec supone** (§7.2): un ejecutor en infra-contabo que consulta al núcleo por encargos, genera secretos,
despliega e informa estado; «el núcleo nunca llama hacia la infraestructura».

**El código tiene:**
- `git grep` de `agente/v1`, `/tomar`, `encargo`, `ejecutor` en `roles scripts bin group_vars islas schemas README.md`
  de la rama `hefesto-desplegar`: cero resultados.
- Lo que hay es **push**, del modelo anterior de tenants sobre Coolify: `roles/tenants_host/files/hefesto-despachador`
  (HTTPS con TLS mutuo, `POST /v1/ops/<verbo>`, cliente n8n) que pasa la petición a `ops-dispatch`, un comando forzado
  con lista cerrada de acciones (`roles/tenants_host/files/acciones/`). Desactivado por omisión
  (`roles/tenants_host/defaults/main.yml:5`).
- Las islas se operan a mano: `make apply` desde el equipo del operador y `isla-desplegar <etiqueta>` como el usuario
  de la isla. El runner de GitHub por isla es opcional y está apagado en las fichas leídas (`islas/calify.yml:11`).
- Existe el rol `islas-hermes` con un usuario llamado «agente» (`islas/_asignaciones.yml:7`); no lo leí.

**Veredicto: no existe.** Además hay un choque de diseño que la spec no menciona: hoy los secretos se generan y
descifran en el equipo del operador. Un ejecutor en el servidor que «genera secretos» necesita otra ruta para ellos
(o una clave sops en el nodo, que hoy no está).

### 10. Respaldos y monitoreo

**La spec supone** (§7.7, §7.9): respaldo diario cifrado por instancia con clave por cliente, prueba de restauración
semanal «de `desplegar`», sondeo por instancia con Uptime Kuma, «un solo sistema de respaldo (el de las islas)».

**El código tiene:**

Respaldos (rol `respaldos`):
- Herramienta: **restic 0.19.1 a Cloudflare R2**, no Kopia (`roles/respaldos/defaults/main.yml:1-12`).
- Por isla: un repo `isla-<slug>` que se arma solo si la ficha trae `respaldo`
  (`roles/respaldos/vars/main.yml:16-28`). Parámetros: `respaldo.plan`, `dumps` (contenedor, motor, base, usuario,
  variable de la clave), `excluir`, `cuenta`, `conteos`.
- Clave: una por repo, en sops (`respaldos_restic_claves.<repo>`, `defaults/main.yml:21-22`).
- Timers: diario 01:30 (`:84`), `forget` domingo 04:00, `check` miércoles 04:00 con 5 % de lectura (`:44, :86-87`),
  cuota diaria 07:00 (`:89`).
- Restauración de prueba: mensual por repo, apagada por omisión (`:94-95`); **semanal por isla**, sábado 05:30,
  `hefesto-restauracion@<slug>.timer`, carga el dump en un contenedor sin red y deja
  `/var/lib/hefesto-estado/<slug>/restauracion.json` (`:106-123`). Esta última solo está en la rama `hefesto-desplegar`.
- `respaldos_activo: false` por omisión (`:4`). No leí `group_vars/contabo/vars.yml`, así que no sé si producción lo
  tiene encendido.
- Cuota: alerta al 80 % de 10 GB, el free tier de R2 (`:41-43`).

Monitoreo:
- Uptime Kuma 2.5.5 en un contenedor, solo por VPN, apagado por omisión (`roles/monitoreo/defaults/main.yml:1-19`).
- Es **por servidor**: un «latido» por push cada minuto si los timers de alertas están sanos (`:32-47`,
  `roles/monitoreo/files/monitoreo-latido`). No hay parametrización por isla.
- Por isla hay otras piezas: `/readyz` y smoke en cada despliegue (`isla-desplegar:18-20`), `islas-vigia.timer`,
  `isla-limpieza.timer` y, solo en la rama, `islas-tablero.timer` (publica `estado.json`) e `islas-canales.timer`.
- Alertas del host: rol `alertas` (disco, contenedores, puertos, certificados, dominios) con envío por correo.

**Veredicto: existe con otro nombre.** El respaldo es restic, con repo y clave por **isla**; eso equivale a «por
cliente» solo si la isla es del cliente. El sondeo por instancia no existe: Kuma vigila el servidor. La palabra
«latido» ya está tomada en infra-contabo (coincide con la advertencia de §7.9).

---

## Correcciones que pide la spec

| Sección | Cambio |
|---|---|
| §3 fila `hefesto desplegar` | Quitar «en ramas locales, sin push»: los seis carriles están integrados y publicados en `origin/feature/hefesto-desplegar` (8b13d6d). Decir que no está en `main` y que infra-contabo no tiene `develop`. |
| §3 fila `hefesto desplegar`, §7.1 A | Decir qué hace hoy: `--solo-preparar` y `--proyecto` (ficha + PR). `--aplicar`, `--cortar` y `--retirar` no existen. |
| §3 fila Cumplimiento | `BuscaTitulares` está en `hefesto/laravel-shared` (`Hefesto\Shared\Privacidad\Contratos`); el panel montado en develop es `PanelArcopPlugin` de `hefesto/laravel-ui` (Filament), no el Blade. |
| §7.2 Instancia | «scope global de tenant» no existe: S2 tiene que crearlo o depender de U7. Hoy el tenant solo existe como cabecera del gateway Go. |
| §7.2 Ejecutor | «El mismo transporte con arriendo del runner de Studio» no existe como código. Citar la spec de origen o declararlo trabajo nuevo de S2/S3. |
| §7.2 Ejecutor, §7.8.3 | Los secretos hoy se generan y descifran en el equipo del operador. Definir cómo los obtiene un ejecutor en el nodo. |
| §7.2 Isla | «Cada servicio es un proyecto compose dentro de esa isla» no lo admite `isla-desplegar` (un repo, un directorio). Declararlo trabajo de S3. |
| §7.2 Isla | Quitar la duda sobre la delegación de cgroups: está configurada (`Delegate=cpu cpuset io memory pids`). Lo que falta es que alguien fije el límite por contenedor de los kits. |
| §7.3 subdominio | `<servicio>-<opaco>` no cabe en el slug de isla (sin guiones, 3–20 caracteres) y el dominio `hefesto-studio.cl` está fijo en el comando. El dominio aparte es un cambio de S3. |
| §7.3 paso 4 | `isla-desplegar` exige firma cosign del workflow propio: las imágenes de terceros necesitan otra regla de verificación (digest de una lista cerrada) o la excepción `firma_saltar`. |
| §7.5 | `pag_planes` y la «regla de prorrateo de R1» son de una spec en borrador. Los únicos planes en código son `basico/intermedio/premium` de infra-contabo. |
| §7.7 Respaldo | Nombrar la herramienta real: restic a R2, repo `isla-<slug>`, clave por repo. La restauración semanal por isla solo está en la rama. |
| §7.7, §7.9 Monitoreo | Kuma vigila el servidor, no cada instancia. El sondeo por instancia es trabajo nuevo. |
| §7.9 costo de respaldo | El rol asume el free tier de R2 (10 GB) con alerta al 80 %: el volumen de los servicios (Documentos reserva 50 GB) lo supera. |
| §8.2 | El conector ARCOP es un contrato nuevo. Los puntos de extensión reales son `PropagaSupresion` y `PropagaRectificacion`, de enlace único; la evidencia va a `privacidad_bitacora` vía `RegistroDeEvidencia`. |
| §11 S3 | Sumar: subcomando de aplicar y retirar, varios proyectos compose por isla, verificación de imágenes de terceros, dominio aparte, ruta de secretos del ejecutor. Su dependencia real es «`desplegar` en `main`». |
| §11 S5 | El preset `inertia-react` es una consola de operador en `/consola`, no un dashboard de cliente. |
| §11 S6 | Depende de un contrato de conector que no existe, no solo del «Módulo Cumplimiento». |
| §11 cierre | «S1 y S2 no dependen de nada sin construir» vale para S1. S2 necesita tenant y el transporte de encargos, y ninguno existe. |

## Lo que no verifiqué

- El servidor: nada de lo anterior se comprobó en Contabo (delegación de cgroups efectiva, respaldos encendidos, Kuma).
- `group_vars/contabo/vars.yml` y `group_vars/contabo/islas.yml`: no los abrí; no sé qué está activo en producción.
- Las specs de U7, R1, Cumplimiento y Studio (en sus ramas): no las leí, solo comprobé que las ramas traen documentos
  y no código.
- `Preset.php` del preset `inertia-react`: las versiones salen de la descripción de `preset.json`.
- Los homónimos `generador/Consola/Catalogo.php` y el rol `islas-hermes`: vistos por nombre, sin abrir.
- Si `hefesto estado` y `hefesto empaquetar` despachan: es lectura de `bin/hefesto`, no una ejecución.
- PR abierto de `feature/hefesto-desplegar`: no consulté GitHub.
