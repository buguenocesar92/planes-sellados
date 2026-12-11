La comparación del diff contra el código de referencia del plan sigue en marcha en un subagente. Te doy el veredicto cuando termine.

Lo que ya revisé:
- **Verificaciones:** los conteos de `verificacion.txt` coinciden con lo que espera el plan: 34, 60, 102, 114, 145 y 154 passed; ruff, mypy, `uv lock --check`, Docker como uid 10001 sin red y el árbol limpio.
- **Alcance:** el diff solo toca `services/agent/`.
- **Rojo de la tarea 4, raro:** la primera corrida en rojo pasó 12 tests, o sea que `session.py` ya existía antes del test. Después hay otro rojo válido. No se puede corregir hacia atrás, pero lo voy a reportar.
- **Escáneres:** `red-team-fuzzer` y `universal-pattern-detector` solo miraron el último commit (6 y 0 archivos), no la rama completa. MiniMax corrió los comandos tal como los pide el plan, así que no lo cuento como falla suya, pero lo anoto.

## Revisión ronda 2: carril `agent` (sentinel-agent)

Comparé línea por línea todo el diff desde `87b36c2` contra el plan: los 17 módulos, los 11 archivos de tests y la configuración. Lo hice a mano con Read, porque los subagentes no tenían Bash y no pudieron hacer el diff automático.

**Alcance y commits.** Los cambios caen solo bajo `services/agent/`, en 6 commits en español, uno por tarea, con los mensajes del plan y sin atribución a IA. No se tocaron `docs/`, la raíz ni otros servicios.

**Implementación.** Todos los archivos fuente coinciden exactamente con la referencia del plan: `config`, `cameras`, `timeutil`, `bus`, `api`, `capture`, `segmenter`, `playback`, `ml`, `intent`, `llm`, `voice`, `session`, `service`, `mqtt` y `main`. También coinciden `pyproject.toml`, `.env.example`, `.gitignore`, `Dockerfile` y `.dockerignore`. Firmas, constantes y textos de contrato están intactos, incluidos `ANNOUNCEMENT`, `SYSTEM_PROMPT`, `REAFFIRMATION`, `_UNSAFE_REPLY` y `REPLIES`.

**Tests de aceptación.** `conftest`, `test_config`, `test_api`, `test_audio`, `test_ml`, `test_responders`, `test_session`, `test_service`, `test_mqtt` y `test_candados` coinciden con el plan: mismas aserciones, nombres y datos. Hay una sola diferencia, en `services/agent/tests/support.py:1`: el docstring dice «guiados» donde el plan dice «guionados». Es solo una palabra de comentario y no cambia ningún comportamiento; no bloquea.

**Seguridad.**
- La comparación del Bearer es en tiempo constante (`hmac.compare_digest`) y `/health` no pide autenticación.
- OpenAPI y la documentación automática están desactivados.
- Los secretos son `SecretStr`, con `env_file=None`.
- ffmpeg se lanza sin shell y con un entorno que solo trae `PATH`.
- Contra SSRF:
  - el host RTSP es una constante;
  - las URLs de voice y del LLM salen de la configuración y se validan;
  - el cliente HTTP usa `trust_env=False` y `follow_redirects=False`;
  - los ids de cámara pasan por regex y lista blanca, y `cameras.yml` se lee con `yaml.safe_load` con tope de 64 KiB.
- El LLM recibe la transcripción delimitada con un nonce por petición, seguida de la reafirmación de la regla. La salida pasa por un filtro y, si falla, cae a las respuestas por reglas; hay un test con un jailbreak real.
- Ni el texto oído ni las respuestas llegan a los logs ni a disco, y `test_candados` lo fija.

**Verificaciones según `verificacion.txt`.**
- Cada rojo falla como espera el plan y cada verde da el conteo esperado: 34, 60, 102, 114, 145 y 154.
- En el paso final, ruff, `mypy --strict` (17 archivos fuente), `uv lock --check` (65 paquetes) y los dos escáneres (0 ALTO) quedan en verde.
- La imagen Docker importa las librerías del extra `ml` sin red, como uid 10001, y faster-whisper es 1.2.1.
- No queda nada sin commitear en `services/agent`.

Los conteos son coherentes con los tests, que verifiqué idénticos.

**Observaciones que no bloquean:**
- **Rojo de la tarea 4.** La primera corrida en rojo dio `12 passed`, o sea que `session.py` ya existía antes de correr el rojo. La segunda corrida sí muestra el `ModuleNotFoundError` esperado. Se rompió el orden TDD, pero el código final es el de referencia y el test detecta su ausencia. No tiene arreglo hacia atrás.
- **Cobertura de los escáneres.** `red-team-fuzzer` y `universal-pattern-detector` solo miraron el diff contra `85600e0`: 6 archivos y 0 archivos. No cubrieron la rama completa desde `87b36c2`. MiniMax corrió los comandos tal como los pide el plan; es una limitación de las herramientas, no de la entrega.
- **Revisión anterior.** La ronda 1 terminó en APROBADO y no dejó ítems pendientes, así que no hay nada repetido.

VEREDICTO: APROBADO
