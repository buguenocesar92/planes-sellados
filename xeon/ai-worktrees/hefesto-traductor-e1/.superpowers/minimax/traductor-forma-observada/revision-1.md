Revisión terminada: contrasté el plan sellado con el código de `observar/`, el CLI, los cuatro tests, la documentación, `reporte.md` y `verificacion.txt`. No ejecuté nada; las cifras de las corridas son las que registró MiniMax.

## Resultado

No hay ítems de CAMBIOS.

- **Decisiones 1 a 17:** la implementación las cumple, incluidas la tabla de tipos, el ensanchado, las contradicciones, los campos nuevos, los enumerados, las entradas solo con dorados aceptados, las consultas por posición, la transición por `id` y el informe.
- **Tests:** los cuatro archivos conservan todas las aserciones del plan. Solo cambian el orden de imports y el partido de líneas, ambos declarados en `reporte.md`. Los conteos cuadran con `verificacion.txt` (17, 11, 14 y 5; `tests/traductor` pasa de 463 a 468).
- **Verificación:** están todos los comandos del plan y el último resultado de cada uno es salida 0. Los rojos son reales: módulo inexistente, 5 fallos y `.gitignore` ausente. La corrida fallida de la tarea 3 se repitió letra por letra en verde.
- **Seguridad:**
  - La lectura usa `O_NOFOLLOW` con `fstat`, y tiene tope de 64 MiB y 20000 líneas.
  - `dorado-v1` exige `sintetico: true` en el esquema, así que un dorado real no pasa.
  - No hay `eval`, `subprocess` ni red.
  - Los mensajes de error solo llevan el nombre del archivo, nunca su contenido.
  - Las claves hostiles pasan por `a_snake` antes de ser nombres de campo.
- **Alcance:** los cuatro commits tocan solo rutas permitidas, sin atribución a IA; el `conftest.py` cambia solo el patrón.
- **Documentación:** `forma-observada.md`, la línea del `README.md` y `reporte.md` traen lo que pide la tarea 4. Sobre el POS: huecos de oráculo de 38 a 2 y la transición de `receive_purchase` no observada, con su causa.

## Observaciones que no bloquean

1. `data-py/src/hefesto_data/traductor/observar/nucleo.py:479` — un informe mal formado (por ejemplo, `forma[X]` que no sea objeto) terminaría en error `internal` en vez de `observar_entrada_invalida`. El plan solo exige validar `sistema-ir-v1` y su módulo.
2. `data-py/src/hefesto_data/traductor/observar/archivos.py:130` — `escribir` sigue un enlace simbólico preexistente dentro de `salida/`. Está declarado como deuda en `reporte.md` y el plan no define código para ese caso.
3. `data-py/src/hefesto_data/traductor/observar/nucleo.py:187` — una clave hostil de un dorado se convierte en un campo nuevo del módulo con nombre saneado, y su texto original queda en `informe["campos"]`. El plan lo acepta; el carril de cuerpos con IA debe tratar ambos como datos, no como instrucciones.
4. `data-py/src/hefesto_data/traductor/observar/tipos.py:13` — la expresión regular de instante es la literal del plan y usa `match` con `$`, así que acepta un salto de línea final. Un `fullmatch` lo cerraría en un carril posterior.

VEREDICTO: APROBADO
