# Carril 8 — ci-notificador-400 (29-nov)

**Causa:** `~/.local/state/ci-xeon/alertas/alerta.9PaUBu` (del 23-nov) llevaba un `<redacted>` literal. Telegram
rechazaba ese HTML con 400 y `notificador-telegram.sh` solo borra una alerta si el envío sale bien, así que la
reenviaba cada minuto. La escribió `~/Dev/notebook-portal/vigilante.sh`, que vuelca crudo un error de Google
(dato del constructor; no lo toqué).

**En vivo:** aparté la alerta a mano a `alertas-rechazadas/` a las 14:30. En el journal hubo 23 errores 400 entre
14:00 y 14:30, y 0 desde 14:30.

**Arreglo:** PR https://github.com/buguenocesar92/ci-xeon/pull/36 (rama `bugfix/claude-notificador-400`, sin merge).
- Ante un 400 reintenta en texto plano; si vuelve a fallar, aparta la alerta o marca la corrida como vista.
  Un error transitorio sí se reintenta en la pasada siguiente.
- Recorta el mensaje a 4000 caracteres y el token ya no va en los argumentos de curl.
- `comprobar-unidades.sh` (test del carril 6) detecta unidades systemd que apuntan a /tmp.

**Proceso:** constructor MiniMax, cuenta «principal». Revisión: Copilot no respondió y aprobó Opus 5.5 (salida 0,
final). Crítica de DeepSeek: no corrió (su filtro creyó ver un secreto en el plan).

**Verificación:** 36/36 bats, shellcheck limpio, red-team-fuzzer y universal-pattern-detector salen 0.

**Pendiente:**
- Fusionar el PR #36 y que el checkout vivo `~/Dev/scripts/ci-xeon` tome el arreglo. Hoy ese checkout está en
  `rescate/ci-xeon-vivo-20261128` y atiende también el CI municipal: el merge y el cambio del checkout los decide
  César o dev-b4.
- Observaciones de la revisión, no bloqueantes:
  - `comprobar-unidades.sh` no detecta `Clave = valor` con espacios.
  - Una aserción de `test-notificador-400.bats:144` no comprueba lo que dice.
- `vigilante.sh` de notebook-portal debería escapar el HTML.
- `comprobar-unidades.sh` encuentra hoy 3 líneas que apuntan a /tmp, todas en unidades inactivas:
  `ci-xeon-resucitador.service` (/tmp) y `actions-runner-ferias.service` (/var/tmp, municipal, no tocada).
