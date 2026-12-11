# Crítica Codex 1 de registro-tls-r6 (2026-12-04 06:29, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)

Hay una objeción: dos suites de la Tarea 1 usan el Docker real del Xeon, pero el plan no tiene la sección `## Docker permitido` y además dice «Docker no».

Lo demás está bien:
- **Comandos:** los de `verificar.sh` del guion (líneas 68, 71, 73, 78, 81 y 84) son idénticos a los del cuerpo (37, 39, 41, 45, 46 y 47). El `tail … grep 'exit=0'` coincide con la línea `### VERIFICAR fin … exit=N` que escribe `verificar.sh`.
- **Repo:** existen los 12 `.bats`, los objetivos del Makefile (líneas 61, 203, 231, 236, 304, 307 y 310) y el `.PHONY` con los cuatro carriles (48-51). `islas/portal.yml` tiene las tres claves dentro de `env` (38, 41 y 42), antes de `secretos_archivos:` (45).
- **Árbol:** r6 no escribe en el repo. `make hooks` solo toca la config de git, y la evidencia queda en `.superpowers`, que las comprobaciones de árbol limpio excluyen.
- **Secretos y servidores:** no hay fugas ni contacto con servidores reales; el final remoto con `gh` queda fuera del guion.

No pude confirmar con git que existan los commits `6e8e840`, `cddb36a`, `e43779e` y `debdf70`, porque el hook bloqueó Bash. Si alguno no existe, la Tarea 0 lo detecta en la línea 63 y se detiene.

1. **plan.md:71 (y su gemelo en :39), contradice :93 «Docker no».** La suite de la Tarea 1 incluye `tests/islas.bats` y `tests/portal-tunel-compose.bats`, que llaman a Docker de verdad cuando está instalado:
   - `tests/islas.bats:1249-1260` y `:1328-1409` hacen `docker run --rm --network none` con `caddy:2.11.4-alpine` si la imagen está en el equipo.
   - `tests/portal-tunel-compose.bats:41-44` y `:195-202` hacen `docker compose config` y `docker run`.

   Con `PATH=/usr/bin:$PATH`, el `docker` del sistema queda visible, así que el ejecutor usaría el daemon local sin autorización en el plan.

   **Corrección (elegir una):**
   - (a) Añadir antes de `## Fuera de alcance` la sección `## Docker permitido`, acotada a lectura y ejecución local: `docker compose config`, `docker image inspect` y `docker run --rm --network none` sobre imágenes ya presentes, sin `pull`, `build` ni contenedores persistentes. Lo usan solo `tests/islas.bats` y `tests/portal-tunel-compose.bats` en la Tarea 1. Luego cambiar :93 de «Docker no» a «Docker solo lo de `## Docker permitido`».
   - (b) Quitar `tests/islas.bats` y `tests/portal-tunel-compose.bats` de las líneas :39 y :71, con el mismo texto en ambas, y correrlos aparte con un `PATH` donde `docker` no exista, para que esos tests se salten. Esta opción deja sin cubrir las pruebas de Caddy y compose de la resolución en `islas/portal.yml`.

VEREDICTO: OBJECIONES
