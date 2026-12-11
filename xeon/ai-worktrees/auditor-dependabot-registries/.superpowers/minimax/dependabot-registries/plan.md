# dependabot-registries: Dependabot puede resolver el repositorio vcs privado de composer

> Construye haiku headless; revisa Copilot cuenta 2. Lo lanza el coordinador, no el arquitecto.
> Si `verificacion.txt` tiene un bloque `### VERIFICAR inicio` sin su fin, NO lo toques: escribe `bloqueo.md` con la línea y PARA.

Repo `Hefesto-spa/hefesto-arcop-open-gen-auditor`, worktree `~/ai-worktrees/auditor-dependabot-registries`, rama
`bugfix/dependabot-registries` desde `origin/develop` (base `5a592b70ba1a61bce2feda3b211ad9b960ccc8bb`). El PR va a `develop` como PR normal (no borrador):
el coordinador informa (2026-12-06) que el secreto **de Dependabot** (no de Actions) `HEFESTO_READ_TOKEN` existe en la
organización con visibilidad `private`, que alcanza a este repo privado. El arquitecto no pudo leer sus metadatos (la
API pide `admin:org`); por eso el bloque Remoto trae una comprobación previa del coordinador.

## Datos de cliente: no

## Diagnóstico

- `.github/dependabot.yml:4-15`: la entrada `package-ecosystem: composer` no declara `registries` y el archivo no tiene
  bloque `registries:` de primer nivel. Dependabot no usa los secretos de Actions ni credenciales del entorno: sin un
  registro declarado no puede clonar el repositorio `vcs` privado de `composer.json` y la actualización semanal de
  composer falla.
- El CI de la base tampoco autentica composer (`.github/workflows/ci.yml:17`, `composer install` sin `COMPOSER_AUTH`);
  el PR #4 lo agrega con `HEFESTO_READ_TOKEN` (su `ci.yml:23`). Por eso `develop` está rojo hasta que entre el PR #4.
- Hoy `composer.json` (`repositories.muni-shared`) apunta a un repo de otra organización; el PR #4
  (`bugfix/claude-sin-muni`, abierto) lo cambia por `https://github.com/Hefesto-spa/hefesto-laravel-shared.git`. El
  registro de este plan es de host (`https://github.com`), no de ruta, así que sirve para el repo que quede declarado:
  con el token de Hefesto solo resolverá después de que entre el PR #4. Este plan **no** toca `composer.json`.
- Tipo de registro (documentación oficial de GitHub, «Configuring access to private registries for Dependabot»):
  - `git`: https://docs.github.com/en/code-security/dependabot/working-with-dependabot/configuring-access-to-private-registries-for-dependabot#git
    — ejemplo oficial: `type: git`, `url: https://github.com`, `username: x-access-token`,
    `password: ${{secrets.MY_GITHUB_PERSONAL_TOKEN}}`.
  - `composer-repository`: https://docs.github.com/en/code-security/dependabot/working-with-dependabot/configuring-access-to-private-registries-for-dependabot#composer-repository
    — es para un índice Composer (`packages.json`, p. ej. Private Packagist), no para un repositorio `vcs` que se clona con git.
  - Cada entrada de `updates` elige sus registros con `registries: [NOMBRE]` o `"*"`:
    https://docs.github.com/en/code-security/dependabot/working-with-dependabot/dependabot-options-reference#registries
  - Decisión: `type: git`.
- El test es **bats** con `python3` + PyYAML (ambos instalados en el equipo), no Pest: la suite Pest de este repo
  necesita `vendor/` con el paquete compartido (que cambia en el PR #4) y el constructor no instala dependencias; un
  test que solo lee YAML no debe depender de eso.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es declarar una credencial en un archivo de configuración; un arreglo de causa no es un patrón.

## Restricciones del constructor (haiku headless)

- Sin red, Docker, `git push`, PR, merge, `stash`, `reset`, `rebase`, `checkout` ni `commit --amend`.
- Nunca `pkill`; si hay que detener algo, por PID.
- Sin variables `*_OMITIR`, sin `--no-verify` ni otra forma de saltar hooks, sin tocar `core.hooksPath`, sin
  `composer install`/`update`/`require`.
- Solo se tocan `.github/dependabot.yml` y `tests/dependabot.bats`. Ningún otro archivo (ni `composer.json`, ni `CHANGELOG.md`, ni el plan).
- Commits en español y **sin** atribución a IA (nada de `Co-Authored-By`, «Claude», «Generated with», etc.).
- `verificacion.txt` se escribe solo con `verificar.sh`; nunca se edita, se borra ni se regenera.
- El valor del secreto nunca se escribe: solo la referencia literal `${{secrets.HEFESTO_READ_TOKEN}}`.
- Si algo del plan no se puede cumplir, `bloqueo.md` con el motivo literal y PARA.

## Tarea 1: registro git en `dependabot.yml`, con su test

**Archivos:** `tests/dependabot.bats` (nuevo) y `.github/dependabot.yml`.

**1. Test primero.** Crear `tests/dependabot.bats` con este contenido exacto:

```bash
#!/usr/bin/env bats
# Dependabot no usa los secretos de Actions ni credenciales del entorno: sin un
# registro declarado no puede clonar el repositorio vcs privado de
# composer.json y cada corrida semanal de composer falla. El tipo para un repositorio de GitHub es `git`
# con url https://github.com, usuario x-access-token y el token como secreto:
# https://docs.github.com/en/code-security/dependabot/working-with-dependabot/configuring-access-to-private-registries-for-dependabot#git
# `composer-repository` es para un índice Composer (packages.json, Private
# Packagist), no para un repositorio vcs.

setup() {
    ARCHIVO="$BATS_TEST_DIRNAME/../.github/dependabot.yml"
}

@test "declara el registro git de GitHub con HEFESTO_READ_TOKEN" {
    run python3 -c '
import sys, yaml
d = yaml.safe_load(open(sys.argv[1]))
r = (d.get("registries") or {}).get("github-hefesto") or {}
esperado = {"type": "git", "url": "https://github.com", "username": "x-access-token", "password": "${{secrets.HEFESTO_READ_TOKEN}}"}
falta = sorted(k for k, v in esperado.items() if r.get(k) != v)
extra = sorted(set(r) - set(esperado))
if falta or extra:
    sys.exit("registro github-hefesto distinto de lo esperado; faltan o difieren: " + ", ".join(falta) + "; sobran: " + ", ".join(extra))
' "$ARCHIVO"
    echo "$output"
    [ "$status" -eq 0 ]
}

@test "cada actualización de composer usa el registro" {
    run python3 -c '
import sys, yaml
d = yaml.safe_load(open(sys.argv[1]))
composer = [u for u in d.get("updates", []) if u.get("package-ecosystem") == "composer"]
if not composer:
    sys.exit("no hay ninguna entrada composer en updates")
malas = [u.get("directory") for u in composer if not isinstance(u.get("registries"), list) or "github-hefesto" not in u["registries"]]
sys.exit("composer sin registries [github-hefesto] en: " + ", ".join(map(str, malas)) if malas else 0)
' "$ARCHIVO"
    echo "$output"
    [ "$status" -eq 0 ]
}

@test "todas las actualizaciones siguen apuntando a develop" {
    run python3 -c '
import sys, yaml
d = yaml.safe_load(open(sys.argv[1]))
malas = [u.get("package-ecosystem") for u in d.get("updates", []) if u.get("target-branch") != "develop"]
sys.exit("sin target-branch develop: " + ", ".join(map(str, malas)) if malas else 0)
' "$ARCHIVO"
    echo "$output"
    [ "$status" -eq 0 ]
}
```

**2. Rojo.** Primero, que PyYAML esté (si falla, `bloqueo.md` y PARA):

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" dependabot-registries 1 'python3 -c "import yaml"'`

Rojo de los tests 1 y 2 (deben fallar sobre la base):

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" dependabot-registries 1 --rojo 'bats tests/dependabot.bats --filter "registro"'`

Salida esperada: `not ok 1`, `not ok 2`; `verificar.sh` sale 0 (rojo confirmado). El test 3 protege lo existente y ya
pasa sobre la base:

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" dependabot-registries 1 'bats tests/dependabot.bats --filter "develop"'` → `ok 1`.

**3. Cambio exacto** en `.github/dependabot.yml`. Primer reemplazo — antes:

```yaml
version: 2
updates:
```

después:

```yaml
version: 2
# Dependabot no usa los secretos de Actions: sin este registro no puede
# clonar el repositorio vcs privado de composer.json.
registries:
  github-hefesto:
    type: git
    url: https://github.com
    username: x-access-token
    password: ${{secrets.HEFESTO_READ_TOKEN}}
updates:
```

Segundo reemplazo, en la entrada `composer` — antes:

```yaml
    directory: "/"
    schedule:
      interval: weekly
      day: monday
```

después:

```yaml
    directory: "/"
    registries:
      - github-hefesto
    schedule:
      interval: weekly
      day: monday
```

La entrada `github-actions` no cambia (no usa el registro). Nada más del archivo cambia.

**4. Verde:**

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" dependabot-registries 1 'bats tests/dependabot.bats'` → `ok 1`, `ok 2`, `ok 3`.
- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" dependabot-registries 1 'python3 -c "import sys, yaml; yaml.safe_load(open(sys.argv[1]))" .github/dependabot.yml'` → sale 0.

**5. Commit** (el mensaje ya está en `.superpowers/minimax/dependabot-registries/commit-1.txt`; no se edita):

```bash
git add -- tests/dependabot.bats
git -c core.fsmonitor=false commit --only -F .superpowers/minimax/dependabot-registries/commit-1.txt -- .github/dependabot.yml tests/dependabot.bats
```

**Criterios de aceptación:**
1. `registries.github-hefesto` tiene exactamente `type: git`, `url: https://github.com`, `username: x-access-token` y
   `password: ${{secrets.HEFESTO_READ_TOKEN}}`.
2. Toda entrada `package-ecosystem: composer` declara `registries: [github-hefesto]`.
3. Todas las entradas de `updates` conservan `target-branch: develop`.
4. El test falla sobre la base (1 y 2) y pasa entero después del cambio.
5. Un solo commit, con exactamente `.github/dependabot.yml` y `tests/dependabot.bats` (lo comprueba la verificación final 1).

## Verificación final

Todas con `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`, en la raíz del worktree (`actionlint` no aplica: `dependabot.yml` no es un workflow):

1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" dependabot-registries final 'test "$(git branch --show-current)" = bugfix/dependabot-registries && git merge-base --is-ancestor 5a592b70ba1a61bce2feda3b211ad9b960ccc8bb HEAD && test "$(git diff --name-only 5a592b70ba1a61bce2feda3b211ad9b960ccc8bb..HEAD | sort | tr "\n" " ")" = ".github/dependabot.yml tests/dependabot.bats " && test "$(git rev-list --count 5a592b70ba1a61bce2feda3b211ad9b960ccc8bb..HEAD)" = 1'`
2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" dependabot-registries final 'python3 -c "import sys, yaml; yaml.safe_load(open(sys.argv[1]))" .github/dependabot.yml'`
3. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" dependabot-registries final '~/bin/carga-segura depreg-bats -- bats tests/dependabot.bats'`
4. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" dependabot-registries final '~/bin/carga-segura depreg-rtf -- red-team-fuzzer .'`
5. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" dependabot-registries final '~/bin/carga-segura depreg-upd -- universal-pattern-detector --with-semgrep .'`
6. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" dependabot-registries final 'gitleaks git --log-opts="5a592b70ba1a61bce2feda3b211ad9b960ccc8bb..HEAD" --redact --no-banner .'`
7. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" dependabot-registries final '! git log --format=%B 5a592b70ba1a61bce2feda3b211ad9b960ccc8bb..HEAD | grep -i -E "co-authored-by|generated with|claude|anthropic|minimax|haiku|copilot|openai" && git check-ignore -q .superpowers/minimax/dependabot-registries/plan.md && test -z "$(git status --porcelain)"'`

**Antes del PR (coordinador, solo metadatos, nunca el valor):** con una cuenta con `admin:org`,
`gh api orgs/Hefesto-spa/dependabot/secrets/HEFESTO_READ_TOKEN --jq .visibility` tiene que dar `private` o `all`; si da
`selected`, `gh api orgs/Hefesto-spa/dependabot/secrets/HEFESTO_READ_TOKEN/repositories --jq '.repositories[].full_name' | grep -x Hefesto-spa/hefesto-arcop-open-gen-auditor`.
Si no pasa, `bloqueo.md` y no se abre el PR. La descripción del PR dice «depende de #4» y el PR **no se fusiona antes que el PR #4**.

**Remoto** (lo corre el coordinador después de empujar la rama y abrir el PR a `develop`; el constructor no):

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" dependabot-registries final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-arcop-open-gen-auditor --intervalo 120'`

Nota: `develop` está rojo hasta que entre el PR #4 (el CI de la base corre `composer install` sin `COMPOSER_AUTH`,
`ci.yml:17`, y no puede clonar el repositorio vcs privado); un rojo remoto
que se repita igual en la base no lo causa este cambio. El remoto sigue siendo `ci-github.sh`; el revisor compara los
jobs fallidos con los de la base.

## Fuera de alcance

- `composer.json` y el cambio de paquete compartido: es el PR #4.
- Crear o rotar el secreto `HEFESTO_READ_TOKEN` (ya existe en la organización).
- La entrada `github-actions` y los workflows de `.github/workflows/`.
- Comprobar en GitHub que Dependabot corre bien con el registro: se ve en la siguiente corrida tras el merge.
- Integrar `tests/dependabot.bats` al CI: queda como deuda explícita. Hasta entonces el test solo protege si alguien lo
  corre a mano; una edición de `dependabot.yml` desde la web podría quitar el registro sin que nada falle.
- Usar un token de otra entidad para el registro: nunca. Si Dependabot no resuelve el repo vcs mientras `composer.json`
  apunte fuera de Hefesto-spa, se espera al PR #4; no se cambia el secreto.

PLAN_LISTO
