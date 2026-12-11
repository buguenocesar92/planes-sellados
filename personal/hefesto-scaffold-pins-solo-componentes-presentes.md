# hefesto-scaffold: pins-solo-componentes-presentes (#223), 4-dic

- **Problema:** `tools/security/check-toolchain-pins.sh` rompía «Política de workflows» en todo proyecto generado (portafolio-backend #1, 9 incumplimientos). Comparaba componentes del núcleo que el generador no copia.
- **Arreglo:**
  - compara solo los componentes presentes;
  - falla cerrado si a un componente presente le falta su archivo;
  - en el scaffold, por sus marcas o con `--scaffold`, todo componente ausente es FALLO;
  - la batería shell ahora corre en la CI mediante Pest.
- **Plan:** criticado por Codex en 5 rondas; agy no tenía sesión.
- **Construcción y revisión:**
  - Codex construyó 795572af. El r1 se detuvo porque el final sellado pedía actionlint, que la CI no corre (aviso SC2016 de ci.yml:168, que ya estaba).
  - El r2 rehízo la evidencia con un script determinista y Opus pidió CAMBIOS: tres criterios faltantes en la batería.
  - Codex construyó 9f252689 en el r3 y Opus dio APROBADO.
- **Confirmación:** Copilot sin cuota (402). Aplica la excepción de César hasta el 8-dic: si construyó Codex, basta Opus. El constructor es GPT.
- **Riesgo residual declarado:** supply-chain.yml corre sin `--scaffold`.
- **Estado:** head 2430cadf, FINAL-OK, behind_by=0, listo para fusionar.
- **Pendiente:** propagar el arreglo a portafolio-backend, en un carril aparte.
