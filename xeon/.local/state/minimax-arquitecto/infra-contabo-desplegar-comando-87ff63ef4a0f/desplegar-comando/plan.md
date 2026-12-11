# Plan desplegar-comando (A, base) — esquemas, contrato de graduación y migración a islas/*.yml; NO entrega `hefesto desplegar`

Worktree `/home/cesar/ai-worktrees/infra-contabo-desplegar-comando` · rama `feature/desplegar-comando` · base `a318168`.
Spec: `/home/cesar/ai-worktrees/infra-contabo-desplegar/docs/superpowers/specs/2026-11-28-hefesto-desplegar-design.md`
§4.1–4.4 y §5.1. `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

**Alcance de este plan: es la base, no el comando.** Entrega esquemas, el contrato de `graduacion.json`, la
migración a `islas/*.yml`, el registro de asignaciones y el despachador `bin/hefesto` con `islas-lista` y `esquema`.
**No entrega `hefesto desplegar`**: al terminar este plan no se puede dejar un cliente en producción con un comando
(spec §1-§3). Eso lo completan el plan b (`asignar`, `--solo-preparar`, `--proyecto`) y el carril posterior
(`--aplicar`, `--cortar`, `--retirar`, `estado`). Su aceptación es la de esta base, no la de la spec entera.

El carril 1 va en tres planes que se construyen **en serie sobre la misma rama**:
1. **Este (`desplegar-comando`)**: validador y esquemas (isla-v1, graduacion-v1, ficha-isla-v1), el validador de
   graduación con sus códigos, la migración a `islas/*.yml`, `islas/_asignaciones.yml`, `bin/hefesto` e
   `islas-lista`. Tareas 1 a 3 y la tarea final 4.
2. **`desplegar-comando-b`** (`.superpowers/minimax/desplegar-comando-b/plan.md`): `hefesto asignar` con `flock`,
   `--solo-preparar` (par age por isla) y `--proyecto <ruta>` atómico. Se construye **después** de que este quede
   aprobado, sobre esta misma rama, porque consume `bin/hefesto`, los esquemas, `_asignaciones.yml`, `_presets.yml`,
   `vars_contabo` y los fixtures que este crea.
3. **`desplegar-comando-2`** (más adelante): `--aplicar`, `--cortar`, `--retirar`, `hefesto estado`, túnel + DNS por
   la API de Cloudflare y `--proyecto <repo>` (ver «Fuera de alcance»).

Revisión del 29-nov (arquitecto Opus, cierre del plan que dejó Fable): responde las 8 objeciones de
`critica-copilot.md` y el contrato final de `graduacion.json` acordado con graduar (ver «Respuesta a la crítica» al
final del Diagnóstico).

## Diagnóstico

Verificado en el worktree el 28-nov (HEAD `a318168`).

- **Islas hoy.** `islas_lista` vive en `group_vars/contabo/vars.yml:52-225` (portal :58, control :102, calify :150) y
  termina con notas de Lead Finder y Hermes (:226-234). La consumen los roles `islas` (`roles/islas/tasks/validar.yml:4`,
  `:262`, `:466`; plantillas `islas.conf.j2:2`, `app.env.j2:9`), `firewall` (`templates/islas-salida.rules.j2:11-12`),
  `vpn_acceso` (`tasks/main.yml:75-88`), `respaldos` (`vars/main.yml:22`) y `n8n` (`tasks/main.yml:10-15`). Todos leen
  la **variable** `islas_lista`: si se sigue llamando igual y tiene el mismo contenido, ningún rol cambia.
- **Dónde carga Ansible las vars (verificado el 29-nov con `ls`/`Read`, objeción 1 de Copilot).** `ansible.cfg`
  **existe** en la raíz del repo (`ansible.cfg:2` `inventory = inventario/produccion.yml`, `:3` `roles_path = roles`,
  `:6` `vars_plugins_enabled = host_group_vars,community.sops.sops`). `Makefile:2` exporta
  `ANSIBLE_CONFIG := $(CURDIR)/ansible.cfg`, que es ese archivo: la ruta existe. `playbooks/group_vars` existe y es el
  symlink `-> ../group_vars` (`ls -la playbooks/group_vars`). `tests/ayudante.bash:3` exporta el mismo
  `ANSIBLE_CONFIG`. Un archivo nuevo `group_vars/contabo/islas.yml` se carga solo, igual que `vars.yml`;
  `playbook_dir` es `playbooks/`, así que `{{ playbook_dir }}/../islas` es `islas/` del repo. Copilot tenía razón en
  lo que **no** existe hoy: `bin/`, `schemas/` e `islas/`. Los crean las tareas: `schemas/` y
  `scripts/hefesto-esquema.py` la tarea 1; `scripts/hefesto-graduacion.py` y `tests/fixtures/graduacion/` la 2;
  `islas/`, `bin/hefesto`, `group_vars/contabo/islas.yml` y `tests/fixtures/migracion/` la 3. Las herramientas de uso
  único sí existen: `.superpowers/minimax/desplegar-comando/herramientas/{partir-islas.py,quitar-lista.py,
  migrar-tests.sh,generar-fixture-migracion.py}` (no se commitean). El test `estructura: …` de la tarea 3 fija todo
  esto para que no vuelva a discutirse.
- **Rangos y reservas.** `roles/islas/defaults/main.yml:50-54`: uid 2100-2199, puertos 18000-18999, subred
  `10.210.<n>.0/24`. Hermes usa uid 2104, 2105 y 2106 (`roles/islas-hermes/defaults/main.yml:5,7,15`) sin estar en
  `islas_lista`; 18080 es el diagnóstico de Traefik en el loopback (`roles/islas/defaults/main.yml:86`). Leadfinder
  tiene apartados uid 2103, puerto 18006 y subred .3 (`docs/islas-hefesto-ejemplo.yml:112-116`, secretos ya en sops
  según `vars.yml:228-230`). Próximos libres reales: uid 2111, puerto 18012, subred 10.210.11.0/24.
- **Entrada túnel.** Una isla `entrada: tunel` exige `secretos_archivos.cloudflared` con uid/gid 65532 y
  `archivos.tunnel_token` (`roles/islas/tasks/validar.yml:466-486`, `defaults/main.yml:214-217`). La isla generada lo
  trae desde ya; el valor del token llega en el plan 2 (hasta entonces `make check` falla a propósito, como calify sin
  sus AWS_*).
- **Secretos.** `scripts/isla-secretos.sh` ya genera aleatorios sin imprimirlos (`:155`) y carga uno de fuera por stdin
  con `--pegar` (`:134-139`, regex `^[A-Za-z0-9+/=_.-]{16,4096}$`: una `AGE-SECRET-KEY-1…` de 74 caracteres pasa). Usa
  `INFRA_REPO` como raíz (`:22`). El comando lo reutiliza; no se toca.
- **Barrido completo de los tests (objeción 7).** `grep -l 'islas_lista\|group_vars/contabo/vars.yml' tests/*.bats`
  da **27 archivos** hoy, los mismos que `git grep -l -e islas_lista -e group_vars/contabo/vars.yml a318168 --
  'tests/*.bats'` (comprobado el 29-nov: `diff` vacío). Leídos uno por uno, caen en tres clases:
  - **Leen las islas de Contabo** (se rompen al mover la lista; se migran): `isla-calify.bats:244-308`,
    `islas-entrada.bats:117-125`, `islas-runner-opcional.bats:9,109-117`, `borde.bats:10-48`,
    `isla-portal-tunel.bats:5,11,24`, `firewall-cloudflare.bats:56,74,144` (`-e @vars.yml` a Ansible),
    `islas.bats:642,795,808,827,855,1273,1298,1328` y **`multi-servidor.bats:105-123`** (mira `islas_lista` con
    `ansible-inventory`, que no resuelve plantillas: con la migración ahí aparece texto y `islas_dir`). Son 8, no 7:
    el plan anterior se saltaba `multi-servidor.bats`; `herramientas/migrar-tests.sh` ya lo cubre.
  - **Leen otras claves de `group_vars/contabo/vars.yml`, nunca `islas_lista`** (siguen igual):
    `documentacion-desfasada.bats:7` (`borde_*`), `estructura.bats:40-90,161` (`fw_ssh_publico`, `alertas_dominios`),
    `alertas-envio.bats:466`, `sondeo-kuma.bats:15`, `vpn-acceso-operacion.bats:319` (copia para `make -n`) y
    `wg-scripts.bats:70-203` (`wg_servidor_clave_publica`). `multi-servidor.bats:216` también lee otras claves.
  - **Arman su propia `islas_lista` con `-e` o un literal, sin leer vars.yml** (siguen igual):
    `islas-admin-vpn`, `islas-aislamiento-docker`, `islas-cloudflared`, `islas-contrato-gw`, `islas-ghcr-validar`,
    `islas-gw`, `islas-ip-cliente`, `islas-secretos-archivo`, `islas-tunel-previo`, `respaldos-rol`, `vpn-acceso`,
    `vpn-acceso-caddy` y `rotacion-doc` (lee `docs/islas-calify-ejemplo.yml`, `rotacion-doc.bats:27`).
  **La lista de 27 no se copia a mano: se regenera desde el checkout con un comando reproducible**,
  `git grep -l -e islas_lista -e group_vars/contabo/vars.yml a318168 -- 'tests/*.bats' | sed 's|^a318168:tests/||' |
  LC_ALL=C sort` (paso 0 de la tarea 3 y test «barrido: …»), así que no depende del contexto de quien revise.
  Ni `scripts/`, ni el `Makefile`, ni `.github/` leen `islas_lista` (`grep -rn islas_lista scripts Makefile .github`
  vacío). Patrón de reemplazo: una función `vars_contabo` en `tests/ayudante.bash` que entrega una copia de vars.yml
  **con** `islas_lista` armada desde `islas/` (superconjunto: lo que no son islas queda igual). `isla-calify.bats`
  sigue exigiendo lo mismo (alineación con `docs/islas-calify-ejemplo.yml`): solo cambia de dónde lee. La lista
  «antes» queda versionada (`tests/fixtures/migracion/barrido-antes.txt`, reproducible con el `git grep` de arriba) y
  un test de la tarea 3 falla si aparece un archivo nuevo sin clasificar o si alguno de los 27 vuelve a leer
  `islas_lista` de vars.yml; la prueba dinámica es correr los 27 en verde después de migrar.
- **Patrón de tests a copiar.** Repo temporal con sops y age de prueba: `tests/ayudante.bash:23-46` (`preparar_repo`,
  exporta `INFRA_REPO` y antepone `tests/stubs` al PATH); prueba de `--pegar` sin eco: `tests/islas-cloudflared.bats:173-196`;
  comando externo simulado por variable de entorno (`DOCKER_BIN`, `STUB_LOG`): `tests/isla-desplegar.bats:10-23`;
  validación del rol en local: `tests/isla-calify.bats:42-46`.
- **CI.** `.github/workflows/ci.yml:111` instala solo `ansible-core` y `pyyaml` en el venv del job bats: sin
  `jsonschema` el validador nuevo no corre en CI. El job lint (`:153`) trae `jsonschema` como dependencia de
  ansible-lint. Localmente `/usr/bin/python3` tiene `jsonschema 4.19.2` (Draft202012Validator existe desde 4.0).
- **Lado scaffold (hefesto-scaffold, solo lectura).** `.scaffold-meta.json` = `{esquema: 1, slug, entidad, preset,
  frontend, puertos{app,db}, …}` (`generador/Generacion/Meta.php:37-50`, rama develop). El slug de isla sale de
  `Slug::deIsla` (`generador/Manifiesto/Slug.php:27-36`: quita todo lo que no sea `[a-z0-9]`, los dígitos iniciales,
  antepone `app` si queda <3 y corta a 20). Compose de producción: servicio `db` con `container_name: ${ISLA_SLUG}-db`,
  base `sistema`, MariaDB con `MARIADB_ROOT_PASSWORD` (`docker-compose.prod.yml:117-129`) y, con `--db=postgres`,
  usuario `sistema` y `POSTGRES_PASSWORD`, datos en `${ISLA_DATOS}/postgres` (`tools/aplicar-motor-db.php:172-179`).
  Repo GitHub `buguenocesar92/<slug>` (`generador/Operaciones/Proyecto.php:74-75`).
- **Contrato de graduación (dev-09).** Graduar **ya está construido** (rama `feature/graduar` @ `09ac4ea`, 29-nov) y
  publica su propio esquema y su ejemplo en `/home/cesar/ai-worktrees/hefesto-graduar/schemas/graduacion/`
  (`v1.schema.json`, `ejemplo-aprobado.json`); las mismas reglas están en PHP
  (`generador/Graduar/ValidadorDeGraduacion.php`); su esquema no cambia desde `d52a396` (HEAD de la rama `512a727` el
  29-nov). `tests/fixtures/graduacion/aprobado.json` es la copia fija de **`ejemplo-aprobado.json`** (no del
  `valido.json` de sus tests) con lo acordado que ese ejemplo todavía no trae, y el arquitecto las comparó a mano el 29-nov (ningún test lo hace: ver tarea 2) mientras el
  original esté en el equipo (comprobado el 29-nov: sin `aprobacion_cliente`, `plan` y `puertos`, las dos copias son
  idénticas). graduacion-v1 de este repo es **más estricto** que el de graduar en lo que dev-09 precisó el 29-nov y
  que graduar todavía no refleja (verificado leyendo su esquema y su ejemplo):
  - **Dos estados, modelados aparte.** Base: solo `version`, `entidad` y `estado` son obligatorios. `rechazado` exige
    `motivo` y nada más (acepta plan básico con datos personales, `mvp_origen.version: null`, sin `cliente` ni `slug`).
    `aprobado` exige todo lo demás.
  - **`mvp_origen.version` es un entero ≥ 1**, y esa exigencia va solo dentro de la rama `aprobado` (fuera de ella,
    entero ≥ 1 o `null`). El esquema de graduar todavía admite entero, string o `null` (`v1.schema.json:61-73`).
  - **Datos personales ⇒ plan intermedio o premium, solo en `aprobado`**, con la misma condición que graduar:
    `datos_personales.categorias` **no vacía** (no un flag). isla-v1 y ficha-isla-v1 usan esa misma condición sobre
    `respaldo.plan`/`plan` (antes miraban `tiene: true`). **El `ejemplo-aprobado.json` de graduar trae hoy
    `plan: basico` con dos categorías**, así que este esquema lo rechaza: el fixture lo lleva a `intermedio` y el test
    de la copia tolera esa diferencia (y la de `aprobacion_cliente`) solo mientras el original no valide. **Aviso para
    dev-09:** su ejemplo y su esquema tienen que subir a `intermedio`, o un proyecto graduado real sale
    `ESQUEMA_INVALIDO` en `--proyecto`.
  - **`mvp_origen.commit`**: en un `aprobado` es obligatorio, 40 hex y nunca `null`; en un `rechazado` acepta `null`
    o faltar (caso «el MVP no tiene commit»), igual que el esquema de graduar (`v1.schema.json:49-60`). Último ajuste
    de dev-09 (29-nov) para que los dos esquemas queden idénticos en este punto.
  - **`aprobacion_cliente: {fecha, rol, referencia}`** (acordado con dev-09 el 29-nov, obligatorio si `aprobado`,
    `additionalProperties: false`): `fecha` date-time ISO 8601 con zona (`pattern` para la forma y la zona, y
    `format: date-time` con un `FormatChecker` propio de `hefesto-esquema.py` sobre `datetime.fromisoformat` para que
    exista en el calendario: 30 y 31 de febrero no pasan; tarea 1), `rol` texto de 1 a 80 sin correos ni RUT (patrón negativo `con_pii`: `@`, RUT con puntos
    o 7-8 dígitos + guion + dígito verificador), `referencia` `^sha256:[0-9a-f]{64}$` (sha256 del documento o acta
    firmada, que vive fuera del repo; al ser estricta no lleva patrón negativo). `--proyecto` la copia a
    `islas/<slug>.yml` en `graduacion.aprobacion_cliente` (campo opcional nuevo de isla-v1, misma forma). Graduar
    @ `09ac4ea` **todavía no la escribe** (su esquema no la conoce): el fixture de este plan la agrega, y hasta que
    graduar lo agregue un `graduacion.json` real sale `ESQUEMA_INVALIDO` en `--proyecto`. El validador nunca repite
    el valor rechazado (solo `no cumple not`), así que un correo o RUT mal puesto no llega a logs.
  - **Destinatario age X25519 nativo** (acordado con dev-09): `islas/<slug>.age.pub` cumple
    `^age1[02-9ac-hj-np-z]{58}$` (62 caracteres). `graduacion.json` no lleva el destinatario: la regla vive en
    `--solo-preparar` y en su test.

  **Diferencias con la §4.2 de la spec (contrato final acordado con graduar el 29-nov; manda sobre §4.2):**
  1. **`puertos.health` es un objeto `{puerto, ruta}`, igual que en `mvp.json`** (`schemas/mvp/v1.schema.json` de
     hefesto-scaffold, `$defs/puertos.properties.health`: `required [puerto, ruta]`, `ruta` con `^/`; verificado en
     `/home/cesar/ai-worktrees/hefesto-f1-catalogo/schemas/mvp/v1.schema.json` y su `fixtures/mvp.ejemplo.json:25`
     `"health": { "puerto": 8080, "ruta": "/up" }`). Desaparecen `health_ruta` (§4.2) y `ruta_health` (lo que graduar
     @ `512a727` todavía escribe: `schemas/graduacion/v1.schema.json:90-109` y `ejemplo-aprobado.json:17` con
     `"health": 8080, "ruta_health": "/up"`) de **todo**: graduacion-v1, ficha-isla-v1, fixtures y tests. isla-v1 no
     tiene campo de health. **Aviso para dev-09:** graduar tiene que pasar a `puertos.health: {puerto, ruta}`; hasta
     entonces un `graduacion.json` real sale `ESQUEMA_INVALIDO`.
  2. **`compuerta_e2e` es `{commit, resultado, suites}`** (`additionalProperties: false`). `commit` y `resultado`
     obligatorios; `resultado` vale `"verde"` en un aprobado; `suites` opcional. `sha` desaparece (§4.2 lo nombraba,
     graduar nunca lo escribió). `compuerta_e2e.commit == commit` lo exige `scripts/hefesto-graduacion.py` con
     `COMPUERTA_COMMIT_DISTINTO` (JSON Schema no compara dos campos).
  - **Esquema canónico y fixtures del contrato.** `schemas/graduacion-v1.schema.json` (este repo, como dice §4.2) y
    cuatro fixtures en `tests/fixtures/graduacion/`: `aprobado.json` (pasa), `rechazo-commit-e2e.json`
    (`COMPUERTA_COMMIT_DISTINTO`), `rechazo-basico-datos-personales.json` (plan básico con categorías:
    `ESQUEMA_INVALIDO`) y `rechazado.json` (estado `rechazado` válido: `GRADUACION_NO_APROBADA`). Los valida
    `tests/hefesto-graduacion.bats` contra `scripts/hefesto-graduacion.py`, el mismo validador que usa `--proyecto`
    (plan b). `tests/fixtures/graduacion/aprobado.json` reemplaza al `tests/fixtures/esquemas/graduacion-valido.json`
    de la versión anterior del plan (ese archivo ya no se crea).
  3. graduar agrega `motivo` (obligatorio si rechazado), `mvp_origen.{repo,commit,version}` y `modulos[]`; un
     `rechazado` mínimo solo trae `version, entidad, estado, motivo`. → así en el esquema.
  4. En `mvp.json` y `graduacion.json`, `slug` y `cliente` cumplen `^[a-z0-9][a-z0-9-]{1,62}$` (dato del coordinador,
     29-nov): graduacion-v1 usa exactamente ese patrón. El slug de isla es `^[a-z][a-z0-9]{2,19}$`. → el comando
     deriva el de isla con la regla de `Slug::deIsla` y exige que sea el `<slug>` pedido; un test lo prueba con
     `3d-taller-perez-2` → `dtallerperez2` y otro rechaza un slug fuera del patrón (`ESQUEMA_INVALIDO`).
  5. `mvp_origen.commit`: ver arriba (40 hex y nunca `null` en un aprobado; `null` vale en un rechazado).
  `compuerta_e2e.commit == commit` no se puede expresar en JSON Schema: lo exige el comando (`COMPUERTA_COMMIT_DISTINTO`).
  `volcado.conteos` (`{tabla: entero ≥ 0}`) es obligatorio dentro de `volcado` cuando el estado es `aprobado`.
- **Entorno del Xeon (29-nov 05:50).** `ansible-playbook` (core 2.21.6), `yamllint` 1.38.0, `ansible-lint` 26.9.0 (trae su ansible-core 2.22.0), `shellcheck`,
  `ruff`, `gitleaks` 8.30.1, `bats`, `yq`, `sops` y `age-keygen` responden. El 28-nov `~/.local/bin/yamllint` estuvo
  roto (venv de pipx de Python 3.12 con el sistema en 3.14) y otra sesión lo reparó; si vuelve a pasar hay un
  yamllint 1.38.0 en `~/.local/share/pipx/venvs/ansible-lint/bin/yamllint`. Ver «Reglas para el constructor».
- **Contratos de otros carriles que isla-v1 tiene que aceptar** (pedido del coordinador, 28-nov):
  **`smoke.cmd` es un argv (arreglo de strings), no un texto** (crítica 2 de Copilot, punto 5): se ejecuta sin shell
  como `docker compose exec -T <servicio> <cmd[0]> <cmd[1]> …`; ningún elemento puede ser un intérprete (`sh`, `bash`,
  `dash`, `zsh`, `ash`, `ksh`, `mksh`, `busybox`, `env`, también por ruta) ni una opción corta con `c` (`-c`, `-ec`),
  y `cmd[0]` no empieza con `-` (no hace falta `--`: no hay opción que inyectar). **Serialización hacia
  `ISLA_SMOKE_CMD`** (carril firma-canales): los elementos unidos por un espacio (`smoke.cmd | join(" ")`); como
  ningún elemento tiene espacios ni comillas (`pattern`), `read -ra argv <<<"$ISLA_SMOKE_CMD"` lo reconstruye
  exacto y se ejecuta `"${argv[@]}"` sin `eval` ni `sh -c`. **Esto rompe el contrato ya construido** por
  desplegar-firma-canales (`roles/islas` de ese worktree: `(.smoke.cmd // "")` y `islas_smoke.cmd is string`) y por
  desplegar-tablero-costo (`smoke.cmd is string` + regex de texto): los dos tienen que aceptar el arreglo y unirlo con
  `join(" ")`. **`respaldo.conteos` ya no admite `consulta`**: solo `tabla` (`^(public\.)?[a-z_][a-z0-9_]{0,62}$`) y
  quien restaura arma `SELECT count(*) FROM <tabla>`; desplegar-restauracion tiene que quitar su rama `consulta`
  (`REGEX_CONSULTA`). Lo coordina el coordinador; este plan no toca esos carriles.
  Antes: `smoke: {cmd, servicio?, compose?}` con las regex del tablero
  (`/home/cesar/ai-worktrees/infra-contabo-desplegar-tablero-costo/.superpowers/minimax/desplegar-tablero-costo/plan.md:124-126`:
  cmd `^[A-Za-z0-9][A-Za-z0-9 _:./=-]{0,199}$`, servicio `^[a-z0-9][a-z0-9_-]{0,62}$`, compose 1-5 de
  `^[A-Za-z0-9][A-Za-z0-9._-]{0,99}$`). Va como campo propio y no en `env` porque `roles/islas/tasks/validar.yml:40`
  rechaza toda clave `ISLA_*`; el preset completo deja `smoke: {cmd: php artisan smoke, servicio: api}` (el compose del scaffold no tiene servicio `app`: son api, backoffice, worker y scheduler; lo detectó firma-canales).
  `respaldo.conteos[{dump, tabla | consulta, minimo}]` y, por dump, `imagen_restauracion` y `roles_restauracion`, con
  las regex exactas de
  `/home/cesar/ai-worktrees/infra-contabo-desplegar-restauracion/.superpowers/minimax/desplegar-restauracion/plan.md:85-92`
  (exactamente uno de `tabla` o `consulta`; `minimo` entero ≥ 0). `costo: {plan?, extras: [{concepto, mensual}]}`:
  `mensual` en CLP por mes, número ≥ 0 (unificado con el tablero; reemplaza el `clp_mes` de la primera versión).
  Una isla `gestion: comando` exige también `costo` y `smoke`. El comando no genera `respaldo.conteos` (los
  conteos del volcado son de la migración, no un mínimo que deba sostenerse): los declara el dueño.
- **Prototipo de Fable (29-nov, antes de esta revisión).** En una copia desechable de `a318168` se extrajeron los
  bloques del plan, se corrieron las herramientas de la tarea 3 y una implementación de referencia (que no se
  entrega): esquemas 9/9 y 20/20, `hefesto-islas.bats` 10/10 tras migrar, `make islas-validar` 0, y lint en 0. **Esa
  corrida es anterior a los cambios de esta revisión** (health como objeto, `compuerta_e2e` sin `sha`, fixtures de
  `tests/fixtures/graduacion/`, `hefesto-graduacion.py`, fixture de migración y barrido): lo nuevo lo prueba el
  constructor con los comandos de cada tarea.
- **Lo que el arquitecto corrió el 29-nov (Opus).** En `/tmp/claude-1000/-home-cesar-Dev/3afdca1e-b136-437a-9c03-94410a5f6686/scratchpad`
  (extracto `git archive a318168`, nada en el worktree): `partir-islas.py` + `quitar-lista.py` → tres islas (líneas
  52 a 235 de vars.yml, 8 notas conservadas); la lista armada desde `islas/*.yml` ordenada por uid es **igual** campo
  por campo (`json.dumps(sort_keys=True)`) a `islas_lista` de `git show a318168:group_vars/contabo/vars.yml`, y el
  resto de vars.yml queda idéntico; el fixture JSON (sangría 2) sale con sha256
  `d32d6da5c72ff9314c574c42eee901a9b831ceb52a4df2294fc4d7838ce714cb`. `yq -i` **cambia el inodo** del archivo
  (376540 → 376541), por eso el `flock` del plan b va sobre un archivo de candado aparte y no sobre
  `_asignaciones.yml`. `sops set` escribe en el lugar y funciona con `TMPDIR` inexistente; `mktemp -d` sin `-p`
  falla con `TMPDIR` inexistente (base del test «nunca en /tmp» del plan b). Un asignador de prueba con un `yq`
  lento (duerme 1 s antes de `-i`) da **uid repetido** con dos procesos en paralelo sin `flock` y uids distintos
  con él. Esquemas y fixtures nuevos de la tarea 2: ver su «Verificación».
- **Línea base de los tests que toca la migración.** Fable midió el 28-nov los 7 de entonces: **base `a318168`
  162/162** y 162/162 con la migración. El 29-nov el arquitecto corrió **los 27 archivos del barrido** en un
  worktree desechable de `a318168` (`git worktree add --detach` en el scratchpad, por `~/bin/carga-segura`):
  **`1..428`, 424 `ok` y 2 rojos de entorno**, idénticos en la base y en una copia con la migración aplicada
  (herramientas del plan + `vars_contabo` + `group_vars/contabo/islas.yml` + un `islas-lista` de prueba): `not ok
  setup_file failed` de `islas-aislamiento-docker.bats:35` (`IMAGEN_NO_DISPONIBLE`: la imagen por digest no está en el
  Xeon y en local no se descarga) y `not ok los secretos y los peers de Contabo son byte a byte los de antes` de
  `multi-servidor.bats:177` (compara `secretos.sops.yaml` descifrando con la clave de Contabo, que el constructor no
  tiene). Ninguno depende de la migración. Sus IDs exactos (`archivo|nombre`) están en
  `.superpowers/minimax/desplegar-comando/herramientas/rojos-base.txt` y la compuerta
  `herramientas/compuerta-suite.sh` (las dos las dejó el arquitecto; no se commitean) solo acepta esos dos. Un rojo en el comando de los 27 de la tarea 3 que no sea uno de esos dos
  es una regresión de la migración y se corrige en la migración, no en el test. La línea base de la suite completa `bats tests/` NO está medida: ver la
  tarea 4.

- **Respuesta a la crítica de Copilot (`critica-copilot.md`, 8 objeciones) y dónde queda cada una.**
  1. *Estructura de arranque*: en parte falsa. `ansible.cfg`, la ruta de `Makefile:2` y `playbooks/group_vars`
     existen (primer punto de este Diagnóstico); `bin/`, `schemas/` e `islas/` no, y los crean las tareas 1-3. El test
     «estructura: …» de la tarea 3 lo fija. Las herramientas sí existen.
  2. *Isla nueva sin `islas/<slug>.yml`*: plan b, tarea 2, paso 1: ausente = isla nueva; solo `ISLA_MANUAL` si existe
     con `gestion ≠ comando`. Test con `gestion: manual` explícito, sin `gestion` (calify) y ausente.
  3. *Carrera del asignador*: plan b, tarea 1: `flock` sobre un candado en `.git` (no sobre el YAML: `yq -i` cambia
     el inodo) alrededor de lectura, cálculo y escritura; test de dos procesos en paralelo y de `ASIGNACION_OCUPADA`.
     Ya no está en «Fuera de alcance».
  4. *Par age que no coincide*: plan b, tarea 1, `--solo-preparar` paso 4: descifra con sops (simulado en el test),
     deriva con `age-keygen -y`, compara; distinto o no deriva → `AGE_DISCREPANTE` sin tocar ninguna mitad.
  5. *Escritura parcial*: plan b, tarea 2, pasos 10-14: transacción con temporales en `.git/hefesto-desplegar.*`
     (nunca `/tmp`) y `deshacer` desde `HEAD`; test con sops que falla en la segunda escritura y árbol idéntico.
  6. *Casos negativos*: `.scaffold-meta.json` inexistente/mal formado/ilegible y `graduacion.json` igual (plan b,
     tarea 2; y `hefesto-graduacion.bats` aquí), privada ausente con pública presente, privada presente sin pública y
     pública inválida con privada presente (`AGE_PUBLICA_INVALIDA`, plan b, tarea 1).
  7. *Migración de tests incompleta*: barrido de los 27 (punto «Barrido completo»), 8 migrados (se sumó
     `multi-servidor.bats`), lista «antes» versionada y reproducible, test que falla con un archivo sin clasificar o
     con una lectura residual, y los 27 en verde como verificación de la tarea 3.
  8. *Comparador no verificable*: el `comparar-migracion.py` que citaba el plan no existía. Ahora el fixture
     `tests/fixtures/migracion/islas-lista-a318168.json` se regenera con `git show a318168` dentro del test (sha256
     fijo) y la comparación es estructural completa (`jq -S`, todos los campos y niveles) contra `islas-lista` y
     contra lo que arma Ansible, más el resto de vars.yml igual. Los comentarios de YAML no son contrato
     (`partir-islas.py` los conserva igual, sin test).
  Además, el contrato de `graduacion.json` (puntos 1 y 2 de «Diferencias con la §4.2») y sus cuatro fixtures.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **No.** Los subcomandos se despachan por convención de nombre
(`bin/hefesto <sub>` → `exec scripts/hefesto-<sub>.{sh,py}`), que en bash es más simple que un Command con registro y
deja a los otros carriles (`empaquetar`, `estado`) agregar el suyo sin tocar el despachador; lo que varía por preset
(secretos, dump, motor) es **dato** en `islas/_presets.yml`, no código, así que tampoco hay Strategy que justificar.

## Tarea 1: validador `scripts/hefesto-esquema.py` y esquema `schemas/isla-v1.schema.json`

**Archivos.** Crear `scripts/hefesto-esquema.py` (ejecutable), `schemas/isla-v1.schema.json`,
`tests/fixtures/esquemas/isla-comando.yml`, `tests/hefesto-esquemas.bats` (solo la parte de esta tarea). Modificar
`.github/workflows/ci.yml` (job bats, `:111`): agregar `"jsonschema==${JSONSCHEMA}"` al `pip install` y
`JSONSCHEMA: "4.23.0"` al bloque `env:` de arriba (junto a `ANSIBLE_CORE`, con el comentario de versión fijada).

**Contrato CLI del validador** (Python 3, `#!/usr/bin/env python3`, solo `jsonschema` + `pyyaml`):

```
scripts/hefesto-esquema.py [--json] <isla-v1|graduacion-v1|ficha-isla-v1> <archivo.yml|.json>...
```

- Raíz: `INFRA_REPO` si está, si no el padre de `scripts/`. Carga `schemas/<esquema>.schema.json`, hace
  `Draft202012Validator.check_schema` y valida cada archivo (`.json` con `json`, lo demás con `yaml.safe_load`).
- Salida 0 = todos válidos; 1 = alguno inválido; 2 = uso (`uso: hefesto-esquema.py …` en stderr), esquema desconocido
  (`error: esquema desconocido: <n>`), archivo inexistente o que no parsea (`error: no se pudo leer <archivo> como
  YAML/JSON`: **sin** el texto del parser, que puede citar contenido) o falta la biblioteca.
- Texto: por archivo válido `ESQUEMA_OK <esquema> <archivo>`; por error `ESQUEMA_INVALIDO <esquema> <archivo> <ruta>
  <mensaje>`, ordenados por (ruta, mensaje). `ruta` = `$` + `.clave` / `[índice]` desde `error.absolute_path`.
  `mensaje` = `error.message` solo para `required`, `additionalProperties` y `dependentRequired` (nombran claves, no
  valores); para todo lo demás, exactamente `no cumple <validator>` (p. ej. `no cumple pattern`). **Nunca** imprime
  un valor del documento.
- `--json`: una línea `{"esquema": n, "archivos": [{"archivo", "valido", "errores": [{"ruta", "mensaje"}]}]}`.
- **Validación semántica de fechas.** El validador se crea con un `FormatChecker` propio que solo conoce
  `date-time` y lo comprueba con la biblioteca estándar, sin depender de `rfc3339-validator` (sin ese paquete
  jsonschema da por buena cualquier fecha en silencio):

```python
from datetime import datetime
from jsonschema import Draft202012Validator, FormatChecker

FORMATOS = FormatChecker(formats=())

@FORMATOS.checks("date-time", raises=ValueError)
def fecha_real(valor):
    if not isinstance(valor, str):
        return True
    d = datetime.fromisoformat(valor.replace("Z", "+00:00"))  # ValueError con 2026-02-30 o 2026-02-31
    return d.tzinfo is not None

validador = Draft202012Validator(esquema, format_checker=FORMATOS)
```

  Un error de formato sale como `<ruta> no cumple format`, igual que las demás reglas (sin el valor). El `pattern`
  se queda: exige la zona horaria y la forma exacta.

**Esquema `schemas/isla-v1.schema.json`** (copiar exacto; `$id` y reglas los fijan los tests):

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "urn:hefesto:infra-contabo:isla-v1",
  "title": "Isla de Hefesto (islas/<slug>.yml)",
  "description": "Una entrada de islas_lista. Los campos nuevos (entidad, gestion, canal, cliente, datos_personales, dominios, costo, smoke) son opcionales: portal, control y calify se migraron sin ellos. smoke lo leen el tablero y el paso 3b de isla-desplegar (no va en env: validar.yml prohíbe ISLA_*); respaldo.conteos, imagen_restauracion y roles_restauracion los usa la prueba de restauración (desplegar-restauracion). El rol islas (roles/islas/tasks/validar.yml) sigue siendo la validación completa; este esquema es la primera barrera.",
  "type": "object",
  "additionalProperties": false,
  "required": [
    "slug",
    "entrada",
    "uid",
    "puerto",
    "subred",
    "dominio",
    "repo",
    "recursos"
  ],
  "properties": {
    "slug": {
      "type": "string",
      "pattern": "^[a-z][a-z0-9]{2,19}$"
    },
    "entidad": {
      "const": "hefesto",
      "default": "hefesto"
    },
    "gestion": {
      "enum": [
        "comando",
        "manual"
      ],
      "default": "manual"
    },
    "canal": {
      "enum": [
        "estable",
        "adelantado"
      ],
      "default": "estable"
    },
    "cliente": {
      "type": "string",
      "pattern": "^[^\\u0000-\\u001f]{1,80}$"
    },
    "datos_personales": {
      "type": "object",
      "additionalProperties": false,
      "required": [
        "tiene"
      ],
      "properties": {
        "tiene": {
          "type": "boolean"
        },
        "categorias": {
          "type": "array",
          "uniqueItems": true,
          "items": {
            "type": "string",
            "pattern": "^[a-z][a-z0-9_]{1,39}$"
          }
        },
        "base_licitud": {
          "type": "string",
          "minLength": 1,
          "maxLength": 200
        }
      },
      "if": {
        "properties": {
          "tiene": {
            "const": true
          }
        }
      },
      "then": {
        "required": [
          "categorias",
          "base_licitud"
        ],
        "properties": {
          "categorias": {
            "minItems": 1
          }
        }
      }
    },
    "dominios": {
      "type": "array",
      "uniqueItems": true,
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": [
          "nombre",
          "dueno_registro"
        ],
        "properties": {
          "nombre": {
            "$ref": "#/$defs/dominio"
          },
          "dueno_registro": {
            "enum": [
              "hefesto",
              "cliente"
            ]
          }
        }
      }
    },
    "costo": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "plan": {
          "$ref": "#/$defs/plan"
        },
        "extras": {
          "type": "array",
          "items": {
            "type": "object",
            "additionalProperties": false,
            "required": [
              "concepto",
              "mensual"
            ],
            "properties": {
              "concepto": {
                "type": "string",
                "pattern": "^[^\\u0000-\\u001f\\u007f]{1,60}$"
              },
              "mensual": {
                "type": "number",
                "minimum": 0,
                "maximum": 999999999.9999,
                "description": "CLP por mes (tarifa interna, no factura)"
              }
            }
          }
        }
      }
    },
    "entrada": {
      "enum": [
        "borde",
        "tunel"
      ]
    },
    "tunel_previo": {
      "type": "boolean"
    },
    "runner": {
      "type": "boolean"
    },
    "runner_labels": {
      "type": "array",
      "items": {
        "type": "string",
        "pattern": "^[A-Za-z0-9][A-Za-z0-9._-]{0,63}$"
      }
    },
    "uid": {
      "type": "integer",
      "minimum": 2100,
      "maximum": 2199
    },
    "puerto": {
      "$ref": "#/$defs/puerto"
    },
    "subred": {
      "type": "string",
      "pattern": "^10\\.210\\.(25[0-5]|2[0-4][0-9]|1[0-9]{2}|[1-9][0-9]|[0-9])\\.0/24$"
    },
    "dominio": {
      "$ref": "#/$defs/dominio"
    },
    "repo": {
      "type": "string",
      "pattern": "^[A-Za-z0-9][A-Za-z0-9-]{0,38}/[A-Za-z0-9._-]{1,100}$"
    },
    "recursos": {
      "type": "object",
      "additionalProperties": false,
      "required": [
        "cpus",
        "memoria",
        "pids"
      ],
      "properties": {
        "cpus": {
          "type": "number",
          "exclusiveMinimum": 0,
          "maximum": 64
        },
        "memoria": {
          "type": "string",
          "pattern": "^[1-9][0-9]{0,5}[MG]$"
        },
        "pids": {
          "type": "integer",
          "minimum": 64,
          "maximum": 65536
        }
      }
    },
    "env": {
      "type": "object",
      "propertyNames": {
        "pattern": "^[A-Z][A-Z0-9_]{0,63}$"
      },
      "additionalProperties": {
        "type": [
          "string",
          "number",
          "boolean"
        ]
      }
    },
    "puertos": {
      "type": "object",
      "propertyNames": {
        "pattern": "^[a-z][a-z0-9_]{0,31}$"
      },
      "additionalProperties": {
        "type": "object",
        "additionalProperties": false,
        "required": [
          "puerto"
        ],
        "properties": {
          "puerto": {
            "$ref": "#/$defs/puerto"
          },
          "dominio": {
            "$ref": "#/$defs/dominio"
          },
          "solo_vpn": {
            "type": "boolean"
          }
        }
      }
    },
    "acceso": {
      "type": "object",
      "propertyNames": {
        "pattern": "^[a-z][a-z0-9]{2,19}$"
      },
      "additionalProperties": {
        "type": "array",
        "minItems": 1,
        "items": {
          "type": "string",
          "pattern": "^[a-z][a-z0-9_]{0,31}$"
        }
      }
    },
    "secretos_requeridos": {
      "type": "array",
      "uniqueItems": true,
      "items": {
        "$ref": "#/$defs/variable"
      }
    },
    "compartidos": {
      "type": "object",
      "propertyNames": {
        "pattern": "^[A-Z][A-Z0-9_]{0,63}$"
      },
      "additionalProperties": {
        "type": "string",
        "pattern": "^[a-z][a-z0-9_]{0,63}$"
      }
    },
    "secretos_archivos": {
      "type": "object",
      "propertyNames": {
        "pattern": "^[a-z][a-z0-9_-]{0,31}$"
      },
      "additionalProperties": {
        "type": "object",
        "additionalProperties": false,
        "required": [
          "uid",
          "gid",
          "archivos"
        ],
        "properties": {
          "uid": {
            "type": "integer",
            "minimum": 0,
            "maximum": 65535
          },
          "gid": {
            "type": "integer",
            "minimum": 0,
            "maximum": 65535
          },
          "modo": {
            "type": "string",
            "pattern": "^0[0-7]{3}$"
          },
          "archivos": {
            "type": "object",
            "minProperties": 1,
            "propertyNames": {
              "pattern": "^[a-z][a-z0-9_]{0,63}$"
            },
            "additionalProperties": {
              "$ref": "#/$defs/variable"
            }
          }
        }
      }
    },
    "respaldo": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "plan": {
          "$ref": "#/$defs/plan"
        },
        "dumps": {
          "type": "array",
          "items": {
            "$ref": "#/$defs/dump"
          }
        },
        "excluir": {
          "type": "array",
          "items": {
            "type": "string",
            "pattern": "^/[A-Za-z0-9._/-]+$"
          }
        },
        "conteos": {
          "type": "array",
          "items": {
            "type": "object",
            "additionalProperties": false,
            "required": [
              "dump",
              "tabla",
              "minimo"
            ],
            "properties": {
              "dump": {
                "type": "string",
                "pattern": "^[a-z][a-z0-9_-]{0,62}$"
              },
              "tabla": {
                "description": "Solo el nombre de la tabla, opcionalmente con el esquema public.; quien restaura arma SELECT count(*) FROM <tabla>. No hay SQL libre.",
                "type": "string",
                "pattern": "^(public\\.)?[a-z_][a-z0-9_]{0,62}$"
              },
              "minimo": {
                "type": "integer",
                "minimum": 0
              }
            }
          }
        }
      }
    },
    "graduacion": {
      "type": "object",
      "additionalProperties": false,
      "properties": {
        "aprobacion_cliente": {
          "type": "object",
          "additionalProperties": false,
          "required": ["fecha", "rol", "referencia"],
          "properties": {
            "fecha": {"type": "string", "format": "date-time", "pattern": "^[0-9]{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])T([01][0-9]|2[0-3]):[0-5][0-9]:[0-5][0-9](\\.[0-9]{1,9})?(Z|[+-]([01][0-9]|2[0-3]):[0-5][0-9])$"},
            "rol": {"type": "string", "pattern": "^[^\\u0000-\\u001f\\u007f]{1,80}$", "not": {"$ref": "#/$defs/con_pii"}},
            "referencia": {"type": "string", "pattern": "^sha256:[0-9a-f]{64}$"}
          }
        }
      }
    },
    "gw": {
      "type": "object"
    },
    "ghcr": {
      "type": "object"
    },
    "smoke": {
      "type": "object",
      "additionalProperties": false,
      "required": [
        "cmd"
      ],
      "properties": {
        "cmd": {
          "description": "argv, sin shell: se ejecuta como docker compose exec -T <servicio> <cmd[0]> <cmd[1]> ... Ningún elemento puede ser un intérprete de shell (ni por ruta) ni una opción corta que incluya c (-c, -ec, -lc).",
          "type": "array",
          "minItems": 1,
          "maxItems": 20,
          "prefixItems": [
            {
              "description": "cmd[0], el ejecutable: empieza con letra o dígito (nunca una opción) y no es un intérprete. En 2020-12, items NO se aplica a lo que cubre prefixItems: por eso repite las reglas.",
              "type": "string",
              "pattern": "^[A-Za-z0-9][A-Za-z0-9_:./=-]{0,99}$",
              "not": {
                "anyOf": [
                  {"pattern": "(^|/)(sh|bash|dash|zsh|ash|ksh|mksh|busybox|env)$"},
                  {"pattern": "^-[A-Za-z]*c[A-Za-z]*$"},
                  {"pattern": "^--?(command|init-file|rcfile)(=|$)"}
                ]
              }
            }
          ],
          "items": {
            "type": "string",
            "pattern": "^-{0,2}[A-Za-z0-9][A-Za-z0-9_:./=-]{0,97}$",
            "not": {
              "anyOf": [
                {"pattern": "(^|/)(sh|bash|dash|zsh|ash|ksh|mksh|busybox|env)$"},
                {"pattern": "^-[A-Za-z]*c[A-Za-z]*$"},
                {"pattern": "^--?(command|init-file|rcfile)(=|$)"}
              ]
            }
          }
        },
        "servicio": {
          "type": "string",
          "pattern": "^[a-z0-9][a-z0-9_-]{0,62}$"
        },
        "compose": {
          "type": "array",
          "minItems": 1,
          "maxItems": 5,
          "items": {
            "type": "string",
            "pattern": "^[A-Za-z0-9][A-Za-z0-9._-]{0,99}$"
          }
        }
      }
    }
  },
  "allOf": [
    {
      "if": {
        "required": [
          "datos_personales"
        ],
        "properties": {
          "datos_personales": {
            "required": [
              "categorias"
            ],
            "properties": {
              "categorias": {
                "minItems": 1
              }
            }
          }
        }
      },
      "then": {
        "required": [
          "respaldo"
        ],
        "properties": {
          "respaldo": {
            "required": [
              "plan"
            ],
            "properties": {
              "plan": {
                "enum": [
                  "intermedio",
                  "premium"
                ]
              }
            }
          }
        }
      }
    },
    {
      "if": {
        "required": [
          "gestion"
        ],
        "properties": {
          "gestion": {
            "const": "comando"
          }
        }
      },
      "then": {
        "required": [
          "entidad",
          "canal",
          "cliente",
          "datos_personales",
          "dominios",
          "costo",
          "smoke",
          "respaldo"
        ]
      }
    }
  ],
  "$defs": {
    "con_pii": {
      "description": "Correo (@) o RUT (con puntos, o 7-8 dígitos y guion): no van en graduacion.aprobacion_cliente.rol.",
      "pattern": "@|[0-9]{1,2}(\\.[0-9]{3}){2}-?[0-9Kk]|[0-9]{7,8}-[0-9Kk]"
    },
    "puerto": {
      "type": "integer",
      "minimum": 18000,
      "maximum": 18999
    },
    "dominio": {
      "type": "string",
      "maxLength": 253,
      "pattern": "^([a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?\\.)+[a-z]{2,63}$"
    },
    "variable": {
      "type": "string",
      "pattern": "^[A-Z][A-Z0-9_]{0,63}$"
    },
    "plan": {
      "enum": [
        "basico",
        "intermedio",
        "premium"
      ]
    },
    "dump": {
      "type": "object",
      "additionalProperties": false,
      "required": [
        "nombre",
        "contenedor",
        "motor",
        "base",
        "usuario",
        "variable_clave"
      ],
      "properties": {
        "nombre": {
          "type": "string",
          "pattern": "^[a-z][a-z0-9_-]{0,62}$"
        },
        "contenedor": {
          "type": "string",
          "pattern": "^[a-z0-9][a-z0-9_.-]{0,62}$"
        },
        "motor": {
          "enum": [
            "mariadb",
            "postgres"
          ]
        },
        "base": {
          "type": "string",
          "pattern": "^[A-Za-z_][A-Za-z0-9_]{0,62}$"
        },
        "usuario": {
          "type": "string",
          "pattern": "^[A-Za-z_][A-Za-z0-9_]{0,62}$"
        },
        "variable_clave": {
          "type": "string",
          "pattern": "^(-|[A-Z][A-Z0-9_]{0,63})$"
        },
        "imagen_restauracion": {
          "type": "string",
          "pattern": "^[a-z0-9][a-z0-9._/-]{0,127}(:[A-Za-z0-9._-]{1,128})?(@sha256:[0-9a-f]{64})?$"
        },
        "roles_restauracion": {
          "type": "array",
          "uniqueItems": true,
          "items": {
            "type": "string",
            "pattern": "^[a-z_][a-z0-9_]{0,62}$"
          }
        }
      }
    }
  }
}
```

**Fixture `tests/fixtures/esquemas/isla-comando.yml`** (es también la salida exacta que exige `--proyecto` en el plan b, tarea 2):

```yaml
# Isla tal como la genera `hefesto desplegar tallerperez --proyecto …` (gestion: comando): fixture del esquema isla-v1.
slug: tallerperez
entidad: hefesto
gestion: comando
cliente: taller-perez
canal: estable
entrada: tunel
runner: false
uid: 2111
puerto: 18012
subred: 10.210.11.0/24
dominio: tallerperez.hefesto-studio.cl
repo: buguenocesar92/taller-perez
recursos: {cpus: 2, memoria: 4G, pids: 2048}
puertos:
  admin: {puerto: 18013, dominio: admin-tallerperez.hefesto-studio.cl, solo_vpn: true}
env:
  APP_ENV: production
smoke: {cmd: [php, artisan, smoke], servicio: api}
secretos_requeridos: [APP_KEY, DB_PASSWORD, REDIS_PASSWORD, CLOUDFLARED_TUNNEL_TOKEN]
secretos_archivos:
  cloudflared: {uid: 65532, gid: 65532, archivos: {tunnel_token: CLOUDFLARED_TUNNEL_TOKEN}}
datos_personales:
  tiene: true
  categorias: [identificacion, contacto]
  base_licitud: contrato
dominios:
  - {nombre: hefesto-studio.cl, dueno_registro: hefesto}
costo: {plan: intermedio, extras: []}
respaldo:
  plan: intermedio
  dumps:
    - {nombre: tallerperez, contenedor: tallerperez-db, motor: postgres, base: sistema, usuario: sistema,
       variable_clave: POSTGRES_PASSWORD}
  excluir:
    - /srv/islas/tallerperez/datos/postgres
graduacion:
  aprobacion_cliente:
    fecha: "2026-11-27T15:30:00-03:00"
    rol: Gerente de operaciones
    referencia: "sha256:5e884898da28047151d0e56f8dc6292773603d0d6aabbdd62a11ef721d1542d8"
```

**Test `tests/hefesto-esquemas.bats`** (esta tarea crea el archivo con este contenido; la tarea 2 le agrega al final):

```bash
#!/usr/bin/env bats
# Esquemas de hefesto desplegar (plan desplegar-comando, tareas 1 y 2): isla-v1, graduacion-v1 y ficha-isla-v1 con
# su validador scripts/hefesto-esquema.py. Nunca imprime un valor del documento: solo ruta JSON y regla.
bats_require_minimum_version 1.5.0
load ayudante

E="$RAIZ/scripts/hefesto-esquema.py"
FX="$RAIZ/tests/fixtures/esquemas"

# json_de <archivo yaml|json>: el documento como JSON de una línea (yq v4, el mismo que usa el CI).
json_de() { yq -o json -I0 '.' "$1"; }
# mutar <archivo> <expresión jq> <destino.json>: copia mutada del fixture (nunca toca el fixture).
mutar() { json_de "$1" | jq -c "$2" > "$3"; }

# esquema_bien_formado <nombre>: schemas/<nombre>.schema.json existe, es JSON Schema 2020-12 válido y tiene su $id.
esquema_bien_formado() {
  local n=$1
  [ -f "$RAIZ/schemas/$n.schema.json" ] || { echo "falta schemas/$n.schema.json"; return 1; }
  [ "$(jq -r '."$schema"' "$RAIZ/schemas/$n.schema.json")" = 'https://json-schema.org/draft/2020-12/schema' ] || return 1
  [ "$(jq -r '."$id"' "$RAIZ/schemas/$n.schema.json")" = "urn:hefesto:infra-contabo:$n" ] || return 1
  python3 -I -c 'import json,sys,jsonschema; jsonschema.Draft202012Validator.check_schema(json.load(open(sys.argv[1])))' \
    "$RAIZ/schemas/$n.schema.json"
}

# --- tarea 1: validador e isla-v1 -----------------------------------------------------------------------------------

@test "esquemas: isla-v1 es JSON Schema 2020-12 válido y con \$id propio" {
  run esquema_bien_formado isla-v1
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "validador: uso, esquema desconocido y archivo ilegible salen 2" {
  run "$E"
  [ "$status" -eq 2 ]
  [[ "$output" == *"uso: hefesto-esquema.py"* ]]
  run "$E" isla-v9 "$FX/isla-comando.yml"
  [ "$status" -eq 2 ]
  [[ "$output" == *"esquema desconocido: isla-v9"* ]]
  run "$E" isla-v1 "$BATS_TEST_TMPDIR/no-existe.yml"
  [ "$status" -eq 2 ]
  printf 'a: [1, 2\n' > "$BATS_TEST_TMPDIR/roto.yml"
  run "$E" isla-v1 "$BATS_TEST_TMPDIR/roto.yml"
  [ "$status" -eq 2 ]
  [[ "$output" == *"no se pudo leer"* ]]
}

@test "isla-v1: la isla que genera el comando pasa (texto y --json)" {
  run "$E" isla-v1 "$FX/isla-comando.yml"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "$output" = "ESQUEMA_OK isla-v1 $FX/isla-comando.yml" ]
  run "$E" --json isla-v1 "$FX/isla-comando.yml"
  [ "$status" -eq 0 ]
  [ "$(jq -c '{esquema, v: [.archivos[].valido], e: [.archivos[].errores[]]}' <<<"$output")" = \
    '{"esquema":"isla-v1","v":[true],"e":[]}' ]
}

@test "isla-v1: portal, control y calify de hoy (sin campos nuevos) y el ejemplo de Hefesto pasan" {
  local f n=0
  python3 -I -c 'import json,sys,yaml
for i in yaml.safe_load(open(sys.argv[1]))["islas_lista"]:
    open(sys.argv[2] + "/" + i["slug"] + ".json", "w").write(json.dumps(i))' "$RAIZ/docs/islas-hefesto-ejemplo.yml" "$BATS_TEST_TMPDIR"
  for f in "$BATS_TEST_TMPDIR"/*.json "$RAIZ"/islas/[!_]*.yml; do
    [ -e "$f" ] || continue
    run "$E" isla-v1 "$f"
    [ "$status" -eq 0 ] || { echo "$output"; false; }
    n=$((n + 1))
  done
  [ "$n" -ge 3 ]
}

@test "isla-v1: cada regla rechaza su caso, con la ruta del campo y sin el valor" {
  local caso expr ruta
  while IFS='|' read -r expr ruta; do
    mutar "$FX/isla-comando.yml" "$expr" "$BATS_TEST_TMPDIR/m.json"
    run "$E" isla-v1 "$BATS_TEST_TMPDIR/m.json"
    [ "$status" -eq 1 ] || { echo "pasó: $expr"; false; }
    [[ "$output" == *"ESQUEMA_INVALIDO isla-v1 $BATS_TEST_TMPDIR/m.json $ruta "* ]] || { echo "$expr → $output"; false; }
    [[ "$output" != *'VALOR-SECRETO'* ]]
  done <<'CASOS'
.slug = "Taller;VALOR-SECRETO"|$.slug
.entidad = "muni"|$.entidad
.canal = "VALOR-SECRETO"|$.canal
.gestion = "auto"|$.gestion
.entrada = "publica"|$.entrada
.uid = 2200|$.uid
.puerto = 17999|$.puerto
.subred = "10.211.11.0/24"|$.subred
.dominio = "x.hefesto-studio.cl; curl VALOR-SECRETO"|$.dominio
.repo = "../VALOR-SECRETO"|$.repo
.recursos.memoria = "4 GB"|$.recursos.memoria
.env["app-env"] = "x"|$.env
.puertos.admin.puerto = 80|$.puertos.admin.puerto
.secretos_requeridos += ["db_password"]|$.secretos_requeridos[4]
.secretos_archivos.cloudflared.modo = "777"|$.secretos_archivos.cloudflared.modo
.respaldo.plan = "gratis"|$.respaldo.plan
.respaldo.dumps[0].motor = "mysql"|$.respaldo.dumps[0].motor
.respaldo.excluir = ["relativo"]|$.respaldo.excluir[0]
.dominios[0].dueno_registro = "nadie"|$.dominios[0].dueno_registro
.costo = {extras: [{concepto: "x", mensual: -1}]}|$.costo.extras[0].mensual
.costo = {extras: [{concepto: "x", clp_mes: 1}]}|$.costo.extras[0]
.costo.plan = "oro"|$.costo.plan
.smoke.cmd = "php artisan smoke"|$.smoke.cmd
.smoke.cmd = []|$.smoke.cmd
.smoke.cmd = ["php", "artisan", "smoke;", "id"]|$.smoke.cmd[2]
.smoke.cmd = ["$(id)"]|$.smoke.cmd[0]
.smoke.cmd = ["php artisan smoke"]|$.smoke.cmd[0]
.smoke.cmd = ["-c", "id"]|$.smoke.cmd[0]
.smoke.servicio = "app x"|$.smoke.servicio
.smoke.compose = ["../x.yml"]|$.smoke.compose[0]
.smoke.compose = []|$.smoke.compose
.smoke = {servicio: "app"}|$.smoke
.respaldo.conteos = [{dump: "tallerperez", tabla: "x; DROP", minimo: 1}]|$.respaldo.conteos[0].tabla
.respaldo.conteos = [{dump: "tallerperez", consulta: "SELECT count(*) FROM t", minimo: 0}]|$.respaldo.conteos[0]
.respaldo.conteos = [{dump: "tallerperez", tabla: "pg_sleep(10)", minimo: 0}]|$.respaldo.conteos[0].tabla
.respaldo.conteos = [{dump: "tallerperez", tabla: "(SELECT 1)", minimo: 0}]|$.respaldo.conteos[0].tabla
.respaldo.conteos = [{dump: "tallerperez", tabla: "t--x", minimo: 0}]|$.respaldo.conteos[0].tabla
.respaldo.conteos = [{dump: "tallerperez", tabla: "t/*x*/", minimo: 0}]|$.respaldo.conteos[0].tabla
.respaldo.conteos = [{dump: "tallerperez", tabla: "t UNION SELECT 1", minimo: 0}]|$.respaldo.conteos[0].tabla
.respaldo.conteos = [{dump: "tallerperez", tabla: "pg_catalog.pg_authid", minimo: 0}]|$.respaldo.conteos[0].tabla
.respaldo.conteos = [{dump: "tallerperez", tabla: "Usuarios", minimo: 0}]|$.respaldo.conteos[0].tabla
.respaldo.conteos = [{dump: "tallerperez", tabla: "t", minimo: "1"}]|$.respaldo.conteos[0].minimo
.respaldo.conteos = [{dump: "tallerperez", tabla: "t", minimo: 1.5}]|$.respaldo.conteos[0].minimo
.respaldo.conteos = [{dump: "tallerperez", minimo: 1}]|$.respaldo.conteos[0]
.respaldo.dumps[0].imagen_restauracion = "postgres:17 alpine"|$.respaldo.dumps[0].imagen_restauracion
.respaldo.dumps[0].roles_restauracion = ["Calify-App"]|$.respaldo.dumps[0].roles_restauracion[0]
.datos_personales.categorias = []|$.datos_personales.categorias
.graduacion.aprobacion_cliente.rol = "VALOR-SECRETO@cliente.cl"|$.graduacion.aprobacion_cliente.rol
.graduacion.aprobacion_cliente.rol = "Gerente 12.345.678-5"|$.graduacion.aprobacion_cliente.rol
.graduacion.aprobacion_cliente.referencia = "ACTA-2026-0042"|$.graduacion.aprobacion_cliente.referencia
.graduacion.aprobacion_cliente.referencia = ("sha256:" + ("A" * 64))|$.graduacion.aprobacion_cliente.referencia
.graduacion.aprobacion_cliente.correo = "x"|$.graduacion.aprobacion_cliente
.graduacion.aprobacion_cliente.fecha = "27-11-2026"|$.graduacion.aprobacion_cliente.fecha
.graduacion.aprobacion_cliente.fecha = "2026-02-31T10:00:00-03:00"|$.graduacion.aprobacion_cliente.fecha
.graduacion.aprobacion_cliente.fecha = "2026-02-30T10:00:00-03:00"|$.graduacion.aprobacion_cliente.fecha
del(.graduacion.aprobacion_cliente.rol)|$.graduacion.aprobacion_cliente
.graduacion.otra = 1|$.graduacion
.slugg = "x"|$
CASOS
}

@test "isla-v1: smoke.cmd es un argv sin shell: rechaza intérpretes (también por ruta), env -S y cualquier -c" {
  local v
  # Pasan: el argv del preset y uno con opciones largas y cortas que no son -c.
  for v in '["php", "artisan", "smoke"]' '["php", "artisan", "smoke", "--sin-correo", "-v"]' '["vendor/bin/smoke", "--json"]'; do
    mutar "$FX/isla-comando.yml" ".smoke.cmd = $v" "$BATS_TEST_TMPDIR/ok.json"
    run "$E" isla-v1 "$BATS_TEST_TMPDIR/ok.json"
    [ "$status" -eq 0 ] || { echo "$v → $output"; false; }
  done
  # No pasan: intérpretes en cmd[0] o en cualquier posición, por nombre o por ruta, busybox sh, env -S y -c suelto o
  # agrupado (-ec, -lc), incluso detrás de un ejecutable inocente.
  for v in '["sh", "-c", "id"]' '["bash", "smoke"]' '["dash"]' '["zsh"]' '["ash"]' '["/bin/sh", "x"]' \
    '["/usr/bin/bash", "x"]' '["busybox", "sh", "-c", "id"]' '["env", "-S", "sh -c id"]' '["env", "php"]' \
    '["php", "-c", "x"]' '["php", "-ec", "x"]' '["php", "artisan", "bash"]' '["timeout", "5", "sh"]' \
    '["-c", "id"]' '["--command=id"]' '["php", "--rcfile", "x"]'; do
    mutar "$FX/isla-comando.yml" ".smoke.cmd = $v" "$BATS_TEST_TMPDIR/n.json"
    run "$E" isla-v1 "$BATS_TEST_TMPDIR/n.json"
    [ "$status" -eq 1 ] || { echo "pasó: $v"; false; }
    [[ "$output" == *'$.smoke.cmd['* ]] || { echo "$v → $output"; false; }
  done
}

@test "isla-v1: con datos personales exige base de licitud y plan intermedio o premium (Ley 21.719)" {
  mutar "$FX/isla-comando.yml" 'del(.datos_personales.base_licitud)' "$BATS_TEST_TMPDIR/a.json"
  run "$E" isla-v1 "$BATS_TEST_TMPDIR/a.json"
  [ "$status" -eq 1 ]
  [[ "$output" == *"\$.datos_personales 'base_licitud' is a required property"* ]]
  mutar "$FX/isla-comando.yml" '.respaldo.plan = "basico"' "$BATS_TEST_TMPDIR/b.json"
  run "$E" isla-v1 "$BATS_TEST_TMPDIR/b.json"
  [ "$status" -eq 1 ]
  [[ "$output" == *'$.respaldo.plan no cumple enum'* ]]
  # Sin datos personales, el plan básico vale.
  mutar "$FX/isla-comando.yml" '.respaldo.plan = "basico" | .datos_personales = {tiene: false}' "$BATS_TEST_TMPDIR/c.json"
  run "$E" isla-v1 "$BATS_TEST_TMPDIR/c.json"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  # La condición es la misma de graduar: categorías no vacías, no el flag `tiene`. Con categorías y tiene: false,
  # el plan básico tampoco vale.
  mutar "$FX/isla-comando.yml" '.respaldo.plan = "basico" | .datos_personales = {tiene: false, categorias: ["contacto"]}' \
    "$BATS_TEST_TMPDIR/d.json"
  run "$E" isla-v1 "$BATS_TEST_TMPDIR/d.json"
  [ "$status" -eq 1 ]
  [[ "$output" == *'$.respaldo.plan no cumple enum'* ]]
}

@test "isla-v1: una isla del comando (gestion: comando) exige entidad, canal, cliente, datos_personales, dominios, costo, smoke y respaldo" {
  local campo
  for campo in entidad canal cliente datos_personales dominios costo smoke respaldo; do
    mutar "$FX/isla-comando.yml" "del(.$campo)" "$BATS_TEST_TMPDIR/m.json"
    run "$E" isla-v1 "$BATS_TEST_TMPDIR/m.json"
    [ "$status" -eq 1 ] || { echo "pasó sin $campo"; false; }
    [[ "$output" == *"'$campo' is a required property"* ]]
  done
  # Una isla manual (las migradas) no los necesita.
  mutar "$FX/isla-comando.yml" 'del(.entidad, .canal, .cliente, .datos_personales, .dominios, .costo, .smoke, .gestion)' \
    "$BATS_TEST_TMPDIR/manual.json"
  run "$E" isla-v1 "$BATS_TEST_TMPDIR/manual.json"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "isla-v1: acepta los contratos de los otros carriles (smoke del tablero, conteos y restauración, costo mensual)" {
  # Ejemplo literal del plan desplegar-restauracion («Contrato respaldo.conteos») y del tablero (smoke con compose).
  mutar "$FX/isla-comando.yml" '.respaldo.dumps[0] += {imagen_restauracion: "postgres:17-alpine", roles_restauracion: ["calify_app"]}
    | .respaldo.conteos = [{dump: "tallerperez", tabla: "public.usuarios", minimo: 1},
        {dump: "tallerperez", tabla: "evaluaciones", minimo: 0}]
    | .smoke = {cmd: ["php", "artisan", "smoke", "--sin-correo"], servicio: "app", compose: ["docker-compose.endurecido.yml", "cloudflared.compose.yml"]}
    | .costo = {plan: "premium", extras: [{concepto: "Dominio propio del cliente", mensual: 1500}, {concepto: "Correo", mensual: 0.5}]}
    | .respaldo.dumps[0].imagen_restauracion = "postgres:17-alpine@sha256:" + ("a" * 64)' "$BATS_TEST_TMPDIR/ok.json"
  run "$E" isla-v1 "$BATS_TEST_TMPDIR/ok.json"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "validador: varios archivos, uno inválido → sale 1 y el --json lista cada archivo" {
  mutar "$FX/isla-comando.yml" '.uid = 1' "$BATS_TEST_TMPDIR/malo.json"
  run "$E" --json isla-v1 "$FX/isla-comando.yml" "$BATS_TEST_TMPDIR/malo.json"
  [ "$status" -eq 1 ]
  [ "$(jq -c '[.archivos[] | [.valido, (.errores | map(.ruta) | join(","))]]' <<<"$output")" = '[[true,""],[false,"$.uid"]]' ]
  [ "$(jq -r '.archivos[1].errores[0].mensaje' <<<"$output")" = 'no cumple minimum' ]
}
```

**Verificación.**
- `bash $S/verificar.sh desplegar-comando 1 --rojo 'bats tests/hefesto-esquemas.bats'` (antes de implementar: falla).
- `bash $S/verificar.sh desplegar-comando 1 'bats tests/hefesto-esquemas.bats'` → `1..10` y 10 `ok`.
- `bash $S/verificar.sh desplegar-comando 1 'ruff check --select E,F,W,B --line-length 120 scripts/hefesto-esquema.py'` → `All checks passed!`.

**Aceptación.** Los 10 tests en verde (`smoke.cmd` es argv y rechaza intérpretes y `-c`; `respaldo.conteos` solo admite `tabla`; `fecha` existe en el calendario); portal, control y calify de `vars.yml` (vía `docs/islas-hefesto-ejemplo.yml` y
el fixture) validan sin campos nuevos; ningún mensaje contiene el valor de un campo; `ci.yml` instala jsonschema fijado.

## Tarea 2: contrato `graduacion-v1` (esquema, validador con códigos y fixtures) y `ficha-isla-v1`

**Archivos.** Crear `schemas/graduacion-v1.schema.json`, `schemas/ficha-isla-v1.schema.json`,
`scripts/hefesto-graduacion.py` (ejecutable), `tests/fixtures/graduacion/aprobado.json`,
`tests/fixtures/graduacion/rechazo-commit-e2e.json`, `tests/fixtures/graduacion/rechazo-basico-datos-personales.json`,
`tests/fixtures/graduacion/rechazado.json`, `tests/fixtures/graduacion/aprobado.sha256`,
`tests/fixtures/esquemas/ficha-valida.yml` y
`tests/hefesto-graduacion.bats`. Agregar al final de `tests/hefesto-esquemas.bats` el bloque de abajo.
`tests/fixtures/graduacion/aprobado.json` se escribe con el contenido exacto de abajo: es
`schemas/graduacion/ejemplo-aprobado.json` de hefesto-scaffold
(`/home/cesar/ai-worktrees/hefesto-graduar/schemas/graduacion/ejemplo-aprobado.json`, sin cambios desde `d52a396`)
con las tres cosas acordadas el 29-nov que ese ejemplo todavía no trae: `aprobacion_cliente`, `plan: intermedio`
(declara categorías de datos personales, así que no puede ser básico) y `puertos.health` como objeto
`{puerto, ruta}` (forma de `mvp.json`). **Este plan verifica solo el fixture versionado del repo** (`aprobado.json` y su huella
`tests/fixtures/graduacion/aprobado.sha256`, que se genera con `jq -cS . tests/fixtures/graduacion/aprobado.json |
sha256sum | cut -d' ' -f1 > tests/fixtures/graduacion/aprobado.sha256`). **La compatibilidad real con hefesto-scaffold
queda pendiente del carril graduar-contrato-v1 (dev-2c)**: no hay comparación con el archivo externo, ni condicional. **Ni `ruta_health` ni `health_ruta` aparecen en ningún archivo que cree este plan** (un test lo exige).

**Contrato `scripts/hefesto-graduacion.py <graduacion.json>`** (Python 3, `#!/usr/bin/env python3`, solo stdlib;
raíz = `INFRA_REPO` o el padre de `scripts/`). Es el único lugar donde se decide si un `graduacion.json` sirve para
desplegar; `--proyecto` (plan b) lo llama y no repite estas reglas. En este orden:
1. Archivo inexistente, ilegible o que no es JSON → `error: GRADUACION_ILEGIBLE: no se pudo leer <archivo> como JSON`
   en stderr, sale **1**, sin el texto del parser.
2. `scripts/hefesto-esquema.py graduacion-v1 <archivo>` (subproceso, mismo directorio que este script); si sale ≠ 0,
   reenvía sus líneas a stderr y termina con `error: ESQUEMA_INVALIDO: <archivo> no cumple graduacion-v1`, sale **1**.
3. `estado != "aprobado"` → `error: GRADUACION_NO_APROBADA: estado <estado>` (el estado es un enum, no es dato del
   cliente), sale **1**. El `motivo` del rechazado NO se imprime.
4. `compuerta_e2e.commit != commit` (comparación exacta de strings) → `error: COMPUERTA_COMMIT_DISTINTO: la compuerta
   E2E corrió sobre otro commit`, sale **1**, sin imprimir los hashes.
5. Si no: `GRADUACION_OK <archivo>` en stdout, sale **0**.
Uso incorrecto (sin argumento o más de uno): `uso: hefesto-graduacion.py <graduacion.json>` en stderr, sale **2**.
Nunca imprime un valor del documento salvo `estado`.

**`schemas/graduacion-v1.schema.json`:**

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "urn:hefesto:infra-contabo:graduacion-v1",
  "title": "graduacion/graduacion.json (scaffold graduar → hefesto desplegar)",
  "description": "Contrato compartido con hefesto-scaffold (GraduacionJson::validar, plan graduar-g1). puertos.health tiene la forma de mvp.json ({puerto, ruta}). JSON Schema no compara dos campos: compuerta_e2e.commit == commit lo exige scripts/hefesto-graduacion.py (COMPUERTA_COMMIT_DISTINTO).",
  "type": "object",
  "additionalProperties": false,
  "required": ["version", "entidad", "estado"],
  "properties": {
    "version": {"const": "graduacion/v1"},
    "entidad": {"const": "hefesto"},
    "cliente": {"$ref": "#/$defs/slug"},
    "slug": {"$ref": "#/$defs/slug"},
    "estado": {"enum": ["aprobado", "rechazado"]},
    "motivo": {"type": "string", "minLength": 1, "maxLength": 500},
    "mvp_origen": {
      "type": "object",
      "additionalProperties": false,
      "required": ["repo"],
      "properties": {
        "repo": {"type": "string", "minLength": 1, "maxLength": 300},
        "commit": {"type": ["string", "null"], "pattern": "^[0-9a-f]{40}$", "description": "Commit del MVP de origen. En un rechazado puede faltar o ser null (el MVP no tiene commit); en un aprobado es obligatorio, 40 hex y nunca null."},
        "version": {"type": ["integer", "null"], "minimum": 1, "description": "Versión del mvp.json. Entero ≥ 1 obligatorio si aprobado; un rechazado puede traer null."}
      }
    },
    "commit": {"$ref": "#/$defs/sha1"},
    "imagen": {"type": "string", "pattern": "^ghcr\\.io/buguenocesar92/[a-z0-9][a-z0-9._-]{0,99}$"},
    "puertos": {
      "type": "object",
      "additionalProperties": false,
      "required": ["publico", "admin", "health"],
      "properties": {
        "publico": {"$ref": "#/$defs/puerto"},
        "admin": {"$ref": "#/$defs/puerto"},
        "health": {"$ref": "#/$defs/health"}
      }
    },
    "datos_personales": {
      "type": "object",
      "additionalProperties": false,
      "required": ["categorias"],
      "properties": {
        "categorias": {"type": "array", "uniqueItems": true, "items": {"type": "string", "pattern": "^[a-z][a-z0-9_]{1,39}$"}},
        "base_licitud": {"type": "string", "minLength": 1, "maxLength": 200}
      }
    },
    "plan": {"enum": ["basico", "intermedio", "premium"]},
    "canal": {"enum": ["estable", "adelantado"]},
    "modulos": {
      "type": "array",
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": ["id", "version"],
        "properties": {
          "id": {"type": "string", "pattern": "^[a-z0-9][a-z0-9._/-]{0,99}$"},
          "version": {"type": "string", "minLength": 1, "maxLength": 64}
        }
      }
    },
    "volcado": {
      "type": "object",
      "additionalProperties": false,
      "required": ["sha256", "formato", "motor_origen", "motor_destino", "conteos"],
      "properties": {
        "sha256": {"type": "string", "pattern": "^[0-9a-f]{64}$"},
        "formato": {"enum": ["pg_dump -Fc", "mariadb-dump"]},
        "motor_origen": {"const": "postgres"},
        "motor_destino": {"enum": ["postgres", "mariadb"]},
        "conteos": {
          "type": "object",
          "propertyNames": {"pattern": "^[A-Za-z_][A-Za-z0-9_]{0,63}$"},
          "additionalProperties": {"type": "integer", "minimum": 0}
        }
      }
    },
    "compuerta_e2e": {
      "type": "object",
      "additionalProperties": false,
      "required": ["commit", "resultado"],
      "properties": {
        "commit": {"$ref": "#/$defs/sha1"},
        "resultado": {"enum": ["verde", "rojo"]},
        "suites": {"type": "array", "items": {"type": "string", "pattern": "^[a-z0-9][a-z0-9_-]{0,39}$"}}
      }
    },
    "aprobacion_cliente": {"$ref": "#/$defs/aprobacion_cliente"}
  },
  "allOf": [
    {
      "description": "APROBADO: el único que acepta el despliegue. Solo aquí se exige mvp_origen.version entero ≥ 1 y, con categorías de datos personales (misma condición que graduar: la lista no vacía), plan intermedio o premium (Ley 21.719).",
      "if": {"required": ["estado"], "properties": {"estado": {"const": "aprobado"}}},
      "then": {
        "required": ["cliente", "slug", "mvp_origen", "commit", "imagen", "puertos", "datos_personales", "plan", "canal",
                     "modulos", "volcado", "compuerta_e2e", "aprobacion_cliente"],
        "properties": {
          "compuerta_e2e": {"properties": {"resultado": {"const": "verde"}}},
          "mvp_origen": {"required": ["commit", "version"], "properties": {"commit": {"$ref": "#/$defs/sha1"}, "version": {"type": "integer", "minimum": 1}}}
        },
        "if": {
          "required": ["datos_personales"],
          "properties": {"datos_personales": {"required": ["categorias"], "properties": {"categorias": {"minItems": 1}}}}
        },
        "then": {"properties": {"plan": {"enum": ["intermedio", "premium"]}}}
      }
    },
    {
      "description": "RECHAZADO: informe parcial. Exige su motivo y nada más: acepta plan básico con datos personales y mvp_origen.version null.",
      "if": {"required": ["estado"], "properties": {"estado": {"const": "rechazado"}}},
      "then": {"required": ["motivo"]}
    }
  ],
  "$defs": {
    "slug": {"type": "string", "pattern": "^[a-z0-9][a-z0-9-]{1,62}$"},
    "sha1": {"type": "string", "pattern": "^[0-9a-f]{40}$"},
    "puerto": {"type": "integer", "minimum": 1, "maximum": 65535},
    "health": {
      "description": "Igual que puertos.health de mvp.json (schemas/mvp/v1.schema.json de hefesto-scaffold).",
      "type": "object",
      "additionalProperties": false,
      "required": ["puerto", "ruta"],
      "properties": {
        "puerto": {"$ref": "#/$defs/puerto"},
        "ruta": {"type": "string", "pattern": "^/[A-Za-z0-9._~/-]{0,200}$"}
      }
    },
    "aprobacion_cliente": {
      "description": "Quién del cliente aprobó la graduación, sin datos personales: fecha ISO 8601 con zona, rol (cargo, no nombre) y referencia = sha256 del documento o acta firmada, que vive fuera del repo. El not rechaza correos (@) y RUT (con puntos, o 7-8 dígitos y guion) en rol; referencia ya es estricta.",
      "type": "object",
      "additionalProperties": false,
      "required": ["fecha", "rol", "referencia"],
      "properties": {
        "fecha": {"type": "string", "format": "date-time", "pattern": "^[0-9]{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])T([01][0-9]|2[0-3]):[0-5][0-9]:[0-5][0-9](\\.[0-9]{1,9})?(Z|[+-]([01][0-9]|2[0-3]):[0-5][0-9])$"},
        "rol": {"type": "string", "pattern": "^[^\\u0000-\\u001f\\u007f]{1,80}$", "not": {"$ref": "#/$defs/con_pii"}},
        "referencia": {"type": "string", "pattern": "^sha256:[0-9a-f]{64}$"}
      }
    },
    "con_pii": {"pattern": "@|[0-9]{1,2}(\\.[0-9]{3}){2}-?[0-9Kk]|[0-9]{7,8}-[0-9Kk]"}
  }
}
```

**`schemas/ficha-isla-v1.schema.json`:**

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "urn:hefesto:infra-contabo:ficha-isla-v1",
  "title": "Ficha de isla para stacks que no nacen de hefesto-scaffold (islas/fichas/<slug>.yml)",
  "description": "Caso 2 de hefesto desplegar. En esta etapa solo se valida: el generador de isla desde ficha es un carril posterior.",
  "type": "object",
  "additionalProperties": false,
  "required": ["version", "entidad", "slug", "cliente", "imagen", "compose", "servicios", "puertos", "base",
               "secretos_requeridos", "dumps", "plan", "canal", "datos_personales"],
  "properties": {
    "version": {"const": "ficha-isla/v1"},
    "entidad": {"const": "hefesto"},
    "slug": {"type": "string", "pattern": "^[a-z][a-z0-9]{2,19}$"},
    "cliente": {"type": "string", "pattern": "^[^\\u0000-\\u001f]{1,80}$"},
    "imagen": {"type": "string", "pattern": "^ghcr\\.io/buguenocesar92/[a-z0-9][a-z0-9._-]{0,99}$"},
    "compose": {"type": "string", "pattern": "^(?!/)(?!.*\\.\\.)[A-Za-z0-9._/-]{1,200}\\.ya?ml$"},
    "servicios": {
      "type": "array",
      "minItems": 1,
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": ["nombre", "rol"],
        "properties": {
          "nombre": {"type": "string", "pattern": "^[a-z][a-z0-9_-]{0,62}$"},
          "rol": {"enum": ["web", "admin", "worker", "scheduler", "db", "cache", "otro"]}
        }
      }
    },
    "puertos": {
      "type": "object",
      "additionalProperties": false,
      "required": ["publico", "health"],
      "properties": {
        "publico": {"$ref": "#/$defs/puerto"},
        "admin": {"$ref": "#/$defs/puerto"},
        "health": {
          "type": "object",
          "additionalProperties": false,
          "required": ["puerto", "ruta"],
          "properties": {
            "puerto": {"$ref": "#/$defs/puerto"},
            "ruta": {"type": "string", "pattern": "^/[A-Za-z0-9._~/-]{0,200}$"}
          }
        }
      }
    },
    "base": {
      "type": "object",
      "additionalProperties": false,
      "required": ["motor"],
      "properties": {
        "motor": {"enum": ["postgres", "mariadb", "ninguna"]},
        "servicio": {"type": "string", "pattern": "^[a-z][a-z0-9_-]{0,62}$"}
      },
      "if": {"properties": {"motor": {"enum": ["postgres", "mariadb"]}}},
      "then": {"required": ["servicio"]}
    },
    "secretos_requeridos": {"type": "array", "uniqueItems": true, "items": {"type": "string", "pattern": "^[A-Z][A-Z0-9_]{0,63}$", "not": {"pattern": "^ISLA_"}}},
    "dumps": {
      "type": "array",
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": ["nombre", "contenedor", "motor", "base", "usuario", "variable_clave"],
        "properties": {
          "nombre": {"type": "string", "pattern": "^[a-z][a-z0-9_-]{0,62}$"},
          "contenedor": {"type": "string", "pattern": "^[a-z0-9][a-z0-9_.-]{0,62}$"},
          "motor": {"enum": ["mariadb", "postgres"]},
          "base": {"type": "string", "pattern": "^[A-Za-z_][A-Za-z0-9_]{0,62}$"},
          "usuario": {"type": "string", "pattern": "^[A-Za-z_][A-Za-z0-9_]{0,62}$"},
          "variable_clave": {"type": "string", "pattern": "^(-|[A-Z][A-Z0-9_]{0,63})$"}
        }
      }
    },
    "plan": {"enum": ["basico", "intermedio", "premium"]},
    "canal": {"enum": ["estable", "adelantado"]},
    "datos_personales": {
      "type": "object",
      "additionalProperties": false,
      "required": ["tiene"],
      "properties": {
        "tiene": {"type": "boolean"},
        "categorias": {"type": "array", "uniqueItems": true, "items": {"type": "string", "pattern": "^[a-z][a-z0-9_]{1,39}$"}},
        "base_licitud": {"type": "string", "minLength": 1, "maxLength": 200}
      },
      "if": {"properties": {"tiene": {"const": true}}},
      "then": {"required": ["categorias", "base_licitud"], "properties": {"categorias": {"minItems": 1}}}
    }
  },
  "allOf": [
    {
      "if": {"required": ["datos_personales"], "properties": {"datos_personales": {"required": ["categorias"], "properties": {"categorias": {"minItems": 1}}}}},
      "then": {"properties": {"plan": {"enum": ["intermedio", "premium"]}}}
    },
    {
      "if": {"properties": {"base": {"properties": {"motor": {"enum": ["postgres", "mariadb"]}}}}},
      "then": {"properties": {"dumps": {"minItems": 1}}}
    }
  ],
  "$defs": {
    "puerto": {"type": "integer", "minimum": 1, "maximum": 65535}
  }
}
```

**`tests/fixtures/graduacion/aprobado.json`:**

```json
{
    "version": "graduacion/v1",
    "entidad": "hefesto",
    "cliente": "taller-perez",
    "slug": "taller-perez",
    "estado": "aprobado",
    "mvp_origen": {
        "repo": "/srv/mvps/taller-perez",
        "commit": "0123456789abcdef0123456789abcdef01234567",
        "version": 1
    },
    "commit": "89abcdef0123456789abcdef0123456789abcdef",
    "imagen": "ghcr.io/buguenocesar92/taller-perez",
    "puertos": {
        "publico": 8080,
        "admin": 8081,
        "health": {
            "puerto": 8080,
            "ruta": "/up"
        }
    },
    "datos_personales": {
        "categorias": [
            "identificacion",
            "contacto"
        ],
        "base_licitud": "contrato"
    },
    "plan": "intermedio",
    "canal": "estable",
    "modulos": [
        {
            "id": "login-mfa",
            "version": "1.0.0"
        },
        {
            "id": "arcop",
            "version": "1.0.0"
        }
    ],
    "volcado": {
        "sha256": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08",
        "formato": "pg_dump -Fc",
        "motor_origen": "postgres",
        "motor_destino": "postgres",
        "conteos": {
            "clientes": 3,
            "ordenes": 12
        }
    },
    "compuerta_e2e": {
        "commit": "89abcdef0123456789abcdef0123456789abcdef",
        "resultado": "verde",
        "suites": [
            "api",
            "playwright",
            "aislamiento"
        ]
    },
    "aprobacion_cliente": {
        "fecha": "2026-11-27T15:30:00-03:00",
        "rol": "Gerente de operaciones",
        "referencia": "sha256:5e884898da28047151d0e56f8dc6292773603d0d6aabbdd62a11ef721d1542d8"
    }
}
```

**Los tres rechazos** se escriben con estos comandos, desde la raíz del worktree, y se commitean (son fixtures
versionados; el test exige que cada uno sea exactamente esa transformación de `aprobado.json`, así que regenerarlos
da lo mismo):

```bash
G=tests/fixtures/graduacion
jq --indent 4 '.compuerta_e2e.commit = "fedcba9876543210fedcba9876543210fedcba98"' "$G/aprobado.json" > "$G/rechazo-commit-e2e.json"
jq --indent 4 '.plan = "basico"' "$G/aprobado.json" > "$G/rechazo-basico-datos-personales.json"
jq --indent 4 '{version, entidad, cliente, slug, estado: "rechazado", motivo: "faltan pasos: volcado, compuerta_e2e"}' "$G/aprobado.json" > "$G/rechazado.json"
```

**`tests/fixtures/esquemas/ficha-valida.yml`:**

```yaml
version: ficha-isla/v1
entidad: hefesto
slug: agendanuxt
cliente: Agenda Nuxt SpA
imagen: ghcr.io/buguenocesar92/hefesto-app-agenda
compose: deploy/docker-compose.prod.yml
servicios:
  - {nombre: web, rol: web}
  - {nombre: db, rol: db}
puertos: {publico: 3000, health: {puerto: 3000, ruta: /api/salud}}
base: {motor: postgres, servicio: db}
secretos_requeridos: [DB_PASSWORD, NUXT_SESSION_PASSWORD]
dumps:
  - {nombre: agenda, contenedor: agendanuxt-db, motor: postgres, base: agenda, usuario: agenda,
     variable_clave: POSTGRES_PASSWORD}
plan: basico
canal: estable
datos_personales: {tiene: false}
```

**Bloque que se agrega a `tests/hefesto-esquemas.bats`:**

```bash
# --- tarea 2: graduacion-v1 (contrato con scaffold graduar) y ficha-isla-v1 (caso 2, sin generador) ---------------

FG="$RAIZ/tests/fixtures/graduacion"

@test "esquemas: graduacion-v1 y ficha-isla-v1 son JSON Schema 2020-12 válidos y con \$id propio" {
  local n
  for n in graduacion-v1 ficha-isla-v1; do
    run esquema_bien_formado "$n"
    [ "$status" -eq 0 ] || { echo "$n: $output"; false; }
  done
}

@test "graduacion-v1: el válido de graduar pasa; un rechazado mínimo con motivo también" {
  run "$E" graduacion-v1 "$FG/aprobado.json"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  jq -n '{version: "graduacion/v1", entidad: "hefesto", cliente: "taller-perez", slug: "taller-perez",
    estado: "rechazado", motivo: "faltan pasos: volcado, compuerta_e2e"}' > "$BATS_TEST_TMPDIR/r.json"
  run "$E" graduacion-v1 "$BATS_TEST_TMPDIR/r.json"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  # Rechazado sin motivo, no.
  jq 'del(.motivo)' "$BATS_TEST_TMPDIR/r.json" > "$BATS_TEST_TMPDIR/r2.json"
  run "$E" graduacion-v1 "$BATS_TEST_TMPDIR/r2.json"
  [ "$status" -eq 1 ]
  [[ "$output" == *"'motivo' is a required property"* ]]
}

@test "graduacion-v1: las mutaciones de GraduacionJson::validar (graduar-g1) fallan nombrando el campo" {
  local expr ruta
  while IFS='|' read -r expr ruta; do
    mutar "$FG/aprobado.json" "$expr" "$BATS_TEST_TMPDIR/m.json"
    run "$E" graduacion-v1 "$BATS_TEST_TMPDIR/m.json"
    [ "$status" -eq 1 ] || { echo "pasó: $expr"; false; }
    [[ "$output" == *" $ruta "* ]] || { echo "$expr → $output"; false; }
  done <<'CASOS'
.entidad = "muni"|$.entidad
.version = "graduacion/v2"|$.version
.slug = "Taller_Perez"|$.slug
.slug = "-taller-perez"|$.slug
.slug = "a"|$.slug
.slug = ("a" * 64)|$.slug
.cliente = "-taller"|$.cliente
.cliente = "taller perez"|$.cliente
.estado = "pendiente"|$.estado
.commit = "abc"|$.commit
.mvp_origen.commit = "abc"|$.mvp_origen.commit
.mvp_origen.commit = null|$.mvp_origen.commit
.mvp_origen.commit = ("A" * 40)|$.mvp_origen.commit
del(.mvp_origen.commit)|$.mvp_origen
del(.mvp_origen)|$
.mvp_origen.version = true|$.mvp_origen.version
.mvp_origen.version = -1|$.mvp_origen.version
.mvp_origen.version = 0|$.mvp_origen.version
.mvp_origen.version = 1.5|$.mvp_origen.version
.mvp_origen.version = "1.0.0"|$.mvp_origen.version
.mvp_origen.version = null|$.mvp_origen.version
del(.mvp_origen.version)|$.mvp_origen
.plan = "basico"|$.plan
del(.cliente)|$
del(.slug)|$
.volcado.sha256 = "abc"|$.volcado.sha256
.plan = "gratis"|$.plan
.canal = "beta"|$.canal
.puertos.health = 8080|$.puertos.health
.puertos.health.puerto = 0|$.puertos.health.puerto
.puertos.health.ruta = "up"|$.puertos.health.ruta
del(.puertos.health.ruta)|$.puertos.health
.puertos.health.extra = 1|$.puertos.health
.puertos.extra = "/up"|$.puertos
.compuerta_e2e.extra = 1|$.compuerta_e2e
.imagen = "docker.io/x"|$.imagen
.volcado.conteos.tabla = -1|$.volcado.conteos.tabla
.volcado.formato = "csv"|$.volcado.formato
.volcado.motor_origen = "mariadb"|$.volcado.motor_origen
.volcado.motor_destino = "sqlite"|$.volcado.motor_destino
.compuerta_e2e.resultado = "rojo"|$.compuerta_e2e.resultado
.modulos = [{id: "arcop"}]|$.modulos[0]
.datos_personales.categorias = "salud"|$.datos_personales.categorias
del(.aprobacion_cliente)|$
del(.aprobacion_cliente.fecha)|$.aprobacion_cliente
.aprobacion_cliente.fecha = "2026-11-27"|$.aprobacion_cliente.fecha
.aprobacion_cliente.fecha = "2026-13-27T15:30:00Z"|$.aprobacion_cliente.fecha
.aprobacion_cliente.fecha = "2026-11-27T15:30:00"|$.aprobacion_cliente.fecha
.aprobacion_cliente.fecha = "2026-02-31T10:00:00-03:00"|$.aprobacion_cliente.fecha
.aprobacion_cliente.fecha = "2026-02-30T10:00:00-03:00"|$.aprobacion_cliente.fecha
.aprobacion_cliente.fecha = "2026-02-29T10:00:00Z"|$.aprobacion_cliente.fecha
.aprobacion_cliente.fecha = "2026-04-31T10:00:00Z"|$.aprobacion_cliente.fecha
.aprobacion_cliente.rol = ""|$.aprobacion_cliente.rol
.aprobacion_cliente.rol = "ana.perez@cliente.cl"|$.aprobacion_cliente.rol
.aprobacion_cliente.rol = "Gerente, RUT 12.345.678-5"|$.aprobacion_cliente.rol
.aprobacion_cliente.rol = "Gerente 12345678-K"|$.aprobacion_cliente.rol
.aprobacion_cliente.referencia = "ACTA-2026-0042"|$.aprobacion_cliente.referencia
.aprobacion_cliente.referencia = "sha256:abc"|$.aprobacion_cliente.referencia
.aprobacion_cliente.referencia = ("sha256:" + ("G" * 64))|$.aprobacion_cliente.referencia
.aprobacion_cliente.referencia = ("a" * 64)|$.aprobacion_cliente.referencia
.aprobacion_cliente.nombre = "Ana"|$.aprobacion_cliente
.aprobacion_cliente = "si"|$.aprobacion_cliente
del(.volcado)|$
del(.compuerta_e2e)|$
del(.volcado.conteos)|$.volcado
del(.compuerta_e2e.commit)|$.compuerta_e2e
.extra = 1|$
CASOS
}

@test "graduacion-v1: caso aprobado: version entero ≥ 1 y, con categorías de datos personales, plan intermedio o premium" {
  local v
  # Pasa: el fixture (categorías + intermedio), premium, y básico solo si la lista de categorías está vacía.
  for v in '.' '.plan = "premium"' '.plan = "basico" | .datos_personales = {categorias: []}' '.mvp_origen.version = 7'; do
    mutar "$FG/aprobado.json" "$v" "$BATS_TEST_TMPDIR/a.json"
    run "$E" graduacion-v1 "$BATS_TEST_TMPDIR/a.json"
    [ "$status" -eq 0 ] || { echo "$v → $output"; false; }
  done
  # No pasa: básico con categorías (la condición es la lista no vacía, no un flag).
  mutar "$FG/aprobado.json" '.plan = "basico"' "$BATS_TEST_TMPDIR/a.json"
  run "$E" graduacion-v1 "$BATS_TEST_TMPDIR/a.json"
  [ "$status" -eq 1 ]
  [[ "$output" == *'$.plan no cumple enum'* ]]
  # No pasa: version null, 0, texto o ausente.
  for v in '.mvp_origen.version = null' '.mvp_origen.version = 0' '.mvp_origen.version = "1"' 'del(.mvp_origen.version)'; do
    mutar "$FG/aprobado.json" "$v" "$BATS_TEST_TMPDIR/a.json"
    run "$E" graduacion-v1 "$BATS_TEST_TMPDIR/a.json"
    [ "$status" -eq 1 ] || { echo "pasó: $v"; false; }
    [[ "$output" == *'$.mvp_origen'* ]] || { echo "$v → $output"; false; }
  done
}

@test "graduacion-v1: caso rechazado: solo exige motivo; acepta plan básico con datos personales y version null" {
  # El mínimo de graduar: sin cliente ni slug.
  jq -n '{version: "graduacion/v1", entidad: "hefesto", estado: "rechazado", motivo: "faltan pasos: volcado"}' \
    > "$BATS_TEST_TMPDIR/r.json"
  run "$E" graduacion-v1 "$BATS_TEST_TMPDIR/r.json"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  # Parcial: plan básico con categorías, version null, sin volcado, sin compuerta y sin aprobación del cliente.
  mutar "$FG/aprobado.json" '.estado = "rechazado" | .motivo = "la compuerta E2E salió roja" | .plan = "basico"
    | .mvp_origen.version = null | del(.volcado, .compuerta_e2e, .aprobacion_cliente)' "$BATS_TEST_TMPDIR/r.json"
  run "$E" graduacion-v1 "$BATS_TEST_TMPDIR/r.json"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  # Lo que sí exige: el motivo; y lo que venga tiene que tener su forma (entidad, version de mvp no negativa).
  local expr ruta
  while IFS='|' read -r expr ruta; do
    jq "$expr" "$BATS_TEST_TMPDIR/r.json" > "$BATS_TEST_TMPDIR/r2.json"
    run "$E" graduacion-v1 "$BATS_TEST_TMPDIR/r2.json"
    [ "$status" -eq 1 ] || { echo "pasó: $expr"; false; }
    [[ "$output" == *" $ruta "* ]] || { echo "$expr → $output"; false; }
  done <<'CASOS'
del(.motivo)|$
.motivo = ""|$.motivo
.entidad = "muni"|$.entidad
.mvp_origen.version = 0|$.mvp_origen.version
.mvp_origen.version = "1"|$.mvp_origen.version
.plan = "gratis"|$.plan
CASOS
}

@test "graduacion-v1: mvp_origen.commit null pasa en un rechazado y se rechaza en un aprobado; slug y cliente con su patrón" {
  # Rechazado: «el MVP no tiene commit» es un caso válido (igual que el esquema de graduar). También ausente o 40 hex.
  jq -n '{version: "graduacion/v1", entidad: "hefesto", cliente: "taller-perez", slug: "taller-perez",
    estado: "rechazado", motivo: "el MVP no está en git",
    mvp_origen: {repo: "/srv/mvps/taller-perez", commit: null, version: 1}}' > "$BATS_TEST_TMPDIR/r.json"
  run "$E" graduacion-v1 "$BATS_TEST_TMPDIR/r.json"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  jq '.mvp_origen.commit = ("0" * 40)' "$BATS_TEST_TMPDIR/r.json" > "$BATS_TEST_TMPDIR/r2.json"
  run "$E" graduacion-v1 "$BATS_TEST_TMPDIR/r2.json"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  jq 'del(.mvp_origen.commit)' "$BATS_TEST_TMPDIR/r.json" > "$BATS_TEST_TMPDIR/r3.json"
  run "$E" graduacion-v1 "$BATS_TEST_TMPDIR/r3.json"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  # Ni en un rechazado vale algo que no sea null o 40 hex.
  jq '.mvp_origen.commit = "abc"' "$BATS_TEST_TMPDIR/r.json" > "$BATS_TEST_TMPDIR/r4.json"
  run "$E" graduacion-v1 "$BATS_TEST_TMPDIR/r4.json"
  [ "$status" -eq 1 ]
  [[ "$output" == *'$.mvp_origen.commit no cumple'* ]]
  # Aprobado: 40 hex y nunca null (ni ausente).
  mutar "$FG/aprobado.json" '.mvp_origen.commit = null' "$BATS_TEST_TMPDIR/a.json"
  run "$E" graduacion-v1 "$BATS_TEST_TMPDIR/a.json"
  [ "$status" -eq 1 ]
  [[ "$output" == *'$.mvp_origen.commit no cumple type'* ]]
  mutar "$FG/aprobado.json" 'del(.mvp_origen.commit)' "$BATS_TEST_TMPDIR/a.json"
  run "$E" graduacion-v1 "$BATS_TEST_TMPDIR/a.json"
  [ "$status" -eq 1 ]
  [[ "$output" == *"\$.mvp_origen 'commit' is a required property"* ]]
  # El patrón de slug y cliente de mvp.json y graduacion.json (^[a-z0-9][a-z0-9-]{1,62}$): con guiones, con dígito
  # inicial, de 2 y de 63.
  local v
  for v in '.slug = "3d-taller-perez-2"' '.slug = "a1"' '.slug = ("a" * 63)' '.cliente = "taller-perez-spa"'; do
    mutar "$FG/aprobado.json" "$v" "$BATS_TEST_TMPDIR/v.json"
    run "$E" graduacion-v1 "$BATS_TEST_TMPDIR/v.json"
    [ "$status" -eq 0 ] || { echo "$v → $output"; false; }
  done
}

@test "graduacion-v1: aprobacion_cliente (fecha ISO 8601, rol sin PII, referencia sha256) es obligatoria si aprobado" {
  # Positivo: el válido la trae; también con Z, con fracción de segundo y con un rol con números que no son un RUT.
  local v
  for v in '.' '.aprobacion_cliente.fecha = "2026-11-27T18:30:00Z"' '.aprobacion_cliente.fecha = "2026-11-27T15:30:00.123-03:00"' \
    '.aprobacion_cliente.fecha = "2028-02-29T10:00:00-03:00"' \
    '.aprobacion_cliente.rol = "Jefa de sucursal 2 (turno 24/7)"' '.aprobacion_cliente.referencia = ("sha256:" + ("0" * 64))'; do
    mutar "$FG/aprobado.json" "$v" "$BATS_TEST_TMPDIR/a.json"
    run "$E" graduacion-v1 "$BATS_TEST_TMPDIR/a.json"
    [ "$status" -eq 0 ] || { echo "$v → $output"; false; }
  done
  # Un rechazado no la necesita.
  jq -n '{version: "graduacion/v1", entidad: "hefesto", cliente: "taller-perez", slug: "taller-perez",
    estado: "rechazado", motivo: "el cliente no aprobó"}' > "$BATS_TEST_TMPDIR/r.json"
  run "$E" graduacion-v1 "$BATS_TEST_TMPDIR/r.json"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  # Negativo: aprobado sin ella; y un correo o un RUT en rol se rechazan sin repetir el dato en la salida.
  mutar "$FG/aprobado.json" 'del(.aprobacion_cliente)' "$BATS_TEST_TMPDIR/n.json"
  run "$E" graduacion-v1 "$BATS_TEST_TMPDIR/n.json"
  [ "$status" -eq 1 ]
  [[ "$output" == *"'aprobacion_cliente' is a required property"* ]]
  for v in 'ana.perez@cliente.cl' 'Gerente 12.345.678-5' '9876543-2'; do
    mutar "$FG/aprobado.json" ".aprobacion_cliente.rol = \"$v\"" "$BATS_TEST_TMPDIR/n.json"
    run "$E" graduacion-v1 "$BATS_TEST_TMPDIR/n.json"
    [ "$status" -eq 1 ] || { echo "pasó: $v"; false; }
    [[ "$output" == *'$.aprobacion_cliente.rol no cumple not'* ]] || { echo "$output"; false; }
    [[ "$output" != *"$v"* ]]
  done
}

@test "graduacion-v1: compuerta_e2e.commit distinto de commit pasa el esquema (lo rechaza el comando, no JSON Schema)" {
  mutar "$FG/aprobado.json" '.compuerta_e2e.commit = ("f" * 40)' "$BATS_TEST_TMPDIR/m.json"
  run "$E" graduacion-v1 "$BATS_TEST_TMPDIR/m.json"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  grep -qF 'compuerta_e2e.commit == commit' "$RAIZ/schemas/graduacion-v1.schema.json"
}

@test "graduacion-v1: el fixture versionado del contrato (tests/fixtures/graduacion/aprobado.json) pasa y no cambió" {
  # Solo el fixture de ESTE repo: la compatibilidad real con hefesto-scaffold queda pendiente del carril
  # graduar-contrato-v1 (dev-2c). Si el contrato cambia, cambia este sha256 a propósito, en el mismo commit.
  [ "$(jq -cS . "$FG/aprobado.json" | sha256sum | cut -d' ' -f1)" = "$(cat "$FG/aprobado.sha256")" ]
  run "$E" graduacion-v1 "$FG/aprobado.json"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "$(jq -c '[.puertos.health, (.compuerta_e2e | keys)]' "$FG/aprobado.json")" = '[{"puerto":8080,"ruta":"/up"},["commit","resultado","suites"]]' ]
}

@test "ficha-isla-v1: la ficha válida pasa y cada regla rechaza su caso" {
  run "$E" ficha-isla-v1 "$FX/ficha-valida.yml"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  local expr ruta
  while IFS='|' read -r expr ruta; do
    mutar "$FX/ficha-valida.yml" "$expr" "$BATS_TEST_TMPDIR/m.json"
    run "$E" ficha-isla-v1 "$BATS_TEST_TMPDIR/m.json"
    [ "$status" -eq 1 ] || { echo "pasó: $expr"; false; }
    [[ "$output" == *" $ruta "* ]] || { echo "$expr → $output"; false; }
  done <<'CASOS'
.version = "ficha-isla/v2"|$.version
.entidad = "muni"|$.entidad
.slug = "agenda-nuxt"|$.slug
.imagen = "docker.io/library/nginx"|$.imagen
.compose = "../fuera.yml"|$.compose
.compose = "/etc/compose.yml"|$.compose
.compose = "deploy/compose.txt"|$.compose
.servicios = []|$.servicios
.servicios[0].rol = "proxy"|$.servicios[0].rol
.puertos.publico = 70000|$.puertos.publico
del(.puertos.health)|$.puertos
.puertos.health = 3000|$.puertos.health
.puertos.health.ruta = "salud"|$.puertos.health.ruta
del(.puertos.health.puerto)|$.puertos.health
.puertos.extra = "/salud"|$.puertos
.base = {motor: "postgres"}|$.base
.base.motor = "sqlite"|$.base.motor
.secretos_requeridos += ["ISLA_PUERTO"]|$.secretos_requeridos[2]
.dumps = []|$.dumps
.datos_personales = {tiene: true, categorias: ["salud"], base_licitud: "consentimiento"}|$.plan
.datos_personales = {tiene: true}|$.datos_personales
.extra = 1|$
CASOS
}

@test "ficha-isla-v1: una ficha sin base no necesita dumps" {
  mutar "$FX/ficha-valida.yml" '.base = {motor: "ninguna"} | .dumps = [] | .servicios = [{nombre: "web", rol: "web"}]' \
    "$BATS_TEST_TMPDIR/sin-base.json"
  run "$E" ficha-isla-v1 "$BATS_TEST_TMPDIR/sin-base.json"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}
```

**Test `tests/hefesto-graduacion.bats`** (archivo nuevo):

```bash
#!/usr/bin/env bats
# Contrato graduacion.json (plan desplegar-comando, tarea 2): scripts/hefesto-graduacion.py decide si un graduacion.json
# sirve para desplegar. Los cuatro fixtures de tests/fixtures/graduacion/ son el contrato acordado con graduar
# (hefesto-scaffold): el aprobado pasa y cada rechazo falla con su código. --proyecto (plan desplegar-comando-b) usa
# este mismo validador.
bats_require_minimum_version 1.5.0
load ayudante

V="$RAIZ/scripts/hefesto-graduacion.py"
FG="$RAIZ/tests/fixtures/graduacion"

@test "graduacion: el aprobado pasa (GRADUACION_OK) y no imprime nada en stderr" {
  run --separate-stderr "$V" "$FG/aprobado.json"
  [ "$status" -eq 0 ] || { echo "$output $stderr"; false; }
  [ "$output" = "GRADUACION_OK $FG/aprobado.json" ]
  [ -z "$stderr" ]
}

@test "graduacion: cada fixture de rechazo falla con su código y sale 1" {
  local f codigo
  while read -r f codigo; do
    run --separate-stderr "$V" "$FG/$f.json"
    [ "$status" -eq 1 ] || { echo "$f salió $status"; false; }
    [ -z "$output" ]
    [[ "$stderr" == *"error: $codigo: "* ]] || { echo "$f → $stderr"; false; }
  done <<'CASOS'
rechazo-commit-e2e COMPUERTA_COMMIT_DISTINTO
rechazo-basico-datos-personales ESQUEMA_INVALIDO
rechazado GRADUACION_NO_APROBADA
CASOS
}

@test "graduacion: los rechazos son exactamente su transformación de aprobado.json (fixtures reproducibles)" {
  [ "$(jq -cS '.compuerta_e2e.commit = "fedcba9876543210fedcba9876543210fedcba98"' "$FG/aprobado.json")" = \
    "$(jq -cS . "$FG/rechazo-commit-e2e.json")" ]
  [ "$(jq -cS '.plan = "basico"' "$FG/aprobado.json")" = "$(jq -cS . "$FG/rechazo-basico-datos-personales.json")" ]
  [ "$(jq -cS '{version, entidad, cliente, slug, estado: "rechazado", motivo: "faltan pasos: volcado, compuerta_e2e"}' \
    "$FG/aprobado.json")" = "$(jq -cS . "$FG/rechazado.json")" ]
  # Y el esquema solo, sin el validador: el rechazo por commit y el rechazado pasan graduacion-v1 (sus reglas no son
  # de JSON Schema); el básico con datos personales no.
  run "$RAIZ/scripts/hefesto-esquema.py" graduacion-v1 "$FG/rechazo-commit-e2e.json" "$FG/rechazado.json"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  run "$RAIZ/scripts/hefesto-esquema.py" graduacion-v1 "$FG/rechazo-basico-datos-personales.json"
  [ "$status" -eq 1 ]
  [[ "$output" == *'$.plan no cumple enum'* ]]
}

@test "graduacion: el esquema inválido reenvía las líneas del validador a stderr, sin valores del documento" {
  run --separate-stderr "$V" "$FG/rechazo-basico-datos-personales.json"
  [ "$status" -eq 1 ]
  [[ "$stderr" == *'ESQUEMA_INVALIDO graduacion-v1 '*'$.plan no cumple enum'* ]]
  [[ "$stderr" == *"error: ESQUEMA_INVALIDO: "* ]]
  [[ "$stderr" != *identificacion* && "$stderr" != *taller-perez/* ]]
}

@test "graduacion: los mensajes no filtran hashes ni el motivo del rechazado" {
  run --separate-stderr "$V" "$FG/rechazo-commit-e2e.json"
  [[ "$stderr" != *fedcba98* && "$stderr" != *89abcdef* ]]
  run --separate-stderr "$V" "$FG/rechazado.json"
  [[ "$stderr" == *"estado rechazado"* ]]
  [[ "$stderr" != *"faltan pasos"* ]]
}

@test "graduacion: inexistente, ilegible o JSON mal formado → GRADUACION_ILEGIBLE (1); uso incorrecto → 2" {
  local d="$BATS_TEST_TMPDIR"
  run --separate-stderr "$V" "$d/no-existe.json"
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"error: GRADUACION_ILEGIBLE: "* ]]
  printf '{"version": "graduacion/v1", "estado": ' > "$d/roto.json"
  run --separate-stderr "$V" "$d/roto.json"
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"error: GRADUACION_ILEGIBLE: "* ]]
  [[ "$stderr" != *Expecting* && "$stderr" != *"line 1"* ]]
  cp "$FG/aprobado.json" "$d/sin-permiso.json"
  chmod 000 "$d/sin-permiso.json"
  if [ -r "$d/sin-permiso.json" ]; then skip "corre como root: chmod 000 no quita la lectura"; fi
  run --separate-stderr "$V" "$d/sin-permiso.json"
  [ "$status" -eq 1 ]
  [[ "$stderr" == *"error: GRADUACION_ILEGIBLE: "* ]]
  run --separate-stderr "$V"
  [ "$status" -eq 2 ]
  [[ "$stderr" == *"uso: hefesto-graduacion.py"* ]]
  run --separate-stderr "$V" "$FG/aprobado.json" "$FG/rechazado.json"
  [ "$status" -eq 2 ]
}

@test "graduacion: la ruta del health vive solo en puertos.health.ruta (ningún nombre viejo en esquemas, tests ni scripts)" {
  # El patrón se arma por partes para que este mismo archivo no lo contenga.
  # bin/ e islas/ los crea la tarea 3: se miran solo los directorios que ya existen (grep -r sobre uno inexistente
  # sale 2, no 1).
  local a=ruta b=health d dirs=()
  for d in schemas tests scripts bin islas; do [ -d "$RAIZ/$d" ] && dirs+=("$RAIZ/$d"); done
  run grep -rlE "${a}_${b}|${b}_${a}" "${dirs[@]}"
  [ "$status" -eq 1 ] || { echo "$output"; false; }
  # health tiene la forma de mvp.json en los dos esquemas que lo declaran.
  [ "$(jq -c '.["$defs"].health.required' "$RAIZ/schemas/graduacion-v1.schema.json")" = '["puerto","ruta"]' ]
  [ "$(jq -c '.properties.puertos.properties.health.required' "$RAIZ/schemas/ficha-isla-v1.schema.json")" = '["puerto","ruta"]' ]
  [ "$(jq -c '.properties.compuerta_e2e.properties | keys' "$RAIZ/schemas/graduacion-v1.schema.json")" = '["commit","resultado","suites"]' ]
  [ "$(jq -c '.properties.compuerta_e2e.required' "$RAIZ/schemas/graduacion-v1.schema.json")" = '["commit","resultado"]' ]
}
```

**Verificación.**
- `bash $S/verificar.sh desplegar-comando 2 --rojo 'bats tests/hefesto-esquemas.bats tests/hefesto-graduacion.bats'`
- `bash $S/verificar.sh desplegar-comando 2 'bats tests/hefesto-esquemas.bats tests/hefesto-graduacion.bats'`
  → `1..28`, todos `ok` (21 de hefesto-esquemas + 7 de hefesto-graduacion; el de permisos puede salir `skip` solo
  si corre como root).
- `bash $S/verificar.sh desplegar-comando 2 'ruff check --select E,F,W,B --line-length 120 scripts/hefesto-graduacion.py'`
  → código 0.

**Aceptación.** 28 en verde; `aprobado.json` pasa y `rechazo-commit-e2e`, `rechazo-basico-datos-personales` y
`rechazado` fallan con `COMPUERTA_COMMIT_DISTINTO`, `ESQUEMA_INVALIDO` y `GRADUACION_NO_APROBADA`; JSON mal formado,
inexistente o ilegible sale `GRADUACION_ILEGIBLE` sin el texto del parser; `puertos.health` es `{puerto, ruta}` en
graduacion-v1 y ficha-isla-v1 y `compuerta_e2e` es `{commit, resultado, suites}`; un `aprobado` exige `mvp_origen.version` entero ≥ 1 y, con categorías de datos
personales, plan intermedio o premium; un `rechazado` solo exige `motivo` y acepta plan básico y `version: null`; `aprobacion_cliente` obligatoria en un aprobado, sin claves extra, `referencia`
`^sha256:[0-9a-f]{64}$` y `rol` sin correos ni RUT (y el dato rechazado no aparece en la salida); el esquema de graduación acepta el fixture versionado `aprobado.json` (huella fija) y el
rechazado mínimo y rechaza cada mutación del validador de graduar (la compatibilidad con el `ejemplo-aprobado.json`
real de hefesto-scaffold NO se afirma aquí: queda para graduar-contrato-v1, dev-2c); `mvp_origen.commit` nunca es `null`; `compuerta_e2e.commit` distinto pasa el esquema (lo frena `hefesto-graduacion.py`) y el
`description` del esquema lo dice; la ficha rechaza `compose` fuera del repo o absoluto y `ISLA_*` en secretos.

## Tarea 3: migración a `islas/*.yml`, armado de `islas_lista`, registro de asignaciones y `make islas-validar`

**Archivos.** Crear `islas/portal.yml`, `islas/control.yml`, `islas/calify.yml`, `islas/_asignaciones.yml`,
`islas/_presets.yml`, `group_vars/contabo/islas.yml`, `scripts/hefesto-islas-lista.py` (ejecutable), `bin/hefesto`
(ejecutable), `tests/hefesto-islas.bats`, `tests/fixtures/esquemas/secretos-prueba.json`,
`tests/fixtures/migracion/islas-lista-a318168.json` y `tests/fixtures/migracion/barrido-antes.txt`. Modificar
`group_vars/contabo/vars.yml` (quitar `islas_lista`), `tests/ayudante.bash` (agregar `vars_contabo` al final),
`Makefile`, y los 8 tests que leen las islas de Contabo (Diagnóstico, «Barrido completo»).

**Pasos de la migración (mecánicos, con las herramientas de uso único ya dejadas en
`.superpowers/minimax/desplegar-comando/herramientas/`, que no se commitean). Se hacen en este orden y ANTES de
tocar vars.yml se fijan las dos fotos de la base:**
0. **Fotos de `a318168` (versionadas, reproducibles con `git`).**
   - `python3 -I .superpowers/minimax/desplegar-comando/herramientas/generar-fixture-migracion.py` → escribe
     `tests/fixtures/migracion/islas-lista-a318168.json` (la `islas_lista` de `git show a318168:group_vars/contabo/vars.yml`,
     JSON con sangría 2) e imprime exactamente
     `FIXTURE_MIGRACION 3 d32d6da5c72ff9314c574c42eee901a9b831ceb52a4df2294fc4d7838ce714cb`. Otro sha256 = parar y
     anotarlo: la base no es la que midió el arquitecto.
   - **Barrido «antes»:** `git grep -l -e islas_lista -e group_vars/contabo/vars.yml a318168 -- 'tests/*.bats' |
     sed 's|^a318168:tests/||' | LC_ALL=C sort > tests/fixtures/migracion/barrido-antes.txt` → 27 líneas (los
     nombres del Diagnóstico). Registrar también el barrido sobre el árbol de trabajo, que todavía no cambió:
     `bash $S/verificar.sh desplegar-comando 3 'diff <(cd tests && grep -l "islas_lista\|group_vars/contabo/vars.yml" -- *.bats | grep -v "^hefesto-" | LC_ALL=C sort) tests/fixtures/migracion/barrido-antes.txt'`
     → sin salida, código 0. **Este comando se registra una sola vez, antes del paso 1**: después de migrar,
     `firewall-cloudflare.bats` deja de nombrar vars.yml y sale de la lista (comprobado por el arquitecto), y lo que
     se exige desde ahí lo fija el test «barrido: …» de abajo. Si da distinto antes de migrar, parar y anotarlo.
1. `mkdir -p islas && python3 -I .superpowers/minimax/desplegar-comando/herramientas/partir-islas.py` → escribe los
   tres `islas/<slug>.yml` con sus comentarios (cada entrada sin el `- ` y sin 4 espacios de sangría; los comentarios
   a 2 espacios que preceden a una entrada pasan a su cabecera). Imprime `islas: portal control calify | …`.
2. `python3 -I .superpowers/minimax/desplegar-comando/herramientas/quitar-lista.py` → reemplaza el bloque por dos
   líneas de comentario que apuntan a `islas/<slug>.yml` y conserva las notas de Lead Finder y Hermes.
3. `bash .superpowers/minimax/desplegar-comando/herramientas/migrar-tests.sh .` → cambia en los 7 tests
   `"$RAIZ/group_vars/contabo/vars.yml"` por `"$(vars_contabo)"` (y la forma `-e "@…"`), arregla el bucle de ClamAV de
   `islas.bats:642-644`, los tres comentarios que nombraban la fuente vieja y los tres reemplazos exactos de
   `multi-servidor.bats` (el octavo). Debe terminar imprimiendo `SIN_REFERENCIAS_VIEJAS` y `BARRIDO_OK` (probado por
   el arquitecto el 29-nov sobre un extracto de `a318168`: código 0 y las dos líneas).
4. No editar a mano el contenido de las islas: los tests «migración: …» comparan contra `a318168`.

**`group_vars/contabo/islas.yml`** (fragmento exacto; probado con ansible-core 2.21.6: `query('file', *lista)` devuelve
el contenido de cada archivo y `[]` si no hay ninguno):

```yaml
# islas_lista de Contabo: se arma desde islas/<slug>.yml (un archivo por isla, esquema schemas/isla-v1.schema.json),
# ordenada por uid. Los archivos que empiezan con «_» (asignaciones, presets) no son islas. Lo escribe
# `bin/hefesto desplegar` (gestion: comando) o se edita a mano (gestion: manual, como portal, control y calify).
# `bin/hefesto islas-lista` imprime la misma lista en JSON (tests/hefesto-islas.bats exige que coincidan).
islas_dir: "{{ playbook_dir }}/../islas"
islas_lista: >-
  {{ query('ansible.builtin.file', *(query('ansible.builtin.fileglob', islas_dir ~ '/*.yml')
     | reject('search', '/_[^/]*$') | sort))
     | map('from_yaml') | sort(attribute='uid') }}
```

**`scripts/hefesto-islas-lista.py`.** Contrato: imprime en una línea el JSON de `islas/*.yml` sin los que empiezan con
`_`, con `yaml.safe_load` (el mismo parser que `from_yaml` de Ansible), ordenado por `uid`; raíz = `INFRA_REPO` o el
padre de `scripts/`. Sale 1 con `error: ISLA_NOMBRE_DISTINTO: islas/<archivo> no declara slug: <nombre>` si el
`slug` no es el nombre del archivo, o `error: UID_REPETIDO: …` si dos comparten uid; sin islas imprime `[]`.

**`bin/hefesto`** (bash, `set -euo pipefail`). Contrato: `hefesto <sub> [args…]`; `<sub>` tiene que cumplir
`^[a-z][a-z-]{1,30}$` y no ser `doctor` (ese script es de `make doctor`); ejecuta con `exec` el primero que exista y
sea ejecutable de `scripts/hefesto-<sub>.sh` o `scripts/hefesto-<sub>.py`; raíz = `INFRA_REPO` o el padre de `bin/`.
Sin subcomando, inválido o inexistente: sale 2 con `uso: hefesto <subcomando> [argumentos…]` y la línea
`subcomandos: <lista de los scripts hefesto-* menos doctor>` en stderr. **Contrato para otros carriles:** un
subcomando nuevo es un `scripts/hefesto-<sub>.sh` ejecutable; no se toca `bin/hefesto`.

**`islas/_asignaciones.yml`:**

```yaml
# Registro de uid, subred y puertos de cada isla de Contabo. Lo escribe `bin/hefesto asignar` (y `desplegar`): el
# próximo valor libre es el mayor ya usado + 1, saltando los reservados, y NUNCA se reutiliza uno (una isla retirada
# conserva su fila). Rangos del rol islas (roles/islas/defaults/main.yml): uid 2100-2199, puertos 18000-18999,
# subred 10.210.<n>.0/24.
version: 1
reservados:
  # Usuarios de Hermes (roles/islas-hermes/defaults/main.yml: puente, agente y gh): no son islas de islas_lista.
  uid: [2104, 2105, 2106]
  # Diagnóstico de Traefik en el loopback del host (roles/islas/defaults/main.yml, islas_sitios_coolify_destino).
  puerto: [18080]
islas:
  portal: {uid: 2101, subred: 10.210.1.0/24, puertos: [18001]}
  control: {uid: 2102, subred: 10.210.2.0/24, puertos: [18002, 18003, 18004, 18005]}
  # Sin isla hoy (MVP en Coolify), pero sus secretos ya existen en sops (islas_secretos.leadfinder) y su definición en
  # docs/islas-hefesto-ejemplo.yml: los valores quedan apartados para el día que se promueva.
  leadfinder: {uid: 2103, subred: 10.210.3.0/24, puertos: [18006]}
  calify: {uid: 2110, subred: 10.210.10.0/24, puertos: [18010, 18011]}
```

**`islas/_presets.yml`** (lo usa `--proyecto` en el plan b; va aquí porque `make islas-validar` y `islas-lista` deben ignorarlo desde ya):

```yaml
# Lo que `hefesto desplegar <c> --proyecto` deduce de un proyecto de hefesto-scaffold sin preguntar: por preset
# (.scaffold-meta.json) y motor de destino (graduacion.json → volcado.motor_destino), los secretos aleatorios de la
# isla y el dump del respaldo; por plan, el tope de recursos de la isla. Fuente de los valores: docker-compose.prod.yml
# del scaffold (servicio db: container_name ${ISLA_SLUG}-db, base sistema; MariaDB con MARIADB_ROOT_PASSWORD,
# PostgreSQL con usuario sistema y POSTGRES_PASSWORD; tools/aplicar-motor-db.php). Cambiarlos aquí, no en el script.
version: 1
presets:
  completo:
    # php artisan smoke del proyecto generado (spec §4.3.2): lo corren el paso 3b de isla-desplegar y el tablero.
    smoke: {cmd: [php, artisan, smoke], servicio: api}
    mariadb:
      secretos: [APP_KEY, DB_PASSWORD, DB_ROOT_PASSWORD, REDIS_PASSWORD]
      dump: {motor: mariadb, base: sistema, usuario: root, variable_clave: MARIADB_ROOT_PASSWORD}
      datos: mariadb
    postgres:
      secretos: [APP_KEY, DB_PASSWORD, REDIS_PASSWORD]
      dump: {motor: postgres, base: sistema, usuario: sistema, variable_clave: POSTGRES_PASSWORD}
      datos: postgres
  inertia-react:
    smoke: {cmd: [php, artisan, smoke], servicio: api}
    mariadb:
      secretos: [APP_KEY, DB_PASSWORD, DB_ROOT_PASSWORD, REDIS_PASSWORD]
      dump: {motor: mariadb, base: sistema, usuario: root, variable_clave: MARIADB_ROOT_PASSWORD}
      datos: mariadb
    postgres:
      secretos: [APP_KEY, DB_PASSWORD, REDIS_PASSWORD]
      dump: {motor: postgres, base: sistema, usuario: sistema, variable_clave: POSTGRES_PASSWORD}
      datos: postgres
# Tope de toda la isla (slice) por plan. Valores iniciales: se ajustan con el tablero de costo (carril 4).
planes:
  basico: {cpus: 1, memoria: 2G, pids: 1024}
  intermedio: {cpus: 2, memoria: 4G, pids: 2048}
  premium: {cpus: 4, memoria: 8G, pids: 4096}
```

**`tests/ayudante.bash`: agregar al final** (BATS_RUN_TMPDIR existe ya al cargar el archivo, comprobado con bats 1.13):

```bash
# vars_contabo: imprime la ruta de una copia de group_vars/contabo/vars.yml con islas_lista armada desde islas/*.yml
# (lo que ve Ansible en Contabo desde la migración a islas/, plan desplegar-comando). Se genera una vez por corrida.
vars_contabo() {
  local f="$BATS_RUN_TMPDIR/vars-contabo-con-islas.yml" islas
  if [[ ! -s $f ]]; then
    islas=$(INFRA_REPO="$RAIZ" "$RAIZ/scripts/hefesto-islas-lista.py") || return 1
    python3 -I -c 'import json,sys,yaml
v = yaml.safe_load(open(sys.argv[1]))
v["islas_lista"] = json.loads(sys.argv[2])
yaml.safe_dump(v, open(sys.argv[3], "w"), allow_unicode=True, sort_keys=False)' \
      "$RAIZ/group_vars/contabo/vars.yml" "$islas" "$f.$$"
    mv -f "$f.$$" "$f"
  fi
  printf '%s' "$f"
}
```

**`Makefile`.** (a) agregar `islas-validar` a `.PHONY`; (b) `SCRIPTS_SH` (`:71`) empieza con
`$(wildcard .githooks/pre-commit bin/hefesto scripts/*.sh …` (agregar `bin/hefesto`; `tests/stubs/*` ya cubre el stub
que agrega el plan b); (c) en `lint:` (`:86`), después de `ansible-lint`, la línea `$(MAKE) islas-validar`; (d) después de
`test:` (`:96`):

```make
# Cada islas/<slug>.yml contra schemas/isla-v1.schema.json (los _*.yml no son islas). El rol islas valida el resto.
ISLAS_YML = $(filter-out islas/_%,$(wildcard islas/*.yml))
islas-validar:
	scripts/hefesto-esquema.py isla-v1 $(ISLAS_YML)
```

**`tests/fixtures/esquemas/secretos-prueba.json`** (valores falsos de relleno; incluye la isla `tallerperez` que usa
el plan b):

```json
{
  "islas_secretos": {
    "portal": {
      "DB_PASSWORD": "pd-xxxxxxxxxxxxxxxxxxxxxxxx",
      "DB_ROOT_PASSWORD": "pr-xxxxxxxxxxxxxxxxxxxxxxxx",
      "REDIS_PASSWORD": "px-xxxxxxxxxxxxxxxxxxxxxxxx",
      "APP_KEY": "pk-xxxxxxxxxxxxxxxxxxxxxxxx"
    },
    "control": {
      "DB_ROOT_PASSWORD": "cr-xxxxxxxxxxxxxxxxxxxxxxxx",
      "DB_PASSWORD": "cd-xxxxxxxxxxxxxxxxxxxxxxxx",
      "N8N_ENCRYPTION_KEY": "cn-xxxxxxxxxxxxxxxxxxxxxxxx"
    },
    "calify": {
      "APP_KEY": "k-xxxxxxxxxxxxxxxxxxxxxxxx",
      "DB_PASSWORD": "d-xxxxxxxxxxxxxxxxxxxxxxxx",
      "DB_ADMIN_PASSWORD": "a-xxxxxxxxxxxxxxxxxxxxxxxx",
      "REDIS_PASSWORD": "re-xxxxxxxxxxxxxxxxxxxxxxxx",
      "GW_REDIS_PASSWORD": "gr-xxxxxxxxxxxxxxxxxxxxxxxx",
      "GW_UPSTREAM_SECRET": "gu-xxxxxxxxxxxxxxxxxxxxxxxx",
      "GW_SESSION_SECRET": "gs-xxxxxxxxxxxxxxxxxxxxxxxx",
      "GW_KEY_SECRET": "gk-xxxxxxxxxxxxxxxxxxxxxxxx",
      "AWS_ACCESS_KEY_ID": "ai-xxxxxxxxxxxxxxxxxxxxxxxx",
      "AWS_SECRET_ACCESS_KEY": "as-xxxxxxxxxxxxxxxxxxxxxxxx",
      "CLOUDFLARED_TUNNEL_TOKEN": "t-xxxxxxxxxxxxxxxxxxxxxxxx"
    },
    "tallerperez": {
      "APP_KEY": "tk-xxxxxxxxxxxxxxxxxxxxxxxx",
      "DB_PASSWORD": "td-xxxxxxxxxxxxxxxxxxxxxxxx",
      "DB_ROOT_PASSWORD": "tr-xxxxxxxxxxxxxxxxxxxxxxxx",
      "REDIS_PASSWORD": "tx-xxxxxxxxxxxxxxxxxxxxxxxx",
      "CLOUDFLARED_TUNNEL_TOKEN": "tt-xxxxxxxxxxxxxxxxxxxxxxxx"
    }
  },
  "islas_secretos_compartidos": {
    "pg_portal_reader": "a-xxxxxxxxxxxxxxxxxxxxxxxx",
    "hmac_portal_n8n": "b-xxxxxxxxxxxxxxxxxxxxxxxx",
    "token_anonimizador": "c-xxxxxxxxxxxxxxxxxxxxxxxx",
    "pg_n8n_writer": "d-xxxxxxxxxxxxxxxxxxxxxxxx"
  }
}
```

**Test `tests/hefesto-islas.bats`:**

```bash
#!/usr/bin/env bats
# islas/<slug>.yml (plan desplegar-comando, tarea 3): portal, control y calify salen de group_vars/contabo/vars.yml a
# un archivo por isla sin cambiar su contenido; group_vars/contabo/islas.yml arma islas_lista para Ansible y
# `bin/hefesto islas-lista` imprime la misma lista; islas/_asignaciones.yml registra uid, subred y puertos.
bats_require_minimum_version 1.5.0
load ayudante

L="$RAIZ/scripts/hefesto-islas-lista.py"
A="$RAIZ/islas/_asignaciones.yml"

# armada_por_ansible [-e …]: islas_lista tal como la resuelve Ansible desde group_vars/contabo/islas.yml (JSON).
armada_por_ansible() {
  printf '{{ islas_lista | to_json }}' > "$BATS_TEST_TMPDIR/l.j2"
  renderizar "$BATS_TEST_TMPDIR/l.j2" "$BATS_TEST_TMPDIR/l.json" -e "@$RAIZ/group_vars/contabo/islas.yml" "$@" \
    -i localhost,
  cat "$BATS_TEST_TMPDIR/l.json"
}

@test "islas: portal, control y calify, un archivo por isla con su slug, manuales y válidas contra isla-v1" {
  local s
  for s in portal control calify; do
    [ -f "$RAIZ/islas/$s.yml" ] || { echo "falta islas/$s.yml"; false; }
    [ "$(yq -r '.slug' "$RAIZ/islas/$s.yml")" = "$s" ]
    # Migradas tal cual: sin los campos que solo exige el comando.
    [ "$(yq -r '.gestion // "manual"' "$RAIZ/islas/$s.yml")" = manual ]
  done
  run "$RAIZ/scripts/hefesto-esquema.py" isla-v1 "$RAIZ"/islas/[!_]*.yml
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "islas: vars.yml de contabo ya no lista islas; islas_activo sigue en true" {
  run python3 -I -c 'import sys,yaml; v = yaml.safe_load(open(sys.argv[1])); print("islas_lista" in v, v["islas_activo"])' \
    "$RAIZ/group_vars/contabo/vars.yml"
  [ "$output" = 'False True' ]
  grep -qF 'islas/<slug>.yml' "$RAIZ/group_vars/contabo/vars.yml"
}

@test "islas-lista: JSON ordenado por uid; bin/hefesto islas-lista es lo mismo" {
  run "$L"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "$(jq -c '[.[] | [.slug, .uid]]' <<<"$output")" = '[["portal",2101],["control",2102],["calify",2110]]' ]
  local directo=$output
  run "$RAIZ/bin/hefesto" islas-lista
  [ "$status" -eq 0 ]
  [ "$output" = "$directo" ]
}

@test "islas-lista: un archivo cuyo slug no es su nombre, o dos islas con el mismo uid, falla con código fijo" {
  local r="$BATS_TEST_TMPDIR/r"
  mkdir -p "$r/islas"
  cp "$RAIZ"/islas/*.yml "$r/islas/"
  cp "$r/islas/calify.yml" "$r/islas/otra.yml"
  INFRA_REPO="$r" run "$L"
  [ "$status" -eq 1 ]
  [[ "$output" == *"ISLA_NOMBRE_DISTINTO: islas/otra.yml"* ]]
  yq -i '.slug = "otra"' "$r/islas/otra.yml"
  INFRA_REPO="$r" run "$L"
  [ "$status" -eq 1 ]
  [[ "$output" == *"UID_REPETIDO"* ]]
  # Sin islas: lista vacía.
  rm "$r"/islas/[!_]*.yml
  INFRA_REPO="$r" run "$L"
  [ "$status" -eq 0 ]
  [ "$output" = '[]' ]
}

@test "ansible: group_vars/contabo/islas.yml arma la misma islas_lista que islas-lista (y sin los _*.yml)" {
  run armada_por_ansible -e "islas_dir=$RAIZ/islas"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "$(jq -cS . <<<"$output")" = "$("$L" | jq -cS .)" ]
}

@test "ansible: sin islas_dir, la ruta por omisión es <playbook_dir>/../islas (playbooks/ → islas/ del repo)" {
  local d="$BATS_TEST_TMPDIR/arbol"
  mkdir -p "$d/playbooks"
  cp "$RAIZ/tests/render/render.yml" "$d/playbooks/"
  ln -s "$RAIZ/islas" "$d/islas"
  printf '{{ islas_lista | map(attribute="slug") | join(",") }}' > "$BATS_TEST_TMPDIR/s.j2"
  run ansible-playbook -i localhost, "$d/playbooks/render.yml" -e "plantilla=$BATS_TEST_TMPDIR/s.j2" \
    -e "destino=$BATS_TEST_TMPDIR/s.txt" -e "@$RAIZ/tests/render/vars.yml" -e "@$RAIZ/group_vars/contabo/islas.yml" \
    </dev/null
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "$(cat "$BATS_TEST_TMPDIR/s.txt")" = portal,control,calify ]
}

@test "ansible: la lista armada pasa la validación del rol islas con los secretos de prueba" {
  local islas
  islas=$("$L")
  run ansible-playbook -i localhost, "$RAIZ/tests/render/tareas.yml" -e "tareas=$RAIZ/roles/islas/tasks/validar.yml" \
    -e "@$RAIZ/roles/islas/defaults/main.yml" -e "@$(vars_contabo)" -e islas_activo=true \
    -e "@$RAIZ/tests/fixtures/esquemas/secretos-prueba.json" </dev/null
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "$(yq -o json -I0 '.islas_lista' "$(vars_contabo)" | jq -cS .)" = "$(jq -cS . <<<"$islas")" ]
}

@test "asignaciones: cada isla de islas/ coincide con su fila; ningún valor se repite ni pisa un reservado" {
  run python3 -I - "$A" "$("$L")" <<'PY'
import json, sys, yaml
a = yaml.safe_load(open(sys.argv[1]))
islas = json.loads(sys.argv[2])
assert a["version"] == 1, "version"
filas = a["islas"]
for i in islas:
    f = filas.get(i["slug"])
    assert f, f"sin fila: {i['slug']}"
    assert f["uid"] == i["uid"] and f["subred"] == i["subred"], i["slug"]
    usados = {i["puerto"]} | {p["puerto"] for p in (i.get("puertos") or {}).values()}
    assert usados <= set(f["puertos"]), (i["slug"], sorted(usados - set(f["puertos"])))
uids = [f["uid"] for f in filas.values()]
subredes = [f["subred"] for f in filas.values()]
puertos = [p for f in filas.values() for p in f["puertos"]]
for nombre, valores in (("uid", uids), ("subred", subredes), ("puerto", puertos)):
    assert len(valores) == len(set(valores)), f"repetido: {nombre}"
assert not set(uids) & set(a["reservados"]["uid"]), "uid reservado en uso"
assert not set(puertos) & set(a["reservados"]["puerto"]), "puerto reservado en uso"
assert all(2100 <= u <= 2199 for u in uids) and all(18000 <= p <= 18999 for p in puertos), "fuera de rango"
assert {2104, 2105, 2106} <= set(a["reservados"]["uid"]) and 18080 in a["reservados"]["puerto"], "reservados"
print("ok")
PY
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "make lint valida las islas contra isla-v1 (make islas-validar)" {
  run make -n islas-validar
  [ "$status" -eq 0 ]
  [[ "$output" == *"scripts/hefesto-esquema.py isla-v1"*"islas/calify.yml"* ]]
  [[ "$output" != *"islas/_asignaciones.yml"* ]]
  run make -n lint
  [[ "$output" == *"islas-validar"* || "$output" == *"hefesto-esquema.py isla-v1"* ]]
}

@test "estructura: ansible.cfg, la ruta de Makefile:2, playbooks/group_vars, bin/, schemas/ e islas/ existen" {
  [ -f "$RAIZ/ansible.cfg" ]
  grep -qx 'inventory = inventario/produccion.yml' "$RAIZ/ansible.cfg"
  [ "$(sed -n 2p "$RAIZ/Makefile")" = 'export ANSIBLE_CONFIG := $(CURDIR)/ansible.cfg' ]
  [ -L "$RAIZ/playbooks/group_vars" ]
  [ "$(readlink "$RAIZ/playbooks/group_vars")" = ../group_vars ]
  [ -x "$RAIZ/bin/hefesto" ]
  [ -x "$RAIZ/scripts/hefesto-esquema.py" ] && [ -x "$RAIZ/scripts/hefesto-graduacion.py" ]
  [ -x "$RAIZ/scripts/hefesto-islas-lista.py" ]
  local n
  for n in isla-v1 graduacion-v1 ficha-isla-v1; do [ -f "$RAIZ/schemas/$n.schema.json" ]; done
  [ -f "$RAIZ/islas/_asignaciones.yml" ] && [ -f "$RAIZ/islas/_presets.yml" ]
}

@test "migración: el fixture de islas_lista se reproduce desde a318168 con git show (y no cambió)" {
  local fx="$RAIZ/tests/fixtures/migracion/islas-lista-a318168.json"
  # El CI clona con fetch-depth: 0 (.github/workflows/ci.yml, job bats): a318168 tiene que estar.
  git -C "$RAIZ" cat-file -e 'a318168^{commit}' || { echo "falta a318168 en el historial"; false; }
  diff <(git -C "$RAIZ" show a318168:group_vars/contabo/vars.yml |
    python3 -I -c 'import json,sys,yaml; print(json.dumps(yaml.safe_load(sys.stdin)["islas_lista"], ensure_ascii=False, indent=2))') \
    "$fx"
  [ "$(sha256sum < "$fx")" = 'd32d6da5c72ff9314c574c42eee901a9b831ceb52a4df2294fc4d7838ce714cb  -' ]
  [ "$(jq -c 'map(.slug)' "$fx")" = '["portal","control","calify"]' ]
}

@test "migración: islas_lista después (islas-lista y Ansible) es estructuralmente igual a la de a318168" {
  local fx="$RAIZ/tests/fixtures/migracion/islas-lista-a318168.json"
  # jq -S ordena las claves de cada objeto y conserva el orden de los arreglos: misma lista, mismo orden de islas,
  # mismos campos, valores y tipos en todos los niveles.
  [ "$("$L" | jq -cS .)" = "$(jq -cS . "$fx")" ] || { diff <("$L" | jq -S .) <(jq -S . "$fx"); false; }
  run armada_por_ansible -e "islas_dir=$RAIZ/islas"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "$(jq -cS . <<<"$output")" = "$(jq -cS . "$fx")" ]
  # Lo que no son islas en vars.yml no cambió: el vars.yml de hoy es el de a318168 sin islas_lista.
  run python3 -I - "$RAIZ/group_vars/contabo/vars.yml" <<'PY'
import subprocess, sys, yaml
antes = yaml.safe_load(subprocess.run(["git", "show", "a318168:group_vars/contabo/vars.yml"], capture_output=True,
                                      check=True, text=True).stdout)
antes.pop("islas_lista")
ahora = yaml.safe_load(open(sys.argv[1], encoding="utf-8"))
assert ahora == antes, sorted(set(antes) ^ set(ahora))
print("VARS_IGUALES")
PY
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "$output" = VARS_IGUALES ]
}

@test "barrido: los 27 tests de la base están clasificados y ninguno lee islas_lista de vars.yml de contabo" {
  local antes="$RAIZ/tests/fixtures/migracion/barrido-antes.txt" ahora f
  # La lista «antes» se reproduce desde a318168 y tiene los 27.
  diff <(git -C "$RAIZ" grep -l -e islas_lista -e group_vars/contabo/vars.yml a318168 -- 'tests/*.bats' |
    sed 's|^a318168:tests/||' | LC_ALL=C sort) "$antes"
  [ "$(wc -l < "$antes")" -eq 27 ]
  # Hoy: ningún archivo (fuera de los hefesto-*.bats de este carril) que no estuviera en la base.
  ahora=$(cd "$RAIZ/tests" && grep -l 'islas_lista\|group_vars/contabo/vars.yml' -- *.bats | grep -v '^hefesto-' | LC_ALL=C sort)
  run env LC_ALL=C comm -13 "$antes" <(printf '%s\n' "$ahora")
  [ -z "$output" ] || { echo "sin clasificar: $output"; false; }
  # Las tres clases del Diagnóstico cubren los 27, sin repetir.
  local migrados="isla-calify islas-entrada islas-runner-opcional borde isla-portal-tunel firewall-cloudflare islas multi-servidor"
  local otras="documentacion-desfasada estructura alertas-envio sondeo-kuma vpn-acceso-operacion wg-scripts"
  local propias="islas-admin-vpn islas-aislamiento-docker islas-cloudflared islas-contrato-gw islas-ghcr-validar islas-gw islas-ip-cliente islas-secretos-archivo islas-tunel-previo respaldos-rol vpn-acceso vpn-acceso-caddy rotacion-doc"
  # shellcheck disable=SC2086
  [ "$(printf '%s.bats\n' $migrados $otras $propias | LC_ALL=C sort)" = "$(cat "$antes")" ]
  # Migrados: leen las islas de vars_contabo (o, multi-servidor, de hefesto-islas-lista.py); nunca de vars.yml.
  for f in $migrados; do
    if [ "$f" = multi-servidor ]; then
      grep -qF 'hefesto-islas-lista.py' "$RAIZ/tests/$f.bats"
      run grep -nF '"islas_lista": list' "$RAIZ/tests/$f.bats"
      [ "$status" -eq 1 ] || { echo "$f: $output"; false; }
    else
      run grep -nF 'group_vars/contabo/vars.yml' "$RAIZ/tests/$f.bats"
      [ "$status" -eq 1 ] || { echo "$f sigue leyendo vars.yml: $output"; false; }
      grep -qF 'vars_contabo' "$RAIZ/tests/$f.bats" || { echo "$f no usa vars_contabo"; false; }
    fi
  done
  # Otras claves: nombran vars.yml pero nunca islas_lista.
  for f in $otras; do
    run grep -nF 'islas_lista' "$RAIZ/tests/$f.bats"
    [ "$status" -eq 1 ] || { echo "$f lee islas_lista: $output"; false; }
  done
  # Lista propia: arman su islas_lista y nunca nombran vars.yml de contabo.
  for f in $propias; do
    run grep -nF 'group_vars/contabo/vars.yml' "$RAIZ/tests/$f.bats"
    [ "$status" -eq 1 ] || { echo "$f: $output"; false; }
  done
  grep -q '^vars_contabo()' "$RAIZ/tests/ayudante.bash"
}
```

**Verificación.**
- El barrido «antes» del paso 0 (una sola vez, antes de migrar).
- `bash $S/verificar.sh desplegar-comando 3 --rojo 'bats tests/hefesto-islas.bats'`
- `bash $S/verificar.sh desplegar-comando 3 'bats tests/hefesto-islas.bats'` → `1..13`, todos `ok`.
- `bash $S/verificar.sh desplegar-comando 3 'make islas-validar'` → tres `ESQUEMA_OK isla-v1 islas/…`.
- `bash $S/verificar.sh desplegar-comando 3 'bash .superpowers/minimax/desplegar-comando/herramientas/compuerta-suite.sh .superpowers/minimax/desplegar-comando/herramientas/rojos-base.txt $(sed "s|^|tests/|" tests/fixtures/migracion/barrido-antes.txt)'`
  → `COMPUERTA_SUITE_OK`, código 0: corre cada archivo con `bats --tap` (4 en paralelo), arma el ID exacto
  `<archivo>|<nombre del test>` de cada `not ok` y falla si hay **uno solo** que no esté, idéntico, en
  `rojos-base.txt` (los 2 de entorno de la base, Diagnóstico «Línea base»), o si un archivo no llega a imprimir su
  plan `1..N`. Imprime los IDs nuevos. Un rojo nuevo es una regresión de la migración y se corrige en la migración,
  no en el test. La compuerta no acepta este comando en rojo.

**Aceptación.** `islas_lista` que ve Ansible = la de `a318168` en una comparación estructural completa contra un
fixture que se regenera con `git show a318168`; vars.yml sin `islas_lista` y con todo lo demás igual; los 27 archivos
del barrido clasificados, los 8 migrados leyendo de `vars_contabo` (o de `islas-lista`), ninguno leyendo
`islas_lista` de vars.yml y los 27 en verde; `islas/_asignaciones.yml` coherente con las islas y con los reservados;
`make lint` corre `islas-validar`; `ansible.cfg`, `Makefile:2`, `playbooks/group_vars`, `bin/`, `schemas/` e `islas/`
existen.

## Tarea 4: lint, gitleaks, escáneres y suite completa (tarea final)

**Archivos.** Ninguno nuevo: solo corregir lo que encuentren los comandos (sin tocar el alcance).

**Verificación** (las seis primeras con el número `4`; las dos últimas con `final`):
- `bash $S/verificar.sh desplegar-comando 4 'make lint'` → `yamllint -s .`, `ansible-lint`, `islas-validar`,
  `make shellcheck` y `make secretos` (gitleaks) en verde (`Makefile:86-91`).
- `bash $S/verificar.sh desplegar-comando 4 'make shellcheck'` → incluye `bin/hefesto` (agregado a `SCRIPTS_SH`).
- `bash $S/verificar.sh desplegar-comando 4 'make secretos'` → gitleaks sin hallazgos.
- `bash $S/verificar.sh desplegar-comando 4 'ruff check --select E,F,W,B --line-length 120 scripts/hefesto-esquema.py scripts/hefesto-graduacion.py scripts/hefesto-islas-lista.py'`
- `bash $S/verificar.sh desplegar-comando 4 'for p in playbooks/*.yml; do ansible-playbook --syntax-check -i inventario/produccion.yml "$p" || exit 1; done'`
- `bash $S/verificar.sh desplegar-comando 4 'bash .superpowers/minimax/desplegar-comando/herramientas/compuerta-suite.sh .superpowers/minimax/desplegar-comando/herramientas/rojos-base.txt tests/*.bats'`
  → `COMPUERTA_SUITE_OK`: cero fallos fuera de los 2 IDs exactos (archivo + nombre) de `rojos-base.txt`. La línea base del resto de la suite
  en `a318168` no está medida (solo la de los 27 del barrido, en el Diagnóstico). Si falla un `.bats` que este plan
  no crea ni modifica y que no es de los 27: comprobar que también falla en la base con un checkout limpio
  (`git worktree add --detach /home/cesar/ai-worktrees/_base-desplegar-comando a318168`, correr ahí ese archivo,
  `git worktree remove` al terminar), anotarlo por nombre en el informe y registrar para la tarea 4 la suite sin ese
  archivo: se agrega su ID exacto (`<archivo>|<nombre>`) a `rojos-base.txt` **con la evidencia de la base** en el
  informe, nunca un nombre suelto ni un comodín. No «arreglar» un test ajeno ni dejar en rojo el
  comando registrado: la compuerta lo rechaza.
- `bash $S/verificar.sh desplegar-comando final 'red-team-fuzzer .'`
- `bash $S/verificar.sh desplegar-comando final 'universal-pattern-detector --with-semgrep .'`

**Aceptación.** Todo lo anterior con código 0 (o, para la suite, sin rojos nuevos); salida 1 de un escáner = hallazgo
alto que se corrige en esta tarea.

## Reglas para el constructor

- **Compuerta de entrega: una entrada `verificar.sh` en verde por cada tarea, con SU número.** `revisar` rechaza sin
  gastar modelo («Tarea N sin verificación en verde») si falta alguna. Antes de pedir la revisión tienen que existir,
  como mínimo, estas cinco entradas con código 0 en `verificacion.txt`: `verificar.sh desplegar-comando 1 …`,
  `… 2 …`, `… 3 …`, `… 4 …` y `… final …`. La **Tarea 4 se registra con el número `4`** (sus seis primeros comandos),
  no con `final`: `final` es solo para los dos escáneres y no reemplaza al `4`. Los `--rojo` no cuentan como verde.
  Correr cada comando tal cual está escrito en la «Verificación» de su tarea, desde la raíz del worktree; si uno
  falla, corregir y volver a registrar **el mismo comando con el mismo número** (la compuerta mira el último
  resultado de cada par tarea + comando). No dejar un `verificar.sh` a medias (cuenta como «verificación
  interrumpida») ni cambios sin commit fuera de `.superpowers/`. Excepción explícita: el barrido «antes» de la tarea
  3 (paso 0) se registra una sola vez, antes de migrar, y no se repite después.
- Trabajar solo en `/home/cesar/ai-worktrees/infra-contabo-desplegar-comando`. Antes de empezar: `sesion estado .`;
  commits locales por tarea con `git commit --only -- <rutas>`, mensaje en español. **Nunca** push, PR, CI ni
  `make apply`/`check`. Ningún comando de verificación corre `bin/hefesto` sin `INFRA_REPO` apuntando a un repo de
  prueba (los tests ya lo hacen): contra el repo real crearía ramas y tocaría sops.
- Prohibido leer `group_vars/*/secretos.sops.yaml` en claro y usar claves age reales: los tests crean las suyas.
- Nada en `/tmp`: los tests usan `$BATS_TEST_TMPDIR` y las copias, el árbol del worktree.
- Entorno: si `yamllint --version` falla (venv de pipx de Python 3.12), correr `make lint` con
  `PATH="$HOME/.local/share/pipx/venvs/ansible-lint/bin:$PATH"` (yamllint 1.38.0 ahí, el mismo que fija el CI) o
  `pipx reinstall yamllint`; no cambiar el Makefile por eso. Si `ansible-playbook --version` falla, `pipx reinstall
  ansible` y anotarlo. Ya se corre dentro de carga-segura: no anidarlo.
- Copiar los esquemas, fixtures, tests y los YAML de datos **exactos** del plan; si un test parece mal, no cambiarlo
  para que pase: anotarlo en el informe. Los fixtures de `tests/fixtures/migracion/` y los tres rechazos de
  `tests/fixtures/graduacion/` se **generan** con los comandos del plan, no se escriben a mano.
- Las herramientas de `.superpowers/minimax/desplegar-comando/herramientas/` son de uso único y no se commitean.
- Ningún script nuevo interpola entrada del usuario sin comillas ni la pasa a `eval`; slug y rutas se validan antes
  de usarse. Ningún secreto, clave age privada ni valor de sops en argv, logs ni salida.
- No tocar los roles (`roles/**`): el contrato es que `islas_lista` sigue igual.
- No tocar la spec (`docs/superpowers/specs/2026-11-28-hefesto-desplegar-design.md:103-104` todavía dice
  `health_ruta` y `compuerta_e2e.{commit,sha}`): el contrato final está en el Diagnóstico y lo actualiza el
  coordinador.

## Fuera de alcance

- **Plan `desplegar-comando-b`** (se construye después de aprobar este, sobre esta rama): `hefesto asignar` (con
  `flock`), `hefesto desplegar <slug> --solo-preparar` (par age por isla, con la comprobación de que las dos mitades
  coinciden) y `--proyecto <ruta>` atómico. El bloqueo concurrente de `_asignaciones.yml` **no** queda fuera del
  carril: lo construye el plan b con su test de dos procesos en paralelo.
- **Plan `desplegar-comando-2`** (después del b): `--aplicar` (apply limitado a la isla, verificar firma vía el paso
  que construye desplegar-firma-canales, copiar el volcado por SSH, verificar `volcado.sha256`, descifrar y restaurar
  dentro de la isla, comparar `volcado.conteos`, borrar cifrado y texto plano, `isla-desplegar`), `--cortar`
  (compuerta: restauración + `ISLA_SMOKE_CMD` + alertas, luego CNAME), `--retirar`, `hefesto estado [<c>]` sin
  tablero, túnel y DNS por la API de Cloudflare dentro de `--proyecto` (token a sops sin pasar por la terminal, zonas
  permitidas, hosts fijos), `--proyecto <repo>` (hoy solo ruta local) y que `--aplicar` falle si quedan `pendientes`.
- Paso 3b de `isla-desplegar` (`ISLA_SMOKE_CMD`) y la verificación cosign/SBOM: carril desplegar-firma-canales.
- El generador de isla desde ficha (`--ficha`, caso 2): carril posterior; aquí solo esquema, fixtures y tests.
- Islas en servidores dedicados (`SERVIDOR≠contabo`): `islas/` y `group_vars/contabo/islas.yml` son solo de Contabo;
  otro servidor sigue con su `islas_lista` en su `vars.yml`.
- Cambiar los roles, `docs/islas-*-ejemplo.yml`, `scripts/isla-secretos.sh` o la forma de `islas_lista`.
- Cambiar graduar (hefesto-scaffold): que su esquema y su ejemplo pasen a `puertos.health {puerto, ruta}`,
  `aprobacion_cliente` y plan intermedio es trabajo de dev-09; este plan solo lo avisa.
- Ajustar las tarifas o los recursos por plan de `_presets.yml` (los fija el carril del tablero de costo).

PLAN_LISTO
