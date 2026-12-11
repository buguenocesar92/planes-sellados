# Plan `ci-locale-sc2329`: el CI de hefesto-bundle vuelve a verde con shellcheck 0.11

Repo: `/home/cesar/ai-worktrees/hefesto-bundle-ci-locale-sc2329` (rama `bugfix/ci-locale-y-sc2329`, desde
`origin/main` 08045b9). Rutas relativas a ese worktree.

## Diagnóstico

El job «Pruebas y lint» falla en el PR #9 (run 46766834931) en `tests/estaticos/makefile.bats:11-14`
(«make lint pasa»). El último verde de `main` es del 4-nov (08045b9), con el mismo código. Cambió el runner:

1. **shellcheck 0.11.0** (paquete `0.11.0-2` del runner; local también 0.11.0) separó del antiguo SC2317 un código
   nuevo, **SC2329** («This function is never invoked»). Los tres scripts que despachan `plan_*`/`hacer_*` por nombre
   desde `paso()` ya desactivan SC2317, pero no SC2329. Avisos medidos con `shellcheck -x -f gcc` sobre `SCRIPTS_SH`:
   - `scripts/ciclo/alta.sh`: 28 SC2329 (directiva en la línea 12: `# shellcheck disable=SC2317,SC2016 # …`).
   - `scripts/ciclo/eliminar.sh`: 10 SC2329 (directiva en la línea 2).
   - `scripts/ciclo/lib/pausa.sh`: 1 SC2329 (directiva en la línea 2).
   No hay otros códigos nuevos.
2. **Locale:** al imprimir esos avisos, shellcheck (Haskell) revienta con
   `<stdout>: commitBuffer: invalid argument (cannot encode character '\8594')`, porque el runner no tiene locale
   UTF-8 y el código fuente citado trae «→». Sin el punto 1 no se nota, pero cualquier aviso futuro sobre una línea
   con caracteres no ASCII daría una salida ilegible en vez del aviso.

`Makefile:36-37`: `lint: secretos` → `shellcheck -x $(SCRIPTS_SH)`. `.github/workflows/ci.yml`: job `pruebas`,
`runs-on: ubuntu-latest`, sin bloque `env`.

## Patrones de diseño (Refactoring Guru)

Ninguno: es configuración de CI y dos directivas de lint. No hay comportamiento que encapsular.

## Tarea 1: SC2329 junto a SC2317 en los tres scripts de despacho

**Archivos:** `scripts/ciclo/alta.sh`, `scripts/ciclo/eliminar.sh`, `scripts/ciclo/lib/pausa.sh`,
`tests/estaticos/makefile.bats`.

### Test (agregar a `tests/estaticos/makefile.bats`, después de «make lint pasa»)

```bash
@test "shellcheck: los scripts que despachan plan_*/hacer_* por nombre desactivan SC2317 y SC2329 juntos" {
  local f
  for f in scripts/ciclo/alta.sh scripts/ciclo/eliminar.sh scripts/ciclo/lib/pausa.sh; do
    grep -Eq '^# shellcheck disable=([A-Z0-9,]*,)?SC2317,SC2329(,[A-Z0-9]+)* ' "$RAIZ/$f" \
      || { echo "falta SC2329 junto a SC2317 en $f"; return 1; }
  done
  # y no se desactiva SC2329 en todo el repo (sería esconder funciones muertas de verdad)
  [ ! -e "$RAIZ/.shellcheckrc" ] || ! grep -q 'SC2329' "$RAIZ/.shellcheckrc"
}
```

Rojo esperado antes del cambio: `not ok … shellcheck: los scripts que despachan …` con `falta SC2329 junto a SC2317
en scripts/ciclo/alta.sh`. «make lint pasa» también está en rojo hoy (SC2329).

### Cambio

En cada uno de los tres archivos, en la directiva existente, `SC2317,SC2016` pasa a `SC2317,SC2329,SC2016`. El
comentario que sigue no cambia. Nada más en esos archivos.

### Verificación

`bats tests/estaticos/makefile.bats` → todo `ok`, incluidos «make lint pasa (shellcheck y yamllint)» y el test nuevo.

Commit: `git commit --only -- scripts/ciclo/alta.sh scripts/ciclo/eliminar.sh scripts/ciclo/lib/pausa.sh tests/estaticos/makefile.bats`

## Tarea 2: locale UTF-8 en el job de CI

**Archivos:** `.github/workflows/ci.yml`, `tests/estaticos/makefile.bats`.

### Test (agregar a `tests/estaticos/makefile.bats`)

```bash
@test "CI: el job de pruebas corre con LANG y LC_ALL en C.UTF-8" {
  run python3 -c 'import sys, yaml; j = yaml.safe_load(open(sys.argv[1]))["jobs"]["pruebas"].get("env") or {}; sys.exit(0 if j.get("LANG") == "C.UTF-8" and j.get("LC_ALL") == "C.UTF-8" else 1)' "$RAIZ/.github/workflows/ci.yml"
  [ "$status" -eq 0 ] || { echo "falta env LANG/LC_ALL=C.UTF-8 en jobs.pruebas de ci.yml"; return 1; }
}

@test "shellcheck con C.UTF-8 informa un aviso sobre una línea con «→» en vez de reventar" {
  local f="$BATS_TEST_TMPDIR/flecha.sh"
  printf '#!/usr/bin/env bash\nsin_uso="→ flecha"\n' >"$f"
  LANG=C.UTF-8 LC_ALL=C.UTF-8 run shellcheck "$f"
  [ "$status" -eq 1 ]
  [[ "$output" == *"SC2034"* ]]
  [[ "$output" == *"→"* ]]
  [[ "$output" != *"commitBuffer"* ]]
}
```

`python3-yaml` ya lo instala el CI. Rojo esperado antes del cambio: `not ok … CI: el job de pruebas corre con LANG y
LC_ALL en C.UTF-8`. El segundo test pasa ya en local (documenta la condición que el CI necesita).

### Cambio

En `.github/workflows/ci.yml`, dentro de `jobs.pruebas`, entre `runs-on: ubuntu-latest` y `steps:`:

```yaml
    # shellcheck (Haskell) revienta al citar «→» si el runner no tiene locale UTF-8.
    env:
      LANG: C.UTF-8
      LC_ALL: C.UTF-8
```

No tocar nada más del workflow: ni versiones de acciones, ni pasos, ni permisos.

### Verificación

- `bats tests/estaticos/makefile.bats` → todo `ok`.
- `yamllint -d relaxed .github/workflows/ci.yml` → sin errores.

Commit: `git commit --only -- .github/workflows/ci.yml tests/estaticos/makefile.bats`

## Cierre (tarea `final`)

1. `~/bin/carga-segura hefesto-bundle-test -- make -C /home/cesar/ai-worktrees/hefesto-bundle-ci-locale-sc2329 test`
   → ningún `not ok` y `# fail 0` en `node --test`.
2. `~/bin/carga-segura hefesto-bundle-lint -- make -C /home/cesar/ai-worktrees/hefesto-bundle-ci-locale-sc2329 lint ESTRICTO=1`
   → salida 0.
3. `git status --short` limpio; `git log --oneline origin/main..HEAD` con dos commits.

## Reglas para el constructor

- TDD: test primero, rojo, cambio mínimo, verde. Un commit por tarea con `git commit --only -- <rutas>`, mensaje en
  español con el porqué, sin `Co-Authored-By` ni atribución a IA. Sin `git push`.
- No tocar `.githooks/`, `.env` ni la skill del arquitecto. No crear `.shellcheckrc`.
- No desactivar ningún otro código de shellcheck ni cambiar la versión que instala el CI.
- `~/bin/carga-segura` sin tocar `CARGA_MAX*` ni ninguna variable que afloje los frenos.

## Regla de seguridad del constructor (1-dic noche, obligatoria; incidente de lectura de claves ajenas)

- **Prohibido** ejecutar `docker`, `docker compose`, `podman` o `nerdctl` directamente, e inspeccionar contenedores,
  procesos o servicios ajenos (`docker inspect`, `docker exec`, `docker ps`, `ps e`, `/proc/*/environ`, `systemctl show`).
- **Prohibido** leer el entorno, las variables o las credenciales de otros procesos, contenedores, usuarios o repos:
  `.env*`, `printenv` de terceros, cualquier variable `*_PASSWORD`, `*_TOKEN`, `*_KEY`, `*_SECRET`.
- **Prohibido** editar a mano `verificacion.txt` o cualquier archivo bajo `.superpowers/` o `~/.local/state/`.
  Ese registro solo lo escribe `verificar.sh`.
- **Motor de pruebas fijo:** solo los comandos de verificación literales de este plan (`bats`, `make test`,
  `make lint`, `yamllint`, `shellcheck`), sin cambiar argumentos ni variables salvo las que el plan escribe.
  `make test-n8n` no se corre en este plan.
- Si un comando del plan falla por algo que exigiría romper una de estas reglas, **no se improvisa**: se escribe
  `bloqueo.md` con el error literal y se para.

## Fuera de alcance

El PR #9 (se rebasa después, fuera del constructor), cualquier otro aviso futuro de shellcheck, el resto del
workflow y los tests e2e de n8n.

PLAN_LISTO
