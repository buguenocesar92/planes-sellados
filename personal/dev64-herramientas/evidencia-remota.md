# Evidencia remota (coordinación, 2-dic; forma validada por dev-74): comandos literales

Verde y final (HEAD empujado antes):

    bash $S/verificar.sh <slug> <N|final> 'gh pr checks __PR__ -R buguenocesar92/__REPO__ --watch --interval 300 && test "$(gh pr view __PR__ -R buguenocesar92/__REPO__ --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks __PR__ -R buguenocesar92/__REPO__ --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'

Rojo:

    bash $S/verificar.sh <slug> <N> --rojo 'gh pr checks __PR__ -R buguenocesar92/__REPO__ --watch --interval 300'

Reglas del orquestador:
- Justo después del push, «no checks reported» sale distinto de 0: esperar a que aparezcan los checks antes de correr
  verificar.sh. Ese mensaje NO vale como rojo, ni un check pendiente: el rojo es solo con checks registrados y terminados.
- La compuerta aún no comprueba sha ni cancelados: el verde lo hace dentro del comando.
