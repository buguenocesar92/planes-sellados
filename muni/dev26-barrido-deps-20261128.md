# Barrido de dependabot y cve-autofix en muni-graneros (28-nov)

El alcance son 15 repos con 51 PR abiertos. Quedan fuera:
- **seguridad-graneros:** lo lleva dev-49.
- **SIGDOM:** fuera por decisión de César.
- **venta-puestos:** es de dev-ee.
- **PR propios de dev-17:** no se tocan (ferias #131, plataforma #128 y #129, cas #7 y #8, dispositivos #142,
  scaffold-pwa #195).

ferias-api no tiene PR de dependabot ni de cve-auto. El inventario sale de `~/ai-worktrees/dev26/deps/inventario.tsv` y
`clasificacion.txt`. Los clasifiqué comparando las versiones del lock del PR con las de develop, o con las de la rama de
audit en los repos que la tienen.

## Superados (14): se cierran con «superado por …», sin borrar la rama

| Repo | PR | Superado por |
|---|---|---|
| discapacidad | #135 (webauthn-lib 5.3.17) | develop |
| control-acceso | #173 (webauthn-lib) | develop |
| scaffold-pwa | #187 (webauthn-lib) | develop |
| paginaweb | #186 (league/csv 9.29.1; además tiene conflictos) | develop |
| feria | #147, #149, #150, #151 | #153 (audit) |
| licencias | #170, #171, #172, #173 | #175 (audit) |
| atencionvecino | #181, #182 | #183 (audit) |

Los PR superados por develop se cierran ya. Los superados por un PR de audit se cierran cuando ese PR entre a develop.

## Aplicables: se integran en una rama por repo, `bugfix/claude-deps-20261128`, solo en local

| Repo | PR | Qué sube |
|---|---|---|
| control-acceso | #175, #163, #162 | Filament 5.12 y shield 4.3; npm menores (rolldown, vite); e2e con Playwright 1.65.1 |
| paginaweb | #185 | Filament 5.12, shield 4.3 y php-jwt |
| rrhh | #128 | Filament 5.12 y shield 4.3 |
| feria | #143 | Filament 5.12 y shield 4.3 |
| licencias | #162 | Filament 5.12 y shield 4.3 |
| credenciales | #88, #87, #86, #85 | Filament 5.12; marked; Playwright 1.65.1; autoprefixer y browserslist |
| atencionvecino | #176 | Laravel 13.43, guzzle 8.6, octane 2.25 y muni-shared |
| cas | #1, #2, #3, #9, #10 | npm menores y e2e; acciones sbom-action 0.24.4 y cosign-installer 4.1.4 |
| scaffold-pwa | #184, #169, #168 | e2e; npm menores (vite 8.3.8, motion); imagen de node |
| plataforma | #126 | personas: Laravel 12.73 y menores. Se hace después de #129 (dev-17), para no chocar en el lock |
| plataforma | #125, #114, #115 | pip de analytics, ocr y tts; polars 2.1 |
| network_discovery | #45, #46 | acciones; menores de uv |
| dahua-reports, dahua-bridge | #25, #35 | acciones |
| laravel-muni-ui | #38 | axe-core y Playwright |

laravel-muni-ui es público y tiene el CI deshabilitado, así que se verifica solo en local.

En feria, licencias, credenciales, rrhh y atencionvecino la rama nace de su rama de audit (#153, #175, #92, #129 y
#183), porque las dos tocan el mismo `composer.lock`.

## Constructores

MiniMax dejó de responder el 28-nov durante la tanda 3 («ninguna cuenta MiniMax respondió bien»). Desde entonces
construye Claude sonnet, con haiku de respaldo (`deps/ciclo-claude.sh`). control-acceso, licencias y paginaweb
quedaron con Claude. Lo que ya había arrancado con MiniMax lo dice su log `deps/construir-<repo>.log`.

paginaweb: para sellar se quitaron 3 enlaces simbólicos externos (`public/assets`, `public/uploads` y
`public/docs/docs`), marcados con skip-worktree. Al cerrar el carril se restauran con `--no-skip-worktree` y
`checkout`.

## Decisiones de la ronda 2 y retome tras el reinicio del Xeon (28-nov)

**Paquetes que no se integran** (van en un carril aparte):
- `bezhansalleh/filament-shield` se queda en 4.2. La 4.3.1 devuelve 500 en el panel de roles y cambia las claves de
  permisos sin migración; paginaweb tiene `PinDeFilamentShieldTest`.
- `muni-graneros/laravel-muni-mfa` se queda en su versión actual, porque los tests `MfaVersion1262Test` la fijan.
- `spatie/laravel-permission` (7 → 8) y `laravel-muni-ui` (0.x) quedan en la versión de la base actual. Se fijan con
  `--with` contra el lock actual.

**Ramas rehechas desde su base de audit:** feria, licencias y rrhh. Se habían construido con shield 4.3.1.

**Ajustes al plan:**
- `comparar-unit.sh` usa `LC_ALL=C`. Sin eso, `comm` contaba como nuevos los fallos que ya existían.
- El final del plan incluye `red-team-fuzzer` y `universal-pattern-detector`.

**Cómo corre tras el reinicio:**
- Un carril a la vez por `~/bin/carga-segura` (`deps/cola.sh`).
- Antes de cada carril se sondea MiniMax; si no responde, construye Claude sonnet.

**Estado:**
- Aprobados: cas, network_discovery y dahua-reports.
- En cola: paginaweb, control-acceso, licencias, feria, rrhh, credenciales y atencionvecino. Después van, en
  ronda 2, scaffold-pwa, dahua-bridge y laravel-muni-ui.

## Ronda 3: assets de Filament y aprobados

- Los 6 repos con Filament versionan sus assets en `public/`. El Dockerfile usa `--no-scripts` y el CI comprueba
  que los assets estén al día. Por eso el plan suma `php85 artisan filament:assets` con su propio commit, y la
  verificación exige que no queden diferencias al publicar de nuevo.
- **Aprobados y auditados por mí** (Filament 5.12.0, shield 4.2.0, laravel-permission 7.4.2, audit en 0, solo
  archivos permitidos):

  | Repo | Constructor | Commits |
  |---|---|---|
  | control-acceso | MiniMax | 4: composer, assets, npm y e2e |
  | licencias | MiniMax | 2 |
  | feria | Claude sonnet | 2 |

- **Revisores:** rotan Codex, Antigravity y Copilot, con Opus de último recurso. Codex estuvo fuera mientras no tuvo
  perfil AppArmor.
- **Respaldo del constructor:** si MiniMax no encuentra cuenta al construir, el carril pasa a Claude sonnet.

## 28-nov noche → 29-nov

**En develop, con verde estricto:**
- token: dispositivos #141 y ferias-api #130;
- endurecimiento de Composer: discapacidad #142 y paginaweb #190;
- audit: feria #153, licencias #175, credenciales #92, rrhh #129 y atencionvecino #183.

**Cerrados como superados:** 10 PR de cve-auto.

**Esperan verde para entrar a develop:**
- feria #152, licencias #174 y credenciales #91, ya con develop traído;
- rrhh #130 y atencionvecino #185, el endurecimiento de Composer.

**Carril Laravel 13.44.1 + Filament 5.12.0** (rama `bugfix/claude-laravel-13441-20261128`, incluye assets):
- MiniMax construyó scaffold, dispositivos, ferias-api, discapacidad y cas, con 2 commits cada uno.
- La revisión no tuvo revisor (todas las casas en enfriamiento), así que se repite con la cadena nueva.

**Roles del 28-nov noche:**
- Codex (`gpt-5.6-sol`) es el arquitecto, MiniMax construye, Antigravity critica el plan y Copilot hace el code review.
- Claude solo despliega; además llegó a su límite semanal, que se renueva el 4-dic.

**Pendientes para Codex como arquitecto:**
- plataforma `personas-graneros` Laravel 12 → 13 (César lo aprobó);
- la segunda ronda de laravel-muni-ui, que construye MiniMax.

**Despliegue:** el release develop→main de dispositivos y ferias-api espera la firma de César. dev-2e ya cargó el
token nuevo en los 23 repos; tras el despliegue solo falta purgar las cachés de Actions.

## 29-nov madrugada

**En develop, con verde estricto:** feria #152, licencias #174, credenciales #91, rrhh #130 y atencionvecino #185.
Con eso, el endurecimiento del CI de Composer quedó en develop en todos los repos salvo plataforma, que tiene el PR
#130 en CI.

**PR del barrido de dependencias en CI:**

| Repo | PR |
|---|---|
| scaffold | #196 |
| cas | #12 |
| control-acceso | #183 |
| licencias | #177 |
| feria | #155 |
| rrhh | #131 |
| credenciales | #93 |
| network_discovery | #48 |
| dahua-reports | #27 |

Se publican también paginaweb y atencionvecino. paginaweb se publica con sus enlaces simbólicos restaurados.

**Carril Laravel/Filament:**
- Aprobados por Codex y en publicación: dispositivos, ferias-api y cas.
- scaffold y discapacidad están en la ronda 2. Lo que pidió la revisión es solo de redacción del mensaje de commit.
- Cuando entre scaffold, avisar a la sesión devsecops 6b, que lo trae a `feature/php86-base-20261128`.

**dahua-bridge:** escala a César por 4 rondas, pero las 4 las firmó Codex sin poder leer nada (error de bwrap con los
namespaces). Hay que repetir la revisión con otra casa; la skill exige `claude-switch claude` o una decisión de César
para seguir.

**Roles del 29-nov:** Fable 5.2 es el arquitecto, MiniMax construye, Copilot critica el plan y Antigravity revisa,
más el code review de Copilot.

## 29-nov, resultado del CI

**En develop:**
- plataforma #130: con este, el endurecimiento del CI de Composer quedó en todos los repos;
- barrido de dependencias: network_discovery #48, cas #12, licencias #177, dahua-reports #27 y credenciales #93.

**Rojos que requieren otra ronda** (los planifica el arquitecto del 29-nov, Fable):

| PR | Qué falla | Qué hay que hacer |
|---|---|---|
| rrhh #131 | PHPStan nivel 8 | Laravel 13.44.1 vuelve redundantes los `is_string()` de `app/Console/Commands/{GeocodeAddresses:26, ImportarLegado:55}` |
| control-acceso #183 | PHPStan nivel 8 | Mismo caso en `DetectarAnomalias.php:26`, más un «Result of && is always false» |
| feria #155 | E2E de accesibilidad | Violaciones graves en modo oscuro (`tests/accesibilidad.spec.ts:188`: escritorio, fiscalizaciones y usuarios) con Filament 5.12; falta medir el contraste |
| scaffold #196 | «Setup PHP» del E2E | Parece fallo de infraestructura; relancé solo lo que falló (run 46235817788) |

El arreglo de rrhh y control-acceso toca código y necesita un test nuevo.

**Lección:** los planes de bump no corrían PHPStan, y en los repos con Laravel deben correrlo.

## Rompen o son saltos de versión mayor: no se integran sin decisión de César

| Repo | PR | Motivo |
|---|---|---|
| credenciales | #72 | tailwindcss 3 → 4: hay que migrar la configuración y el CSS |
| atencionvecino | #177 | phpunit 11 → 13: cambian la API y los atributos de los tests |
| atencionvecino | #165 | symfony/yaml 7.4 → 8.1: es una versión mayor; se evalúa aparte |
| plataforma | #112 | laravel/framework 12 → 13 en personas: es una migración de Laravel |
| plataforma | #111 | spatie/laravel-activitylog 4 → 5: es una versión mayor |
| scaffold-pwa | #170 | MariaDB 13 en docker-compose: cambia la versión del motor de base |
| scaffold-pwa | #171 | Redis 8: es una versión mayor |

Para cada uno de estos haría falta un carril de migración propio.
