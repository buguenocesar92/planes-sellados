# Transformación total a Hefesto — hefesto-vault-onedrive-api-2fa-v3

> **PLAN PROVISIONAL.** En esta sesión no hay una segunda casa con cuota: Codex está sin cuota
> (enfriamiento de 30 min) y el propio script de arquitecto informa «minimax-cuentas: ninguna cuenta
> MiniMax con saldo», así que `planificar` terminó con `consultar falló (rc=1)`. La instrucción de la
> sesión prohíbe llamar a Claude, Copilot y agy, y por eso no se intentó la cadena de críticos
> (copilot/opus prohibidos, deepseek sin cuota). El plan lo escribe MiniMax como arquitecto de la
> Dirección A y se sella con `ARQ_CRITICA_PLAN=0`, con el motivo escrito aquí. Queda pendiente de
> confirmación por otro arquitecto: **no se hace push, PR ni merge**.

- Repo: `Hefesto-spa/hefesto-vault-onedrive-api-2fa-v3`
- Worktree: `/home/cesar/ai-worktrees/vault2fa-mvp` · Rama: `feature/minimax-vault2fa-mvp` desde `origin/main` (31a49d6)
- Plan de origen: `/home/cesar/Dev/reports/personal/hefesto-transferencia-mvps-plan.md` → «Grupo B — transformación total» y «Corrección del plan tras el primer diagnóstico»

## Diagnóstico

1. **No hay CI.** `.github/` solo tiene `copilot-instructions.md` (enlace simbólico a
   `AI_GITFLOW_RULES.md`); no existe `.github/workflows/`. El punto (c) del plan Grupo B está
   incumplido. El informe de la corrección del plan (líneas 105-106) avisa: un pipeline que no corre
   nada es peor que no tener CI, porque es un verde falso.
2. **No hay `package.json`**: no existen los scripts `test:bats` ni `lint:shell`. En el carril hermano
   (`hefesto-taller-v2.1-supabase-odoo/.github/workflows/ci.yml:11-26`) el `npm test` solo veía `.mjs`,
   los `.bats` no los ejecutaba ningún job y ningún script pasaba por shellcheck. Aquí tampoco hay
   ningún `.bats`.
3. **Scripts sin lint automático**: `setup.sh:1`, `scripts/check-secrets.sh:1`, `scripts/smoke.sh:1`,
   `scripts/mount.sh:1`, `scripts/prepare-mount.sh:1`, `scripts/rclone.sh:1`, `scripts/replicate.sh:1`,
   `scripts/replica-worker.sh:1`, `portal/entrypoint.sh:1`. Con `shellcheck -S warning -x` pasan; con
   `-S style` fallan tres avisos SC2016 en `setup.sh:42-44`.
4. **Suite real en verde**: `tests/test_api.py:1` (10 pruebas) y `tests/test_replica.py:1` (5) →
   `python3 -m unittest discover -s tests -p 'test_*.py'` → 15 OK. `tests/check_config.py:1` es un
   script estático que necesita PyYAML y `runtime/` generado: no puede correr en CI.
5. **No hay despliegue**: no existe workflow; `docker-compose.yml:1` define 6 servicios y solo
   `auth-proxy` publica puertos (`docker-compose.yml:127-129`).
6. **Marca Hefesto a medias**: `ui/index.html:3` ya dice «Hefesto Vault»/«HEFESTO STUDIO», pero la
   paleta es propia y no la del ecosistema: `ui/style.css:1` define `--orange:#e97341`,
   `--sidebar:#162330`, `--muted:#788395`. El kit `hefesto-laravel-ui` define `--hf-brand-primary:#44566c`,
   `--hf-brand-accent:#feaf84`, `--hf-brand-ember:#dd7f4b`, `--hf-brand-gold:#eab02c`
   (`hefesto-laravel-ui/resources/css/hefesto-ui.css:34-38`) y `--hf-field-border:#7b849c` para que el
   borde de campo llegue a 3:1 (`hefesto-ui.css:75-79`). Hoy no hay modo oscuro, ni
   `prefers-reduced-motion`, ni indicador de foco: WCAG 2.2 AA no está medido.
7. **No hay módulo de privacidad.** El ecosistema tiene `Hefesto\Shared\Privacidad\BaseLicitud`
   (`hefesto-laravel-shared/src/Privacidad/BaseLicitud.php:11-39`: enum de las bases del **art. 12**
   de la Ley 21.719, con `exigeNormaHabilitante()`) y el contrato `BuscaTitulares`
   (`hefesto-laravel-shared/src/Privacidad/Contratos/BuscaTitulares.php:30-66`, con
   `public function comoSeBusca(): string;` en la línea 65). Este repo no tiene ninguna de las dos
   cosas ni busca personas: hay un único usuario administrador.
8. **2FA ya resuelto en el perímetro**: `scripts/render.py:35` fija TOTP de Authelia
   (`totp.disable: false`) y `config/authelia/configuration.yml.example:6-12`; el secreto vive cifrado
   en la base de Authelia (`.env.authelia` está ignorado en `.gitignore:1`). `hefesto/laravel-mfa` es un
   paquete PHP/Filament cuyo README dice que no une sistemas: aquí no hay a qué delegar porque el
   segundo factor ya lo resuelve Authelia. No se reimplementa TOTP ni se inventa un segundo factor.
9. **Scopes de OneDrive más anchos de lo necesario**: rclone por defecto pide `Files.Read
   Files.ReadWrite Files.Read.All Files.ReadWrite.All Sites.Read.All offline_access` (documentación de
   rclone, `--onedrive-access-scopes`). Esta app conoce un `drive_id` concreto por remoto
   (`config/rclone/rclone.conf.example:4-12`) y nunca busca en SharePoint: `Sites.Read.All` no aporta.
10. **Los cinco paquetes no son adoptables**: `hefesto/laravel-acceso`, `hefesto/laravel-mfa`,
    `hefesto/laravel-shared`, `hefesto/laravel-panel-base` y `hefesto/laravel-ui` se instalan como
    repositorios VCS de la organización (`mvp-transformacion/base-hefesto.md:24-38`), no existen en
    Packagist y son PHP/Laravel/Filament; esta app es Python (stdlib) + HTML/CSS/JS. El punto (a) se
    cumple adoptando lo trasladable (vocabulario de privacidad y tokens de marca) y documentando la no
    adopción con evidencia, no con un `composer.json` que no puede resolver.
11. **No hay puerta de destino TLS**: `setup.sh:56-60` valida el compose con Docker pero no juzga el
    destino. El guard canónico del ecosistema está en
    `hefesto-secretos-infisical/ops/tls_destino.sh` (con su preflight `ops/preflight.sh`), pensado para
    destinos PostgreSQL: destino local (loopback o servicio de la lista blanca) o remoto solo con
    `verify-full` y CA dedicada verificada criptográficamente.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**, y por qué: son seis piezas independientes
  (privacidad, CI, despliegue, puerta TLS, marca, documentación) sobre un sistema que ya funciona;
  no hay un problema de estructura repetido ni un acoplamiento probado que un patrón resuelva.
  Introducir un patrón aquí sería *patternitis*.

## Tarea 1 — Módulo de privacidad: `comoSeBusca()` público, sin interfaz, sin RUT

**Archivos nuevos**: `api/privacidad/__init__.py`, `api/privacidad/base_licitud.py`,
`api/privacidad/buscador.py`, `api/privacidad/registro.py`, `tests/test_privacidad.py`.
**Archivos tocados**: `api/server.py:88-171` (nueva ruta `GET /v1/privacidad`),
`api/Dockerfile:3` (copiar el paquete), `docker-compose.yml:76-98` (pasar `ADMIN_USER` al API).

- `base_licitud.py`: enum `BaseLicitud` con los MISMOS valores y etiquetas que
  `hefesto/laravel-shared/src/Privacidad/BaseLicitud.php` (`funcion_legal`, `consentimiento`,
  `contrato`, `obligacion_legal`, `interes_vital`, `interes_legitimo`), con `exige_norma_habilitante()`
  (true para `funcion_legal` y `obligacion_legal`) y `etiqueta()`.
- `buscador.py`: clase `BuscadorDePersonas` con `comoSeBusca()` **público** (texto no vacío),
  `buscar(termino)` y `encontrar(clave)`. **Sin** interfaz `DescribeComoSeBusca` (no existe tal clase
  en la municipal 1.24 y el módulo no la necesita: el criterio de búsqueda vive en el sistema).
  Guardarraíles del contrato: mínimo 3 caracteres y tope de 20 resultados. **Nunca por RUT**: el
  módulo no tiene campo de RUT ni acepta el RUT como criterio.
- `registro.py`: base legal **por sistema** (`sistema`, `base_licitud`, `etiqueta`, `ley`, `articulo`,
  `norma_habilitante`, `finalidad`, `categorias`, `conservacion`, `destinatarios`, `como_se_busca`).
  Una base que `exige_norma_habilitante()` tiene que citar la norma habilitante o el registro no es
  admisible.
- `api/server.py`: `GET /v1/privacidad` detrás de la autorización ya existente (`server.py:91` llama a
  `authorize()` antes de despachar) → devuelve el registro del sistema y el texto de `comoSeBusca()`.

**Test primero** (`tests/test_privacidad.py`): `test_como_se_busca_es_publico_y_no_vacio`,
`test_no_existe_interfaz_describe_como_se_busca`, `test_la_busqueda_no_acepta_rut`,
`test_minimo_de_caracteres_y_tope_de_resultados`, `test_cada_sistema_declara_su_base_legal`,
`test_una_base_que_exige_norma_habilitante_la_declara`,
`test_el_endpoint_exige_token_y_devuelve_el_registro`.

**Verificación**: `python3 -m unittest tests.test_privacidad -v` → 7 OK.

## Tarea 2 — CI de la organización que corre la suite real

**Archivos nuevos**: `package.json`, `.github/workflows/ci.yml`, `tests/test_ci.py`,
`tests/recursos.bats`.
**Archivo tocado**: `setup.sh:42-44` (`# shellcheck disable=SC2016`, para que el linter pase en `style`).

- `package.json`: `"scripts": {"test": "python3 -m unittest discover -s tests -p 'test_*.py'",
  "test:bats": "bats tests", "lint:shell": "shellcheck -S style -x setup.sh scripts/*.sh portal/entrypoint.sh",
  "secretos": "bash scripts/check-secrets.sh"}`.
- `.github/workflows/ci.yml`: `permissions: contents: read` a nivel de workflow; acciones fijadas por
  sha de 40 caracteres verificados contra GitHub (`actions/checkout` v7.0.1
  `3d3c42e5aac5ba805825da76410c181273ba90b1`, `actions/setup-node` v7.2.0
  `8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce`, `actions/setup-python` v6
  `ece7cb06caefa5fff74198d8649806c4678c61a1`); Node 22 y Python 3.12; **bats 1.13.0** desde el commit
  `3bca150ec86275d6d9d5a4fd7d48ab8b6c6f3d87` (etiqueta `v1.13.0`); **shellcheck 0.11.0** con checksum
  `8c3be12b05d5c177a04c29e3c78ce89ac86f1595681cab149b65b97c4e227198`; **gitleaks 8.30.1** con checksum
  `551f6fc83ea457d62a0d98237cbad105af8d557003051f41f3e7ca7b3f2470eb`; ejecuta `npm run test`,
  `npm run test:bats`, `npm run lint:shell` y `npm run secretos`.
- `tests/test_ci.py` (candado contra el verde falso): ninguna acción sin sha de 40; `contents: read`;
  **todo** script declarado en `package.json` invocado por la CI; las versiones fijadas presentes;
  ningún job vacío; ningún `buguenocesar92` en los workflows.
- `tests/recursos.bats`: pruebas bats REALES sobre este repo (no un `.mjs` disfrazado): el contrato de
  `scripts/check-secrets.sh` con un repo limpio y con un archivo privado rastreado; el uso incorrecto de
  `scripts/replicate.sh` → código 2; `scripts/mount.sh` con las banderas de caché y unión esperadas.

**Verificación**: `python3 -m unittest tests.test_ci -v` → verde; `bats tests` → verde;
`shellcheck -S style -x setup.sh scripts/*.sh portal/entrypoint.sh` → sin salida.

## Tarea 3 — Despliegue con la condición de repo corregida a `Hefesto-spa/*`

**Archivos nuevos**: `.github/workflows/desplegar.yml`, `tests/test_despliegue.py`.
**Archivo tocado**: `README.md:18` (estado real del despliegue).

- `.github/workflows/desplegar.yml`: `permissions: contents: read`; job `imagen` con
  `if: github.repository == 'Hefesto-spa/hefesto-vault-onedrive-api-2fa-v3'` (con la condición vieja
  `buguenocesar92/*` el job queda *skipped* en la organización); job `coolify` **apagado y documentado**
  (`vars.COOLIFY_DESPLIEGUE == 'true'`, `runs-on: [self-hosted, coolify]`) con los tres bloqueos
  reales: GitHub App `hefesto-coolify` sin registrar, deploy keys desactivadas por política de la
  organización y Coolify solo en la VPN. La condición del repo se declara **desde una sola fuente**
  (`github.repository`), sin literales duplicados.
- `tests/test_despliegue.py`: la condición nombra `Hefesto-spa/`; no aparece `buguenocesar92`; el
  job `coolify` está condicionado y documentado; `contents: read`.

**Verificación**: `python3 -m unittest tests.test_despliegue -v` → verde.

## Tarea 4 — Puerta de destino TLS que BLOQUEA

**Archivos nuevos**: `ops/tls_destino.sh` (guard **canónico del ecosistema, copiado sin cambios** de
`hefesto-secretos-infisical/ops/tls_destino.sh`, con la procedencia y su sha256 en la cabecera),
`ops/preflight.sh` (el que invoca el guard), `tests/tls_destino.bats`.
**Archivos tocados**: `docker-compose.yml:76-98` (declaraciones literales), `setup.sh:56-60`
(`validate` llama al preflight), `.env.example` (nombres de variable, nunca valores).

- El compose declara de forma **literal** (nunca interpolada desde una URL) `PGHOST`, `PGSSLMODE`,
  `PGSSLROOTCERT` y `TLS_DESTINO_SERVICIOS` (= `${DB_DESTINO_SERVICIOS:-…}`), para que la puerta pueda
  juzgar el destino: el destino de datos del API es el montaje FUSE local que publica el servicio
  `rclone-mount`; la lista blanca son los servicios del compose.
- `ops/preflight.sh` invoca el guard canónico (no lo reescribe) y **BLOQUEA**: si el destino no es
  admisible, sale con código distinto de cero y el arranque no se hace. Un aviso con salida 0 no es una
  puerta.
- `tests/tls_destino.bats` (bats real): el compose declara las cuatro variables de forma literal; un
  destino remoto con `disable`/`prefer`/`verify-ca` se rechaza; un servicio de la lista blanca es local;
  **la puerta BLOQUEA** con destino remoto sin verificar; la puerta deja pasar el destino por defecto;
  la puerta exige declaraciones literales.

**Verificación**: `bats tests/tls_destino.bats` → verde, con los casos de bloqueo en rojo antes del
código.

## Tarea 5 — Interfaz con la marca Hefesto y WCAG 2.2 AA (verificación visual en vivo)

**Archivos tocados**: `ui/style.css`, `ui/index.html`, `ui/app.js`.
**Archivo nuevo**: `tests/test_accesibilidad.py`.

- `ui/style.css`: tokens `--hf-*` del kit (`hefesto-laravel-ui/resources/css/hefesto-ui.css`) como
  origen del color (marca: acero `#44566c`, brasa `#dd7f4b`, oro `#eab02c`); modo claro y **oscuro**
  (`prefers-color-scheme: dark` + `data-hf-theme`); `--hf-field-border` para los bordes de control
  (3:1); foco visible con `--hf-focus`; `@media (prefers-reduced-motion: reduce)`; áreas táctiles de
  24×24 mínimo.
- `ui/index.html`: enlace de salto, `lang="es"`, etiquetas y errores descritos en texto, `aria-live`
  en los mensajes de estado, `dialog` con foco gestionado y cierre con `Esc`, y una sección de
  privacidad que consume `GET /v1/privacidad`.
- `ui/app.js`: foco al abrir y cerrar el diálogo, `role="alert"` para el error, y **ningún destino
  configurable por el cliente**: los enlaces salen de `ui/config.json`, que genera el servidor en
  `scripts/render.py:113`.
- `tests/test_accesibilidad.py`: calcula el contraste WCAG 2.x de los pares de token usados (texto
  ≥ 4.5:1, UI ≥ 3:1) en claro y oscuro leyendo `ui/style.css`; exige `prefers-reduced-motion`, foco
  visible y enlace de salto en `ui/index.html`.
- **Verificación visual en vivo**: servir `ui/` con un servidor estático y capturar la consola en
  claro y oscuro (escritorio y móvil) con Playwright, corrigiendo lo que se vea.

**Verificación**: `python3 -m unittest tests.test_accesibilidad -v` → verde + capturas revisadas.

## Tarea 6 — Documentación: paquetes, scopes, 2FA, catálogo y estado real

**Archivos nuevos**: `docs/transformacion-hefesto.md`, `CATALOGO.md`.
**Archivos tocados**: `config/rclone/rclone.conf.example`, `config/rclone/app-only.conf.example`,
`.env.rclone.example`, `CREDENTIALS.md`, `REPLICATION.md`, `README.md`.

- `docs/transformacion-hefesto.md`: los cinco puntos del plan Grupo B uno por uno, con la evidencia de
  la no adopción de los paquetes PHP; el vocabulario de privacidad adoptado; el **scope mínimo de
  OneDrive** (`Files.ReadWrite offline_access` con `disable_site_permission = true` en el flujo
  delegado; permiso de aplicación `Files.ReadWrite.All` —más `Sites.Selected` si es biblioteca de
  SharePoint— en el flujo app-only) y por qué `Sites.Read.All` sobra; el 2FA delegado en Authelia
  (TOTP cifrado, nunca en claro, sin segundo factor inventado); el estado real del despliegue y los
  bloqueos.
- `config/rclone/rclone.conf.example` y `config/rclone/app-only.conf.example`: declarar los scopes
  mínimos y `disable_site_permission = true`, con la nota de que reducirlos exige re-consentir.
- `CATALOGO.md`: entrada del catálogo (código, nombre, propósito, stack, estado real sin URL inventada,
  recipe).

**Verificación**: `bash scripts/check-secrets.sh` → OK; suite completa en verde.

## Fuera de alcance

- Adoptar los paquetes `hefesto/laravel-*`: no es adoptable (404 en Packagist, stack PHP incompatible).
  Se documenta la no adopción; no se simula un `composer.json`.
- Cambiar el proveedor de identidad (Authelia) o implementar TOTP/MFA propio.
- Ampliar los scopes de OneDrive más allá del mínimo, o migrar a otro backend de nube.
- Alta en Coolify, registro de la GitHub App `hefesto-coolify` o habilitación de deploy keys: son
  decisiones de la organización; el job queda apagado y documentado.
- Publicación: nada de push, PR ni merge en esta tarea.
- Cambiar la arquitectura de archivos (rclone union, FUSE, caché de escritura) o el proxy Caddy.
- Pruebas E2E contra un despliegue real: no hay Coolify accesible (solo VPN) ni Docker en este entorno.

## Verificación final

```
python3 -m unittest discover -s tests -p 'test_*.py'   # suite real
bats tests                                              # bats 1.13
shellcheck -S style -x setup.sh scripts/*.sh portal/entrypoint.sh
bash scripts/check-secrets.sh
red-team-fuzzer .                                       # escáner 1
universal-pattern-detector --with-semgrep .             # escáner 2
gitleaks detect --source . --redact --no-banner          # escáner 3
```

PLAN_LISTO
