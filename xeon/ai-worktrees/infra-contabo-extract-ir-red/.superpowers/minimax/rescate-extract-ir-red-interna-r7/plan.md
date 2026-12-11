# rescate-extract-ir-red-interna-r7: el paso f resuelve también los `file` de secrets y configs de nivel superior

Base de la revisión: `34b4040e5a94d1b3aaa9fee26adb8c31bd22317e` (la punta de `feature/hefesto-desplegar` que entró en el
merge `fbcc9f0`, con #84). HEAD esperado al empezar: `d89c679`. PR Hefesto-spa/infra-contabo#85 contra
`feature/hefesto-desplegar`. Zona sensible (infra-contabo). Constructor: opción B, Codex en sandbox escribe el código y el
guion escribe el test, verifica y commitea. Revisa Opus (Codex construyó: ni Codex ni Copilot revisan).

## Diagnóstico

- La revisión independiente de Codex sobre r6 (`.superpowers/minimax/rescate-extract-ir-red-interna-r6/codex-independiente-1.md`)
  marcó un P1 real: el paso f de `roles/islas/files/isla-desplegar:315-331` resuelve con `realpath` solo los `source` de
  bind de terceros y los `driver_opts.device` (`fuentes=` en la línea 323). Los `file` de `secrets` y `configs` de nivel
  superior solo se miran como texto en el jq del candado (`ruta_mala`, líneas 216-224): un `file` que es un enlace al
  token (o a un ancestro) no se ve, el despliegue sigue con `DESPLIEGUE_OK` y docker monta el token en el tercero.
- Rojo comprobado en seco (4-dic, worktree desechable `_prueba-xir-r7` desde `d89c679`, ya borrado): el test nuevo falla
  en `afirmar_fallo token_otro_servicio` (primer caso, secret con `file` enlazado al token).
- Corrección: el arreglo de `fuentes` suma `[(.secrets // {}), (.configs // {}) | .[] | .file // empty]` (todos los
  `file` de nivel superior; el token legítimo llega por bind a `extract-ir` y `worker-rescate`, nunca por secret ni
  config, así que ningún caso válido cambia). Con eso, en seco: el test nuevo pasa (los dos casos fallan con
  `token_otro_servicio` y el de control, un enlace a un archivo de una carpeta hermana, pasa); los cinco archivos del
  candado dan 47/47; shellcheck limpio; diff 2 archivos, 23+/1-.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**. Es sumar una lista al arreglo que ya se resuelve con `realpath`.

## Tarea 1: `file` de secrets y configs de nivel superior en el paso f

Test nuevo en `tests/isla-red-interna-def.bats`, antes de «red_interna f: la carpeta se compara con el dueño de
desplegar.json (CONF_DUENO), no con el uid de quien corre»: «red_interna f: un secret o config de nivel superior cuyo
file es un enlace al token o a un ancestro falla (token_otro_servicio)». Tres casos:
1. secret `s` con `file` = `$BATS_TEST_TMPDIR/repo/x` enlazado a `$SECRETOS/extract-ir-cliente/token`, usado por `otro`
   → `afirmar_fallo token_otro_servicio`;
2. config `c` con el mismo `file` enlazado a `$SECRETOS` → `afirmar_fallo token_otro_servicio`;
3. control: el enlace apunta a `$SECRETOS/otro-consumidor/clave` (archivo no vacío) → `afirmar_ok`.
Lo escribe el bloque python del guion (inserción exacta con `assert count == 1`).

Código (`roles/islas/files/isla-desplegar`, solo la línea `fuentes=$(jq …` del paso f): el arreglo que se resuelve pasa a
ser `[… binds de terceros …] + [… driver_opts.device …] + [(.secrets // {}), (.configs // {}) | .[] | .file // empty]`,
y el comentario del paso f nombra también los `file` de secrets y configs. Nada más cambia.

Verificación:
- Rojo (test escrito, código sin tocar): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r7 1 --rojo '~/bin/carga-segura rescate-extract-ir-red-interna-r7-t1 -- env PATH=/usr/bin:$PATH bats -f "secret o config de nivel superior cuyo file" tests/isla-red-interna-def.bats'` → falla.
- Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r7 1 '~/bin/carga-segura rescate-extract-ir-red-interna-r7-t1 -- env PATH=/usr/bin:$PATH bats -f "secret o config de nivel superior cuyo file" tests/isla-red-interna-def.bats'` → 0.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r7 1 '~/bin/carga-segura rescate-extract-ir-red-interna-r7-t1 -- env PATH=/usr/bin:$PATH bats tests/isla-red-interna-def.bats'` → 0 (el archivo completo).
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r7 1 '~/bin/carga-segura rescate-extract-ir-red-interna-r7-t1 -- env PATH=/usr/bin:$PATH sh -c "bats tests/isla-red-interna-abc.bats tests/islas-red-interna-infra.bats tests/islas-red-interna-validar.bats tests/extract-ir-plantilla.bats && shellcheck -x roles/islas/files/isla-desplegar"'` → 0 (los otros cuatro archivos del candado y shellcheck).

Commit: `git -c core.fsmonitor=false commit --only -m "fix(red_interna): el paso f resuelve con realpath los file de secrets y configs de nivel superior; un enlace al token o a un ancestro falla con token_otro_servicio" -- roles/islas/files/isla-desplegar tests/isla-red-interna-def.bats`.

## Verificación final (local)

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r7 final 'test -z "$(git status --short -- . ":!.superpowers")" && test "$(git rev-list --count d89c679..HEAD)" = 1 && test "$(git diff --name-only d89c679..HEAD | tr "\n" " ")" = "roles/islas/files/isla-desplegar tests/isla-red-interna-def.bats "'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r7 final 'red-team-fuzzer .'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r7 final 'universal-pattern-detector --with-semgrep .'`

`universal-pattern-detector` solo mira `.php`/`.ts`/`.py`: aquí analiza 0 archivos (limitación de la herramienta, como en
#80, #83 y #84). La evidencia sustituta es shellcheck en local y en el job Lint, y la suite bats completa del CI.

### Final remoto (solo el arquitecto)

Tras empujar a `feature/rescate-extract-ir-red-interna` (PR #85), sin bloque guion:

- `bash $S/verificar.sh rescate-extract-ir-red-interna-r7 final 'P=85 && timeout 5400 gh pr checks "$P" -R Hefesto-spa/infra-contabo --watch --interval 300 && test "$(gh pr view "$P" -R Hefesto-spa/infra-contabo --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'`
- `bash $S/verificar.sh rescate-extract-ir-red-interna-r7 final 'R=$(gh run list -R Hefesto-spa/infra-contabo --branch feature/rescate-extract-ir-red-interna --workflow CI --json databaseId,headSha -q "map(select(.headSha==\"$(git rev-parse HEAD)\"))[0].databaseId") && test -n "$R" && J=$(gh run view "$R" -R Hefesto-spa/infra-contabo --json jobs -q '"'"'.jobs[]|select(.name=="Tests (bats)")|.databaseId'"'"') && L=$(gh run view "$R" -R Hefesto-spa/infra-contabo --job "$J" --log) && grep -qE "(^|[[:space:]])ok [0-9]+ paridad \(solo CI\)" <<<"$L" && ! grep -qE "ok [0-9]+ paridad \(solo CI\).*# skip" <<<"$L" && grep -qE "(^|[[:space:]])ok [0-9]+ red_interna f: un secret o config de nivel superior cuyo file es un enlace" <<<"$L" && ! grep -qE "[[:space:]]not ok [0-9]+ " <<<"$L"'`

## Guion del ejecutor (opción B)

Lo ejecuta `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-extract-ir-red rescate-extract-ir-red-interna-r7`.
Codex en sandbox escribe el código del bloque `codigo`; el guion escribe el test, verifica y commitea. Cada bloque shell
corre con `bash -euo pipefail`; un fallo escribe `bloqueo.md` y PARA.

```guion tarea=0 fase=shell
/home/cesar/Dev/scripts/sesion estado .
git log --oneline -1
make hooks && test "$(git config --get core.hooksPath)" = .githooks || exit 1
test "$(git rev-parse HEAD)" = "$(git rev-parse d89c679)"
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=1 fase=shell
# no reanudable: si cortó a medias, revisar git diff tests/isla-red-interna-def.bats antes de --desde
python3 - tests/isla-red-interna-def.bats <<'PY'
import sys
p = sys.argv[1]
s = open(p, encoding="utf-8").read()
ancla = '@test "red_interna f: la carpeta se compara con el dueño de desplegar.json (CONF_DUENO), no con el uid de quien corre" {\n'
assert s.count(ancla) == 1, s.count(ancla)
nuevo = (
    '@test "red_interna f: un secret o config de nivel superior cuyo file es un enlace al token o a un ancestro falla (token_otro_servicio)" {\n'
    '  # El texto del file no llega al token ni a un ancestro: solo realpath lo ve (el dockerd lo sigue al montar).\n'
    '  local l="$BATS_TEST_TMPDIR/repo/x"\n'
    '  ln -sfn -- "$SECRETOS/extract-ir-cliente/token" "$l"\n'
    '  config_de extract-ir-ok \'.secrets = ((.secrets // {}) + {s: {file: ($S | sub("/secretos/calify$"; "/repo/x"))}}) | .services.otro = {image: "x", secrets: [{source: "s", target: "/run/secrets/s"}]}\'\n'
    '  run "$D" v2\n'
    '  afirmar_fallo token_otro_servicio\n'
    '  preparar_red\n'
    '  ln -sfn -- "$SECRETOS" "$l"\n'
    '  config_de extract-ir-ok \'.configs = ((.configs // {}) + {c: {file: ($S | sub("/secretos/calify$"; "/repo/x"))}}) | .services.otro = {image: "x", configs: [{source: "c", target: "/c"}]}\'\n'
    '  run "$D" v2\n'
    '  afirmar_fallo token_otro_servicio\n'
    '  # Un enlace a un archivo de una carpeta hermana sigue pasando.\n'
    '  preparar_red\n'
    '  mkdir -p "$SECRETOS/otro-consumidor"\n'
    '  printf x >"$SECRETOS/otro-consumidor/clave"\n'
    '  ln -sfn -- "$SECRETOS/otro-consumidor/clave" "$l"\n'
    '  config_de extract-ir-ok \'.secrets = ((.secrets // {}) + {s: {file: ($S | sub("/secretos/calify$"; "/repo/x"))}}) | .services.otro = {image: "x", secrets: [{source: "s", target: "/run/secrets/s"}]}\'\n'
    '  run "$D" v2\n'
    '  afirmar_ok\n'
    '}\n\n'
)
s = s.replace(ancla, nuevo + ancla)
open(p, "w", encoding="utf-8").write(s)
PY
~/bin/carga-segura rescate-extract-ir-red-interna-r7-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r7 1 --rojo '~/bin/carga-segura rescate-extract-ir-red-interna-r7-t1 -- env PATH=/usr/bin:$PATH bats -f "secret o config de nivel superior cuyo file" tests/isla-red-interna-def.bats'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'rojo=1 exit=1'
```

```guion tarea=1 fase=codigo rutas=roles/islas/files/isla-desplegar
En `roles/islas/files/isla-desplegar`, paso f de `config_ok` (bloque `if [[ $RED != null && -z $redsalida ]]`), cambia SOLO
la expresión jq de la asignación `fuentes=$(jq -r --arg a worker-rescate --arg b extract-ir '…' <<<"$cfg")`: hoy el
arreglo es `[binds de terceros] + [(.volumes // {})[] | (.driver_opts // {}).device // empty] | .[] | tostring`; agrégale
antes de `| .[] | tostring` el término `+ [(.secrets // {}), (.configs // {}) | .[] | .file // empty]`. Además, en el
comentario que precede al paso f (las líneas que empiezan con `# f. Archivo del token en el host`), donde dice «un bind
o un driver_opts.device de un tercero», agrega «o el file de un secret o config de nivel superior». No toques nada más
del archivo ni ningún otro archivo.
```

```guion tarea=1 fase=shell
test "$(git diff --name-only | LC_ALL=C sort | tr '\n' ' ')" = "roles/islas/files/isla-desplegar tests/isla-red-interna-def.bats "
grep -qF '+ [(.secrets // {}), (.configs // {}) | .[] | .file // empty] | .[] | tostring' roles/islas/files/isla-desplegar
~/bin/carga-segura rescate-extract-ir-red-interna-r7-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r7 1 '~/bin/carga-segura rescate-extract-ir-red-interna-r7-t1 -- env PATH=/usr/bin:$PATH bats -f "secret o config de nivel superior cuyo file" tests/isla-red-interna-def.bats'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r7 1 '~/bin/carga-segura rescate-extract-ir-red-interna-r7-t1 -- env PATH=/usr/bin:$PATH bats tests/isla-red-interna-def.bats'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r7 1 '~/bin/carga-segura rescate-extract-ir-red-interna-r7-t1 -- env PATH=/usr/bin:$PATH sh -c "bats tests/isla-red-interna-abc.bats tests/islas-red-interna-infra.bats tests/islas-red-interna-validar.bats tests/extract-ir-plantilla.bats && shellcheck -x roles/islas/files/isla-desplegar"'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
test -z "$(git status --short -- . ':!.superpowers' ':!roles/islas/files/isla-desplegar' ':!tests/isla-red-interna-def.bats')"
git -c core.fsmonitor=false commit --only -m "fix(red_interna): el paso f resuelve con realpath los file de secrets y configs de nivel superior; un enlace al token o a un ancestro falla con token_otro_servicio" -- roles/islas/files/isla-desplegar tests/isla-red-interna-def.bats
```

```guion tarea=final fase=shell
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r7 final 'test -z "$(git status --short -- . ":!.superpowers")" && test "$(git rev-list --count d89c679..HEAD)" = 1 && test "$(git diff --name-only d89c679..HEAD | tr "\n" " ")" = "roles/islas/files/isla-desplegar tests/isla-red-interna-def.bats "'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
~/bin/carga-segura rescate-extract-ir-red-interna-r7-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r7 final 'red-team-fuzzer .'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
~/bin/carga-segura rescate-extract-ir-red-interna-r7-espera -- true
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-extract-ir-red-interna-r7 final 'universal-pattern-detector --with-semgrep .'
tail -n 1 ".superpowers/minimax/$SLUG/verificacion.txt" | grep -qF 'exit=0'
test -z "$(git status --short -- . ':!.superpowers')"
```

## Docker permitido

El mismo de r3: `docker compose version` y `docker compose config --format json` solo dentro del test «paridad (solo
CI)» de `tests/isla-red-interna-abc.bats` y solo con `CI=true`. En local ningún bloque ejecuta `docker`.

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Codex en solo lectura en `minimax/rescate-extract-ir-red-interna-r7/critica-codex-1.md`; sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain. Veredicto literal:

> # Crítica Codex 1 de rescate-extract-ir-red-interna-r7 (2026-12-04 12:12, codex exec read-only; excepción Brain 4-dic: agy sin sesión)
>
> 1. `.superpowers/minimax/rescate-extract-ir-red-interna-r7/plan.md:123` (también `:17`, `:39` y `:131`): la precedencia de jq deja `.secrets` como objeto sin iterar y solo extrae `.file` de `.configs`; el rojo del secret no fallará y el verde fallará. Reemplazar por:
>    `+ [(.secrets // {} | .[] | .file // empty), (.configs // {} | .[] | .file // empty)] | .[] | tostring`
>    y actualizar el `grep` de la línea 131 con esa expresión.
>
> VEREDICTO: OBJECIONES

Respuesta del arquitecto: Objeción 1 rechazada con evidencia: en jq la coma liga más fuerte que la tubería, así que [(.secrets // {}), (.configs // {}) | .[] | .file // empty] itera ambos objetos. echo '{"secrets":{"s":{"file":"/a"}},"configs":{"c":{"file":"/b"}}}' | jq -c '[(.secrets // {}), (.configs // {}) | .[] | .file // empty]' imprime ["/a","/b"]. La prueba en seco lo confirma: con el arreglo, el caso del secret (1) y el del config (2) fallan con token_otro_servicio; sin el arreglo, el caso 1 pasa (rojo en isla-red-interna-def.bats:223). Base 34b4040.

## Fuera de alcance

- Cualquier otro cambio de `isla-desplegar` (el jq del candado, `ruta_mala`, el resto del paso f) y cualquier otro archivo.
- Declarar `red_interna` en una isla real (lo decide César).
- Push y final remoto (los hace el arquitecto). `CARGA_MAX` no se toca.

## Datos de cliente: no

PLAN_LISTO
