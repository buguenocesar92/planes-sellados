**Revisión de seg-tel-f5a, ronda 1: hay cambios pendientes.**

Lo de fondo está bien: las verificaciones de `verificacion.txt` coinciden con el diff. Pasan pytest (61), Pest de `tests/Feature/Telefonia` (61 pruebas, 267 aserciones; las advertencias son las conocidas por falta de `.env`), bats (66), la prueba de humo, PHPStan sin errores y los dos escáneres sin hallazgos altos ni medios.

Cumplido: el texto se guarda cifrado, el aviso en vivo no lo lleva, la escritura es idempotente, y el interruptor se audita y frena en el servidor y en el horario. También están el cupo propio, el 404 uniforme, la purga con su plazo y la del incidente anonimizado. El puente valida la URL de Laravel, convierte el `call_id` en UUID ida y vuelta y filtra por IP de origen. Asterisk usa `ChanSpy` con `o` y `E`, con la doble llave. La prueba de humo usó la instancia propia `asterisk-f5` (la latencia mediana fue de 4,9 s).

Una observación: el comando registrado de la prueba de humo no muestra las variables `ASTERISK_CONTENEDOR=…` que pedía el plan. La salida sí prueba que corrió sobre `asterisk-f5` con `TRANSCRIBIR_LAB=1`, así que no lo cuento como ítem.

**Cambios pedidos:**

1. **`infra/asterisk/tests/humo.sh:37-41`: el secreto de firma no se genera en la prueba (corrección 11, obligatoria).** Hoy solo se genera `TRANSCRIPTOR_TOKEN`. `TELEFONIA_HMAC_SECRETO` del puente y del receptor sale de `infra/asterisk/.env` vía `--env-file`, y el plan dice «se generan en `humo.sh` con `openssl rand -hex 32` … Nunca se leen del `.env`».
   - **Corrección:** dentro del mismo `if [[ "${TRANSCRIBIR_LAB:-0}" == 1 ]]`, agregar `export TELEFONIA_HMAC_SECRETO="$(openssl rand -hex 32)"  # efímero: no se imprime ni se guarda`. La variable exportada le gana al `--env-file`.
   - Agregar un caso bats en `infra/asterisk/tests/infra.bats` que compruebe que `humo.sh` exporta las dos variables con `openssl rand -hex 32` dentro de ese bloque.

2. **`tests/Feature/Telefonia/TranscripcionTest.php:146-165`: el vector «calculado por el puente en Python» no está atado al código Python (corrección 2).**
   - **Qué falla:** la firma `c416e9a2…f110` está escrita a mano en Pest y ningún pytest la reproduce. Si `puente/firma.py` cambia, Pest no se entera.
   - **Corrección (pytest):** en `infra/transcripcion-1511/tests/test_firma.py`, agregar un test que afirme `firma.cabeceras("secreto-de-prueba-que-no-existe-1234567890", "POST", "http://127.0.0.1/api/telefonia/transcripcion", b'{"call_id":"1764500000.17","secuencia":0,"desde_ms":0,"hasta_ms":2000,"texto":"hola","parcial":false}', ts=1764500000, nonce="00112233445566778899aabbccddeeff")["X-Firma"] == "c416e9a286ed54dc6c1e514cfb428bb60ffdf348c78f2ffe991b648b2835f110"`.
   - **Corrección (Pest):** en la línea 159 el comentario dice «una letra cambiada en la firma», pero el test cambia el nonce. Corregir el comentario a «con otro nonce, la misma firma no vale».

3. **`infra/asterisk/scripts/iniciar-transcripcion.sh:9-11` e `infra/asterisk/README.md:42-43`: el motivo para no usar `Originate` es falso.**
   - **Qué falla:** la corrección 6 pedía `Originate(Local/<uuid>@transcribir-1511,app,ChanSpy,${CANAL_VECINO}\,qoE,,a)`. La opción `a` de `Originate` es justamente asíncrona y no bloquea el canal que contestó. El motivo escrito («puede bloquear el canal que contestó…») no se sostiene.
   - **Corrección:** mantener `System(… &)` con `asterisk -rx`, que está probado en bats y en la prueba de humo, pero reescribir el motivo en los dos lugares con el real. Bash valida el `call_id` y el nombre del canal con expresiones regulares y calcula el relleno a 22 dígitos antes de tocar Asterisk; eso con funciones de dialplan es frágil. Dejar dicho explícitamente que se aparta de la corrección 6 del plan.

4. **`infra/asterisk/.env.example:13-14`: faltan nombres de variables nuevas (Tarea 4: «las variables nuevas, solo con su nombre en `.env.example`»).**
   - **Qué falla:** el compose y `humo.sh` leen variables que no aparecen.
   - **Corrección:** agregar sin valor, una por línea: `PUENTE_URL_BASE=`, `TRANSCRIPTOR_URL=`, `TRANSCRIPTOR_TOKEN=`, `PUENTE_MODO=`, `ASTERISK_CONTENEDOR=`, `ASTERISK_SIP=`, `ASTERISK_SIP_TS=`, `ASTERISK_RTP=`, `ASTERISK_RTP_TS=`.

5. **(Menor, retención) `app/Http/Controllers/Api/TranscripcionDeLlamadaController.php:62-64` y `app/Models/Transcripcion1511.php:61-69`: una llamada que se queda en `Contestada` nunca se purga.**
   - **Qué falla:** si se pierde el aviso de fin de llamada, la llamada queda «contestada» para siempre. Sigue aceptando fragmentos sin límite y `purgarDeLlamadasTerminadasAntesDe()` nunca la alcanza porque `finalizada_en` es null. Es un hueco de conservación (Ley 21.719).
   - **Corrección (controlador):** en `admiteFragmentos()`, la rama `Contestada` exige además `contestada_en >= now()->subHours(4)`, como constante `MAXIMO_HORAS_EN_CURSO = 4`.
   - **Corrección (modelo):** en `purgarDeLlamadasTerminadasAntesDe()`, sumar `->orWhere(fn ($q) => $q->whereNull('finalizada_en')->where('contestada_en', '<', $corte))` dentro del subquery.
   - **Tests:** uno en `TranscripcionTest.php` para cada caso. Una contestada hace más de 4 h responde 404. Una contestada sin finalizar hace 181 días se purga.

VEREDICTO: CAMBIOS
