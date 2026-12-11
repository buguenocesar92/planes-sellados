# deps-20261128 — cierre de CVE y actualización de dependencias (hefesto-portal)

Rama: `chore/deps-20261128` · base: `origin/develop` (3b062ed) · plan:
`.superpowers/minimax/deps-20261128/plan.md`

## Qué cambió

Un solo archivo: **`composer.lock`** (10 paquetes). `composer.json` no se tocó.

| Paquete | Antes | Después | Aviso que cierra |
|---|---|---|---|
| league/csv | 9.29.0 | 9.30.0 | PKSA-kwst-yd6p-pksp (GHSA-m9j4-54gj-jvf8, DoS en CharsetConverter) |
| symfony/html-sanitizer | v8.1.11 | v8.1.13 | CVE-2026-133756 |
| symfony/http-kernel | v8.1.11 | v8.1.13 | CVE-2026-133743 |
| symfony/http-foundation | v8.1.11 | v8.1.13 | dependencia del bundle |
| symfony/mailer | v8.1.10 | v8.1.12 | CVE-2026-133751 |
| symfony/mime | v8.1.10 | v8.1.12 | dependencia del mailer |
| symfony/routing | v8.1.11 | v8.1.12 | CVE-2026-133746 |
| symfony/var-dumper | v8.1.10 | v8.1.12 | dependencia |
| symfony/polyfill-php85 | v1.43.0 | v1.44.0 | dependencia |
| egulias/email-validator | 4.0.4 | 4.0.5 | dependencia del mailer |

Ningún salto de major. Es exactamente el juego que fija el plan (8.1.12/8.1.13 +
csv 9.30.0) y el que produce el comando del plan:

```
composer update symfony/html-sanitizer symfony/http-kernel symfony/mailer \
    symfony/routing league/csv --with-dependencies
```

Del lado de npm no hubo nada que cambiar: `npm audit` da 0 vulnerabilidades en la raíz
**y** en `e2e/` (que tiene su propio `package-lock.json`).

## Verificaciones

Todo con `verificar.sh deps-20261128 …`; el código de salida real de cada bloque está
en `verificacion.txt`.

| Tarea | Comando | exit |
|---|---|---|
| 1 | `composer audit --locked && phpstan analyse (nivel 8) && pest && npm audit` | 0 |
| 2 | `npm audit --package-lock-only && npm ci --ignore-scripts && npm run build && npm run test:js` | 0 |
| final | lo anterior + `red-team-fuzzer .` + `universal-pattern-detector --with-semgrep .` | 0 |

Salidas que importan, textuales:

- `composer audit --locked` → «No security vulnerability advisories found.»
- `phpstan analyse` (nivel 8) → «[OK] No errors»
- `pest` → «Tests: 2594 warnings, 1 skipped, 193 passed (16164 assertions)», **0 fallos**
  (los 2594 warnings son el aviso de Dotenv por el `.env` ausente; ver más abajo).
- `npm audit --package-lock-only --audit-level=moderate` → «found 0 vulnerabilities»
- `npm run build` → «✓ built in 960ms»; `npm run test:js` → «21 passed / 299 passed»
- `red-team-fuzzer .` → «0 ALTO, 0 MEDIO … sin hallazgos en las reglas estáticas»
- `universal-pattern-detector --with-semgrep .` → «0 ALTO, 0 MEDIO, 0 BAJO … Sin hallazgos»

## El entorno de pruebas (lo que hubo que armar)

El worktree no trae ni `.env` ni base de pruebas, y el host (Ubuntu 26.04) no trae
`pdo_pgsql` ni `qpdf`. Sin eso la suite se cae a SQLite y fallan 86 pruebas por
causas del entorno, no del código (es lo que midió el prototipo del plan). Lo que se
armó, todo desechable y fuera del repo:

- **MariaDB** `deps-portal-db` en 127.0.0.1:33992 (base `sistema_test`).
- **Redis** `deps-portal-redis` en 127.0.0.1:33993 (no se tocó el Redis de la máquina).
- **Registro de tenants** (Postgres 17) `deps-portal-registry` en 127.0.0.1:5432, con
  las 19 migraciones reales de `hefesto-registro` y el fixture `demointerno.sql`
  (mismos pasos que `bin/registry-test-up`, sobre un contenedor propio para no tocar
  el del checkout principal).
- **`pdo_pgsql`**: el `.deb` de sury (8.4.28-3+debsuryorg24.04.1+1, la misma versión
  que el PHP instalado) descomprimido en `/tmp` y cargado con
  `PHP_INI_SCAN_DIR=/etc/php/8.4/cli/conf.d:/tmp/php-extra` — sin sudo, sin tocar el
  PHP del sistema.
- **`qpdf` 11.9.0** (el de noble): mismo truco con el `.deb`. Se usó el de noble a
  propósito: el 12.3.2 de Ubuntu 26.04 hace caer «acepta un PDF normal con el texto de
  la página comprimido» (lo dice el propio `ci.yml`, y es por eso que el runner de CI
  es `ubuntu-24.04` y no `latest`).
- **Nombre `registry-test`**: sin sudo no se puede escribir `/etc/hosts`, así que se
  resolvió con `HOSTALIASES` (glibc lo respeta en `getaddrinfo`): `registry-test` →
  `localhost` → 127.0.0.1:5432.
- **Sin `.env`**: el hook del entorno bloquea leer o escribir `.env` por shell. Las
  variables van por entorno (`DB_*`, `REDIS_*`, `REGISTRY_*`, `APP_KEY`). Efecto
  colateral: Dotenv avisa por cada test de que no encuentra `.env`, y la suite
  reporta miles de *warnings* (Pest cuenta como warning el test que emite un aviso de
  PHP) en vez de *passed*. No es un fallo: el código de salida es 0 y no hay ni un
  `⨯`.

**Una corrección al plan**: la contraseña de pruebas que proponía el plan (`sp`, dos
letras) hace fallar `SaludDelSistemaTest::«no expone contraseñas ni claves en la
pantalla»», porque la cadena `sp` aparece dentro de la palabra «Espacio» del JSON de
salud. Se usó la misma que CI y que `docker-compose.yml`: `sistema_pass`.

## Lo que no se hizo (y por qué)

- **No se volvió a correr `composer update`**: el lock ya estaba en el estado que pide
  el plan (lo dejó la corrida anterior de esta misma tarea, con el mismo comando).
  Correrlo hoy subiría además `symfony/html-sanitizer`, `http-foundation`, `mime`,
  `event-dispatcher` y `error-handler` a **8.2.0**, una minor publicada después de que
  el plan se sellara y fuera de la tabla de versiones del plan. No se tomó ese paso.
- **No se tocó** `composer.json`, `.github/workflows`, ni los PR #31, #36 y #37.
- **No hubo push, PR, CI ni merge**: fuera de alcance según el plan.
- **No se tocó el CHANGELOG**: el plan deja la Tarea 1 como «único cambio» y ahí solo
  entra `composer.lock`.
