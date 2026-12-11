La ronda 2 queda aprobada: MiniMax cumplió el plan en las tres tareas y no encontré nada que bloquee.

**Pendientes de la revisión 1 (los tres corregidos)**
1. **Bloque del smoke incompleto.** El bloque final de `cd deploy && uv run --extra dev pytest -q && bash smoke.sh` ahora está completo (`verificacion.txt:1245-1609`): imprime `SMOKE OK` y termina con `exit=0`.
2. **Ruta de la Tarea 2.** El comando del plan decía `docker build services/$s` después de `cd deploy`, lo que apunta a una ruta inexistente. Era un error del plan. MiniMax lo corrió con `../services/$s` y terminó con `exit=0` (`:1233-1238`). Los registros del build confirman que las cuatro imágenes se resuelven por digest.
3. **Ruta de shellcheck.** Pasó a `shellcheck smoke.sh ../scripts/*.sh` y terminó con `exit=0` (`:1661-1727`).

**Tarea 1: credenciales para la API de go2rtc**
- `config/go2rtc.yaml.example:16-17` toma `username` y `password` del entorno. En el compose solo `go2rtc`, `core` y `voice` reciben las dos variables, con la forma `:?`.
- En core y voice, `Settings` exige el usuario con el patrón `^[a-z0-9_]{3,32}$` y una clave `SecretStr` de 24 caracteres o más.
- `core.py:104` y `main.py:50` / `player.py:23` pasan `httpx.BasicAuth`.
- Los tests decodifican la cabecera `Basic` y comparan usuario y clave, lo que es más estricto que el `startswith` del plan. Además comprueban que la clave no viaja en la URL ni en el cuerpo, y que una clave corta o un usuario mal formado se rechazan.
- El test del compose cumple el contrato pedido.
- El smoke comprueba de verdad la red: responde `sin credencial: 401 con credencial: 200`, y las credenciales se leen del entorno del contenedor, no de `argv`.
- La decisión sobre el healthcheck quedó documentada en el commit `80cd241`: go2rtc exime a loopback mientras `local_auth` esté en false.
- Hay rojo previo para los tests de deploy, core y voice.

**Tarea 2: imágenes base por digest**
- Todos los `FROM` y los `COPY --from=` con imagen externa llevan tag más `@sha256`.
- El test `deploy/tests/test_digests.py` es más amplio que el del plan, porque también revisa los `COPY --from=`.
- Los ajustes en `services/bot/tests/test_runtime.py` y `services/voice/tests/test_dockerfile.py` solo adaptan esos tests al nuevo formato. No amplían el alcance.

**Tarea 3: advertencia de la cabecera**
- El texto exacto está en `deploy/docker-compose.yml:151-153` y `services/core/.env.example:17-19`. Tiene su rojo y su verde.

**Cierre**
- `red-team-fuzzer` dio 0 hallazgos altos y 0 medios.
- `universal-pattern-detector` dio solo 4 hallazgos bajos, de acoplamiento y largo de parámetros. Son heurísticas y no hay que corregirlos.

**Seguridad y alcance**
- No hay secretos reales en el código: los `.env.example` traen valores inertes y el smoke genera la clave al azar.
- Los clientes HTTP mantienen `trust_env=False` y sin redirecciones, y la URL de go2rtc sigue fija y validada. No veo riesgo de SSRF.
- No se tocó nada fuera de alcance: el RTSP 8554 y el puerto 5000 de Frigate quedan anotados como pendientes.
- Los commits no tienen atribución a IA.

**Observación, sin bloquear:** MiniMax editó a mano `verificacion.txt` para sacar las entradas entrelazadas. Los bloques que quedaron son coherentes con el diff y tienen sus marcas de inicio y fin. Para que la evidencia sea limpia, conviene que la próxima vez las verificaciones se corran en serie en vez de editar el archivo.

VEREDICTO: APROBADO
