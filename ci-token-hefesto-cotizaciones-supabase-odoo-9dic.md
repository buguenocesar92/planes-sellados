# hefesto-cotizaciones-supabase-odoo: el token de Coolify salía en el argv de curl

Corrección de los dos hallazgos MEDIUM del revisor sobre el trabajo `coolify` del
workflow de despliegue. El trabajo está **apagado** a propósito (la GitHub App de la
organización no está registrada, las deploy keys están desactivadas y Coolify solo
escucha en la VPN), pero un workflow apagado que *parece* desplegar es peor que uno
que no existe: si alguien lo enciende sin saber por qué, expone el runner.

## Qué tenía

1. **El token en el argv.** La llamada a la API estaba incrustada en el YAML:

   ```yaml
   api() { curl -fsS -m 30 -H "Authorization: Bearer $COOLIFY_TOKEN" ... }
   ```

   El argv de un proceso lo lee cualquier usuario del host (`ps`,
   `/proc/<pid>/cmdline`) y suele quedar en los logs del runner.

2. **Destino sin validar.** `COOLIFY_URL` venía del entorno sin comprobar el
   esquema: si fuera `http://`, el token de despliegue habría viajaría en claro.

3. **Permisos y runner.** `permissions: contents: read` sin `id-token: none`, el
   checkout sin el SHA exacto, y el aislamiento del runner sin documentar.

## Qué queda

### El token fuera del argv

La llamada a la API baja a `scripts/coolify-despliegue.sh` (así se puede probar y
revisar aparte). La cabecera `Authorization` se le pasa a curl **por stdin**:

```bash
printf 'Authorization: Bearer %s\n' "$COOLIFY_TOKEN" |
    curl -q -fsS -m 30 --max-redirs 0 -H @- -H 'Accept: application/json' ...
```

- `-q` va **primero**: curl no lee el `.curlrc` del usuario, que podría traer
  `insecure`.
- `--max-redirs 0`: un 3xx es un fallo, no un reintento en otro sitio.
- La respuesta se redacta (`Authorization: Bearer [REDACTED]`) y no se imprime en claro.

### La política del destino (la del guion canónico)

El script aplica la misma política que `scripts/estado-coolify.sh`
(sha256 `aef98d291c36fc8420784d1e37072d4ddb9de9c2ad3b2cebeb4caac297e97c1a`):

- **`https` es lo único admisible por omisión** (certificado verificado, nunca
  `--insecure`).
- **`http` solo con un destino declarado y demostrado**:
  - el **extremo local de un túnel SSH** declarado (`COOLIFY_SSH_TUNNEL`): tiene que
    ser loopback exacto y tiene que haber un listener de SSH en ese puerto
    (`ss -ltnp`);
  - la **dirección exacta del peer WireGuard** (`COOLIFY_PEER_WG`): se comprueba la
    ruta hacia esa dirección en la máquina que hace la petición y el destino se
    **fija con `--resolve`** para que el DNS no lo pueda cambiar.
- Un **nombre** de host resuelto por DNS no se admite nunca por `http`.
- En cualquier otro caso, **fallo cerrado**: se aborta sin enviar nada y el mensaje
  **no incluye ni la URL ni el token**.

### El runner self-hosted

El trabajo documenta el aislamiento (host de la VPN de Hefesto, red que sí llega al
panel, lo administra la misma persona que escribe el repo) y deja de ejecutar
código no confiable: `checkout` con el **SHA exacto** y `persist-credentials:
false`, sin eventos de PR, permisos `contents: read` con `id-token: none` y
acciones fijadas por SHA de 40.

### Fallo explícito sin credencial

Sin `COOLIFY_URL`, `COOLIFY_APP_UUID` o `COOLIFY_TOKEN`, el script aborta **antes de
tocar la red** diciendo qué falta y qué hay que corregir para encender el
despliegue (registrar la GitHub App, activar las deploy keys, tener el runner con
la etiqueta `coolify`, definir las variables y el secreto, poner
`COOLIFY_DESPLIEGUE=true`). Un fallo genérico dejaba a ciegas a quien lo intentaba.

## Archivos y commits

| Archivo | Qué |
|---|---|
| `scripts/coolify-despliegue.sh` | Nuevo: la llamada a la API, el preflight y la política del destino. |
| `.github/workflows/desplegar.yml` | Token fuera del argv, `id-token: none`, `ref: ${{ github.sha }}`, runner documentado. |
| `tests/workflow-coolify.test.mjs` | Nuevo: 13 pruebas (estático + comportamiento, con un `curl` falso que graba su argv). |
| `docs/DESPLIEGUE.md` | Documenta el manejo del token, la política del destino y el runner. |

| Commit | Qué |
|---|---|
| `944fae4` | Saca el token del argv y blinda el trabajo self-hosted. |
| `368c4f5` | Exige que el destino de Coolify se declare y se demuestre. |

HEAD de la rama al cerrar: `1ba98c2` (los dos commits de arriba siguen en la
historia; el HEAD avanzó con trabajo posterior del mismo carril).

## Verificación

Checker canónico (`tools/security/check-workflow-policy.sh` de `hefesto-scaffold`,
sha verificado contra `origin/main`):

```
Política de workflows OK: permisos explícitos, actions fijadas y sin instaladores remotos inseguros.
```

- `node --test "tests/**/*.test.mjs"` → **85 pruebas, 0 fallos**.
- `actionlint .github/workflows/desplegar.yml` → 0.
- `shellcheck -S warning scripts/coolify-despliegue.sh` → 0.
- `red-team-fuzzer .` → 0 ALTO, 0 MEDIO.
- `universal-pattern-detector --with-semgrep .` → 0 ALTO, 0 MEDIO (1 BAJO previo en `app/page.tsx`).
- `gitleaks detect --source . --log-opts="--all"` → no leaks found.

## El mismo hallazgo en otros repos (NO tocados)

| Repos | Por qué se saltan |
|---|---|
| `mvp/hefesto-reservas-supabase-odoo` | Marcador de sesión **ajeno y vivo** (`minimax: transformacion total a Hefesto del kit reservas (grupo B)`). |
| `mvp/hefesto-soporte-supabase-odoo` | Marcador de sesión **ajeno y vivo** (grupo B). |
| `~/ai-worktrees/privacidad-registro-soporte-20261209` | Es el mismo carril vivo de soporte. |
| `~/ai-worktrees/hefesto-taller-grupo-b-20261208` | Carril «grupo B». |

Los cuatro tienen exactamente el mismo patrón (`api()` con el token en el argv) y se
arreglan con el mismo guion y las mismas pruebas cuando el carril termine.

## Tensión con el CLAUDE.md del repo

El `CLAUDE.md` de este repo dice «no cambies configuraciones de despliegue de
Coolify». El encargo explícito de esta tarea es exactamente ese fichero, y el
cambio **no toca la configuración de despliegue en el panel**: no habilita el
trabajo, no cambia el destino, no toca las deploy keys ni la GitHub App. Solo
cambia cómo viaja la credencial y qué se exige para encenderlo. Queda anotado por
si César prefiere otra lectura.
