# dependabot-registries-r2: Dependabot puede resolver el repositorio vcs privado de composer

> Construye haiku headless; revisa Copilot cuenta 2. Lo lanza el coordinador, no el arquitecto.
> Si `verificacion.txt` tiene un bloque `### VERIFICAR inicio` sin su fin, NO lo toques: escribe `bloqueo.md` con la línea y PARA.

Repo `Hefesto-spa/hefesto-arcop-open-gen-auditor`, worktree `~/ai-worktrees/auditor-dependabot-registries`, rama
`bugfix/dependabot-registries` desde `origin/develop` (base `5a592b70ba1a61bce2feda3b211ad9b960ccc8bb`). El PR a `develop` **no se abre** (ni siquiera en borrador) hasta que el PR #4 esté fusionado: antes de abrirlo, el coordinador comprueba que
`gh pr view 4 -R Hefesto-spa/hefesto-arcop-open-gen-auditor --json state --jq .state` dé `MERGED`. Así el token de Hefesto nunca se presenta contra el repo de la otra organización.
r2 corrige las 6 objeciones de la crítica del plan `dependabot-registries` (que nunca se selló).
el coordinador informa (2026-12-06) que el secreto **de Dependabot** (no de Actions) `HEFESTO_READ_TOKEN` existe en la
organización con visibilidad `private`, que alcanza a este repo privado. El arquitecto no pudo leer sus metadatos (la
API pide `admin:org`); por eso el bloque Remoto trae una comprobación previa del coordinador.

## Datos de cliente: no

## Diagnóstico

- `.github/dependabot.yml:4-15`: la entrada `package-ecosystem: composer` no declara `registries` y el archivo no tiene
  bloque `registries:` de primer nivel. Dependabot no usa los secretos de Actions ni credenciales del entorno: sin un
  registro declarado no puede clonar el repositorio `vcs` privado de `composer.json` y la actualización semanal de
  composer falla.
- Dependabot lee `.github/dependabot.yml` **solo desde la rama por defecto (`main`)**; `target-branch: develop` solo
  cambia dónde abre los PR. Por eso el registro entra en vigor cuando este archivo llega a `main` (release
  `develop → main`), no al fusionar en `develop`.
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
- Cualquier otra salida distinta de 0 de las verificaciones finales 4, 5 o 6 (error de la propia herramienta, o hallazgo en otra línea de los dos archivos): `bloqueo.md` con la salida literal y PARA; no se edita nada para silenciarla.
- Si un escáner (verificaciones finales 4, 5 o 6) sale distinto de 0 con hallazgos **fuera** de `.github/dependabot.yml` y `tests/dependabot.bats`, no se toca nada: `bloqueo.md` con la regla y el archivo:línea, marcado «preexistente en la base 5a592b7», y PARA. La comparación contra la base la hace el coordinador, no el constructor.
- Si un escáner (red-team-fuzzer, universal-pattern-detector/semgrep, gitleaks) marca `password: ${{secrets.HEFESTO_READ_TOKEN}}` en `.github/dependabot.yml` o en `tests/dependabot.bats`, esa línea **no se modifica**: `bloqueo.md` con la salida del escáner (regla y archivo:línea) y PARA. Es una referencia a un secreto, no un secreto.

## Paso 0: `.superpowers/` ignorado

`git check-ignore -q .superpowers/minimax/dependabot-registries-r2/verificacion.txt` tiene que salir 0 (hoy lo ignora
`.git/info/exclude`). Si no, `bloqueo.md` y PARA: no se toca `.gitignore` (sería un tercer archivo).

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
d = yaml.safe_load(open(sys.argv[1], encoding="utf-8"))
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
d = yaml.safe_load(open(sys.argv[1], encoding="utf-8"))
composer = [u for u in d.get("updates", []) if u.get("package-ecosystem") == "composer"]
if not composer:
    sys.exit("no hay ninguna entrada composer en updates")
malas = [u.get("directory") for u in composer if u.get("registries") != ["github-hefesto"]]
sys.exit("composer sin registries [github-hefesto] en: " + ", ".join(map(str, malas)) if malas else 0)
' "$ARCHIVO"
    echo "$output"
    [ "$status" -eq 0 ]
}

@test "todas las actualizaciones siguen apuntando a develop" {
    run python3 -c '
import sys, yaml
d = yaml.safe_load(open(sys.argv[1], encoding="utf-8"))
u = d.get("updates") or []
if len(u) != 2:
    sys.exit("se esperaban 2 entradas en updates, hay %d" % len(u))
if sorted(x.get("package-ecosystem") for x in u) != ["composer", "github-actions"]:
    sys.exit("updates debe tener exactamente composer y github-actions")
malas = [x.get("package-ecosystem") for x in u if x.get("target-branch") != "develop"]
sys.exit("sin target-branch develop: " + ", ".join(map(str, malas)) if malas else 0)
' "$ARCHIVO"
    echo "$output"
    [ "$status" -eq 0 ]
}
```

**2. Rojo.** Primero, que PyYAML esté (si falla, `bloqueo.md` y PARA):

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" dependabot-registries-r2 1 'python3 -c "import yaml"'`

Rojo de los tests 1 y 2 (deben fallar sobre la base):

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" dependabot-registries-r2 1 --rojo 'bats --formatter tap tests/dependabot.bats --filter "registro"'`

Salida esperada: `not ok 1`, `not ok 2`; `verificar.sh` sale 0 (rojo confirmado). Además, el rojo tiene que ser por el motivo correcto (no un error de Python ni una ruta mal resuelta):

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" dependabot-registries-r2 1 'bats --formatter tap tests/dependabot.bats --filter "registro" 2>&1 | grep -q "registro github-hefesto distinto de lo esperado" && bats --formatter tap tests/dependabot.bats --filter "registro" 2>&1 | grep -q "composer sin registries \[github-hefesto\]"'` → sale 0. El test 3 protege lo existente y ya
pasa sobre la base:

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" dependabot-registries-r2 1 'bats --formatter tap tests/dependabot.bats --filter "develop"'` → `ok 1`.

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

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" dependabot-registries-r2 1 'bats --formatter tap tests/dependabot.bats'` → `ok 1`, `ok 2`, `ok 3`.
- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" dependabot-registries-r2 1 'python3 -c "import sys, yaml; yaml.safe_load(open(sys.argv[1], encoding=chr(117)+chr(116)+chr(102)+chr(45)+chr(56)))" .github/dependabot.yml'` → sale 0.

**5. Commit** (en rondas posteriores de revisión, el commit usa `-F .superpowers/minimax/dependabot-registries-r2/commit-<ronda>.txt`, que deja el coordinador; si no existe, `bloqueo.md` y PARA) (el mensaje ya está en `.superpowers/minimax/dependabot-registries-r2/commit-1.txt`; no se edita):

```bash
git add -- tests/dependabot.bats
git -c core.fsmonitor=false commit --only -F .superpowers/minimax/dependabot-registries-r2/commit-1.txt -- .github/dependabot.yml tests/dependabot.bats
```

**Criterios de aceptación:**
1. `registries.github-hefesto` tiene exactamente `type: git`, `url: https://github.com`, `username: x-access-token` y
   `password: ${{secrets.HEFESTO_READ_TOKEN}}`.
2. Toda entrada `package-ecosystem: composer` declara `registries: [github-hefesto]`.
3. Todas las entradas de `updates` conservan `target-branch: develop`.
4. El test falla sobre la base (1 y 2) y pasa entero después del cambio.
5. Uno o más commits (uno por ronda de revisión; nunca `--amend`), con exactamente `.github/dependabot.yml` y `tests/dependabot.bats` (lo comprueba la verificación final 1).

## Verificación final

Todas con `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`, en la raíz del worktree (`actionlint` no aplica: `dependabot.yml` no es un workflow):

1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" dependabot-registries-r2 final 'test "$(git branch --show-current)" = bugfix/dependabot-registries && git merge-base --is-ancestor 5a592b70ba1a61bce2feda3b211ad9b960ccc8bb HEAD && test "$(git diff --name-only 5a592b70ba1a61bce2feda3b211ad9b960ccc8bb..HEAD | sort | tr "\n" " ")" = ".github/dependabot.yml tests/dependabot.bats " && test "$(git rev-list --count 5a592b70ba1a61bce2feda3b211ad9b960ccc8bb..HEAD)" -ge 1'`
2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" dependabot-registries-r2 final 'python3 -c "import sys, yaml; yaml.safe_load(open(sys.argv[1], encoding=chr(117)+chr(116)+chr(102)+chr(45)+chr(56)))" .github/dependabot.yml'`
3. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" dependabot-registries-r2 final '~/bin/carga-segura depreg-bats -- bats --formatter tap tests/dependabot.bats'`
4. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" dependabot-registries-r2 final '~/bin/carga-segura depreg-rtf -- red-team-fuzzer .'`
5. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" dependabot-registries-r2 final '~/bin/carga-segura depreg-upd -- universal-pattern-detector --with-semgrep .'`
6. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" dependabot-registries-r2 final 'gitleaks git --log-opts="5a592b70ba1a61bce2feda3b211ad9b960ccc8bb..HEAD" --redact --no-banner .'`
7. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" dependabot-registries-r2 final '! git log --format=%B 5a592b70ba1a61bce2feda3b211ad9b960ccc8bb..HEAD | grep -i -E "co-authored-by|generated with|claude|anthropic|minimax|haiku|copilot|openai" && git check-ignore -q .superpowers/minimax/dependabot-registries-r2/plan.md && test -z "$(git status --porcelain)"'`

**Antes del PR (coordinador, solo metadatos, nunca el valor; nunca `gh auth switch`):** todas las llamadas con la cuenta
`buguenocesar92` (rol `admin` en `Hefesto-spa`, verificado el 2026-12-06) inline: `GH_TOKEN="$(gh auth token --user buguenocesar92)" gh …`.

1. `GH_TOKEN="$(gh auth token --user buguenocesar92)" gh pr view 4 -R Hefesto-spa/hefesto-arcop-open-gen-auditor --json state --jq .state` = `MERGED`. Si no, se espera (no es bloqueo).
2. `GH_TOKEN="$(gh auth token --user buguenocesar92)" gh repo view Hefesto-spa/hefesto-arcop-open-gen-auditor --json visibility --jq .visibility` (el 2026-12-06 da `PRIVATE`).
3. `GH_TOKEN="$(gh auth token --user buguenocesar92)" gh api orgs/Hefesto-spa/dependabot/secrets/HEFESTO_READ_TOKEN --jq .visibility`. Se acepta `private` solo si el paso 2 dio `PRIVATE` o `INTERNAL`; `all` siempre; si da `selected`, además `GH_TOKEN="$(gh auth token --user buguenocesar92)" gh api orgs/Hefesto-spa/dependabot/secrets/HEFESTO_READ_TOKEN/repositories --jq '.repositories[].full_name' | grep -x Hefesto-spa/hefesto-arcop-open-gen-auditor`.
   El token de esa cuenta hoy no trae el scope `admin:org` (la API responde 403 pidiéndolo) y **no se le agrega**: es el token por defecto de todas las sesiones paralelas y ampliarlo para leer un metadato sería una escalada de privilegio. En ese caso la comprobación la hace César en la web (*Hefesto-spa → Settings → Secrets and variables → Dependabot → HEFESTO_READ_TOKEN*) y la dicta; el coordinador la escribe en `.superpowers/minimax/dependabot-registries-r2/constancia-secreto.md` (visibilidad y, si es `selected`, la lista de repos; nunca valores). Sin ese archivo, `bloqueo.md` con el error literal de `gh api` (sin tokens) y no se abre el PR; no se sustituye por la palabra del coordinador.

4. `GH_TOKEN="$(gh auth token --user buguenocesar92)" gh api 'repos/Hefesto-spa/hefesto-arcop-open-gen-auditor/contents/composer.json?ref=develop' --jq .content | base64 -d | python3 -I -c 'import sys,json; r=json.load(sys.stdin).get("repositories",{}); r=r.values() if isinstance(r,dict) else r; malas=[x.get("url") for x in r if isinstance(x,dict) and x.get("type") in ("vcs","git") and "github.com" in str(x.get("url","")) and not str(x.get("url","")).startswith("https://github.com/Hefesto-spa/")]; print(*malas, sep="\n"); sys.exit(1 if malas else 0)'` sale 0: el token de Hefesto solo se presenta a un repo de Hefesto. Recorre todos los repositorios `vcs`/`git` de `github.com`, sea `repositories` objeto o lista: todos tienen que estar en `Hefesto-spa`.
5. Después de abrir el PR: `GH_TOKEN="$(gh auth token --user buguenocesar92)" gh pr view bugfix/dependabot-registries -R Hefesto-spa/hefesto-arcop-open-gen-auditor --json mergeable --jq .mergeable` = `MERGEABLE`. Si da `CONFLICTING`, `bloqueo.md`; lo resuelve el coordinador, no el constructor.

Si alguna comprobación no pasa, `bloqueo.md` y no se abre el PR (o, en la 5, no se sigue).

**Remoto** (lo corre el coordinador después de empujar la rama y abrir el PR a `develop`; el constructor no):

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" dependabot-registries-r2 final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-arcop-open-gen-auditor --sha "$(git rev-parse HEAD)" --intervalo 120'` (desde la raíz de este worktree, con la rama ya empujada)

Criterio: `ci-github.sh` sale **0**, sin excepciones. Como el PR se abre después de fusionar el #4, el CI de `pull_request` corre sobre la fusión con `develop` ya autenticado (`HEFESTO_READ_TOKEN` en `ci.yml`), así que no hay rojo heredado que comparar. Si sale distinto de 0, es CAMBIOS.

## Respuesta a la crítica, ronda 4 (6-dic)

1. Comprobación de URLs: **incorporada**. Recorre todos los repositorios `vcs`/`git`, sea `repositories` objeto o lista. La repetición antes de la release usa la misma comprobación 4.
2. Mensaje del commit de rondas siguientes: **incorporada** (`commit-<ronda>.txt` del coordinador).
3. Codificación: **incorporada**. Cada `open(...)` usa `encoding="utf-8"` (5 lugares).

## Respuesta a la crítica de otra casa, ronda 5 (Copilot cuenta 2, 6-dic; `critica-otra-casa.md`)

1. Filtro `registro`: **falso positivo**. El nombre del test 2 es «cada actualización de composer usa el **registro**»,
   así que `--filter "registro"` (regex sobre el nombre) selecciona los tests 1 y 2. Ya lo había confirmado la crítica
   de la ronda 2.
2. Lista `registries` exacta: **incorporada**. El test 2 exige `registries == ["github-hefesto"]`.
3. Resolución real de Dependabot: no se puede probar antes del merge. Dependabot lee la configuración desde `main`, así
   que la prueba es la primera corrida después de la release; ya está en «Fuera de alcance».
4. Comprobación de URLs sobre `main`: ya está en «Fuera de alcance» (la release `develop → main` repite la
   comprobación 4). Queda precisado: sobre `?ref=main` justo después de la release, y si falla se revierte el registro
   en `main`.

## Respuesta a la crítica de otra casa, ronda 6 (Copilot 2, 9-dic)

1. «Apunta a otro repositorio»: **falso positivo, ya cubierto**. Copilot leyó `git archive` de la base `5a592b7`, donde
   `composer.json` todavía declara el paquete de la otra organización. Justo por eso el PR no se abre hasta que se
   fusione #4 (comprobaciones 1 y 4 de «Antes del PR»).
2. Comillas anidadas en las verificaciones de YAML: **corregido**. La codificación se arma con `chr(...)` para no
   anidar comillas.
3. Test de conservación: **incorporado**. Exige exactamente los ecosistemas `composer` y `github-actions`.

## Respuesta a la crítica de otra casa, ronda 7 (Copilot 2, 9-dic)

1. «Otro repositorio»: se resuelve cuando entre #4. El orden acordado se mantiene: el PR no se abre antes de que #4
   esté `MERGED` (comprobaciones 1 y 4).
2. Alcance del token frente a un registro que cubre todo `https://github.com`: el secreto de Dependabot
   `HEFESTO_READ_TOKEN` es un token **fine-grained** («dependabot-hefesto-read»), de **solo lectura**, limitado a 12
   repos `hefesto-laravel-*` más `hefesto-registro`, que vence el **2027-03-06**. Lo creó César. Fuente: Brain, 6-dic,
   transmitido por el coordinador dev-8e el 9-dic. Aunque el registro presente el token a cualquier host de github.com,
   el token solo da lectura a esos repos de Hefesto. La comprobación 4 sigue exigiendo que cada repositorio `vcs`/`git`
   de `composer.json` sea de `Hefesto-spa`.
3. Que Dependabot resuelva de verdad: es un límite real y queda **declarado como paso posterior al merge a `main`**
   (ver «Fuera de alcance»). Esa primera corrida de composer la verifica el coordinador en la pestaña Dependabot del
   repo; si falla, se abre un slug nuevo.

## Fuera de alcance

- La release `develop → main`: antes de hacerla se repite la comprobación 4 de «Antes del PR» sobre `develop`, y justo después sobre `?ref=main` (el registro se lee desde `main`); si falla en `main`, se revierte el registro en `main`.

- `composer.json` y el cambio de paquete compartido: es el PR #4.
- Crear o rotar el secreto `HEFESTO_READ_TOKEN` (ya existe en la organización).
- La entrada `github-actions` y los workflows de `.github/workflows/`.
- Comprobar en GitHub que Dependabot corre bien con el registro: el registro entra en vigor cuando `.github/dependabot.yml` llega a `main` (release `develop → main`); la comprobación se hace en la primera corrida de composer después de esa release.
- Integrar `tests/dependabot.bats` al CI: queda como deuda explícita. Hasta entonces el test solo protege si alguien lo
  corre a mano; una edición de `dependabot.yml` desde la web podría quitar el registro sin que nada falle.
- Usar un token de otra entidad para el registro: nunca. Si Dependabot no resuelve el repo vcs mientras `composer.json`
  apunte fuera de Hefesto-spa, se espera al PR #4; no se cambia el secreto.

PLAN_LISTO
