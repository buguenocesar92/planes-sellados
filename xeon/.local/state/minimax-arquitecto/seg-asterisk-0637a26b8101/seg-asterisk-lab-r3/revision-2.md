Los tres ítems de la revisión anterior están corregidos.

1. **Filtro de `http://` (`lib-firma.sh`):** la expresión regular ahora acepta solo el segundo octeto 64–127 (`6[4-9]|[7-9][0-9]|1[01][0-9]|12[0-7]`), que es la tailnet `100.64.0.0/10`.
   - `hook.bats` suma `100.1.2.3`, `100.128.0.1` y `100.63.255.255` a los rechazados de `f3`.
   - Los textos de `lib-firma.sh`, `asterisk-hook.sh`, `sincronizar-horario.sh` y el README dicen «100.64.0.0/10».
   - La corrida en rojo de la Tarea 5 falló en `f3` y la corrida final pasó 42/42. El humo final también salió en verde.
2. **`f2` (`hook.bats`):** ahora afirma que la firma real de `/evento` coincide con `firma_de POST /api/telefonia/evento`, antes de las comparaciones negativas.
3. **Comentario de `humo.sh:4`:** aclara que solo lee `GTD_SBC_IP`, que no es secreto, y que nunca imprime ni lee claves.

Una errata menor, que no bloquea: en el README («Transporte») se perdió el punto final tras `` `100.64.0.0/10` ``. Basta con corregirlo al pasar.

VEREDICTO: APROBADO
