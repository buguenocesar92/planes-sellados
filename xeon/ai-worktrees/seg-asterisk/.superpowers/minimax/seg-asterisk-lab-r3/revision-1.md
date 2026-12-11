Terminé la revisión: la entrega cumple casi todo el plan, pero hay dos puntos que piden corrección antes de aprobar.

**Lo que está bien** (contrastado con el diff, no solo con `verificacion.txt`):
- **Troncal:** `gtd-trunk` identifica solo por IP, el ACL permite únicamente `GTD_SBC_IP/32`, y con la variable vacía no queda `identify` ni `permit`. La prueba de humo lo confirma en el contenedor.
- **Firma:** cubre método y ruta, y `README.md` documenta el contrato para F2.
- **CDR/CEL:** `noload` para todos los módulos, y la prueba de humo comprueba que no aparecen archivos tras las llamadas.
- **Validación:** el entrypoint rechaza `GTD_DID` y `GTD_SBC_IP` mal formados nombrando la variable, nunca el valor.
- **`! grep` sueltos:** corregidos en `dialplan.bats` y `hook.bats`; el que queda en `dialplan.bats:18` es la última línea del test y sí se evalúa.
- **Verificaciones:** los bloques finales de bats (42/42), humo y los dos escáneres están completos y en verde. El humo fallido de la Tarea 4 (`exit=1`) se explica porque `humo.sh:89` aún usaba `http://10.255.255.1:9`, que el filtro nuevo rechaza; la repetición idéntica pasó.
- **Alcance:** todo queda dentro de `infra/asterisk/`, sin secretos en código.

**Cambios pedidos:**

1. `infra/asterisk/scripts/lib-firma.sh:17` — el filtro de `http://` acepta todo `100.0.0.0/8`, no solo la tailnet.
   - **Qué está mal:** Tailscale usa `100.64.0.0/10` (100.64–100.127); `100.0–100.63` y `100.128–100.255` son direcciones públicas. Con `TELEFONIA_URL_BASE=http://100.1.2.3/...` el cuerpo con `telefono_origen` viaja en claro por Internet, que es justo el hallazgo 7.
   - **Corrección en el código:** restringir el segundo octeto: `100\.(6[4-9]|[7-9][0-9]|1[01][0-9]|12[0-7])\.[0-9]{1,3}\.[0-9]{1,3}`.
   - **Corrección en los tests:** añadir `http://100.1.2.3/api/telefonia` y `http://100.128.0.1/api/telefonia` al bucle de rechazados de `f3` (`infra/asterisk/tests/hook.bats:166`).
   - **Corrección en los textos:** poner «tailnet 100.64.0.0/10» en lugar de «100.x» en el comentario de `lib-firma.sh:12`, en los avisos de `asterisk-hook.sh:20` y `sincronizar-horario.sh:13`, y en `README.md` («Transporte»).

2. `infra/asterisk/tests/hook.bats:154` (test `f2`) — no prueba el comportamiento.
   - **Qué está mal:** pasó en la corrida en rojo de la Tarea 2 (`verificacion.txt:127`, `ok 26`) contra el código vulnerable. Solo afirma que la firma real es distinta de dos esperadas, y cualquier firma lo cumple.
   - **Corrección:** añadir la afirmación positiva antes de las negativas: `[ "$f_evento" = "$(firma_de POST /api/telefonia/evento '{"a":1}')" ]`. Así el test falla si la ruta o el método no entran en la firma.

3. `infra/asterisk/tests/humo.sh:4` (menor) — el comentario dice que el `.env` «nunca lo imprime ni lo lee», pero la línea 48 ahora lee `GTD_SBC_IP` de ahí.
   - **Corrección:** ajustar el comentario a «solo lee `GTD_SBC_IP`, que no es secreto; nunca imprime ni lee claves».

Tras los cambios, volver a registrar `bats infra/asterisk/tests` y el humo con `verificar.sh … final`.

**Observación sin corrección pedida:** el commit `93a5a3ef` dice «validación de DID e IP del SBC» pero solo contiene `modules.conf.tpl`; la validación y sus tests entraron en `a1595c9d` (Tarea 1). El contenido final es correcto.

VEREDICTO: CAMBIOS
