# CI/CD de Hefesto en el Xeon — 2026-11-22

## Hecho
- Instancia personal del CI del Xeon activa (slot 6, `ci-xeon-despachador-personal`), `RUNNER_CI=xeon` en hefesto-scaffold, hefesto-cotizador, calify-fit-api, calify-fit, infra-contabo (y portal). Vigilante de cuota NO activado (devolvería el CI a GitHub).
- calify-fit #13 (deploy Cloudflare Pages en el Xeon) mergeado a main (d2935c1).
- PR abiertos: hefesto-portal #35 (tests en el Xeon + candado de runners al día), hefesto-cotizador #5 (docblock), #7 (Astro en el Xeon), #8 (token de Composer acotado).
- 13 runs obsoletos cancelados (16 jobs liberados).

## Tarde: todo al Xeon (César confirmó directo)
- Firma, attestation, SBOM y GHCR también al Xeon (reemplaza la excepción de la mañana).
- hefesto-scaffold #130: firma, GHCR y los 4 jobs de Rust; rustup 1.29.3 verificado contra un sha256 fijado en el repo (`tools/ci/instalar-rustup.sh`), sin tocar la imagen de las VMs.
- hefesto-cotizador #7 ampliado: Astro, provenance y cosign. #8: token de Composer acotado.
- calify-fit-api: lo llevan otras sesiones (#35/#36).

## Noche 22→23-nov
- hefesto-portal #35 mergeado a develop (3b062ed), todo verde en el Xeon.
- hefesto-cotizador #8: el job «Política de workflows» fallaba en todas las ramas y en develop porque
  `check-toolchain-pins.sh` (heredado del scaffold) comparaba Rust/Go/Python que el cotizador no tiene.
  Plan `ci-pins-sin-nucleo`: cada comparación corre solo si su componente existe; test con fixtures.
  Aprobado (revisó Claude: Antigravity y Copilot sin cuota), empujado 9bc360f. Observación menor para
  cuando pase al scaffold: `integracion-nucleo.yml` sin `data-py` corta con «unbound variable».
- Secreto `COMPOSER_GH_TOKEN` ya existe (Actions y Dependabot, 20:46Z); los runs viejos fallaban por
  haberse creado antes.
- Barrido de runs-on: solo quedan jobs en GitHub en las PR abiertas (scaffold #130, cotizador #7) y en
  calify-fit-api `provenance` (solo corre en repos públicos: nunca corre) y su main (release #37 de otra sesión).

- Cola del Xeon ~01:00: 29 jobs de scaffold y 24 de cotizador esperando 3 slots personales (4-6), con el
  host en 8 GB libres. Ningún run en cola está obsoleto; es capacidad.
- Duplicados de otra sesión: hefesto-cotizador #10 (Astro al Xeon) repite parte de #7; hefesto-scaffold #131
  toca el candado de ubuntu-latest junto a #130. El que se mergee segundo va a necesitar actualizarse.

- hefesto-scaffold #130 mergeado a develop (80b69ff): firma, GHCR y los 4 jobs de Rust en el Xeon, todo verde.
- hefesto-cotizador #8 suma e6c524a: `DatabaseSeeder.php:23` llamaba a `esEntornoDeDemostracion()`, renombrado a
  `isDemoEnvironment()` en 9461e06; todo `db:seed` (y el arranque del contenedor) reventaba en develop. Test del
  seeder completo agregado. PHPStan no lo vio porque no analiza `database/` (pendiente: sumarlo, otro plan).
- Docker del Xeon se quedó sin pools de red; dev-b4 liberó 4. Arreglo de fondo (`default-address-pools` /24 en
  daemon.json, sudo + reinicio de dockerd) queda para César.

- hefesto-cotizador #8 suma 43e1f96: `preview.yml` tenía un grupo de concurrencia global con
  cancel-in-progress (cada PR cancelaba la preview de los demás); ahora es por PR, como scaffold #129.

## Estado al detener el CI personal (23-nov tarde, préstamo de slots 4-6 a muni por decisión de César)
- hefesto-cotizador #8 (HEAD 43e1f96): con e6c524a pasaron Playwright y política (Pint+Pest pasó en 9bc360f); falta la
  corrida completa sobre 43e1f96. Queda en cola hasta que dev-b4 levante el despachador personal.
- Al volver: mergear #8 a develop si está verde; luego actualizar #7 y #5 desde develop (traen el paso viejo del
  token, el chequeo de pins y el seeder roto) y mergear con CI verde. Decidir #7 vs #10 (Astro duplicado).
- Pendientes chicos: sumar `database` a los paths de PHPStan del cotizador (no vio el seeder roto; hoy da 5 errores en archivos heredados del scaffold: RolesSeeder:126,137, OnboardingToursSeeder:77 y la migración de activity_log:9,25, así que conviene arreglarlo primero en el scaffold); llevar
  la guarda de `check-toolchain-pins.sh` al scaffold con el ajuste del `unbound variable`.

## Pendiente de César
- Opcional: slot 7 para la instancia personal (sudo en `/etc/ci-xeon/config.env`); canal de Telegram propio de Hefesto.
- calify-fit #14 de otra sesión duplica el #13.

## Hallazgos
- Una VM del slot 6 quedó «busy» sin job 38 min; se detuvo a mano. Si se repite, plan para que el despachador la libere.
- Codex no puede commitear en worktrees (sandbox sin acceso al `.git` común): el arquitecto commitea lo que construye.
- El filtro de secretos de DeepSeek rechaza cualquier plan que cite workflows (`id-token: write`, `${{ secrets.X }}`).

## 23-nov tarde (local, CI personal detenido)
- hefesto-scaffold #139 (`fix/claude-phpstan-database`): PHPStan analiza `database/` (lo hereda cada proyecto) y
  corrige los 5 errores que destapa. Aprobado; verificado en local (PHPStan 0 errores, `tests/Feature` contra
  PostgreSQL 0 fallos). Espera CI del Xeon. El comentario de phpstan.neon dice «pasó a producción»: fue a develop.
- hefesto-scaffold #140 (`fix/claude-pins-sin-nucleo`, borrador): guarda por componente en
  `check-toolchain-pins.sh` + variables inicializadas + test con fixtures. Espera a que entre #131 (otra sesión,
  mismo test); luego merge de develop sin rebase, conservando los fixtures.
- Hallazgo: el vendor del checkout principal de hefesto-scaffold está desfasado del lock de develop
  (laravel-candados v0.1.0 vs v0.1.1): probar con él da un falso rojo en `CandadosDelEcosistemaTest`. En worktrees,
  instalar el vendor desde el lock con la caché de composer sin red (`composer:2.11.2 install`, `--network none`).
- Helpers: `/tmp/ai-worktrees/pg-pest.sh` (Pest contra PostgreSQL 17, sin red; `W=<worktree>`).

## 23-nov noche
- hefesto-cotizador #15 (`fix/claude-phpstan-database`, 066f373): port de scaffold #139 (PHPStan analiza `database/`, los
  mismos 5 errores corregidos). Apilado sobre #8 con base en su rama, para no gastar el slot 6 (Calify tiene prioridad).
  Antigravity (argon) lo aprobó y Claude lo confirmó. En local: PHPStan 0 errores y `tests/Feature` contra PG 0 fallos.
  Cuando #8 entre: cambiar la base a develop y esperar el CI.
- El CI personal volvió solo con el slot 6. #8 y #139 están en cola, sin reruns.
