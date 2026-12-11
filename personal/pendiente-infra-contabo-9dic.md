# infra-contabo — cierre del trabajo a medias (9-dic-2026)

- **Repo:** `~/Dev/personal/infra-contabo` · **Rama:** `chore/calify-composer-token` (sin cambiar) · **HEAD:** `d717c70`
- **Entidad:** Hefesto (personal). Nada municipal tocado.

## Qué estaba a medias

`git status` marcaba **2 ficheros sin commitear**: `.githooks/pre-push` y `.githooks/strix-guard.sha256`, ambos **untracked**.
Eran el resultado de `strix-guard instalar-hook`: el instalador escribe el gate en el directorio real de hooks
(`core.hooksPath = .githooks`) y **nunca los versiona**. Consecuencias:

1. Un clon nuevo del repo se quedaba **sin gate de push**: el `pre-commit` (gitleaks sobre lo staged) sí estaba
   versionado, el `pre-push` no.
2. La copia local usaba el **rango viejo**: para una rama nueva escaneaba solo la punta (`rango="$local_sha"`),
   con lo que un secreto en un commit **intermedio** de la rama pasaba sin escanear.

El repositorio está en la allowlist del propagador canónico (`personal/infra-contabo`), así que el trabajo
pendiente era aplicar el rango vigente y versionar hook + pin.

## Qué completé

1. Aplicado el propagador canónico del carril revisado
   (`~/Dev/scripts/.worktrees/hooks-rango-20261031/strix-guard/verificacion/propagar-hooks-rango.sh --aplicar --repo …`):
   la plantilla del hook pasa a ser la vigente (gate v2: ascendencia completa en rama nueva, nombre del remoto
   **validado** antes de excluirlo, y re-chequeo del pin justo antes de invocar el escáner → menos ventana TOCTOU).
   El hook queda **byte a byte idéntico** a la plantilla del carril y a lo ya versionado en `hefesto-cotizador`.
2. Pin alineado con el escáner **en disco**: `da34f9b86161b4341eb07b15b16a46dff928bbc4fa6158e37ec1630db600d41c`
   (= `sha256sum ~/Dev/scripts/strix-guard/strix-guard`).
3. `Makefile`: `.githooks/pre-push` summed to `SCRIPTS_SH`, para que `make shellcheck` (y el CI que lo usa) lo cubran.
   Sin esto el hook nuevo entraba al repo sin linter.

## Evidencia

- `make shellcheck` → **rc=0** (incluye ahora `.githooks/pre-push`).
- `shellcheck .githooks/pre-push` → limpio.
- Prueba funcional del gate en repo de prueba (mismo hook, pin y escáner reales):
  - rama limpia → `sin secretos en rango … --not --remotes=origin` → **rc=0** (permite);
  - commit con `ghp_…` → `secretos detectados …` → **rc=1** (bloquea);
  - repo **sin** remoto `origin` → escanea con `--do-walk` (ascendencia completa) → **bloquea** (el hueco viejo no se abre);
  - `stdin` sin refs → `no se pudo leer la lista de refs` → **rc=1** (fallo cerrado).
- `bats tests/` (suite del repo): 1585 tests ejecutados (de 1592 esperados), **51 rojos** en la primera pasada.
  Al revisarlo, **el grueso de esos fallos fue culpa de esta misma sesión**: lancé **en paralelo** una segunda
  suite (la copia pristine de `HEAD`) y las pruebas de islas compiten por Docker (contenedores, netns, imágenes):
  se pisaron entre las dos. Reejecutados **en serie** los 15 ficheros de test afectados (con mis cambios
  aplicados): **346 verdes, 4 rojos**, y los 4 son del **entorno** o de otro carril, no de este commit:
  - `sshd con Coolify: sshd -T da root solo desde el contenedor de Coolify` (tests/coolify.bats:66): el OpenSSH
    10.2 de esta máquina no imprime `permitrootlogin without-password`;
  - `pki: EKU serverAuth con el SAN pedido para el servidor y clientAuth con su CN para los clientes`
    (tests/despachador.bats:415): el OpenSSL 3.5.5 nombra la EKU con otro texto;
  - `sudoers: … visudo lo acepta` (tests/tenants-host.bats:132): esta máquina tiene **visudo-rs 0.2.13**, que no
    conoce el ajuste `log_input`.
  Los tres fallan **igual** en la copia pristine de `HEAD` (`git archive HEAD`, sin mis cambios): `not ok 6`,
  `not ok 55` (comprobados uno a uno) y `not ok 1370` (sudoers, mismo `visudo-rs`). Ninguno toca
  hooks ni Makefile; el test que sí cubre el lint (`make lint pasa shellcheck por los scripts nuevos`) queda
  **verde** (`ok 563`), igual que `make lint incluye el escaneo de secretos` (`ok 1264`).
- **Tercer rojo, también preexistente y ajeno:** `los secretos y los peers de Contabo son byte a byte los de antes`
  (`tests/multi-servidor.bats:182`) — falla también en la copia de `HEAD` (`not ok 1010`). No lo causa este commit:
  la rama `chore/calify-composer-token` (y **`origin/main`**) cargan `COMPOSER_GH_TOKEN` en
  `group_vars/contabo/secretos.sops.yaml` con la línea base `BASE_SECRETOS=69c42b0` sin mover, así que el candado
  de secretos queda en rojo. **El arreglo ya está escrito en otro carril** —
  `96d5040 tests: BASE_SECRETOS pasa a dd70254 (PR #95 de César suma COMPOSER_GH_TOKEN de calify); sin esto main
  queda en rojo en el candado de secretos`, en `origin/bugfix/calify-gw-hefesto-spa`, todavía **fuera de `main`**.
  **No se tocó**: mover la línea base de los secretos es decisión del dueño («ningún secreto cambia sin que el
  dueño mueva la línea») y el trabajo ya existe en su carril.
- Propagador en modo informe tras aplicar: `personal/infra-contabo → ok · rango nuevo · pin correcto · marcador V2`.
- Contrato: este repo **no tiene test propio del hook** (el gate vive fuera, en `scripts`), así que **no se relajó
  ninguna aserción**: el cambio del rango se verificó funcionalmente (4 casos) y contra la plantilla del carril.

## Commit

`d717c70` — `chore(githooks): versiona el gate de secretos del push con el rango vigente`
(`.githooks/pre-push`, `.githooks/strix-guard.sha256`, `Makefile`). Commit **local**, sin push/PR/merge.

## Qué quedó fuera

- **Push/PR/merge**: fuera del encargo. Ojo: la rama `chore/calify-composer-token` **ya está mergeada**
  (PR #95 → `origin/main`), así que este commit queda en una rama ya cerrada: necesita una rama nueva o un PR aparte.
- **La lista de la flota**: el mismo hook cuelga en ~20 repos del ecosistema (los `muni/*` incluidos) y solo se
  tocaron los de mi encargo.
- **Hallazgo de seguridad (no es de este repo, pero conviene que lo sepa):** el instalador que vive en `~/Dev/scripts/strix-guard/strix-guard`
  (rama `feature/mavis-gate-wrapper-v2-2026-10-20`, **sin mergear el carril del rango v2**) sigue embebiendo la
  **plantilla vieja** en su heredoc: `strix-guard instalar-hook` **degradaría** el hook v2 de cualquier repo a la
  variante que escanea solo la punta. La plantilla v2 solo existe en el worktree del carril
  (`~/Dev/scripts/.worktrees/hooks-rango-20261031/strix-guard/hooks/pre-push`). Mientras no se mergee ese carril,
  conviene no re-instalar hooks en la flota.
- **Token de Calify**: sin exposición. `group_vars/contabo/secretos.sops.yaml` guarda `COMPOSER_GH_TOKEN` cifrado
  (`ENC[AES256_GCM,…]`, 53 entradas cifradas) y `git grep` de `ghp_…`/`github_pat_…` sobre lo versionado no devuelve nada.
