# Plan hermes-desinstalar (infra-contabo): desinstalar Hermes de Contabo por playbook y retirar el rol

## Datos de cliente: no

## Decisión
César (vía Brain, 4-dic) decidió desinstalar Hermes por completo: no basta con apagarlo. Todo se hace por playbook, sin comandos a mano en el servidor. Zona sensible: construye Codex, revisa Gemini (Codex si Gemini no tiene cuota), Brain confirma antes de aplicar.

## Diagnóstico
- El rol `roles/islas-hermes/` (tasks: usuarios, contencion, codigo, herramientas, estado, secretos, servicios, validar; templates: hermes-agente.service, hermes-puente.service, puente.env, sudoers-hermes, claude-settings, managed-settings; files: hermes-estado, hermes-gh y sus lanzadores) instala Hermes en Contabo.
- Referencias fuera del rol (`git grep -il hermes`): `playbooks/site.yml`, `group_vars/contabo/vars.yml`, `Makefile`, `roles/islas/files/islas-vigia`, `scripts/hefesto-doctor.sh`, `scripts/hermes-secretos.sh`, `.gitignore`, `.gitleaksignore`, `tests/hermes-*.bats`, `tests/islas-hermes.bats`, `tests/servidor/verificar-islas-hermes.sh`, y docs `docs/islas-hermes*.md`.
- `group_vars/contabo/secretos.sops.yaml` en main NO tiene `hermes_secretos`: no hay nada que borrar ahí. No se toca ese archivo.
- No se sabe si Hermes llegó a instalarse en Contabo: el retiro debe ser idempotente (estado `absent` no falla si nada existe).
- Respaldo: se usa el mecanismo de respaldo cifrado ya existente del repo (buscar el rol o script de respaldos, p. ej. `roles/hefesto-portal/tasks/respaldar.yml` y lo que use restic). Retención de este respaldo: 30 días.

## Patrones de diseño (Refactoring Guru)
Template Method en forma de playbook: un orden fijo de pasos (preflight → detener → comprobar → respaldar → borrar → verificar) donde cada paso es un archivo de tasks del rol; el orden lo fija main.yml y no se puede alterar por variables. Es el patrón natural en Ansible para un retiro con compuertas. No se usa nada más: el inventario es datos (README + variables), no código.

## Tarea 1: playbook de retiro `playbooks/hermes-retiro.yml` + rol `roles/hermes-retiro/`
Inventario: antes de escribir, listar en `roles/hermes-retiro/README.md` CADA artefacto que crea `roles/islas-hermes` (usuarios y grupos, unidades y timers systemd, archivos y directorios incluidos /etc/hermes, /etc/sudoers.d, binarios en /usr/local/bin, contenedores, imágenes y volúmenes si los hay, entradas de Caddy o del proxy, reglas de firewall, puertos), con el archivo:línea del rol que lo crea.
El rol de retiro, en este orden:
1. Respaldo cifrado de los datos en disco de Hermes (los directorios de datos que declare el rol) con el mecanismo de respaldo existente, etiqueta `hermes-retiro`, retención 30 días. Si no hay datos, lo registra y sigue. Si el respaldo falla, el play se detiene ANTES de borrar nada.
2. Detener y deshabilitar unidades y timers; borrar sus archivos de unidad; `daemon-reload`.
3. Quitar contenedores, imágenes y volúmenes de Hermes (si existen).
4. Quitar /etc/hermes, sudoers de Hermes, binarios y lanzadores, la entrada de Caddy/proxy (y recargarlo) y las reglas de firewall propias de Hermes (por el rol de firewall existente, sin abrir nada nuevo).
5. Borrar los datos en disco (después del respaldo).
6. Quitar usuarios y grupos de Hermes.
7. Verificación final en el servidor (tareas `assert` sin `no_log` y sin imprimir secretos): ningún proceso cuyo usuario o comando contenga `hermes`, ningún puerto en escucha de Hermes, ningún usuario ni grupo `hermes*`, ninguna unidad `hermes*`, `/etc/hermes` inexistente.
Test (rojo primero): `tests/hermes-retiro.bats` que comprueba, por análisis estático del rol: (a) cada usuario, grupo, unidad y ruta del inventario del README aparece con estado ausente en el rol de retiro; (b) la tarea de respaldo va antes de cualquier tarea de borrado y tiene manejo de fallo que detiene el play; (c) existen los asserts finales de (7); (d) ningún task usa `shell`/`command` con `rm -rf` sin ruta absoluta fija; (e) todo task que maneje secretos tiene `no_log: true`.
Verificación: `bats tests/hermes-retiro.bats`, `ansible-playbook --syntax-check playbooks/hermes-retiro.yml`, `ansible-lint roles/hermes-retiro playbooks/hermes-retiro.yml` (si `make lint` existe, usarlo).

## Tarea 2: retirar el rol islas-hermes y sus referencias
- Borrar `roles/islas-hermes/`, `scripts/hermes-secretos.sh`, `tests/hermes-estado.bats`, `tests/hermes-gh.bats`, `tests/hermes-secretos.bats`, `tests/islas-hermes.bats`, `tests/servidor/verificar-islas-hermes.sh`.
- Quitar las referencias de `playbooks/site.yml`, `group_vars/contabo/vars.yml`, `Makefile`, `roles/islas/files/islas-vigia`, `scripts/hefesto-doctor.sh`, `.gitignore`, `.gitleaksignore`.
- Docs: `docs/islas-hermes.md` y `docs/islas-hermes-secretos.md` se borran; specs, planes y auditoría de terceros quedan como historia con una línea al inicio «Hermes fue desinstalado el 4-dic-2026».
Test: `tests/hermes-retirado.bats`: `git grep -il hermes` fuera de `docs/`, `roles/hermes-retiro/`, `playbooks/hermes-retiro.yml` y `tests/hermes-retir*.bats` no devuelve nada; `site.yml` no incluye `islas-hermes`.
Verificación: `bats tests/hermes-retirado.bats`, `ansible-playbook --syntax-check playbooks/site.yml`, la suite bats completa del repo (`make test` o `bats tests/`), shellcheck de los scripts tocados.

## Fuera de alcance
- `group_vars/contabo/secretos.sops.yaml` (no se toca), cualquier secreto, la rama `bugfix/ci-lint-y-bats` y `fix/token-hermes-hefesto-spa`.
- Aplicar el playbook en Contabo: lo hace el coordinador después de la confirmación de Brain.
- Archivar el repo hefesto-hermes y la bóveda: lo hace el coordinador.
- Nada de muni. No usar docker ni gh. No tocar `.env` ni `.githooks`. Commit con `git -c core.fsmonitor=false commit --only -- <rutas>`.

## Crítica y excepción
Crítica: Codex, solo lectura, 4-dic. Archivo `critica-codex.txt` junto a este plan, con su veredicto literal «VEREDICTO: OBJECIONES», 14 objeciones. Excepción autorizada por Brain: agy sin sesión, 4-dic (Copilot no responde, DeepSeek 402). Se sella con ARQ_CRITICA_PLAN=0 después de incorporarlas.
Construcción (opción B, Brain 4-dic): Codex en sandbox escribe el código; un script determinista corre los verificar.sh y commitea por tarea, con `git status --porcelain` y `git diff --stat` antes de cada commit.
Las enmiendas de abajo MANDAN sobre el texto anterior.

## Enmiendas por la crítica de Codex (4-dic)
1. Objetivo y salvaguarda (obj. 14). `playbooks/hermes-retiro.yml` usa `hosts: contabo`, `serial: 1` y `any_errors_fatal: true`. Primer task: assert de que `inventory_hostname` está en el grupo `contabo` del inventario `inventario/produccion.yml` y de que la variable extra `confirmar_retiro_hermes=si` viene en la línea de comandos. Sin ella, el play se detiene sin tocar nada. El grupo `ensayo` u otro host queda rechazado.
2. Inventario exacto (obj. 3, 4, 11, 12). `roles/hermes-retiro/README.md` lista con archivo:línea TODO lo que crea `roles/islas-hermes`, como mínimo:
   - `/opt/hermes`, `/var/log/hermes`, `/var/lib/hermes-agente`, `/run/hermes` (socket `agente.sock`) y `/etc/hermes`;
   - `/root/.ssh/hermes_despliegue(.pub)` y `/root/.ssh/known_hosts_hermes`;
   - sudoers de Hermes, las unidades `hermes-agente` y `hermes-puente`, los usuarios y grupos `hermes-*`;
   - los enlaces y binarios de `herramientas.yml:16-77` (`/usr/local/bin/claude`, `/usr/local/bin/gh` y lanzadores) y `/etc/claude-code/managed-settings.json` (`contencion.yml:57-76`).
   El rol original NO crea contenedores, volúmenes, Caddy, firewall ni puertos TCP: el retiro NO toca Docker, Caddy ni firewall. El README lo dice con su evidencia (archivo:línea).
3. Global y compartido (obj. 4). `/usr/local/bin/claude`, `/usr/local/bin/gh` y `/etc/claude-code/managed-settings.json` se quitan SOLO si un preflight demuestra que nada fuera de Hermes los usa: `git grep` en el repo de otros roles que los instalen o los usen, y en el servidor, ningún proceso ni unidad no-Hermes que los referencie. Si algo más los usa, se dejan y el README lo registra.
4. Orden nuevo (obj. 8 y 10):
   a. preflight;
   b. detener y deshabilitar las unidades (detener no es borrar);
   c. comprobación fail-closed: ningún proceso de usuarios `hermes-*` ni con `hermes` en el comando (`pgrep -u` / `ps`), y ningún archivo abierto bajo las rutas del inventario (`lsof +D` si existe; si no, `fuser -v` sobre cada ruta, nunca `fuser -m`). Si queda algo, el play se detiene;
   d. respaldo;
   e. borrado de archivos, rutas, unidades y sudoers;
   f. borrado de usuarios y grupos;
   g. verificación final.
5. Respaldo (obj. 5, 6, 7). Preflight de fuentes: calcula cuáles de `/var/lib/hermes-agente`, `/var/log/hermes`, `/opt/hermes`, `/etc/hermes` y `/root/.ssh/hermes_despliegue*` existen y no están vacías.
   - Si no hay ninguna, registra «sin datos de Hermes» y sigue sin inicializar nada.
   - Si hay alguna, se respalda con restic usando el repositorio y la clave del rol `respaldos` YA configurados en Contabo (las mismas variables), con el tag `hermes-retiro` y un `forget --tag hermes-retiro --keep-within 30d` propio que solo toca ese tag.
   - Si `respaldos` no está habilitado o le faltan credenciales en el servidor, el play se DETIENE antes de borrar y lo reporta. No se crea un repositorio ni una clave nuevos.
   - El respaldo se verifica con `restic snapshots --tag hermes-retiro` y debe aparecer uno nuevo.
6. Secretos locales (obj. 9). Los archivos de secretos EN EL SERVIDOR (`/etc/hermes/puente.env`, `minimax-api-key`, `gh-*.token`, `/root/.ssh/hermes_despliegue*`) se borran como parte del retiro, después del respaldo. `group_vars/contabo/secretos.sops.yaml` no se toca (no tiene `hermes_secretos`). Las credenciales externas (PAT, MiniMax, Discord) las revoca César fuera de este plan; la clave pública de `hermes_despliegue` se retira de GitHub con el repo hefesto-hermes archivado.
7. Verificación final concreta (obj. 12). No hay procesos (punto 4c), no existe `/run/hermes/agente.sock`, `getent passwd` y `getent group` no devuelven `hermes*`, `systemctl list-unit-files 'hermes*'` está vacío y no existe ninguna ruta del inventario. No hay assert de puertos TCP: el rol no abre ninguno.
8. Pruebas (obj. 13). Además de los bats estáticos, `tests/hermes-retiro.bats` corre el rol dos veces contra un fixture local con `ansible-playbook -i localhost, -c local --check` sobre un árbol en un tmpdir (rutas parametrizadas por variable `hermes_retiro_raiz`, que por defecto es `/`). Comprueba que la segunda corrida no reporta cambios, que un fallo simulado del respaldo (`hermes_retiro_simular_fallo_respaldo=true`) deja `failed` antes de cualquier task de borrado, y que sin `confirmar_retiro_hermes=si` no se ejecuta ningún task destructivo. Si `--check` no alcanza para algún módulo, se documenta en el README y se cubre con assert estático.
9. Referencias y tests (obj. 1 y 2):
   - `README.md` (≈1784) y `RELEASE-NOTES-2026-10-15.md:11` agregan la nota «Hermes desinstalado el 4-dic-2026» sin borrar historia.
   - `tests/estructura.bats:125`, `tests/hefesto-doctor.bats:9,183-194`, `tests/multi-servidor.bats:102-105`, `tests/separacion-entidades.bats:13,42-43` y `tests/islas-aislamiento-docker.bats:102` se ajustan para no esperar `islas-hermes`. Las aserciones sobre la separación de entidades se conservan: si una comprobaba que el token muni no esté en Hefesto, sigue vigente con otro sujeto o se mantiene.
   - El `git grep` de `tests/hermes-retirado.bats` excluye además `README.md`, `RELEASE-NOTES-*.md` y los propios tests de retiro.
   - `make test` completo en verde es parte de la verificación de la Tarea 2.

## Enmienda 2 (4-dic, tras la Tarea 1)
La Tarea 1 quedó commiteada (8943d8b) con sus verificaciones en verde. Para la Tarea 2, la verificación `make test` completa debe quedar en verde; si falla por tests ajenos a Hermes que ya fallaban en `origin/main` (comprobado con el mismo comando sobre la base), se declara en el informe con el nombre del test y no se toca.
Comando de esa comprobación (lo corre el script del arquitecto, bajo carga-segura): `bash /tmp/claude-1000/-home-cesar-Dev/147aa629-4d61-44a7-a2b2-5aac34781699/scratchpad/make-test-vs-base.sh` (verde si los «not ok» de la rama son subconjunto de los de la base d21aff7).

## Re-evidencia (4-dic)
Slug solo de evidencia: el código ya está commiteado en la rama; las verificaciones de hermes-desinstalar se rehacen aquí con los comandos vigentes de las enmiendas, porque el registro anterior conserva comandos reemplazados en rojo. Sin cambios de código.

## Re-evidencia (4-dic)
Slug solo de evidencia: el código ya está commiteado en la rama; las verificaciones de hermes-desinstalar-r2 se rehacen aquí con los comandos vigentes de las enmiendas, porque el registro anterior conserva comandos reemplazados en rojo. Sin cambios de código.

PLAN_LISTO
