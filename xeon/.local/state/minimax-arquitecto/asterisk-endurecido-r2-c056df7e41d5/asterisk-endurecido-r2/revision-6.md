**Revisión ronda 6: asterisk-endurecido-r2 — sin cambios pendientes.** Revisé el diff completo desde 6c926b8b y lo comparé con el plan y con `verificacion.txt`.

- **Tarea 1 (IP de tailnet):** el test `p-ip` está en `infra/asterisk/tests/publicacion.bats:66`. Arma la IP en dos pasos para que el propio test no la contenga. Hay rojo registrado antes del reemplazo y verde después. Los grep `! git grep` de la IP salen 0 en todas las corridas finales, incluida la posterior al último commit (12877922). `shellcheck` sale 0.
- **Tarea 2 (workflow):** `.github/workflows/asterisk-imagen.yml` cumple cada restricción del plan:
  - Disparadores: solo `push` a `ci/asterisk-endurecido-r2` y `workflow_dispatch`.
  - Permisos y `concurrency`: solo `permissions: contents: read`, con el `concurrency` pedido.
  - Runner: un único job en `ubuntu-latest` con `timeout-minutes: 120`.
  - Checkout: fijado por SHA, con `persist-credentials: false`.
  - Build: `MAKE_JOBS=4`, sin push ni login a ningún registro.
  - Comprobaciones de la imagen: las cinco, cada una en su paso con `set -euo pipefail`.
  - Prueba de humo: su `env:` trae exactamente las variables del plan, sin `ASTERISK_TAILNET` ni `TRANSCRIBIR_LAB`.
  - Limpieza: con `if: always()`, `down -v --remove-orphans` y `rm -f infra/asterisk/.env`.
  - Nada prohibido: no aparece `secrets.`, `ghcr.io`, `upload-artifact`, `self-hosted`, `xeon` ni `carga-segura`.

  `ci-imagen.bats` cubre los 9 criterios y suma c10–c12 con `ci-imagen-estructura.py`, que valida la estructura y no solo cadenas. Hay rojo previo registrado para c1–c9 y para c10–c12, y después verde.
- **Tarea 3 (nombre de host):** el test `p-host` está en `publicacion.bats:75`, con rojo y verde registrados. El grep de `tail86[4]b6d|xeon-x99\.tail` sale 0, y `softphone-configuracion.cjs` imprime «UA creado».
- **Ítems de la revisión anterior:** quedan corregidos.
  - El `.gitignore` de la raíz ya no aparece en el diff (después del workflow viene directamente `infra/asterisk/.env.example`). Las exclusiones del `.env` y de `local/` viven en `infra/asterisk/.gitignore`, y el test `p-gitignore` lo comprueba.
  - Los tests estructurales cubren permisos, disparadores y variables prohibidas.
- **Alcance y seguridad:** no se tocan el dialplan, `extensions*.conf`, `local/` ni nada fuera de `infra/asterisk/` y del workflow. `.env.example` solo trae nombres de variables, sin valores. Los dos escáneres dan 0 ALTO y 0 MEDIO; los 4 hallazgos BAJO son métodos largos en código copiado, sin relevancia para este plan.
- **Verificación final:** la corrida posterior al último commit pasa entera. Los 98 bats sin Docker están en verde, igual que actionlint, los dos grep, shellcheck y los dos escáneres.

Sigue pendiente lo que el plan reserva al arquitecto: fundir los commits en uno, comprobar la historia completa con `git log -p`, hacer el push y seguir el run de Actions hasta que quede en verde. Los bats que usan Docker y la prueba de humo solo correrán en GitHub Actions; todavía no se han ejecutado.

VEREDICTO: APROBADO
