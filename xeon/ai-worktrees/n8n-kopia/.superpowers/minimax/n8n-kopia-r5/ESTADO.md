# ESTADO — n8n-kopia-r5 (10-dic, carril c10d, Opus)

- Crítica Opus 3 rondas (11, 9 y 5 objeciones). Todas incorporadas (r5.2-r5.4); la ronda 3 quedó incorporada SIN re-sellar (el brief limita a 3 rondas). Siguiente paso: `ARQ_CRITICOS=opus bash $S/claude-arquitecto.sh sellar n8n-kopia-r5`; si sella, construir (sonnet) y revisar.
- Ensayo del arquitecto: un ejemplo conforme generado desde el plan pasa el test literal (16/16).
- Al publicar: no existe `develop` en el remoto (solo main/coolify/plan/...) ni CI previa; la rama lleva el plan versionado (3396b96) que hay que sacar con `git rm --cached` antes del PR.
- Pendientes de César: el compose exporta KOPIA_SERVER_CONTROL_USERNAME pero Kopia 0.23.1 lee KOPIA_SERVER_CONTROL_USER (cli/command_server_start.go:109) → usuario efectivo `server-control`; el healthcheck (compose.yaml:99-112) usa la cuenta de la UI contra control/sources, lo que contradice requireServerControlUser (internal/server/server_authz_checks.go:75-87).
- 10-dic 16:23: otra sesión lo selló FORZADO (ronda 5). 16:52 (ronda 6 extra autorizada por César, Opus): 5 objeciones
  de fondo, una de diseño confirmada en el código de Kopia v0.23.1 (`lastSnapshot` incluye puntos de control
  incompletos → falso aviso durante subidas largas) y dos de tests que no cerraban los parámetros de `Fuentes` y `Correo`.
  Aplicadas («Correcciones de la crítica, ronda 6»; test con `node --check` OK). **El sello forzado de las 16:23 en
  $STATE queda OBSOLETO: NO CONSTRUIR** hasta re-sellar con una 7.ª ronda. Sin `develop` en el remoto: no publicar.
- 10-dic (7.ª ronda autorizada por César, Opus): 6 objeciones; la X3 es de DISEÑO y la confirmé en v0.23.1 (fuentes remotas
  informan siempre `REMOTE`, nunca `UPLOADING`: falso aviso en subidas remotas largas) y la X1 es un test que dejaba pasar
  un correo roto. Aplicadas (X1-X6, ronda 7) pero **sin crítica que las confirme: BLOQUEADO, NO CONSTRUIR**. No se creó
  `develop` en el remoto (no hay nada que publicar).
- 10-dic (ronda 8, decisión de César): solo se avisa si dos revisiones consecutivas ven la fuente atrasada; una subida
  remota larga (`REMOTE`) no avisa. Incorporado sin estado entre ejecuciones (b: punto de control > 6 h; c: umbral + 6 h),
  test por comportamiento nuevo (ensayo: rojo con las expresiones de la ronda 7, verde con las nuevas). Excepción a)
  declarada para César. Ronda 8 de crítica Opus en curso.
- 10-dic (ronda 8 de crítica Opus): 7 objeciones; Y3 y Y5 son de DISEÑO (margen de 6 h sin verificar contra el refresco
  del servidor —medido: 4 h por defecto + 45 min, holgura de 1 h 15 min— y una ruta sin aviso: puntos de control que
  nunca terminan). Aplicadas (Y1-Y7) pero **sin crítica que las confirme: BLOQUEADO, NO CONSTRUIR**. No se creó
  `develop` (no hay nada que publicar). Decisiones para César en la lista Y1.
