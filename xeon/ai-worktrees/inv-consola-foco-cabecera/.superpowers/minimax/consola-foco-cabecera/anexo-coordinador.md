# Anexo del coordinador — ronda 2 (tareas 5, 6 y 7)

- Las Tareas 1 a 4 del plan YA están hechas, commiteadas y publicadas (HEAD remoto 4c61bd0). NO las rehagas ni las vuelvas a verificar.
  Construye solo las Tareas 5, 6 y 7 («Diagnóstico de la ronda 2» en adelante), en ese orden.
- Entorno: el binario `rtk` no existe y un hook reescribe `git`, `ls`, `docker logs` y otros hacia él. Usa SIEMPRE rutas absolutas:
  `/usr/bin/git`, `/usr/bin/ls`, `/usr/bin/grep`, `/usr/bin/cat`, `/usr/bin/docker`. Si ves «rtk: orden no encontrada», repite con ruta absoluta.
- `npx` del anfitrión no está en el PATH por omisión: antes de cada `verificar.sh` que use Playwright exporta
  `export PATH="$HOME/.nvm/versions/node/v22.23.4/bin:$PATH"` en el mismo comando.
- Registra CADA verificación con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh consola-foco-cabecera <N|final> '<comando>'`,
  con el comando LITERAL del plan (la compuerta indexa por tarea + comando exacto). No uses `tee -a verificacion.txt` a mano.
- Las verificaciones van EN SERIE, una a la vez, en primer plano (nunca `&` ni en segundo plano). `carga-segura` puede esperar
  MUCHOS minutos por cupo (el equipo está cargado): espera con paciencia (timeout de 600000 ms y, si vence, vuelve a esperar al mismo
  proceso; no lances una segunda copia). PROHIBIDO exportar o tocar `CARGA_MAX_*`.
- El stack local ya está arriba en http://127.0.0.1:8043 (contenedores inv-d-consola e inv-d-consola-db), con los assets reconstruidos.
  No lo bajes ni lo recrees.
- Para la medición desechable y la copia desechable del spec de la Tarea 6 usa `DIR_SPECS=<directorio>` con
  `.superpowers/minimax/consola-foco-cabecera/pw.config.cjs` (el proyecto chromium lee los specs de `DIR_SPECS`), dentro de
  `.superpowers/minimax/consola-foco-cabecera/`, siempre por `~/bin/carga-segura inv-d --`. Deja la línea de evidencia en `construccion-3.log`
  (añade al final, no lo sobrescribas si existe) y borra las copias desechables al terminar.
- Commits: `/usr/bin/git commit --only -m "…" -- <ruta>`, mensaje en español, SIN ninguna atribución a IA (ni Co-Authored-By ni similares).
  No toques `.githooks`, `.github/`, archivos de entorno, ni el código de producción. No hagas push.
- No leas archivos de entorno (`.env*`, `entorno.lista`).
- Al terminar, cierra cualquier navegador de Playwright que haya quedado abierto (solo los tuyos: procesos `chrome-headless-shell` o
  `ms-playwright`; NO el Chrome de escritorio de /opt/google/chrome).
