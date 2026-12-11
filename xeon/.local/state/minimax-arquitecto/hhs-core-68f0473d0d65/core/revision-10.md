No encontré nada que bloquee la aprobación. Revisé todo el cambio desde `87b36c2`: los 20 módulos de `sentinel_core` (todos menos `__init__.py`), `Dockerfile`, `.env.example`, `test_correccion.py`, el contrato y el final del plan.

**Ítems de la revisión 9.** Esa revisión aprobó sin pedir cambios. Sigue en orden lo que confirmó de la revisión 8:
- **Byte NUL en rutas estáticas:** `static.py:40-48` rechaza el NUL y captura `OSError` y `ValueError` al resolver la ruta, y responde 404. Lo prueba `test_correccion.py:222-230`.
- **Piso tras un `takeover` que no puede publicar:** `actions.py:113-120` suelta el piso cuando falla la publicación. Lo prueba `test_correccion.py:233-249`.

**Criterios del plan.** Comprobé estos contra el código:
- **Middleware y cabeceras:** el middleware ASGI es el más externo (`app.py:32-41`), así que también el 500 sale con las cabeceras de seguridad. Tiene el tope de 64 KiB por `Content-Length` y contando bytes, la CSP con el texto exacto y el log sin query.
- **Autenticación:** el Bearer se compara en tiempo constante sobre bytes. En la PWA va primero la identidad (401/403) y después el CSRF, con firma y separación por propósito (`link:`, `session:` y `csrf:`).
- **Piso de audio:** la generación sube en cada cambio, también al arrancar, y `bot` no le quita el piso a `owner` (409).
- **Alertas:** se aplican las reglas, el enfriamiento con `>` estricto y el `UNIQUE` de `event_id`. `clip_ready` se avisa una sola vez.
- **Relés:** el apagado programado queda en SQLite y `{"state": null}` responde 422.
- **Enlaces:** son de un solo uso y el canje fallido responde 403 sin cookies.
- **Proxy WebRTC:** el host es fijo, devuelve 415, 413, 422, 502 o 504 según el caso y no reenvía cabeceras del cliente.

**Seguridad.** No hay SSRF: go2rtc y voice salen de `Settings`, validados con `URL_RE`, y el cliente HTTP no sigue redirecciones ni toma proxies del entorno. Todo el SQL usa parámetros `?`. No encontré IDOR: las ids de alerta, cámara y relé se validan contra regex y contra la configuración. No hay secretos en el código ni en `.env.example`, que deja los secretos vacíos, y `access_log=False` evita que el token del enlace llegue al log.

**Evidencia.** La última verificación (`verificacion.txt:7530-7575`) corrió después del último commit con código (`d0c3ffa`). Salió `364 passed`: los 351 del plan más 13 de `test_correccion.py`. También salieron limpios ruff, el formato y mypy en 21 archivos, y los dos escáneres contra `--base 87b36c2` dieron 0 ALTO y 0 MEDIO. Antes de los arreglos quedaron registrados los dos tests en rojo, y la imagen Docker se construyó y corre con UID 10001.

**Alcance.** Según `log.txt`, los commits solo tocan `services/core/` y `.superpowers/minimax/core/`. De los 12 archivos de test del plan, solo `test_floor.py` cambió después de crearse, y fue para devolverle el nombre que trae el plan. No pude comparar el texto de los tests contra el plan porque en esta sesión no había shell. Me apoyo en el `git log` y en las rondas anteriores.

**Observaciones que no bloquean:**
- En `actions.py:84-101` (`bot`) y `actions.py:103-107` (`phrase`), si el aviso a `sentinel/alerts/update` falla después de que el agente arrancó o voice ya habló, la respuesta es 503 y el piso queda tomado hasta que vence su TTL. Cumple la decisión 6, porque la alerta no cambia, pero no es simétrico con el arreglo de `takeover`. Se puede considerar en una iteración futura.
- El plan esperaba `351 passed` y hoy salen 364 por los 13 tests de corrección que se fueron agregando. Es coherente con las rondas anteriores.

VEREDICTO: APROBADO
