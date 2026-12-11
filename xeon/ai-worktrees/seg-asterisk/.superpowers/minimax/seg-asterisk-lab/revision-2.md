Los dos ítems de la ronda 1 quedaron corregidos y respaldados por la evidencia en `verificacion.txt`. No encontré ítems nuevos. No ejecuté nada: revisé el diff incremental y la salida de MiniMax.

1. **ACL del troncal GTD: corregido.**
   - `templates/acl.conf.tpl` define `[acl-gtd]` con `deny` global, `permit=${GTD_SBC_IP_EFECTIVA}` y `permit=100.64.0.0/10`.
   - Se quitó la sección `type=acl` de `pjsip.conf.tpl`, así que ya no filtra los anexos 101, 102 y 999.
   - `CUTOVER_GTD.md` quedó alineado con el cambio.
   - d5 ahora exige `acl.conf` no vacío con `[acl-gtd]`, ambos `permit` y `acl=acl-gtd` en el endpoint, y que no quede `type=acl` en `pjsip.conf`.
   - `humo.sh` suma dos comprobaciones: sin WARNING ni ERROR de `acl` en el arranque, y `gtd-trunk` muestra el ACL aplicado.
   - Las dos pasan en la corrida real: "sin avisos de acl en el arranque" y "gtd-trunk muestra el ACL aplicado".

2. **Sin dialplan AEL/Lua ni IAX/DUNDi: corregido.**
   - El Dockerfile borra `extensions.ael` y `extensions.lua`.
   - `modules.conf.tpl` añade `noload` para `pbx_ael`, `pbx_lua`, `pbx_dundi` y `chan_iax2`.
   - El nuevo test d6 comprueba ambos cambios.
   - `humo.sh` comprueba que `dialplan show` completo no tiene extensiones con patrón `_`, y pasa en la corrida real: "dialplan completo sin patrones _".

**Verificaciones.**
- La tarea 6 tiene su rojo registrado (d5 y d6 fallando) y luego verde (`bats infra/asterisk/tests`, 28 de 28).
- La reconstrucción de la imagen sale con 0 y el humo termina en `HUMO OK` con las comprobaciones nuevas.
- La corrida final repite bats y humo en verde. `red-team-fuzzer` sale sin hallazgos.
- `universal-pattern-detector` analizó 0 archivos, como en la ronda anterior, así que no aporta nada sobre este diff.
- No quedan bloques de verificación huérfanos ni rojos finales.

**Alcance.** Los cambios se limitan a `infra/asterisk` y a lo que pedía la revisión.

Las observaciones de F2 de la ronda 1 siguen fuera de este plan: la firma no cubre método ni ruta, `/horario` no va autenticado y las franjas que cruzan la medianoche no se reconocen.

VEREDICTO: APROBADO
