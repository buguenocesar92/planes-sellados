# Reporte — asterisk-endurecido-r2 (constructor)

Rama `ci/asterisk-endurecido-r2`, worktree `/home/cesar/ai-worktrees/asterisk-endurecido-r2`.
Plan: `.superpowers/minimax/asterisk-endurecido-r2/plan.md` (sellado). Sin push: el push lo hace
el arquitecto, después de la revisión.

## Qué se hizo

**Tarea 1 — la IP de tailnet del Xeon sale del árbol.** Las 15 apariciones literales de
`100.88.136.51` (las que el plan lista) quedaron en `100.64.0.10`, la IP de ejemplo que el propio
`README.md` ya declaraba. Se reescribieron los comentarios que la presentaban como «la IP del
Xeon» para que digan dónde va el valor real (`.env` cuando es variable por omisión; el archivo
mismo cuando el valor es literal, como en el override de compose). Test nuevo en
`tests/publicacion.bats` (`p-ip`): falla si algún archivo versionado vuelve a traer la IP
(`git grep` sobre todo el árbol, `:(top)`).

Commit `d245260c`.

**Tarea 2 — workflow solo-CI.** `.github/workflows/asterisk-imagen.yml`: disparo solo en `push` a
`ci/asterisk-endurecido-r2` y `workflow_dispatch`; `permissions: contents: read`; `concurrency`
por ref con cancelación; un solo job `imagen` en `ubuntu-latest` con `timeout-minutes: 120`;
checkout con SHA fijo y `persist-credentials: false`; bats; build sin publicar; cinco
comprobaciones de la imagen en pasos propios (`set -euo pipefail`); prueba de humo con la red, los
puertos y los certificados del runner; limpieza con `if: always()`. Test nuevo
`tests/ci-imagen.bats` (9 casos: existe, runner, permisos y prohibiciones, disparadores, SHA de
40 hex, limpieza, entorno del humo, cupos, `actionlint`).

Commit `b51e0877`.

**Tarea 3 — el nombre de host de la tailnet también sale.** Las 13 apariciones literales de
`xeon-x99.tail864b6d.ts.net` quedaron en `laboratorio.tailnet.example`, en reemplazo exacto, en
`README.md` (los pasos para César y la nota de «quitar el aviso del navegador»), en
`scripts/certificado-lab.sh` (`DOMINIO` y su encabezado), en `scripts/registro-wss-prueba.py` y
`scripts/llamada-wss-prueba.py` (el dominio por omisión y el ejemplo de uso), en `softphone/app.js`
(`SERVIDOR_WSS` y `DOMINIO`), en la CSP de `softphone/index.html` y en las expectativas de
`tests/softphone.bats`, `tests/webrtc.bats` (el SAN del certificado) y
`tests/softphone-configuracion.cjs`. Los comentarios que presentaban ese nombre como el del Xeon
dicen ahora «nombre de ejemplo; el laboratorio real lo fija en su copia local». Test nuevo en
`tests/publicacion.bats` (`p-host`): falla si algún archivo versionado vuelve a traer el id de la
tailnet.

Commit `2f5f69ff`.

## Evidencia

Todo está en `verificacion.txt` (23 bloques, 23 pares inicio/fin; 20 en verde y 3 en rojo, que son
los tres tests rojos del TDD: `p-ip`, `ci-imagen` y `p-host`). Lo highlights:

- `bats` de los 8 archivos sin Docker + `ci-imagen.bats`: **94 pruebas en verde** (tarea 3 y final).
- `! git grep -nE "100\.88\.136\.51"`: sin salida (tarea 1 y final).
- `! git grep -nE "tail86[4]b6d|xeon-x99\.tail"`: sin salida (tarea 3 y final).
- `node infra/asterisk/tests/softphone-configuracion.cjs`: «UA creado».
- `shellcheck -S error` sobre `entrypoint.sh`, `validar-publicacion.sh`, `certificado-lab.sh` y
  `humo.sh`: sin salida.
- `actionlint .github/workflows/asterisk-imagen.yml`: salida 0.
- `red-team-fuzzer .`: 0 ALTO, 0 MEDIO (67 archivos del diff contra `6c926b8b6ba1`).
- `universal-pattern-detector --with-semgrep .`: 0 ALTO, 0 MEDIO, 4 BAJO (ver abajo).

Los 4 BAJO son métodos extensos y una lista larga de parámetros en código **traído con la copia del
árbol** (`scripts/llamada-wss-prueba.py`, `scripts/registro-wss-prueba.py`, `softphone/app.js`):
ya estaban antes de esta tarea, la Tarea 3 no toca ninguno de esos métodos y el plan no los pide.
Quedan fuera de alcance.

## Residuales para el arquitecto

1. **La historia de la rama todavía contiene los dos identificadores.** `git log -p
   origin/develop..HEAD | grep -cE '100\.88\.136\.51'` da **58** y
   `grep -cE 'tail864b6d'` da **43**: todas vienen del commit de copia `deb46716`. El squash que
   pide el plan es lo que las borra; hasta entonces la rama no se puede publicar.

2. **El commit a reescribir es `deb46716`, no `819aa355`.** El plan habla de `819aa355` (el commit
   original en `feature/telefonia-1511-asterisk-endurecido`); en esta rama la copia del árbol
   quedó en `deb46716`. El `git reset --soft` del paso 3.1 del plan tiene que ir sobre `deb46716` +
   `d245260c` + `b51e0877` + `2f5f69ff`.

3. **El commit de la IP no es arrastrable a la rama viva tal cual.** En la rama real, `IP_LAB`
   (`certificado-lab.sh`), `IP_ANUNCIADA` (`entrypoint.sh`), la lista de `validar-publicacion.sh` y
   los puertos del override de compose tienen que seguir siendo la IP de la máquina: el plan
   dice que el laboratorio no usa esta rama, pero un cherry-pick ciego dejaría el laboratorio
   publicando en `100.64.0.10`. Lo mismo con `DOMINIO` (Tarea 3): en la rama real tiene que
   seguir siendo el nombre que pide `tailscale cert`. Si se quiere llevar estos commits a la
   rama real, ese cherry-pick necesita su propia variante.

4. **Los nombres de archivo `xeon.crt`/`xeon.key` siguen en el árbol** (`certificado-lab.sh`,
   `clave-anexo-web.py`, `humo.sh` y varios bats). No son el hostname de la tailnet y el plan
   pide solo el reemplazo exacto de ese nombre; renombrarlos tocaría toda la cadena de montaje
   del certificado (compose, `.env`, `TLS_CERT_FILE`) sin que el plan lo pida. Queda dicho por si
   la condición de Brain era «nada que nombre la máquina», y no solo «nada que la ubique».

5. **Residual de IPs de tailnet**: en los archivos versionados no queda ninguna IP de
   `100.64.0.0/10` salvo `100.64.0.10` y `100.64.0.0` (límite de rango, en `tests/humo.sh`). Los
   límites de rango de `tests/hook.bats` (`100.1.2.3`, `100.63.255.255`, `100.128.0.1`) siguen
   donde estaban.

6. **Lo que GitHub Actions tiene que probar** (no se puede probar desde acá, sin Docker por
   prohibición del plan): el build de la imagen, las cinco comprobaciones, el humo completo y los
   bats que usan Docker (`infra`, `dialplan`, `webrtc`).
