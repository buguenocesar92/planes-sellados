# Plan apex-pages-guarda-r3: el CI del PR #77 en verde (planes rastreados bajo `.superpowers/` y foto de variables de Contabo en `multi-servidor.bats`)

> **r3 (4-dic):** el PR #77 (`bugfix/apex-pages-guarda` → `main`, HEAD `467a12c`) tiene el job «Tests (bats)» en
> `fail` (run 47260580848, paso `make test`) por dos pruebas:
> - `not ok 581 ningún archivo rastreado calza con los patrones ignorados` (`tests/gitignore.bats:32`): el carril
>   commiteó `.superpowers/minimax/apex-pages-guarda/plan.md` y `critica-copilot.md`. **Tarea 1.**
> - `not ok 1055 sin SERVIDOR, vmi3479100 resuelve las mismas variables no secretas que antes del multi-servidor`
>   (`tests/multi-servidor.bats:148`, `[ "$status" -eq 0 ]`): el carril cambió `group_vars/contabo/vars.yml` y la foto
>   de variables fijada en el test ya no coincide. **Tarea 2.**
> «Lint (yamllint, ansible-lint, shellcheck)» y «Secretos (gitleaks)» están en `pass`.
> - **Decisión de producto (ya tomada, se cita):** el cambio de `vars.yml` que la Tarea 2 registra en el test es la
>   decisión de César del 1-dic documentada en el plan del carril: `.superpowers/minimax/apex-pages-guarda/plan.md:20-22`
>   («Decisión de César (1-dic): el portal sale primero en SUBDOMINIO (`portal.hefesto-studio.cl`), solo por VPN en su
>   alta; el alta no toca el DNS del apex ni de www; el corte del apex es un paso aparte que decide César…»), repetida en
>   `apex-pages-guarda-r2/plan.md:36`. Su Tarea 2 (`apex-pages-guarda/plan.md:60-64`) manda quitar
>   `portal.hefesto-studio.cl` de `islas_sitios_reservados` y la entrada `www → apex` de `islas_sitios_redirecciones`
>   (lista vacía), y la corrección 1 de la crítica (`:108-110`) manda reservar el apex y `www`. Este plan no decide nada
>   nuevo: solo pone en el test los valores que ese plan aprobado ya fijó.
> - **Base de revisión:** `362eea569f99bc3a5c0dac0bd299658ad8450a6e` (la del `base.txt` de `apex-pages-guarda-r2`,
>   anterior al trabajo del carril), para que `revisar` vea el carril entero. El arquitecto sella y deja esa base en el
>   `base.txt` del estado de `apex-pages-guarda-r3`.
> - **HEAD esperado al empezar:** `467a12c`. Al cerrar: `467a12c` + 2 commits (Tareas 1 y 2).
> - **Constructor (opción B, 4-dic):** `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-apex-guarda apex-pages-guarda-r3`
>   (Codex en sandbox escribe, el script verifica y commitea; nunca MiniMax). Sin bloques `codigo`.
> - **Con la opción B** las reglas para el «constructor» (espera de carga-segura, timeouts, bloqueo.md y PARAR, HEAD y
>   bloque VERIFICAR abierto) las cumple el guion y `construir-b.py`. Las reglas siguen vigentes.

Repo `infra-contabo` (Hefesto, org `Hefesto-spa`). Worktree `/home/cesar/ai-worktrees/infra-contabo-apex-guarda`,
rama `bugfix/apex-pages-guarda`, PR #77 con base `main`.

## Trabajo ya implementado (no se reescribe)

Tareas 1–3 y correcciones de la crítica de `apex-pages-guarda-r2` (plan en `.superpowers/minimax/apex-pages-guarda-r2/plan.md`
y en el estado del arquitecto): `c1796ef`, `aee7e76`, `1995f41`, `467a12c`. Este plan no toca nada de eso.

## Diagnóstico

### Tarea 1 (gitignore)
- `git -C /home/cesar/ai-worktrees/infra-contabo-apex-guarda ls-files .superpowers` lista exactamente:
  `.superpowers/minimax/apex-pages-guarda/critica-copilot.md` y `.superpowers/minimax/apex-pages-guarda/plan.md`
  (entraron con los commits de plan `9cd5b14`, `2cf6cdc`, `362eea5`).
- `.gitignore:12` ignora `.superpowers/`; `tests/gitignore.bats:30-32` exige que `git ls-files -ci --exclude-standard`
  salga vacío (lee el índice). Precedente: `54adf8c` (ic02) y `b5bec62` (ic09).
- **Commit sin `--only` (excepción explicada):** `git commit --only -- <rutas>` vuelve a tomar del árbol de trabajo
  cada ruta del pathspec que existe en disco, así que desharía el `git rm --cached`. El commit va sin rutas y justo
  antes el guion exige que lo staged sea **exactamente** las dos bajas `D` (índice compartido: si otra sesión dejó algo
  staged, para en vez de commitearlo).

### Tarea 2 (multi-servidor)
- `tests/multi-servidor.bats:56-148`: compara las variables no secretas de `vmi3479100` en `BASE_CONTABO=63c4d15`
  (`:6`) con las de ahora. Las variables que no existían en la base van en el diccionario `nuevas` (`:74-112`) con su
  valor fijado tal cual (`:139-140`, `assert ahora.pop(k) == v, k`); `cambios_admitidos` (`:133-138`) es solo para
  variables que **ya existían** en `BASE_CONTABO` (se aplica con `if k in antes and k in ahora`).
- `islas_sitios_redirecciones` e `islas_sitios_reservados` **no existen** en `63c4d15` (`git grep islas_sitios 63c4d15 --
  group_vars` sin resultados): están en `nuevas` (`:90-94`). Ponerlas en `cambios_admitidos` no tendría efecto (no están
  en `antes`) y el `assert` de `nuevas` seguiría fallando. Por eso el arreglo va en `nuevas`, no en `cambios_admitidos`
  como decía el brief.
- Diferencias del carril (`git diff 362eea5 HEAD -- group_vars/contabo/vars.yml`):
  - `islas_sitios_redirecciones`: de `[{desde: www.hefesto-studio.cl, hacia: hefesto-studio.cl}]` a `[]`.
  - `islas_sitios_reservados`: sale `portal.hefesto-studio.cl`; entran `hefesto-studio.cl` y `www.hefesto-studio.cl`
    (al final, en ese orden: `vars.yml:296-302`).
  - `islas_lista` (portal: `dominio: portal.hefesto-studio.cl`, `solo_vpn: true`): el test solo fija su forma y los
    slugs (`:118-123`), que no cambian. No hay que tocar nada por eso.

## Patrones de diseño (Refactoring Guru)

No amerita patrón: es un cambio del índice de git y de dos valores fijados en un test.

## Tarea 1: sacar los planes del índice (quedan en disco)

1. Rojo:
   `bash $S/verificar.sh apex-pages-guarda-r3 1 --rojo '~/bin/carga-segura apex-pages-guarda-r3-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/gitignore.bats'`
   Debe fallar solo la prueba 3.
2. `git rm --cached -q -- .superpowers/minimax/apex-pages-guarda/critica-copilot.md .superpowers/minimax/apex-pages-guarda/plan.md`
3. Verde:
   `bash $S/verificar.sh apex-pages-guarda-r3 1 '~/bin/carga-segura apex-pages-guarda-r3-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/gitignore.bats'`
4. Commit (sin rutas; ver Diagnóstico), con lo staged comprobado justo antes:
   `git -c core.fsmonitor=false commit -m "chore: retira los planes de .superpowers del índice (está ignorado; lo exige tests/gitignore.bats)"`

## Tarea 2: la foto de variables de Contabo registra el apex en Pages y el portal en subdominio

Archivo: `tests/multi-servidor.bats` (único).

1. Rojo:
   `bash $S/verificar.sh apex-pages-guarda-r3 2 --rojo '~/bin/carga-segura apex-pages-guarda-r3-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "sin SERVIDOR, vmi3479100" tests/multi-servidor.bats'`
2. Cambio (texto exacto). Reemplazar:

```python
          "islas_sitios_redirecciones": [{"desde": "www.hefesto-studio.cl",
                                          "hacia": "hefesto-studio.cl"}],
          "islas_sitios_reservados": ["coolify.hefesto-studio.cl", "portal.hefesto-studio.cl",
                                      "mail.hefesto-studio.cl", "alertas.hefesto-studio.cl",
                                      "envios.hefesto-studio.cl"],
```

   por:

```python
          # apex-pages-guarda (decisión de César, 1-dic): el apex y www los publica Cloudflare Pages y el portal nace
          # en portal.hefesto-studio.cl solo por la VPN. Sin redirección www → apex en este borde; el apex y www
          # quedan reservados (404) y portal.hefesto-studio.cl ya no (es el dominio de la isla portal).
          "islas_sitios_redirecciones": [],
          "islas_sitios_reservados": ["coolify.hefesto-studio.cl", "mail.hefesto-studio.cl",
                                      "alertas.hefesto-studio.cl", "envios.hefesto-studio.cl",
                                      "hefesto-studio.cl", "www.hefesto-studio.cl"],
```

   `git diff --numstat -- tests/multi-servidor.bats`: `7	5`. Nada más del test cambia (ni `BASE_CONTABO`, ni
   `cambios_admitidos`, ni las demás entradas de `nuevas`).
3. Verde:
   `bash $S/verificar.sh apex-pages-guarda-r3 2 '~/bin/carga-segura apex-pages-guarda-r3-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "sin SERVIDOR, vmi3479100" tests/multi-servidor.bats'`
   `bash $S/verificar.sh apex-pages-guarda-r3 2 '~/bin/carga-segura apex-pages-guarda-r3-t2b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/apex-pages-guarda.bats'`
4. Commit:
   `git -c core.fsmonitor=false commit --only -m "tests(multi-servidor): la foto de Contabo registra el apex y www en Cloudflare Pages (reservados, sin redirección en el borde) y el portal en su subdominio, decisión de César del 1-dic" -- tests/multi-servidor.bats`

## Final

```
bash $S/verificar.sh apex-pages-guarda-r3 final '~/bin/carga-segura apex-pages-guarda-r3-final -- red-team-fuzzer .'
bash $S/verificar.sh apex-pages-guarda-r3 final '~/bin/carga-segura apex-pages-guarda-r3-final -- universal-pattern-detector --with-semgrep .'
```

La suite bats completa, los linters y gitleaks los corre el CI del PR.

### Final remoto (solo el arquitecto)

Lo corre el arquitecto después de empujar la rama. **El guion del ejecutor no lo corre**:

```
bash $S/verificar.sh apex-pages-guarda-r3 final 'P=77 && gh pr checks "$P" -R Hefesto-spa/infra-contabo --watch --interval 300 && test "$(gh pr view "$P" -R Hefesto-spa/infra-contabo --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'
```

Los tres jobs de `ci.yml` son obligatorios y deben quedar en `pass` por nombre exacto: «skipping» no vale.

## Límites del constructor

- Motor: bats (con `ansible-inventory` local, sin descifrar nada: `ANSIBLE_VARS_ENABLED=host_group_vars`), envuelto en
  `~/bin/carga-segura`. Nunca `CARGA_MAX_TRABAJOS` ni `CARGA_MAX`.
- (a) Prohibido docker y toda inspección de contenedores o procesos ajenos. No hay `## Docker permitido`.
- (b) Prohibido leer `.env`, sops descifrado, tokens o llaves; nada contra servidores ni Cloudflare.
- (c) Prohibido editar `verificacion.txt` a mano. (d) Bloque VERIFICAR abierto: bloqueo.md y parar.
- (e) Prohibido `gh`, push y el final remoto.
- Nunca `git add -f` bajo `.superpowers/` ni borrar del disco los planes que se sacan del índice.

## Guion del ejecutor (opción B)

Lo corre `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-apex-guarda apex-pages-guarda-r3`.
Sin bloques `codigo`.

```guion tarea=0 fase=shell
make hooks && test "$(git config --get core.hooksPath)" = .githooks || exit 1
if [ "$(git rev-parse HEAD)" != "$(git rev-parse 467a12c)" ]; then
  echo "HEAD no es 467a12c (otra sesión lo movió):"
  git log --oneline -5
  exit 1
fi
test -z "$(git status --short -- . ':!.superpowers')"
test "$(git ls-files .superpowers | LC_ALL=C sort | tr '\n' ' ')" = ".superpowers/minimax/apex-pages-guarda/critica-copilot.md .superpowers/minimax/apex-pages-guarda/plan.md "
test -z "$(git diff --cached --name-only)"
```

```guion tarea=1 fase=shell
~/bin/carga-segura apex-pages-guarda-r3-espera -- true
bash $S/verificar.sh apex-pages-guarda-r3 1 --rojo '~/bin/carga-segura apex-pages-guarda-r3-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/gitignore.bats'
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
otras=$(printf '%s\n' "$b" | awk '/^not ok [12] /{c++} END{print c+0}')
if [[ $b != *"not ok 3 "* || $otras != 0 ]]; then
  printf '%s\n' "- Tarea 1, rojo t1: no falló solo la prueba 3 de gitignore.bats (ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
  exit 1
fi
```

```guion tarea=1 fase=shell
# no reanudable: si para después del git rm --cached, comprobar a mano `git diff --cached --name-status` y reanudar con --desde en el bloque siguiente.
git rm --cached -q -- .superpowers/minimax/apex-pages-guarda/critica-copilot.md .superpowers/minimax/apex-pages-guarda/plan.md
test -f .superpowers/minimax/apex-pages-guarda/critica-copilot.md
test -f .superpowers/minimax/apex-pages-guarda/plan.md
test "$(git diff --cached --name-status | LC_ALL=C sort)" = "$(printf 'D\t.superpowers/minimax/apex-pages-guarda/critica-copilot.md\nD\t.superpowers/minimax/apex-pages-guarda/plan.md')"
~/bin/carga-segura apex-pages-guarda-r3-espera -- true
bash $S/verificar.sh apex-pages-guarda-r3 1 '~/bin/carga-segura apex-pages-guarda-r3-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/gitignore.bats'
```

```guion tarea=1 fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
test "$(git diff --cached --name-status | LC_ALL=C sort)" = "$(printf 'D\t.superpowers/minimax/apex-pages-guarda/critica-copilot.md\nD\t.superpowers/minimax/apex-pages-guarda/plan.md')"
git -c core.fsmonitor=false commit -m "chore: retira los planes de .superpowers del índice (está ignorado; lo exige tests/gitignore.bats)"
test -z "$(git ls-files .superpowers)"
test -f .superpowers/minimax/apex-pages-guarda/plan.md
test -z "$(git diff --cached --name-only)"
```

```guion tarea=2 fase=shell
~/bin/carga-segura apex-pages-guarda-r3-espera -- true
bash $S/verificar.sh apex-pages-guarda-r3 2 --rojo '~/bin/carga-segura apex-pages-guarda-r3-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "sin SERVIDOR, vmi3479100" tests/multi-servidor.bats'
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
if [[ $b != *"not ok 1 "* ]]; then
  printf '%s\n' "- Tarea 2, rojo t2: la prueba de variables de vmi3479100 no falló (ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
  exit 1
fi
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=2 fase=shell
python3 - <<'PY'
p = "tests/multi-servidor.bats"
t = open(p, encoding="utf-8").read()
viejo = '''          "islas_sitios_redirecciones": [{"desde": "www.hefesto-studio.cl",
                                          "hacia": "hefesto-studio.cl"}],
          "islas_sitios_reservados": ["coolify.hefesto-studio.cl", "portal.hefesto-studio.cl",
                                      "mail.hefesto-studio.cl", "alertas.hefesto-studio.cl",
                                      "envios.hefesto-studio.cl"],
'''
nuevo = '''          # apex-pages-guarda (decisión de César, 1-dic): el apex y www los publica Cloudflare Pages y el portal nace
          # en portal.hefesto-studio.cl solo por la VPN. Sin redirección www → apex en este borde; el apex y www
          # quedan reservados (404) y portal.hefesto-studio.cl ya no (es el dominio de la isla portal).
          "islas_sitios_redirecciones": [],
          "islas_sitios_reservados": ["coolify.hefesto-studio.cl", "mail.hefesto-studio.cl",
                                      "alertas.hefesto-studio.cl", "envios.hefesto-studio.cl",
                                      "hefesto-studio.cl", "www.hefesto-studio.cl"],
'''
if t.count(viejo) == 1:
    t = t.replace(viejo, nuevo)
elif t.count(nuevo) != 1:
    raise SystemExit("tests/multi-servidor.bats no tiene el texto esperado")
open(p, "w", encoding="utf-8").write(t)
PY
test "$(git diff --name-only)" = tests/multi-servidor.bats
test "$(git diff --numstat -- tests/multi-servidor.bats | cut -f1,2)" = "$(printf '7\t5')"
~/bin/carga-segura apex-pages-guarda-r3-espera -- true
bash $S/verificar.sh apex-pages-guarda-r3 2 '~/bin/carga-segura apex-pages-guarda-r3-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "sin SERVIDOR, vmi3479100" tests/multi-servidor.bats'
~/bin/carga-segura apex-pages-guarda-r3-espera -- true
bash $S/verificar.sh apex-pages-guarda-r3 2 '~/bin/carga-segura apex-pages-guarda-r3-t2b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/apex-pages-guarda.bats'
test -z "$(git status --short -- . ':!.superpowers' ':!tests/multi-servidor.bats')"
git -c core.fsmonitor=false commit --only -m "tests(multi-servidor): la foto de Contabo registra el apex y www en Cloudflare Pages (reservados, sin redirección en el borde) y el portal en su subdominio, decisión de César del 1-dic" -- tests/multi-servidor.bats
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=final fase=shell
~/bin/carga-segura apex-pages-guarda-r3-espera -- true
bash $S/verificar.sh apex-pages-guarda-r3 final '~/bin/carga-segura apex-pages-guarda-r3-final -- red-team-fuzzer .'
~/bin/carga-segura apex-pages-guarda-r3-espera -- true
bash $S/verificar.sh apex-pages-guarda-r3 final '~/bin/carga-segura apex-pages-guarda-r3-final -- universal-pattern-detector --with-semgrep .'
```

```guion tarea=final fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
test "$(git rev-list --count 467a12c..HEAD)" = 2
test -z "$(git ls-files .superpowers)"
```

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Codex en solo lectura en `minimax/apex-pages-guarda-r3/critica-codex-1.md`; sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain. Veredicto literal:

> # Crítica Codex 1 de apex-pages-guarda-r3 (2026-12-04 02:11, codex exec read-only; excepción Brain 4-dic: agy sin sesión)
>
> 1. `.superpowers/minimax/apex-pages-guarda-r3/plan.md:167` — El rojo de Tarea 1 solo registra el fallo incorrecto y continúa; `verificar.sh --rojo` devuelve éxito ante cualquier fallo.  
>    Corrección exacta: contar las líneas `not ok` y, si no son exactamente `3`, escribir el reporte y ejecutar `exit 1`.
>
> 2. `.superpowers/minimax/apex-pages-guarda-r3/plan.md:195` — El rojo de Tarea 2 también continúa si falla por dependencia, sintaxis u otra causa distinta del test 1.  
>    Corrección exacta: exigir que `awk '/^not ok /{print $2}'` produzca exactamente `1`; si no, escribir el reporte y ejecutar `exit 1`.
>
> VEREDICTO: OBJECIONES

Respuesta del arquitecto: 1 y 2 incorporadas: los rojos con otra causa hacen exit 1 tras anotarlo.

## Fuera de alcance

- Mover `BASE_CONTABO`, tocar `cambios_admitidos` o cualquier otra entrada de `nuevas` en `tests/multi-servidor.bats`.
- El corte del apex a la isla portal, abrir el portal al público y todo cambio en Cloudflare (DNS, Pages, túnel):
  decisiones de César, pendientes.
- Borrar del disco los planes que se sacan del índice; cualquier cambio de código del carril apex.
- Push, PR y merge.

## Datos de cliente: no

Plan de infraestructura (Ansible, bats, CI): no contiene ni maneja datos de clientes; secretos solo por nombre de variable.

PLAN_LISTO
