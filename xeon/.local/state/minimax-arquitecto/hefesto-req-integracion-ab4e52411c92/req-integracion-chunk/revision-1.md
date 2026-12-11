No encontré nada que corregir: lo implementado coincide con el plan v3 en las dos tareas.

- **Tarea 1.** `presets/modulos/requerimientos/src/Anonimizacion/AnonimizadorHttp.php:86` usa exactamente el separador del plan, `'/(?<=[.!?] )|(?<=\n)/u'`. El resto del método no cambió. `AnonimizadorTrozosTest.php` es igual, línea por línea, al test de aceptación del plan.
- **Tests en rojo antes del cambio.** La segunda corrida en rojo de `verificacion.txt` falla solo en el test del tabulador (`respuesta_invalida` en vez de `oracion_sobre_tope`), como predice el plan. La primera corrida en rojo es de los tests v1 y la v2 la explica.
- **Tarea 2.** `PuenteEspecificacionLargaTest.php` y `AnonimizadorHumoTrozosTest.php` coinciden con el plan. El de humo usa el tramo de la v3, «Se revisa el conteo de puestos en la feria». El humo de la v2 falló una vez; después del cambio de plan pasó: `Tests: 1 passed`.
- **Tests de aceptación sin tocar.** Los cambios a archivos de test se limitan a los tres archivos nuevos que pide el plan. El diff de `plan.md` es el commit v3 de la arquitectura.
- **Verificación final** (según `verificacion.txt`, contrastado con el diff):
  - Pest: 158 pasan y 4 se saltan (los de humo).
  - Humo contra el servicio real: 1 pasa.
  - PHPStan: `[OK] No errors`.
  - Pint: `passed`.
  - `red-team-fuzzer`: 0 hallazgos altos y 0 medios.
  - `universal-pattern-detector`: 0 altos, 0 medios y 16 bajos, todos en código previo que este diff no toca.
  - `docker stop` de las dos bases: salida 0.
- **Seguridad.** Los tokens de los tests son ficticios. La prueba de humo lee URL y token de variables de entorno, sin valores escritos en el código. El cambio no abre vectores de SSRF, IDOR ni inyección. La guardia `pii_residual` se mantiene.
- **Alcance.** No hay cambios fuera de alcance: no toca data-py ni el servicio anonimizador, y no hubo push ni PR.

Un criterio quedó sin comprobar. La salida guardada del humo no muestra que se hayan borrado el contenedor `req-integracion-chunk-humo` y el archivo `humo.env`. Intenté listar ese directorio y un hook lo bloqueó porque `humo.env` es archivo de entorno. La lista de cambios no lo incluye, así que solo es un indicio, no una prueba.

VEREDICTO: APROBADO
