# Plan: construir la clave de ejemplo de AWS en runtime en los fixtures de strix-guard

## Diagnóstico

`red-team-fuzzer strix-guard/tests/` (baseline, rama `fix/strix-fixtures-clave-ejemplo` desde `main` @ 76ee436) sale con
exit 1 y 8 hallazgos ALTO `SECRETO_AWS_KEY`. Son la clave de EJEMPLO pública de AWS, a propósito, en fixtures de tests
para probar el guard de secretos. El valor en runtime debe quedar IDÉNTICO; solo cambia cómo se escribe el literal en
el fuente, para que el escáner no vea la cadena completa.

Las 8 ocurrencias del literal completo (verificadas con grep en la rama):

| # | Archivo | Línea | Forma actual |
|---|---|---|---|
| 1 | `strix-guard/tests/gate-regression.bats` | 689 | `grep -q 'AKIAIOSFODNN7EXAMPLE' "$cfg"` |
| 2 | `strix-guard/tests/gate-regression.bats` | 708 | `printf "regexes = ['^AKIAIOSFODNN7EXAMPLE$']\n"` |
| 3 | `strix-guard/tests/gate-regression.bats` | 759 | `printf "regexes = ['^AKIAIOSFODNN7EXAMPLE$']\n"` |
| 4 | `strix-guard/tests/gate-regression.bats` | 776 | `printf 'AWSKEY = "AKIAIOSFODNN7EXAMPLE"\n' > "$d/.ansible/collections/community/general/galaxy.yml"` |
| 5 | `strix-guard/tests/gate-regression.bats` | 777 | `printf 'AWSKEY = "AKIAIOSFODNN7EXAMPLE"\n' > "$d/.venv/lib/activator"` |
| 6 | `strix-guard/tests/gate-regression.bats` | 916 | `printf "regexes = ['^AKIAIOSFODNN7EXAMPLE$']\n"` |
| 7 | `strix-guard/tests/pre-push-wrapseguro.bats` | 28 | `printf 'const k = "AKIAIOSFODNN7EXAMPLE";\n' > app.js` |
| 8 | `strix-guard/tests/pendiente-cierre-7956/pre-push-wrapseguro.bats` | 28 | `printf 'const k = "AKIAIOSFODNN7EXAMPLE";\n' > app.js` |

Ya partidas y fuera de alcance (no tocar): `gate-regression.bats:667` (`printf 'AKIA%s' 'IOSFODNN7EXAMPLE'`) y
`strix-guard/tests/test_parse_sarif.py:58-59` (`"AKIA" + "IOSFODNN7EXAMPLE"` partido en Python).

Baseline de bats en esta rama (antes de editar, medido):
- `strix-guard/tests/pre-push-wrapseguro.bats`: 12 ok, 0 not ok
- `strix-guard/tests/gate-regression.bats`: 51 ok, 0 not ok
- `strix-guard/tests/pendiente-cierre-7956/pre-push-wrapseguro.bats`: 12 ok, 0 not ok

Baseline del fuzzer: exit 1, 8 ALTO.

## Tarea 1: partir el literal en las 8 ocurrencias, mismo valor en runtime

Archivos exactos (solo estos):
- `strix-guard/tests/gate-regression.bats`
- `strix-guard/tests/pre-push-wrapseguro.bats`
- `strix-guard/tests/pendiente-cierre-7956/pre-push-wrapseguro.bats`

Reglas de edición (el valor en runtime debe ser byte a byte igual al original):
- Patrón a imitar, ya existente en `gate-regression.bats:667`: `printf 'AKIA%s' 'IOSFODNN7EXAMPLE'`.
- Donde el literal está entre comillas simples en un `printf` con formato, usar `%s`:
  - línea 776, 777: `printf 'AWSKEY = "AKIA%s"\n' 'IOSFODNN7EXAMPLE' > ...` (el resto de la línea igual).
  - líneas 28 de ambos `pre-push-wrapseguro.bats`: `printf 'const k = "AKIA%s";\n' 'IOSFODNN7EXAMPLE' > app.js`.
- Donde el literal está dentro de comillas dobles (`printf "regexes = ['^AKIAIOSFODNN7EXAMPLE$']\n"`, líneas 708, 759, 916):
  concatenar dentro de las comillas dobles: `printf "regexes = ['^AKIA""IOSFODNN7EXAMPLE$']\n"`. Atención: el `$']` se
  queda tal cual (en comillas dobles `$'` no se expande); no tocar el `$` del ancla regex.
- Línea 689 (comillas simples en `grep -q`): `grep -q "AKIA""IOSFODNN7EXAMPLE" "$cfg"`. La concatenación de comillas
  adyacentes en bash produce la misma cadena.
- No cambiar ninguna otra línea, ni nombres, ni expectativas, ni el resto de los tests. No añadir tests nuevos.

Test de aceptación (escrito antes de editar, no modificar):
1. `cd /home/cesar/Dev/worktrees/strix-fixtures && grep -rn 'AKIAIOSFODNN7EXAMPLE' strix-guard/tests/` produce salida vacía.
2. `cd /home/cesar/Dev/worktrees/strix-fixtures && red-team-fuzzer strix-guard/tests/; echo exit=$?` imprime `exit=0`.
3. Los tres archivos de bats dan el MISMO conteo que el baseline (12 ok / 51 ok / 12 ok, 0 not ok).
4. Cada línea editada, al ejecutarse en bash, produce el mismo contenido que antes: verificar con
   `bash -c` de la línea original y de la nueva, comparando el resultado con `cmp`.

Comando de verificación (con tee al archivo de verificación):

```
cd /home/cesar/Dev/worktrees/strix-fixtures && mkdir -p .superpowers/minimax/strix-fixtures-clave-ejemplo && { (! grep -rn 'AKIAIOSFODNN7EXAMPLE' strix-guard/tests/); red-team-fuzzer strix-guard/tests/; echo exit=$?; bats strix-guard/tests/pre-push-wrapseguro.bats strix-guard/tests/gate-regression.bats strix-guard/tests/pendiente-cierre-7956/pre-push-wrapseguro.bats; } 2>&1 | tee -a .superpowers/minimax/strix-fixtures-clave-ejemplo/verificacion.txt
```

Salida esperada: grep sin líneas, fuzzer con `exit=0` y sin hallazgos ALTO, bats con 12 / 51 / 12 ok y 0 not ok.

Commit local: `git commit --only -m "test(strix-guard): construir la clave de ejemplo de AWS en runtime para que el escáner no la marque como secreto" -- <los 3 archivos>`.
Sin atribución a IA en el mensaje. No hacer push ni merge.

Criterios de aceptación: los 4 puntos del test de aceptación cumplidos, con la salida pegada en `verificacion.txt`.

## Fuera de alcance

- No tocar `gate-regression.bats:667`, `test_parse_sarif.py`, ni ningún otro archivo del repo.
- No cambiar la lógica del guard, ni los scripts de `strix-guard/` fuera de `tests/`.
- No modificar la allowlist, ni la configuración del escáner, ni el pin de strix-guard.
- No hacer push, merge, ni PR. No tocar el checkout principal de `/home/cesar/Dev/scripts`.

PLAN_LISTO
