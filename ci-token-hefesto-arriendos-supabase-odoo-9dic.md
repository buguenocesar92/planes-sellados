# hefesto-arriendos-supabase-odoo: el token de Coolify salía en el argv de curl

Corrección de los dos hallazgos MEDIUM del revisor sobre el trabajo `coolify` del
workflow de despliegue. El trabajo está **apagado** a propósito (la GitHub App de la
organización no está registrada, las deploy keys están desactivadas y Coolify solo
escucha en la VPN), pero un workflow apagado que *parece* desplegar es peor que uno
que no existe: si alguien lo enciende sin saber por qué, expone el runner.

Este kit es gemelo de `hefesto-cotizaciones-supabase-odoo` (mismo workflow, mismo
patrón); el detalle está en
[`ci-token-hefesto-cotizaciones-supabase-odoo-9dic.md`](ci-token-hefesto-cotizaciones-supabase-odoo-9dic.md).

## Qué tenía

```yaml
api() { curl -fsS -m 30 -H "Authorization: Bearer $COOLIFY_TOKEN" -H 'Accept: application/json' "$COOLIFY_URL/api/v1/$1"; }
```

El token en el **argv** de curl (legible por cualquier usuario del host con `ps` o
`/proc/<pid>/cmdline`, y suele quedar en los logs del runner). Además `COOLIFY_URL`
venía del entorno sin validar el esquema (si fuera `http://`, el token viajaría en
claro), los permisos no fijaban `id-token: none`, el checkout no usaba el SHA exacto
y el aislamiento del runner no estaba documentado.

## Qué queda

- **Token fuera del argv**: la llamada a la API baja a `scripts/coolify-despliegue.sh`;
  la cabecera `Authorization` va a curl **por stdin** (`curl -H @-`), con `-q` primero
  (que curl no lea el `.curlrc` del usuario) y `--max-redirs 0`; la respuesta se
  redacta antes de tocarla.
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

## Archivos y commits

| Archivo | Qué |
|---|---|
| `scripts/coolify-despliegue.sh` | Nuevo: la llamada a la API, el preflight y la política del destino. |
| `.github/workflows/desplegar.yml` | Token fuera del argv, `id-token: none`, `ref: ${{ github.sha }}`, runner documentado. |
| `tests/workflow-coolify.test.mjs` | Nuevo: 13 pruebas (estático + comportamiento, con un `curl` falso que graba su argv). |
| `docs/INSTALACION.md` | Documenta el manejo del token, la política del destino y el runner. |

| Commit | Qué |
|---|---|
| `3ddf317` | Saca el token del argv y blinda el trabajo self-hosted. |
| `af472d4` | Exige que el destino de Coolify se declare y se demuestre. |

Rama: `feature/minimax-transformacion-grupo-b-arriendos-20261207`. HEAD al cerrar:
`d7ad034` (los dos commits de arriba siguen en la historia; el HEAD avanzó con
trabajo posterior del mismo carril).

## Verificación

Checker canónico (`tools/security/check-workflow-policy.sh` de `hefesto-scaffold`,
sha verificado contra `origin/main`):

```
Política de workflows OK: permisos explícitos, actions fijadas y sin instaladores remotos inseguros.
```

- `node --test "tests/**/*.test.mjs"` → **69 pruebas, 0 fallos**.
- `actionlint .github/workflows/desplegar.yml` → 0.
- `shellcheck -S warning scripts/coolify-despliegue.sh` → 0.
- `red-team-fuzzer .` → 0 ALTO, 0 MEDIO.
- `universal-pattern-detector --with-semgrep .` → 0 ALTO, 0 MEDIO, 0 BAJO.
- `gitleaks detect --source . --log-opts="--all"` → no leaks found.

## El mismo hallazgo en otros repos (NO tocados)

`mvp/hefesto-reservas-supabase-odoo` y `mvp/hefesto-soporte-supabase-odoo` tienen el
mismo patrón, pero tienen un **marcador de sesión ajeno y vivo** (carril «grupo B»):
se saltan y quedan anotados.
