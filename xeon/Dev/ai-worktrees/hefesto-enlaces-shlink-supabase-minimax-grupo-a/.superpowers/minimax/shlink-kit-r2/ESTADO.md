# ESTADO — shlink-kit-r2 (10-dic, s7 Opus)
- 5 rondas de crítica Opus agotadas (C, D, E, F, G). La 5.ª trajo objeciones mayores (inyección en la config de curl
  del servidor en modo SSH; borrado del caché real por el trap del ensayo; marca de volcado muerta; rojo no focal):
  corregidas en G1-G6 pero **sin crítica que las confirme** → NO sellado (no se fuerza seguridad ni borrado).
  Falta que César autorice una 6.ª ronda: `ARQ_CRITICOS=opus bash $S/claude-arquitecto.sh sellar shlink-kit-r2`.
- 10-dic (ronda 6 extra autorizada por César, Opus): 9 objeciones nuevas, varias mayores (claves literales en el script
  del ensayo, alcance de Docker sin autorizar para la limpieza y `compose run dbtools`, `--conservar` rechazado por la
  validación de D1, `kit.json` contradice el respaldo nuevo, host SSH impreso sin test). Aplicadas en «ronda 6» (H1-H9)
  y en `## Docker permitido`. **NO sellado** (no se fuerza seguridad ni el alcance de Docker): falta una 7.ª ronda.
- 10-dic (7.ª ronda autorizada por César, Opus): 6 objeciones; la I1 es MAYOR (el test de E10 pasaba con el borrador
  intacto) y la I5 cambia diseño (candado sin manejo de OSError; restore no auditaba el fallo). Aplicadas (I1-I6, ronda 7)
  pero **sin crítica que las confirme: BLOQUEADO, NO CONSTRUIR**. El trabajo sin commitear (backup.py, stubs/docker,
  ensayo_restauracion.sh, estado-coolify.sh, .gitleaks.toml) es el borrador que el plan adopta; intacto, con copia en
  /tmp/claude-1000/s/077576683779/scratchpad/r7/wip-shlink-kit-r2/. Sin `develop` en el remoto.
- 10-dic (8.ª ronda autorizada por César, Opus): 9 objeciones; J3 es de SEGURIDAD (subredes fijas en `crear_red` pueden
  tapar la LAN o la VPN del host) y J5, J6 y J7 son tests que no probaban lo que decían (clave con mayúscula, claves del
  ensayo fuera de D8, gitleaks con `skip`). Aplicadas (J1-J9, ronda 8) pero **sin crítica que las confirme: BLOQUEADO,
  NO CONSTRUIR**. Nombre en Coolify: `apps.tsv:26` = `enlaces` (registro de altas, no prueba del panel). Borrador sin
  commitear intacto.
