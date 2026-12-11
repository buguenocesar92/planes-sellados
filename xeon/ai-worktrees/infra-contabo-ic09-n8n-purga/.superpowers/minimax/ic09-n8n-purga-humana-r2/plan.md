# Plan ic09-n8n-purga-humana-r2: el CI del PR #79 en verde (README: `respaldos-purgar <id> --confirmar-borrado=<id>` partido en dos líneas)

> **r2 (4-dic):** el PR #79 (`bugfix/ic09-n8n-purga-humana` → `feature/hefesto-desplegar`, HEAD `b5bec62`) tiene el job
> «Tests (bats)» en `fail` (run 47260605767, paso `make test`) por dos pruebas:
> - `not ok 1407 README: runbook de respaldos con activación, restauración, corte de NFC, purga, copia local y Hetzner`
>   (`tests/respaldos-rol.bats:510`, el `grep -qF -- 'respaldos-purgar <id> --confirmar-borrado=<id>' README.md`): **la
>   arregla este plan**. El carril reescribió el párrafo de la purga y la cadena quedó partida entre `README.md:926` y
>   `:927`.
> - `not ok 579 proyecto: la isla generada pasa la validación del rol islas junto a portal, control y calify`
>   (`tests/hefesto-desplegar.bats:387`; en el brief figura como «584», el número cambia con la cantidad de tests): es de
>   la base `feature/hefesto-desplegar`, la arregla el PR #76. **Fuera de alcance.**
> «Lint (yamllint, ansible-lint, shellcheck)» y «Secretos (gitleaks)» están en `pass`.
> - **Base de revisión:** `7dae49e70ea2b35c8123480aa7b7e972c21ff2b2` (la del `base.txt` de `ic09-n8n-purga-humana`,
>   anterior al trabajo del carril), para que `revisar` vea el carril entero. El arquitecto sella y deja esa base en el
>   `base.txt` del estado de `ic09-n8n-purga-humana-r2`.
> - **HEAD esperado al empezar:** `b5bec62`. Al cerrar: `b5bec62` + 1 commit (Tarea 1).
> - **Constructor (opción B, 4-dic):** `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-ic09-n8n-purga ic09-n8n-purga-humana-r2`
>   (Codex en sandbox escribe, el script verifica y commitea; nunca MiniMax). Sin bloques `codigo`.
> - **Con la opción B** las reglas para el «constructor» (espera de carga-segura, timeouts, bloqueo.md y PARAR, HEAD y
>   bloque VERIFICAR abierto) las cumple el guion y `construir-b.py`. Las reglas siguen vigentes.
> - Sin decisión de producto: solo se rehace el salto de línea de un párrafo del README.

Repo `infra-contabo` (Hefesto, org `Hefesto-spa`). Worktree `/home/cesar/ai-worktrees/infra-contabo-ic09-n8n-purga`,
rama `bugfix/ic09-n8n-purga-humana`, PR #79 con base `feature/hefesto-desplegar`.

## Trabajo ya implementado (no se reescribe)

Tareas de `ic09-n8n-purga-humana` (plan en `.superpowers/minimax/ic09-n8n-purga-humana/plan.md` y en el estado del
arquitecto): `4172dcd`, `613c0b3`, `a3a0ab8`, `4081206`, `a225c5a`, y `b5bec62` (retira los planes de `.superpowers` del
índice). Este plan no toca nada de eso salvo las líneas 926–927 de `README.md`.

## Diagnóstico

- `README.md:926-927` (HEAD `b5bec62`):
  `idempotente (repo o prefijo inexistente = éxito) y deja \`RESPALDO_PURGADO\`. \`sudo respaldos-purgar <id>` /
  `--confirmar-borrado=<id>\` sigue como la vía manual de root. Después de aprobar, sacar el tenant de`.
  El salto de línea cae dentro del código en línea: en Markdown se ve igual, pero `grep -F` por línea ya no encuentra
  `respaldos-purgar <id> --confirmar-borrado=<id>` en ninguna línea.
- `tests/respaldos-rol.bats:506,510` exige esa cadena literal en `README.md`.
- **La sintaxis no cambió:** en la base `7dae49e` el README la tenía en un bloque de código
  (`sudo respaldos-purgar <id> --confirmar-borrado=<id>`, `README.md:900`), y el script la sigue exigiendo igual:
  `roles/respaldos/files/respaldos-purgar:2` (uso) y `roles/respaldos/files/respaldo:522`
  (`[[ ${2:-} != "--confirmar-borrado=$id" ]]`). Solo se mueve el salto de línea.
- Arreglo: el salto pasa a ir antes del código en línea, que queda entero en `:927`. Otros tests del carril leen ese
  README (`tests/purga-humana.bats:257-270`, «README: …»): se corren en el verde.

## Patrones de diseño (Refactoring Guru)

No amerita patrón: es un salto de línea en documentación.

## Tarea 1: la orden manual de purga en una sola línea del README

Archivo: `README.md` (único).

1. Rojo (reproduce el fallo del CI):
   `bash $S/verificar.sh ic09-n8n-purga-humana-r2 1 --rojo '~/bin/carga-segura ic09-n8n-purga-humana-r2-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "README: runbook de respaldos" tests/respaldos-rol.bats'`
2. Cambio (texto exacto). Reemplazar las dos líneas:

```text
idempotente (repo o prefijo inexistente = éxito) y deja `RESPALDO_PURGADO`. `sudo respaldos-purgar <id>
--confirmar-borrado=<id>` sigue como la vía manual de root. Después de aprobar, sacar el tenant de
```

   por:

```text
idempotente (repo o prefijo inexistente = éxito) y deja `RESPALDO_PURGADO`.
`sudo respaldos-purgar <id> --confirmar-borrado=<id>` sigue como la vía manual de root. Después de aprobar, sacar el tenant de
```

   `git diff --numstat -- README.md`: `2	2`. El texto renderizado no cambia.
3. Verde:
   `bash $S/verificar.sh ic09-n8n-purga-humana-r2 1 '~/bin/carga-segura ic09-n8n-purga-humana-r2-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "README: runbook de respaldos" tests/respaldos-rol.bats'`
   `bash $S/verificar.sh ic09-n8n-purga-humana-r2 1 '~/bin/carga-segura ic09-n8n-purga-humana-r2-t1b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "^README: " tests/purga-humana.bats'`
4. Commit:
   `git -c core.fsmonitor=false commit --only -m "docs(readme): la orden manual respaldos-purgar <id> --confirmar-borrado=<id> vuelve a una sola línea (el test del runbook la busca por línea)" -- README.md`

## Final

```
bash $S/verificar.sh ic09-n8n-purga-humana-r2 final '~/bin/carga-segura ic09-n8n-purga-humana-r2-final -- red-team-fuzzer .'
bash $S/verificar.sh ic09-n8n-purga-humana-r2 final '~/bin/carga-segura ic09-n8n-purga-humana-r2-final -- universal-pattern-detector --with-semgrep .'
```

La suite bats completa, los linters y gitleaks los corre el CI del PR.

### Final remoto (solo el arquitecto)

Lo corre el arquitecto después de empujar la rama. **El guion del ejecutor no lo corre**. Mientras el PR #76 no esté en
`feature/hefesto-desplegar`, «Tests (bats)» seguirá en `fail` por `tests/hefesto-desplegar.bats:387` (de la base): el
arquitecto corre este final cuando #76 esté fusionado (el CI del PR prueba la mezcla con la base; volver a correr el
job o empujar de nuevo) y, si solo falla esa prueba, lo anota en vez de darlo por verde.

```
bash $S/verificar.sh ic09-n8n-purga-humana-r2 final 'P=79 && gh pr checks "$P" -R Hefesto-spa/infra-contabo --watch --interval 300 && test "$(gh pr view "$P" -R Hefesto-spa/infra-contabo --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'
```

Los tres jobs de `ci.yml` son obligatorios y deben quedar en `pass` por nombre exacto: «skipping» no vale.

## Límites del constructor

- Motor: bats, envuelto en `~/bin/carga-segura`. Nunca `CARGA_MAX_TRABAJOS` ni `CARGA_MAX`.
- (a) Prohibido docker y toda inspección de contenedores o procesos ajenos (los `docker` de los tests son stubs). No
  hay `## Docker permitido`.
- (b) Prohibido leer `.env`, sops, tokens o llaves; nada contra servidores.
- (c) Prohibido editar `verificacion.txt` a mano. (d) Bloque VERIFICAR abierto: bloqueo.md y parar.
- (e) Prohibido `gh`, push y el final remoto.
- Nunca commitear nada bajo `.superpowers/`.

## Guion del ejecutor (opción B)

Lo corre `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-ic09-n8n-purga ic09-n8n-purga-humana-r2`.
Sin bloques `codigo`.

```guion tarea=0 fase=shell
make hooks && test "$(git config --get core.hooksPath)" = .githooks || exit 1
if [ "$(git rev-parse HEAD)" != "$(git rev-parse b5bec62)" ]; then
  echo "HEAD no es b5bec62 (otra sesión lo movió):"
  git log --oneline -5
  exit 1
fi
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=1 fase=shell
~/bin/carga-segura ic09-n8n-purga-humana-r2-espera -- true
bash $S/verificar.sh ic09-n8n-purga-humana-r2 1 --rojo '~/bin/carga-segura ic09-n8n-purga-humana-r2-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "README: runbook de respaldos" tests/respaldos-rol.bats'
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
if [[ $b != *"--confirmar-borrado=<id>"* ]]; then
  printf '%s\n' "- Tarea 1, rojo t1: el test del runbook no falló por la cadena de respaldos-purgar (ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=1 fase=shell
python3 - <<'PY'
p = "README.md"
t = open(p, encoding="utf-8").read()
viejo = ("idempotente (repo o prefijo inexistente = éxito) y deja `RESPALDO_PURGADO`. `sudo respaldos-purgar <id>\n"
         "--confirmar-borrado=<id>` sigue como la vía manual de root. Después de aprobar, sacar el tenant de\n")
nuevo = ("idempotente (repo o prefijo inexistente = éxito) y deja `RESPALDO_PURGADO`.\n"
         "`sudo respaldos-purgar <id> --confirmar-borrado=<id>` sigue como la vía manual de root. Después de aprobar, sacar el tenant de\n")
if t.count(viejo) == 1:
    t = t.replace(viejo, nuevo)
elif t.count(nuevo) != 1:
    raise SystemExit("README.md no tiene el texto esperado")
open(p, "w", encoding="utf-8").write(t)
PY
test "$(git diff --name-only)" = README.md
test "$(git diff --numstat -- README.md | cut -f1,2)" = "$(printf '2\t2')"
grep -qF -- 'respaldos-purgar <id> --confirmar-borrado=<id>' README.md
~/bin/carga-segura ic09-n8n-purga-humana-r2-espera -- true
bash $S/verificar.sh ic09-n8n-purga-humana-r2 1 '~/bin/carga-segura ic09-n8n-purga-humana-r2-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "README: runbook de respaldos" tests/respaldos-rol.bats'
~/bin/carga-segura ic09-n8n-purga-humana-r2-espera -- true
bash $S/verificar.sh ic09-n8n-purga-humana-r2 1 '~/bin/carga-segura ic09-n8n-purga-humana-r2-t1b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "^README: " tests/purga-humana.bats'
test -z "$(git status --short -- . ':!.superpowers' ':!README.md')"
git -c core.fsmonitor=false commit --only -m "docs(readme): la orden manual respaldos-purgar <id> --confirmar-borrado=<id> vuelve a una sola línea (el test del runbook la busca por línea)" -- README.md
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=final fase=shell
~/bin/carga-segura ic09-n8n-purga-humana-r2-espera -- true
bash $S/verificar.sh ic09-n8n-purga-humana-r2 final '~/bin/carga-segura ic09-n8n-purga-humana-r2-final -- red-team-fuzzer .'
~/bin/carga-segura ic09-n8n-purga-humana-r2-espera -- true
bash $S/verificar.sh ic09-n8n-purga-humana-r2 final '~/bin/carga-segura ic09-n8n-purga-humana-r2-final -- universal-pattern-detector --with-semgrep .'
```

```guion tarea=final fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
test "$(git rev-list --count b5bec62..HEAD)" = 1
```

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Codex en solo lectura en `minimax/ic09-n8n-purga-humana-r2/critica-codex-1.md`; sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain. Veredicto literal:

> # Crítica Codex 1 de ic09-n8n-purga-humana-r2 (2026-12-04 02:11, codex exec read-only; excepción Brain 4-dic: agy sin sesión)
>
> Revisé el plan completo, `construir-b.py`, `verificar.sh` y los archivos citados. No encontré defectos reales dentro del alcance indicado.
>
> VEREDICTO: APROBADO

Respuesta del arquitecto: Aprobado sin objeciones.

## Fuera de alcance

- `tests/hefesto-desplegar.bats:387` («proyecto: la isla generada pasa la validación del rol islas junto a portal,
  control y calify»): falla en la base `feature/hefesto-desplegar`; lo arregla el PR #76.
- Reescribir o reflujar otros párrafos del README; cualquier cambio de código del carril IC-09.
- Rebase sobre la punta de `feature/hefesto-desplegar` o de `feature/respaldos-encender`.
- Push, PR y merge.

## Datos de cliente: no

Plan de infraestructura (Ansible, bats, CI): no contiene ni maneja datos de clientes; secretos solo por nombre de variable.

PLAN_LISTO
