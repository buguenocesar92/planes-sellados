# Crítica Codex 1 de islas-aislamiento-vivo-r2 (2026-12-04 02:14, codex exec read-only; excepción Brain 4-dic: agy sin sesión)

1. `.superpowers/minimax/islas-aislamiento-vivo-r2/plan.md:18-20,202` — `construir-b.py` exige un `plan.md` sellado en el estado externo, pero actualmente no existe ningún estado `islas-aislamiento-vivo-r2`; terminará antes del bloque 0. Corrección exacta: ejecutar antes del constructor `bash /home/cesar/ai-worktrees/_planes/infra-dev78/sellar-r2.sh infra-contabo-islas-aislamiento-vivo islas-aislamiento-vivo-r2 64ef79d`.

2. `.superpowers/minimax/islas-aislamiento-vivo-r2/plan.md:203,239-251` — el plan afirma que no hay bloques `codigo` y que las tres ediciones las hace Python, pero la Tarea 2 modifica código con `cat >>`; además, al reanudar desde ese bloque duplica el test. Corrección exacta: reemplazar ese `cat >> ... <<'FIN'` por un `python3` que compruebe que el marcador no existe y escriba el literal una sola vez:

```bash
python3 - <<'PY'
p = "tests/islas-aislamiento.bats"
t = open(p, encoding="utf-8").read()
if '@test "prueba en contenedor: la imagen se busca con image inspect y el pull deja ver su stderr"' in t:
    raise SystemExit(p + ": el test está repetido")
nuevo = """
@test "prueba en contenedor: la imagen se busca con image inspect y el pull deja ver su stderr" {
  # Una imagen bajada por tag@digest queda sin tag: el listado por referencia no la encuentra (CI del PR #74).
  local f="$RAIZ/tests/islas-aislamiento-vivo-docker.bats"
  run grep -nF 'images -q' "$f"
  [ "$status" -eq 1 ]
  grep -qF 'image inspect "$IMAGEN" > /dev/null 2>&1 ||' "$f"
  run grep -nE 'docker pull .*2>' "$f"
  [ "$status" -eq 1 ]
}
"""
open(p, "w", encoding="utf-8").write(t + nuevo)
PY
```

VEREDICTO: OBJECIONES