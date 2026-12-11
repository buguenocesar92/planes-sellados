# hefesto-pos-source: la URL del webhook de Coolify salía en el argv de curl

Corrección del hallazgo MEDIUM del revisor sobre el **webhook**: la URL del deploy
hook **contiene el secreto** (es la credencial), y `curl -fsS -X POST "${HOOK}"` la
mete en el **argv** de curl, legible por cualquier usuario del host (`ps`,
`/proc/<pid>/cmdline`) y con tendency a quedar en los logs del runner.

## Dónde estaba el fichero

El workflow **no está en el checkout principal** del repo
(`/home/cesar/Dev/personal/mvp/hefesto-pos-source`, que está en `main`): vive en el
worktree del carril de transformación, `~/ai-worktrees/transform-pos-hefesto`, en la
rama `feature/pos-transformacion-hefesto`. Ese worktree estaba **sin marcador de
sesión** y sin proceso vivo, pero su rama la puede seguir otra sesión: para no
tocar su rama, el arreglo se hizo en un worktree propio,
`~/ai-worktrees/fix-webhook-argv-9dic`, sobre la rama
`security/minimax-webhook-argv-9dic` (base: `feature/pos-transformacion-hefesto`).

## Qué tenía

```yaml
- name: Disparar el despliegue en Coolify
  env:
    HOOK: ${{ secrets.COOLIFY_DEPLOY_HOOK }}
  run: |
    set -euo pipefail
    if [ -z "${HOOK}" ]; then
      echo "Falta el secreto COOLIFY_DEPLOY_HOOK: hay que crearlo antes de encender COOLIFY_DESPLIEGUE." >&2
      exit 78
    fi
    curl -fsS -X POST "${HOOK}" -H 'Content-Type: application/json' -d '{"branch":"main"}'
```

El fallo sin credencial (`exit 78` con el mensaje explícito) **estaba bien y se
conserva tal cual**.

## Qué queda

La URL del webhook se le entrega a curl **por stdin**, con la configuración de curl
como fichero piped: en el argv solo queda `--config -`.

```bash
RC=0
CODIGO="$(printf 'url = "%s"\nrequest = "POST"\nheader = "Content-Type: application/json"\ndata = "{\\"branch\\":\\"main\\"}"\n' "$HOOK" \
  | curl -q -fs --max-redirs 0 --config - -o /dev/null -w '%{http_code}' 2>/dev/null)" || RC=$?
if [ "$RC" -ne 0 ]; then
  echo "::error::No se pudo disparar el despliegue en Coolify (curl rc=$RC, http ${CODIGO:-sin respuesta})." >&2
  exit 1
fi
```

- `-q` va **primero**: curl no lee el `.curlrc` del usuario, que podría traer
  `insecure`.
- `--max-redirs 0`: un webhook no debe redirigir; seguir la redirección podría
  mandar el secreto a otro host.
- La URL **no se imprime** ni en el error ni en el log: el mensaje lleva el código de
  curl y el estado HTTP, que bastan para saber qué pasó.
- El `exit 78` con el mensaje «Falta el secreto COOLIFY_DEPLOY_HOOK…» se conserva.
- El workflow no usa `set -x` (con `set -x` la expansión del secreto se imprimiría
  en el log).

## Archivos y commit

| Archivo | Qué |
|---|---|
| `.github/workflows/desplegar.yml` | La URL del webhook sale del argv; curl blindado; la URL no se imprime. |
| `tests/workflow-hook.test.mjs` | Nuevo: comprueba en estático y en comportamiento que la URL no va en el argv, que no hay `set -x`, que curl va blindado, que el `exit 78` sigue ahi y que sin credencial el paso sale con 78 sin llamar a curl. |

Commit: `0fd6b3d` — «security(ci): saca la URL del webhook de Coolify del argv de
curl». Worktree `~/ai-worktrees/fix-webhook-argv-9dic`, rama
`security/minimax-webhook-argv-9dic`.

## Verificación

Checker canónico (`tools/security/check-workflow-policy.sh` de `hefesto-scaffold`,
sha verificado contra `origin/main`):

```
Política de workflows OK: permisos explícitos, actions fijadas y sin instaladores remotos inseguros.
```

- `node --experimental-strip-types scripts/run-tests.mjs` → **16 archivos de prueba,
  0 fallos**.
- El test nuevo se comprobó **rojo con el workflow original** (`-X POST` en el argv)
  y **verde con el arreglado**: no es un verde falso.
- `actionlint .github/workflows/desplegar.yml` → 0.
- `red-team-fuzzer .` → 0 ALTO, 0 MEDIO.
- `universal-pattern-detector --with-semgrep .` → 0 ALTO, 0 MEDIO (2 BAJO
  preexistentes en `components/operations.tsx` y `hooks/use-foco-modal.ts`).
- `gitleaks detect --source . --log-opts="--all"` → no leaks found.

## Nota

Este arreglo es **independiente** del de los kits de Odoo: el webhook es el camino
alternativo (el botón/webhook del panel), no la API de Coolify. El token de la API
(`COOLIFY_TOKEN`) **no** aparece en este workflow.
