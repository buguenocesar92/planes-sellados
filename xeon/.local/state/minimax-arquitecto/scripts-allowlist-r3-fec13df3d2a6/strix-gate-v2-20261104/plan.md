# Plan strix-gate-v2-20261104

## Diagnóstico

- Paso 0: `git diff origin/main -- strix-guard/strix-guard` está vacío; `git show origin/main:strix-guard/strix-guard | sha256sum` y `sha256sum strix-guard/strix-guard` dan `da34f9b86161b4341eb07b15b16a46dff928bbc4fa6158e37ec1630db600d41c`. H7 es un falso positivo del rango que incluye un merge anterior.
- H3: `strix-guard/verificacion/propagar-hooks-rango.sh:490-501` certifica el directorio efectivo y, si existe, `.githooks`, pero deja `rango_ve=-`, `err_ve=` cuando `.githooks` falta; `:529-536` puede convertirlo en `ok`. El estado versionado debe ser obligatorio para certificar.
- H4: `strix-guard/instalar-hooks:315-327` y `propagar-hooks-rango.sh:308-317` validan los originales Xeon solo por ruta resuelta; no imponen que sean ficheros regulares no symlink. Los originales son parte de la cadena ejecutable de `hooks/pre-push:20-31` y `hooks/post-commit`.
- H5: `strix-guard/instalar-hooks:88-95,101-111,117-133,146-163` usa `mktemp` y `mv` por nombre después de validar rutas; un cambio concurrente del directorio padre puede redirigir la creación del temporal. La escritura debe abrir el directorio resuelto y renombrar mediante descriptor, sin seguir symlinks.
- H6: `strix-guard/hooks/pre-push:84-89,124` calcula el hash y luego ejecuta `$GUARD` por ruta. Se añade una segunda comprobación inmediatamente antes de cada ejecución; si cambia, se bloquea.
- Gitleaks: la fixture `const api_key` construida en tiempo de ejecución concatenando `9f2c4e8a1d7b`, `3c6e5a0f8b2d` y `4c7e1f9a` fue medida en un repositorio Git temporal: 8.18.4 y 8.30.1 detectan un hallazgo cada una. El test `secreto-gate.bats:190-205` debe fijar `STRIX_GUARD_GITLEAKS_BIN` tanto para el oráculo como para el gate.
- H1/H2: `strix-guard/strix-guard` no se toca por el pin de la flota. La deuda legacy queda fuera de alcance; el instalador nuevo y un test de hook combinado son la mitigación. `strix-guard/README.md:68-71` documenta `instalar-hook` obsoleto.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son correcciones locales de validación, escritura atómica y doble comprobación de integridad; no hay tres variantes de algoritmo ni un acoplamiento que justifique introducir un patrón.

## Tarea 1 — H3: no certificar sin `.githooks/pre-push`

Archivos: `strix-guard/verificacion/propagar-hooks-rango.sh`, `strix-guard/tests/hallazgos-rango.bats`.

Test completo escrito primero:

```bash
@test "T3: sin .githooks/pre-push el manifiesto queda SIN-VERSIONADO y no ok" {
  d="$(nuevo_repo \"sin-versionado\")"
  mkdir -p "$d/.githooks"
  cp "$PLANTILLA" "$d/.githooks/pre-push"
  chmod +x "$d/.githooks/pre-push"
  git -C "$d" add .githooks && git -C "$d" commit -qm hooks
  git -C "$d" config --unset core.hooksPath || true
  run env STRIX_GUARD_DEV="$BATS_TEST_TMPDIR/dev" STRIX_GUARD_REPOS="$BATS_TEST_TMPDIR/repos.txt" \
    STRIX_GUARD_OUT="$BATS_TEST_TMPDIR/out" "$PROP" --aplicar --repo "$d"
  [ "$status" -ne 0 ]
  [ "$(awk -F'\t' '$1=="'"'"'sin-versionado'"'"'{print $2}' "$BATS_TEST_TMPDIR/out/manifiesto.tsv")" = "SIN-VERSIONADO" ]
}
```

Verificación roja: `BATS_TMPDIR=/tmp/strix-bats bats strix-guard/tests/hallazgos-rango.bats -f 'sin .githooks/pre-push'`. Arreglo: marcar `err_ve=SIN-VERSIONADO` cuando falte el directorio o su `pre-push`, seleccionar ese estado y salir no cero. Verificación verde: el mismo comando. Aceptación: ningún manifiesto `ok` si no existe el hook versionado y el propagador falla cerrado.

## Tarea 2 — H4: cadena Xeon bajo control del repositorio

Archivos: `strix-guard/instalar-hooks`, `strix-guard/verificacion/propagar-hooks-rango.sh`, `strix-guard/tests/instalar-hooks.bats`, `strix-guard/tests/hallazgos-marcador.bats`.

Test completo escrito primero:

```bash
@test "modo normal: un pre-push.xeon-strix-original symlink a fuera se rechaza" {
  d="$(nuevo_repo original-symlink-fuera-2)"; h="$(hooks_de "$d")"
  externo="$BATS_TEST_TMPDIR/original-externo-2"
  printf '#!/bin/sh\nexit 0\n' > "$externo"; chmod +x "$externo"
  ln -s "$externo" "$h/pre-push.xeon-strix-original"
  run "$INST" "$d"
  [ "$status" -ne 0 ]; [ -L "$h/pre-push.xeon-strix-original" ]
}

@test "propagador no certifica originales Xeon symlinkados fuera" {
  d="$(nuevo_repo prop-original-symlink-fuera)"; mkdir -p "$d/.githooks"
  cp "$PLANTILLA" "$d/.githooks/pre-push"; chmod +x "$d/.githooks/pre-push"
  externo="$BATS_TEST_TMPDIR/prop-original-externo"
  printf '#!/bin/sh\nexit 0\n' > "$externo"; chmod +x "$externo"
  ln -s "$externo" "$d/.githooks/pre-push.xeon-strix-original"
  git -C "$d" add .githooks && git -C "$d" commit -qm hooks
  run env STRIX_GUARD_DEV="$BATS_TEST_TMPDIR/dev" STRIX_GUARD_REPOS="$BATS_TEST_TMPDIR/repos.txt" \
    STRIX_GUARD_OUT="$BATS_TEST_TMPDIR/out-h4" "$PROP" --repo "$d"
  [ "$status" -ne 0 ]
  [ "$(awk -F'\t' '$1=="'"'"'prop-original-symlink-fuera'"'"'{print $2}' "$BATS_TEST_TMPDIR/out-h4/manifiesto.tsv")" != "ok" ]
}
```

Verificación roja: `BATS_TMPDIR=/tmp/strix-bats bats strix-guard/tests/instalar-hooks.bats strix-guard/tests/hallazgos-marcador.bats -f 'original.*symlink|originales Xeon'`. Arreglo: exigir `[[ -f "$ficha" && ! -L "$ficha" ]]` para cada fichero ejecutable y mantener la validación de ruta. Verificación verde: el mismo comando. Aceptación: pre-push y ambos originales, además del pin, son regulares y están dentro del repo.

## Tarea 3 — H5: escritura atómica resistente a TOCTOU

Archivos: `strix-guard/lib/escritura-atomica.py` (nuevo), `strix-guard/instalar-hooks`, `strix-guard/tests/instalar-hooks.bats`.

Test completo escrito primero:

```bash
@test "escritura atomica no sigue un destino symlinkado entre validacion y rename" {
  d="$(nuevo_repo toctou-destino)"; h="$(hooks_de "$d")"
  fuera="$BATS_TEST_TMPDIR/toctou-fuera"; printf 'fuera\n' > "$fuera"
  ln -s "$fuera" "$h/pre-push"
  antes="$(cat "$fuera")"
  run "$INST" "$d"
  [ "$status" -ne 0 ] || [ "$(cat "$fuera")" = "$antes" ]
}
```

Verificación roja: `BATS_TMPDIR=/tmp/strix-bats bats strix-guard/tests/instalar-hooks.bats -f 'TOCTOU|symlinkado entre'`. Arreglo: helper Python abre el directorio físico con `O_DIRECTORY|O_NOFOLLOW`, crea el temporal con `O_CREAT|O_EXCL|O_NOFOLLOW`, valida/copia, renombra con `src_dir_fd`/`dst_dir_fd`, y comprueba que el destino final es regular y no symlink; el shell usa el helper para fichero, pin y exclude. Verificación verde: el mismo comando y `python3 -m py_compile strix-guard/lib/escritura-atomica.py`. Aceptación: se conserva atomicidad y ninguna carrera de symlink puede escribir fuera.

## Tarea 4 — H6: pin justo antes de ejecutar

Archivos: `strix-guard/hooks/pre-push`, `strix-guard/tests/pre-push-wrapseguro.bats`.

Test completo escrito primero:

```bash
@test "si el escaner cambia despues del primer hash el push se bloquea" {
  original="$T/guard-original"; cp "$GATE" "$original"
  cat > "$T/guard-wrapper" <<'EOF'
#!/bin/sh
cp "$0" "$0.changed"
exec "$GATE_REAL" "$@"
EOF
  chmod +x "$T/guard-wrapper"
  run hook_rc "refs/heads/x $C1 refs/heads/x $C1" STRIX_GUARD_BIN="$T/guard-wrapper" GATE_REAL="$GATE"
  [ "$status" -ne 0 ]
}
```

Verificación roja: `BATS_TMPDIR=/tmp/strix-bats bats strix-guard/tests/pre-push-wrapseguro.bats -f 'escaner cambia'`. Arreglo: encapsular la comprobación del pin en una función y repetir `sha256sum` inmediatamente antes de cada `strix-guard secreto`; si no coincide, abortar. Verificación verde: el mismo comando. Aceptación: cambio detectado bloquea; el riesgo residual de una sustitución posterior al último hash queda documentado como equivalente a modificar el repositorio y aceptar el diseño.

## Tarea 5 — gitleaks y H1/H2 documentados

Archivos: `strix-guard/tests/pre-push-wrapseguro.bats`, `strix-guard/tests/secreto-gate.bats`, `strix-guard/tests/instalar-hooks.bats`, `strix-guard/README.md`.

Test completo escrito primero:

```bash
@test "secreto: el oraculo y el gate usan el mismo gitleaks fijado" {
  command -v gitleaks >/dev/null 2>&1 || skip "gitleaks no instalado"
  d="$(repo_patron_fuera_del_tip paridad-fijada)"; rep="$BATS_TEST_TMPDIR/oraculo-fijado.json"
  run env STRIX_GUARD_GITLEAKS_BIN="${STRIX_GUARD_GITLEAKS_BIN:-$(command -v gitleaks)}" \
    bash -c 'cd "$1" && "$STRIX_GUARD_GITLEAKS_BIN" detect --source . --no-banner --redact --report-format json --report-path "$2"' _ "$d" "$rep"
  [ "$status" -ne 0 ]
  run env STRIX_GUARD_GITLEAKS_BIN="$STRIX_GUARD_GITLEAKS_BIN" "$SCRIPT" secreto "" "$d"
  [ "$status" -eq 2 ]
}

@test "instalador nuevo repara un hook combinado legacy" {
  d="$(nuevo_repo legacy-combinado)"; h="$(hooks_de "$d")"
  printf '%s\n' '#!/bin/sh' 'MAIN_GUARD=1' 'rango="$local_sha --not --remotes=${1:?strix-guard: falta el nombre del remoto del push}"' > "$h/pre-push"
  chmod +x "$h/pre-push"
  run "$INST" "$d"
  [ "$status" -eq 0 ]; grep -qF -- "$NUEVO" "$h/pre-push"; grep -q 'MAIN_GUARD=1' "$h/pre-push"
}
```

Verificación roja: `BATS_TMPDIR=/tmp/strix-bats bats strix-guard/tests/secreto-gate.bats strix-guard/tests/instalar-hooks.bats -f 'mismo gitleaks|repara un hook combinado'`. Arreglo: reemplazar la fixture AWS de `pre-push-wrapseguro.bats:28` por un `const api_key` armado con las tres partes sintéticas medidas, añadir la misma fixture a `secreto-gate.bats` mediante concatenación segura y exportar el binario seleccionado al oráculo y al gate. Verificación verde: el mismo comando y la suite completa.

H1/H2 quedan fuera del diff porque cualquier cambio en `strix-guard/strix-guard` rompe el pin de 44 repos. El README debe reiterar `instalar-hook` DEPRECADO/no usar y que el instalador nuevo repara hooks combinados. No se modifica el mensaje legacy dentro del escáner: el hash no puede cambiar. Riesgo residual: quien invoque el subcomando legacy todavía puede instalar el rango/política vieja; mitigación operativa es retirar su uso y propagar únicamente con el instalador nuevo.

## Verificación final

`BATS_TMPDIR=$(mktemp -d) bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh strix-gate-v2-20261104 final 'bats strix-guard/tests'`; `shellcheck -x strix-guard/instalar-hooks strix-guard/verificacion/propagar-hooks-rango.sh strix-guard/hooks/pre-push`; `git diff --quiet origin/main -- strix-guard/strix-guard && git show origin/main:strix-guard/strix-guard | sha256sum && sha256sum strix-guard/strix-guard`; `red-team-fuzzer .`; `universal-pattern-detector --with-semgrep .`.

## Fuera de alcance

- `strix-guard/strix-guard`, `strix-guard/config/`, `strix-guard/allowlist/`, código de la flota y todos los slugs existentes.
- Instalar/desinstalar gitleaks, modificar allowlists, re-pinear o propagar la flota, mergear/cerrar PRs.
- Corregir internamente el subcomando legacy: el pin impide modificar el escáner.

PLAN_LISTO
