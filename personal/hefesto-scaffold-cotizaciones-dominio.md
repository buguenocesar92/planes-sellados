# hefesto-scaffold — cotizaciones-dominio (2-dic)

- Rama local `feature/cotizaciones-dominio`, sobre `feature/nucleo-piezas-comunes-spec` @ d1fed650 de dev-a3. Esa base todavía no está publicada: son 32 commits de piezas comunes que no están en origin.
- Plan sellado 098f6018, con las 14 objeciones de la crítica de Opus incorporadas.
- Tareas 1 a 6:
  - esqueleto y migraciones 0001–0005;
  - totales en enteros detrás de un puerto (Adapter);
  - máquina de estados;
  - reglas del borrador;
  - seguimientos;
  - importación del MVP sin escribir en la base.
- Construcción: MiniMax hizo las Tareas 1 a 6 hasta que llegó al tope del plan (2056). Sonnet terminó la verificación final y las rondas de corrección.
- Revisiones:
  - r1 (Codex): CAMBIOS. No se validaba `date`, había un `trim` en los topes y faltaba git status.
  - r2 (Codex): CAMBIOS. Se descartaban en silencio elementos que no eran arreglos y faltaban los escáneres posteriores.
  - r3 (Gemini, porque Codex se quedó sin cuota): APROBADO-PROVISIONAL.
  - Confirmó Claude Opus (r4).
- Sin docker: Pest en SQLite en memoria, con los archivos de cada tarea. La suite completa y MariaDB/Postgres quedan para el CI del PR.
- Pendiente: publicar cuando piezas comunes esté en origin. El PR y la evidencia final con `gh pr checks` van con el comando estricto.
