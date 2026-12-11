# Reporte seg-asterisk-webrtc (ronda 3, corrige revision-2)

Corregido (commit c92f85cc):
1. Softphone: `softphone/configuracion.js` (función pura con `sockets: [WebSocketInterface]`, `register_expires`, `session_timers`); `app.js` la usa. Test bats s5/s5b ejecuta la JsSIP vendorizada real en Node (`tests/softphone-configuracion.cjs`) y `new JsSIP.UA(config)` no lanza.
2. Audio remoto: enganche por `peerconnection` → evento `track`, con respaldo por `getReceivers()` en `confirmed`/`accepted` (s6).
3. El navegador tiene endpoint y AOR propios `101web` (auth101web, username `101web`); la AOR 101 vuelve a `max_contacts=1`/`remove_existing=yes`; sin `domain=` ni endpoint con `@`; el dialplan marca `PJSIP/101&PJSIP/101web` en la ext 101 y en `sub-procesar-1511` (incl. failover). README, w2/w2b/w2c/w2d y humo ajustados.
4. Humo: `scripts/llamada-wss-prueba.py` se registra por WSS como 101web, humo origina `Local/101@from-lab` y exige INVITE con `UDP/TLS/RTP/SAVPF`, `a=fingerprint`, `a=ice-ufrag`. Rojo registrado (tarea 5, `--rojo`) contra el código viejo y luego verde.
5. `certificado-lab.sh`: `tailscale cert --cert-file … --key-file …`; test w5 con `tailscale` falso en PATH.
6. Fuera de alcance: las líneas de `chan_unistim` salieron del commit y quedaron como modificación SIN commitear en `tests/humo.sh`. `CUTOVER_GTD.md` estaba en `git stash@{0}` («r6 interrumpida: CUTOVER_GTD (avisos)»); se restauró al árbol sin commitear (el stash se dejó intacto, no se dropeó).
7. El compose monta el directorio `./local:/etc/asterisk/local:ro`; la plantilla usa `#tryinclude "local/pjsip_local.conf"` (l1, l1b, w1b ajustados).

Desviaciones que persisten:
- El humo pide `/static/softphone/index.html` (Asterisk no sirve índice de directorio); el WSS es `/ws`.
- El humo ignora el identify `999-cesar-ip` en la comprobación de identifies del troncal.
- El humo origina la llamada a la sala por `Local/101@from-lab` (determinista), no por 1511, porque 1511 depende del horario (puede ir al 102); la rama 1511 la cubre w2d sobre el dialplan.
- universal-pattern-detector: 4 BAJO informativos (métodos largos en scripts de prueba/softphone), salida 0.
- No se probó audio real con un navegador (sin micrófono ni navegador interactivo en el Xeon).

# Ronda 4 (corrige revision-1)
1. Commit 8ffb0596: no está en la rama (HEAD = c92f85cc + esta ronda); CUTOVER_GTD.md y humo.sh no se tocaron ni se commitean.
2. README: la aceptación de riesgos ya declara HTTP/TLS, WSS (TCP) e ICE en uso. Opus: se quitó `asterisk-opus` del Dockerfile y `allow=alaw,ulaw` en 101web.
3. certificado-lab.sh: sin docker → borra la copia y sale 1 (nunca 644); alpine fijada por digest; w4b ajustado.
4. app.js: detenerUa() al fallar el registro y al inicio de conectar(); 401/403/407 → «La clave … no fue aceptada».
5. registro-wss-prueba.py por defecto 101web; ruta del .example; plan B 101-cesar marcado retirado.
Verificado: bats 77/77, humo OK (contenedor recreado y arriba), fuzzer 0, detector 4 BAJO (olores).
