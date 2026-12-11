# Plan r3: la CI instala PyYAML (`integracion-r3`)

Repo: `/home/cesar/Dev/ai-worktrees/hefesto-tareas-vikunja-supabase-integracion-8dic`
Rama: `feature/minimax-integracion-vikunja-8dic` (PR #9 a `develop`, HEAD `bdbfa72`, aprobado por Opus en `integracion-r2`).
Arquitecto: Claude Opus (10-dic). Constructor: Sonnet headless.

## Datos de cliente: no

## Diagnóstico

La CI de la PR #9 (run `48633021534`, job «Compose, sintaxis, pruebas y secretos») falla en «Suite bats»: los tests
50-65 de `tests/coolify_base_datos.bats` y 151-153 de `tests/tls_destino.bats` imprimen
`ERROR: falta PyYAML: no se puede validar la base de datos.` (lo emite `scripts/verificar_base_de_datos.sh:84-86`,
que hace `import yaml`). En local pasan (PyYAML 6.0.3 instalado). Causa: `.github/workflows/ci.yml:21-23` usa
`actions/setup-python@v5` con 3.12, y `ci.yml:25-30` («Instalar bats, jq, age y gitleaks») no instala PyYAML; un
`apt-get install python3-yaml` no serviría, porque el `python3` del PATH es el de setup-python, no el del sistema.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No**: es una dependencia de CI que falta.

## Reglas para el constructor

- `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`; todos los comandos con
  `env -C /home/cesar/Dev/ai-worktrees/hefesto-tareas-vikunja-supabase-integracion-8dic`, sin `cd`.
- Commit con `git -C <repo> -c core.fsmonitor=false commit --only -m "<mensaje literal>" -- .github/workflows/ci.yml`,
  en español y sin atribución a IA.
- Prohibido: `--no-verify`, `*_OMITIR`, Docker, `reset --hard`, force-push, push/PR/merge, editar `verificacion.txt`,
  tocar cualquier otro archivo.

## Tarea 1 — La CI instala PyYAML fijado en el Python de setup-python

**Pasos**
0. Antes de tocar `ci.yml`: registrar el rojo con el primer comando de «Verificación» (`--rojo`); tiene que imprimir
   `orden … FALLA` y `verificar.sh` aceptarlo como rojo válido.
1. `.github/workflows/ci.yml`: justo después del paso «Instalar bats, jq, age y gitleaks» (`ci.yml:25-30`, termina en
   `sudo mv gitleaks /usr/local/bin/`), y por tanto después de `actions/setup-python@v5` (`ci.yml:21-23`) y antes de
   «Suite bats», agregar en el job `validacion` un paso nuevo con la misma sangría que los demás:
   ```yaml
         - name: Instalar PyYAML (lo usa scripts/verificar_base_de_datos.sh)
           run: |
             python3 -m pip install --disable-pip-version-check --only-binary=:all: 'PyYAML==6.0.3'
             python3 -c 'import yaml; print(yaml.__version__)'
   ```
   Nada más en el archivo, y ningún archivo nuevo.
2. Correr el verde **antes** del commit (su última comprobación mira el diff sin commitear); después, el commit.

**Tests de aceptación**
- Rojo (antes del paso 1): la comprobación estructural no encuentra el paso.
- Verde: el paso existe en `jobs.validacion.steps` **entre** setup-python y «Suite bats» (lectura del YAML, no grep),
  `actionlint` sale 0 y solo cambió `.github/workflows/ci.yml`.

**Verificación**
```bash
env -C /home/cesar/Dev/ai-worktrees/hefesto-tareas-vikunja-supabase-integracion-8dic bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh integracion-r3 1 --rojo 'python3 .superpowers/minimax/integracion-r3/orden_pasos.py .github/workflows/ci.yml'
env -C /home/cesar/Dev/ai-worktrees/hefesto-tareas-vikunja-supabase-integracion-8dic bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh integracion-r3 1 'bash -c "python3 .superpowers/minimax/integracion-r3/orden_pasos.py .github/workflows/ci.yml && \$HOME/.local/bin/actionlint .github/workflows/ci.yml && test \"\$(git diff --name-only HEAD)\" = .github/workflows/ci.yml && test \"\$(git status --porcelain --untracked-files=all -- . \":(exclude).superpowers\")\" = \" M .github/workflows/ci.yml\""'
```
`orden_pasos.py` (lo dejó el arquitecto en el slug; no se edita ni se commitea) lee `jobs.validacion.steps` y sale 0
solo si existe un paso con el `name` literal, cuyas líneas de `run` (sin espacios a los costados) son exactamente las
dos del paso 1, sin claves `if`, `shell`, `working-directory` ni `continue-on-error`, con índice mayor que el de
`actions/setup-python` y menor que el de «Suite bats».

**Commit:** `ci: instala PyYAML fijado; el verificador de la base lo necesita y la suite fallaba en GitHub` — rutas: `.github/workflows/ci.yml`.

## Tarea final

```bash
env -C /home/cesar/Dev/ai-worktrees/hefesto-tareas-vikunja-supabase-integracion-8dic bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh integracion-r3 final 'bash -c "test \"\$(git rev-parse HEAD~1)\" = bdbfa72f60fc72e34ccf4bcde3f69a30bc041e3b && test \"\$(git log -1 --format=%s)\" = \"ci: instala PyYAML fijado; el verificador de la base lo necesita y la suite fallaba en GitHub\" && test \"\$(git diff --name-only HEAD~1 HEAD)\" = .github/workflows/ci.yml && test -z \"\$(git status --porcelain --untracked-files=all -- . \":(exclude).superpowers\")\" && python3 .superpowers/minimax/integracion-r3/orden_pasos.py .github/workflows/ci.yml && \$HOME/.local/bin/actionlint .github/workflows/ci.yml"'
env -C /home/cesar/Dev/ai-worktrees/hefesto-tareas-vikunja-supabase-integracion-8dic bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh integracion-r3 final 'red-team-fuzzer .'
```
En local PyYAML está instalado, así que la suite local no prueba el arreglo. **Criterio de aceptación real,
obligatorio antes de `revisar` (lo corre el arquitecto tras el push, con su código de salida real, sin tuberías que lo
oculten):**
```bash
gh pr checks 9 -R Hefesto-spa/hefesto-tareas-vikunja-supabase --watch --interval 60   # tiene que salir 0
id=$(gh run list -R Hefesto-spa/hefesto-tareas-vikunja-supabase --commit "$(git rev-parse HEAD)" --workflow CI --json databaseId -q '.[0].databaseId')
gh run view "$id" -R Hefesto-spa/hefesto-tareas-vikunja-supabase --log > /tmp/claude-1000/ci-r3.log && ! grep -q "falta PyYAML" /tmp/claude-1000/ci-r3.log && ! grep -q "not ok" /tmp/claude-1000/ci-r3.log
```
Se registran con `verificar.sh integracion-r3 final '<comando>'`. Sin ambos en verde no se lanza `revisar`.

## Crítica de Opus, ronda 1 (10-dic) — aplicada

(1) verde por estructura del YAML (`orden_pasos.py`); (2) bloque `run` con `python3` y comprobación de import;
(3) `--only-binary=:all:`; fijar por hash queda fuera de alcance; (4) verde antes del commit y final con `HEAD~1`;
(5) criterio de CI en GitHub explícito; (6) citas de línea corregidas; (7) `$HOME/.local/bin/actionlint`.

## Crítica de Opus, ronda 2 (10-dic) — aplicada

(1) paso 0 con el rojo; (2) `orden_pasos.py` endurecido (líneas exactas, `name` literal, sin `if`/`shell`/
`working-directory`/`continue-on-error`); (3) sin archivos nuevos (status con `--untracked-files=all`); (4) padre y
mensaje del commit fijados; (5) comandos de GitHub exactos y obligatorios antes de `revisar`.

## Fuera de alcance

- Fijar PyYAML por hash (`--require-hashes` exige un archivo de requisitos).
- Cualquier otro cambio de la CI (fijar acciones a SHA, etc.) o del kit.
- Push, PR y merge (los hace el arquitecto; zona sensible: PR sin merge).

PLAN_LISTO
