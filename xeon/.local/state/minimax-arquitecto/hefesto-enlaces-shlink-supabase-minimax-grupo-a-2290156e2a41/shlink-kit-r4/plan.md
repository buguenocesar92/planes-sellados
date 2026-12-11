# Plan shlink-kit-r4: la CI de la PR #3 vuelve a verde (el `.env.example` vive en `deploy/` y la CI instala `age`)

## Datos de cliente: no

Repo Hefesto-spa/hefesto-enlaces-shlink-supabase, PR #3 hacia `develop`. Worktree
`/home/cesar/Dev/ai-worktrees/hefesto-enlaces-shlink-supabase-minimax-grupo-a` (en adelante `$W`), rama
`feature/minimax-grupo-a-shlink-integracion-8dic`, base de este plan = HEAD `46e416a` (merge de `develop` hecho por
`update-branch`). Sigue a `shlink-kit-r3` (aprobado por Opus). Plan acotado a 2 tareas por decisión de César (10-dic).

## Diagnóstico (medido hoy en `$W` y en los logs de GitHub Actions)

- **El merge de `develop` no es la causa.** `git diff --quiet 09de712 46e416a` sale 0 (árbol idéntico): `develop`
  (`b2249db`) ya estaba contenido en `09de712`, así que el merge no tocó ningún archivo. La CI ya estaba roja en
  `09de712` (runs del 10-dic 20:38-20:39, `failure`) con exactamente los mismos tests que en `46e416a`.
- **Causa A — `tests/env_example.bats` apunta a la raíz.** El commit `14c8ece` («lleva la receta unica a deploy/»)
  movió `.env.example` y `compose.yaml` a `deploy/` y actualizó `scripts/check-env.py:96` y `tests/deploy.bats:13,17`
  (que exige que **no** quede `.env.example` en la raíz), pero dejó `tests/env_example.bats` leyendo la raíz:
  - `:7` `[ -f "$RAIZ/.env.example" ]` → falla el test 37 «existe .env.example».
  - `:23` y `:28` hacen `grep` sobre `$RAIZ/.env.example`, que no existe; `run` captura el error de `grep` en `$output`
    y `[ -z "$output" ]` falla → tests 40 y 41. Es decir, hoy esos dos tests no revisan ninguna plantilla.
  - `:11` lee `$RAIZ/compose.yaml` y `compose.bootstrap.yaml` con `2>/dev/null`: como ya no existen, el bucle no itera y
    el test 38 pasa **en vacío** (no compara nada).
  - Los tests 37 y 41 contradicen además a `tests/deploy.bats:17` (`[ ! -f "$RUTA/.env.example" ]`).
  - El contenido de `deploy/.env.example` es correcto: solo nombres sin valor (`POSTGRES_PASSWORD=`, `INITIAL_API_KEY=`, …);
    no hay valor real que quitar. La corrección es de los tests, no de la plantilla.
- **Causa B — la CI no instala `age`.** `.github/workflows/ci.yml:16` instala solo `bats shellcheck`.
  `tests/backup_restore.bats:11` llama a `generar_receptor_age` en `setup`, y `tests/ayudante.bash:61-62` devuelve 1 si
  falta `age-keygen` → en GitHub fallan los tests 1-26 de `backup_restore.bats` (log del run de `46e416a`:
  «`generar_receptor_age' failed», `tests/ayudante.bash, line 62`). En el Xeon `age` está en `/usr/bin`, por eso en local
  solo fallan 37, 40 y 41 (`bats tests/` en `46e416a` → `1..60`, `not ok 37`, `not ok 40`, `not ok 41`).
  El síntoma informado («fallan 37, 40, 41») estaba incompleto: en la CI fallan 29.
- Que la prueba falle cerrada sin `age` es correcto y se conserva: no se toca `tests/ayudante.bash`.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **No**: es corregir una ruta en un test y una dependencia en la CI.

## Reglas para el constructor

- Antes de cualquier comando, exportar las dos variables:
  `export W=/home/cesar/Dev/ai-worktrees/hefesto-enlaces-shlink-supabase-minimax-grupo-a S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.
  Todo con `env -C $W` o `git -C $W`; nunca `cd`.
- TDD: tests primero → rojo con `verificar.sh --rojo` → cambio mínimo → verde → commit.
- El rojo solo vale si el comando focal termina con **exit=1** y muestra `not ok` en los tests que este plan dice que
  fallan. Un exit distinto (2, 127…) es un error del comando: parar y reportar.
- Commit: `git -C $W commit --only -m "<mensaje literal>" -- <rutas>` (archivo nuevo: antes `git -C $W add -- <ruta>`).
  Sin atribución a IA, sin `--no-verify`, sin `*_OMITIR`, sin `core.hooksPath`. Nunca `git add -A`, `stash`, `reset`, `rebase`.
- Sin Docker. No hay `## Docker permitido`. No correr `tests/deploy.bats` (usa `docker compose config` real).
- Prohibido tocar `deploy/.env.example`, `tests/ayudante.bash`, `scripts/check-env.py` o relajar cualquier aserción.
- No editar `verificacion.txt` ni este plan. Si el código no coincide con el diagnóstico: `bloqueo.md` y parar.
- Sin push, PR ni `gh`.

## Tarea 1: `tests/env_example.bats` valida `deploy/.env.example` y el compose de `deploy/`

**Archivos**: `tests/env_example.bats`. Nada más.

**Rojo** (antes de editar, el archivo actual ya falla):
`env -C $W bash $S/verificar.sh shlink-kit-r4 1 --rojo 'bats tests/env_example.bats'` → exit=1 con `not ok 1 existe .env.example`,
`not ok 4 ningun valor del ejemplo parece una credencial real`, `not ok 5 ningun valor del ejemplo es una palabra debil`.

**Cambio**: reemplazar el contenido entero de `tests/env_example.bats` por exactamente esto (ensayado en seco por el
arquitecto en una copia de HEAD: 6/6 `ok`; con `POSTGRES_PASSWORD=changeme` e `INITIAL_API_KEY=ghp_abc` añadidos fallan
3-6; con una copia en la raíz falla 1; sin `deploy/.env.example` fallan 1-6). El test 6 ya no repite al 3: comprueba
que las dos claves sensibles del kit (`POSTGRES_PASSWORD`, `INITIAL_API_KEY`) no traen valor en la plantilla:

```bash
#!/usr/bin/env bats
# El .env.example es el contrato auditable de variables del kit.
# Vive en deploy/ junto a la receta (commit 14c8ece); en la raiz no queda copia.

load ayudante

EJEMPLO="$RAIZ/deploy/.env.example"

@test "existe deploy/.env.example y no queda copia en la raiz" {
  [ -f "$EJEMPLO" ]
  [ ! -e "$RAIZ/.env.example" ]
}

@test "todo placeholder del compose aparece en deploy/.env.example" {
  [ -f "$RAIZ/deploy/compose.yaml" ]
  [ -f "$RAIZ/deploy/compose.bootstrap.yaml" ]
  vars=$(grep -hoE '\$\{[A-Z_0-9]+' "$RAIZ/deploy/compose.yaml" "$RAIZ/deploy/compose.bootstrap.yaml" | sed 's/\${//' | sort -u)
  [ -n "$vars" ]
  for var in $vars; do
    run grep -qE "^${var}=" "$EJEMPLO"
    [ "$status" -eq 0 ] || { echo "Falta $var en deploy/.env.example"; return 1; }
  done
}

@test "check-env.py en modo ejemplo aprueba deploy/.env.example" {
  run python3 "$RAIZ/scripts/check-env.py" --modo ejemplo
  [ "$status" -eq 0 ]
}

@test "ningun valor del ejemplo parece una credencial real" {
  [ -f "$EJEMPLO" ]
  run grep -nE '^[A-Z_0-9]*(PASSWORD|SECRET|KEY|TOKEN)[A-Z_0-9]*=(sk-|re_|ghp_|-----BEGIN|eyJ)' "$EJEMPLO"
  [ "$status" -eq 1 ] || { echo "Valor con forma de credencial en deploy/.env.example: $output"; return 1; }
}

@test "ningun valor del ejemplo es una palabra debil" {
  [ -f "$EJEMPLO" ]
  run grep -nE '(PASSWORD|SECRET|KEY)=(changeme|change_me|password|secret|admin|root|123456|qwerty)$' "$EJEMPLO"
  [ "$status" -eq 1 ] || { echo "Valor debil en deploy/.env.example: $output"; return 1; }
}

@test "las claves sensibles del kit van sin valor en el ejemplo" {
  [ -f "$EJEMPLO" ]
  run grep -nE '^(POSTGRES_PASSWORD|INITIAL_API_KEY)=.+' "$EJEMPLO"
  [ "$status" -eq 1 ] || { echo "Clave sensible con valor en deploy/.env.example: $output"; return 1; }
}
```

Notas: los patrones de credencial y de palabra débil son los mismos que antes (no se relajan). Se endurecen: exigir
`grep` con estado 1 («sin coincidencias») en vez de salida vacía (un `grep` con error, estado 2, ya no pasa por bueno),
y el test del compose exige que los dos archivos existan y que haya al menos una variable (ya no pasa en vacío).

**Verde**: `env -C $W bash $S/verificar.sh shlink-kit-r4 1 'bats tests/env_example.bats'` → exit=0, `1..6`, 6 `ok`.

**Commit**: `test(env): valida deploy/.env.example, donde vive la plantilla desde 14c8ece` — rutas: `tests/env_example.bats`.

## Tarea 2: la CI instala `age`, del que dependen las pruebas de respaldo

**Archivos**: `tests/ci_workflow.bats` (nuevo), `.github/workflows/ci.yml`. Nada más.

**Test nuevo** `tests/ci_workflow.bats`, exactamente:

```bash
#!/usr/bin/env bats
# La CI debe instalar lo que la suite necesita: sin age-keygen,
# generar_receptor_age (tests/ayudante.bash) falla y el respaldo no se prueba.

load ayudante

@test "la CI instala age antes de correr la suite bats" {
  inst=$(grep -nE '^[[:space:]]*run:.*apt-get install .*[[:space:]]age([[:space:]]|$)' "$RAIZ/.github/workflows/ci.yml" | head -1 | cut -d: -f1)
  suite=$(grep -nE '^[[:space:]]*run:[[:space:]]*bats tests/' "$RAIZ/.github/workflows/ci.yml" | head -1 | cut -d: -f1)
  [ -n "$inst" ]
  [ -n "$suite" ]
  [ "$inst" -lt "$suite" ]
}
```

**Rojo**: `env -C $W bash $S/verificar.sh shlink-kit-r4 2 --rojo 'bats tests/ci_workflow.bats'` → exit=1, `not ok 1`.

**Cambio**: en `.github/workflows/ci.yml:15-16`, el paso pasa a llamarse `Instalar bats, shellcheck y age` y la línea
`run:` queda `run: sudo apt-get update && sudo apt-get install -y --no-install-recommends bats shellcheck age`.
Nada más en el workflow.

**Verde**: `env -C $W bash $S/verificar.sh shlink-kit-r4 2 'bats tests/ci_workflow.bats'` → exit=0, `1..1`, `ok 1`.

**Commit**: `ci: instala age para que las pruebas de respaldo corran en GitHub` — rutas: `tests/ci_workflow.bats`,
`.github/workflows/ci.yml`.

## Tarea final

`env -C $W bash $S/verificar.sh shlink-kit-r4 final 'bats tests/env_example.bats tests/ci_workflow.bats tests/backup_restore.bats tests/coolify_check_binds.bats tests/tls_destino.bats'` → exit=0.
`env -C $W bash $S/verificar.sh shlink-kit-r4 final 'shellcheck -S style -x tests/ayudante.bash'` → exit=0.

`tests/deploy.bats` no se corre en local (Docker); su resultado solo cuenta desde la CI de GitHub sobre el commit
publicado. El `exit=0` local no prueba la CI. La prueba que cierra este plan es la CI de GitHub en verde sobre el commit publicado (la corre el arquitecto tras el
push; el constructor no hace push).

## Fuera de alcance

- Cualquier cambio a `deploy/.env.example`, `scripts/check-env.py`, `tests/ayudante.bash`, `tests/deploy.bats`, `scripts/*`.
- Fijar versión de `age` en la CI o cachear paquetes apt.
- Lo ya listado en `shlink-kit-r3` `## Fuera de alcance` (ensayo de restauración, gitleaks, catálogo, estado Coolify,
  candado de respaldo, `restore.py:cuenta_tablas`, orquestador externo) sigue con sus slugs.
- El stash `shlink-kit-r3: borrador del constructor del 9-dic`: nadie lo toca.

PLAN_LISTO
