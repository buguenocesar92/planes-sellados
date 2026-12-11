# Anexo del coordinador (manda sobre el prompt genérico)

- `verificacion.txt` se escribe SOLO con `bash $HOME/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh githooks-regla-tags <N|final> [--rojo] '<comando>'`,
  con el comando LITERAL del plan. Nunca `tee`, nunca editarlo a mano.
- Respeta la sección «Restricciones del constructor» del plan: sin docker ni `make test/up/init`, sin leer entorno ni
  credenciales de otros, motor de pruebas fijo (bats + shellcheck).
- No cambies `CARGA_MAX_*` ni ninguna variable de carga-segura.
- Commits con `git -c core.fsmonitor=false commit --only -- <rutas>`, mensaje en español, sin atribución a IA.
