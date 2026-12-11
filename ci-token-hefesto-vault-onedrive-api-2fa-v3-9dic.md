# hefesto-vault-onedrive-api-2fa-v3: el token de Coolify salía en el argv de curl

Corrección de los dos hallazgos MEDIUM del revisor sobre el trabajo `coolify` de
`.github/workflows/desplegar.yml`. El trabajo está **apagado** a propósito (la GitHub
App de la organización no está registrada, las deploy keys están desactivadas y
Coolify solo escucha en la VPN), pero un workflow apagado que *parece* desplegar es
peor que uno que no existe: si alguien lo enciende sin saber por qué, expone el
runner.

## Dónde estaba el fichero

El workflow **no está en el checkout principal** del repo
(`/home/cesar/Dev/personal/mvp/hefesto-vault-onedrive-api-2fa-v3`, que está en `main`
y no tiene `.github/workflows/`): vive en el worktree del carril de transformación,
`~/ai-worktrees/vault2fa-mvp`, en la rama `feature/minimax-vault2fa-mvp`. Se corrigió
ahí, que es donde el carril lo va a recoger.

`sesion estado` **no** encuentra marcador de sesión en ese repo ni en ese worktree, y
no hay actividad reciente en el worktree, así que no se salta por la regla del
carril vivo.

## Qué tenía

```yaml
api() { curl -fsS -m 30 -H "Authorization: Bearer $COOLIFY_TOKEN" -H 'Accept: application/json' "$COOLIFY_URL/api/v1/$1"; }
```

El token en el **argv** de curl (legible por cualquier usuario del host con `ps` o
`/proc/<pid>/cmdline`, y suele quedar en los logs del runner). Además:

- `COOLIFY_URL` venía del entorno sin validar el esquema: si fuera `http://`, el
  token de despliegue habría viajaría en claro.
- El **token efímero** del contenedor de prueba también iba en el argv de curl
  (`-H "Authorization: Bearer $token"`). Es de un solo uso y muere con el
  contenedor, pero el argv lo ve cualquiera en el host mientras dura la corrida.
- Permisos sin `id-token: none`, checkout sin el SHA exacto, runner sin documentar.

## Qué queda

- **Token fuera del argv**: la llamada a la API baja a `scripts/coolify-despliegue.sh`;
  la cabecera `Authorization` va a curl **por stdin** (`curl -H @-`), con `-q` primero
  (que curl no lea el `.curlrc` del usuario) y `--max-redirs 0`; la respuesta se
  redacta antes de tocarla. El token efímero del contenedor de prueba también sale
  del argv (mismo patrón, por stdin).
- **Destino declarado y demostrado**: la misma política que el guion canónico
  `scripts/estado-coolify.sh` (sha256 `aef98d29…`): `https` por omisión; `http`
  solo con el extremo local de un túnel SSH declarado (listener de SSH verificado) o
  con la dirección exacta del peer WireGuard (ruta comprobada en la máquina que
  hace la petición y destino fijado con `--resolve`). Un nombre resuelto por DNS no
  se admite nunca por `http`. En otro caso, **fallo cerrado**, sin enviar nada y sin
  que el mensaje incluya la URL ni el token.
- **Runner self-hosted**: aislamiento documentado; `checkout` con el SHA exacto y
  `persist-credentials: false`; sin eventos de PR; `permissions: contents: read` con
  `id-token: none`; acciones fijadas por SHA de 40.
- **Fallo explícito sin credencial**: el script aborta antes de tocar la red,
  diciendo qué falta y qué hay que corregir para encender el despliegue.

## Archivos y commit

| Archivo | Qué |
|---|---|
| `scripts/coolify-despliegue.sh` | Nuevo: la llamada a la API, el preflight y la política del destino. |
| `.github/workflows/desplegar.yml` | Token fuera del argv (los dos), `id-token: none`, `ref: ${{ github.sha }}`, runner documentado. |
| `tests/test_workflow_coolify.py` | Nuevo: 13 pruebas (estático + comportamiento, con un `curl` falso que graba su argv). |

Commit: `e4dee81` — «security(ci): saca el token de Coolify del argv y exige un
destino demostrable». Worktree `~/ai-worktrees/vault2fa-mvp`, rama
`feature/minimax-vault2fa-mvp`.

## Verificación

Checker canónico (`tools/security/check-workflow-policy.sh` de `hefesto-scaffold`,
sha verificado contra `origin/main`):

```
Política de workflows OK: permisos explícitos, actions fijadas y sin instaladores remotos inseguros.
```

- `python3 -m unittest discover -s tests -p 'test_*.py'` → **83 pruebas, 0 fallos**.
- `bats tests` → todo en verde.
- `actionlint .github/workflows/desplegar.yml` → 0.
- `shellcheck -S style -x scripts/coolify-despliegue.sh` → 0 (este repo linta a nivel
  `style`, más estricto que `warning`).
- `red-team-fuzzer .` → 0 ALTO, 0 MEDIO.
- `universal-pattern-detector --with-semgrep .` → 0 ALTO, 0 MEDIO (2 BAJO
  preexistentes en `api/server.py`).
- `gitleaks detect --source . --log-opts="--all"` → no leaks found.
