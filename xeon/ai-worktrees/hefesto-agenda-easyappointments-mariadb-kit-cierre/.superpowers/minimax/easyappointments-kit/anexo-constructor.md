# Anexo del constructor

- El intento de sellado con `claude-arquitecto.sh sellar easyappointments-kit`
  terminó con código 1 porque ningún crítico respondió; el plan ya conserva el
  motivo del sellado sin crítica externa (`ARQ_CRITICA_PLAN=0`). No se editó el
  estado protegido de `~/.local/state/minimax-arquitecto/`.
- No se ejecutó `scripts/ensayo_restauracion.sh`: las reglas obligatorias del
  encargo prohíben Docker/Podman. La suite con stubs y la verificación estática
  sí se ejecutaron.
