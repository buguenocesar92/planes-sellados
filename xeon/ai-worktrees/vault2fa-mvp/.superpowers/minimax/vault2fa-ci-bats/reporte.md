
## Script de mutación (tarea 1)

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
