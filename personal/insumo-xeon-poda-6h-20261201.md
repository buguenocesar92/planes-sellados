# Insumo: poda de contenedores del Xeon a 6 h con label de dueño (2026-12-01)

Solo lectura. Se inspeccionó host, scripts y `docker ps -a`; no se tocó nada. Nota: el hook bloqueó 3 comandos
compuestos con `cd`; se rehicieron sin `cd`, sin pérdida de información.

## 1. Dónde vive

| Pieza | Ruta |
|---|---|
| Timer | `~/.config/systemd/user/xeon-podar-contenedores.timer`: `OnBootSec=15min`, `OnUnitActiveSec=1h`, `RandomizedDelaySec=5min`. Próxima: 20:15 (visto en `list-timers`) |
| Servicio | `~/.config/systemd/user/xeon-podar-contenedores.service`: `Type=oneshot`, `Nice=15`, `IOSchedulingClass=idle`, `TimeoutStartSec=10min`, `ExecStart=%h/bin/podar-contenedores.sh --ejecutar` |
| Script desplegado | `/home/cesar/bin/podar-contenedores.sh` (174 líneas). `~/bin` NO es repo git |
| Repo fuente | `~/Dev/scripts/ci-xeon`, rama **develop** (commits `cda0f1c` script+bats, `52667af` unidades systemd). Sin remoto en GitHub. El checkout actual está en `feature/ci-prioridad-deploy-20261129`, así que el archivo no está en el working tree: leer con `git show develop:podar-contenedores.sh` |
| Bats | `develop:tests/test-podar-contenedores.bats` (182 líneas, 14 tests) |
| Unidades versionadas | `develop:host/usuario/xeon-podar-contenedores.{service,timer}` y `LEEME.md` |
| Estado | `~/.local/state/xeon-limpieza/detenidos-AAAAMMDD.txt` (para revertir con `docker start`) |

El script desplegado es idéntico a `develop` (`diff` vacío). Servicio hermano: `xeon-prioridad-ci.timer` (2 min) baja
`--cpu-shares 64` a contenedores cuyo nombre case con una regex de test (otra copia de la heurística de nombres:
`~/.config/systemd/user/xeon-prioridad-ci.service`, ExecStart). Cualquier cambio de criterio debe replicarse ahí o
unificarse.

## 2. Lógica de selección exacta (`/home/cesar/bin/podar-contenedores.sh`)

- Solo mira contenedores **en ejecución**: `docker ps -q` (l.128). Los parados nunca entran.
- Un solo `docker inspect -f` (l.140) trae: nombre, imagen, `StartedAt`, label
  `com.docker.compose.project.working_dir` y label `xeon.conservar`.
- Filtro de nombre seguro `^[A-Za-z0-9][A-Za-z0-9_.-]*$` (l.146): lo demás se ignora.
- `clasificar()` (l.86-118), en este orden:
  1. Conservados (l.89-91): label `xeon.conservar=true`; nombre contra `PODA_CONSERVAR_ERE` (l.24:
     `^(hefesto-|net_discovery_|uptime-kuma$|smokeping$|paginaweb-graneros-mariadb$|dahua-reports$|sigdom-)`);
     imagen contra `PODA_IMAGEN_CONSERVAR_ERE=mcp-server` (l.25).
  2. Corte de edad (l.93-95): `PODA_HORAS` (defecto **24**, l.19); si `edad < PODA_HORAS*3600`, o la fecha es
     ilegible, se conserva. Es global: no distingue por tipo.
  3. Con `working_dir` de compose (l.97-107): dir inexistente -> `worktree-borrado`; dir que casa con
     `PODA_WT_ERE` (l.29: `(/\.worktrees/|/\.wt/|^/tmp/ai-worktrees/)`) y sin `sesion_viva` -> `worktree-sin-sesion`;
     cualquier otro dir existente -> se conserva (l.106).
  4. Sin dir (l.109-115): nombre contra `PODA_TEST_ERE` (l.27:
     `^(pest-|e2e-|emulador|wfp-|vp-|fg-|symsec-|fairs-|ci-mariadb|ci-redis|seg-redis-|redis-|mariadb-|prueba-|aclprobe$|repro-)`)
     -> `test-huerfano`; nombre `^[a-z]+_[a-z]+$` (l.28) -> `nombre-autogenerado`.
- `sesion_viva DIR` (l.64-81): recorre `/proc/*`; viva si el `cwd` es DIR o cuelga de él, o si alguna línea de
  `cmdline` menciona DIR seguido de fin, `/` o espacio (`linea_menciona_dir`, l.49).
- Acción (l.154): `docker stop -t 20 <nombre>` y `anotar` al archivo del día. **Nunca** `rm`, `kill` ni `prune`
  (el bats lo asegura, l.78). Modo defecto `--seco`.
- Lista protegida: **el pruner no la lee**. Las 36 bases detenidas están en
  `/home/cesar/Dev/infra/stopped_test_containers.list` (38 líneas: 2 de comentario + 36 nombres) y la consume
  `xeon-limpieza.sh` (l.46-59: `CONSERVAR_LISTA`, y si falta no borra parados). Hoy están a salvo del pruner porque
  están paradas y ninguno de sus nombres casa con `PODA_TEST_ERE` ni con la regex autogenerada (comprobado: 0 coincidencias;
  solo `hefesto-aislwt-pruebas-*` casa con `hefesto-`, que ya se conserva). Si alguien hace `docker start` de una, y su
  nombre casara con una regex, la pararía a las 24 h.
- Huecos detectados:
  - `PODA_WT_ERE` solo cubre `/tmp/ai-worktrees/`; la ruta real hoy es `~/ai-worktrees/` (memoria `worktrees-fuera-de-tmp`).
    Un compose cuyo `working_dir` sea `/home/cesar/ai-worktrees/x` cae en "otro dir existente" y **no se poda nunca**.
  - `docker stop` sobre contenedores `AutoRemove=true` los **borra** (ej. `u5-pg-test`, visto autorm=true) y los tmpfs
    pierden datos; el script no mira `HostConfig.AutoRemove` ni tmpfs (lo avisa la memoria `xeon-ram-zram-...`).
  - Contenedores sin label ni nombre de test (p. ej. `seg-r3-app`, `seg-f5b-app`, `u3-pu-mariadb-test`) nunca se podan:
    `seg-r3-app` monta `/home/cesar/ai-worktrees/seg-tel-r3:/app`, o sea el dueño es deducible de los binds.

## 3. Labels hoy (`docker ps -a`, 193 contenedores: 71 running, 121 exited, 2 created)

- 115 llevan `com.docker.compose.project` (y `.working_dir` los de compose); **79 no llevan ninguno** (`docker run --name` suelto).
  Ejemplos sin label: `u5-pg-test` (`{}`), `seg-r3-redis`, `reqmejoras-mdb`, `hefesto-calidad-db*`, `seg-mfa-db-*`, `discap-e2ecal-*`.
- Label propio: `xeon.conservar` está **definido en el script pero lo usa 0 contenedores** (0 con el label; solo aparece
  en `podar-contenedores.sh` y en el reporte `reports/muni/seguridad-planes-20261117/diseno-despliegue-sin-corte-y-ensayo.md`).
  No existe `xeon.dueno`, ni equivalente (`grep` en `~/Dev` sin resultados).
- Los demás labels son `org.opencontainers.*` de la imagen: no sirven de dueño.
- Productores de contenedores de test:
  - `docker-compose.worktree.yml` (≥ 38 worktrees en `~/Dev/muni/.worktrees`; ej. `web-consulta-20261112`: `name: web-graneros-wt`,
    `container_name: web-graneros-wt-frankenphp`, sin `labels:`; Compose pone solo `com.docker.compose.*`). OJO: nombre fijo
    compartido entre worktrees, no identifica al dueño.
  - `~/Dev/personal/hefesto-scaffold/tools/dev/test-aislado.sh`: `docker run --rm` (l.121, 130, 156); sin `--label`.
  - `carga-segura` (`~/bin/carga-segura`): solo usa `systemd-run` (l.26), no crea contenedores propios.
  - Playwright/Chrome DevTools: corren en el host, no crean contenedores; los MCP de GitHub (`*_*` autogenerados, imagen `mcp-server`) ya se conservan.
  - `docker run` manuales de las sesiones (los 79 sin label).
- No hay shim de `docker` (`type -a docker` -> `/usr/bin/docker`).

## 4. Propuesta de diseño

### 4.1 Label
- `xeon.dueno=<ruta absoluta del worktree o checkout>` (quién lo lanzó; es lo que se evalúa).
- `xeon.entidad=muni|hefesto|kit` (derivada del prefijo de ruta: `~/Dev/muni`, `~/Dev/personal`, `~/Dev/muni-kit`;
  vacío = desconocida = no se toca). Mantiene separadas las entidades.
- Mantener `xeon.conservar=true` con prioridad máxima.

### 4.2 Dónde inyectarlo
1. `docker-compose.worktree.yml` (y plantilla del scaffold): bloque `x-xeon-labels: &xl` con
   `xeon.dueno: ${XEON_DUENO:-${PWD}}` y `xeon.entidad: ${XEON_ENTIDAD:-}`; cada servicio `labels: *xl`.
2. `test-aislado.sh` y cualquier `docker run` de los scripts del repo: `--label "xeon.dueno=$raiz"`.
3. Sesiones/arquitecto/constructores: exportar `XEON_DUENO=$PWD` y usar un helper `xdocker run` (función en `~/.config-claude`)
   que añada los labels. No recomiendo un shim global de `/usr/bin/docker` (afecta a todo el host; contra la regla de no
   endurecer de más). Los `docker run` manuales sin helper siguen bajo la heurística antigua.
4. Mientras tanto, **respaldo sin etiqueta**: derivar el dueño de los binds (`.Mounts[].Source` bajo `*/ai-worktrees/*` o
   `*/.worktrees/*`), p. ej. `seg-r3-app`. Esto cubre contenedores ya vivos sin tocar sus definiciones.

### 4.3 Dueño muerto
Dueño = label `xeon.dueno`, si no, `working_dir` de compose, si no, bind de worktree. Entonces:
- ruta inexistente -> `dueno-borrado`;
- ruta bajo `~/ai-worktrees`, `/tmp/ai-worktrees`, `*/.worktrees/*`, `*/.wt/*` y sin `sesion_viva` -> `dueno-sin-sesion`
  (agregar `~/ai-worktrees` a `PODA_WT_ERE`);
- ruta de checkout principal (no worktree) existente: solo `dueno-borrado`; nunca por falta de sesión.
- Señal adicional barata: marcador `$(git rev-parse --git-common-dir)/claude-session.lock` de `sesion` (puede estar
  caducado; úsese solo como confirmación de vivo, nunca para matar).

### 4.4 Cortes
- Nueva variable `PODA_HORAS_DUENO` (defecto **6**) para contenedores con dueño identificado (label o bind) y muerto.
- `PODA_HORAS` (24) se queda para los sin dueño por heurística de nombre/autogenerado: no se acorta lo que no se sabe de quién es.
- Orden: conservar > reciente según el corte aplicable > dueño muerto > heurística antigua.
- Condición dura nueva: no detener si `HostConfig.AutoRemove=true` o si hay mounts tmpfs/volúmenes anónimos con datos sin
  anotar; en ese caso solo informar `SECO`/alerta (el `docker stop` los destruye).
- Poner el motivo nuevo en la salida (`dueno-borrado`, `dueno-sin-sesion`) para el archivo diario.
- Aplicar el mismo criterio a `xeon-prioridad-ci.service` o retirar su regex duplicada.

### 4.5 Tests (bats, mismo archivo `tests/test-podar-contenedores.bats` del repo ci-xeon)
Ya existentes y que deben seguir en verde (reproducen hoy): seco por defecto; los 4 tipos con motivo; nunca toca
reciente/marcado/servicios/MCP; sesión viva por cwd y cmdline; nombre parecido; anota en el archivo del día; falla parcial
-> salida 1; `PODA_HORAS`; valor inválido -> 2; `docker ps` falla -> 1; sin contenedores; nombre raro; idempotencia.
El stub de docker usa campos `id|/nombre|imagen|inicio|working_dir|conservar`; extender con `|dueno|entidad|autoremove|binds`
(y cambiar la plantilla `-f` del script en consecuencia).
Nuevos:
1. `dueno` apunta a ruta inexistente y edad 7 h (`NUEVO`=6 h no basta: usar 7 h) -> `DETENIDO ... dueno-borrado`.
2. Mismo caso a 5 h -> se conserva (corte 6 h).
3. `dueno` en `~/ai-worktrees/x` existente, sin proceso, 7 h -> `dueno-sin-sesion`; con `cwd`/`cmdline` vivo -> se conserva.
4. `dueno` = checkout principal existente sin sesión, 48 h -> se conserva.
5. Sin label, nombre `pest-*` de 7 h -> se conserva; de 25 h -> `test-huerfano` (la heurística antigua no se acorta).
6. `xeon.conservar=true` + dueño muerto -> se conserva.
7. Dueño muerto + `AutoRemove=true` -> no se detiene (`SECO`/aviso).
8. Entidad vacía o distinta de la del dueño -> se conserva (aislamiento muni/Hefesto).
9. Dueño derivado de bind a `ai-worktrees` (sin label) -> equivalente al label.
10. `PODA_HORAS_DUENO` inválido -> salida 2 sin llamar a docker.
11. Regresión del hueco: compose con `working_dir` en `~/ai-worktrees/...` borrado y 30 h -> `worktree-borrado`.
12. Un nombre en la lista protegida (`webauthn-pw-redis`), reiniciado, sin label -> no se poda (proponer que el pruner lea
    `infra/stopped_test_containers.list` y la trate como `conservar`; test de lista ausente = comportamiento actual).
Verificación: `bats tests/test-podar-contenedores.bats` + `shellcheck podar-contenedores.sh` en worktree del repo ci-xeon
(rama desde develop; desplegar con `install -m 755 podar-contenedores.sh ~/bin/` y corrida `--seco` antes de `--ejecutar`).

## 5. Riesgos
- **Lista protegida**: el pruner no la conoce; hoy se salva por casualidad de nombres. Hacer que la lea (y falle cerrado si
  existe y no se puede leer, igual que `xeon-limpieza`).
- **Producción / servicios**: `PODA_CONSERVAR_ERE`, imagen `mcp-server` y `xeon.conservar` deben evaluarse antes que cualquier
  regla nueva. Un label `xeon.dueno` erróneo en un servicio (p. ej. compose de producción que herede `${PWD}`) lo expondría:
  poner el label solo en los compose/`run` de worktree y de test, nunca en los de `infra-contabo` ni los de islas.
- **Entidades**: muni y Hefesto comparten el Xeon; la heurística de nombre no las separa. Exigir `xeon.entidad` coherente con
  la ruta del dueño y no tocar contenedores de otra entidad ni de `muni-kit`.
- **Pérdida de datos**: `AutoRemove=true` y tmpfs se destruyen con `docker stop`; 6 h es agresivo para una sesión larga de CI/E2E
  que reutiliza su base; preservar anotación en `detenidos-*.txt` y el escape `xeon.conservar`.
- **Falsos "dueño muerto"**: `sesion_viva` mira `/proc` solo del usuario actual y depende de que el cwd o cmdline mencione la
  ruta; sesiones tmux/IDE con otro cwd o subagentes headless pueden parecer muertas. Mitigar con el marcador `claude-session.lock`
  y una ventana de gracia (6 h ya lo es).
- **Mantenimiento**: tres lugares con la misma regex (`podar-contenedores.sh`, `xeon-prioridad-ci.service`, nombre en bats).
  Fuente `develop` sin remoto: cualquier despliegue a `~/bin` es manual y puede desincronizarse del repo.
- Hoy ni `~/bin` ni el repo cubren el cambio de `/tmp/ai-worktrees` a `~/ai-worktrees`; es un bug independiente y barato de corregir primero.
