La revisión está terminada y apruebo el carril.

**Verificaciones según `verificacion.txt`.** Las cinco salieron con código 0, como pide el plan:
- **Tarea 1 (evidencia remota del job «Pint + Pest» en e4326739):** pasan `AnonimizadorContratoTest` y `ReadmeModuloTest`. `AnonimizadorHumoTest` sale como salto declarado, con 4 líneas «Sin anonimizador real», que es justo lo que admite `ACEPTA_HUMO=1`. El propio plan declara la limitación: los tests corrieron en la head del PR, no en 7f318ba5.
- **Escáneres:** `red-team-fuzzer` (11 archivos) y `universal-pattern-detector` dan 0 hallazgos altos y 0 medios.
- **Estado del repo:** HEAD = 7f318ba5 con el árbol limpio.
- **Final estricto:** `FINAL-OK 197 0b4d9cd7…`.

**El diff coincide con los tres commits de `log.txt`.** No hay cambios fuera de alcance.

**Corrección:**
- En `presets/modulos/requerimientos/src/Anonimizacion/AnonimizadorHttp.php:34-37` el token se recorta antes de comprobar su largo mínimo, igual que lo recorta el servicio.
- En las líneas 121-129, el 401 da `anonimizador_no_autorizado` y el 422 da `entrada_rechazada`, y los dos se evalúan antes del control de «distinto de 200». Las redirecciones siguen sin seguirse (`withoutRedirecting`) y caen en `anonimizador_no_disponible`.
- La excepción solo lleva el código, sin texto ni token. El `catch` de `GitHubBridgeService.php:135-147` guarda `$e->codigo` y relanza la excepción.

**El README coincide con el código:**
- `--lote` exige `--requerimiento` y el motivo tiene un mínimo de 10 caracteres (`SincronizarTrazas.php:35-59`).
- El evento `lote_reemplazado` existe (`SincronizadorDeTrazas.php:156`).
- Cuando falla la anonimización, el job sí se reintenta: `$tries = 3` y la excepción no se captura en el job.
- Los encabezados del documento no pasan por el anonimizador.

**Los tests prueban el comportamiento:**
- El de contrato comprueba el método, la URL, el Bearer exacto, que el cuerpo lleve solo `texto`, los tres códigos de error sin PII ni token en el mensaje, el recorte del token y el tope de 500 por pedido.
- El de humo se salta de forma explícita cuando no hay servicio real.

**Seguridad:**
- Los fixtures no llevan secretos y el token de los tests es ficticio.
- El host lo fija la configuración, no el cliente.
- La URL con usuario o clave se rechaza.

Dos observaciones que no bloquean y quedan fuera del alcance de este carril:
- Con un 401 o un 422 el job igual se reintenta tres veces, aunque esos errores no se arreglan solos, y cada intento deja otra fila `github_anonimizacion_fallida` en la bitácora. El README lo documenta así.
- `departamento` y `sistema_destino` van al documento de GitHub sin pasar por el anonimizador, aunque los escribe una persona. Eso no viene de este rango.

VEREDICTO: APROBADO
