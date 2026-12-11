# registro-tls-r5: el relleno de los secretos compartidos del test de TLS respeta la validación del panel (#81)

Base: `e43779e` (feature/registro-tls tras traer feature/hefesto-desplegar con #74, #75, #79 y #81). PR #80.
Zona sensible (infra-contabo). r5 = solo esta corrección; r4 quedó aprobado (Gemini + Claude) antes de los merges.

## Diagnóstico

- Merges de la base en la rama (sin rebase): `cddb36a` y `e43779e`. Conflictos resueltos por unión, porque ambos lados
  solo agregaban en el mismo punto:
  - `Makefile` `.PHONY`: objetivos de ambos lados (`purgas-pendientes purga-aprobar`, `isla-operar`,
    `registro-tls-ca registro-tls-emitir registro-tls-revisar`).
  - `islas/portal.yml` `env`: `REGISTRY_PANEL_USERNAME` (#81) antes de `REGISTRY_SSLMODE`/`REGISTRY_SSLROOTCERT` y del
    `secretos_archivos:` de nivel superior (registro-tls), para que la clave de #81 quede dentro de `env`.
  - `docs/islas-portal-{corte,preparacion}-ejemplo.yml`: las dos claves de TLS y la de #81, ambas en `env`.
  - `roles/islas/tasks/validar.yml`: los bloques de TLS del registro y luego los de #81 (login del panel y aviso de
    opcionales), al final del archivo.
- Tras el merge, 3 de 203 tests locales fallan, todos en `tests/registro-tls-islas.bats` (131 `:99`, 132 `:107`,
  137 `:156`). La tarea nueva de #81 «Validar el login y la clave del panel del portal sobre el registro»
  (`roles/islas/tasks/validar.yml`) rechaza que `pg_portal_panel_reader` repita la clave de otro compartido, y el
  helper `secretos()` del test (`tests/registro-tls-islas.bats:56-57`) da a TODOS los compartidos el mismo valor
  (`'relleno' + 'y' * 24`). Es un defecto del relleno del test, no del rol: en producción cada compartido sale de
  `make isla-secretos` con su propio valor.
- Corrección: el relleno de cada compartido lleva su nombre (`'relleno-' + n + 'y' * 24`): distinto por nombre, más de
  24 caracteres, y nunca `portal_panel_reader_dev`.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**. Es cambiar un literal del relleno de un test.

## Tarea 1: relleno distinto por compartido en `secretos()` de `tests/registro-tls-islas.bats`

- Cambio (`tests/registro-tls-islas.bats:56`): `comp = {n: 'relleno' + 'y' * 24 for i in` pasa a
  `comp = {n: 'relleno-' + n + 'y' * 24 for i in`.

Verificación:
- Rojo (antes del cambio): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-tls-r5 1 --rojo '~/bin/carga-segura registro-tls-r5-t1 -- env PATH=/usr/bin:$PATH bats tests/registro-tls-islas.bats'`
  → falla en 131, 132 y 137 con «pg_portal_panel_reader no puede repetir la clave de …».
- Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-tls-r5 1 '~/bin/carga-segura registro-tls-r5-t1 -- env PATH=/usr/bin:$PATH bats tests/registro-tls-islas.bats tests/registro-tls-ca.bats tests/registro-tls-emitir.bats tests/registro-tls-revisar.bats tests/registro-panel-reader.bats tests/islas.bats tests/hefesto-islas.bats tests/islas-secretos-archivo.bats tests/isla-portal-tunel.bats tests/portal-tunel-compose.bats tests/isla-operar.bats tests/purga-humana.bats'` → 0.

Commit: `git -c core.fsmonitor=false commit --only -m "tests: el relleno de cada compartido lleva su nombre, porque la validación del panel (#81) rechaza claves repetidas" -- tests/registro-tls-islas.bats`.

## Verificación final (local)

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-tls-r5 final 'test -z "$(git status --short -- . ":!.superpowers")" && test "$(git rev-list --count e43779e..HEAD)" = 1 && test "$(git diff --name-only e43779e..HEAD)" = tests/registro-tls-islas.bats'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-tls-r5 final 'red-team-fuzzer .'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-tls-r5 final 'universal-pattern-detector --with-semgrep .'`

### Final remoto (solo el arquitecto)

Tras empujar a `feature/registro-tls` (PR #80), sin bloque guion:
`bash $S/verificar.sh registro-tls-r5 final 'P=80 && gh pr checks "$P" -R Hefesto-spa/infra-contabo --watch --interval 300 && test "$(gh pr view "$P" -R Hefesto-spa/infra-contabo --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'`

## Guion del ejecutor (opción B)

Lo ejecuta `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-registro-tls registro-tls-r5`.
Cada bloque shell corre con `bash -euo pipefail`; un fallo escribe `bloqueo.md` y PARA. Sin bloques `codigo`.

```guion tarea=0 fase=shell
/home/cesar/Dev/scripts/sesion estado .
git log --oneline -1
make hooks && test "$(git config --get core.hooksPath)" = .githooks || exit 1
test "$(git rev-parse HEAD)" = "$(git rev-parse e43779e)"
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=1 fase=shell
# no reanudable: si cortó a medias, revisar git diff tests/registro-tls-islas.bats antes de --desde
~/bin/carga-segura registro-tls-r5-espera -- true
set +e
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-tls-r5 1 --rojo '~/bin/carga-segura registro-tls-r5-t1 -- env PATH=/usr/bin:$PATH bats tests/registro-tls-islas.bats'
rc=$?
set -e
test "$rc" -eq 0
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'rojo=1 exit=1'
python3 - tests/registro-tls-islas.bats <<'PY'
import sys
p = sys.argv[1]; s = open(p, encoding="utf-8").read()
viejo = "comp = {n: 'relleno' + 'y' * 24 for i in"
nuevo = "comp = {n: 'relleno-' + n + 'y' * 24 for i in"
assert s.count(viejo) == 1, s.count(viejo)
open(p, "w", encoding="utf-8").write(s.replace(viejo, nuevo))
PY
~/bin/carga-segura registro-tls-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-tls-r5 1 '~/bin/carga-segura registro-tls-r5-t1 -- env PATH=/usr/bin:$PATH bats tests/registro-tls-islas.bats tests/registro-tls-ca.bats tests/registro-tls-emitir.bats tests/registro-tls-revisar.bats tests/registro-panel-reader.bats tests/islas.bats tests/hefesto-islas.bats tests/islas-secretos-archivo.bats tests/isla-portal-tunel.bats tests/portal-tunel-compose.bats tests/isla-operar.bats tests/purga-humana.bats'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
git -c core.fsmonitor=false commit --only -m "tests: el relleno de cada compartido lleva su nombre, porque la validación del panel (#81) rechaza claves repetidas" -- tests/registro-tls-islas.bats
```

```guion tarea=final fase=shell
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-tls-r5 final 'test -z "$(git status --short -- . ":!.superpowers")" && test "$(git rev-list --count e43779e..HEAD)" = 1 && test "$(git diff --name-only e43779e..HEAD)" = tests/registro-tls-islas.bats'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
~/bin/carga-segura registro-tls-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-tls-r5 final 'red-team-fuzzer .'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
~/bin/carga-segura registro-tls-r5-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-tls-r5 final 'universal-pattern-detector --with-semgrep .'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
```

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Claude (opus, solo lectura; Codex sin cuota hasta 05:48) en `minimax/registro-tls-r5/critica-claude-1.md`; sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain. Veredicto literal:

> # Crítica Codex 1 de registro-tls-r5 (2026-12-04 05:37, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)
>
> El plan no tiene defectos.
>
> - **Cambio:** el texto viejo `comp = {n: 'relleno' + 'y' * 24 for i in` aparece una sola vez, en `tests/registro-tls-islas.bats:56`, así que el `assert count == 1` del guion se cumple. El valor nuevo tiene más de 24 caracteres, es distinto por cada compartido y no lleva comillas simples ni saltos de línea. Pasa el chequeo `islas_malos` de `validar.yml:697-703` y los cuatro problemas del panel en `validar.yml:858-867`.
> - **Rojo:** el helper actual da el mismo valor a `pg_portal_panel_reader`, `pg_portal_reader`, `hmac_portal_n8n` y los demás compartidos de `islas/control.yml:34-42` e `islas/portal.yml:47-52`. Por eso `validar.yml:862` falla en las pruebas que esperan `status 0` (líneas 99, 107 y 156). Con `--rojo`, `verificar.sh` sale 0 y escribe `rojo=1 exit=1` como última línea (`verificar.sh:179-184`), que es lo que el guion comprueba con `tail -n 1`.
> - **Verde:** las 11 suites adicionales existen. Sin el cambio, el verde falla por esas mismas 3 pruebas.
> - **Coherencia:** los comandos de `verificar.sh` del guion (líneas 70, 84, 90, 93 y 96) coinciden byte a byte con los del cuerpo (36, 38, 44, 45 y 46). El objetivo `make hooks` existe (`Makefile:61`). `$SLUG` lo exporta `construir-b.py:78`.
> - **Limpieza:** el cambio se hace en un archivo versionado y se commitea. El final exige el árbol limpio fuera de `.superpowers`, un solo commit sobre `e43779e` y ese único archivo cambiado.
> - **Riesgos:** no hay Docker ni contacto con servidores reales; el push y el final remoto quedan para el arquitecto. No hay secretos: los valores son relleno de test. No hay bloques `codigo`, que sería lo coherente con «Sin bloques `codigo`».
>
> No pude ejecutar nada (el hook bloqueó Bash), así que la revisión es solo por lectura.
>
> VEREDICTO: APROBADO

Respuesta del arquitecto: Sin objeciones. Corrida en seco sobre e43779e: registro-tls-islas.bats y registro-panel-reader.bats 36/36 ok; archivo restaurado.

## Fuera de alcance

- El rol `islas`, `validar.yml`, `islas/*.yml`, el Makefile y docs (los merges ya están commiteados).
- Otros tests. Push y final remoto (los hace el arquitecto). Docker no. `CARGA_MAX` no se toca.

## Datos de cliente: no

PLAN_LISTO
