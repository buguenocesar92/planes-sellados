## Revisión de security-txt-r5, ronda 1

MiniMax cumplió el plan. No encontré nada que pida cambios.

**Tarea 1 (commit del r4)**
- El commit `40a1631` toca exactamente las 4 rutas autorizadas y lleva el mensaje que fija el plan, sin atribución a IA.
- En `routes/sitio.php:71`, la exclusión `->withoutMiddleware('cache.headers:public;max_age=300;s_maxage=300;etag')` usa el mismo texto que el grupo `sitio` en `bootstrap/app.php:152`. Por eso la caché pública del grupo no se aplica a esta ruta. `use SetCacheHeaders` ya no está en las rutas.
- `SecurityTxtController.php:40` responde con `Cache-Control: no-store`.
- El diff respalda los dos tests nuevos:
  - Uno pide a la respuesta `no-store`, sin `public`, sin `s-maxage` y sin ETag.
  - El otro revisa el middleware de la ruta: exige que siga `CabecerasDeEndurecimiento` y que ninguno empiece por `SetCacheHeaders`. Si alguien cambia el texto del grupo y la exclusión deja de calzar, este test falla.
- La regla `.ai/rules/sitio-publico.md` registra la excepción, también para el sitemap.

**Verificaciones (`verificacion.txt` contra el diff)**
Todo sale con exit=0 y en el orden del plan:
- Estado de partida (4 rutas modificadas) y los dos `grep` del texto esperado.
- Test focal: «Tests: 24 passed». Coincide con los 24 tests de `SecurityTxtTest.php`.
- `pint --test`, `tests/Feature/Sitio` (128 passed) y el candado de rutas sin `MiSistemaTest` (304 passed, la cifra que el plan esperaba).
- PHPStan sin errores. Sitio + ApiPublica: 380 passed. Candados: 40 passed. El candado final pasa con su guarda de 20 archivos o más.
- `red-team-fuzzer`: 0 hallazgos altos. Su único aviso medio es justo la exclusión `withoutMiddleware` de caché, que es intencional y está cubierta por tests (no toca CSRF ni TLS).
- `universal-pattern-detector`: 0 hallazgos.
- Los mensajes de commit no traen atribución a IA y el working tree terminó limpio.

**Seguridad**
- Ninguna línea del archivo sale del host de la petición: el Canonical viene de `app.url` y hay un test con otro host.
- Contacto y política se validan como https o correo y rechazan caracteres de control, así que no se pueden inyectar campos extra.
- Si falta contacto o vencimiento, o el vencimiento ya pasó, responde 404.
- No hay secretos: las variables de `.env.example` van vacías.
- Nada queda fuera de alcance. Los archivos `.superpowers/minimax/security-txt/*` del diff son planes de rondas anteriores, no código de producción.

Queda pendiente, como dice el plan: `MiSistemaTest` no se corrió en local porque necesita la red Docker. Lo cubre la CI del PR, y el merge a `develop` solo va con esa CI en verde.

VEREDICTO: APROBADO
