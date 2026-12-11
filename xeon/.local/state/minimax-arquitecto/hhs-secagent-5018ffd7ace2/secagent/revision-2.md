La ronda anterior tenía un solo ítem, el bypass de `_host_interno` en `config.py:36`, y quedó corregido.

- **Orden de la validación:** `_host_interno` en `config.py` primero intenta `ipaddress.ip_address(host)` y devuelve `is_private or is_loopback`. Solo si no es una IP acepta `.internal` o `re.fullmatch(r"[a-z][a-z0-9-]*", host.lower())`. Eso deja fuera las formas numéricas y hexadecimales (`134744072`, `0x08080808`) y las IPv6 públicas, tal como pedía la revisión.
- **Tests:** `test_llm_externo_se_rechaza` suma los tres casos pedidos y `test_llm_interno_se_acepta` suma `http://[::1]:11434`.
- **Verificación:** en `verificacion.txt` el rojo de la Tarea 3 falla en exactamente esos 3 casos nuevos (`3 failed, 32 passed`). El verde da 195 tests, ruff, format y `mypy --strict` en limpio (exit 0).
- **Escáneres:** el fuzzer no encontró nada y el detector de patrones dio solo 2 avisos BAJO sobre `session.py`, código anterior a este cambio.
- **Alcance:** el diff incremental solo toca `config.py` y `test_config.py`, sin cambios fuera de alcance.

Un nombre de una sola etiqueta como `localhost` sigue aceptándose como servicio de la red. Es el comportamiento que define el plan.

VEREDICTO: APROBADO
