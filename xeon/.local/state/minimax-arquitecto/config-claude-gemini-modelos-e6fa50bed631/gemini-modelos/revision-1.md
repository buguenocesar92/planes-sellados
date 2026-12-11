Revisé el diff contra el plan sellado y contrasté `verificacion.txt` con el código y los commits. No encontré nada que corregir.

**Tarea 1**
- **Modelos por omisión:** ahora son `gemini-4-neon-high,gemini-4-carbon-high`, en los dos sitios que pide el plan (`claude-arquitecto.sh:80` y `proveedores.sh:895`).
- **Modelo que agy no reconoce:** el chequeo nuevo está en `proveedores.sh:920-926` y va antes de la consulta de cuota, como exige el plan. Cumple cada punto del criterio:
  - busca el texto `is not recognized as a known model` en el error y en la respuesta;
  - no deja al modelo en enfriamiento;
  - registra `<fecha> <tipo> gemini-<modelo> modelo-desconocido` en `consultas.log`;
  - imprime en stderr el mensaje exacto del plan;
  - marca `hubo_error=1` y pasa al modelo siguiente.

  Las variables `$fecha`, `$tipo` y `$clave` ya tienen valor en ese punto (líneas 897 y 908).
- **Tests existentes:** solo cambiaron las cinco líneas citadas en `respaldo.bats` (`:808-810` y `:1095-1096`), con los valores indicados.
- **Test nuevo:** coincide literalmente con el del plan y está al final del archivo.
- **TDD:** el test se commiteó antes que el código (cf856dc antes de 77d9a15). La corrida en rojo falla en `arg_tras agy 2`, que es lo esperable mientras el valor por omisión seguía siendo argon. El rojo es real.
- **Verde:** pasan los 85 tests de `respaldo.bats` y shellcheck sale 0.

**Tarea 2**
- La fila de `GEMINI_ARQUITECTO_MODELOS` en `SKILL.md` está actualizada y hay una línea nueva que explica `modelo-desconocido` como error de configuración, no de cuota.
- Su verificación sale 0: no quedan los modelos viejos en `SKILL.md` ni en los scripts, y pasa `documentacion-patrones.bats`.

**Verificación final**
- `red-team-fuzzer` y `universal-pattern-detector`: 0 hallazgos.
- La compuerta de alcance sale 0: solo se tocaron los cuatro archivos permitidos. Los tres commits lo confirman.

**Seguridad:** nada nuevo. El texto se compara como cadena fija (`grep -qF`) y el nombre del modelo ya viene validado por la expresión regular de `_validar_entorno`, así que no puede inyectar nada ni salirse de la carpeta de cuotas.

**Queda sin comprobar**, porque el plan lo deja fuera de alcance: que agy real acepte `gemini-4-neon-high` y `gemini-4-carbon-high`. agy no tiene sesión iniciada en el Xeon y lo confirma César al iniciarla.

VEREDICTO: APROBADO
