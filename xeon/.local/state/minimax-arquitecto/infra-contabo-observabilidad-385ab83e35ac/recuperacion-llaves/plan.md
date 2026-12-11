# Plan: claves de recuperación fuera de Contabo y procedimiento ante la pérdida total del VPS (`recuperacion-llaves`)

> Verificación según la regla de César (2-dic, 02:30): «nada de carga en este xeon nunca más, todo por github». En local solo el test puntual de cada tarea, por carga-segura; la suite completa, los linters del repo entero, Docker y los builds los corre el CI del PR, que es la evidencia del final.

Repo `infra-contabo` (Hefesto, cuenta GitHub personal). Worktree `/home/cesar/ai-worktrees/infra-contabo-observabilidad`,
rama `feature/observabilidad-encender`, base local `feature/respaldos-encender` @ `3287e19`. Independiente de los planes
`observabilidad-encender` y `restauracion-app-viva` (se puede construir en cualquier orden; enlaza sus documentos por
nombre de archivo). Solo commits locales con `git commit --only -- <rutas>`. Nada de push, sops (ni `sops edit` ni
`decrypt`), `.env` ni conexión a Contabo.

Fuente: `~/Dev/reports/personal/pu-observabilidad-propuesta-20261201.md` B6.5 («las claves restic tienen copia en
Vaultwarden; si Vaultwarden vive en Contabo, se pierden con el VPS») y B8 (S1/S2).

## Diagnóstico

**Dónde vive Vaultwarden (solo leyendo el repo y la documentación):**

- `infra-contabo` **no lo despliega en ningún lado**: no hay rol (`roles/` no tiene `vaultwarden`), ni isla
  (`islas/` = `calify`, `control`, `portal`), ni compose, ni dominio en `group_vars/contabo/vars.yml:96-129`. Solo lo
  **nombra** como lugar de copia: `README.md:6` y `:33` (clave age «respaldo en Vaultwarden y copia offline»),
  `roles/respaldos/defaults/main.yml:22` (claves restic «Copia en Vaultwarden: sin ella el respaldo no se restaura»),
  `roles/tenants_host/defaults/main.yml:23-25` (clave age del depósito de tenants: «vive offline (Vaultwarden)»),
  `docs/rotacion-secretos.md:27` («La privada solo en Vaultwarden»), `docs/dominio-hefesto-studio.md:318-320` (APP_KEY
  de Coolify: «se excluye y vive en Vaultwarden»), `docs/runbook-isla-calify.md:78-79` (clave restic y APP_KEY de calify).
- La única instancia en servicio que consta en las notas del ecosistema es **municipal** (bóveda en el VPS de
  Graneros, cuenta institucional; nota de memoria `vaultwarden_estado`, 2026-09-01). Esa no puede guardar claves de
  Hefesto (regla de entidades). Existe un kit `hefesto-boveda-vaultwarden-sqlite` (piloto) y Contabo corre ~50 MVP en
  Coolify, pero nada en el repo dice que la bóveda de Hefesto esté ahí. **Conclusión: la ubicación no está declarada;
  si estuviera en Contabo, las copias que «viven solo en Vaultwarden» se pierden con el VPS.**

**Qué se pierde hoy con Contabo:**

- Claves restic: **no** se pierden. Ya están cifradas en el repo (`group_vars/contabo/secretos.sops.yaml`, claves
  `respaldos_restic_claves.{coolify,isla-calify,isla-control,isla-leadfinder,isla-portal,supabase}`; diagnóstico del
  plan `respaldos-encender`) con la clave age de `.sops.yaml:4` (`age1u608…`), cuya privada está fuera del servidor
  (`~/.config/sops/age/infra-contabo.txt` del equipo de César, `README.md:6`, más copia offline). Falta la clave
  `servidor` (la agrega `respaldos-encender`).
- **Sí** se pierden (o dependen de una bóveda sin ubicación declarada): la privada age del depósito de secretos de
  tenants (`docs/rotacion-secretos.md:27`: «solo en Vaultwarden»), la `APP_KEY` de Coolify
  (`docs/dominio-hefesto-studio.md:319`), las `APP_KEY` de las islas (`docs/runbook-isla-calify.md:79`) y la privada
  age de `hefesto-bundle` (`~/Dev/personal/mvp/hefesto-bundle/README.md:326-327`: «en ~/.config/sops/age/hefesto.txt
  del dueño y en Vaultwarden»).
- No hay una credencial de R2 **de solo lectura** para recuperar desde otra máquina: `docs/dominio-hefesto-studio.md:410`
  dice «un token de R2 nuevo de solo lectura», que se crea en el momento (si la cuenta de Cloudflare responde).
- No existe un procedimiento escrito de pérdida total del VPS de punta a punta (propuesta B8, S1).

## Límites del constructor

Regla fija tras un incidente (coordinador, 2026-12-01). Incumplir cualquiera de estos puntos invalida la tarea:

- **(a)** Prohibido `docker inspect`, `docker exec`, `docker logs`, `docker ps` y mirar contenedores o procesos
  ajenos (`ps`, `/proc/<pid>`, `systemctl status`/`journalctl` ajenos). Este plan **no crea ningún contenedor**.
- **(b)** Prohibido leer `.env`, credenciales, `~/.config/sops/age/*`, `secretos.sops.yaml` descifrado, `~/.ssh`,
  tokens de `gh`, `/proc/*/environ` o variables que no haya puesto el propio test. Prohibido `sops` con cualquier
  subcomando (los tests generan su propia clave age en `$BATS_TEST_TMPDIR` con `age-keygen`, como `preparar_repo` de
  `tests/ayudante.bash`). Nunca crear `recuperacion/llaves.sops.yaml` real: lo crea César.
- **(c)** `verificacion.txt` no se edita a mano; tampoco `base.txt`, el plan ni `~/.claude/skills/**`.
- **Motor de pruebas fijo:** `bats` de `/usr/bin/bats` (bats-core ≥ 1.5), siempre `PATH=/usr/bin:$PATH bats <archivos>`;
  Python solo como `python3 -I`; `shellcheck` y `yamllint -s` para el lint. Nada de instalar paquetes.
- **Salida por bloqueo:** si algo exige una acción prohibida, escribe `.superpowers/minimax/recuperacion-llaves/bloqueo.md`
  (tarea, comando, por qué, qué probaste), commitéalo con `git add -f` + `git commit --only -- <ruta>` y sigue.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No. Es una regla de `.sops.yaml`, un script de compuerta que lee nombres de clave (el mismo patrón
que `respaldos-listo` y `alertas-listo`) y un documento. Nada que componer ni variar en tiempo de ejecución.

## Decisiones

1. **La copia vive en el repo, cifrada con sops**: `recuperacion/llaves.sops.yaml`, con regla propia en `.sops.yaml`
   cifrada para la clave age de César que ya está fuera del servidor (`age1u608…`, la misma de Contabo; su privada
   está en el equipo de César y en la copia offline). GitHub + la copia offline de la clave age bastan para recuperar
   todo, sin depender de ninguna bóveda. Cuando César cree una **clave age de recuperación solo offline** (papel o
   pendrive, D12), se suma como segundo destinatario con `sops updatekeys` (runbook): así, perder el equipo de César
   tampoco deja todo bajo una sola copia.
2. **Contenido (nombres de clave fijos, valores los carga César con `sops edit`)**: `restic_claves.<repo>` (servidor,
   isla-calify, isla-control, isla-portal, isla-leadfinder, coolify, supabase), `r2_lectura.{access_key_id,secret_access_key,endpoint,bucket}`
   (token **de solo lectura**, creado de antemano), `age_escrow_tenants` (privada del depósito), `age_hefesto_bundle`,
   `coolify_app_key` y `app_keys.<isla>` (calify, control, portal). La clave age de `infra-contabo` **no** va aquí (no
   puede descifrarse a sí misma): su copia es la offline.
3. **Vaultwarden queda como comodidad, no como copia única**: el runbook deja de decir «solo en Vaultwarden».

## Reglas para el constructor

- Antes de empezar: `/home/cesar/Dev/scripts/sesion estado .`, `git status`, `git log --oneline -3`. Si `git` o `grep`
  fallan por PATH: `export PATH=$HOME/.local/bin:$HOME/bin:$PATH`.
- TDD por tarea con `verificar.sh … <N> --rojo '<cmd>'` y el mismo comando en verde; `git commit --only -- <rutas>`, en
  español, sin atribución a IA. Nunca `git add -A`, `reset`, push. NO corres dentro de `~/bin/carga-segura`: cada comando
  de test va envuelto una sola vez, sin anidar, y no subas `CARGA_MAX_*`. Este plan no crea stubs; si hiciera falta uno, argv con `printf '%s\0' "$@"`.

## Tarea 1: regla de sops para `recuperacion/` y compuerta `make recuperacion-listo`

Archivos: `.sops.yaml`, `scripts/recuperacion-listo.sh` (nuevo, 0755), `recuperacion/LEEME.md` (nuevo: qué va en
`llaves.sops.yaml` y que lo crea César), `Makefile` (target `recuperacion-listo`, `.PHONY`), `tests/recuperacion-llaves.bats`
(nuevo).

### Implementación

1. `.sops.yaml`: nueva regla **antes** de la de ensayo, con comentario «Copia de recuperación ante la pérdida total de
   Contabo (docs/recuperacion-perdida-contabo.md). Mismo destinatario que Contabo; la clave de recuperación offline se
   suma con sops updatekeys.»:
   `- path_regex: recuperacion/llaves\.sops\.yaml$` y `age: age1u608u5gyq9hrv3w44g40jrfke44uqxn4c6husuc7uqfp3nm2gusqe6kpan`.
2. `scripts/recuperacion-listo.sh` (raíz por `RECUPERACION_RAIZ` o la del script): si no existe
   `recuperacion/llaves.sops.yaml` → `FALTA recuperacion/llaves.sops.yaml (lo crea César con sops)` y 1. Si existe:
   debe tener bloque `sops:` en la raíz (si no → `NO_CIFRADO` y 3, sin imprimir nada del contenido). Lee con
   `python3 -I` + `yaml.safe_load` solo la **estructura de claves** (nunca imprime valores) y lista cada ruta faltante
   de la decisión 2 como `FALTA <ruta>` (p. ej. `FALTA restic_claves.servidor`). Además, compara los repos de
   `restic_claves` con los de `respaldos_restic_claves` de `group_vars/contabo/secretos.sops.yaml` (también solo
   nombres): un repo que Contabo tiene y la copia no → `FALTA restic_claves.<repo>`. Todo presente → `LISTO` y 0.
3. `Makefile`: `recuperacion-listo: ; @scripts/recuperacion-listo.sh` y en `.PHONY`.

### Tests de aceptación (crear `tests/recuperacion-llaves.bats`)

```bash
#!/usr/bin/env bats
# Copia de recuperación fuera de Contabo: regla de sops propia con la clave age de César (fuera del servidor) y una
# compuerta que lista solo NOMBRES de clave faltantes. Ningún test llama a sops ni lee claves reales.
bats_require_minimum_version 1.5.0
load ayudante

L="$RAIZ/scripts/recuperacion-listo.sh"
CLAVE_CONTABO=age1u608u5gyq9hrv3w44g40jrfke44uqxn4c6husuc7uqfp3nm2gusqe6kpan
CLAVE_ENSAYO=age1e8rr7vqwxgxfr3uz6lgutdkx8k5tsu00vm56ytrl6twky579lftqn2xu3h

setup() {
  export RECUPERACION_RAIZ="$BATS_TEST_TMPDIR/repo"
  mkdir -p "$RECUPERACION_RAIZ/recuperacion" "$RECUPERACION_RAIZ/group_vars/contabo"
  {
    printf 'respaldos_restic_claves:\n'
    for r in coolify isla-calify isla-control isla-leadfinder isla-portal supabase servidor; do
      printf '    %s: ENC[AES256_GCM,data:x,iv:y,tag:z,type:str]\n' "$r"
    done
    printf 'sops:\n    age:\n        - recipient: %s\n' "$CLAVE_CONTABO"
  } > "$RECUPERACION_RAIZ/group_vars/contabo/secretos.sops.yaml"
}

E='ENC[AES256_GCM,data:VALOR-SECRETO,iv:y,tag:z,type:str]'
copia_completa() {
  {
    printf 'restic_claves:\n'
    for r in coolify isla-calify isla-control isla-leadfinder isla-portal supabase servidor; do printf '    %s: %s\n' "$r" "$E"; done
    printf 'r2_lectura:\n'
    for k in access_key_id secret_access_key endpoint bucket; do printf '    %s: %s\n' "$k" "$E"; done
    printf 'age_escrow_tenants: %s\nage_hefesto_bundle: %s\ncoolify_app_key: %s\napp_keys:\n' "$E" "$E" "$E"
    for i in calify control portal; do printf '    %s: %s\n' "$i" "$E"; done
    printf 'sops:\n    age:\n        - recipient: %s\n' "$CLAVE_CONTABO"
  } > "$RECUPERACION_RAIZ/recuperacion/llaves.sops.yaml"
}

@test ".sops.yaml: regla propia para recuperacion/llaves.sops.yaml con la clave de Cesar, nunca la del ensayo" {
  run python3 -I - "$RAIZ/.sops.yaml" <<'PY'
import sys, yaml
reglas = yaml.safe_load(open(sys.argv[1]))['creation_rules']
r = [x for x in reglas if 'recuperacion/llaves' in x.get('path_regex', '')]
assert len(r) == 1, r
print(r[0]['age'])
PY
  [ "$status" -eq 0 ]
  [[ $output == *"$CLAVE_CONTABO"* ]]
  [[ $output != *"$CLAVE_ENSAYO"* ]]
}

@test ".sops.yaml: la regla de recuperacion no captura los secretos de ningun servidor" {
  python3 -I - "$RAIZ/.sops.yaml" <<'PY'
import re, sys, yaml
reglas = yaml.safe_load(open(sys.argv[1]))['creation_rules']
r = next(x for x in reglas if 'recuperacion/llaves' in x.get('path_regex', ''))
for p in ('group_vars/contabo/secretos.sops.yaml', 'group_vars/ensayo/secretos.sops.yaml', 'wireguard/peers/a.psk.sops.yaml'):
    assert not re.search(r['path_regex'], p), p
assert re.search(r['path_regex'], 'recuperacion/llaves.sops.yaml')
PY
}

@test "compuerta: sin la copia dice que falta y sale 1" {
  run "$L"
  [ "$status" -eq 1 ]
  [[ $output == *"FALTA recuperacion/llaves.sops.yaml"* ]]
}

@test "compuerta: copia completa da LISTO y nunca imprime valores" {
  copia_completa
  run "$L"
  [ "$status" -eq 0 ]
  [[ $output == *LISTO* ]]
  [[ $output != *VALOR-SECRETO* && $output != *ENC\[* ]]
}

@test "compuerta: lista cada nombre faltante, incluido un repo restic que Contabo tiene y la copia no" {
  copia_completa
  sed -i -e '/^    servidor:/d' -e '/^coolify_app_key:/d' -e '/^    calify:/d' "$RECUPERACION_RAIZ/recuperacion/llaves.sops.yaml"
  python3 -I - "$RECUPERACION_RAIZ/group_vars/contabo/secretos.sops.yaml" <<'PY'
import sys
p = sys.argv[1]
s = open(p).read().replace('respaldos_restic_claves:\n', 'respaldos_restic_claves:\n    isla-nueva: ENC[AES256_GCM,data:x,iv:y,tag:z,type:str]\n', 1)
open(p, 'w').write(s)
PY
  run "$L"
  [ "$status" -eq 1 ]
  [[ $output == *"FALTA restic_claves.servidor"* ]]
  [[ $output == *"FALTA coolify_app_key"* ]]
  [[ $output == *"FALTA app_keys.calify"* ]]
  [[ $output == *"FALTA restic_claves.isla-nueva"* ]]
  [[ $output != *VALOR-SECRETO* ]]
}

@test "compuerta: un archivo sin bloque sops (en claro) sale 3 sin imprimir su contenido" {
  printf 'restic_claves:\n    servidor: clave-en-claro\n' > "$RECUPERACION_RAIZ/recuperacion/llaves.sops.yaml"
  run "$L"
  [ "$status" -eq 3 ]
  [[ $output == *NO_CIFRADO* ]]
  [[ $output != *clave-en-claro* ]]
}

@test "el repo no trae una copia de recuperacion real ni en claro; el LEEME dice que la crea Cesar" {
  [ ! -e "$RAIZ/recuperacion/llaves.sops.yaml" ] || grep -q '^sops:' "$RAIZ/recuperacion/llaves.sops.yaml"
  grep -q 'César' "$RAIZ/recuperacion/LEEME.md"
  grep -q 'sops edit' "$RAIZ/recuperacion/LEEME.md"
  grep -qE '^recuperacion-listo:' "$RAIZ/Makefile"
}
```

### Verificación

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh recuperacion-llaves 1 --rojo '~/bin/carga-segura recuperacion-llaves-t1 -- env PATH=/usr/bin:$PATH bats tests/recuperacion-llaves.bats'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh recuperacion-llaves 1 '~/bin/carga-segura recuperacion-llaves-t1 -- env PATH=/usr/bin:$PATH bats tests/recuperacion-llaves.bats'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh recuperacion-llaves 1 '~/bin/carga-segura recuperacion-llaves-t1 -- shellcheck scripts/recuperacion-listo.sh'
```

Criterio de regresión de `tests/sops-estructura.bats`: lo comprueba el CI del PR (job Tests).

Commit: `git commit --only -- .sops.yaml scripts/recuperacion-listo.sh recuperacion/LEEME.md Makefile tests/recuperacion-llaves.bats`.

## Tarea 2: procedimiento de recuperación ante la pérdida total de Contabo y textos que ya no dicen «solo en Vaultwarden»

Archivos: `docs/recuperacion-perdida-contabo.md` (nuevo), `docs/rotacion-secretos.md`, `roles/tenants_host/defaults/main.yml`
(solo el comentario `:23-24`), `roles/respaldos/defaults/main.yml` (solo el comentario `:22`), `docs/dominio-hefesto-studio.md`
(`:319` y `:410`), `docs/runbook-isla-calify.md` (`:78-79`), `README.md` (`:6`, `:33` y enlace al documento nuevo),
`tests/recuperacion-llaves.bats` (tests agregados al final).

### Implementación

1. `docs/recuperacion-perdida-contabo.md`, encabezados exactos:
   - `## Qué hace falta tener fuera de Contabo`: el repo en GitHub (cuenta personal), la clave age `infra-contabo`
     (equipo de César **o** su copia offline), `recuperacion/llaves.sops.yaml` completo (`make recuperacion-listo` en
     `LISTO`), acceso a la cuenta de Cloudflare (DNS y R2) y a un proveedor de VPS. Vaultwarden **no** es requisito.
   - `## Dónde vive Vaultwarden`: el repo no lo despliega ni declara su ubicación; por eso ninguna clave depende solo
     de él. Si César lo aloja en Contabo, se pierde con el VPS; la bóveda municipal no se usa para Hefesto.
   - `## Pasos`: numerados, con comandos del repo y sin valores: (1) nuevo VPS y `scripts/nuevo-servidor.sh` o la
     reinstalación de Contabo; (2) `make bootstrap` / `make apply` con los mismos `group_vars/contabo`; (3) poner las
     claves restic y el token de R2 de solo lectura desde la copia (`sops -d` en el equipo de César, a un archivo 0600
     en un directorio temporal, `shred -u` al terminar); (4) restaurar cada isla (`restic restore` + `pg_restore` o
     `mariadb`, como `docs/dominio-hefesto-studio.md:400-414`), Coolify con su `APP_KEY` y Supabase; (5) depósito de
     tenants con `age_escrow_tenants`; (6) comprobar con `restaurar-viva` o `hefesto-restauracion` y el sondeo externo;
     (7) mover el DNS a la IP nueva en Cloudflare. Cada paso dice quién lo hace (César).
   - `## Si Cloudflare tampoco responde`: remite a `docs/operacion-continuidad.md`, sección «Cloudflare, punto único de
     falla» (plan `observabilidad-encender`), y a la segunda copia en otro proveedor (O4).
   - `## Simulacros`: S1 (pérdida del VPS, semestral) y S2 (abrir `secretos.sops.yaml` y un repo restic solo con la
     copia offline, anual), con acta en `~/Dev/reports/personal/`.
2. Los textos que decían que una clave vive **solo** en Vaultwarden pasan a «en `recuperacion/llaves.sops.yaml` (copia
   de recuperación) y, si se quiere, también en Vaultwarden». `docs/dominio-hefesto-studio.md:410` dice «con la clave
   restic de `recuperacion/llaves.sops.yaml` y el token de solo lectura `r2_lectura`».
3. Ningún texto nuevo promete restauración a un punto en el tiempo (decisión de César): el punto más reciente es el
   último volcado.

### Tests de aceptación (agregar al final de `tests/recuperacion-llaves.bats`)

```bash
# --- procedimiento ---
D="$RAIZ/docs/recuperacion-perdida-contabo.md"

@test "procedimiento: secciones exactas y Vaultwarden fuera de los requisitos" {
  for t in '## Qué hace falta tener fuera de Contabo' '## Dónde vive Vaultwarden' '## Pasos' \
    '## Si Cloudflare tampoco responde' '## Simulacros'; do
    grep -qxF "$t" "$D" || { echo "falta: $t"; return 1; }
  done
  req=$(awk '/^## Qué hace falta tener fuera de Contabo/{s=1; next} s && /^## /{exit} s' "$D")
  [[ $req == *"recuperacion/llaves.sops.yaml"* ]]
  [[ $req == *"no"*"requisito"* ]]
}

@test "procedimiento: pasos con recuperacion-listo, shred y el DNS al final; remite a la seccion de Cloudflare" {
  grep -q 'make recuperacion-listo' "$D"
  grep -q 'shred -u' "$D"
  grep -q 'operacion-continuidad.md' "$D"
  p=$(awk '/^## Pasos/{s=1; next} s && /^## /{exit} s' "$D")
  [[ $(printf '%s\n' "$p" | grep -E '^[0-9]+\.' | tail -1) == *DNS* ]]
}

@test "ningun texto del repo dice que una clave vive solo en Vaultwarden" {
  run git -C "$RAIZ" grep -n -i -I -E 'solo en Vaultwarden|vive offline \(Vaultwarden\)|vive en Vaultwarden' -- . ':!.superpowers' ':!tests/recuperacion-llaves.bats'
  [ "$status" -eq 1 ] || { echo "$output"; return 1; }
}

@test "el procedimiento no trae valores: ni claves age privadas, ni tokens, ni restauracion a un punto en el tiempo" {
  ! grep -q 'AGE-SECRET-KEY-' "$D"
  ! grep -qiE 'punto en el tiempo|point[- ]in[- ]time|PITR' "$D"
  ! grep -qE '[A-Za-z0-9]{40,}' "$D"
}
```

### Verificación

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh recuperacion-llaves 2 --rojo '~/bin/carga-segura recuperacion-llaves-t2 -- env PATH=/usr/bin:$PATH bats tests/recuperacion-llaves.bats'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh recuperacion-llaves 2 '~/bin/carga-segura recuperacion-llaves-t2 -- env PATH=/usr/bin:$PATH bats tests/recuperacion-llaves.bats'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh recuperacion-llaves 2 '~/bin/carga-segura recuperacion-llaves-t2 -- yamllint -s roles/tenants_host/defaults/main.yml roles/respaldos/defaults/main.yml'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh recuperacion-llaves final '! git diff --name-only 3287e19...HEAD | grep -E "secretos\.sops\.yaml|llaves\.sops\.yaml|(^|/)\.env$"'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh recuperacion-llaves final 'red-team-fuzzer .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh recuperacion-llaves final 'universal-pattern-detector --with-semgrep .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh recuperacion-llaves final 'P=$(gh pr view --json number -q .number) && gh pr checks "$P" --watch --interval 300 && test "$(gh pr view "$P" --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks "$P" --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

- El tercero lo corre el arquitecto después de empujar la rama y abrir el PR; el constructor solo corre los dos escáneres.
- Se conserva antes de los tres la comprobación liviana de archivos sensibles en el diff; `tests/documentacion-desfasada.bats` y `tests/sops-estructura.bats` (regresión) los comprueba el CI del PR (job Tests).

`git grep` solo ve archivos versionados: agrega los documentos nuevos al índice con `git add -N` antes del verde (sin
commitear otras rutas). Commit:
`git commit --only -- docs/recuperacion-perdida-contabo.md docs/rotacion-secretos.md roles/tenants_host/defaults/main.yml roles/respaldos/defaults/main.yml docs/dominio-hefesto-studio.md docs/runbook-isla-calify.md README.md tests/recuperacion-llaves.bats`.

## Fuera de alcance

- Crear `recuperacion/llaves.sops.yaml`, cargar sus valores, crear el token R2 de solo lectura y la clave age de
  recuperación offline (`sops updatekeys`): César.
- Mover o desplegar Vaultwarden para Hefesto (ubicación: pregunta para César).
- Ejecutar los simulacros S1 y S2 (gasto y fechas, O5: César).
- Bucket Lock, segunda copia en otro proveedor y runners de las islas: César.
- Push, PR, `make apply`, sops, `.env`, conexión a Contabo.

PLAN_LISTO
