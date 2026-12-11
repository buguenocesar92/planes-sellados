Los dos ítems de la ronda 1 quedaron corregidos. No encontré problemas nuevos.

1. **`DireccionDeTrabajoTest.php:387`:** ahora usa `withSession([DireccionDeTrabajo::CLAVE => 'abc'])`, como pedía el plan. El test ya no pasa en vacío si cambia la clave.
2. **`ResuelveActivoVisible.php:22`:** el docblock de `NO_ENCONTRADO` ya cubre lo que queda fuera de la dirección de trabajo, con la redacción exacta pedida.

El diff incremental solo toca esas dos líneas, así que no hay cambios fuera de alcance.

`verificacion.txt` coincide con el diff. Tras las correcciones, Pint y PHPStan dan sin errores y el test focal da 17 de 17 en verde. La corrida final (Api + Checklist + Panel) dio 250 tests en verde.

Queda pendiente, y no bloquea esta ronda, que la Tarea 1 necesita `DireccionDeTrabajoTest` en verde en GitHub con `ci-github.sh` sobre el commit publicado. Ese paso es posterior y todavía no hay evidencia.

VEREDICTO: APROBADO
