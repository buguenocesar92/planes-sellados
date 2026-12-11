# registro-tls-r6: solo evidencia de los merges de la base y del arreglo r5, para que la revisión los vea

Base: `6e8e840` (la cabeza que revisó y aprobó r4). HEAD: `debdf70` (sin commits nuevos en r6). PR #80 contra
`feature/hefesto-desplegar`. Zona sensible (infra-contabo).

## Diagnóstico

- r5 tuvo base `e43779e`, así que su revisión vio solo `debdf70` (el relleno del test). Los dos merges de la base
  (`cddb36a` y `e43779e`) quedaron fuera de toda revisión, y sus conflictos se resolvieron a mano. r6 no cambia nada:
  rehace la evidencia sobre `debdf70` con base `6e8e840`, para que la revisión vea las resoluciones y el test juntos.
- El diff `6e8e840..debdf70` trae además todo lo que la base fusionó de otros PR (#74, #75, #79, #81, ya revisados y
  fusionados allí). **Lo que esta revisión tiene que juzgar** son las resoluciones de conflicto y `debdf70`:
  `git show --cc cddb36a`, `git show --cc e43779e` y `git show debdf70`.
- Resoluciones (en todas, ambos lados solo agregaban en el mismo punto; se conservó todo, sin quitar nada):
  - `Makefile` `.PHONY` (en los dos merges): los objetivos de ambos lados: `purgas-pendientes purga-aprobar` (#79),
    `isla-operar` (#75) y `registro-tls-ca registro-tls-emitir registro-tls-revisar` (este carril).
  - `islas/portal.yml` (`cddb36a`): en `env`, primero `REGISTRY_PANEL_USERNAME` (#81) y después `REGISTRY_SSLMODE` y
    `REGISTRY_SSLROOTCERT` (este carril), y al final el `secretos_archivos:` de nivel superior. Se ordenó así para que
    la clave de #81 quede dentro de `env` y no debajo de `secretos_archivos`.
  - `docs/islas-portal-corte-ejemplo.yml` y `docs/islas-portal-preparacion-ejemplo.yml` (`cddb36a`): en el `env` de la
    isla, las dos claves de TLS y luego la de #81.
  - `roles/islas/tasks/validar.yml` (`cddb36a`): al final del archivo, los bloques de TLS del registro (este carril) y
    luego los de #81 (login y clave del panel, aviso de compartidos opcionales). Son tareas independientes: las de TLS
    leen `REGISTRO_TLS_*`; las de #81, `REGISTRY_PANEL_USERNAME` y `pg_portal_panel_reader`.
- `debdf70` (r5): tras los merges, 3 tests de `tests/registro-tls-islas.bats` (131, 132, 137) fallaban porque la
  validación de #81 rechaza que `pg_portal_panel_reader` repita la clave de otro compartido, y el relleno del test
  daba a todos el mismo valor. El relleno ahora lleva el nombre del compartido.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**. r6 no cambia código: es evidencia sobre lo ya commiteado.

## Tarea 1: evidencia en verde sobre `debdf70`

Sin cambios ni commit. Verificación:
- Que los merges conservan ambos lados (los objetivos de los cuatro carriles existen y el YAML parsea):
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-tls-r6 1 'for t in purgas-pendientes purga-aprobar registro-tls-ca registro-tls-emitir registro-tls-revisar; do grep -qE "^$t:" Makefile || exit 1; done && grep -qE "^isla-operar:" Makefile && python3 -c "import sys,yaml; [yaml.safe_load(open(f)) for f in sys.argv[1:]]; e=yaml.safe_load(open(\"islas/portal.yml\"))[\"env\"]; assert {\"REGISTRY_PANEL_USERNAME\",\"REGISTRY_SSLMODE\",\"REGISTRY_SSLROOTCERT\"} <= set(e), e.keys()" islas/portal.yml roles/islas/tasks/validar.yml docs/islas-portal-corte-ejemplo.yml docs/islas-portal-preparacion-ejemplo.yml'` → 0.
- Suites del carril y de los carriles con los que chocó:
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-tls-r6 1 '~/bin/carga-segura registro-tls-r6-t1 -- env PATH=/usr/bin:$PATH bats tests/registro-tls-islas.bats tests/registro-tls-ca.bats tests/registro-tls-emitir.bats tests/registro-tls-revisar.bats tests/registro-panel-reader.bats tests/islas.bats tests/hefesto-islas.bats tests/islas-secretos-archivo.bats tests/isla-portal-tunel.bats tests/portal-tunel-compose.bats tests/isla-operar.bats tests/purga-humana.bats'` → 0.
- Lint de los YAML tocados por las resoluciones:
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-tls-r6 1 '~/bin/carga-segura registro-tls-r6-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s islas/portal.yml roles/islas/tasks/validar.yml docs/islas-portal-corte-ejemplo.yml docs/islas-portal-preparacion-ejemplo.yml'` → 0.

## Verificación final (local)

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-tls-r6 final 'test -z "$(git status --short -- . ":!.superpowers")" && test "$(git rev-parse HEAD)" = "$(git rev-parse debdf70)"'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-tls-r6 final 'red-team-fuzzer .'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-tls-r6 final 'universal-pattern-detector --with-semgrep .'`

### Final remoto (solo el arquitecto)

Sin bloque guion, sobre `debdf70` ya empujado:
`bash $S/verificar.sh registro-tls-r6 final 'P=80 && gh pr checks "$P" -R Hefesto-spa/infra-contabo --watch --interval 300 && test "$(gh pr view "$P" -R Hefesto-spa/infra-contabo --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'`

## Guion del ejecutor (opción B)

Lo ejecuta `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-registro-tls registro-tls-r6`.
Cada bloque shell corre con `bash -euo pipefail`; un fallo escribe `bloqueo.md` y PARA. Sin bloques `codigo`.

```guion tarea=0 fase=shell
/home/cesar/Dev/scripts/sesion estado .
git log --oneline -1
make hooks && test "$(git config --get core.hooksPath)" = .githooks || exit 1
test "$(git rev-parse HEAD)" = "$(git rev-parse debdf70)"
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=1 fase=shell
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-tls-r6 1 'for t in purgas-pendientes purga-aprobar registro-tls-ca registro-tls-emitir registro-tls-revisar; do grep -qE "^$t:" Makefile || exit 1; done && grep -qE "^isla-operar:" Makefile && python3 -c "import sys,yaml; [yaml.safe_load(open(f)) for f in sys.argv[1:]]; e=yaml.safe_load(open(\"islas/portal.yml\"))[\"env\"]; assert {\"REGISTRY_PANEL_USERNAME\",\"REGISTRY_SSLMODE\",\"REGISTRY_SSLROOTCERT\"} <= set(e), e.keys()" islas/portal.yml roles/islas/tasks/validar.yml docs/islas-portal-corte-ejemplo.yml docs/islas-portal-preparacion-ejemplo.yml'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
~/bin/carga-segura registro-tls-r6-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-tls-r6 1 '~/bin/carga-segura registro-tls-r6-t1 -- env PATH=/usr/bin:$PATH bats tests/registro-tls-islas.bats tests/registro-tls-ca.bats tests/registro-tls-emitir.bats tests/registro-tls-revisar.bats tests/registro-panel-reader.bats tests/islas.bats tests/hefesto-islas.bats tests/islas-secretos-archivo.bats tests/isla-portal-tunel.bats tests/portal-tunel-compose.bats tests/isla-operar.bats tests/purga-humana.bats'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-tls-r6 1 '~/bin/carga-segura registro-tls-r6-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s islas/portal.yml roles/islas/tasks/validar.yml docs/islas-portal-corte-ejemplo.yml docs/islas-portal-preparacion-ejemplo.yml'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
```

```guion tarea=final fase=shell
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-tls-r6 final 'test -z "$(git status --short -- . ":!.superpowers")" && test "$(git rev-parse HEAD)" = "$(git rev-parse debdf70)"'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
~/bin/carga-segura registro-tls-r6-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-tls-r6 final 'red-team-fuzzer .'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
~/bin/carga-segura registro-tls-r6-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh registro-tls-r6 final 'universal-pattern-detector --with-semgrep .'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
```

## Docker permitido

Solo lectura y ejecución local, y solo dentro de la suite de la Tarea 1 (`tests/islas.bats` y
`tests/portal-tunel-compose.bats`): `docker compose config`, `docker image inspect` y `docker run --rm --network none`
sobre imágenes ya presentes en el equipo. Sin `pull`, `build`, `push` ni contenedores persistentes; nada fuera de lo
que hacen esos tests (crítica Claude 1).

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Claude (opus, solo lectura; Codex sin cuota hasta 05:48) en `minimax/registro-tls-r6/critica-claude-2.md`; sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain. Veredicto literal:

> # Crítica Codex 2 de registro-tls-r6 (2026-12-04 06:30, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)
>
> El plan no tiene defectos reales. Revisé el plan, `construir-b.py` y el código que el plan cita.
>
> - **HEAD:** la rama `feature/registro-tls` del worktree apunta a `debdf7091cb5…`. La comprobación del bloque 0 (`HEAD = debdf70`) y la del final se cumplen.
> - **Comandos del guion y del cuerpo:** los seis comandos de `verificar.sh` del guion (líneas 68, 71, 73, 78, 81 y 84) son idénticos carácter por carácter a los del cuerpo (líneas 37, 39, 41, 45, 46 y 47).
> - **Corte ante un fallo:** `verificar.sh` sale con el código real del comando y su última línea es `### VERIFICAR fin … exit=N`. Por eso, con `bash -e`, el bloque se corta igual al fallar, y la comprobación `tail -n 1 | grep exit=0` coincide con esa línea. El ejecutor exporta `$SLUG`.
> - **Archivos y objetivos de Makefile:** los 12 `.bats`, los 4 YAML y los objetivos `hooks`, `purgas-pendientes`, `purga-aprobar`, `isla-operar` y los tres `registro-tls-*` existen. `islas/portal.yml` tiene `REGISTRY_PANEL_USERNAME`, `REGISTRY_SSLMODE` y `REGISTRY_SSLROOTCERT` dentro de `env`, y `secretos_archivos:` aparte, en el nivel superior.
> - **`carga-segura`:** acepta `<nombre> -- env PATH=… cmd` porque consume el `--` y el primer argumento es `env`, no una asignación.
> - **`sesion estado`:** sale con 0.
> - **Docker:** solo lo usan `tests/islas.bats` y `tests/portal-tunel-compose.bats`, con `docker image inspect`, `docker run --rm --network none` y `docker compose config`. Saltan el test si falta la imagen y no la descargan, así que cumplen `## Docker permitido`.
> - **Árbol limpio:** no hay bloques de código ni commits. El final comprueba el árbol limpio fuera de `.superpowers`, que es donde escriben el log y `verificacion.txt`.
> - **Contacto remoto:** ningún bloque toca servidores reales. El final remoto queda fuera del guion.
> - **Rojos:** no hay, y es correcto porque r6 no cambia código, solo rehace la evidencia.
>
> VEREDICTO: APROBADO

Respuesta del arquitecto: Crítica 1 aceptada: sección «## Docker permitido» acotada a lo que ya hacen tests/islas.bats y tests/portal-tunel-compose.bats (compose config, image inspect, run --rm --network none sobre imágenes presentes). Crítica 2: APROBADO.

## Fuera de alcance

- Cualquier cambio de código, tests o docs: r6 no commitea. HEAD debe seguir en `debdf70`.
- Lo que la base fusionó de otros PR (#74, #75, #79, #81): ya revisado y fusionado allí; solo sus resoluciones de
  conflicto con este carril son materia de esta revisión.
- Push, PR y final remoto (los hace el arquitecto). Docker solo lo de `## Docker permitido`. `CARGA_MAX` no se toca.

## Datos de cliente: no

PLAN_LISTO
