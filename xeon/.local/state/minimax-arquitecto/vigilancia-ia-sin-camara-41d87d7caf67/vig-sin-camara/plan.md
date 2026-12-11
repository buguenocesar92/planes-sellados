# Plan: vigilancia-ia no entra en bucle de reinicios cuando falta la cámara

Repo: `buguenocesar92/vigilancia-ia` (personal/Hefesto). Rama: `fix/vig-sin-camara`, worktree
`~/ai-worktrees/vigilancia-ia-sin-camara`, base `origin/main` 051b476.

## Datos de cliente: no

No hay datos de clientes ni personales: es un script de arranque y una unidad systemd.

## Diagnóstico

- `vigilancia-ia.service` (unidad `--user`, copia instalada de `deploy/vigilancia-ia.service`) está en
  `activating (auto-restart)`: `NRestarts=439` en el arranque actual y el contador llegó a 23018 en el anterior.
- `journalctl --user -u vigilancia-ia`: en cada intento `docker compose up -d` falla con
  `error gathering device information while adding custom device "/dev/video0": no such file or directory`.
- La webcam USB no está conectada: `ls /dev/video*` no encuentra nada y `lsusb` solo muestra el teclado. El
  contenedor `vigilancia-ia-mediamtx-1` lleva 8 días en `Exited (255)`; `vigilancia-ia-detector-1` está `healthy`.
- `docker-compose.yml:4-5`: mediamtx mapea `"${VIDEO_DEVICE}:${VIDEO_DEVICE}"` en `devices:`. Docker se niega a
  crear o arrancar el contenedor si el dispositivo no existe, así que `docker compose up -d` sale con 1.
- `deploy/vigilancia-ia.service:8-9,13`: `Restart=on-failure` y `RestartSec=30s` con
  `ExecStart=/usr/bin/docker compose up -d`: cada 30 s otro intento, sin fin.
- El proyecto ya considera que la cámara desenchufada no es un despliegue roto (`docker-compose.yml:57`, healthcheck
  del detector por `/livez`, y `scripts/detectar-dispositivos.sh:112-113`, respaldo `EXTERNAL_RTSP_URL`).
- Tests de aceptación ya commiteados por el arquitecto en `tests/test_infra.py` (commit 4bd0d2e, al final del
  archivo: `_levantar`, `test_levantar_*`, `test_unit_levanta_con_el_script_que_tolera_la_camara_ausente`) y
  commit f3a79c0 (`_levantar_con`, `test_levantar_rechaza_argumentos_invalidos`,
  `test_levantar_acepta_comillas_y_crlf`, `test_levantar_no_imprime_el_dispositivo_y_trata_rutas_relativas_como_ausentes`,
  `test_levantar_decide_y_compose_interpola_con_la_misma_fuente`). Hoy fallan 8 (los 4 de 4bd0d2e y los 4 de
  f3a79c0); los 35 previos pasan. **No se modifican.**
- Comprobado por el arquitecto (crítica ronda 1, objeción 2): con `VIDEO_DEVICE=` vacío,
  `docker compose --env-file <tmp> -f docker-compose.yml config -q` sale 0, así que la rama `--no-deps detector`
  no necesita sobrescribir `VIDEO_DEVICE`.
- El CD (`scripts/cd.sh:66,121`) hace `up -d` del stack completo y fallaría igual sin cámara; además el timer de CD
  está deshabilitado en el equipo. El despliegue de este arreglo lo hace el coordinador a mano (ver
  `## Despliegue (coordinador)`); adaptar `cd.sh` queda fuera de alcance y anotado como pendiente.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es un arreglo de causa de un solo caso (un `if` sobre la
  existencia del dispositivo en un script de arranque); no hay tres casos ni acoplamiento probado.

## Tarea 1: script de arranque que tolera la cámara ausente y la unidad que lo usa

Archivos exactos:
- Nuevo `scripts/levantar-stack.sh`. Obligatorio: `chmod 755 scripts/levantar-stack.sh && git add --chmod=+x scripts/levantar-stack.sh` antes de la verificación 3 y antes del commit.
- `deploy/vigilancia-ia.service`: solo cambia la línea `ExecStart=`.

Contrato de `scripts/levantar-stack.sh`:
- `#!/usr/bin/env bash` y `set -euo pipefail`. Comentario de cabecera en español con el porqué (bucle por
  `devices:` sin cámara; al reconectarla, `systemctl --user restart vigilancia-ia`).
- `SCRIPT_DIR=$(CDPATH='' cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd)` y `PROJECT_DIR="$SCRIPT_DIR/.."`,
  igual que `scripts/esperar-tailscale.sh:4-5`.
- Argumentos: `[--env-file ruta]`, por defecto `$PROJECT_DIR/.env`. Un argumento desconocido o `--env-file` sin
  valor: uso por stderr y salida 2 (mismo estilo que `scripts/esperar-tailscale.sh:9-35`).
- Lee **solo** la clave `VIDEO_DEVICE` del archivo de entorno, sin hacer `source` del archivo, con el mismo
  parseo que `scripts/esperar-tailscale.sh:42-45` (última línea `^VIDEO_DEVICE=`, quita `\r` final y comillas
  simples o dobles). Archivo ausente o clave ausente = valor vacío.
- La lectura de `--env-file` y la comprobación van ambas **antes** del `cd -- "$PROJECT_DIR"`. Nunca se lee
  `$VIDEO_DEVICE` del entorno. Código exacto (variable global `dispositivo`, no `local`):
  ```
  line=$(grep -E '^VIDEO_DEVICE=' "$ENV_FILE" 2>/dev/null | tail -n 1 || true)
  dispositivo=${line#*=}
  dispositivo=${dispositivo%$'\r'}
  dispositivo=${dispositivo#\"}; dispositivo=${dispositivo%\"}; dispositivo=${dispositivo#\'}; dispositivo=${dispositivo%\'}
  if [[ -z "$dispositivo" || "$dispositivo" != /* || ! -c "$dispositivo" ]]; then
      printf 'Cámara local ausente (VIDEO_DEVICE no existe): se levanta solo el detector, sin mediamtx\n' >&2
      cd -- "$PROJECT_DIR" || exit 1
      exec env -u VIDEO_DEVICE docker compose up -d --no-deps detector
  fi
  cd -- "$PROJECT_DIR" || exit 1
  exec env -u VIDEO_DEVICE docker compose up -d
  ```
  (Si `line` queda vacía, `${line#*=}` es vacío y cae en la rama de cámara ausente.)
- `env -u VIDEO_DEVICE` en las dos ramas: así Compose interpola `VIDEO_DEVICE` desde `$PROJECT_DIR/.env`, el mismo
  archivo con que decide el script, y no desde un valor heredado del entorno de la unidad. El comentario de
  cabecera documenta que en producción `--env-file` es `$PROJECT_DIR/.env`.
- Antes de llamar a compose hace `cd -- "$PROJECT_DIR"`, para que Compose lea el mismo `.env` y el mismo
  `docker-compose.yml` que el script. **No** añadir `--project-directory`, `-f` ni `--env-file` a `docker compose`
  (los tests comparan los argumentos exactos).
- Nunca imprime el valor de ninguna variable del archivo de entorno (tampoco `VIDEO_DEVICE`).
- El código de salida de `docker` se propaga (por eso `exec`).

Cambio exacto en `deploy/vigilancia-ia.service`:
```
-ExecStart=/usr/bin/docker compose up -d
+ExecStart=%h/vigilancia-ia/scripts/levantar-stack.sh --env-file %h/vigilancia-ia/.env
```
Todo lo demás de la unidad queda igual (`Restart=on-failure`, `ExecStop`, `ExecStartPre`).

Obligatorio en `README.md`, sección `## Arranque automático`, después del párrafo que termina en
«registra el motivo en el journal.», este párrafo exacto (sin tocar el resto del README: los tests leen
«ACL de Tailscale» y «docker-proxy»):

```
Si la cámara local de `VIDEO_DEVICE` no está conectada, el servicio levanta solo el detector, sin mediamtx, y lo
avisa en el journal en lugar de reintentar cada 30 segundos. Al reconectarla, corre
`systemctl --user restart vigilancia-ia`.
```

Tests (ya escritos, commits 4bd0d2e y f3a79c0): los 8 tests nuevos del final de `tests/test_infra.py`. Cubren
argumentos inválidos, comillas, CRLF, rutas relativas, no imprimir el dispositivo y `env -u`.

Verificación (cada comando registrado con `bash $S/verificar.sh vig-sin-camara 1 '<comando>'`):
1. `python3 -m pytest -q tests/test_infra.py` → `43 passed`, 0 fallos (usa `docker compose config`, ver
   `## Docker permitido`).
2. `shellcheck scripts/levantar-stack.sh` → salida 0 (obligatorio: la CI corre `shellcheck scripts/*.sh`). Si no
   está instalado: `python3 -m venv /tmp/sc-venv && /tmp/sc-venv/bin/pip install -q shellcheck-py==0.11.0.1` y usar
   `/tmp/sc-venv/bin/shellcheck`. Prohibido `--break-system-packages`.
3. `git ls-files -s scripts/levantar-stack.sh | grep -q '^100755 '` → salida 0.
4. `grep -F "systemctl --user restart vigilancia-ia" README.md` → salida 0.
5. `bash -n scripts/levantar-stack.sh` → salida 0.
6. `awk '/^ *line=/ && !l {l=NR} /cd -- "\$PROJECT_DIR"/ && !c {c=NR} END{exit !(l && c && l < c)}' scripts/levantar-stack.sh` → salida 0.
7. `grep -F 'Cámara local ausente (VIDEO_DEVICE no existe): se levanta solo el detector, sin mediamtx' scripts/levantar-stack.sh`
   → salida 0.
8. `git diff --exit-code f3a79c0 -- tests/` → salida 0.

Criterios de aceptación:
- Los 8 tests nuevos en verde y los 35 previos siguen en verde.
- `git diff f3a79c0 -- tests/` vacío (los tests no se tocan).
- Las 8 verificaciones de arriba, cada una registrada con `verificar.sh vig-sin-camara 1` y con salida 0.
- Commit local con `git commit --only -- scripts/levantar-stack.sh deploy/vigilancia-ia.service README.md`,
  mensaje en español, sin atribución a IA.

## Docker permitido

Solo `docker compose ... config` (de solo lectura), que corren los tests de `tests/test_infra.py`. Prohibido
`docker compose up/down/run/exec/build/stop`, `docker run`, `docker exec` y cualquier otro comando que cree, pare o
modifique contenedores, imágenes, redes o volúmenes.

## Despliegue (coordinador, no el constructor)

Después de la revisión aprobada y del PR integrado: `git -C ~/vigilancia-ia fetch origin main`,
`git -C ~/vigilancia-ia merge-base --is-ancestor <sha> origin/main`, `git -C ~/vigilancia-ia merge --ff-only <sha>`,
`test -x ~/vigilancia-ia/scripts/levantar-stack.sh`, correr `~/vigilancia-ia/scripts/instalar-servicio.sh` (reinstala la unidad),
`systemctl --user restart vigilancia-ia` y comprobar `ActiveState=active` con `NRestarts` sin subir durante 2 minutos,
`journalctl --user -u vigilancia-ia -n 20 | grep -F "Cámara local ausente"` (mientras la cámara siga desconectada) y
`docker inspect --format '{{.State.Health.Status}}' vigilancia-ia-detector-1` → `healthy`.

## Fuera de alcance

- No tocar `docker-compose.yml` (ni `devices:`, ni montar `/dev` completo, ni `device_cgroup_rules`).
- No tocar `scripts/cd.sh`, `scripts/cd-github.sh`, el timer de CD ni `scripts/detectar-dispositivos.sh`.
- No leer ni modificar `.env` real. Docker solo según `## Docker permitido`.
- Adaptar `scripts/cd.sh` a la cámara ausente (pendiente para otro slug).
- No reiniciar, detener ni instalar la unidad del sistema; no tocar `~/vigilancia-ia` (checkout desplegado).
- No push, no PR, no merge (los hace el coordinador).
- Sin alertas por Telegram nuevas.

PLAN_LISTO
