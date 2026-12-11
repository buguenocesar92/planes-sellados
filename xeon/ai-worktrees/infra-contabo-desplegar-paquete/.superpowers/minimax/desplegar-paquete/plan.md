# Plan desplegar-paquete: `hefesto empaquetar <c>`, paquete Docker firmado para el servidor propio del cliente

Repo: infra-contabo (Hefesto). Worktree: `/home/cesar/ai-worktrees/infra-contabo-desplegar-paquete`, rama
`feature/desplegar-paquete`. Spec: `docs/superpowers/specs/2026-11-28-hefesto-desplegar-design.md` §4.8 (y §4.3.1,
§4.5, §6). Como el carril `desplegar-comando` todavía no entrega `bin/hefesto`, el comando se entrega como
`scripts/hefesto-empaquetar`. Más adelante `hefesto empaquetar <c>` lo delega tal cual.

Todo lo que sigue lo ensayó el arquitecto contra una copia del worktree en su scratchpad, con una implementación de
referencia que no se entrega. Resultado: las 36 pruebas de este plan pasan, `shellcheck` queda limpio y gitleaks no
encuentra nada en los archivos nuevos. Ese ensayo destapó tres trampas que el plan ya resuelve: el manifiesto
indexado por nombre de archivo dispara gitleaks, `ETIQUETA` ya existe en el Makefile y `foreach` mete un espacio
doble.

## Diagnóstico

1. **`make bundle-empaquetar` no es un paquete de isla. Contradice §4.8 («Reemplaza al tar.gz sin firma de `make bundle-empaquetar`»).**
   `Makefile:218-228` arma con `git archive` el checkout fijado del repo `hefesto-bundle`, que consume la acción
   `render` de `tenants_host`. Lo usan `roles/tenants_host/defaults/main.yml:70-73` (`tenants_host_bundle_tarball`,
   `_sha256` y `_version`), `roles/tenants_host/tasks/main.yml:327-353`, `roles/tenants_host/tasks/validar.yml:158-166`,
   `tests/tenants-host.bats:609,934-940` y `README.md:971-985`. Ese target no mete ni compose, ni imágenes, ni
   secretos de ninguna isla. Si se borra, se rompe `tenants_host`. Si se convierte en alias de `empaquetar`, cambia de
   contrato en silencio. **Salida decidida:** `bundle-empaquetar` queda igual, con una línea de comentario («OJO: no
   es el paquete de isla…»). El target nuevo es `make empaquetar` y el README separa los dos. Si César quiere además
   firmar el tarball de hefesto-bundle, es otro carril (ver Fuera de alcance).
2. **`ETIQUETA` ya está tomada:** `Makefile:173` define `ETIQUETA ?= medicion` (docker-bench). Si el target nuevo
   usara `ETIQUETA=`, un `make empaquetar` sin etiqueta pasaría con «medicion». Por eso el target usa **`REVISION=`**,
   el mismo nombre que `APP_REVISION`. Comprobado: con `ETIQUETA`, `make -n empaquetar ISLA=calify PROYECTO=x` salía 0.
3. **La forma de una isla.** `group_vars/contabo/vars.yml:52` (`islas_lista`) y `docs/islas-calify-ejemplo.yml`
   traen `slug`, `repo`, `env` (valores no secretos), `secretos_requeridos`, `secretos_archivos` (consumidor →
   `{uid, gid, modo?, archivos: {archivo: VARIABLE}}`) y `compartidos`. Sin `secretos_requeridos`, el rol usa
   `[DB_PASSWORD, DB_ROOT_PASSWORD, REDIS_PASSWORD, APP_KEY]` (`roles/islas/defaults/main.yml:37`). Cada archivo de
   secreto queda con modo `0400` por omisión, o el `modo` que declare el consumidor
   (`roles/islas/tasks/secretos-archivo.yml:24-34`). `islas/<slug>.yml` va a tener la misma forma que una entrada de
   la lista (spec §4.1), así que el script lee las dos: primero `islas/<slug>.yml` y, si no existe, `islas_lista`.
4. **El compose viene del repo de la app, no de infra-contabo.** `roles/islas/files/isla-desplegar:30` usa por
   omisión `ISLA_COMPOSE_ARCHIVOS=docker-compose.endurecido.yml` dentro de `$HOME/repo`. Su `re_etiqueta`
   (`:33`, `^[A-Za-z0-9][A-Za-z0-9_.-]{0,127}$`, nunca `latest`) es la regla de etiqueta que se reutiliza. Para fijar
   las imágenes hace falta interpolar el compose: las imágenes pueden venir de `env` de la isla (calify:
   `HEFESTO_GW_IMAGEN`) o de `APP_REVISION`.
5. **cosign no está instalado en el Xeon** (`command -v cosign` no devuelve nada). Hay `~/.sigstore/root`. El script
   sale con `falta_herramienta` hasta que César instale cosign v3. Los tests usan el stub.
6. **gitleaks y el manifiesto (ensayado).** Un manifiesto `{"archivos": {"secretos.json": "<sha256>"}}` dispara la
   regla `generic-api-key` de fábrica: la clave lleva «secret» y el valor tiene mucha entropía. En forma de lista,
   `[{"ruta": …, "sha256": …}]`, no dispara. **El contrato usa la lista.**
7. **Secretos por stdin, nunca por argv:** es el patrón de `scripts/isla-secretos.sh:139,154` (`sops set --value-stdin`).
   Los falsos de los tests se arman en tiempo de ejecución, como en `tests/gitleaks.bats:5-13`: el repo no guarda
   literales con forma de secreto.
8. **shellcheck:** `SCRIPTS_SH` (`Makefile:71`) solo toma `scripts/*.sh`. `scripts/hefesto-empaquetar` (sin
   extensión) y `docs/plantillas/paquete/instalar.sh` hay que agregarlos a mano. Los stubs entran solos
   (`Makefile:84`, `tests/stubs/*`).
9. **Rutas ignoradas:** `.gitignore:3` (`salida/`) cubre la salida `salida/paquetes/`. `.gitignore:27-29` ignora
   `llaves/*` salvo `*.pub`, así que la pública `llaves/hefesto-paquetes.cosign.pub` sí se versiona. `.superpowers/`
   está ignorado (`:12`).
10. **`scripts/nuevo-servidor.sh` y `docs/plantillas/dedicado/`:** sirven para un servidor dedicado que **administra
    Hefesto** con Ansible, WireGuard y sops propios (`nuevo-servidor.sh:1-5`, `dedicado/vars.yml:1-5`). El paquete es
    para el caso contrario: el cliente opera su servidor sin Ansible ni acceso de Hefesto. **No se modifican.** Solo se
    agrega una referencia cruzada en el README. Mezclarlos le daría al cliente el inventario y la VPN de Hefesto.
11. **Patrón de los tests:** `tests/ayudante.bash:1-5` (`RAIZ`, `cd`), `tests/isla-desplegar.bats:12-23` (stub de
    docker con `DOCKER_BIN`, `STUB_LOG` y variables `STUB_*`), `tests/vpn-acceso-ayudante.bash` (un ayudante
    propio que se carga con `load`).

### Decisión: firma con clave (no keyless)
El keyless (Fulcio) necesita un token OIDC. La sesión de operación del Xeon no tiene proveedor ambiental (no es
GitHub Actions, ni SPIFFE, ni GCP), y los flujos `normal` y `device` piden un navegador o un código: son
interactivos. Correr `empaquetar` en un runner para tener el token de GitHub está prohibido (§4.3.1: las credenciales
de producción no entran a VMs compartidas con muni). Lo que queda sin interacción es **la clave**:

```
COSIGN_PRIVATE_KEY=<de sops> COSIGN_PASSWORD=<de sops> cosign sign-blob --yes --key env://COSIGN_PRIVATE_KEY --bundle <x>.sigstore.json <x>.tar.gz
```

- `env://` y `--bundle` están en la documentación de `cosign sign-blob` (context7 `/sigstore/cosign`). `--yes`
  salta la confirmación.
- La clave privada (PEM cifrado de `cosign generate-key-pair`) y su contraseña viven en
  `group_vars/contabo/secretos.sops.yaml` como `paquetes_cosign.clave_privada` y `paquetes_cosign.password`. Salen
  solo hacia el entorno del proceso `cosign sign-blob`: nunca a argv, ni a disco en claro, ni a la salida. Es una
  clave del **emisor** Hefesto, así que siempre se toma de contabo, aunque la isla sea de otro `SERVIDOR`.
- Por omisión la firma se registra en Rekor. Eso da un sello de tiempo y transparencia pública con el sha256 del
  paquete y la clave pública, sin nombre de cliente, y permite verificar sin conexión con el bundle.
- El cliente verifica con
  `cosign verify-blob --key hefesto-paquetes.cosign.pub --bundle <x>.sigstore.json <x>.tar.gz` y `sha256sum -c`. La
  pública le llega **por otro canal**, no junto al paquete.

## Patrones de diseño (Refactoring Guru)
¿La solución amerita un patrón? **No.** Son dos scripts bash lineales: validar, recolectar, verificar, empaquetar y
firmar. No hay tres o más variantes intercambiables de un mismo comportamiento. El único punto con alternativas es la
fuente de la isla (archivo o lista) y se resuelve con un `if`. Un Strategy o un Pipeline formal agregaría
indirección sin un caso real.

## Contratos (los consumen otros carriles; no cambiarlos)

**CLI.**
`scripts/hefesto-empaquetar <slug> --proyecto <dir> --etiqueta <etiqueta> [--externo VAR]… [--salida <dir>] [--json]`

- `slug` cumple `^[a-z][a-z0-9-]{0,30}$`. `etiqueta` cumple `^[A-Za-z0-9][A-Za-z0-9_.-]{0,127}$` y nunca es
  `latest`. `VAR` cumple `^[A-Z_][A-Z0-9_]{0,63}$`.
- `--salida` vale por omisión `$RAIZ/salida/paquetes`.
- Variables de entorno:

  | Variable | Por omisión | Para qué |
  |---|---|---|
  | `INFRA_REPO` | raíz del repo | datos: `islas/`, `group_vars/`, `llaves/` |
  | `SERVIDOR` | `contabo` | de qué `group_vars` sale `islas_lista` |
  | `ISLA_COMPOSE_ARCHIVOS` | `docker-compose.endurecido.yml` | compose a empaquetar (solo nombres, sin rutas) |
  | `DOCKER_BIN`, `COSIGN_BIN`, `SOPS_BIN`, `TAR_BIN`, `GITLEAKS_BIN` | el comando | herramientas, sobrescribibles por los tests |
  | `PAQUETES_CLAVE_PUBLICA` | `$RAIZ/llaves/hefesto-paquetes.cosign.pub` | clave pública de verificación |
  | `PAQUETES_SECRETOS` | `$RAIZ/group_vars/contabo/secretos.sops.yaml` | dónde está la clave privada |

- Las plantillas (`instalar.sh`) y `.gitleaks.toml` se leen siempre del **repo del script**
  (`CODIGO=$(dirname $0)/..`), nunca de `INFRA_REPO`.

**Salidas.** En `<salida>/` quedan:
- `hefesto-<slug>-<etiqueta>.tar.gz`;
- `<el anterior>.sha256`, una línea `"<hex>  hefesto-<slug>-<etiqueta>.tar.gz"`, con el nombre relativo para que
  `sha256sum -c` funcione en la carpeta del cliente;
- `<el anterior>.sigstore.json`.

**Contenido del tar.** Todo va bajo `hefesto-<slug>-<etiqueta>/`:

| Archivo | Qué es |
|---|---|
| `<cada compose de ISLA_COMPOSE_ARCHIVOS>` | copia byte a byte del proyecto, modo 0644 |
| `docker-compose.imagenes.yml` | `services:` → `<svc>:` → `image: <fijada>`, un servicio por imagen |
| `imagenes.lock.json` | `[{servicio, referencia, fijada, propia, sbom}]` ordenado por servicio; `sbom` es `"sbom/<svc>.cdx.json"` o `null` |
| `sbom/<svc>.cdx.json` | predicado CycloneDX, solo de las imágenes propias; sin imágenes propias, no hay carpeta `sbom/` |
| `env.plantilla` | comentarios `#` y líneas `NOMBRE=` **sin valor** |
| `secretos.json` | `[{nombre, formato: app_key|alnum48|externo, archivos: [{consumidor, archivo, uid, gid, modo}]}]`, ordenado por nombre; `archivos` ordenado por consumidor y archivo |
| `manifiesto.json` | `{version: 1, slug, repo, etiqueta, creado_el (UTC ISO 8601), compose: [...], archivos: [{ruta, sha256}]}`; `archivos` cubre todo salvo el propio manifiesto, ordenado por ruta |
| `instalar.sh` | modo 0755, copia byte a byte de `docs/plantillas/paquete/instalar.sh` |

**Salida de texto en éxito.**
- Primera línea: `PAQUETE_OK slug=<s> etiqueta=<e> sha256=<hex> archivo=<ruta del tar.gz>`.
- Después, las dos líneas de verificación:
  - `sha256sum -c <nombre>.tar.gz.sha256`
  - `cosign verify-blob --key hefesto-paquetes.cosign.pub --bundle <nombre>.tar.gz.sigstore.json <nombre>.tar.gz`

**`--json` en éxito.** Un objeto en una línea por stdout:
`{"ok":true,"slug","etiqueta","archivo","sha256","firma","ya_existia":bool,"imagenes":N|null,"sbom":N|null,"verificar":[<las 2 líneas>]}`.
`imagenes` y `sbom` valen `null` cuando `ya_existia` es `true`.

**Error.**
- Con `--json`: `{"ok":false,"error":"<código>","detalle":"<texto>"}` por stdout.
- Sin `--json`: `error: <código>: <detalle>` por stderr, y stdout queda vacío.
- El detalle nombra servicios, imágenes o rutas. Nunca un valor de secreto.

| Salida | Códigos |
|---|---|
| 0 | éxito, también con `ya_existia` |
| 2 | `uso`, `isla_no_encontrada`, `isla_invalida`, `entidad_no_hefesto`, `falta_herramienta`, `falta_clave_publica`, `proyecto_invalido`, `paquete_incompleto` |
| 3 | `compose_invalido`, `servicio_sin_imagen`, `digest_no_resuelto` |
| 4 | `firma_imagen_invalida`, `sbom_invalido`, `clave_no_disponible`, `firma_fallida`, `autoverificacion_fallida` |
| 5 | `secreto_detectado` |
| 6 | `empaquetado_fallido` |

**Identidad de las imágenes propias** (igual a la de `desplegar-firma-canales`, §4.5):
- `--certificate-identity-regexp '^https://github\.com/<repo con . escapado>/\.github/workflows/[^@]+@refs/heads/(main|develop)$'`
- `--certificate-oidc-issuer https://token.actions.githubusercontent.com`

**`instalar.sh`.** Se corre como `./instalar.sh [--destino <dir absoluto>] [--pegar <NOMBRE>]`.
- `--destino` vale por omisión `/opt/hefesto/<slug>`.
- Salidas:

  | Salida | Qué imprime o qué pasa |
  |---|---|
  | 0 | `INSTALACION_LISTA destino=<d>` y la línea `docker compose --project-directory <d> --env-file <d>/.env -f <compose…> -f docker-compose.imagenes.yml up -d` |
  | 2 | error de uso o de entorno |
  | 3 | `INSTALACION_INCOMPLETA faltan=A,B` y una línea `--pegar <NOMBRE>` por cada faltante |
  | 4 | `INSTALAR_ALTERADO archivo=<ruta>` |

- `--pegar` imprime `SECRETO_CARGADO nombre=<N>`.
- `CHOWN_BIN` está solo para los tests. Sin root y sin `CHOWN_BIN`, sale con 2.

## Tarea 1: stubs, ayudante de tests y `scripts/hefesto-empaquetar` (uso, isla, prerrequisitos)

**Archivos.** Se crean:
- `tests/stubs/empaquetar-docker`, `tests/stubs/empaquetar-cosign`, `tests/stubs/empaquetar-sops`,
  `tests/stubs/empaquetar-tar-falla` y `tests/stubs/paquete-chown`, los cinco ejecutables;
- `tests/empaquetar-ayudante.bash`;
- `tests/hefesto-empaquetar.bats` (el archivo **completo**, ya en esta tarea: las pruebas t3 a t5 quedan en rojo hasta
  su tarea);
- `scripts/hefesto-empaquetar` (ejecutable).

Los stubs y el ayudante se copian **tal cual**.

`tests/stubs/empaquetar-docker`:
```bash
#!/usr/bin/env bash
# Stub de docker para tests/hefesto-empaquetar.bats. Registra "docker <args>" en STUB_LOG.
#   compose … config …              imprime el archivo STUB_COMPOSE_CONFIG (JSON) y sale con STUB_CONFIG_RC (0)
#   buildx imagetools inspect <ref> imprime un descriptor con digest sha256:<sha256 del texto de ref> y sale con 0; si
#                                   <ref> está en STUB_DIGEST_FALLA (palabras), sale con 1 sin imprimir nada
printf 'docker %s\n' "$*" >> "${STUB_LOG:?}"
if [[ ${1:-} == compose ]]; then
  for a in "$@"; do
    if [[ $a == config ]]; then
      [[ -z ${STUB_COMPOSE_CONFIG:-} ]] || cat -- "$STUB_COMPOSE_CONFIG"
      exit "${STUB_CONFIG_RC:-0}"
    fi
  done
  exit 0
fi
if [[ ${1:-} == buildx && ${2:-} == imagetools && ${3:-} == inspect ]]; then
  ref=${4:?}
  [[ " ${STUB_DIGEST_FALLA:-} " == *" $ref "* ]] && exit 1
  printf '{"mediaType":"application/vnd.oci.image.index.v1+json","digest":"sha256:%s","size":1}\n' \
    "$(printf '%s' "$ref" | sha256sum | cut -d' ' -f1)"
  exit 0
fi
exit 0
```

`tests/stubs/empaquetar-cosign`:
```bash
#!/usr/bin/env bash
# Stub de cosign para tests/hefesto-empaquetar.bats. Registra "cosign <args>" en STUB_LOG y, si el entorno trae
# COSIGN_PRIVATE_KEY o COSIGN_PASSWORD, agrega « clave=presente» / « password=presente» (nunca el valor).
#   verify …                       sale con STUB_VERIFY_RC (0)
#   verify-attestation …           imprime un sobre DSSE con un predicado CycloneDX y sale con STUB_ATT_RC (0); con
#                                  STUB_ATT_MALO=1 el predicado es de otro tipo
#   sign-blob … --bundle <B> <blob> escribe un bundle falso en <B> y sale con STUB_SIGN_RC (0)
#   verify-blob …                  sale con STUB_VERIFY_BLOB_RC (0)
extra=""
[[ -z ${COSIGN_PRIVATE_KEY:-} ]] || extra+=" clave=presente"
[[ -z ${COSIGN_PASSWORD:-} ]] || extra+=" password=presente"
printf 'cosign %s%s\n' "$*" "$extra" >> "${STUB_LOG:?}"
case ${1:-} in
  verify) exit "${STUB_VERIFY_RC:-0}" ;;
  verify-attestation)
    rc=${STUB_ATT_RC:-0}
    ((rc == 0)) || exit "$rc"
    if [[ ${STUB_ATT_MALO:-0} == 1 ]]; then
      stmt='{"_type":"https://in-toto.io/Statement/v1","predicateType":"https://slsa.dev/provenance/v1","predicate":{}}'
    else
      stmt='{"_type":"https://in-toto.io/Statement/v1","predicateType":"https://cyclonedx.org/bom","predicate":{"bomFormat":"CycloneDX","specVersion":"1.6","components":[]}}'
    fi
    printf '{"payloadType":"application/vnd.in-toto+json","payload":"%s","signatures":[]}\n' \
      "$(printf '%s' "$stmt" | base64 -w0)"
    exit 0
    ;;
  sign-blob)
    rc=${STUB_SIGN_RC:-0}
    ((rc == 0)) || exit "$rc"
    bundle=""
    while (($#)); do
      [[ $1 == --bundle ]] && bundle=${2:-}
      shift
    done
    [[ -n $bundle ]] || exit 9
    printf '{"mediaType":"application/vnd.dev.sigstore.bundle.v0.3+json"}\n' > "$bundle"
    exit 0
    ;;
  verify-blob) exit "${STUB_VERIFY_BLOB_RC:-0}" ;;
esac
exit 0
```

`tests/stubs/empaquetar-sops`:
```bash
#!/usr/bin/env bash
# Stub de sops para tests/hefesto-empaquetar.bats. Registra "sops <args>" en STUB_LOG. «decrypt --extract <ruta>
# <archivo>» imprime un valor FALSO del entorno (STUB_CLAVE o STUB_PASSWORD: el repo no guarda literales con forma de
# secreto) y sale con STUB_SOPS_RC (0); cualquier otra ruta sale con 1.
printf 'sops %s\n' "$*" >> "${STUB_LOG:?}"
rc=${STUB_SOPS_RC:-0}
((rc == 0)) || exit "$rc"
case "$*" in
  *'["paquetes_cosign"]["clave_privada"]'*) printf '%s\n' "${STUB_CLAVE:?}" ;;
  *'["paquetes_cosign"]["password"]'*) printf '%s\n' "${STUB_PASSWORD:?}" ;;
  *) exit 1 ;;
esac
```

`tests/stubs/empaquetar-tar-falla`:
```bash
#!/usr/bin/env bash
# Stub de tar que falla (tests/hefesto-empaquetar.bats): deja vacío el .tar.gz de destino, como un disco lleno, y sale
# con 2. Registra "tar <args>" en STUB_LOG.
printf 'tar %s\n' "$*" >> "${STUB_LOG:?}"
for a in "$@"; do
  [[ $a != *.tar.gz ]] || : > "$a"
done
exit 2
```

`tests/stubs/paquete-chown`:
```bash
#!/usr/bin/env bash
# Stub de chown para tests/paquete-instalar.bats: registra "chown <args>" en STUB_LOG y no cambia nada (los tests no
# corren como root).
printf 'chown %s\n' "$*" >> "${STUB_LOG:?}"
```

`tests/empaquetar-ayudante.bash`:
```bash
# Utilidades de tests/hefesto-empaquetar.bats y tests/paquete-instalar.bats (plan desplegar-paquete). Se cargan con
# `load empaquetar-ayudante` DESPUÉS de `load ayudante`: arman un INFRA_REPO falso con la isla «demo», un proyecto con
# su compose endurecido y los stubs de docker, cosign y sops. Ningún valor con forma de secreto vive en el repo: los
# falsos se construyen aquí, en tiempo de ejecución.
E="$RAIZ/scripts/hefesto-empaquetar"
NOMBRE=hefesto-demo-v1.2.3

preparar_empaquetar() {
  export INFRA_REPO="$BATS_TEST_TMPDIR/infra" STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log" SERVIDOR=contabo
  export DOCKER_BIN="$RAIZ/tests/stubs/empaquetar-docker" COSIGN_BIN="$RAIZ/tests/stubs/empaquetar-cosign"
  export SOPS_BIN="$RAIZ/tests/stubs/empaquetar-sops"
  unset ISLA_COMPOSE_ARCHIVOS TAR_BIN GITLEAKS_BIN CHOWN_BIN PAQUETES_SECRETOS PAQUETES_CLAVE_PUBLICA
  STUB_CLAVE="clave-falsa-$(printf 'K%.0s' {1..40})"
  STUB_PASSWORD="pass-falsa-$(printf 'P%.0s' {1..24})"
  export STUB_CLAVE STUB_PASSWORD
  PROYECTO="$BATS_TEST_TMPDIR/proyecto"
  SALIDA="$BATS_TEST_TMPDIR/salida"
  mkdir -p "$INFRA_REPO/group_vars/contabo" "$INFRA_REPO/llaves" "$PROYECTO"
  : > "$STUB_LOG"
  printf -- '-----BEGIN PUBLIC KEY-----\nclave-publica-de-prueba\n-----END PUBLIC KEY-----\n' \
    > "$INFRA_REPO/llaves/hefesto-paquetes.cosign.pub"
  cat > "$INFRA_REPO/group_vars/contabo/vars.yml" <<'YAML'
islas_activo: true
islas_lista:
  - slug: portal
    uid: 2101
    puerto: 18001
    subred: 10.210.1.0/24
    repo: buguenocesar92/hefesto-portal
  - slug: demo
    entrada: tunel
    uid: 2190
    puerto: 18090
    subred: 10.210.90.0/24
    dominio: demo.hefesto-studio.cl
    repo: buguenocesar92/demo-api
    env:
      HEFESTO_ZONA: zona-interna-de-prueba.cl
      ADMIN_ALLOWED_CIDRS: 10.77.0.0/24
    secretos_requeridos: [APP_KEY, DB_PASSWORD, REDIS_PASSWORD, AWS_SECRET_ACCESS_KEY]
    secretos_archivos:
      app:
        uid: 82
        gid: 82
        archivos: {app_key: APP_KEY, db_password: DB_PASSWORD, aws_secret_access_key: AWS_SECRET_ACCESS_KEY}
      db: {uid: 70, gid: 70, archivos: {db_password: DB_PASSWORD}}
YAML
  cat > "$PROYECTO/docker-compose.endurecido.yml" <<'YAML'
services:
  api:
    image: ghcr.io/buguenocesar92/demo-api:${APP_REVISION}
    env_file: ${ISLA_ENV_FILE:-.env}
    ports: ["${ISLA_BIND_IP}:${ISLA_PUERTO}:8000"]
    environment:
      HEFESTO_ZONA: ${HEFESTO_ZONA}
      REDIS_PASSWORD: ${REDIS_PASSWORD}
    secrets: [app_key, db_password]
  db:
    image: postgres:17-alpine
    secrets: [db_password]
secrets:
  app_key: {file: "${ISLA_SECRETOS}/app/app_key"}
  db_password: {file: "${ISLA_SECRETOS}/db/db_password"}
YAML
  jq -n '{name: "demo", services: {api: {image: "ghcr.io/buguenocesar92/demo-api:v1.2.3"},
                                    db: {image: "postgres:17-alpine"}}}' > "$BATS_TEST_TMPDIR/config.json"
  export STUB_COMPOSE_CONFIG="$BATS_TEST_TMPDIR/config.json"
}

# isla_como_archivo ['<json>']: copia la isla demo de islas_lista a islas/demo.yml, con los campos del JSON encima.
isla_como_archivo() {
  mkdir -p "$INFRA_REPO/islas"
  python3 -I - "$INFRA_REPO/group_vars/contabo/vars.yml" "$INFRA_REPO/islas/demo.yml" "${1:-}" <<'PY'
import json, sys, yaml
v = yaml.safe_load(open(sys.argv[1], encoding="utf-8"))
isla = next(i for i in v["islas_lista"] if i["slug"] == "demo")
isla.update(json.loads(sys.argv[3] or "{}"))
yaml.safe_dump(isla, open(sys.argv[2], "w", encoding="utf-8"), sort_keys=False)
PY
}

# armar [opciones extra]: el comando completo sobre la isla demo, etiqueta v1.2.3, salida en $SALIDA.
armar() { run "$E" demo --proyecto "$PROYECTO" --etiqueta v1.2.3 --salida "$SALIDA" "$@"; }

# abrir: extrae el paquete publicado en $ABIERTO; $P es su carpeta raíz.
abrir() {
  ABIERTO="$BATS_TEST_TMPDIR/abierto"
  rm -rf "$ABIERTO"
  mkdir -p "$ABIERTO"
  tar -xzf "$SALIDA/$NOMBRE.tar.gz" -C "$ABIERTO"
  P="$ABIERTO/$NOMBRE"
}

# sin_publicar: nada quedó en la salida (ni el paquete, ni su sha256, ni su firma, ni la carpeta de trabajo) y no se
# llegó a firmar.
sin_publicar() {
  [ -z "$(ls -A "$SALIDA" 2>/dev/null)" ]
  if grep -q '^cosign sign-blob' "$STUB_LOG"; then false; fi
}

# paquete_a_mano: un paquete abierto en $P con la forma del contrato (plan, Tarea 2), sin pasar por hefesto-empaquetar.
paquete_a_mano() {
  P="$BATS_TEST_TMPDIR/paquete/$NOMBRE"
  mkdir -p "$P"
  install -m 0755 "$RAIZ/docs/plantillas/paquete/instalar.sh" "$P/instalar.sh"
  # shellcheck disable=SC2016
  printf 'services:\n  api:\n    image: ghcr.io/buguenocesar92/demo-api:${APP_REVISION}\n' \
    > "$P/docker-compose.endurecido.yml"
  printf 'services:\n  api:\n    image: ghcr.io/buguenocesar92/demo-api@sha256:%s\n' "$(printf 'a%.0s' {1..64})" \
    > "$P/docker-compose.imagenes.yml"
  printf '[]\n' > "$P/imagenes.lock.json"
  printf '# plantilla\nAPP_REVISION=\nHEFESTO_ZONA=\nISLA_SECRETOS=\nREDIS_PASSWORD=\n' > "$P/env.plantilla"
  cat > "$P/secretos.json" <<'JSON'
[{"nombre":"APP_KEY","formato":"app_key","archivos":[{"consumidor":"app","archivo":"app_key","uid":82,"gid":82,"modo":"0400"}]},
 {"nombre":"AWS_SECRET_ACCESS_KEY","formato":"externo","archivos":[{"consumidor":"app","archivo":"aws_secret_access_key","uid":82,"gid":82,"modo":"0400"}]},
 {"nombre":"DB_PASSWORD","formato":"alnum48","archivos":[{"consumidor":"app","archivo":"db_password","uid":82,"gid":82,"modo":"0400"},{"consumidor":"db","archivo":"db_password","uid":70,"gid":70,"modo":"0440"}]},
 {"nombre":"REDIS_PASSWORD","formato":"alnum48","archivos":[]}]
JSON
  manifiesto_a_mano
}

# manifiesto_a_mano: (re)escribe $P/manifiesto.json con el sha256 de cada archivo del paquete.
manifiesto_a_mano() {
  (cd "$P" && find . -type f ! -name manifiesto.json | sed 's|^\./||' | LC_ALL=C sort | while IFS= read -r f; do
    sha256sum -- "$f"
  done) | jq -Rn '{version: 1, slug: "demo", repo: "buguenocesar92/demo-api", etiqueta: "v1.2.3",
                   creado_el: "2026-11-28T00:00:00Z", compose: ["docker-compose.endurecido.yml"],
                   archivos: [inputs | capture("^(?<s>[0-9a-f]{64})  (?<f>.+)$") | {ruta: .f, sha256: .s}]}' > "$P/manifiesto.json"
}
```

`tests/hefesto-empaquetar.bats` (completo):
```bash
#!/usr/bin/env bats
# scripts/hefesto-empaquetar (plan desplegar-paquete; spec hefesto-desplegar §4.8): paquete firmado de una isla para el
# servidor propio de un cliente. docker, cosign, sops y tar simulados (tests/stubs/empaquetar-*); gitleaks real sobre el
# contenido. Nunca toca GHCR, Rekor, el sops real ni un dockerd. El prefijo tN es la tarea N del plan.
bats_require_minimum_version 1.5.0
load ayudante
load empaquetar-ayudante

setup() { preparar_empaquetar; }

# --- Tarea 1: uso, definición de la isla y prerrequisitos -------------------------------------------------------------

@test "t1 uso: sin argumentos, slug o etiqueta inválidos, latest, opción desconocida o sin --proyecto salen con 2" {
  run "$E"
  [ "$status" -eq 2 ]
  run "$E" ../demo --proyecto "$PROYECTO" --etiqueta v1.2.3
  [ "$status" -eq 2 ]
  run "$E" demo --proyecto "$PROYECTO" --etiqueta latest
  [ "$status" -eq 2 ]
  run "$E" demo --proyecto "$PROYECTO" --etiqueta 'v1;rm'
  [ "$status" -eq 2 ]
  run "$E" demo --proyecto "$PROYECTO" --etiqueta v1.2.3 --otra
  [ "$status" -eq 2 ]
  run "$E" demo --etiqueta v1.2.3
  [ "$status" -eq 2 ]
  run "$E" demo --proyecto "$PROYECTO" --etiqueta v1.2.3 --externo 'A B'
  [ "$status" -eq 2 ]
  [ ! -s "$STUB_LOG" ]
}

@test "t1 isla: una isla que no está en islas/<slug>.yml ni en islas_lista es isla_no_encontrada (2, JSON)" {
  run "$E" otra --proyecto "$PROYECTO" --etiqueta v1.2.3 --salida "$SALIDA" --json
  [ "$status" -eq 2 ]
  [ "$(jq -r '"\(.ok) \(.error)"' <<<"$output")" = "false isla_no_encontrada" ]
  [ ! -s "$STUB_LOG" ]
}

@test "t1 isla: entidad distinta de hefesto se rechaza, venga de islas/<slug>.yml o de islas_lista" {
  isla_como_archivo '{"entidad": "muni"}'
  run "$E" demo --proyecto "$PROYECTO" --etiqueta v1.2.3 --salida "$SALIDA" --json
  [ "$status" -eq 2 ]
  [ "$(jq -r .error <<<"$output")" = entidad_no_hefesto ]
  rm -r "$INFRA_REPO/islas"
  sed -i 's/^  - slug: demo$/&\n    entidad: muni/' "$INFRA_REPO/group_vars/contabo/vars.yml"
  run "$E" demo --proyecto "$PROYECTO" --etiqueta v1.2.3 --salida "$SALIDA" --json
  [ "$status" -eq 2 ]
  [ "$(jq -r .error <<<"$output")" = entidad_no_hefesto ]
  [ ! -s "$STUB_LOG" ]
}

@test "t1 isla: islas/<slug>.yml con otro slug, o un repo que no es <dueño>/<nombre>, es isla_invalida" {
  isla_como_archivo '{"slug": "otra"}'
  run "$E" demo --proyecto "$PROYECTO" --etiqueta v1.2.3 --salida "$SALIDA" --json
  [ "$status" -eq 2 ]
  [ "$(jq -r .error <<<"$output")" = isla_invalida ]
  isla_como_archivo '{"repo": "x; rm -rf /"}'
  run "$E" demo --proyecto "$PROYECTO" --etiqueta v1.2.3 --salida "$SALIDA" --json
  [ "$status" -eq 2 ]
  [ "$(jq -r .error <<<"$output")" = isla_invalida ]
}

@test "t1 prerrequisitos: sin llaves/hefesto-paquetes.cosign.pub no arma nada (falta_clave_publica)" {
  rm "$INFRA_REPO/llaves/hefesto-paquetes.cosign.pub"
  run "$E" demo --proyecto "$PROYECTO" --etiqueta v1.2.3 --salida "$SALIDA" --json
  [ "$status" -eq 2 ]
  [ "$(jq -r .error <<<"$output")" = falta_clave_publica ]
  [ ! -s "$STUB_LOG" ]
}

@test "t1 prerrequisitos: sin el compose en el proyecto, o con un nombre de compose con ruta, es proyecto_invalido" {
  ISLA_COMPOSE_ARCHIVOS="../fuera.yml" run "$E" demo --proyecto "$PROYECTO" --etiqueta v1.2.3 --salida "$SALIDA" --json
  [ "$status" -eq 2 ]
  [ "$(jq -r .error <<<"$output")" = proyecto_invalido ]
  rm "$PROYECTO/docker-compose.endurecido.yml"
  run "$E" demo --proyecto "$PROYECTO" --etiqueta v1.2.3 --salida "$SALIDA" --json
  [ "$status" -eq 2 ]
  [ "$(jq -r .error <<<"$output")" = proyecto_invalido ]
  [ ! -s "$STUB_LOG" ]
}

@test "t1 prerrequisitos: una herramienta ausente es falta_herramienta y la nombra" {
  COSIGN_BIN="$BATS_TEST_TMPDIR/no-existe" run "$E" demo --proyecto "$PROYECTO" --etiqueta v1.2.3 --salida "$SALIDA" --json
  [ "$status" -eq 2 ]
  [ "$(jq -r .error <<<"$output")" = falta_herramienta ]
  [[ "$(jq -r .detalle <<<"$output")" == *cosign* ]]
  [ ! -s "$STUB_LOG" ]
}

@test "t1 sin --json el error va a stderr como «error: <código>: <detalle>» y stdout queda vacío" {
  run --separate-stderr "$E" otra --proyecto "$PROYECTO" --etiqueta v1.2.3 --salida "$SALIDA"
  [ "$status" -eq 2 ]
  [ -z "$output" ]
  [[ "$stderr" == 'error: isla_no_encontrada: '* ]]
}

# --- Tarea 3: el paquete (contenido, imágenes por digest, firma) ------------------------------------------------------

@test "t3 arma, firma y publica tar.gz, .sha256 y .sigstore.json; PAQUETE_OK trae el sha256 real y cómo verificar" {
  armar
  [ "$status" -eq 0 ]
  local sha
  sha=$(sha256sum "$SALIDA/$NOMBRE.tar.gz" | cut -d' ' -f1)
  [[ "$output" == *"PAQUETE_OK slug=demo etiqueta=v1.2.3 sha256=$sha archivo=$SALIDA/$NOMBRE.tar.gz"* ]]
  [ -s "$SALIDA/$NOMBRE.tar.gz.sigstore.json" ]
  (cd "$SALIDA" && sha256sum -c "$NOMBRE.tar.gz.sha256")
  [[ "$output" == *"sha256sum -c $NOMBRE.tar.gz.sha256"* ]]
  [[ "$output" == *"cosign verify-blob --key hefesto-paquetes.cosign.pub --bundle $NOMBRE.tar.gz.sigstore.json $NOMBRE.tar.gz"* ]]
  [ -z "$(find "$SALIDA" -name '.trabajo-*')" ]
}

@test "t3 contenido: exactamente los archivos del contrato, todos bajo la carpeta del paquete, instalar.sh ejecutable" {
  armar
  [ "$status" -eq 0 ]
  diff <(tar -tzf "$SALIDA/$NOMBRE.tar.gz" | LC_ALL=C sort) <(printf "$NOMBRE/%s\n" '' docker-compose.endurecido.yml \
    docker-compose.imagenes.yml env.plantilla imagenes.lock.json instalar.sh manifiesto.json sbom/ sbom/api.cdx.json \
    secretos.json | LC_ALL=C sort)
  abrir
  [ -x "$P/instalar.sh" ]
  cmp "$P/instalar.sh" "$RAIZ/docs/plantillas/paquete/instalar.sh"
  cmp "$P/docker-compose.endurecido.yml" "$PROYECTO/docker-compose.endurecido.yml"
}

@test "t3 imágenes: todas fijadas por digest en docker-compose.imagenes.yml e imagenes.lock.json; SBOM solo de las propias" {
  armar
  [ "$status" -eq 0 ]
  abrir
  local d_api d_db
  d_api=$(printf '%s' 'ghcr.io/buguenocesar92/demo-api:v1.2.3' | sha256sum | cut -d' ' -f1)
  d_db=$(printf '%s' 'postgres:17-alpine' | sha256sum | cut -d' ' -f1)
  run python3 -I -c 'import json, sys, yaml; print(json.dumps(yaml.safe_load(open(sys.argv[1]))))' \
    "$P/docker-compose.imagenes.yml"
  [ "$status" -eq 0 ]
  [ "$(jq -r .services.api.image <<<"$output")" = "ghcr.io/buguenocesar92/demo-api@sha256:$d_api" ]
  [ "$(jq -r .services.db.image <<<"$output")" = "postgres@sha256:$d_db" ]
  jq -e --arg a "$d_api" --arg d "$d_db" '. == [
    {"servicio": "api", "referencia": "ghcr.io/buguenocesar92/demo-api:v1.2.3",
     "fijada": ("ghcr.io/buguenocesar92/demo-api@sha256:" + $a), "propia": true, "sbom": "sbom/api.cdx.json"},
    {"servicio": "db", "referencia": "postgres:17-alpine", "fijada": ("postgres@sha256:" + $d), "propia": false,
     "sbom": null}]' "$P/imagenes.lock.json"
  jq -e '.bomFormat == "CycloneDX"' "$P/sbom/api.cdx.json"
}

@test "t3 firma de imágenes: verify y verify-attestation de las propias con la identidad del workflow del repo" {
  armar
  [ "$status" -eq 0 ]
  local fij id
  fij="ghcr.io/buguenocesar92/demo-api@sha256:$(printf '%s' 'ghcr.io/buguenocesar92/demo-api:v1.2.3' | sha256sum | cut -d' ' -f1)"
  id='--certificate-identity-regexp ^https://github\.com/buguenocesar92/demo-api/\.github/workflows/[^@]+@refs/heads/(main|develop)$ --certificate-oidc-issuer https://token.actions.githubusercontent.com'
  grep -qxF "cosign verify $id $fij" "$STUB_LOG"
  grep -qxF "cosign verify-attestation --type cyclonedx $id $fij" "$STUB_LOG"
  if grep -q '^cosign verify.*postgres' "$STUB_LOG"; then false; fi
}

@test "t3 firma del paquete: clave de sops por entorno (env://), --yes y --bundle; luego verify-blob con la pública" {
  armar
  [ "$status" -eq 0 ]
  grep -qxF "sops decrypt --extract [\"paquetes_cosign\"][\"clave_privada\"] $INFRA_REPO/group_vars/contabo/secretos.sops.yaml" "$STUB_LOG"
  grep -qxF "sops decrypt --extract [\"paquetes_cosign\"][\"password\"] $INFRA_REPO/group_vars/contabo/secretos.sops.yaml" "$STUB_LOG"
  grep -qE "^cosign sign-blob --yes --key env://COSIGN_PRIVATE_KEY --bundle [^ ]+/$NOMBRE\.tar\.gz\.sigstore\.json [^ ]+/$NOMBRE\.tar\.gz clave=presente password=presente$" "$STUB_LOG"
  grep -qE "^cosign verify-blob --key [^ ]+/llaves/hefesto-paquetes\.cosign\.pub --bundle [^ ]+/$NOMBRE\.tar\.gz\.sigstore\.json [^ ]+/$NOMBRE\.tar\.gz$" "$STUB_LOG"
  # La clave solo la ve sign-blob: ninguna otra llamada a cosign la recibe por el entorno.
  [ "$(grep -c 'clave=presente' "$STUB_LOG")" -eq 1 ]
}

@test "t3 env.plantilla: solo nombres sin valor (compose + env de la isla + secretos que van al .env); ningún valor viaja" {
  armar
  [ "$status" -eq 0 ]
  abrir
  run grep -vE '^(#.*|[A-Za-z_][A-Za-z0-9_]*=)$' "$P/env.plantilla"
  [ "$status" -eq 1 ]
  diff <(grep -v '^#' "$P/env.plantilla") <(printf '%s=\n' ADMIN_ALLOWED_CIDRS APP_REVISION HEFESTO_ZONA ISLA_BIND_IP \
    ISLA_ENV_FILE ISLA_PUERTO ISLA_SECRETOS REDIS_PASSWORD)
  run grep -rF -e zona-interna-de-prueba.cl -e 10.77.0.0 -e 10.210.90 "$P"
  [ "$status" -eq 1 ]
}

@test "t3 secretos.json: nombre, formato y archivos destino de cada secreto, sin valores; --externo marca uno más" {
  armar
  [ "$status" -eq 0 ]
  abrir
  jq -e '. == [
    {"nombre": "APP_KEY", "formato": "app_key",
     "archivos": [{"consumidor": "app", "archivo": "app_key", "uid": 82, "gid": 82, "modo": "0400"}]},
    {"nombre": "AWS_SECRET_ACCESS_KEY", "formato": "externo",
     "archivos": [{"consumidor": "app", "archivo": "aws_secret_access_key", "uid": 82, "gid": 82, "modo": "0400"}]},
    {"nombre": "DB_PASSWORD", "formato": "alnum48",
     "archivos": [{"consumidor": "app", "archivo": "db_password", "uid": 82, "gid": 82, "modo": "0400"},
                  {"consumidor": "db", "archivo": "db_password", "uid": 70, "gid": 70, "modo": "0400"}]},
    {"nombre": "REDIS_PASSWORD", "formato": "alnum48", "archivos": []}]' "$P/secretos.json"
  rm -r "$SALIDA"
  armar --externo REDIS_PASSWORD
  [ "$status" -eq 0 ]
  abrir
  [ "$(jq -r '.[] | select(.nombre == "REDIS_PASSWORD") | .formato' "$P/secretos.json")" = externo ]
}

@test "t3 manifiesto.json: versión, isla, etiqueta, compose y el sha256 de cada archivo del paquete" {
  armar
  [ "$status" -eq 0 ]
  abrir
  jq -e '.version == 1 and .slug == "demo" and .etiqueta == "v1.2.3" and .repo == "buguenocesar92/demo-api"
         and .compose == ["docker-compose.endurecido.yml"] and (.creado_el | test("^[0-9]{4}-[0-9]{2}-[0-9]{2}T"))' \
    "$P/manifiesto.json"
  [ "$(jq -r '[.archivos[].ruta] | join(" ")' "$P/manifiesto.json")" = \
    "docker-compose.endurecido.yml docker-compose.imagenes.yml env.plantilla imagenes.lock.json instalar.sh sbom/api.cdx.json secretos.json" ]
  (cd "$P" && jq -r '.archivos[] | "\(.sha256)  \(.ruta)"' manifiesto.json | sha256sum -c -)
}

@test "t3 islas/<slug>.yml manda sobre islas_lista (acepta las dos fuentes)" {
  isla_como_archivo '{"env": {"SOLO_EN_ARCHIVO": "valor-de-prueba"}}'
  armar
  [ "$status" -eq 0 ]
  abrir
  grep -qx 'SOLO_EN_ARCHIVO=' "$P/env.plantilla"
  if grep -q 'ADMIN_ALLOWED_CIDRS' "$P/env.plantilla"; then false; fi
}

@test "t3 el paquete no contiene nada parecido a un secreto: gitleaks sobre el contenido abierto y la salida" {
  armar
  [ "$status" -eq 0 ]
  abrir
  run gitleaks detect --no-git --no-banner --no-color --redact --config "$RAIZ/.gitleaks.toml" --source "$ABIERTO"
  [ "$status" -eq 0 ]
  run gitleaks detect --no-git --no-banner --no-color --redact --config "$RAIZ/.gitleaks.toml" --source "$SALIDA"
  [ "$status" -eq 0 ]
  run grep -rF -e "$STUB_CLAVE" -e "$STUB_PASSWORD" "$ABIERTO" "$SALIDA" "$STUB_LOG"
  [ "$status" -eq 1 ]
}

# --- Tarea 4: falla cerrada, idempotencia y salida --json -------------------------------------------------------------

@test "t4 un compose con algo parecido a un secreto corta el paquete (5 secreto_detectado) sin mostrarlo ni publicar" {
  printf '# %s\n' "AGE-SECRET-KEY-1$(printf 'Q%.0s' {1..58})" >> "$PROYECTO/docker-compose.endurecido.yml"
  armar --json
  [ "$status" -eq 5 ]
  [ "$(jq -r .error <<<"$output")" = secreto_detectado ]
  [[ "$(jq -r .detalle <<<"$output")" == *docker-compose.endurecido.yml* ]]
  [[ "$output" != *AGE-SECRET-KEY* ]] || false
  sin_publicar
}

@test "t4 firma de imagen inválida (4 firma_imagen_invalida) o SBOM que no es CycloneDX (4 sbom_invalido): nada se publica" {
  STUB_VERIFY_RC=1 armar --json
  [ "$status" -eq 4 ]
  [ "$(jq -r .error <<<"$output")" = firma_imagen_invalida ]
  [[ "$(jq -r .detalle <<<"$output")" == *api* ]]
  sin_publicar
  STUB_ATT_MALO=1 armar --json
  [ "$status" -eq 4 ]
  [ "$(jq -r .error <<<"$output")" = sbom_invalido ]
  sin_publicar
}

@test "t4 clave no disponible en sops, sign-blob o verify-blob fallidos salen con 4 y no publican nada" {
  STUB_SOPS_RC=1 armar --json
  [ "$status" -eq 4 ]
  [ "$(jq -r .error <<<"$output")" = clave_no_disponible ]
  sin_publicar
  STUB_SIGN_RC=1 armar --json
  [ "$status" -eq 4 ]
  [ "$(jq -r .error <<<"$output")" = firma_fallida ]
  [ -z "$(ls -A "$SALIDA" 2>/dev/null)" ]
  STUB_VERIFY_BLOB_RC=1 armar --json
  [ "$status" -eq 4 ]
  [ "$(jq -r .error <<<"$output")" = autoverificacion_fallida ]
  [ -z "$(ls -A "$SALIDA" 2>/dev/null)" ]
}

@test "t4 compose sin imagen (3 servicio_sin_imagen), digest que no resuelve (3 digest_no_resuelto) o tar que falla (6)" {
  jq -n '{services: {api: {build: {context: "."}}}}' > "$BATS_TEST_TMPDIR/build.json"
  STUB_COMPOSE_CONFIG="$BATS_TEST_TMPDIR/build.json" armar --json
  [ "$status" -eq 3 ]
  [ "$(jq -r .error <<<"$output")" = servicio_sin_imagen ]
  [[ "$(jq -r .detalle <<<"$output")" == *api* ]]
  sin_publicar
  STUB_DIGEST_FALLA="postgres:17-alpine" armar --json
  [ "$status" -eq 3 ]
  [ "$(jq -r .error <<<"$output")" = digest_no_resuelto ]
  sin_publicar
  TAR_BIN="$RAIZ/tests/stubs/empaquetar-tar-falla" armar --json
  [ "$status" -eq 6 ]
  [ "$(jq -r .error <<<"$output")" = empaquetado_fallido ]
  sin_publicar
}

@test "t4 idempotente: una segunda corrida no rehace ni vuelve a firmar (ya_existia); un paquete a medias es error" {
  armar --json
  [ "$status" -eq 0 ]
  local sha
  sha=$(jq -r .sha256 <<<"$output")
  armar --json
  [ "$status" -eq 0 ]
  jq -e --arg s "$sha" '.ok == true and .ya_existia == true and .sha256 == $s' <<<"$output"
  [ "$(grep -c '^cosign sign-blob' "$STUB_LOG")" -eq 1 ]
  [ "$(grep -c '^docker compose' "$STUB_LOG")" -eq 1 ]
  rm "$SALIDA/$NOMBRE.tar.gz.sigstore.json"
  armar --json
  [ "$status" -eq 2 ]
  [ "$(jq -r .error <<<"$output")" = paquete_incompleto ]
}

@test "t4 --json en éxito: sobre estable, sin secretos" {
  armar --json
  [ "$status" -eq 0 ]
  jq -e --arg a "$SALIDA/$NOMBRE.tar.gz" '.ok == true and .slug == "demo" and .etiqueta == "v1.2.3"
    and .archivo == $a and .firma == ($a + ".sigstore.json") and .ya_existia == false and .imagenes == 2
    and .sbom == 1 and (.sha256 | test("^[0-9a-f]{64}$")) and (.verificar | length) == 2' <<<"$output"
  [[ "$output" != *"$STUB_CLAVE"* && "$output" != *"$STUB_PASSWORD"* ]] || false
}

@test "t4 de punta a punta: el paquete armado se instala con su instalar.sh y solo pide el externo" {
  armar
  [ "$status" -eq 0 ]
  abrir
  export CHOWN_BIN="$RAIZ/tests/stubs/paquete-chown"
  run "$P/instalar.sh" --destino "$BATS_TEST_TMPDIR/destino"
  [ "$status" -eq 3 ]
  [[ "$output" == *'INSTALACION_INCOMPLETA faltan=AWS_SECRET_ACCESS_KEY'* ]]
}

# --- Tarea 5: Makefile y documentación --------------------------------------------------------------------------------

@test "t5 make empaquetar llama al comando con isla, proyecto, etiqueta y externos; rechaza vacíos y caracteres inválidos" {
  run env -u SERVIDOR make -n --no-print-directory empaquetar ISLA=calify PROYECTO=../calify-fit-api REVISION=v1.2.3 \
    EXTERNOS="AWS_ACCESS_KEY_ID SMTP_PASSWORD"
  [ "$status" -eq 0 ]
  [[ "$output" == *'scripts/hefesto-empaquetar calify --proyecto ../calify-fit-api --etiqueta v1.2.3 --externo AWS_ACCESS_KEY_ID --externo SMTP_PASSWORD'* ]]
  local malo
  for malo in "ISLA=a;b PROYECTO=x REVISION=v1" "ISLA=calify PROYECTO=x" "ISLA=calify REVISION=v1" \
    "ISLA=calify PROYECTO=x|id REVISION=v1" "ISLA=calify PROYECTO=x REVISION=v1 EXTERNOS=a;b"; do
    # shellcheck disable=SC2086
    run env -u SERVIDOR make -n --no-print-directory empaquetar $malo
    [ "$status" -ne 0 ]
  done
}

@test "t5 shellcheck cubre el comando, el instalador y sus stubs" {
  run make -n shellcheck
  [ "$status" -eq 0 ]
  local s
  for s in scripts/hefesto-empaquetar docs/plantillas/paquete/instalar.sh tests/stubs/empaquetar-docker \
    tests/stubs/empaquetar-cosign tests/stubs/empaquetar-sops tests/stubs/empaquetar-tar-falla tests/stubs/paquete-chown; do
    [[ "$output" == *" $s "* || "$output" == *" $s" ]]
  done
}

@test "t5 README: documenta make empaquetar y la verificación del cliente, y separa bundle-empaquetar del paquete de isla" {
  grep -qF 'make empaquetar ISLA=' README.md
  grep -qF 'cosign verify-blob --key hefesto-paquetes.cosign.pub --bundle' README.md
  grep -qF 'sha256sum -c' README.md
  grep -qF 'paquetes_cosign' README.md
  grep -qF 'bundle-empaquetar' README.md
  grep -qF 'no es el paquete de isla' Makefile
}
```

**Qué implementar en `scripts/hefesto-empaquetar`.** Solo hasta los prerrequisitos.
- Cabecera con `set -uo pipefail` y `export LC_ALL=C`.
- `RAIZ="${INFRA_REPO:-<repo del script>}"` y `CODIGO="<repo del script>"`.
- Una función `fallar <rc> <código> <detalle>`:
  - borra la carpeta de trabajo si existe;
  - con `--json`, imprime el JSON del error por stdout (con `jq -cn --arg`);
  - sin `--json`, imprime `error: <código>: <detalle>` por stderr;
  - sale con `<rc>`.
- `--json` se detecta **antes** de validar, para que un error de uso también salga en JSON.
- Orden obligatorio, y en todos estos pasos **nada llama a docker, cosign ni sops** (los tests exigen `STUB_LOG`
  vacío):
  1. argumentos: slug, etiqueta, `--proyecto` y `--externo`;
  2. `SERVIDOR` válido (`^[a-z0-9][a-z0-9-]*$`);
  3. la isla: `islas/<slug>.yml` si existe; si no, `group_vars/$SERVIDOR/vars.yml`;
  4. `entidad` (por omisión `hefesto`) y `repo` (`^[A-Za-z0-9-]{1,39}/[A-Za-z0-9._-]{1,100}$`);
  5. herramientas: `command -v` de `$DOCKER`, `$COSIGN`, `$SOPS`, `$TAR`, `$GITLEAKS`, `python3`, `jq` y
     `sha256sum`. El detalle de `falta_herramienta` lleva el **nombre** de la herramienta (`cosign (<ruta>)`);
  6. la clave pública (`-s`);
  7. cada compose: el nombre cumple `^[A-Za-z0-9][A-Za-z0-9._-]{0,99}$` y existe en `--proyecto`.
- La isla se carga con PyYAML, sin yq, porque el repo no usa yq. Un `python3 -I - "$fuente" "$slug"` con este cuerpo:
  ```python
  import json, sys, yaml
  ruta, slug = sys.argv[1], sys.argv[2]
  try:
      d = yaml.safe_load(open(ruta, encoding="utf-8")) or {}
  except FileNotFoundError:
      sys.exit(3)
  if isinstance(d, dict) and "islas_lista" in d:
      d = next((i for i in d.get("islas_lista") or [] if isinstance(i, dict) and i.get("slug") == slug), None)
      if d is None:
          sys.exit(3)
  if not isinstance(d, dict) or d.get("slug") != slug:
      sys.exit(4)
  json.dump(d, sys.stdout)
  ```
  La salida 3 es `isla_no_encontrada`. Cualquier otra distinta de 0 es `isla_invalida`.
- Después de los prerrequisitos, en esta tarea el script puede terminar con `fallar 6 empaquetado_fallido "pendiente"`.
  La Tarea 3 lo reemplaza.

**Verificación.**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-paquete 1 --rojo 'bats --filter "^t1 " tests/hefesto-empaquetar.bats'   # antes de crear el script
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-paquete 1 'bats --filter "^t1 " tests/hefesto-empaquetar.bats && shellcheck scripts/hefesto-empaquetar tests/stubs/empaquetar-* tests/stubs/paquete-chown'
```
Lo esperado: `1..8` y 8 `ok`, y shellcheck sin salida.

**Criterios de aceptación.**
- Las 8 pruebas t1 pasan.
- Ningún error previo a docker invoca los stubs.
- `shellcheck` limpio.

## Tarea 2: `docs/plantillas/paquete/instalar.sh` (secretos generados en destino)

**Archivos.** Se crea `docs/plantillas/paquete/instalar.sh` (ejecutable) y se crea `tests/paquete-instalar.bats`,
completo:
```bash
#!/usr/bin/env bats
# docs/plantillas/paquete/instalar.sh (plan desplegar-paquete, Tarea 2): el instalador que viaja en el paquete firmado de
# una isla. Genera los secretos EN DESTINO (nunca vienen en el paquete), los deja con el uid de cada contenedor y nunca
# los imprime. chown simulado (tests/stubs/paquete-chown): los tests no corren como root.
bats_require_minimum_version 1.5.0
load ayudante
load empaquetar-ayudante

setup() {
  preparar_empaquetar
  export CHOWN_BIN="$RAIZ/tests/stubs/paquete-chown"
  paquete_a_mano
  D="$BATS_TEST_TMPDIR/destino"
}

instalar() { run "$P/instalar.sh" --destino "$D" "$@"; }

@test "t2 genera los secretos aleatorios en destino (archivos y .env) con modo y dueño del consumidor, sin imprimirlos" {
  instalar
  [ "$status" -eq 3 ]
  [[ "$output" == *'INSTALACION_INCOMPLETA faltan=AWS_SECRET_ACCESS_KEY'* ]]
  [[ "$output" == *'--pegar AWS_SECRET_ACCESS_KEY'* ]]
  local app db redis
  app=$(cat "$D/secretos/app/app_key")
  [[ $app =~ ^base64:[A-Za-z0-9+/]{43}=$ ]]
  db=$(cat "$D/secretos/app/db_password")
  [[ $db =~ ^[A-Za-z0-9]{48}$ ]]
  [ "$(cat "$D/secretos/db/db_password")" = "$db" ]
  redis=$(sed -n 's/^REDIS_PASSWORD=//p' "$D/.env")
  [[ $redis =~ ^[A-Za-z0-9]{48}$ ]]
  [ "$(stat -c %a "$D/secretos/app/app_key")" = 400 ]
  [ "$(stat -c %a "$D/secretos/db/db_password")" = 440 ]
  [ "$(stat -c %a "$D/.env")" = 600 ]
  [ "$(stat -c %a "$D/secretos/app")" = 750 ]
  grep -qxF "chown 82:82 $D/secretos/app/app_key" "$STUB_LOG"
  grep -qxF "chown 70:70 $D/secretos/db/db_password" "$STUB_LOG"
  [ ! -e "$D/secretos/app/aws_secret_access_key" ]
  [[ "$output" != *"$app"* && "$output" != *"$db"* && "$output" != *"$redis"* ]] || false
  run grep -F -e "$db" -e "$redis" "$STUB_LOG"
  [ "$status" -eq 1 ]
}

@test "t2 .env sale de la plantilla con APP_REVISION e ISLA_SECRETOS del paquete; lo demás queda vacío para el cliente" {
  instalar
  [ "$status" -eq 3 ]
  grep -qx 'APP_REVISION=v1.2.3' "$D/.env"
  grep -qxF "ISLA_SECRETOS=$D/secretos" "$D/.env"
  grep -qx 'HEFESTO_ZONA=' "$D/.env"
  cmp "$D/docker-compose.endurecido.yml" "$P/docker-compose.endurecido.yml"
  cmp "$D/docker-compose.imagenes.yml" "$P/docker-compose.imagenes.yml"
}

@test "t2 idempotente: una segunda corrida no cambia ningún secreto ni el .env" {
  instalar
  local antes
  antes=$(cd "$D" && find . -type f | LC_ALL=C sort | xargs sha256sum)
  instalar
  [ "$status" -eq 3 ]
  [ "$(cd "$D" && find . -type f | LC_ALL=C sort | xargs sha256sum)" = "$antes" ]
}

@test "t2 --pegar carga un externo desde stdin sin mostrarlo y la instalación queda lista con el comando de arranque" {
  instalar
  local valor="externo-falso-$RANDOM$RANDOM"
  run "$P/instalar.sh" --destino "$D" --pegar AWS_SECRET_ACCESS_KEY <<<"$valor"
  [ "$status" -eq 0 ]
  [[ "$output" == *'SECRETO_CARGADO nombre=AWS_SECRET_ACCESS_KEY'* ]]
  [[ "$output" == *"INSTALACION_LISTA destino=$D"* ]]
  [[ "$output" == *"docker compose --project-directory $D --env-file $D/.env -f docker-compose.endurecido.yml -f docker-compose.imagenes.yml up -d"* ]]
  [ "$(cat "$D/secretos/app/aws_secret_access_key")" = "$valor" ]
  [[ "$output" != *"$valor"* ]] || false
}

@test "t2 --pegar rechaza un nombre que no está en secretos.json y un valor vacío (2)" {
  run "$P/instalar.sh" --destino "$D" --pegar OTRO <<<"x"
  [ "$status" -eq 2 ]
  run "$P/instalar.sh" --destino "$D" --pegar AWS_SECRET_ACCESS_KEY <<<""
  [ "$status" -eq 2 ]
}

@test "t2 un archivo del paquete alterado se detecta antes de tocar el destino (4)" {
  printf 'x\n' >> "$P/docker-compose.imagenes.yml"
  instalar
  [ "$status" -eq 4 ]
  [[ "$output" == *'INSTALAR_ALTERADO archivo=docker-compose.imagenes.yml'* ]]
  [ ! -e "$D" ]
}

@test "t2 un consumidor o archivo con ruta en secretos.json se rechaza (2) sin crear el destino" {
  jq '.[0].archivos[0].archivo = "../../etc/x"' "$P/secretos.json" > "$P/s.tmp"
  mv "$P/s.tmp" "$P/secretos.json"
  manifiesto_a_mano
  instalar
  [ "$status" -eq 2 ]
  [ ! -e "$D" ]
}

@test "t2 sin root y sin CHOWN_BIN se niega (2): los secretos llevan el uid de cada contenedor" {
  ((EUID != 0)) || skip "el test corre como root"
  unset CHOWN_BIN
  instalar
  [ "$status" -eq 2 ]
  [ ! -e "$D" ]
}
```

**Qué implementar.** Ver los contratos de `instalar.sh` arriba. Los fragmentos obligatorios:
- Cabecera con `set -euo pipefail` y `export LC_ALL=C`. `PAQ` es la carpeta del script y `CHOWN="${CHOWN_BIN:-chown}"`.
- **Antes de tocar el destino**, en este orden:
  1. argumentos;
  2. `jq`, `sha256sum` y `awk` presentes;
  3. root o `CHOWN_BIN`;
  4. integridad: por cada elemento de `.archivos` del manifiesto, la ruta cumple `^[A-Za-z0-9][A-Za-z0-9._/-]{0,200}$`
     y no lleva `..`, y el `sha256` coincide. Si no coincide: `echo "INSTALAR_ALTERADO archivo=<ruta>"; exit 4`;
  5. `slug` y `etiqueta` del manifiesto validados con las mismas regex del comando;
  6. `--destino` es absoluto;
  7. `secretos.json` validado **entero**:
     ```
     jq -e 'type == "array" and all(.[];
       (.nombre | test("^[A-Z_][A-Z0-9_]{0,63}$")) and (.formato | IN("app_key", "alnum48", "externo"))
       and all(.archivos[]; (.consumidor | test("^[a-z0-9][a-z0-9_-]{0,62}$")) and (.archivo | test("^[a-z0-9][a-z0-9_.-]{0,62}$"))
           and (.archivo | contains("..") | not) and (.uid | type == "number") and (.gid | type == "number")
           and (.modo | test("^0[0-7]{3}$"))))'
     ```
  8. con `--pegar`: el nombre está en `secretos.json` y **el valor se lee de stdin ya en este punto**
     (`IFS= read -r -s` si es una tty, `IFS= read -r` si no). Vacío es salida 2 y no se escribe nada.
- `umask 077`. Se crean `install -d -m 0750 <destino> <destino>/secretos`. Los compose de `.compose[]` y
  `docker-compose.imagenes.yml` se copian con `install -m 0644`. `.env` queda en 0600.
- `.env`:
  - lo que ya tiene valor no se toca nunca;
  - los nombres de `env.plantilla` que faltan se agregan vacíos;
  - `APP_REVISION=<etiqueta>` e `ISLA_SECRETOS=<destino>/secretos` solo se ponen si están vacíos.
- Un valor se escribe en el `.env` **sin pasar por argv**:
  ```
  awk -v n="$1" 'BEGIN { FS = "=" } $1 == n { if (!hecho) print n "=" ENVIRON["VALOR"]; hecho = 1; next } { print }
    END { if (!hecho) print n "=" ENVIRON["VALOR"] }' "$ENV" > "$ENV.tmp"   # chmod 0600 y mv
  ```
- Generación de valores:
  - `app_key`: `printf 'base64:%s' "$(head -c 32 /dev/urandom | base64 -w0)"`;
  - `alnum48`: `(set +o pipefail; tr -dc 'A-Za-z0-9' < /dev/urandom | head -c 48)`. Sin el `set +o pipefail`, el
    SIGPIPE de `tr` aborta el script.
- Por cada secreto:
  - si ya existe un archivo destino no vacío, se reutiliza su valor (un mismo secreto en dos archivos lleva el mismo
    valor); si no tiene archivos, se reutiliza el valor que ya tenga en `.env`;
  - si no hay valor y es `externo`, va a la lista de faltantes;
  - si no hay valor y no es externo, se genera;
  - cada archivo que falte se escribe: `printf '%s' "$VALOR" > f.tmp`, luego `chmod <modo>`, `mv`, y al final
    `"$CHOWN" uid:gid <ruta final>`. Un archivo con contenido no se reescribe, salvo el del secreto de `--pegar`;
  - nunca se hace `echo` de un valor.
- Si hay faltantes: `INSTALACION_INCOMPLETA faltan=A,B`, una línea `  cargar con: ./instalar.sh --destino <d> --pegar <N> < archivo-con-el-valor`
  por cada uno, y salida 3.

**Verificación.**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-paquete 2 --rojo 'bats tests/paquete-instalar.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-paquete 2 'bats tests/paquete-instalar.bats && shellcheck docs/plantillas/paquete/instalar.sh'
```
Lo esperado: `1..8` y 8 `ok`. La prueba de root se salta solo si corre como root.

**Criterios de aceptación.**
- Ningún valor generado aparece en stdout, stderr ni `STUB_LOG`.
- Una segunda corrida deja los mismos sha256.
- Un paquete alterado o con rutas en `secretos.json` no crea el destino.

## Tarea 3: el paquete — compose → digests → firma de imágenes y SBOM → contenido → gitleaks → tar → sha256 → firma

**Archivos.** Se modifica `scripts/hefesto-empaquetar`.

**Qué implementar.** Va a continuación de los prerrequisitos de la Tarea 1.

1. **Nombre y carpeta de trabajo.**
   - `nombre=hefesto-<slug>-<etiqueta>`.
   - `mkdir -p <salida>`, `trabajo=$(mktemp -d "<salida>/.trabajo-<nombre>.XXXXXX")` y un `trap` en EXIT que la borra.
     La carpeta de trabajo va en la misma salida para que `mv` sea atómico. Nunca en `/tmp`.
   - El contenido se arma en `<trabajo>/contenido/<nombre>/`.
2. **Interpolación.** Se escribe `<trabajo>/interpolacion.env`, **fuera** del contenido, que nunca se empaqueta:
   - primero la `env` de la isla (`KEY=valor`, no secreta);
   - luego `APP_REVISION=<etiqueta>`;
   - luego `<NOMBRE>=plantilla` por cada nombre referenciado en los compose
     (`grep -ohE '\$\{[A-Za-z_][A-Za-z0-9_]*' | cut -c3- | sort -u`);
   - dedupe con `awk -F= '!visto[$1]++'`.

   Después:
   ```
   APP_REVISION="$etiqueta" "$DOCKER" compose --project-directory "$proyecto" --env-file "$trabajo/interpolacion.env" -f <c>… config --format json
   ```
   Si falla o no es JSON: `compose_invalido` (3). La salida de `config` nunca se imprime. Un servicio con
   `.image` vacío o ausente: `servicio_sin_imagen` (3), con los nombres en el detalle.
3. **Digest de cada servicio**, en orden de nombre.
   - Si la referencia ya termina en `@sha256:<64 hex>`, se usa tal cual.
   - Si no: `"$DOCKER" buildx imagetools inspect "<ref>" --format '{{json .Manifest}}' | jq -r '.digest // ""'`, y el
     resultado tiene que cumplir `^sha256:[0-9a-f]{64}$`. Si no: `digest_no_resuelto` (3).
   - `fijada` = la referencia sin `@…` y sin `:tag`, más `@<digest>`. El `:tag` solo se quita si el **último segmento**
     después de `/` lleva `:`, así un puerto de registro no se toca. Ejemplos: `postgres:17-alpine` da
     `postgres@sha256:…` y `ghcr.io/o/r:v1` da `ghcr.io/o/r@sha256:…`.
4. **Imágenes propias.** Una imagen es propia si la base en minúsculas es `ghcr.io/<repo en minúsculas>` o empieza
   por `ghcr.io/<repo>/`. Para cada propia, en este orden y con los argumentos exactos (los tests comparan la línea):
   ```
   "$COSIGN" verify --certificate-identity-regexp "$identidad" --certificate-oidc-issuer https://token.actions.githubusercontent.com "$fijada"
   "$COSIGN" verify-attestation --type cyclonedx --certificate-identity-regexp "$identidad" --certificate-oidc-issuer https://token.actions.githubusercontent.com "$fijada"
   ```
   - `identidad="^https://github\\.com/${repo//./\\.}/\\.github/workflows/[^@]+@refs/heads/(main|develop)\$"`.
   - Si alguna de las dos falla: `firma_imagen_invalida` (4), con el servicio en el detalle.
   - El SBOM se saca de la salida de `verify-attestation`:
     `jq -ec 'select(.payload) | .payload | @base64d | fromjson | select(.predicateType == "https://cyclonedx.org/bom") | .predicate | select(.bomFormat == "CycloneDX")' | head -n 1`
     y va a `sbom/<svc>.cdx.json`. Si sale vacío: `sbom_invalido` (4).
   - Las imágenes de terceros no se verifican y llevan `sbom: null`.
   - Sin imágenes propias, se borra `sbom/` (`rmdir`).
5. **Archivos del contenido.** `imagenes.lock.json` (con `jq .`), `docker-compose.imagenes.yml`
   (`echo services:` y luego `"  \(.servicio):\n    image: \(.fijada)"`), los compose con `install -m 0644` e
   `instalar.sh` desde `$CODIGO` con `install -m 0755`.
6. **`secretos.json`.** Con este jq sobre la isla (`$ext` es el JSON de los `--externo`):
   ```
   (.secretos_requeridos // ["DB_PASSWORD", "DB_ROOT_PASSWORD", "REDIS_PASSWORD", "APP_KEY"]) as $req
   | ((.compartidos // {}) | keys) as $comp
   | [(.secretos_archivos // {}) | to_entries[] | .key as $c | .value as $v | ($v.archivos // {}) | to_entries[]
      | {variable: .value, consumidor: $c, archivo: .key, uid: $v.uid, gid: $v.gid, modo: ($v.modo // "0400")}] as $arch
   | [($req + $comp) | unique[] | . as $n
      | {nombre: $n,
         formato: (if ($ext | index($n)) or ($comp | index($n)) or ($n | test("^(AWS_|CLOUDFLARED_)")) then "externo"
                   elif $n == "APP_KEY" then "app_key" else "alnum48" end),
         archivos: [$arch[] | select(.variable == $n) | del(.variable)] | sort_by(.consumidor, .archivo)}]
   ```
7. **`env.plantilla`.**
   - Dos líneas de comentario `#`.
   - Luego la unión de: los nombres de los compose, las claves de `env` de la isla, `APP_REVISION`, `ISLA_SECRETOS` y
     los secretos con `archivos == []`.
   - Filtrada por `^[A-Za-z_][A-Za-z0-9_]*$`, con `sort -u` y `sed 's/$/=/'`.
   - **Ningún valor.**
8. **`manifiesto.json`.**
   - `find . -type f | sed 's|^\./||' | sort`, y `sha256sum` de cada archivo.
   - Con `jq -Rn`: `archivos: [inputs | capture("^(?<h>[0-9a-f]{64})  (?<f>.+)$") | {ruta: .f, sha256: .h}]`.
   - **Lista, no objeto** (Diagnóstico 6). `creado_el` sale de `date -u +%Y-%m-%dT%H:%M:%SZ`.
9. **gitleaks sobre el contenido**, antes del tar:
   ```
   "$GITLEAKS" detect --no-git --no-banner --no-color --redact --config "$CODIGO/.gitleaks.toml" --source "<contenido>/<nombre>" --report-format json --report-path "$trabajo/gitleaks.json"
   ```
   - Salida 1: `secreto_detectado` (5). El detalle lleva las rutas relativas de `[.[].File]`, nunca el hallazgo.
   - Cualquier otra salida distinta de 0 también es `secreto_detectado` («no pudo revisar»): se falla cerrado.
10. **tar.** `"$TAR" --sort=name --owner=0 --group=0 --numeric-owner -czf "$trabajo/<nombre>.tar.gz" -C "$trabajo/contenido" "<nombre>"`.
    Si falla: `empaquetado_fallido` (6). Después, `(cd "$trabajo" && sha256sum "<nombre>.tar.gz") > "$trabajo/<nombre>.tar.gz.sha256"`.
11. **Firma.**
    - La clave sale con
      `clave=$("$SOPS" decrypt --extract '["paquetes_cosign"]["clave_privada"]' "$PAQUETES_SECRETOS")`, y la
      contraseña igual con `["password"]`.
    - Si falla o sale vacía: `clave_no_disponible` (4).
    - `COSIGN_PRIVATE_KEY="$clave" COSIGN_PASSWORD="$pass" "$COSIGN" sign-blob --yes --key env://COSIGN_PRIVATE_KEY --bundle "$trabajo/<nombre>.tar.gz.sigstore.json" "$trabajo/<nombre>.tar.gz" >/dev/null 2>&1`.
      **Solo ese proceso** recibe la clave: el test exige una sola línea con `clave=presente`.
    - Justo después se vacían `clave` y `pass`. Si sign-blob falla: `firma_fallida` (4).
    - Luego `"$COSIGN" verify-blob --key "$PUB" --bundle <bundle> <tar>`. Si falla: `autoverificacion_fallida` (4).
12. **Publicar.** Primero `mv` del `.sha256` y del `.sigstore.json` a `<salida>/`, y **al final** el `.tar.gz`. Se
    borra el trabajo y se informa: texto o `--json`, según los contratos.

**Verificación.**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-paquete 3 --rojo 'bats --filter "^t3 " tests/hefesto-empaquetar.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-paquete 3 'bats --filter "^t[13] " tests/hefesto-empaquetar.bats && shellcheck scripts/hefesto-empaquetar'
```
Lo esperado: `1..18` y 18 `ok`.

**Criterios de aceptación.**
- El paquete trae exactamente los archivos del contrato.
- Todas las imágenes van por digest y las propias están verificadas.
- gitleaks real sobre el paquete abierto sale con 0.
- Ni `STUB_CLAVE` ni `STUB_PASSWORD` aparecen en el paquete, la salida o el log.

## Tarea 4: falla cerrada, idempotencia y `--json` completo

**Archivos.** Se modifica `scripts/hefesto-empaquetar`.

**Qué implementar.**
- **Idempotencia.** Después de los prerrequisitos y **antes** de crear el trabajo o llamar a docker:
  - si existen las tres salidas, se informa con `ya_existia=true`, `imagenes: null` y `sbom: null`, y el sha256 sale
    del `.sha256` existente. Salida 0, sin llamar a docker, cosign ni sops;
  - si existen una o dos: `paquete_incompleto` (2), «borrarlos y repetir». No se borra nada solo.
- Toda ruta de error de la Tarea 3 pasa por `fallar`, que borra `<trabajo>`. Ninguna deja nada en `<salida>`: ni el
  `.tar.gz` a medias del stub de tar, ni `.trabajo-*`.
- El sobre `--json` de éxito queda como en los contratos (`firma` = ruta del `.sigstore.json` publicado).

**Verificación.**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-paquete 4 --rojo 'bats --filter "^t4 idempotente" tests/hefesto-empaquetar.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-paquete 4 'bats --filter "^t[134] " tests/hefesto-empaquetar.bats && bats tests/paquete-instalar.bats'
```
Lo esperado: `1..25` y 25 `ok` en el primero; `1..8` y 8 `ok` en el segundo.

**Criterios de aceptación.**
- Cada fallo (gitleaks, firma de imagen, SBOM, sops, sign-blob, verify-blob, compose, digest, tar) sale con su código
  y deja la salida vacía.
- La segunda corrida no vuelve a firmar.
- La prueba de punta a punta, armar y después `instalar.sh`, sale con 3 y pide solo `AWS_SECRET_ACCESS_KEY`.

## Tarea 5: `make empaquetar`, shellcheck y README

**Archivos.** Se modifican `Makefile` y `README.md`. Ensayado en la copia del worktree.

**Makefile.**
1. En `SCRIPTS_SH` (`Makefile:71`), después de `scripts/*.sh`, se agrega:
   `scripts/hefesto-empaquetar docs/plantillas/paquete/instalar.sh`.
2. En `.PHONY` (`Makefile:50`), `empaquetar` va después de `bundle-empaquetar`.
3. Justo encima del comentario de `bundle-empaquetar` (`Makefile:218`), esta línea exacta:
   ```make
   # OJO: no es el paquete de isla para el servidor de un cliente (eso es `make empaquetar`, más abajo).
   ```
4. Después de la receta de `bundle-empaquetar` (`Makefile:228`), este bloque exacto (con tabulaciones en la receta):
```make
# Paquete Docker firmado de una isla para el servidor propio de un cliente (spec hefesto-desplegar §4.8; README,
# «Paquete firmado para el servidor de un cliente»). Lo corre la sesión de operación del Xeon, nunca un runner de CI.
#   make empaquetar ISLA=<slug> PROYECTO=<checkout de la app> REVISION=<etiqueta inmutable> [EXTERNOS="VAR …"]
PROYECTO_VALIDOS := $(BUNDLE_VALIDOS) /
empaquetar:
	@:$(if $(strip $(ISLA)),,$(error falta ISLA=<slug de la isla>))$(if $(strip $(PROYECTO)),,$(error \
	falta PROYECTO=<ruta del checkout de la app>))$(if $(strip $(REVISION)),,$(error falta REVISION=<etiqueta \
	inmutable>))$(if $(word 2,$(ISLA))$(word 2,$(PROYECTO))$(word 2,$(REVISION))$(strip $(call \
	quitar,$(ISLA),$(VALIDOS))$(call quitar,$(PROYECTO),$(PROYECTO_VALIDOS))$(call \
	quitar,$(REVISION),$(BUNDLE_VALIDOS))$(call quitar,$(EXTERNOS),$(SECRETOS_VALIDOS))),$(error \
	ISLA, PROYECTO, REVISION o EXTERNOS con caracteres inválidos))
	scripts/hefesto-empaquetar $(ISLA) --proyecto $(PROYECTO) --etiqueta $(REVISION)$(if $(strip $(EXTERNOS)), $(foreach e,$(EXTERNOS),--externo $(e)))
```
   **No usar `ETIQUETA`** (Diagnóstico 2). El `$(if … $(foreach …))` evita el espacio doble que mete `foreach`.
   `SECRETOS_VALIDOS` se define más abajo, pero sirve igual porque la receta se expande tarde.

**README.md.**
- Inmediatamente antes de `## Servidor de ensayo (VM que replica Contabo)` (`README.md:2097`), se inserta esta
  sección **tal cual**:
~~~~markdown
### Paquete firmado para el servidor de un cliente (`make empaquetar`)

Para el cliente que corre la isla en **su propio servidor**, sin acceso de administración de Hefesto (si da acceso,
es un dedicado: «Servidor dedicado de un cliente», arriba). Lo arma la sesión de operación del Xeon, nunca un runner
de CI (spec `hefesto-desplegar`, §4.3.1 y §4.8):

```sh
make empaquetar ISLA=<slug> PROYECTO=<checkout del repo de la app> REVISION=<etiqueta inmutable> [EXTERNOS="VAR …"]
# → salida/paquetes/hefesto-<slug>-<etiqueta>.tar.gz, .tar.gz.sha256 y .tar.gz.sigstore.json
```

La isla sale de `islas/<slug>.yml` si existe y, si no, de `islas_lista` de `group_vars/<servidor>/vars.yml`. Una isla
con `entidad` distinta de `hefesto` se rechaza. El paquete lleva el compose endurecido del proyecto,
`docker-compose.imagenes.yml` (cada imagen fijada por digest), `imagenes.lock.json`, el SBOM CycloneDX de cada imagen
propia (`sbom/`), `env.plantilla` (solo nombres, ningún valor), `secretos.json` (nombre, formato y archivo destino de
cada secreto, ningún valor), `manifiesto.json` (sha256 de cada archivo) e `instalar.sh`. **Ningún secreto viaja**: el
instalador los genera en destino y los externos (`AWS_*`, `CLOUDFLARED_*`, los `compartidos` y los de `EXTERNOS`) los
carga el cliente con `./instalar.sh --pegar <NOMBRE> < archivo`. Antes de cerrar el paquete, gitleaks revisa su
contenido: un hallazgo corta todo y no se publica nada.

Las imágenes propias (`ghcr.io/<repo de la isla>…`) se verifican antes de empaquetarlas con `cosign verify` y
`cosign verify-attestation --type cyclonedx`, contra la identidad del workflow del repo (`refs/heads/main|develop`). Las
de terceros (p. ej. `postgres`) van solo por digest.

**Firma con clave, no keyless (decisión del arquitecto).** El keyless de cosign necesita un token OIDC; en la sesión de
operación del Xeon no hay proveedor ambiental (no es GitHub Actions) y el flujo de navegador o de dispositivo es
interactivo. Empaquetar en CI está prohibido (las credenciales de producción no entran a las VMs compartidas). Queda la
clave: `cosign sign-blob --yes --key env://COSIGN_PRIVATE_KEY --bundle …`, con la clave privada y su contraseña sacadas de
sops solo hacia el entorno de ese proceso (nunca a argv, al disco en claro ni a la salida). La firma se registra en
Rekor (transparencia pública: sha256 del paquete y clave pública, sin nombre del cliente). El comando verifica la firma
con la pública antes de publicar.

Alta de la clave, una vez y la hace César (cosign pide la contraseña sin eco):

```sh
cosign generate-key-pair                                   # cosign.key (cifrada) y cosign.pub
jq -Rs . < cosign.key | sops set --value-stdin group_vars/contabo/secretos.sops.yaml '["paquetes_cosign"]["clave_privada"]'
# la contraseña, sin eco, como cadena JSON:
read -rs P && printf '"%s"' "$P" | sops set --value-stdin group_vars/contabo/secretos.sops.yaml '["paquetes_cosign"]["password"]'; unset P
mv cosign.pub llaves/hefesto-paquetes.cosign.pub && shred -u cosign.key
```

Respaldo de la clave y de su contraseña en Vaultwarden. La pública (`llaves/hefesto-paquetes.cosign.pub`) se le
entrega al cliente **por un canal distinto del paquete** (el contrato o el sitio de Hefesto); si viaja junto al paquete,
no prueba nada.

Verificación del cliente, en la carpeta donde dejó los tres archivos y la pública:

```sh
sha256sum -c hefesto-<slug>-<etiqueta>.tar.gz.sha256
cosign verify-blob --key hefesto-paquetes.cosign.pub --bundle hefesto-<slug>-<etiqueta>.tar.gz.sigstore.json hefesto-<slug>-<etiqueta>.tar.gz
tar -xzf hefesto-<slug>-<etiqueta>.tar.gz && cd hefesto-<slug>-<etiqueta>
sudo ./instalar.sh [--destino /opt/hefesto/<slug>]          # 3 = faltan externos: --pegar <NOMBRE>
```

`make bundle-empaquetar` **no es esto**: es el checkout fijado de `hefesto-bundle` que consume `tenants_host` (render)
y sigue igual («Checkout del bundle (render)»).
~~~~
- En el párrafo «**Checkout del bundle (render).**» (`README.md:971`), se agrega al final una frase: «No es el paquete
  de una isla para el servidor de un cliente: eso es `make empaquetar` (sección «Paquete firmado para el servidor de un
  cliente»).»

**Verificación.**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-paquete 5 --rojo 'bats --filter "^t5 " tests/hefesto-empaquetar.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-paquete 5 'bats tests/hefesto-empaquetar.bats tests/paquete-instalar.bats && bats --filter "bundle-empaquetar" tests/tenants-host.bats && bats tests/documentacion-desfasada.bats tests/estructura.bats'
```
Lo esperado: `1..36` y 36 `ok`. El test de `bundle-empaquetar` sigue en `ok`, y `documentacion-desfasada` y
`estructura` quedan en verde.

**Criterios de aceptación.**
- `make -n empaquetar …` imprime el comando exacto y rechaza vacíos e inválidos.
- `bundle-empaquetar` no cambia (diff solo de comentario).
- El README documenta la decisión de firmar con clave, la carga de la clave y la verificación del cliente.

## Tarea 6: lint y escáneres

Sin código nuevo: se corrigen los hallazgos que aparezcan en los archivos de este carril.

```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-paquete final 'make shellcheck'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-paquete final 'make lint'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-paquete final 'make secretos'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-paquete final 'bats tests/hefesto-empaquetar.bats tests/paquete-instalar.bats tests/gitleaks.bats tests/gitignore.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-paquete final 'red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-paquete final 'universal-pattern-detector --with-semgrep .'
```
- Lo esperado: salida 0 en todos. `make secretos` corre gitleaks sobre el árbol y la historia y debe decir «no leaks
  found».
- Si `red-team-fuzzer` o `universal-pattern-detector` salen con 1 por un hallazgo alto en un archivo de este carril,
  se corrige. Si el hallazgo es de un archivo ajeno, se anota en el informe sin tocar ese archivo.
- `make lint` corre yamllint y ansible-lint completos. Los archivos nuevos no son YAML: un rojo preexistente se
  reporta con su salida y no se arregla en este carril.

**Criterios de aceptación.**
- Todo en verde, o lo preexistente documentado con evidencia.
- Commits locales por tarea: `git commit --only -- <rutas>`, mensaje en español y sin atribución a IA.

## Reglas para el constructor

- **Copia tal cual** los stubs, `tests/empaquetar-ayudante.bash`, los dos `.bats`, el bloque del Makefile y la
  sección del README. Si una prueba no pasa, se arregla la implementación, no la prueba.
- Los secretos solo salen por sops y solo hacia el entorno de `cosign sign-blob`. Nunca en argv, en un archivo en
  claro, en un log ni en stdout o stderr. Nunca leas `secretos.sops.yaml` en claro y nunca corras el `sops` real en
  los tests: va el stub `SOPS_BIN`.
- Ningún literal con forma de secreto en el repo. Los falsos se arman en tiempo de ejecución, como ya hace el ayudante.
- Rutas absolutas del worktree. Nada en `/tmp`: la carpeta de trabajo va dentro de `--salida`.
- No generes `llaves/hefesto-paquetes.cosign.pub` ni ninguna clave: las da César (README).
- No toques `bundle-empaquetar` (salvo su comentario), `roles/tenants_host/`, `scripts/nuevo-servidor.sh`,
  `docs/plantillas/dedicado/`, `roles/islas/files/isla-desplegar`, `islas/`, `schemas/` ni el arnés de
  `~/.claude/skills/`.
- Sin push, PR, CI, `make apply` ni `make check`. Sin docker, cosign ni GHCR reales.
- Las suites cortas van directo, sin `carga-segura`: el constructor ya corre dentro de él.

## Fuera de alcance

- Firmar el tarball de `hefesto-bundle` (`bundle-empaquetar`): es otro producto y otro carril, si César lo pide.
- `bin/hefesto` y el subcomando `hefesto empaquetar`: los entrega `desplegar-comando`, que delega en
  `scripts/hefesto-empaquetar` sin cambiar su contrato.
- Verificar la firma de imágenes de Hefesto que no salen del repo de la isla, como `ghcr.io/buguenocesar92/hefesto-gw`,
  que publica hefesto-scaffold. Hoy viajan solo por digest, como las de terceros. Hace falta un mapa imagen →
  repo firmante, que se coordina con `desplegar-firma-canales`.
- SBOM de imágenes de terceros, como `postgres`.
- Login a GHCR para imágenes privadas: lo da la sesión de operación (`docker login` y la configuración de cosign).
- Que `instalar.sh` levante los contenedores: imprime el comando `docker compose … up -d` y lo corre el cliente.
- Instalar cosign en el Xeon y crear la clave: lo hace César (README).
- Validar contra `schemas/isla-v1.schema.json`: el esquema es de `desplegar-comando`. Aquí solo se validan los campos
  que usa el paquete.

PLAN_LISTO
