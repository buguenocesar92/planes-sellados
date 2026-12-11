Revisión de la implementación contra [plan.md](file:///home/cesar/.local/state/minimax-arquitecto/hhs-secred-466361d9de41/secred/plan.md) (ronda 2 de 4):

### Cumplimiento del plan y corrección
- **Separación de redes en [docker-compose.yml](file:///home/cesar/Dev/worktrees/hhs-secred/deploy/docker-compose.yml#L41-L323)**:
  - `x-common` ya no fija `networks`; cada servicio declara exactamente las redes de la tabla del plan (`mosquitto: [interna]`, `go2rtc: [camaras, video]`, `frigate: [interna, video]`, `core: [sentinel, interna, video]`, `bot: [sentinel, interna]`, `voice: [modelos, interna, video]`, `agent: [modelos, interna, video]`).
  - `interna` y `video` tienen `internal: true`; solo `sentinel` conserva `name: sentinel` y su subred/gateway (`10.213.87.0/24`, `10.213.87.1`).
  - Los comentarios de cabecera, de `core` (aclarando que `sentinel` es su única red con gateway y `PWA_TRUSTED_PEER_IPS` no cambia) y la tabla sobre `networks` coinciden con el plan.
- **Tests de contrato en [test_compose.py](file:///home/cesar/Dev/worktrees/hhs-secred/deploy/tests/test_compose.py#L150-L199)**:
  - Reemplaza `test_una_sola_red_sentinel` con `test_redes_por_proposito`, `test_sentinel_conserva_nombre_y_subred`, `test_core_y_bot_salen_solo_por_sentinel`, `test_mosquitto_y_frigate_sin_salida`, `test_go2rtc_no_comparte_red_con_mosquitto_ni_bot` y `test_solo_sentinel_fija_nombre_y_subred`.
- **Prueba de humo en [smoke.sh](file:///home/cesar/Dev/worktrees/hhs-secred/deploy/smoke.sh#L218-L269)**:
  - Agrega el paso `redes separadas: video no ve al broker, interna no sale a internet` después de las pruebas de `go2rtc`.
  - Resuelve los nombres reales de red con `docker_clean network ls` por etiquetas de proyecto y red, usa sondas efímeras sin credenciales ni montajes con la imagen de `voice`, verifica resolución DNS en `video` (`go2rtc` sí, `mosquitto` no) e `interna` (`mosquitto` sí, `go2rtc` no), ejecuta el control positivo de salida en `modelos` (`1.1.1.1:443`, timeout 3 s) y niega salida en `interna` y `video`, y valida con `docker inspect` que `core` está exactamente en `sentinel`, `interna` y `video`.
- **Superposición de humo en [docker-compose.smoke.yml](file:///home/cesar/Dev/worktrees/hhs-secred/deploy/docker-compose.smoke.yml#L46-L68) y [test_v2_smoke.py](file:///home/cesar/Dev/worktrees/hhs-secred/deploy/tests/test_v2_smoke.py#L73-L89)**:
  - Aunque el plan asumió que no haría falta tocar las otras cuatro redes en `docker-compose.smoke.yml`, en [verificacion.txt](file:///home/cesar/Dev/worktrees/hhs-secred/.superpowers/minimax/secred/verificacion.txt#L393-L398) la corrida sin subredes propias falló con `all predefined address pools have been fully subnetted`. Fijar subredes `/28` privadas y disjuntas (`10.213.89.0/28`–`10.213.89.48/28`) exclusivamente en la superposición del humo (manteniendo intacto [docker-compose.yml](file:///home/cesar/Dev/worktrees/hhs-secred/deploy/docker-compose.yml) y el aislamiento por nombre de proyecto) y cubrirlo con `test_el_humo_no_pide_subredes_al_fondo_del_demonio` resolvió el bloqueo del entorno sin alterar el contrato de despliegue.
- **Documentación de contrato en [contratos.md](file:///home/cesar/Dev/worktrees/hhs-secred/docs/contracts/contratos.md#L6-L37)**:
  - Agrega la subsección `Redes (2026-11-23)` con la tabla completa y actualiza las referencias en `B` y `B'`.

### Verificación, seguridad y alcance
- **Verificaciones en [verificacion.txt](file:///home/cesar/Dev/worktrees/hhs-secred/.superpowers/minimax/secred/verificacion.txt#L774-L1186)**: tras el último commit (`eba56d4`), `cd deploy && uv run --extra dev pytest -q` pasó (186 tests, incluido `shellcheck` sobre `smoke.sh`), `bash smoke.sh` completó las pruebas de redes (sin omitir el control de salida) y terminó en `SMOKE OK`, y `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` reportaron 0 hallazgos.
- **Seguridad y alcance**: sin secretos hardcodeados, sin inyección en las sondas de `smoke.sh` ni exposición nueva, y sin cambios fuera de alcance en `services/*`, `config/*`, `web/*` ni `scripts/*`.

VEREDICTO: APROBADO
