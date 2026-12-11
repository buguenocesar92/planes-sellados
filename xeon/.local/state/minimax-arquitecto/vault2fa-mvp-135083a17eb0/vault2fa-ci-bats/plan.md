# Plan · hefesto-vault-onedrive-api-2fa-v3 · la CI llama a bats en el mismo paso que lo pone en el PATH (`vault2fa-ci-bats`)

Repo: `/home/cesar/ai-worktrees/vault2fa-mvp`, rama `feature/minimax-vault2fa-mvp` (HEAD `3cf4b5b`, igual a
`origin/feature/minimax-vault2fa-mvp`), cabeza de la PR #1 de `Hefesto-spa/hefesto-vault-onedrive-api-2fa-v3` hacia
`develop`. Arquitecto: Claude Opus (10-dic). Constructor: Sonnet headless. Zona sensible: CI.

## Datos de cliente: no

## Diagnóstico

1. La CI de la PR #1 (run `48636666255`, job «Suite real, bats, shellcheck y secretos») cae en el paso
   «bats 1.13.0 (commit fijado)» con `line 7: bats: command not found` y `exit code 127`, justo después de
   `Installed Bats to /home/runner/work/_temp/bats/bin/bats`. Causa, `.github/workflows/ci.yml:50-51`: el paso escribe
   `"$RUNNER_TEMP/bats/bin"` en `$GITHUB_PATH` (`:50`) y en la línea siguiente (`:51`) llama a `bats --version` por su
   nombre. `GITHUB_PATH` solo rige desde el **paso siguiente**; dentro del mismo paso el `PATH` no cambia.
2. Por esa caída nunca corrieron en GitHub los pasos `npm run test`, `test:bats`, `lint:shell` y `secretos`
   (`ci.yml:64-74`). Medido hoy en local sobre `3cf4b5b`: los cuatro salen 0 (91 tests unittest, 15 bats, sin `skip`).
3. bats ya está fijado: clon de la etiqueta `v1.13.0` y `test "$(git … rev-parse HEAD)" = "3bca150e…"` (`ci.yml:46-48`);
   el run lo confirma (`Note: switching to '3bca150ec86275d6d9d5a4fd7d48ab8b6c6f3d87'`). `tests/test_ci.py:17` y `:64`
   exigen ese sha. Se conserva tal cual.
4. `tests/test_ci.py` (candado de la CI, `unittest`, lo corre `npm run test`) no tiene ninguna prueba sobre el uso de
   `$GITHUB_PATH`: por eso el defecto pasó. → Tarea 1.
5. `actionlint` 1.7.7 (`~/.local/bin`) sale 0 sobre el `ci.yml` actual: no detecta este caso. Se usa solo como
   control de sintaxis, con `taskset -c 0-1` (se cuelga con todos los núcleos del Xeon).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Una línea de YAML y un test.

## Reglas para el constructor

- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Toda verificación con
  `env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-ci-bats <N|final> [--rojo] '<comando>'`.
- TDD: primero el test, luego el `--rojo` (sale 0 = el comando falló), luego el cambio y el verde.
- Commit: `git -C /home/cesar/ai-worktrees/vault2fa-mvp commit --only -m "<mensaje literal>" -- <rutas>`. Sin
  `Co-Authored-By` ni atribución a IA.
- Prohibido: `--no-verify`, `*_OMITIR`, Docker, reset duro, force-push, borrar ramas o worktrees, editar
  `verificacion.txt`, `plan.md` o `critica-plan.md`, push/PR/merge, `gh`. No tocar archivos que no nombre la tarea.
- Si algo no sale como dice el plan o un hook bloquea: parar y escribir
  `.superpowers/minimax/vault2fa-ci-bats/bloqueo.md` con el comando y la salida.

## Tarea 1: bats se llama por su ruta absoluta en el paso que lo instala, y un test lo exige

**Pasos**
1. `tests/test_ci.py`: dentro de la clase `CandadoDeLaCi`, justo antes de `def test_no_hay_repos_de_otra_cuenta`,
   añadir estos dos métodos. El bloque ya trae la sangría final (`def` a 4 espacios, cuerpo a 8): pegarlo **sin
   quitar ni añadir espacios**, seguido de una línea en blanco.
```python
    def test_el_paso_de_bats_no_llama_a_bats_por_nombre_tras_github_path(self):
        # $GITHUB_PATH solo rige desde el paso SIGUIENTE: en el paso que agrega
        # el directorio de bats, llamar a `bats` por su nombre cae con 127 en
        # GitHub (paso con `bats --version`). Se exige la ruta absoluta.
        encontrados = 0
        for paso in re.split(r'(?m)^\s+- (?=name:|uses:|run:)', self.ci):
            lineas = paso.splitlines()
            for i, linea in enumerate(lineas):
                m = re.search(r'echo\s+"?([^"\s]+)"?\s*>>\s*"?\$GITHUB_PATH"?', linea)
                if not m or not m.group(1).endswith('/bats/bin'):
                    continue
                encontrados += 1
                # Todo el bloque run: del paso (incluida la linea run:), antes o despues del echo: el PATH
                # de este paso no incluye nunca ese directorio.
                inicio_run = next(j for j, l in enumerate(lineas) if l.strip().startswith('run:'))
                for posterior in lineas[inicio_run:]:
                    self.assertNotRegex(
                        posterior, r'(?<![\w/.$-])bats(?![\w-])',
                        f'ci.yml llama a bats por su nombre en el paso que agrega '
                        f'{m.group(1)} a $GITHUB_PATH: {posterior.strip()}')
        self.assertGreater(encontrados, 0,
                           'ci.yml ya no agrega bats a $GITHUB_PATH: el candado no comprueba nada')

    def test_bats_se_comprueba_por_ruta_absoluta(self):
        # La ruta llamada tiene que ser la del prefijo donde install.sh lo deja.
        m = re.search(r'install\.sh"?\s+"([^"]+)"', self.ci)
        self.assertIsNotNone(m, 'ci.yml ya no instala bats con install.sh <prefijo>')
        self.assertRegex(
            self.ci, r'(?m)^\s+' + re.escape(f'"{m.group(1)}/bin/bats" --version') + r'\s*$',
            f'ci.yml no comprueba bats en el prefijo donde lo instala ({m.group(1)})')
```
2. `.github/workflows/ci.yml:51`: `          bats --version` pasa a ser `          "$RUNNER_TEMP/bats/bin/bats" --version`.
   Nada más cambia en el archivo (el clon de la etiqueta, la comprobación del sha y la línea de `$GITHUB_PATH` se
   conservan: los pasos siguientes usan `bats` por nombre vía `npm run test:bats`, y ahí sí rige).

**Tests de aceptación**
- Rojo: con los dos métodos nuevos y el `ci.yml` sin cambiar, `python3 -m unittest tests.test_ci` termina con la
  línea exacta `FAILED (failures=2)` (fallan los dos métodos nuevos; un `errors=` por pegar mal el bloque **no** vale
  como rojo).
- Verde: tras el cambio de `ci.yml`, `python3 -m unittest tests.test_ci` sale 0, `ruff check tests/test_ci.py` sale 0, `npm run test` sale 0 sin `skipped`
  en la salida, y `actionlint` sale 0.
- Mutación (no se commitea): en una copia del repo, devolver la línea 51 a `bats --version`; el primer test nuevo
  tiene que caer por aserción. Script `/home/cesar/.cache/vault2fa-ci-bats/mutacion.sh`, literal:
  ```bash
  #!/usr/bin/env bash
  # Con bats llamado por su nombre tras escribir en GITHUB_PATH, el candado tiene que caer.
  set -uo pipefail
  REPO=/home/cesar/ai-worktrees/vault2fa-mvp
  t="$(mktemp -d)"; trap 'rm -rf "$t"' EXIT
  mkdir -p "$t/r"
  cp -r "$REPO/.github" "$REPO/tests" "$REPO/package.json" "$t/r/"
  sed -i 's|^          "\$RUNNER_TEMP/bats/bin/bats" --version$|          bats --version|' "$t/r/.github/workflows/ci.yml"
  grep -qx '          bats --version' "$t/r/.github/workflows/ci.yml" || { echo "la mutacion no se aplico"; exit 2; }
  out="$(env -C "$t/r" python3 -m unittest tests.test_ci.CandadoDeLaCi.test_el_paso_de_bats_no_llama_a_bats_por_nombre_tras_github_path 2>&1)"
  printf '%s\n' "$out"
  grep -q '^FAIL: test_el_paso_de_bats_no_llama_a_bats_por_nombre_tras_github_path' <<<"$out" && grep -qx 'FAILED (failures=1)' <<<"$out"
  ```
  Sale 0 solo si el test cae por aserción con la mutación.
  Orden: (a) crear `/home/cesar/.cache/vault2fa-ci-bats/` y el script; (b) commit de la tarea; (c) correr el
  `verificar.sh … 1 'bash …/mutacion.sh'`; (d) copiar el script a `.superpowers/minimax/vault2fa-ci-bats/reporte.md`;
  (e) `rm -r /home/cesar/.cache/vault2fa-ci-bats`. Si el arnés rechaza (e), se anota en `reporte.md` y se sigue.

**Verificación** (todas desde la raíz del repo; `tests.test_ci` es relativo a ella)
```bash
env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-ci-bats 1 --rojo 'bash -c "python3 -m unittest tests.test_ci 2>&1 | tee /dev/stderr | grep -qx \"FAILED (failures=2)\" && exit 1; exit 0"'
env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-ci-bats 1 'python3 -m unittest -v tests.test_ci'
env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-ci-bats 1 'ruff check tests/test_ci.py'
env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-ci-bats 1 'bash -c "set -o pipefail; npm run -s test 2>&1 | tee /dev/stderr | { ! grep -q skipped; }"'
env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-ci-bats 1 'timeout 120 taskset -c 0-1 actionlint .github/workflows/ci.yml .github/workflows/desplegar.yml'
# después del commit de la tarea:
env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-ci-bats 1 'bash /home/cesar/.cache/vault2fa-ci-bats/mutacion.sh'
```
(El rojo sale 1, que `--rojo` acepta, **solo** si la salida trae `FAILED (failures=2)`; con cualquier otro resultado
sale 0 y `--rojo` lo rechaza.)

**Commit:** `fix(ci): bats se comprueba por su ruta absoluta; GITHUB_PATH solo rige desde el paso siguiente` — rutas:
`.github/workflows/ci.yml`, `tests/test_ci.py`.

## Tarea final

```bash
env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-ci-bats final 'npm run -s test'
env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-ci-bats final 'npm run -s test:bats'
env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-ci-bats final 'npm run -s lint:shell'
env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-ci-bats final 'npm run -s secretos'
env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-ci-bats final 'red-team-fuzzer .'
env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-ci-bats final 'universal-pattern-detector --with-semgrep .'
env -C /home/cesar/ai-worktrees/vault2fa-mvp bash $S/verificar.sh vault2fa-ci-bats final 'bash -c "test -z \"\$(git status --porcelain --untracked-files=no)\""'
```
Esperado: todos 0. La prueba de que la CI queda verde en GitHub la hace el coordinador tras el push (`gh pr checks 1
--watch`), fuera del constructor.

## Fuera de alcance

- Cambiar cómo se instala o se fija bats (etiqueta + sha `3bca150e…`), shellcheck o gitleaks.
- `desplegar.yml` (solo se pasa por `actionlint`).
- Cualquier fallo de la CI que aparezca **después** del paso de bats (pasos que nunca corrieron en GitHub): si sale,
  el coordinador lo reporta y abre otro slug.
- Push, PR y merge (los hace el coordinador; la PR #1 toca CI: sin merge).

PLAN_LISTO
