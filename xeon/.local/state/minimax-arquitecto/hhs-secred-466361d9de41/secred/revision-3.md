Revisé el diff completo desde `f1bcde4` y lo comparé con el plan. Entrego el resultado. La revisión 2 no dejó ítems pendientes, así que esta ronda no tiene ítems [REPETIDO].

**Lo que el plan pide y está cumplido**

- **Redes del compose** (`deploy/docker-compose.yml`):
  - `x-common` ya no fija `networks`.
  - Cada servicio declara exactamente sus redes según la tabla del plan.
  - `interna` y `video` son `internal: true`.
  - `sentinel` conserva su nombre, la subred 10.213.87.0/24 y el gateway 10.213.87.1.
  - Las otras cuatro redes no fijan nombre ni subred.
  - El comentario de core explica que `sentinel` es su única red con gateway y que `PWA_TRUSTED_PEER_IPS` no cambia.
- **Tráfico entre servicios:** todas las conexiones del diagnóstico siguen posibles.
  - MQTT por `interna`.
  - API y RTSP de go2rtc por `video`.
  - core, voice y frigate por `interna`.
  - Salida a internet solo para bot, go2rtc, voice y agent.
  - frigate no publica puertos, así que estar solo en redes internas no rompe nada.
- **Tests** (`deploy/tests/test_compose.py:150-199`): los cinco tests obligatorios del plan están literales y reemplazan a `test_una_sola_red_sentinel`. Además se agregó `test_solo_sentinel_fija_nombre_y_subred`.
  - El rojo de `verificacion.txt:1-67` es coherente con el estado previo: las aserciones fallan por la red plana, no por errores de sintaxis.
- **`smoke.sh:218-269`:**
  - Toma los nombres de red de las etiquetas de compose, nunca escritos a mano, y comprueba que exista exactamente una red por clave.
  - Las sondas usan la imagen de voice ya construida, sin credenciales ni montajes.
  - Prueba nombres: desde `video` se resuelve go2rtc y no mosquitto; desde `interna`, mosquitto y no go2rtc.
  - Prueba la salida a internet con un control positivo en `modelos`, y además niega la salida en `video` (más de lo que pedía el plan).
  - Comprueba con `docker inspect` las redes del contenedor de core.
  - El aviso de SC2016 de shellcheck se corrigió pasando a `json` + `python3 -I`.
- **Verificaciones finales** (`verificacion.txt:774-1186`):
  - pytest pasa completo.
  - `smoke.sh` termina en `SMOKE OK`, y el paso «redes separadas» no muestra el aviso «sin internet», o sea que la prueba de salida sí corrió.
  - `red-team-fuzzer` y `universal-pattern-detector` salen con 0, aunque este último informa «0 archivos analizados»: es una limitación de esa herramienta, no un fallo de MiniMax.
  - La salida coincide con el diff: el último cambio de `smoke.sh` corresponde exactamente al error de shellcheck que se había registrado.

**Desviación del plan, aceptada**

`deploy/docker-compose.smoke.yml:53-68` agrega subredes /28 propias a las cuatro redes nuevas, aunque el plan decía «no agrega nada para las otras».
- Se justifica con evidencia real en `verificacion.txt:393` y `:690`: Docker se quedó sin direcciones libres («all predefined address pools have been fully subnetted»).
- Solo afecta a la superposición del smoke; el despliegue real no cambia.
- La cubre `test_el_humo_no_pide_subredes_al_fondo_del_demonio`, que vi fallar primero y pasar después (`verificacion.txt:747-779`).
- Respeta lo que el plan buscaba: el smoke sigue aislado por el nombre del proyecto.

**Seguridad y alcance**

- No hay secretos en el código: las sondas no reciben credenciales y los valores de `GO2RTC_*` siguen saliendo de `.env`.
- No hay riesgo de inyección: los argumentos de las sondas son constantes y los nombres de red vienen de Docker.
- No se tocó nada fuera de `deploy/` ni de `docs/contracts/contratos.md`.

**Detalles menores que no bloquean**

- `deploy/docker-compose.yml:12`: el comentario dice que el 8080 de core se alcanza «solo por red `interna`», pero también se alcanza desde `sentinel` (el bot) y desde `video` (go2rtc, frigate, voice, agent). Sería más exacto decir «solo por las redes internas de compose, nunca publicado».
- `deploy/tests/test_v2_smoke.py:56-62`: `test_proyecto_y_red_propios` solo comprueba el nombre de `sentinel`. Podría verificar también que las otras cuatro redes del proyecto empiezan con `hhs-smoke_`. Hoy eso ya ocurre porque ninguna de las cuatro fija nombre.

VEREDICTO: APROBADO
