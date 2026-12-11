# Anexo del arquitecto para la ronda 2 (4-dic-2026)

La revisión 1 pide CAMBIOS por evidencia: faltan los conteos `42 failed, 21 passed` (rojo) y `71 passed` (verde).

Causa (del plan, no tuya): `pyproject.toml` ya trae `addopts = "-q"` y el comando del plan añade otro `-q`.
Con `-qq` pytest no imprime la línea de resumen. Repetir el mismo comando no la va a mostrar.

No cambies código, tests, docs ni commits. Solo ANEXA evidencia nueva con `verificar.sh` (nunca edites lo ya escrito),
con el mismo comando del plan pero SIN el `-q` propio (queda el de addopts, que sí imprime el resumen).
Corre estos tres comandos, literal, desde la raíz del worktree:

```bash
S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts

# Rojo: código previo al arreglo (c65e178 = solo los tests), en worktree desechable.
bash $S/verificar.sh lead-finder-telefono-sin-fuga-r2 1 --rojo 'W=$PWD; R=$(mktemp -d /home/cesar/ai-worktrees/_rojo-tel2.XXXX); trap "git -C $W worktree remove --force $R; rm -rf $R" EXIT; git worktree add -q --detach $R c65e178 && ln -s $W/.venv $R/.venv && cd $R && ~/bin/carga-segura lf-tel2-1c -- .venv/bin/python -m pytest -p no:cacheprovider -W ignore tests/test_phone_external_query_hardening.py -m "not e2e and not perf and not docker"'

# Verde: HEAD.
bash $S/verificar.sh lead-finder-telefono-sin-fuga-r2 1 '~/bin/carga-segura lf-tel2-1c -- .venv/bin/python -m pytest -p no:cacheprovider -W ignore tests/test_phone_external_query_hardening.py tests/test_phone_external_query.py -m "not e2e and not perf and not docker"'
```

Esperado: el rojo sale con exit=1 y su última línea dice `42 failed, 21 passed`, sin `ImportError` ni `ERROR`.
El verde sale con exit=0 y dice `71 passed`. Si los conteos no coinciden, NO corrijas nada: escribe los números
reales en `bloqueo.md` y detente. Al final `git status --porcelain` debe quedar vacío (verificacion.txt está ignorado)
y no debe quedar ningún worktree `_rojo-tel2`. Sin commits nuevos.
