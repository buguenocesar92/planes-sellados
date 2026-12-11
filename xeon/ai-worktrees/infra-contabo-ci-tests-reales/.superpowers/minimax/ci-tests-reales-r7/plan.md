# ci-tests-reales-r7: las 10 guardas de docker, dockerd y unshare que quedaban con skip directo pasan por saltar_o_fallar

Base de la revisión: `6227e672d902660ac966200a5f807badd6382c6f` (la punta de `main` que entró en el merge `c46d60b`).
HEAD esperado al empezar: `c46d60b`. PR Hefesto-spa/infra-contabo#82 contra `main`. Zona sensible (infra-contabo).
La revisión ve todo el carril (los cuatro commits de r3–r4 y el de r7).

## Diagnóstico

- La revisión independiente de Codex sobre r6 (`.superpowers/minimax/ci-tests-reales-r6/codex-independiente-1.md`)
  dio CAMBIOS: el test «guardas: ningún test salta por docker, compose, imagen o unshare sin pasar por saltar_o_fallar»
  (`tests/ci-tests-reales.bats:9-18`) solo busca `skip "sin …"`, y quedan 10 guardas con `skip` directo que con
  `TESTS_REALES=1` se saltarían en silencio:
  - `tests/docker.bats:46` (`dockerd no está instalado`), `:76` y `:90` (`docker no está instalado`);
  - `tests/coolify.bats:266`, `:273`, `:294`, `:305` y `:344` (`docker no está instalado`);
  - `tests/firewall.bats:26` y `tests/vpn-acceso-firewall.bats:146` (`unshare sin permisos`).
- Hoy en el CI ninguna se salta: el final remoto de r6 exige que el log de «Tests (bats)» no tenga
  `# skip (unshare sin permisos|docker no está instalado|dockerd no está instalado)` y pasó. El hueco es de regresión:
  si mañana el runner pierde docker o los user namespaces, esos tests pasarían como saltados.
- `saltar_o_fallar` está en `tests/ayudante.bash:119-125`, que los cuatro archivos ya cargan.
- Fuera de alcance quedan las otras guardas con `skip` directo (age, zstd, sops, gitleaks, mawk, visudo, sshd sin root,
  conntrack, IPv6/NAT dentro del contenedor, shellcheck, systemd-analyze, python3, iptables-restore, hefesto-bundle):
  no son de docker ni de unshare, que es el alcance de este carril desde r3.
- Prueba en seco (4-dic, worktree desechable `_prueba-ci-r7` desde `c46d60b`, ya borrado): con solo el test editado,
  `bats -f "^guardas: ningún"` falla y lista las 10 líneas; con las guardas convertidas pasan los 2 tests de guardas;
  `bats --count` de los 5 archivos da 12, 29, 36, 12 y 5; el diff son 5 archivos, 14+/14-.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**. Es reemplazar 10 llamadas por la función que ya existe y ampliar un patrón de grep.

## Tarea 1: el test detecta las guardas viejas (rojo) y las 10 guardas pasan por `saltar_o_fallar` (verde)

1. `tests/ci-tests-reales.bats`:
   - el `grep -rnE` de la línea 10 pasa a
     `'skip "(sin (docker|docker compose|la imagen|unshare)|(docker|dockerd) no está instalado|unshare sin permisos)'`;
   - los dos conteos de `saltar_o_fallar` (líneas 15 y 17) pasan de 25 a 35, y el comentario de la línea 16 dice 35.
2. Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r7 1 --rojo '~/bin/carga-segura ci-tests-reales-r7-t1 -- env PATH=/usr/bin:$PATH bats -f "^guardas: ningún" tests/ci-tests-reales.bats'` → el comando falla (`rojo=1 exit=1`) y el bloque lista exactamente las 10 guardas.
3. Las 10 guardas:
   - `skip "dockerd no está instalado en este equipo"` → `saltar_o_fallar "sin dockerd en este equipo"` (1);
   - `skip "docker no está instalado en este equipo"` → `saltar_o_fallar "sin docker en este equipo"` (2 en docker.bats, 5 en coolify.bats);
   - `skip "unshare sin permisos en este entorno"` → `saltar_o_fallar "sin unshare de usuario y red en este equipo"` (firewall.bats);
   - en `vpn-acceso-firewall.bats:146` igual, conservando `(lo cubre tests/vpn-acceso-kernel.bats)`.
4. Lo aplican los dos bloques python del guion (reemplazos exactos con `assert count`).

Verificación:
- Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r7 1 '~/bin/carga-segura ci-tests-reales-r7-t1 -- env PATH=/usr/bin:$PATH bats -f "^guardas" tests/ci-tests-reales.bats'` → 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r7 1 '~/bin/carga-segura ci-tests-reales-r7-t1 -- env PATH=/usr/bin:$PATH sh -c "bats --count tests/docker.bats && bats --count tests/coolify.bats && bats --count tests/firewall.bats && bats --count tests/vpn-acceso-firewall.bats && bats --count tests/ci-tests-reales.bats"'` → 0 (los 5 archivos se preprocesan; en local no se corren los tests de docker ni de unshare de esos archivos:
  los corre el CI con `TESTS_REALES=1`).
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r7 1 'test -z "$(grep -rnE "skip .(sin (docker|docker compose|la imagen|unshare)|(docker|dockerd) no está instalado|unshare sin permisos)" tests/*.bats | grep -v tests/ci-tests-reales.bats)" && test "$(git diff --name-only c46d60b -- tests | LC_ALL=C sort | tr "\n" " ")" = "tests/ci-tests-reales.bats tests/coolify.bats tests/docker.bats tests/firewall.bats tests/vpn-acceso-firewall.bats "'` → 0 (ninguna guarda vieja queda fuera del propio test; el diff en `tests/` son exactamente los 5 archivos).

Commit: `git -c core.fsmonitor=false commit --only -m "tests: las guardas de docker, dockerd y unshare de docker, coolify, firewall y vpn-acceso-firewall pasan por saltar_o_fallar, para que con TESTS_REALES=1 no se salten en silencio" -- tests/ci-tests-reales.bats tests/coolify.bats tests/docker.bats tests/firewall.bats tests/vpn-acceso-firewall.bats`.

## Verificación final (local)

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r7 final 'test -z "$(git status --short -- . ":!.superpowers")" && test "$(git rev-list --count c46d60b..HEAD)" = 1 && test "$(git rev-list --count --merges c46d60b..HEAD)" = 0'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r7 final 'red-team-fuzzer .'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r7 final 'universal-pattern-detector --with-semgrep .'`

`universal-pattern-detector` solo mira `.php`/`.ts`/`.py`: en este diff de tests bats analiza 0 archivos (limitación de
la herramienta, como en #80, #83 y #84). La evidencia sustituta es la suite bats completa del job «Tests (bats)» con
`TESTS_REALES=1` del final remoto.

### Final remoto (solo el arquitecto)

Tras empujar a `bugfix/ci-tests-reales` (PR #82), sin bloque guion. El tercero exige además que ningún test se salte por
docker, imagen o unshare y que los tests reales nombrados pasen:

- `bash $S/verificar.sh ci-tests-reales-r7 final 'P=82 && timeout 5400 gh pr checks "$P" -R Hefesto-spa/infra-contabo --watch --interval 300 && test "$(gh pr view "$P" -R Hefesto-spa/infra-contabo --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'`
- `bash $S/verificar.sh ci-tests-reales-r7 final 'R=$(gh run list -R Hefesto-spa/infra-contabo --branch bugfix/ci-tests-reales --workflow CI --json databaseId,headSha -q "map(select(.headSha==\"$(git rev-parse HEAD)\"))[0].databaseId") && test -n "$R" && test "$(gh run view "$R" -R Hefesto-spa/infra-contabo --json jobs -q '"'"'.jobs[]|select(.name=="Tests (bats)")|.steps[]|select(.name=="Preparar imágenes y user namespaces para los tests reales")|.conclusion'"'"')" = success'`
- `bash $S/verificar.sh ci-tests-reales-r7 final 'R=$(gh run list -R Hefesto-spa/infra-contabo --branch bugfix/ci-tests-reales --workflow CI --json databaseId,headSha -q "map(select(.headSha==\"$(git rev-parse HEAD)\"))[0].databaseId") && test -n "$R" && J=$(gh run view "$R" -R Hefesto-spa/infra-contabo --json jobs -q '"'"'.jobs[]|select(.name=="Tests (bats)")|.databaseId'"'"') && L=$(gh run view "$R" -R Hefesto-spa/infra-contabo --job "$J" --log) && grep -qE "TESTS_REALES: 1$" <<<"$L" && ! grep -qE "# skip sin (docker|docker compose|la imagen|unshare)" <<<"$L" && grep -qE "(^|[[:space:]])ok [0-9]+ firewall isla→isla: iptables-restore acepta el bloque" <<<"$L" && ! grep -qE "not ok [0-9]+ firewall isla→isla: iptables-restore acepta el bloque" <<<"$L" && grep -qE "(^|[[:space:]])ok [0-9]+ firewall islas: en un netns, el uid de isla no abre un puerto local" <<<"$L" && ! grep -qE "not ok [0-9]+ firewall islas: en un netns, el uid de isla no abre un puerto local" <<<"$L" && grep -qE "(^|[[:space:]])ok [0-9]+ imagen real: lee el token del archivo" <<<"$L" && ! grep -qE "not ok [0-9]+ imagen real: lee el token del archivo" <<<"$L" && grep -qE "(^|[[:space:]])ok [0-9]+ plantilla sitios: Caddy real valida" <<<"$L" && ! grep -qE "not ok [0-9]+ plantilla sitios: Caddy real valida" <<<"$L" && grep -qE "(^|[[:space:]])ok [0-9]+ Caddy real: el Caddyfile completo de Contabo valida" <<<"$L" && ! grep -qE "[[:space:]]not ok [0-9]+ " <<<"$L" && ! grep -q "TESTS_REALES=1: este test no se salta" <<<"$L" && ! grep -qE "# skip (unshare sin permisos|docker no está instalado|dockerd no está instalado)" <<<"$L"'`

## Guion del ejecutor (opción B)

Lo ejecuta `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-ci-tests-reales ci-tests-reales-r7`.
Cada bloque shell corre con `bash -euo pipefail`; un fallo escribe `bloqueo.md` y PARA. Sin bloques `codigo`.

```guion tarea=0 fase=shell
/home/cesar/Dev/scripts/sesion estado .
git log --oneline -1
make hooks && test "$(git config --get core.hooksPath)" = .githooks || exit 1
test "$(git rev-parse HEAD)" = "$(git rev-parse c46d60b)"
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=1 fase=shell
# no reanudable: si cortó a medias, revisar git diff tests/ antes de --desde
python3 - tests/ci-tests-reales.bats <<'PY'
import sys
p = sys.argv[1]
s = open(p, encoding="utf-8").read()
pares = [
    ("""  run grep -rnE 'skip "sin (docker|docker compose|la imagen|unshare)' "$RAIZ"/tests/*.bats\n""",
     """  run grep -rnE 'skip "(sin (docker|docker compose|la imagen|unshare)|(docker|dockerd) no está instalado|unshare sin permisos)' "$RAIZ"/tests/*.bats\n"""),
    ("""(docker|docker compose|la imagen|unshare)' "${otros[@]}" | wc -l)" -eq 25 ]""",
     """(docker|docker compose|la imagen|unshare)' "${otros[@]}" | wc -l)" -eq 35 ]"""),
    ("""  # Y ninguna otra guarda (age, zstd, conntrack…) pasó a saltar_o_fallar: el total, con cualquier mensaje, es 25.\n  [ "$(grep -hoE 'saltar_o_fallar "' "${otros[@]}" | wc -l)" -eq 25 ]""",
     """  # Y ninguna otra guarda (age, zstd, conntrack…) pasó a saltar_o_fallar: el total, con cualquier mensaje, es 35.\n  [ "$(grep -hoE 'saltar_o_fallar "' "${otros[@]}" | wc -l)" -eq 35 ]"""),
]
for a, b in pares:
    assert s.count(a) == 1, (a, s.count(a))
    s = s.replace(a, b)
open(p, "w", encoding="utf-8").write(s)
PY
~/bin/carga-segura ci-tests-reales-r7-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r7 1 --rojo '~/bin/carga-segura ci-tests-reales-r7-t1 -- env PATH=/usr/bin:$PATH bats -f "^guardas: ningún" tests/ci-tests-reales.bats'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'rojo=1 exit=1'
blq=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 ORS} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
test "$(printf '%s' "$blq" | grep -cE '^# .*tests/(docker|coolify|firewall|vpn-acceso-firewall)[.]bats:[0-9]+:.* skip "')" = 10
python3 - . <<'PY'
import sys
raiz = sys.argv[1]
cambios = {
    "tests/docker.bats": [
        ('command -v dockerd >/dev/null || skip "dockerd no está instalado en este equipo"',
         'command -v dockerd >/dev/null || saltar_o_fallar "sin dockerd en este equipo"', 1),
        ('command -v docker >/dev/null || skip "docker no está instalado en este equipo"',
         'command -v docker >/dev/null || saltar_o_fallar "sin docker en este equipo"', 2),
    ],
    "tests/coolify.bats": [
        ('command -v docker >/dev/null || skip "docker no está instalado en este equipo"',
         'command -v docker >/dev/null || saltar_o_fallar "sin docker en este equipo"', 5),
    ],
    "tests/firewall.bats": [
        ('unshare -rn true 2>/dev/null || skip "unshare sin permisos en este entorno"',
         'unshare -rn true 2>/dev/null || saltar_o_fallar "sin unshare de usuario y red en este equipo"', 1),
    ],
    "tests/vpn-acceso-firewall.bats": [
        ('unshare -rn true 2>/dev/null || skip "unshare sin permisos en este entorno (lo cubre tests/vpn-acceso-kernel.bats)"',
         'unshare -rn true 2>/dev/null || saltar_o_fallar "sin unshare de usuario y red en este equipo (lo cubre tests/vpn-acceso-kernel.bats)"', 1),
    ],
}
for rel, pares in cambios.items():
    p = f"{raiz}/{rel}"
    s = open(p, encoding="utf-8").read()
    for viejo, nuevo, n in pares:
        assert s.count(viejo) == n, (rel, viejo, s.count(viejo))
        s = s.replace(viejo, nuevo)
    open(p, "w", encoding="utf-8").write(s)
PY
~/bin/carga-segura ci-tests-reales-r7-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r7 1 '~/bin/carga-segura ci-tests-reales-r7-t1 -- env PATH=/usr/bin:$PATH bats -f "^guardas" tests/ci-tests-reales.bats'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r7 1 '~/bin/carga-segura ci-tests-reales-r7-t1 -- env PATH=/usr/bin:$PATH sh -c "bats --count tests/docker.bats && bats --count tests/coolify.bats && bats --count tests/firewall.bats && bats --count tests/vpn-acceso-firewall.bats && bats --count tests/ci-tests-reales.bats"'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r7 1 'test -z "$(grep -rnE "skip .(sin (docker|docker compose|la imagen|unshare)|(docker|dockerd) no está instalado|unshare sin permisos)" tests/*.bats | grep -v tests/ci-tests-reales.bats)" && test "$(git diff --name-only c46d60b -- tests | LC_ALL=C sort | tr "\n" " ")" = "tests/ci-tests-reales.bats tests/coolify.bats tests/docker.bats tests/firewall.bats tests/vpn-acceso-firewall.bats "'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
git -c core.fsmonitor=false commit --only -m "tests: las guardas de docker, dockerd y unshare de docker, coolify, firewall y vpn-acceso-firewall pasan por saltar_o_fallar, para que con TESTS_REALES=1 no se salten en silencio" -- tests/ci-tests-reales.bats tests/coolify.bats tests/docker.bats tests/firewall.bats tests/vpn-acceso-firewall.bats
```

```guion tarea=final fase=shell
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r7 final 'test -z "$(git status --short -- . ":!.superpowers")" && test "$(git rev-list --count c46d60b..HEAD)" = 1 && test "$(git rev-list --count --merges c46d60b..HEAD)" = 0'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
~/bin/carga-segura ci-tests-reales-r7-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r7 final 'red-team-fuzzer .'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
~/bin/carga-segura ci-tests-reales-r7-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-tests-reales-r7 final 'universal-pattern-detector --with-semgrep .'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
```

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Claude (opus, solo lectura; Codex sin cuota hasta 05:48) en `minimax/ci-tests-reales-r7/critica-claude-2.md`; sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain. Veredicto literal:

> # Crítica Codex 2 de ci-tests-reales-r7 (2026-12-04 11:03, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)
>
> No encontré defectos reales en el plan `ci-tests-reales-r7`.
>
> - **Guardas:** las 10 que cita están en las líneas indicadas: `docker.bats` 46, 76 y 90; `coolify.bats` 266, 273, 294, 305 y 344; `firewall.bats` 26; `vpn-acceso-firewall.bats` 146. Todas están dentro de `@test`, no en `setup_file`. El patrón nuevo no encuentra nada más en `tests/`, y el propio `ci-tests-reales.bats` no se autodetecta.
> - **Conteos:** fuera de `ci-tests-reales.bats` hay hoy 25 líneas con `saltar_o_fallar "`, repartidas en 3+1+2+5+2+6+2+4. Con las 10 nuevas suman 35. Los mensajes nuevos («sin docker…», «sin dockerd…», «sin unshare…») encajan en el patrón de la línea 15.
> - **Reemplazos en Python:** las tres cadenas de `ci-tests-reales.bats` (líneas 10, 15 y 16–17) aparecen exactamente una vez cada una, también tras aplicar el reemplazo anterior. Los `\n` llegan bien a Python porque el heredoc va entre comillas (`'PY'`). Los `assert count` (1, 2, 5, 1, 1) coinciden con el árbol.
> - **Rojo:** falla por el motivo pedido. El `grep` encuentra las 10 líneas, `status` vale 0 y se ejecuta `echo "$output"; false`. La salida pasa por tubería, así que bats usa el formato TAP con el prefijo `# `. `verificar.sh` termina con `### VERIFICAR fin … rojo=1 exit=1`, que es lo que comprueban las líneas 106 y 108. El `awk` toma el último bloque.
> - **Verde:** no pasaría sin el cambio, porque el `grep` ampliado y los conteos de 35 lo impiden.
> - **Comandos de `verificar.sh`:** los del guion son idénticos a los del cuerpo (37↔105, 46↔141, 47↔143, 49↔145, 55↔151, 56↔154, 57↔157), y el commit también (51↔147).
> - **Resto:**
>   - `make hooks` existe.
>   - `$SLUG` lo define `construir-b.py`.
>   - En local no se usa docker: `bats --count` solo preprocesa y los tests de guardas no lo tocan.
>   - No contacta servidores reales; el final remoto queda fuera del guion.
>   - No hay secretos ni restauraciones pendientes.
>   - El bloque 1 no es reanudable, pero el plan ya lo dice.
>
> VEREDICTO: APROBADO

Respuesta del arquitecto: Sin objeciones. Base 6227e672d902660ac966200a5f807badd6382c6f (punta de la rama base en el último merge): la revisión ve el carril completo.

## Fuera de alcance

- Las guardas con `skip` directo que no son de docker, dockerd ni unshare (lista en el Diagnóstico).
- `tests/ayudante.bash`, el workflow de CI, roles, plantillas y docs.
- Push y final remoto (los hace el arquitecto). Docker no: en local solo `bats -f "^guardas"` y `bats --count`.
  `CARGA_MAX` no se toca.

## Datos de cliente: no

PLAN_LISTO
