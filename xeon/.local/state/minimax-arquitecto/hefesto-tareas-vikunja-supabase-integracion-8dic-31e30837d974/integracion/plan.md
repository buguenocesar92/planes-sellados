# Plan: cierre del carril `integracion` del kit `hefesto-tareas-vikunja-supabase`

Repo: `/home/cesar/Dev/ai-worktrees/hefesto-tareas-vikunja-supabase-integracion-8dic`
Rama: `feature/minimax-integracion-vikunja-8dic` (HEAD `a780585`, ya fusionado en `origin/develop`
por el PR #9, merge `d95d1fc`).

Este plan **reconstruye** el carril: el `plan.md` sellado del 8-dic (copia en
`plan-anterior-2026-12-08.md`) cubria tres tareas de documento que ya estan hechas y verificadas,
y su `base.txt` quedo estampado con el HEAD final cuando se restauro el estado, asi que la
revision de ese carril ya no podia mirar nada. Este plan **no reconstruye lo que existe**: mide
el estado actual y cierra los huecos reales que quedan.

## Datos de cliente: no

## Diagnóstico

Lo que el carril ya dejo hecho y verificado (no se toca):

- Las tres tareas del plan del 8-dic (estado de despliegue en `catalogo.yaml` y
  `deploy/README.md`, seccion «Que se respalda y cada cuanto» en `docs/CONTRATO-RESPALDO.md`,
  README de la raiz que lleva a la receta) estan implementadas en `07a20b7`, `224353c` y
  `a42ea09`, y la revision 1 del 8-dic las dio por buenas.
- Los dos puntos que esa revision abrio y que **no** estan cerrados:
  - `tests/contrato.bats:151` usa `RE_QUE_SE_RESPALDA='^## .*[Qq]ue se respalda'`: la expresion
    del plan esta puesta. **Cerrado** en `4eeac8d`.
  - `docs/CONTRATO-RESPALDO.md:160` decia «La CI corre las cuatro en cada PR» cuando la CI corre
    la suite bats y el ensayo real. **Cerrado** en `aa24524`.
- La ampliacion del alcance del carril (el trabajo de seguridad: `scripts/estado-coolify.sh`,
  `scripts/verificar_base_de_datos.sh`, `scripts/tls_destino.sh`, `scripts/coolify-check.sh`,
  `.gitleaks.toml` y sus suites) esta cubierto por los planes `integracion-r2` e
  `integracion-r3`, ambos APROBADOS, y el PR #9 esta fusionado.

Comprobado hoy, en este worktree, sobre `a780585`:

- `bats tests/` -> **158/158 en verde** (exit 0).
- `bash scripts/coolify-check.sh` -> `ok: compose cumple el contrato Coolify (supabase-pg)`.
- `docker compose --env-file .env.example -f compose.yaml config --quiet` y el mismo con
  `-f deploy/compose.yaml` -> exit 0 los dos.
- `gitleaks detect --source . --no-banner --redact` -> `no leaks found` (47 commits scanned).

Huecos reales que quedan:

- **H1 (el riesgo que dejo el cierre del carril)**: el informe de cierre del 10-dic
  (`~/Dev/reports/personal/hefesto-tareas-vikunja-supabase-integracion-r2.md`) anoto, textual:
  *«Riesgo conocido (decide César): `revisar_binds` no detecta volumenes con nombre con
  `driver_opts` `o: bind`»*. Es un agujero real: `scripts/coolify-check.sh:141-148` saca el
  `.source` de **todo** montaje sin mirar su `.type`, y `scripts/coolify-check.sh:136` lo resuelve
  con `realpath -m` **contra el directorio actual**. De ahi salen dos fallos:
  1. **Falso negativo (el riesgo anotado)**: un volumen declarado con
     `driver_opts: {type: none, o: bind, device: /ruta}` se monta en el contenedor como un bind a
     `/ruta` del host, pero el comprobador solo ve `source: <nombre>` y lo deja pasar. Medido
     hoy: con `device: /etc`, `revisar_binds` no dice nada.
  2. **Falso positivo dependiente del CWD**: el `source` de un volumen con nombre (`files`) no es
     una ruta, pero se resuelve como si lo fuera. Medido hoy: `bash scripts/coolify-check.sh`
     desde la raiz del repo sale 0 y desde `/tmp` sale 1 con
     `error: app: bind fuera del repo: /tmp/files`. El mismo compose, dos veredictos.
- **H2 (una guia que contradice el contrato)**: `docs/operacion.md:2` dice, textual,
  *«El backup incluye .env y por tanto claves; almacenelo cifrado, fuera del servidor, con acceso
  restringido.»* Es falso, y contradice el contrato normativo (`docs/CONTRATO-RESPALDO.md:25`,
  regla 5: «El `.env` NUNCA se copia en claro»), la politica de datos
  (`docs/POLITICA-DATOS-PERSONALES.md:15`: «nunca se copian en claro al respaldo») y el codigo
  (`scripts/respaldo_contrato.py:156-161`: el `.env` solo sale como `env.vars` con nombres o como
  `env.age` cifrado; sin receptor age el respaldo sale sin el). Y `docs/operacion.md:8` dice
  *«Recupere SERVICE_SECRET del .env respaldado»* sin decir con que clave se descifra, cuando
  `env.age` necesita la clave privada del receptor (`AGE_IDENTITY_FILE`).

## Patrones de diseño (Refactoring Guru)

- ¿La solucion amerita un patron de diseno? **No**. Las dos tareas son (a) una regla de
  comprobacion que se implementa con un `case` sobre el tipo de montaje y (b) una frase de
  documento que se corrige con su test. No hay acoplamiento nuevo, ni tres casos repetidos que
  justifiquen un patron: un arreglo de causa no es un patron. La logica ejecutable del kit
  (respaldo, restauracion, preflight, TLS) ya esta probada y no se toca.

## Por que se sella sin critica externa

El 11-dic-2026, la cadena de criticos por defecto (`copilot,deepseek,opus`) no responde:
`copilot` sin cuota (quedan 28 min de enfriamiento), `deepseek` con HTTP 402 (sin saldo) y
`opus` no se llama desde una sesion MiniMax. Queda constancia en el log de consultas de la
sesion (`consultas.log`: `criticar copilot sin-entidad`, `criticar deepseek enfriamiento`,
`criticar opus sesion-minimax`).

Se consulto ademas a **Antigravity directo** (otra casa), como ordena la autorizacion de este
carril, bajo `flock ~/.cache/agy1.turno` con `--model gemini-4-neon-high`: **las dos cuentas
salen con HTTP 429** (`RESOURCE_EXHAUSTED: Individual quota reached`, "Resets in 52h24m19s"), la
2 (`agy2`) y la 1 (`agy`). Ningun critico de otra casa respondio.

Por eso se sella con **`ARQ_CRITICA_PLAN=0`** y este motivo escrito, como autoriza la skill
(Cesar, 10-dic-2026: "puedes crear un plan tú o codex o antigravity o copilot; son 5 cuentas que
pueden sellar planes"). La revision posterior (`claude-arquitecto.sh revisar`) corre con la cadena
que este disponible (codex, gemini, copilot, minimax) y es la que decide.

## Tarea 1 — El comprobador de montajes mira el TIPO del montaje

**Archivos**: `scripts/verificar_binds.sh` (nuevo, fuente unica), `scripts/coolify-check.sh`
(delega en el), `tests/verificar_binds.bats` (nuevo).

**Por que una fuente unica**: `scripts/coolify-check.sh:10-13` ya declara el principio para el
verificador del destino («dos copias se separan y el checker deja de ser el verificador»). El
comprobador de montajes pasa a ser `scripts/verificar_binds.sh`, con su propia suite, y el checker
lo llama por subproceso. Ninguna copia del bloque queda en dos ficheros.

**Test primero** (`tests/verificar_binds.bats`, suite nueva). La suite llama al verificador con
un render sintetico (el JSON que produce `docker compose config --format json`), sin Docker:

```bash
@test "montajes: un bind de docker.sock se rechaza" {
  run bash "$VERIFICADOR" "$RAIZ" "$(render '{"services":{"app":{"volumes":[{"type":"bind","source":"/var/run/docker.sock","target":"/var/run/docker.sock","bind":{}}]}}}')"
  [ "$status" -ne 0 ]
  [[ "$output" == *"docker.sock"* ]]
}

@test "montajes: un bind fuera del repo se rechaza" {
  run bash "$VERIFICADOR" "$RAIZ" "$(render '{"services":{"app":{"volumes":[{"type":"bind","source":"/etc","target":"/etc","bind":{}}]}}}')"
  [ "$status" -ne 0 ]
  [[ "$output" == *"fuera del repo"* ]]
}

@test "montajes: un bind dentro del repo es verde" {
  run bash "$VERIFICADOR" "$RAIZ" "$(render "{\"services\":{\"app\":{\"volumes\":[{\"type\":\"bind\",\"source\":\"$RAIZ/certs\",\"target\":\"/certs\",\"bind\":{}}]}}}")"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
}

@test "montajes: un volumen con nombre no se resuelve como una ruta" {
  run bash "$VERIFICADOR" "$RAIZ" "$(render '{"services":{"app":{"volumes":[{"type":"volume","source":"files","target":"/files","volume":{}}]}},"volumes":{"files":{"name":"hefesto-tareas-files"}}}')"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
}

@test "montajes: un volumen disfrazado de bind se rechaza" {
  run bash "$VERIFICADOR" "$RAIZ" "$(render '{"services":{"app":{"volumes":[{"type":"volume","source":"tipo_falso","target":"/datos","volume":{}}]}},"volumes":{"tipo_falso":{"name":"x","driver_opts":{"device":"/etc","o":"bind","type":"none"}}}}')"
  [ "$status" -ne 0 ]
  [[ "$output" == *"bind disfrazado"* ]]
  [[ "$output" == *"/etc"* ]]
}

@test "montajes: un servicio con profiles no se mira" {
  run bash "$VERIFICADOR" "$RAIZ" "$(render '{"services":{"dbtools":{"profiles":["tools"],"volumes":[{"type":"bind","source":"/etc","target":"/etc","bind":{}}]}}}')"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
}

@test "montajes: el comprobador de Coolify es verde desde cualquier directorio" {
  run env -C / bash "$RAIZ/scripts/coolify-check.sh"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
}
```

**Implementacion**: `scripts/verificar_binds.sh` (uso:
`bash scripts/verificar_binds.sh <raiz-del-repo> <render.json>`; sale 0 si cumple, 1 con el
motivo si hay una violacion, 2 si el render no se puede leer o no es JSON valido — **falla
cerrado**, nunca verde por no poder comprobar) implementa estas reglas:

1. Solo se miran los servicios **sin** `profiles` (los que Coolify despliega): igual que hoy.
2. `type: bind` — el origen es una ruta: no puede ser el socket de Docker y tiene que estar
   dentro del repo. Se conservan los dos mensajes de hoy.
3. `type: volume` — el origen es un **nombre**, no una ruta: **no se resuelve** contra el
   directorio actual (se acabo el falso positivo por CWD). Si el volumen declarado lleva
   `driver_opts` con `o: bind`, o con `type: none` y `device`, es un **bind disfrazado**: se
   rechaza y el mensaje dice el volumen y la ruta del host que montaba.
4. Un `type` que no sea `bind` ni `volume`: se rechaza (falla cerrado).

`scripts/coolify-check.sh` deja de llevar el bloque `revisar_binds` y llama a
`bash "$SCRIPT_DIR/verificar_binds.sh" "$RAIZ" "<render>"`; el render se pasa en un archivo
temporal, no por `argv`.

**Criterios de aceptacion**: la suite nueva en verde; `bash scripts/coolify-check.sh` sigue
verde con el compose del kit **y desde cualquier directorio**; el caso del bind disfrazado
queda **probado en rojo antes** (hoy el verificador no dice nada: falso negativo) y en verde
despues; ningun mensaje imprime el valor de un secreto; `shellcheck -S warning -x` limpio sobre
el script nuevo.

**Verificacion**: `bash $S/verificar.sh integracion 1 'bats tests/verificar_binds.bats'`.

## Tarea 2 — La guia de operacion no dice que el respaldo lleva el .env en claro

**Archivo**: `docs/operacion.md`.

**Test primero** (`tests/contrato.bats`, casos nuevos, junto a los que ya fijan el contrato):

```bash
@test "contrato: la operacion no afirma que el respaldo lleva el .env en claro" {
  doc="$RAIZ/docs/operacion.md"
  ! grep -qiE 'el backup incluye[^.]*\.env' "$doc" || { echo "la operacion afirma que el respaldo incluye el .env"; return 1; }
  ! grep -qiE 'por tanto claves' "$doc" || { echo "la operacion dice que el respaldo lleva las claves en claro"; return 1; }
  grep -qiE 'en claro' "$doc" || { echo "la operacion no dice que el .env no viaja en claro"; return 1; }
  grep -q 'CONTRATO-RESPALDO.md' "$doc" || { echo "la operacion no cita el contrato"; return 1; }
}

@test "contrato: la restauracion dice con que clave se descifra el .env" {
  doc="$RAIZ/docs/operacion.md"
  grep -q 'AGE_IDENTITY_FILE' "$doc" || { echo "la operacion no dice con que clave se descifra el .env respaldado"; return 1; }
}
```

**Implementacion**: `docs/operacion.md:2` pasa a decir lo que el respaldo lleva de verdad — los
nombres de las variables (`env.vars`) y, si hay receptor `age`, el `.env` cifrado (`env.age`);
el dump y los adjuntos tambien cifrados con age o no incluidos, con la exclusion declarada en el
manifiesto — y a citar `docs/CONTRATO-RESPALDO.md`. `docs/operacion.md:8` dice de donde sale
`SERVICE_SECRET` (del `env.age` del respaldo, descifrado con la clave del receptor,
`AGE_IDENTITY_FILE`) y que, sin receptor, hay que rotarlo en el destino.

**Criterios de aceptacion**: los dos casos en verde; el documento no contradice ni al contrato
(normativo) ni a la politica de datos ni al codigo; no se inventa ninguna clave ni credencial; no
se toca el resto de `docs/operacion.md`.

**Verificacion**: `bash $S/verificar.sh integracion 2 'bats tests/contrato.bats'`.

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

Escaneres: los tres tienen que salir **0** y tienen que analizar **archivos**: los dos ultimos
comparan contra el merge-base con `origin/develop`, asi que con los commits de este carril por
delante analizan el diff de verdad. Si alguno analizara 0 archivos, no vale: hay que decirlo.

## Docker permitido

Solo para lo que el propio carril ya usaba y solo dentro de estas dos operaciones:

- `docker compose ... config` (render local, **no** levanta ningun contenedor): el render del
  compose del kit y el de `deploy/compose.yaml`.
- `bash tests/ensayo_restauracion.sh`: PostgreSQL 17 efimero **por el digest que declara el
  compose del kit** (`sha256:b0f9560a2de083e2cc7382e75f808c7381a32852a7ec49117deedb300e552b24`),
  como base efimera `pgensayo` y como contenedor suplente del servicio `app`; proyecto Compose
  `ensayo-respaldo-<pid>` sobre la red bridge por defecto, **sin puertos publicados** y con
  volumen propio (`VOLUME_PREFIX` del ensayo).

Prohibido cualquier otro contenedor o volumen ajeno, `docker pull` de imagenes no fijadas y tocar
los contenedores que ya estaban corriendo en el host.

## Fuera de alcance

- Push, PR y merge (los hace el coordinador; el PR #9 ya esta fusionado).
- Dar de alta el kit en Coolify: el alta es manual y este plan solo deja constancia del estado real.
- Tocar `main` o `develop`.
- Cambiar la logica de respaldo, restauracion, preflight o del guard TLS: ya esta probada y el
  ensayo real pasa.
- Reescribir `.env.example` (raiz y `deploy/`), `compose.yaml` o `deploy/compose.yaml`.
- Tocar el portal de herramientas: el catalogo de este kit es `catalogo.yaml`.
- Cambiar la foto de despliegue de `catalogo.yaml` (verificada el 8-dic) y la fecha de
  `ultimo_ensayo`: son hechos registrados, no codigo; actualizarlos exige volver a comprobar el
  estado en Coolify, que es una operacion manual fuera de este carril.
- La aceptacion funcional en infraestructura real (`docs/aceptacion.md`): requiere un despliegue
  y un navegador contra una instancia real.

PLAN_LISTO
