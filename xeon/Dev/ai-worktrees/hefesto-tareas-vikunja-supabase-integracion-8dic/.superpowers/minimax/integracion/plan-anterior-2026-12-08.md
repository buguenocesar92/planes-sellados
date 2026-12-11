# Plan: cierre de la integracion del kit `hefesto-tareas-vikunja-supabase`

Repo: `/home/cesar/Dev/ai-worktrees/hefesto-tareas-vikunja-supabase-integracion-8dic`
Rama: `feature/minimax-integracion-vikunja-8dic` (desde `origin/develop` = `6995842`).

## Datos de cliente: no

## Diagnóstico

El kit **ya tiene implementados y publicados** los cinco puntos del Grupo A del plan de
transferencia (`/home/cesar/Dev/reports/personal/hefesto-transferencia-mvps-plan.md`, lineas 16-28):
entraron con el PR #7 (`16e72c5` + `04c084f` + `afc2c0e`, merge `6995842`), y `origin/main`
(`c3dc157`) ya los contiene. Este plan **no reconstruye** lo que existe: verifica los cinco
puntos sobre el estado actual y cierra los huecos reales que quedan.

Estado medido el 8-dic-2026 sobre `origin/develop`:

| Punto | Estado | Evidencia |
|---|---|---|
| 1. Receta de despliegue unica | **hecho** | `deploy/compose.yaml`, `deploy/.env.example`, `deploy/README.md` (orden de instalacion, 9 pasos) |
| 2. Contrato de respaldo probada | **hecho** | `scripts/backup.py`, `scripts/restore.py`, `scripts/check_backup.py`; ensayo real `tests/ensayo_restauracion.sh` |
| 3. Secrets | **hecho** | `.env.example` y `deploy/.env.example` sin valores; `gitleaks detect` = 0 hallazgos |
| 4. Catalogo | **hecho** | `catalogo.yaml` (id, software, licencia, receta, variables, despliegue, respaldo) |
| 5. Despliegue | **hecho, con dato viejo** | `catalogo.yaml:despliegue.verificado` y `deploy/README.md` siguen con la foto del 6-dic |

Comprobado hoy, en este worktree:

- `bats tests/` -> **82/82 en verde** (`receta_despliegue.bats:47-53` cubre `deploy/` y `catalogo.yaml`).
- `bash tests/ensayo_restauracion.sh` -> **restored_rows=1, restored_files=1** sobre Postgres 17
  efimero en Docker: respaldo, `DROP TABLE`, volumen vaciado y restauracion real.
- `docker compose --env-file .env.example -f compose.yaml config --quiet` -> OK;
  `-f deploy/compose.yaml` renderiza **los mismos** servicios, volumenes y redes (comparado por
  `tests/receta_despliegue.bats:50`).
- `bash scripts/coolify-check.sh` -> `ok: compose cumple el contrato Coolify (supabase-pg)`.
- `gitleaks detect --source . --no-banner --redact` (gitleaks 8.30.1) -> `no leaks found`.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` -> 0 hallazgos.
- API de Coolify (`http://10.77.0.1:8000`, token de `~/.config/coolify/token`):
  `applications` = **0**, `databases` = **0**, `services` = 1 (`supabase`, `running:healthy`, la
  instancia compartida del plan de MVPs, **no** es de este kit), `projects` = 2 (`My first project`
  y `hefesto`) **ambos con 0 recursos**.

Huecos reales que quedan:

- **H1 (punto 5)**: `catalogo.yaml:48` (`verificado: "2026-12-06: ..."`) y `deploy/README.md:47`
  ("Al 6-dic-2026 **no esta desplegado**") afirman un estado que hoy se ha vuelto a verificar. La
  foto es correcta pero vieja, y no deja constancia de como se compruebo.
- **H2 (punto 2)**: el criterio del punto 2 es "el contrato de respaldo y restauracion ... con el
  **criterio de que se respalda y cada cuanto**". `catalogo.yaml:57` dice la frecuencia, pero el
  documento normativo (`docs/CONTRATO-RESPALDO.md`) **no dice que se respalda ni cada cuanto**: su
  seccion 6 lista la verificacion y **omite** `tests/ensayo_restauracion.sh`, que es la prueba que
  de verdad demuestra la recuperacion.
- **H3 (punto 1)**: la "receta de despliegue unica" existe en `deploy/`, pero el `README.md` de la
  raiz (linea 9) manda a `docs/instalacion.md` y su estado (linea 13) sigue diciendo "configuracion y
  scripts revisados estaticamente. Falta ejecutar la instalacion y probar flujos y recuperacion en
  infraestructura real": es falso a la vista de lo de arriba (el ensayo real SI se ejecuto) y no
  lleva a la receta, al catalogo ni al contrato.

## Patrones de diseño (Refactoring Guru)

- ¿La solucion amerita un patron de diseno? **No**. Las tres tareas son de estado y de contrato
  documentado: un dato de despliegue verificado, un criterio de respaldo explicito y un README que
  no miente. No hay acoplamiento nuevo ni tres casos repetidos que justifiquen un patron: un
  arreglo de causa no es un patron. La logica ejecutable del kit (respaldo, restauracion,
  preflight) ya esta probada y no se toca.

## Por que se sella sin critica externa

El 8-dic-2026, a las 06:52 America/Santiago, la cadena de criticos no respondio:
`copilot` sin cuota (y vetado para esta sesion), `gemini` vetado (agy), `opus` vetado (Claude) y
`deepseek` con HTTP 402 (sin saldo). Queda constancia en el log de consultas de la sesion
(`consultas.log`: `criticar deepseek ... HTTP 402`). Se sella con `ARQ_CRITICA_PLAN=0` y este motivo
escrito, como permite la skill; la revision posterior (`claude-arquitecto.sh revisar`) corre con la
cadena que este disponible y es la que decide.


## Tarea 1 — El estado de despliegue queda registrado con la verificacion que lo respalda

**Archivos**: `catalogo.yaml`, `deploy/README.md`.

**Test primero** (`tests/receta_despliegue.bats`, caso nuevo):

```bash
@test "catalogo.yaml no afirma un despliegue sin URL y fecha su estado" {
  estado="$(grep -E '^[[:space:]]+estado:' "$RAIZ/catalogo.yaml" | head -1 | sed -E 's/.*estado: *//')"
  url="$(grep -E '^[[:space:]]+url:' "$RAIZ/catalogo.yaml" | head -1 | sed -E 's/.*url: *//')"
  [ -n "$estado" ]
  case "$estado" in
    desplegado*) [ "$url" != "null" ] || { echo "afirma '$estado' con url null"; return 1; } ;;
  esac
  grep -qE '^[[:space:]]+verificado: "[0-9]{4}-[0-9]{2}-[0-9]{2}' "$RAIZ/catalogo.yaml" \
    || { echo "el estado de despliegue no esta fechado"; return 1; }
}
```

**Implementacion**: `catalogo.yaml` pasa a decir la foto real del 8-dic-2026 (proyecto `hefesto` con
0 aplicaciones, 0 servicios y 0 bases; el unico servicio del servidor es `supabase`, la instancia
compartida que no es de este kit) y deja constancia de **como** se compruebo (API de Coolify por
`http://10.77.0.1:8000` con el token del gestor de secretos, sin el token en el repo). `deploy/README.md`
repite el estado con la misma fecha.

**Criterios de aceptacion**: el test en verde; `catalogo.yaml` sigue declarando `estado:
preparado-no-desplegado` y `url: null` (el kit no esta desplegado y no se inventa una URL).

**Verificacion**: `bash $S/verificar.sh integracion 1 'bats tests/receta_despliegue.bats'`.

## Tarea 2 — El contrato dice que se respalda y cada cuanto

**Archivo**: `docs/CONTRATO-RESPALDO.md`.

**Test primero** (`tests/contrato.bats`, caso nuevo):

```bash
@test "el contrato declara que se respalda y cada cuanto" {
  grep -qE '^## .*[Qq]ue se respalda' "$RAIZ/docs/CONTRATO-RESPALDO.md" \
    || { echo "el contrato no dice que se respalda"; return 1; }
  grep -qiE 'diari' "$RAIZ/docs/CONTRATO-RESPALDO.md" || { echo "el contrato no dice la frecuencia"; return 1; }
  grep -qiE 'mensual' "$RAIZ/docs/CONTRATO-RESPALDO.md" || { echo "el contrato no dice la frecuencia del ensayo"; return 1; }
  grep -q 'ensayo_restauracion' "$RAIZ/docs/CONTRATO-RESPALDO.md" \
    || { echo "el contrato no cita el ensayo real"; return 1; }
}
```

**Implementacion**: seccion nueva **"Que se respalda y cada cuanto"** en el contrato, que declara el
alcance exacto (dump de `public` cifrado con age, adjuntos del volumen `files` cifrados con age,
nombres de variables sin valores; **fuera**: el `.env` en claro, la imagen Docker, el DNS y la
configuracion del proxy) y las frecuencias (respaldo diario con copia cifrada fuera del VPS;
ensayo de restauracion en destino vacio, mensual). La seccion 6 pasa a listar el ensayo real como
la prueba que demuestra la recuperacion, al lado de la suite de stubs.

**Criterios de aceptacion**: el test en verde; el contrato no contradice al `catalogo.yaml` (misma
frecuencia); no se inventa ninguna clave ni credencial.

**Verificacion**: `bash $S/verificar.sh integracion 2 'bats tests/contrato.bats'`.

## Tarea 3 — El README de la raiz dice la verdad y lleva a la receta unica

**Archivo**: `README.md`.

**Test primero** (`tests/receta_despliegue.bats`, caso nuevo):

```bash
@test "el README de la raiz lleva a la receta, al catalogo y al contrato" {
  for ref in deploy/README.md catalogo.yaml docs/CONTRATO-RESPALDO.md tests/ensayo_restauracion.sh; do
    grep -qF "$ref" "$RAIZ/README.md" || { echo "el README no menciona $ref"; return 1; }
  done
  grep -q 'revisados estaticamente' "$RAIZ/README.md" \
    && { echo "el README sigue con el estado viejo"; return 1; }
}
```

**Implementacion**: el README de la raiz pasa a declarar el estado real (receta de despliegue en
`deploy/`, entrada de catalogo en `catalogo.yaml`, contrato de respaldo con ensayo real ejecutado,
kit **no desplegado** en Coolify porque no esta dado de alta) y a apuntar a esos cuatro artefactos.
El resto del README (incluidas las variables de Coolify) no se toca.

**Criterios de aceptacion**: el test en verde; el README no afirma un despliegue que no existe.

**Verificacion**: `bash $S/verificar.sh integracion 3 'bats tests/receta_despliegue.bats'`.

## Verificacion final

```bash
bash $S/verificar.sh integracion final 'bats tests/'
bash $S/verificar.sh integracion final 'bash tests/ensayo_restauracion.sh'
bash $S/verificar.sh integracion final 'docker compose --env-file .env.example -f compose.yaml config --quiet && docker compose --env-file .env.example -f deploy/compose.yaml config --quiet'
bash $S/verificar.sh integracion final 'bash scripts/coolify-check.sh'
bash $S/verificar.sh integracion final 'gitleaks detect --source . --no-banner --redact'
bash $S/verificar.sh integracion final 'red-team-fuzzer .'
bash $S/verificar.sh integracion final 'universal-pattern-detector --with-semgrep .'
```

Escaneres: los tres tienen que salir **0**.

## Docker permitido

Solo para el ensayo real del contrato de respaldo (`tests/ensayo_restauracion.sh`):

- Imagen `postgres:17-alpine` **por el digest que declara el compose del kit**
  (`sha256:b0f9560a2de083e2cc7382e75f808c7381a32852a7ec49117deedb300e552b24`), usada como base
  efimera `pgensayo` y como contenedor suplente del servicio `app`.
- Proyecto Compose `ensayo-respaldo-<pid>` sobre la red bridge por defecto, **sin puertos
  publicados** y con volumen propio (`VOLUME_PREFIX` del ensayo).
- Se permite `docker compose up/down/run` **solo** dentro del ensayo. Prohibido cualquier otro
  contenedor o volumen ajeno, `docker pull` de imagenes no fijadas y tocar los contenedores que ya
  estaban corriendo en el host.

## Fuera de alcance

- Push, PR y merge (los hace el coordinador).
- Dar de alta el kit en Coolify: el alta es manual y este plan solo deja constancia del estado real.
- Tocar el portal de herramientas: el catalogo de este kit es `catalogo.yaml`, que el portal
  consume aparte.
- Cambiar la logica de respaldo, restauracion o preflight: ya esta probada y el ensayo real pasa.
- Reescribir el `.env.example` de la raiz: sus valores son marcadores de posicion, no secretos, y
  `scripts/configure.py` depende de ellos.
- Tocar `main` o `develop`.

PLAN_LISTO
