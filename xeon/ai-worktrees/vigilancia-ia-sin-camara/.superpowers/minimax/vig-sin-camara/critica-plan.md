Contrasté el plan con el código y no encontré nada que lo bloquee: el implementador puede ejecutarlo tal como está.

**Lo que comprobé:**
- **Diagnóstico.** Las referencias del plan coinciden con el código:
  - En `docker-compose.yml:4-5`, mediamtx exige el dispositivo de vídeo en `devices:`.
  - En `deploy/vigilancia-ia.service:8-9,13`, la unidad reintenta cada 30 s (`Restart=on-failure`, `RestartSec=30s`) y el arranque es `docker compose up -d`.
  - El comentario sobre el healthcheck del detector está en `docker-compose.yml:57`.
  - En `scripts/cd.sh:66,121` el CD levanta el stack completo, así que fallaría igual sin cámara.
- **Script de referencia.** El parseo que copia de `scripts/esperar-tailscale.sh:42-45` y el manejo de argumentos de `:9-35` existen como dice el plan.
- **Tests.** Al final de `tests/test_infra.py` (líneas 419-514) hay 8 tests nuevos. Sumados a los 35 previos dan los 43 que espera la verificación 1.
- **El código del plan cumple los 8 tests:**
  - Con `/dev/null` levanta todo el stack, porque es un dispositivo de caracteres.
  - Una ruta vacía, relativa (`null`) o que no existe levanta solo el detector.
  - Gracias a `env -u VIDEO_DEVICE`, el `docker` falso registra `VD=sin`.
  - Un argumento desconocido o `--env-file` sin ruta salen con código 2.
  - Con `exec` se propaga el error de `docker`.
  - Las comillas y el CRLF se aceptan.
  - El mensaje «Cámara local ausente» contiene «cámara» en minúsculas, que es lo que busca el test.
- **Unidad.** El test de `:459-464` coincide exactamente con la línea nueva de `ExecStart=` y con `ExecStop`/`Restart` sin cambios. El test del instalador sigue pasando, porque solo compara la copia con el original.
- **CI.** `.github/workflows/ci.yml:37,45` instala `shellcheck-py==0.11.0.1` y corre `shellcheck scripts/*.sh`, como dice la verificación 2. El bit de ejecución lo cubren `git add --chmod=+x` y la verificación 3. Hacer `git add` antes de `git commit --only` también hace falta para que git acepte el archivo nuevo.
- **README.** El párrafo que sirve de ancla («…registra el motivo en el journal.») existe en `README.md:29-30`. Los textos que buscan los tests («ACL de Tailscale», «docker-proxy») no se tocan.
- **Seguridad.** No hay `source` del `.env`, la ruta va entre comillas en `grep`, no se imprime ningún valor y la ruta de `--env-file` la fija la unidad, no un cliente. Docker queda limitado a `config`.

**Detalles menores que no bloquean:**
1. En `plan.md:51-52` dice que `PROJECT_DIR="$SCRIPT_DIR/.."` es «igual que `scripts/esperar-tailscale.sh:4-5`». En realidad ese script no define `PROJECT_DIR`: solo `ENV_FILE="$SCRIPT_DIR/../.env"` (línea 5). La única línea idéntica es la de `SCRIPT_DIR` (línea 4); el código que pide el plan sigue siendo válido.
2. Hay casos parecidos que el plan no cubre, y quedan como pendientes para otro arreglo:
   - **`/dev/snd`:** también está en `devices:` (`docker-compose.yml:6`) y provocaría el mismo bucle si faltara. Es poco probable, porque el equipo tiene la tarjeta de sonido PCH.
   - **Cambio de nombre de la cámara:** si al reconectarla aparece como `/dev/video1`, el servicio quedaría sin cámara y solo lo avisaría en el journal.

CRITICA: SIN_OBJECIONES
