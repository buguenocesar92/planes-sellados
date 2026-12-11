Ya tengo lo necesario. Lo que encontré en el repo cambia algunos de los hechos del objetivo; los detallo en el Diagnóstico.

# Plan: archivar las 15 ramas locales en `muni-graneros/venta-puestos`

## Diagnóstico

Leí estos archivos: `.git/config`, `.git/HEAD`, `.git/refs/**`, `.git/worktrees/*/HEAD` y `.github/workflows/ci-cd.yml`.

1. **El remoto del clon principal no es el que dice el objetivo.** En `.git/config:9` aparece `url = https://github.com/muni-graneros/venta-puestos.git`, por HTTPS. No es `git@github-graneros:...`. Si se hace push con `origin`, se usa la credencial HTTPS que esté guardada, y esa puede ser la de la cuenta personal. **Todo push y todo ls-remote de este plan usa la URL SSH explícita**, no `origin`. No hay que modificar `.git/config`.
2. **Hay upstreams peligrosos.** En `.git/config:29-37`, las ramas `release/3.25.1`, `bugfix/codex-ficha-rut` y `bugfix/codex-codigo-autorizacion` tienen `merge = refs/heads/feature/actualizacion-8-diciembre`. Un `git push` sin refspec, o con `-u`, podría escribir sobre la rama `feature/actualizacion-8-diciembre` del remoto. **Solo se permiten refspecs explícitos `refs/heads/X:refs/heads/archive/X`, sin `-u` y sin `--force`.**
3. **Hay 22 ramas locales** en `.git/refs/heads/` y `packed-refs` está vacío. Las 15 del objetivo existen todas. Además hay 4 locales que no tienen ref de seguimiento en `refs/remotes/origin/`: `develop`, `bugfix/copilot-auth-domain`, `feature/copilot-formulario-publico` y `feature/copilot-sync-local`. El objetivo no las menciona. La Tarea 1 comprueba si su contenido ya está en el remoto. **No se publican**: solo se informan.
4. **El remoto local va al día con el main municipal.** `.git/refs/remotes/origin/main` = `e8f594713a9678a2aafc5fd6044d295e8eb1c20c`, que coincide con el main=e8f5947 del objetivo.
5. **Worktrees:** hay 17 en `.git/worktrees/` y comparten refs con este repo, así que las ramas que usan ya están en la lista. Los HEAD que revisé apuntan a ramas, no a commits sueltos: por ejemplo, `venta-puestos-codex-cierre-20261026/HEAD` → `release/3.25.1`. La Tarea 1 confirma que ninguno quedó en detached HEAD y lista los que tienen cambios sin commitear. Esos cambios no se pueden archivar con push y quedan solo informados.
6. **El CI puede dispararse según el contenido de cada rama.** En `.github/workflows/ci-cd.yml:7-8` el push solo dispara en `main`, y el deploy (`:45`) solo corre en main o con dispatch manual. Pero GitHub evalúa el workflow **que trae el commit empujado**. Si alguna rama archivada tiene un `ci-cd.yml` distinto, por ejemplo con push en todas las ramas, podría ejecutar build o deploy en el runner municipal. La Tarea 1 lo bloquea.
7. **No es una tarea de código.** No se modifica ningún archivo versionado. Lo que hace las veces de "test TDD" es un script de verificación que vive **fuera del repo**: primero falla y después pasa.

Variables que se usan en todas las tareas (definirlas en cada shell nueva):

```bash
REPO=/home/cesar/Dev/muni/venta-puestos
MUNI=git@github-graneros:muni-graneros/venta-puestos.git
PERSONAL=https://github.com/buguenocesar92/venta-puestos.git
ESTADO=/home/cesar/.local/state/minimax-arquitecto/venta-puestos-6649b13d0242/venta-puestos-mudanza-municipal
```

## Tarea 1: Comprobaciones previas (solo lectura; si algo falla, DETENERSE)

**Archivos:** ninguno se modifica. La única escritura permitida es `git fetch`, que actualiza `refs/remotes/origin/*` y `FETCH_HEAD`.

Ejecutar en este orden:

```bash
# 1a. El alias SSH autentica como la cuenta municipal
ssh -T git@github-graneros 2>&1 | head -1
```
Salida esperada: una línea que contiene `Hi muni-graneros!`. Si dice otro usuario o da error → DETENERSE y reportar.

```bash
# 1b. Refrescar los refs remotos usando SSH (no toca ramas locales)
git -C "$REPO" fetch "$MUNI" '+refs/heads/*:refs/remotes/origin/*'
git -C "$REPO" rev-parse refs/remotes/origin/main
```
Salida esperada: `e8f594713a9678a2aafc5fd6044d295e8eb1c20c`. Si sale otro SHA (alguien empujó a main), continuar, pero anotarlo en el reporte final.

```bash
# 1c. Todavía no existe ningún archive/ en el remoto
git ls-remote --heads "$MUNI" 'refs/heads/archive/*'
```
Salida esperada: vacía. Si aparece alguna línea → DETENERSE y reportarla (nunca se sobrescribe).

```bash
# 1d. Las 15 ramas existen y cada una tiene commits que no están en origin/main
for r in bugfix/codex-codigo-autorizacion bugfix/codex-ficha-rut feature/claude-clon-firebase-seguro feature/claude-clon-t4 feature/claude-clon-t56 feature/claude-clon-t7 feature/claude-colores feature/claude-panel-optin feature/claude-ui-form feature/claude-ui-inscritos feature/claude-ui-puestos feature/claude-voucher feature/claude-voucher-correo-panel feature/claude-voucher-panel release/3.25.1; do
  printf '%s %s %s\n' "$r" "$(git -C "$REPO" rev-parse --verify "refs/heads/$r")" "$(git -C "$REPO" rev-list --count refs/remotes/origin/main.."refs/heads/$r")"
done | tee "$ESTADO/manifiesto-ramas.txt"
```
Salida esperada: 15 líneas `rama sha40 N`, con N ≥ 1 en todas. Si una rama da error en `rev-parse` → DETENERSE.

```bash
# 1e. Ninguna rama trae workflows distintos de los de main
for r in $(awk '{print $1}' "$ESTADO/manifiesto-ramas.txt"); do
  git -C "$REPO" diff --quiet refs/remotes/origin/main "refs/heads/$r" -- .github/ || echo "WORKFLOW_DISTINTO $r"
done
```
Salida esperada: vacía. **Si aparece alguna línea `WORKFLOW_DISTINTO`, DETENERSE.** No hacer push de ninguna rama. Reportar la lista junto con la salida de `git -C "$REPO" diff refs/remotes/origin/main refs/heads/<rama> -- .github/` para que César decida. No hay que decidir por cuenta propia si el cambio es inofensivo.

```bash
# 1f. Las 4 ramas extra: ¿ya está su contenido en el remoto?
for r in develop bugfix/copilot-auth-domain feature/copilot-formulario-publico feature/copilot-sync-local; do
  printf '%s pendientes=%s\n' "$r" "$(git -C "$REPO" rev-list --count "refs/heads/$r" --not --remotes=origin)"
done
```
No se bloquea. Anotar en el reporte final las que tengan `pendientes` > 0. **No publicarlas.**

```bash
# 1g. Worktrees en detached HEAD o con cambios sin commitear
git -C "$REPO" worktree list --porcelain | grep -c '^detached' || true
git -C "$REPO" worktree list --porcelain | awk '/^worktree /{print $2}' | while read -r wt; do
  [ -d "$wt" ] && [ -n "$(git -C "$wt" status --porcelain 2>/dev/null)" ] && echo "SUCIO $wt"
done
```
Salida esperada: `0` en la primera línea. Si sale > 0 → DETENERSE y reportar `git -C "$REPO" worktree list`. Las líneas `SUCIO` solo se informan. No hacer commit ni stash en esos worktrees.

**Criterios de aceptación:** 1a contiene `Hi muni-graneros!`. 1c está vacía. `manifiesto-ramas.txt` tiene exactamente 15 líneas, todas con N ≥ 1. 1e está vacía. 1g da `0`.

## Tarea 2: Escribir el script de verificación (TDD: tiene que fallar ahora)

**Archivo a crear:** `$ESTADO/verificar-archivo.sh`, fuera del repo. No crearlo dentro de `$REPO`.

Contenido COMPLETO:

```bash
#!/usr/bin/env bash
# Verifica que las 15 ramas locales están publicadas como archive/* en el repo
# municipal con el mismo SHA, y que el repo personal no tiene nada que no esté en el municipal.
set -uo pipefail
REPO=/home/cesar/Dev/muni/venta-puestos
MUNI=git@github-graneros:muni-graneros/venta-puestos.git
PERSONAL=https://github.com/buguenocesar92/venta-puestos.git
RAMAS=(
  bugfix/codex-codigo-autorizacion bugfix/codex-ficha-rut
  feature/claude-clon-firebase-seguro feature/claude-clon-t4 feature/claude-clon-t56
  feature/claude-clon-t7 feature/claude-colores feature/claude-panel-optin
  feature/claude-ui-form feature/claude-ui-inscritos feature/claude-ui-puestos
  feature/claude-voucher feature/claude-voucher-correo-panel feature/claude-voucher-panel
  release/3.25.1
)
fallos=0
remoto=$(git ls-remote "$MUNI") || { echo "ERROR ls-remote municipal"; exit 2; }

for r in "${RAMAS[@]}"; do
  local_sha=$(git -C "$REPO" rev-parse --verify "refs/heads/$r")
  remoto_sha=$(awk -v ref="refs/heads/archive/$r" '$2==ref{print $1}' <<<"$remoto")
  if [[ "$remoto_sha" == "$local_sha" ]]; then
    echo "OK archive/$r $local_sha"
  else
    echo "FALTA archive/$r local=$local_sha remoto=${remoto_sha:-ninguno}"
    fallos=$((fallos+1))
  fi
done

n_archive=$(awk '$2 ~ /^refs\/heads\/archive\//' <<<"$remoto" | wc -l)
echo "TOTAL_ARCHIVE $n_archive"
[[ "$n_archive" -eq 15 ]] || fallos=$((fallos+1))

muni_main=$(awk '$2=="refs/heads/main"{print $1}' <<<"$remoto")
git -C "$REPO" fetch --quiet "$MUNI" main || { echo "ERROR fetch municipal"; exit 2; }

personal=$(git ls-remote --heads --tags "$PERSONAL") || { echo "ERROR ls-remote personal"; exit 2; }
while read -r sha ref; do
  [[ -z "$sha" ]] && continue
  if ! git -C "$REPO" cat-file -e "${sha}^{commit}" 2>/dev/null; then
    git -C "$REPO" fetch --quiet "$PERSONAL" "$ref" || true
  fi
  if git -C "$REPO" merge-base --is-ancestor "$sha" "$muni_main" 2>/dev/null \
     || grep -q "^$sha" <<<"$remoto"; then
    echo "OK personal $ref contenido en municipal"
  else
    echo "FALTA personal $ref $sha no está en municipal"
    fallos=$((fallos+1))
  fi
done <<<"$personal"

personal_main=$(awk '$2=="refs/heads/main"{print $1}' <<<"$personal")
pend=$(git -C "$REPO" rev-list --count "$personal_main" "^$muni_main")
echo "PERSONAL_MAIN_NO_EN_MUNICIPAL $pend"
[[ "$pend" -eq 0 ]] || fallos=$((fallos+1))

echo "FALLOS $fallos"
exit $(( fallos > 0 ? 1 : 0 ))
```

Comando:
```bash
chmod +x "$ESTADO/verificar-archivo.sh" && "$ESTADO/verificar-archivo.sh"; echo "exit=$?"
```
Salida esperada **ahora (rojo)**: 15 líneas `FALTA archive/...`, luego `TOTAL_ARCHIVE 0`, líneas `OK personal refs/heads/main ...` (y una por cada otra rama o tag personal), `PERSONAL_MAIN_NO_EN_MUNICIPAL 0`, `FALLOS 16` y `exit=1`.
Si ya en este paso aparece alguna línea `FALTA personal ...` → DETENERSE: el municipal no contiene todo el repo personal y el objetivo parte de un hecho falso.

**Criterios de aceptación:** el script existe fuera de `$REPO`, termina con `exit=1`, la única causa de fallo son los `archive/` y `PERSONAL_MAIN_NO_EN_MUNICIPAL 0`.

## Tarea 3: Publicar las 15 ramas como `archive/*` (un solo push atómico)

**Archivos:** ninguno. Esta tarea solo crea refs en el remoto.

Comando EXACTO. No agregar `-u`, `--force`, `--force-with-lease`, `--mirror`, `--all` ni `--tags`, y no usar `origin`:

```bash
git -C "$REPO" push --atomic "$MUNI" \
  refs/heads/bugfix/codex-codigo-autorizacion:refs/heads/archive/bugfix/codex-codigo-autorizacion \
  refs/heads/bugfix/codex-ficha-rut:refs/heads/archive/bugfix/codex-ficha-rut \
  refs/heads/feature/claude-clon-firebase-seguro:refs/heads/archive/feature/claude-clon-firebase-seguro \
  refs/heads/feature/claude-clon-t4:refs/heads/archive/feature/claude-clon-t4 \
  refs/heads/feature/claude-clon-t56:refs/heads/archive/feature/claude-clon-t56 \
  refs/heads/feature/claude-clon-t7:refs/heads/archive/feature/claude-clon-t7 \
  refs/heads/feature/claude-colores:refs/heads/archive/feature/claude-colores \
  refs/heads/feature/claude-panel-optin:refs/heads/archive/feature/claude-panel-optin \
  refs/heads/feature/claude-ui-form:refs/heads/archive/feature/claude-ui-form \
  refs/heads/feature/claude-ui-inscritos:refs/heads/archive/feature/claude-ui-inscritos \
  refs/heads/feature/claude-ui-puestos:refs/heads/archive/feature/claude-ui-puestos \
  refs/heads/feature/claude-voucher:refs/heads/archive/feature/claude-voucher \
  refs/heads/feature/claude-voucher-correo-panel:refs/heads/archive/feature/claude-voucher-correo-panel \
  refs/heads/feature/claude-voucher-panel:refs/heads/archive/feature/claude-voucher-panel \
  refs/heads/release/3.25.1:refs/heads/archive/release/3.25.1
```

Salida esperada: 15 líneas ` * [new branch]      <rama> -> archive/<rama>`. GitHub también puede imprimir mensajes `remote: Create a pull request for 'archive/...'`; son normales.
Si aparece `rejected`, `protected branch`, `GH013` o cualquier error → **no reintentar con otras opciones**. Con `--atomic` no se habrá creado nada. Reportar la salida completa y DETENERSE.

Comprobación posterior de que la configuración local no cambió:
```bash
git -C "$REPO" config --get branch.release/3.25.1.merge
```
Salida esperada: `refs/heads/feature/actualizacion-8-diciembre`, igual que antes. Es la prueba de que no se usó `-u`.

**Criterios de aceptación:** el push termina con exit 0 y 15 `[new branch]`. Ninguna línea menciona `main`, `feature/actualizacion-8-diciembre`, `release/3.25.0` ni `forced update`.

## Tarea 4: Verificación (verde) y que el CI no se haya disparado

```bash
"$ESTADO/verificar-archivo.sh"; echo "exit=$?"
```
Salida esperada: 15 líneas `OK archive/<rama> <sha>`, con SHAs idénticos a los de `manifiesto-ramas.txt`, y además:
```
TOTAL_ARCHIVE 15
OK personal refs/heads/main contenido en municipal
PERSONAL_MAIN_NO_EN_MUNICIPAL 0
FALLOS 0
exit=0
```

Confirmar que no hubo ejecuciones de Actions por el push:
```bash
gh run list --repo muni-graneros/venta-puestos --limit 10 --json headBranch,event,status,createdAt
```
Salida esperada: ningún elemento con `headBranch` que empiece por `archive/`. Si aparece alguno → reportarlo de inmediato con su `databaseId`. **No cancelar ni re-ejecutar nada.**

Y la lista explícita que pide el objetivo:
```bash
git ls-remote --heads "$MUNI" 'refs/heads/archive/*' | wc -l
```
Salida esperada: `15`.

**Criterios de aceptación:** el script termina con `exit=0` y `FALLOS 0`, el `wc -l` da `15`, y no hay runs en `archive/*`.

## Tarea 5: Marcar el repo personal como duplicado obsoleto (solo la descripción)

Sin commits en el repo personal: un commit rompería "diff main vs personal vacío". Sin archivar, sin borrar y sin cambiar la visibilidad.

```bash
gh auth status 2>&1 | grep -E 'Logged in|Active account'
gh repo view buguenocesar92/venta-puestos --json description,isArchived,viewerPermission
```
Si `viewerPermission` no es `ADMIN` ni `MAINTAIN` → **no cambiar de cuenta por cuenta propia**. DETENERSE en esta tarea y anotar en el reporte: "La descripción del repo personal la tiene que actualizar César desde la cuenta buguenocesar92". El resto del plan sigue siendo válido.

Si el permiso alcanza, ejecutar EXACTAMENTE esto:
```bash
gh repo edit buguenocesar92/venta-puestos \
  --description "OBSOLETO: duplicado. El repositorio canónico es https://github.com/muni-graneros/venta-puestos" \
  --homepage "https://github.com/muni-graneros/venta-puestos"
gh repo view buguenocesar92/venta-puestos --json description,isArchived
```
Salida esperada: `description` igual al texto de arriba y `"isArchived": false`.
Después, volver a correr `"$ESTADO/verificar-archivo.sh"`: tiene que seguir dando `FALLOS 0`.

**Criterios de aceptación:** la descripción quedó actualizada o el motivo de no hacerlo quedó reportado, `isArchived` sigue en `false` y el script sigue en verde.

## Tarea 6: Reporte final

Imprimir, sin valores secretos:
- el contenido de `$ESTADO/manifiesto-ramas.txt`;
- la salida final del script;
- el resultado de 1f: las 4 ramas extra con `pendientes` > 0, si las hay;
- los worktrees `SUCIO` de 1g;
- si el SHA de main cambió en 1b;
- el resultado de la Tarea 5.

Dejar escrito que **borrar o archivar el repo personal** y **publicar las 4 ramas extra** quedan pendientes de una decisión explícita de César.

## Fuera de alcance

- Borrar, archivar, renombrar o cambiar la visibilidad de `buguenocesar92/venta-puestos`, y hacer commits o push hacia él.
- Borrar refs (`push --delete`, `:ref`) o forzar (`--force`, `--force-with-lease`, `+` en el refspec) en cualquier remoto.
- Hacer push a `main`, `feature/actualizacion-8-diciembre`, `release/3.25.0` o a cualquier ref que no sea uno de los 15 `archive/*`.
- Publicar `develop`, `bugfix/copilot-auth-domain`, `feature/copilot-formulario-publico` o `feature/copilot-sync-local` (solo se informan).
- Modificar `.git/config`: la URL de `origin` y los upstreams, incluidos los de `.git/config:29-37`, se quedan como están.
- Borrar ramas locales o worktrees, y hacer commit o stash en worktrees con cambios.
- Editar cualquier archivo versionado, incluido `.github/workflows/ci-cd.yml`.
- Fusionar, comentar o tocar las PRs #3 y #4 del repo municipal.
- Desplegar a Firebase, lanzar `workflow_dispatch`, cancelar o re-ejecutar runs, o cambiar `vars.DEPLOY_FIREBASE` o los secrets.
- Cualquier cambio en paginaweb-graneros o Filament.
- Leer `~/.ssh/config`, llaves, `.env` o credenciales de `gh`/git.

PLAN_LISTO
