# hefesto-vault-onedrive-api-2fa-v3 — transformación total a Hefesto (Grupo B)

**Slug**: `vault2fa-mvp` · **Repo**: `Hefesto-spa/hefesto-vault-onedrive-api-2fa-v3`
**Rama**: `feature/minimax-vault2fa-mvp` desde `origin/main` (31a49d6) · **HEAD**: `baebe5d`
**Worktree**: `/home/cesar/ai-worktrees/vault2fa-mvp` (el checkout principal quedó intacto)
**Plan**: `.superpowers/minimax/vault2fa-mvp/plan.md`, **provisional** (Codex sin cuota, MiniMax sin
saldo, copilot/agy/Claude prohibidos por la sesión) y sellado con `ARQ_CRITICA_PLAN=0`.

## Qué se hizo, punto por punto

| Punto | Qué se hizo |
|---|---|
| **a. Paquetes compartidos** | **No son adoptables** y queda documentado con evidencia: `hefesto/laravel-acceso`, `hefesto/laravel-mfa`, `hefesto/laravel-shared`, `hefesto/laravel-panel-base` y `hefesto/laravel-ui` se instalan como repos VCS de la organización (404 en Packagist) y son PHP/Laravel/Filament; esta app es Python stdlib + HTML/CSS/JS. Se traslada lo trasladable: el vocabulario de privacidad (`BaseLicitud` con las seis bases del art. 12 de la Ley 21.719, mismos valores y etiquetas que `hefesto/laravel-shared`) y los tokens de marca `--hf-*` del kit `hefesto-laravel-ui` |
| **b. Privacidad** | `api/privacidad/` con `comoSeBusca()` **público** y **sin** la interfaz `DescribeComoSeBusca` (la municipal 1.24 no tiene esa clase), guardarraíles (mínimo 3 caracteres, tope 20) y **sin búsqueda por RUT** (un término con forma de RUT se rechaza). Base legal **por sistema** (`api/privacidad/registro.py`) con base, finalidad, categorías, conservación, destinatarios y norma habilitante obligatoria cuando la base la exige. `GET /v1/privacidad` detrás de la misma autorización que el resto |
| **c. CI** | `.github/workflows/ci.yml` con la **suite real**: `npm run test` (unittest), `npm run test:bats` (bats 1.13.0 desde su commit `3bca150e…`), `npm run lint:shell` (shellcheck 0.11.0, checksum `8c3be12b…`), `npm run secretos` y gitleaks 8.30.1 (checksum `551f6fc8…`). Node 22, Python 3.12, acciones por sha de 40 (`checkout` v7.0.1 `3d3c42e5…`, `setup-node` v7.2.0 `8fccf151…`, `setup-python` v6 `ece7cb06…`), `permissions: contents: read`. **Candado** `tests/test_ci.py`: falla si una acción deja de ir por sha, si un script de `package.json` deja de ejecutarse, si una versión deja de fijarse o si se abre un job vacío |
| **d. Despliegue** | `.github/workflows/desplegar.yml`: la condición del repo nombra **una sola vez** `Hefesto-spa/hefesto-vault-onedrive-api-2fa-v3` (con la vieja, la de la cuenta personal, el job queda *skipped*: verde falso) y el job de Coolify depende de ella con `needs`. El job `imagen` construye la imagen del API, comprueba que no lleva credenciales y que responde (401 sin token, 503 sin FUSE). **Job `coolify` apagado y documentado**: la GitHub App `hefesto-coolify` no está registrada, la organización tiene desactivadas las deploy keys y Coolify solo escucha en la VPN |
| **e. Interfaz** | `ui/` con los tokens `--hf-*` del kit: marca invariante (acero `#44566c`, brasa `#dd7f4b`, oro `#eab02c`) y versión clara y oscura. **WCAG 2.2 AA medido** (`tests/test_accesibilidad.py` lee los tokens del CSS y calcula el contraste): 4.5:1 texto y 3:1 interfaz en los dos temas. Foco visible, enlace de salto, `prefers-reduced-motion`, etiquetas en los campos, `scope` en la tabla, `role="alert"` en los errores y diálogos `<dialog>` con foco dentro y cierre con `Esc` (sustituyen a `prompt()`/`confirm()`) |

Extras del encargo: **puerta de destino TLS** (`ops/tls_destino.sh` es el guard **canónico** copiado
sin cambios, sha256 del original en la cabecera; `ops/preflight.sh` lo invoca y **bloquea**), y el
**scope mínimo de OneDrive** anotado (`Files.ReadWrite offline_access` +
`disable_site_permission = true` en el flujo delegado; `Files.ReadWrite.All` y `Sites.Selected` solo
si es biblioteca de SharePoint, en app-only). Reducir los scopes exige re-consentir.

## Verificación (con su código de salida)

| Comprobación | Resultado |
|---|---|
| `python3 -m unittest discover -s tests -p 'test_*.py'` | **70 OK**, rc=0 |
| `bats tests` (15 pruebas: 6 de recursos + 9 de la puerta TLS) | todas ok, rc=0 |
| `shellcheck -S style -x setup.sh scripts/*.sh ops/*.sh portal/entrypoint.sh` | sin salida, rc=0 |
| `bash scripts/check-secrets.sh` | `OK: sin rutas privadas rastreadas`, rc=0 |
| `actionlint` (workflows) | sin hallazgos, rc=0 |
| `red-team-fuzzer . --base origin/main` | 0 ALTO, 0 MEDIO, rc=0 |
| `universal-pattern-detector --with-semgrep . --base origin/main` | 0 ALTO, 0 MEDIO, 2 BAJO, rc=0 |
| `gitleaks detect --source . --redact --no-banner --log-opts="--all"` | `no leaks found`, rc=0 |
| Verificación final con `verificar.sh vault2fa-mvp final` (todo lo anterior en cadena) | rc=0 |

Los 2 BAJO del detector son el método `dispatch` de `api/server.py` (102 líneas, 33 ramas): **código
heredado**, ya largo antes de este carril, no introducido aquí. Refactorizarlo (Command /
Chain of Responsibility) queda fuera del alcance de la transformación.

**Revisión visual en vivo** (Playwright contra la interfaz real con datos de muestra; capturas en
`~/Dev/reports/personal/capturas/vault2fa/`): `01` claro escritorio, `02` oscuro escritorio, `03`/`04`
móvil (el `04` tras corregir que el CSS móvil ocultaba también los iconos de la navegación), `05`
foco del enlace de salto, `06` diálogo de nueva carpeta (foco en el campo), `07` diálogo de la API con
movimiento reducido. Consola del navegador: **0 errores, 0 avisos**; `Esc` cierra el diálogo y
devuelve el foco al control que lo abrió.

## Estado de la revisión

`ARQUITECTO_CADENA=minimax bash claude-arquitecto.sh revisar vault2fa-mvp` → **rc=5**:
`BLOQUEADO: zona sensible, MiniMax no puede aprobar: .github/workflows/ci.yml
.github/workflows/desplegar.yml api/Dockerfile docker-compose.yml`. Es la regla de zona sensible (CI,
infraestructura, Docker) y no un defecto del cambio. `confirmar` no procede: no hay aprobación
provisional en cola (MiniMax no llegó a revisar). **El plan y el cambio quedan provisionales**:
Codex, Gemini y Copilot están sin cuota (13 min de enfriamiento) y la sesión prohíbe llamar a Claude,
Copilot y agy. Sin push, PR ni merge.

## Bloqueos (para decisión de César)

1. **Revisión en zona sensible sin segunda casa**: hace falta que un arquitecto frontier (Codex o
   Gemini, con cuota) revise el diff, o que un humano lo apruebe, antes de publicar.
2. **Coolify**: la GitHub App `hefesto-coolify` no está registrada (`app_id`, `installation_id` y
   `client_id` vacíos) y la organización tiene desactivadas las deploy keys («Deploy keys are disabled
   for this repository»). Hasta que se resuelva una de las dos vías, Coolify no puede recibir el
   evento. Encender el job pide además `vars.COOLIFY_DESPLIEGUE=true`, un runner con la etiqueta
   `coolify` que llegue a `10.77.0.1:8000`, `vars.COOLIFY_URL`, `vars.COOLIFY_APP_UUID` y
   `secrets.COOLIFY_TOKEN`. **No se dio de alta ninguna aplicación ni se desplegó nada.**
3. **Sin despliegue verificado**: el job `imagen` construye y arranca el API cuando se publique la
   rama, pero en esta sesión **no se ejecutó** (no hay Docker en el entorno del constructor). El stack
   completo (rclone, Authelia, Caddy) tampoco se puede levantar aquí: necesita las cuentas de
   OneDrive y el dominio, que no viajan en el repositorio.
4. **Identidad y MFA**: `hefesto/laravel-acceso` y `hefesto/laravel-mfa` no aplican a un 2FA que ya
   vive en el perímetro (Authelia, TOTP cifrado, clave fuera del contenedor). No se reimplementó TOTP
   ni se guardó el secreto en claro. Si Hefesto centraliza la identidad, el trabajo pendiente es
   conectar el proxy de Authelia al proveedor central, no reescribir el segundo factor aquí.
