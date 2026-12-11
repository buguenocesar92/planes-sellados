# stub-eval - hefesto-actas-hedgedoc-supabase - 9 dic 2026

## Que se corrigio

El stub `tests/stubs/docker` armaba el nombre de la variable de entorno
`STUB_PSQL_TABLAS_<BASE>` a partir del nombre de la base y lo resolvia con
`eval`. Un nombre de base con metacaracteres de shell ejecutaba codigo dentro
del stub. Comprobado antes de arreglar: con `--dbname='A=1};>PWNED;#'` el
stub salia con codigo **0**, imprimia `1` y **creaba el fichero `PWNED`** en el
directorio de trabajo. Con `a$(id)` y `a;echo pwned` el `eval` reventaba con
"bad substitution" y `variable sin asignar`.

## Ficheros y lineas tocados

- `tests/stubs/docker:131-147` - bloque `psql)` del stub: validacion del nombre de la base (`case "$base" in *[!A-Za-z0-9_-]*) exit 64`) y resolucion por expansion indirecta (`var_name="STUB_PSQL_TABLAS_${clave}"` + `propia="${!var_name-}"`), en lugar de `eval`.
- `tests/stubs/docker:174 (inline, sin funcion)` - propagacion del codigo de error.
- `tests/stub_nombre_base.bats` (nuevo, 40 lineas) - el test del caso.

## El arreglo

1. El nombre de la base se valida **antes** de armar el nombre de la variable:
   `case "$base" in *[!A-Za-z0-9_-]*) return 64 ;; esac`.
2. La variable se resuelve por **expansion indirecta**, sin `eval`:
   `var_name="STUB_PSQL_TABLAS_${clave}"` + `propia="${!var_name-}"`.
3. La llamada propaga el codigo de error (`|| exit $?`), para que 64 llegue
   al script que invoca el stub.

## Los dos casos del test (`tests/stub_nombre_base.bats`)

| Caso | Entrada | Esperado | Resultado |
|---|---|---|---|
| base valida | `--dbname=postgres` con `STUB_PSQL_TABLAS_POSTGRES=7` | sale 0 e imprime `7` | verde |
| base con shell | `--dbname=a;echo pwned` | sale **64**, no imprime `pwned` | verde |
| base con shell | `--dbname=a$(id)` | sale **64**, no aparece `uid=` | verde |
| base con shell | `--dbname=A=1};>PWNED;#` | sale **64** y **no crea** `PWNED` | verde |

El test es rojo con el stub viejo (fallaba `[ "$status" -eq 64 ]` y el fichero
`PWNED` si existia) y verde con el arreglo.

## Suite

- `bats tests/` en verde: **28 tests ok, 0 not ok**.
- `shellcheck -S style -x tests/stubs/docker`: sin errores (solo un SC2086
  preexistente en `set -- $pos`, ajeno a este cambio).

## Escáneres (los tres en 0)

- `red-team-fuzzer .` -> rc 0, 0 ALTO, 0 MEDIO.
- `universal-pattern-detector --with-semgrep .` -> rc 0, 0 ALTO, 0 MEDIO, 0 BAJO.
- `gitleaks detect --source .` -> rc 0, `no leaks found`.
- Escáner Strix: corre (hook `post-commit` disparado en el commit) pero el
  escaneo **no se genera**: el lock global de `strix-guard` ya lo tiene otro
  escaneo en marcha (`ya hay otro escaneo de strix-guard corriendo`). No es
  bloqueante: el hook es de segundo plano y el commit no espera.

## Commit local

- `1d5930a` - `security(pruebas): el stub de docker evaluaba el nombre de la base`
- Sin push, sin PR, sin merge. Sin `--no-verify`, sin `SKIP_*`, sin
  `core.hooksPath`, sin force.

## Pendiente

- Push y PR quedan fuera de esta tarea (autorizacion local).
- Revisar el PR en `develop` cuando este carril continue.
- Nota de alcance: el nombre de base validado no admite `.` (el conjunto
  pedido es `[A-Za-z0-9_-]`); hoy ningun kit usa una base con punto, asi que
  no hay regresion.

## Recuento global (9 dic 2026)

- Stubs `tests/stubs/docker` en `/home/cesar/Dev/personal/mvp/` y
  `/home/cesar/Dev/ai-worktrees/`: **79**.
- Stubs que tenían el `eval` vulnerable (`eval "propia=\${STUB_PSQL_TABLAS_$clave-}"`):
  **9** (uno por kit). Ninguno en `ai-worktrees`: sus 33 stubs con
  `STUB_PSQL_TABLAS` usan la forma antigua sin funcion o no la tienen.
- Stubs que quedan **sin `eval`**: **9 de 9**, y los 9 **commiteados**
  (6 por esta tanda + 3 por el carril vivo de firma/destino-vacio).
- Repos saltados por carril vivo: `hefesto-firmas-docuseal-supabase`,
  `hefesto-radar-freshrss-supabase`, `hefesto-secretos-privatebin-supabase`.

