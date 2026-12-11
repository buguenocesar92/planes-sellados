Los 5 ítems de la ronda 1 quedaron corregidos. Revisé el diff contra `verificacion.txt` y las corridas finales coinciden. No ejecuté nada yo.

1. **Secreto de firma en `humo.sh`:** `TELEFONIA_HMAC_SECRETO` se genera ahora con `openssl rand -hex 32` dentro del bloque `TRANSCRIBIR_LAB`. El caso bats `i6` comprueba que `humo.sh` exporta las dos variables efímeras (`TRANSCRIPTOR_TOKEN` y `TELEFONIA_HMAC_SECRETO`), y pasa.
2. **Vector de firma:** `test_firma.py` reproduce la firma `c416e9a2…f110` con el mismo cuerpo, nonce y timestamp que el test de Pest, así que un cambio en `firma.py` rompe pytest. El comentario del Pest ahora dice «con otro nonce, la misma firma no vale». Pytest da 62 pruebas en verde.
3. **Motivo para no usar `Originate`:** `iniciar-transcripcion.sh` y el README tienen el motivo real: Bash valida el `call_id` y el canal con expresiones regulares y calcula el relleno a 22 dígitos antes de tocar Asterisk. El texto dice que se aparta de la corrección 6 del plan.
4. **`.env.example`:** están las 9 variables nuevas, sin valor. El caso bats `i2`, que exige solo `NOMBRE=`, pasa.
5. **Llamada que se queda en «contestada»:**
   - **Controlador:** `admiteFragmentos()` exige `contestada_en` de menos de 4 h (`MAXIMO_HORAS_EN_CURSO`).
   - **Purga:** `purgarDeLlamadasTerminadasAntesDe()` alcanza también las llamadas sin `finalizada_en` con `contestada_en` anterior al corte.
   - **Tests:** los dos casos están cubiertos. Su primera corrida salió en rojo y luego en verde.

Corridas finales:
- **Pest:** `tests/Feature/Telefonia` pasa, 63 pruebas y 271 aserciones. Las advertencias son las conocidas por el `.env` ausente.
- **bats:** 67 en verde.
- **PHPStan:** sin errores.
- **Escáneres:** `red-team-fuzzer` sin hallazgos; `universal-pattern-detector` 0 altos y 0 medios, solo BAJO.

Una observación sin ítem: la nota que retira el bloque pytest del plan quedó en `verificacion.txt`. Tiene sentido: el test usa la raíz del repo y el comando equivalente que monta el repo sale con 0.

VEREDICTO: APROBADO
