# Plan ci3: el job deploy instala shellcheck en la VM

## Diagnóstico

- Run 45063868657 (develop, `c56fa46`) falló solo en el job `deploy`, paso `pytest`:
  `FAILED tests/test_v2_smoke.py::test_es_ejecutable_y_pasa_shellcheck - FileNotFoundError: ... 'shellcheck'`.
- `deploy/tests/test_v2_smoke.py` ejecuta `shellcheck`; la imagen de las VMs del Xeon no lo trae.
- `.github/workflows/ci.yml:128-132` (job `scripts`) ya lo resuelve: instala `bats shellcheck` con apt si faltan.
  El job `deploy` (`.github/workflows/ci.yml:71-96`) no tiene ese paso.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un paso de instalación en un workflow.

## Tarea 1

Archivos: `.github/workflows/ci.yml`, `scripts/tests/ci_workflow.bats`.

Cambio exacto: en el job `deploy`, insertar justo antes del paso `- name: Dependencias` (línea 87) este paso,
con la misma indentación que los demás pasos del job:

```yaml
      - name: shellcheck
        run: |
          if ! command -v shellcheck >/dev/null 2>&1; then
            sudo apt-get update -qq
            sudo apt-get install -y -qq --no-install-recommends shellcheck
          fi
```

Test nuevo al final de `scripts/tests/ci_workflow.bats` (no se toca ningún otro test):

```bash
@test "el job deploy instala shellcheck antes de pytest" {
  bloque="$(sed -n '/^  deploy:$/,/^  [a-z][a-z0-9_-]*:$/p' "$WF")"
  grep -qF 'sudo apt-get install -y -qq --no-install-recommends shellcheck' <<<"$bloque"
  linea_sc="$(grep -nF -- '- name: shellcheck' <<<"$bloque" | head -1 | cut -d: -f1)"
  linea_py="$(grep -nF -- '- name: pytest' <<<"$bloque" | head -1 | cut -d: -f1)"
  [ -n "$linea_sc" ] && [ -n "$linea_py" ] && [ "$linea_sc" -lt "$linea_py" ]
}
```

Verificación:
- Rojo: `bash $S/verificar.sh ci3 1 --rojo 'bats scripts/tests/ci_workflow.bats'` (antes del cambio).
- Verde: `bash $S/verificar.sh ci3 1 'bats scripts/tests && actionlint .github/workflows/ci.yml && shellcheck scripts/*.sh'`.

Criterios: el test nuevo pasa; el resto de la suite bats sigue verde; actionlint limpio.

## Verificación final

- `bash $S/verificar.sh ci3 final 'bats scripts/tests && actionlint .github/workflows/ci.yml'`
- `bash $S/verificar.sh ci3 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh ci3 final 'universal-pattern-detector --with-semgrep .'`

Commit: `git commit --only -- .github/workflows/ci.yml scripts/tests/ci_workflow.bats`, mensaje en español con el
porqué, sin ninguna atribución a IA.

## Fuera de alcance

- Cambiar `deploy/tests` o la imagen de las VMs.

PLAN_LISTO
