# Historia de git de los repos Hefesto: rastros de origen municipal (Graneros)

Fecha: 2026-12-01 · Solo lectura. Git siempre con `-c core.fsmonitor=false -c core.hooksPath=/dev/null`; `gh` con la
cuenta por defecto `buguenocesar92` (sin cambio de cuenta, sin leer `.env` ni secretos).
Alcance: `git log --all` (todas las ramas, locales y remotas, y tags) de los repos base de `~/Dev/personal` (se ignoran
`wt-*`; los worktrees de `~/ai-worktrees` son ramas de estos mismos repos y ya quedan cubiertos por `--all`; el único
repo independiente allí, `_tmp-disc-merge`, es municipal y no se cuenta). Fuente de partida: `muni-a-hefesto-inventario-20261201.md`.

Marcadores (sin distinguir mayúsculas): `graneros`, `municipalidad de`, `laravel-muni`, `muni-ui`, `muni-php-runtime`,
`atencionvecino`, `venta-puestos`, `sigdom`, `escudo`, dominios `*graneros*.cl/.test/.ts.net`, correos `@…graneros`,
más una pasada por nombres de archivo (`muni|graneros|escudo|gob-|municipal`). Ninguna ruta aquí copia datos personales.

Cifras: 40 repos git revisados (+4 carpetas sin `.git`, ver «No verificado»). **26 con algún hallazgo** (de ellos 9 con
contenido de origen municipal real; el resto son nombres/menciones en planes, tests o textos). 14 limpios.
Ningún repo tiene forks (`forkCount` = 0 en todos). Tags solo existen en 12 repos.

Leyenda de gravedad: **ALTA** = código, activos, credencial o dato de la entidad municipal; **MEDIA** = texto/identidad
municipal nombrada o infraestructura descrita; **BAJA** = nombre de sistema o comuna en docs/tests.

---

## 1. Tabla resumen (repos con hallazgos reales o relevantes)

| Repo | Gravedad | Tipo | Desde commit | En árbol actual (rama por defecto) | Ramas publicadas | Tags | Visibilidad | Dependencia vigente |
|---|---|---|---|---|---|---|---|---|
| `hefesto-arcop-open-gen-auditor` | ALTA | código (namespace `Muni\Arcop`), nombre de paquete, README/CHANGELOG, tests con `atencionvecino` | `ac3b348` 2026-10-17 (importado de zip) | **SÍ** (main y develop) | main, develop y otras (9 ramas remotas) | `v0.4.1` | PRIVADO | **SÍ**: `composer.json` pide `muni-graneros/laravel-muni-shared ^1.16` y se llama `muni-graneros/laravel-arcop-panel` |
| `arcop-open-gen-auditor-sistema-completo` | ALTA | idem (mismo código, otra copia) | `162c79c` 2026-10-17 | **SÍ** | ídem | `v0.4.1` | PRIVADO | **SÍ**, igual que arriba |
| `hefesto-laravel-shared` | ALTA (histórica) | implementación anterior «derivada de código ajeno» (paquete compartido municipal renombrado a `Hefesto\Shared`) | `0446d4a` 2026-10-05 | no (retirada en `65b43fa` 2026-11-23; reescritura limpia) | 13 ramas remotas contienen la base | `v0.1.0`, `v0.2.0` (anteriores a la limpieza) | PRIVADO | no (main: `hefesto/laravel-shared`) |
| `hefesto-laravel-ui` | ALTA (histórica) | idem; CSS y componentes; tests con comentarios de `atencionvecino`/`discapacidad` | `d4c1566` 2026-10-05 | no (retirada en `e4d2882` 2026-11-23). Quedan `docs/THIRD_PARTY_NOTICES.md` con mención a `laravel-muni-ui` y a una «declaración de titularidad» (2026-12-01) | 23 ramas | `v0.1.0`, `v0.2.0`, `v0.2.1`, `security-2026-10-29` | PRIVADO | no |
| `hefesto-laravel-arcop-panel` | ALTA (histórica) | idem | `95ca2a5` 2026-10-05 | no (retirada en `ba03f08` 2026-11-23) | 11 ramas | `v0.1.0` | PRIVADO | no |
| `hefesto-laravel-mfa`, `-acceso`, `-candados`, `-centinela`, `-onboarding`, `-panel-base` | MEDIA (procedencia sin verificar) | «Importación inicial desde la base propia» 2026-10-04/05; **sin** marcadores textuales y **sin** commit de retirada/reescritura | `d2510f8`, `33a22cd`, `4b33584`, `f2fc217`, `87e2245`, `c6c714f` | sí (es el código vigente) | 5–21 ramas cada uno | `v0.1.0` (+ `v0.2.0`/`v0.1.1`/`security-2026-10-29` según repo) | PRIVADO | no por nombre; el plan 0.3.0 de MFA portará `laravel-muni-mfa@4bc09b0` (solo docs/planes hasta ahora) |
| `infra-contabo` | ALTA | **credencial**: clave `gh_lectura_muni_graneros` (token GitHub de solo lectura de la cuenta muni, cifrado con sops/age) en `group_vars/contabo/secretos.sops.yaml`; además rutas de token `gh-muni-graneros.token`, rol `islas-hermes`, scripts y docs que nombran hosts/repos municipales | `b3ddad6` y `677c6e6` 2026-10-20 (el nombre de la clave aparece desde `072960d` 2026-10-16) | el cifrado **no** está en main/develop (quitado 2026-11-14: `34ccf6c`, `4a122f7`, `05ef112`, `32457f6`). En main siguen menciones textuales: README, `roles/islas-hermes/{defaults,tasks}`, `scripts/cf-apex/rotar-vpn.sh`, docs 2026-09/10 | el valor cifrado está en `origin/bugfix/ci-lint-y-bats` y `origin/feature/agy-integraciones-contabo`; los nombres/menciones en main y en 66 ramas | ninguno | PRIVADO | no |
| `hefesto-portal` | MEDIA-ALTA | activos `public/vendor/muni-ui/{filament.css,filepond-video.js,nombre-accesible-select.js}` (con CSS de escudo/identidad), dominio `municipalidadgraneros.cl` y correos `@graneros.test` en config/tests/comando, título de test «Portal Municipal Graneros», anécdotas de incidentes de sistemas municipales en `.ai/rules` y skills | `6e7a6ff` 2026-10-02 (proyecto generado desde el scaffold municipal) | activos y dominio: no (borrados 2026-10-05 en `0a0b21c`; dominio ya no en config). Siguen: skills `.claude/skills/*` con ~30 menciones a sistemas municipales, 2 menciones en `PortadaTest`, 1 en `WorkflowDeDespliegueTest` (lista negra), docs | 50 ramas remotas | `security-2026-10-29-portal`, `security-2026-10-29-portal-2` | PRIVADO | no |
| `recordatorios` | ALTA | los mismos activos `muni-ui` **todavía en el árbol**, dominio `municipalidadgraneros.cl` (docblock y `config/sitio.php`), `docs/PAQUETE-COMPARTIDO.md` (12 menciones), skills (~30), comentarios de CI con SHAs de commits de repos municipales, y en el commit inicial dependencias `muni-graneros/laravel-muni-shared` y `-ui` en `composer.lock`/Dockerfile | `d5d3bda` 2026-10-02 («entidad KraftDo, sin Graneros»); dependencias quitadas el mismo día (`a123a47`) | **SÍ** (activos `muni-ui`, dominio, docs, skills) | 27 ramas | `security-2026-10-29`, `security-2026-10-29-memlimit` | PRIVADO | no (composer sin paquetes muni) |
| `hefesto-scaffold` | ALTA (rama sin integrar) / MEDIA (main) | **imagen**: `presets/paquete-compartido/archivos-muni/public/vendor/muni-ui/logo-graneros.png` (46 931 bytes) y los assets `muni-ui`; `tools/usar-paquete-compartido.php`, `Preset.php`, `docs/PAQUETE-COMPARTIDO.md` y `PROCEDENCIA.md` nombrando `muni-graneros/laravel-muni-*`; `muni.example.yaml`. En main: CSS/skills con clases `gob-escudo`/`gob-bar` heredadas, `AegisFactoryTest` con «Automatización Graneros» | logo y assets: `0c46a6df` 2026-11-23; `PROCEDENCIA.md` `d5ef2396`; `muni.example.yaml` `3201f83f` 2026-11-19; `gob-*` en `ab4bacfa` 2026-10-05; «Automatización Graneros» `a4a877db` 2026-10-29 | logo/assets/porte muni: **no** en main ni develop; solo en `origin/feature/a0-entidad-muni`, `origin/feature/a6-skills-docs` y `origin/feature/aegis-swarm-engine` (1 rama cada una). En main/develop: sí `gob-*` y `AegisFactoryTest` | 1 rama por cada pieza, 213 ramas remotas en total | `v0.1.0` y 4 más (contienen solo `ab4bacfa`, no el logo) | PRIVADO | no |
| `hefesto-studio-docker` | MEDIA | texto: `CATALOGO.md` con contenedor de auditoría de un sistema municipal, Keycloak del bloque municipal, «50 contenedores activos de la ciudad de Graneros», ubicación de secretos institucionales | `f0f1001` 2026-10-26 | no (no existe en main) | `origin/feature/catalogo-hefesto-catalogo-ssot` | ninguno | **PÚBLICO** |
| `portafolio` | MEDIA | texto: empleo en «Ilustre Municipalidad de Graneros» en el dossier del CV (ES/EN); spec local que cita la cuenta `muni-graneros` y reglas «nada de Graneros» | `b00bbc9` 2026-10-29 (dossier) | **SÍ** (`src/data/dossier.ts` en main) | main; el spec no está publicado | ninguno | **PÚBLICO** |
| `hefesto-pos` | MEDIA | texto: `.superpowers/minimax/flujo-smoke-02/invocacion.txt` (volcado de una corrida de Codex con listado de directorios; 156 líneas con «graneros», nombres de sistemas municipales) y spec que nombra `web-graneros`/`atencion-vecino` como fuera de alcance | `603bc2d` 2026-10-13 (spec), `650d031` 2026-10-19 (volcado) | **SÍ** (main) | 8 ramas | ninguno | PRIVADO | no |
| `hefesto-signudoc` | BAJA-MEDIA | texto: docs/spec del puente nombran los contenedores Postgres municipales del Xeon (solo para prohibir su uso) | `7e32b4f` 2026-11-27 | **SÍ** (docs) | main | ninguno | PRIVADO | no |

## 2. Repos con menciones de BAJA gravedad (nombres de sistemas/comuna en texto o tests)

| Repo | Qué hay | Desde | En árbol | Visibilidad |
|---|---|---|---|---|
| `configsync` | `municipal.conf` (patrones de repos municipales, p. ej. `laravel-muni-*`), `lib/openrouter.sh` (decide por remoto `muni-graneros`/`github-graneros`), tests/planes con `atencionvecino` | 2026-09-15 (`edf357f`, `56e8509`) | sí | PRIVADO |
| `ecosistema-obsidian` | catálogo `EXCLUDED_PROJECT_NAMES` con nombres de repos municipales, entidad «Graneros» en el generador, tests/planes con nombres de repos y tags `muni` | 2026-09-07 (`262ed59`, `1234f5a`) | sí | PRIVADO |
| `xeon-rc-orchestrator` | tests/planes con rutas ficticias `muni/seguridad-graneros`, `rrhh-graneros` | 2026-11-22 (`59674b1`) | sí | PRIVADO |
| `hefesto-scaffold` (resto) | planes/tests/specs que citan repos municipales como ejemplos (obsidian-sync, requerimientos, módulo de cumplimiento, specs muni-producto del 2026-12-01 **solo en rama local** `feature/docs-muni-producto-specs`); correo ficticio de prueba `juana.perez@graneros.cl` (dato inventado) | 2026-11-19…12-01 | solo en ramas; no en main (salvo lo indicado arriba) | PRIVADO |
| `calify-fit` | plan `.superpowers/minimax/backend-api/plan.md` dice que la cuenta activa de `gh` es `muni-graneros` | `0f4f944` 2026-11-14 | no verificado en árbol (archivo de plan) | PRIVADO |
| `cumplimiento-abierto` | lista negra intencional (`graneros`, `muni graneros`…) y su hash en `privado/guardia`; es una **guardia**, no un rastro | `a743ed5` 2026-11-29 | sí | sin remoto (solo local) |
| `hefesto-laravel-acceso`, `-candados`, `-mfa` | planes `.superpowers/minimax/*` que citan `laravel-muni-mfa` y rutas de `~/Dev/muni` (el de MFA: porte previsto de `laravel-muni-mfa@4bc09b0`, 2026-12-01) | 2026-12-01 | sí (planes/specs) | PRIVADO |
| `hefesto-cotizador`, `calify-fit-api`, `portafolio-backend` | generados con el scaffold: `tests/Feature/CandadosDeMuniSharedTest.php` (solo el nombre del archivo; usa `Hefesto\Shared`), fixtures `PaginaSinEscudo` (escudo = Shield/permisos, **falso positivo**), CSS/skills con `gob-escudo`/`gob-bar` heredados; `portafolio-backend` además el spec con la cuenta `muni-graneros` | 2026-11-11/16/29 | sí | PRIVADO |

## 3. Falsos positivos y sala limpia (anotados aparte)

- **Graneros como comuna de un catálogo público** (código CUT 06106), sin relación con la municipalidad como cliente:
  `hefesto-lead-finder` (demo de negocios, reglas de comunas, `AGENTS.md`), `hefesto-anonimizador` (`comunas.csv`, corpus de
  pruebas), `hefesto-laravel-centinela` (dato de prueba `comuna`), `recordatorios-mvp` y `recordatorios` (`comunas.csv`,
  migración de catálogos), `hefesto-scaffold` (dataset CUT en `develop`).
- **Reglas de «cero Graneros» (sala limpia / guardias)**, no son contaminación: `recordatorios-mvp` (`CLAUDE.md`, spec,
  plan y `scripts/guardrails.sh`, que lista nombres de sistemas municipales como patrones **prohibidos**; `hefesto-lead-finder/AGENTS.md`;
  `hefesto-anonimizador/README.md` («nada de esto toca sistemas de la Municipalidad…»); `cumplimiento-abierto` (lista negra).
- `escudo` como permiso de Shield (`PaginaSinEscudo`, `WidgetSinEscudo`) y `patron-oportuno` (corpus PHP congelado,
  coincidencia de `escudo` en comentario): falsos positivos.

## 4. Detalle de los hallazgos ALTA

### 4.1 `hefesto-arcop-open-gen-auditor` y `arcop-open-gen-auditor-sistema-completo` (dos copias del mismo código municipal)
- Es el paquete municipal `laravel-arcop-panel` importado desde zip el 2026-10-17 (`ac3b348` / `162c79c`). En `origin/main` y
  `origin/develop`: `composer.json` se llama `muni-graneros/laravel-arcop-panel`, autoload `Muni\Arcop\`, requiere
  `muni-graneros/laravel-muni-shared ^1.16` con repositorio VCS `github.com/muni-graneros/laravel-muni-shared`; 44 archivos PHP,
  16 archivos con menciones de los marcadores (README, CHANGELOG, `CLAUDE.md`, `docs/IDENTIDAD-DEL-PAQUETE.md`, tests con
  `'sistema' => 'atencionvecino'`, `resources/css/arcop-panel.css`).
- Tag `v0.4.1` contiene la dependencia. Existen ramas ya renombradas a `hefesto/arcop-open-gen-auditor`
  (`bugfix/claude-sin-muni`, `feature/adopcion-shared-1`) **sin integrar** en main/develop.
- PR: `hefesto-arcop…` 3 cerrados/3 abiertos; `…sistema-completo` 3 cerrados/3 abiertos (contenido de PR no inspeccionado).
- Riesgo: el paquete exige un repo privado de la cuenta muni; si algún día se publica o se clona con otra credencial se
  filtra el vínculo; y es código municipal en dos repos Hefesto con historia pública de rama.

### 4.2 `hefesto-laravel-{shared,ui,arcop-panel}`: historia previa a la reescritura
- Primer commit «Importación inicial desde la base propia» (2026-10-04/05), ya con namespace `Hefesto\…`, por lo que **no hay
  marcadores textuales del origen**; la prueba es la propia historia: los commits `65b43fa` (shared), `e4d2882` (ui) y
  `ba03f08` (arcop-panel) dicen «Retirar la implementación anterior, derivada de código ajeno, antes de la reescritura limpia»
  (2026-11-23). Todo lo anterior (incluidos los tags `v0.1.0`/`v0.2.x`, 11-23 ramas remotas) sigue accesible en la historia.
- `hefesto-laravel-ui` (2026-12-01, `eead52c`/`1f5f95c`): `docs/THIRD_PARTY_NOTICES.md` y una «declaración de titularidad» del autor
  nombran explícitamente `laravel-muni-ui` como base común escrita por el mismo autor. Es el único registro formal de procedencia.
- Los otros seis paquetes `hefesto-laravel-*` nunca tuvieron retirada: su historia entera parte de esa «base propia»; el
  inventario los llama «sala limpia v0.1.0», pero **la historia no lo demuestra** (ver «No verificado»).

### 4.3 `infra-contabo`: credencial de otra entidad en historia
- Clave `gh_lectura_muni_graneros` (token de lectura de la cuenta municipal) añadida a `group_vars/contabo/secretos.sops.yaml`
  el 2026-10-20 (`b3ddad6` en `origin/bugfix/ci-lint-y-bats`; `677c6e6` en `origin/feature/agy-integraciones-contabo`). Está
  cifrada (sops/age) y **no** llegó a main ni develop (comprobado: `git log origin/main -S gh_lectura_muni_graneros -- group_vars` vacío),
  pero sigue en esas dos ramas remotas. Hermes llegó a desplegar `/etc/hermes/gh-muni-graneros.token` (hasta `34ccf6c`, 2026-11-14).
- Mezcla de entidades prohibida por la regla fija: el valor cifrado debería considerarse comprometido a efectos de rotación
  (el token es de la cuenta municipal) aunque la clave age no sea pública. No se leyó ni descifró nada.
- Menciones vigentes en main: README (4), `roles/islas-hermes/defaults/main.yml` (ruta bloqueada `credenciales-graneros`),
  `secretos.yml`, `scripts/cf-apex/rotar-vpn.sh` (vps-graneros, alias SSH `github-graneros`), planes/specs de Hermes.

### 4.4 `recordatorios` y `hefesto-portal`: arrastre del scaffold municipal
- Ambos nacen el 2026-10-02 («Genera el proyecto con el scaffold (entidad KraftDo, sin Graneros)»), pero el primer commit
  trae `public/vendor/muni-ui/*`, dominio `municipalidadgraneros.cl` en ejemplos/`DOMINIOS_INDEXABLES`, correos `@graneros.test` en
  tests y las dependencias `muni-graneros/laravel-muni-shared`/`-ui` (composer.lock y Dockerfile).
- `recordatorios` los conserva hoy (activos `muni-ui`, dominio, `docs/PAQUETE-COMPARTIDO.md`); `hefesto-portal` los limpió el
  2026-10-05 pero quedan en historia y en 50 ramas y tags `security-2026-10-29-portal*`.
- Skills copiadas a ambos repos (`blade-livewire-design`, `catalogo-funcional`, `mapa-funcional`, `inertia-react-design`,
  `auditoria-seguridad`) citan incidentes con nombres de sistemas municipales (texto).

### 4.5 `hefesto-scaffold`
- El **único binario con identidad municipal** de todo el análisis es `logo-graneros.png`, solo en `feature/a0-entidad-muni`
  (commit `0c46a6df`, 2026-11-23): no está en main, develop ni tags. Junto a él viajan los assets `muni-ui` y el cableado hacia
  `muni-graneros/laravel-muni-*` (`tools/usar-paquete-compartido.php`, 13 líneas). `PROCEDENCIA.md` en `feature/a6-skills-docs`.
- Esa rama implementa la «excepción de César (2026-11-23)» del CLAUDE.md global; si se mergea a develop/main, el escudo y los
  assets pasan a la rama por defecto de un repo con 213 ramas remotas. 37 PR abiertos, 100+ cerrados/mergeados.
- En main ya está (desde el import inicial `ab4bacfa`, tag `v0.1.0`): CSS `hefesto-ui/filament.css` con clases del shell
  institucional `gob-escudo`/`gob-bar` y su comentario de contraste, además de `AegisFactoryTest` con el nombre «Automatización Graneros».

---

## 5. PR cerrados y forks (cuenta `buguenocesar92`, `--limit 50`)

Forks: 0 en todos los repos. PR cerrados (incluye los mergeados; el contenido de los PR no se inspeccionó):
scaffold 50+/37 abiertos, portal 36, recordatorios 32, infra-contabo 50+, calify-fit-api 42, hefesto-laravel-ui 16,
hefesto-laravel-mfa 12, hefesto-studio-docker 11, hefesto-cotizador 7, hefesto-laravel-shared 6, hefesto-laravel-arcop-panel 6,
portafolio 5, hefesto-pos 3, los dos arcop 3 cada uno. Existen refs `origin-prs/*` locales (se ven PR heads): se puede
contrastar sobre ellas, pero no se hizo.

## 6. Limpios (revisados, sin hallazgos en historia)

`hefesto-laravel-onboarding` y `hefesto-laravel-panel-base` (sin marcadores textuales; ver caveat de procedencia en §4.2),
`hefesto-registro`, `l2farm`, `notion-obsidian`, `ordenia`, `ordenia-docker-coolify-supabase` (PÚBLICO), `spaudit-corregido`,
`storage-onedrive-docker-2fa` (PÚBLICO), `ytm-curator-d` (sin remoto), `calify-fit-api` en lo no fixtures (solo el patrón
scaffold de §2), `hefesto-laravel-arcop-panel` sin marcadores (pero con la historia previa de §4.2),
`hefesto-laravel-shared` sin marcadores (idem). Cero marcadores literales: onboarding, panel-base, registro, l2farm,
notion-obsidian, ordenia(2), spaudit-corregido, storage-onedrive-docker-2fa, ytm-curator-d, `hefesto-laravel-shared`,
`hefesto-laravel-arcop-panel` (14 repos).

## 7. No verificado (y por qué)

1. **Procedencia de los 6+3 paquetes `hefesto-laravel-*`**: la historia solo dice «base propia»; sin marcadores no se puede
   probar ni descartar que parte del código sea el paquete municipal renombrado. Habría que comparar contra los repos
   `laravel-muni-*` (no se abrieron para respetar «solo lectura» sobre `~/Dev/muni`) o con una medición de similitud (jscpd).
2. **Imágenes y binarios con nombre neutro** (p. ej. un escudo guardado como `logo.png`): la búsqueda fue por contenido
   textual y por nombre de archivo; no se inspeccionaron binarios. Solo se halló `logo-graneros.png` por nombre.
3. **Contenido de los PR cerrados** (títulos/cuerpos/comentarios) y de issues: solo se contaron.
4. **Trabajo sin commitear** y worktrees de `~/ai-worktrees` / `wt-*`: solo se cubren sus commits (vía `--all`); lo no commiteado no.
5. **`calify-fit`**: el hallazgo está en un plan de rescate; no se verificó si sigue en el árbol de la rama por defecto.
6. **`cotizador-stealth`, `mvp`, `portafolio-nicolas-bugueno`, `umbral-codigo`**: carpetas sin `.git`; no se revisaron.
7. **`cumplimiento-abierto` y `ytm-curator-d`** no tienen remoto: visibilidad/ramas publicadas no aplican.
8. **Datos personales reales**: no se buscó RUT de personas reales (solo se vio un correo/RUT/teléfono ficticios en tests del
   scaffold); la pasada buscó marcadores de entidad, no un barrido de PII.
9. **Secretos**: no se descifró ni se leyó ningún `.env`/sops; la presencia en `infra-contabo` se infiere de nombres de clave y diffs.
10. **Ramas remotas no fetch-eadas** o más nuevas que el último `fetch` local no se ven; todo se midió con las refs locales tal como estaban.

## 8. Prioridad sugerida (para decidir, sin acción hecha)

1. Los dos repos `arcop-open-gen-auditor*`: código y dependencia municipal vigentes en main/develop.
2. `infra-contabo`: token municipal cifrado en dos ramas remotas (rotar/purgar esas ramas, tratar el token como comprometido).
3. `hefesto-scaffold`: `feature/a0-entidad-muni` (escudo + assets) no debe llegar a una rama por defecto sin decisión; `gob-*` ya en main.
4. `recordatorios`: activos `muni-ui` y dominio municipal aún en el árbol.
5. Repos públicos: `hefesto-studio-docker` (rama con catálogo de infraestructura municipal) y `portafolio` (empleo en el CV, decisión de César).
