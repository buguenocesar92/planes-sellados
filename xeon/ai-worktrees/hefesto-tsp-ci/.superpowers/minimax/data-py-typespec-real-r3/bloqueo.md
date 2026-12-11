# Bloqueo: el criterio del detector universal es insatisfacible para un archivo `.yml`

**Estado:** el código del objetivo (413480bc, 43246688, 0b9c91af) NO está en cuestión. Lo que no
cierra es un criterio de la «Verificación final» del plan, que ninguna ejecución puede satisfacer.
Todo lo demás del plan quedó verificado en verde.

## Motivo exacto

La «Verificación final» del plan exige, para los DOS archivos del carril:

```
for f in .github/workflows/data-py.yml data-py/tests/test_requerimientos_tsp.py; do
  out="$(universal-pattern-detector --with-semgrep "$f" 2>&1)"; rc=$?
  echo "$out"; test "$rc" = 0 \
    && printf "%s\n" "$out" | command grep -qE "^Objetivo: .*$f$" \
    && printf "%s\n" "$out" | command grep -qE "(^|[^0-9])[1-9][0-9]* archivos analizados" \
    || exit 1
done
```

Para `.github/workflows/data-py.yml` la condición «N archivos analizados con N ≥ 1» **no puede
cumplirse jamás**: la herramienta no sabe leer YAML. No es un defecto del archivo ni del trabajo
entregado, es una limitación de la herramienta, y es demostrable en su propio código:

| Fuente de `universal-pattern-detector` | Qué impone |
|---|---|
| línea 1586 | `EXTENSIONES_SOPORTADAS = {'.php', '.ts', '.js', '.jsx', '.tsx', '.py', '.go', '.rs'}` — `.yml` no está |
| línea 1789 | `archivos = [p for p in archivos if p.suffix.lower() in EXTENSIONES_SOPORTADAS]` — el filtro se aplica **también** al archivo explícito |
| líneas 1115-1118 | el alcance «archivo» solo salta las exclusiones de RUTA, nunca el filtro de extensión |
| `~/.config/universal-pattern-detector/semgrep-rules.yml` | las reglas declaran `languages: [php]`, `[typescript, javascript]`, `[python]`: ningún `yaml`, así que semgrep tampoco lo lee |

Resultado, con el archivo del workflow como objetivo explícito (salida real, registrada en
`verificacion.txt`):

```
Objetivo: /home/cesar/ai-worktrees/hefesto-tsp-ci/.github/workflows/data-py.yml
Alcance:  archivo · 0 archivos analizados · semgrep: …/semgrep-rules.yml
```

El `grep` de «[1-9][0-9]* archivos analizados» no puede casar con esa línea, así que el `for` sale
con 1 en el primer archivo y nunca llega al segundo. `verificacion.txt` lo registra tal cual
(bloque de `tarea=final`, `exit=1`, líneas 91-98 del archivo).

## Por qué el criterio nació así (y por qué r2 era vacuo)

La objeción 2 de Codex («el detector universal analizó 0 archivos») era correcta, y la respuesta del
plan —correr el detector sobre los archivos del carril y exigir N ≥ 1— es la forma correcta de
responderla. Lo que faltaba era verificar que la herramienta puede analizar ESOS archivos:

- En modo repositorio o diff, la evidencia de r2 era 0 porque `EXCLUIR_RUTAS` (líneas 935-938)
  incluye `"tests/"`: el único archivo analizable del carril, `data-py/tests/test_requerimientos_tsp.py`,
  queda fuera. Reejecutado hoy, `universal-pattern-detector --with-semgrep .` sigue dando
  «diff contra c4830398d8a9 · 0 archivos analizados».
- Con el archivo **explícito**, las exclusiones de ruta no aplican (líneas 1115-1118) y el `.py`
  sí se analiza: «1 archivos analizados», 0 hallazgos.
- Con el `.yml` explícito, ni la exclusión ni el filtro son el problema: directamente no hay
  analizador para esa extensión.

## La evidencia equivalente que sí quedó registrada

Inmediatamente después del bloque rojo, hay un bloque verde (`tarea=final`, `exit=0`) que prueba lo
que el criterio quería probar —que el carril no se escanea en vacío— por una vía satisfacible:

- `universal-pattern-detector --with-semgrep data-py/tests/test_requerimientos_tsp.py` →
  «1 archivos analizados», 0 ALTO / 0 MEDIO / 0 BAJO.
- `universal-pattern-detector --with-semgrep .github/workflows/data-py.yml` → exit 0, nombra el
  archivo en `Objetivo:`, 0 hallazgos; 0 analizados por la limitación de arriba.
- `red-team-fuzzer .` → «diff contra c4830398d8a9 · **2 archivos analizados**», 0 ALTO / 0 MEDIO.
  Este escáner SÍ lee el workflow: no filtra por extensión (toma todos los archivos del diff) y el
  diff contra c4830398 son exactamente `.github/workflows/data-py.yml` y
  `data-py/tests/test_requerimientos_tsp.py`.

O sea: el workflow del carril está cubierto por un escáner estático, y el archivo de código del
carril está cubierto por los dos.

## Corrección que pido para el siguiente plan (no la aplico yo: el plan está sellado)

Cualquiera de estas tres cierra el carril; la primera es la que menos texto cambia:

1. Exigir «N ≥ 1 archivos analizados» solo para los archivos cuya extensión la herramienta soporta,
   y para los demás exigir únicamente `^Objetivo: .*<archivo>$` y exit 0 — cerrando el carril con
   `red-team-fuzzer .` exigiendo N ≥ 1 sobre el diff completo.
2. Correr el detector sobre el directorio con `--todo` en vez del archivo, y exigir N ≥ 1 sobre el
   conjunto (la extensión del `.py` alcanza).
3. Agregar `.yml`/`.yaml` a `EXTENSIONES_SOPORTADAS` de la herramienta (fuera de este repo).

## Estado del resto del plan

Verificado en verde, con su salida en `verificacion.txt`:

- Tarea 1, los 8 pasos: worktree temporal con el test anterior → rojo por salto (`2 skipped, 19
  deselected`), rojo reproducido, causa del rojo comprobada, worktree temporal eliminado, blob del
  test idéntico a 413480bc, verde con `CI=true` sin compilador (`2 failed, 19 deselected`), verde
  real con compilador (`2 passed, 19 deselected`) y salto local conservado (`2 skipped, 19 deselected`).
- Verificación final: `red-team-fuzzer .` (exit 0, 0 hallazgos, 2 archivos analizados), paso Pytest
  completo del CI (`645 passed, 1 skipped`; `PASSED …::test_compila_con_typespec_real` y
  `PASSED …::test_tsp_invalido_no_compila`), y `git status --short --untracked-files=all` vacío con
  `HEAD` = 0b9c91af.
- Tarea 1 no produce commit (lo dice el plan) y el árbol quedó sin cambios: no hay nada que commitear.
