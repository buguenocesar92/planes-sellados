Revisé los cambios nuevos de esta ronda, `alerta/alerta` completo, el plan (contrato y Tarea 1) y `verificacion.txt`. Los 5 ítems de la revisión 1 quedaron corregidos y no encontré cambios fuera de alcance.

## Ítems de la revisión 1

1. **curl `--fsS` (corregido).** `alerta/alerta:67` ahora dice `args=(-fsS -m 20 -o /dev/null -X POST …)`, que coincide con lo que exige el plan.
2. **Test de los flags de curl (corregido).**
   - El curl simulado ahora rechaza cualquier primer argumento que no sea `-fsS` (`tests/alerta.bats`, en `setup()`).
   - El test «urgente envía sin disable_notification» revisa el prefijo completo de la llamada con la regex que se pidió.
   - El rojo cuadra con el código anterior: en `verificacion.txt` caen los tests 4, 5, 9–21 y 25 con `exit=1`, y después pasan 28/28 en verde.
3. **`--despachar` perdía entradas (corregido, con la variante ideal).**
   - `alerta/alerta:183-241` separa el buffer en entradas y manda las que caben.
   - El mensaje cierra con `… (recortado: N entradas en total)`.
   - El resto vuelve a escribirse en el buffer, y solo después de un envío exitoso.
   - El test con 60 entradas comprueba el aviso, que el resto se conserva y que un segundo despacho vacía el buffer. El rojo y el verde están en `verificacion.txt`.
4. **Ejemplo de docs contra la tabla (corregido).** `docs/alertas.md:48` ahora usa `alerta aviso cve-rollback-laravel …`. Además hay un test que cruza cada ejemplo con el nivel de la tabla, y su rojo quedó registrado.
5. **Frase contradictoria en URGENTE (corregida).** El texto quedó como se pidió, y hay un test que busca `[degradada:urgente]` y «ruido».

Los dos riesgos menores que dejé anotados también se resolvieron:
- **Dedup y cupo:** ahora se reservan juntos bajo un solo lock en `reservar`, y `soltar_reserva` los libera si el envío falla.
- **Tests:** dos nuevos, ambos con rojo registrado (en la Tarea 2 hubo un intento de verde con `exit=1` antes del verde real, y quedó anotado tal cual).
- **Contrato del plan:** el efecto neto cumple «el envío fallido no registra el dedup». La contrapartida es que, si el proceso muere entre la marca y el envío, la clave queda bloqueada hasta 1 h. Está documentado en `reporte.md` y lo acepto.

## Verificación

- La corrida final da 38/38 y shellcheck 0 (`exit=0`).
- `red-team-fuzzer` da 0 ALTO y `universal-pattern-detector` da 0 hallazgos, aunque este último sigue analizando 0 archivos, así que no aporta evidencia para bash.
- Los nombres y la cantidad de tests coinciden con el diff.
- Esta ronda no tiene secciones redactadas a mano.

## Observaciones que no bloquean

- **Margen de una entrada muy grande** (`alerta/alerta:216`): la primera entrada se manda siempre, aunque supere el presupuesto. El tope de 3900 del texto (`:259`) más el prefijo da un máximo de unos 4066 caracteres, bajo el límite de 4096 de Telegram, pero con poco margen. Si un texto trae muchos emojis (Telegram los cuenta dobles), podría pasarse; entonces el despacho fallaría en cada ciclo y el buffer quedaría trabado.
- **Test de carrera dependiente del tiempo:** «dos procesos con la misma clave…» se basa en `sleep 1` contra `CURL_SLEEP=2`. Podría fallar de forma intermitente en una máquina cargada.
- **`! grep` a mitad de test:** en «urgente envía sin disable_notification», `! grep -q 'disable_notification'` no está en la última línea, y en bats eso no hace fallar el test. Viene así desde el plan, no de esta ronda.
- **Texto con una línea `---`:** se cuenta como dos entradas en el informe. No se pierde nada, solo se infla el conteo.

VEREDICTO: APROBADO
