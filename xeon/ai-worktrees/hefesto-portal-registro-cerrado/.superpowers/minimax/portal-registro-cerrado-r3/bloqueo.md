# Bloqueo: AltaTest.php no puede dar 0 en el carril local

Código y demás verificaciones de la Tarea 1 están hechos y en verde (sin commitear). `verificar.sh ... 1 '<PEST tests/Feature/App/AltaTest.php>'` sale 1:
Tests: 4 failed, 18 passed. Fallan (todos con «No pudimos leer los planes en este momento»; el registro Postgres `registry-test` de phpunit.xml no existe en el carril aislado):
- it muestra el asistente con los planes del registro, los packs y el...  (Property [alta.planes.0.codigo] does not exist)
- it quien ya tiene un sistema no vuelve a darse de alta
- it paso 1: plan y pack se validan y se guardan en el borrador
- it las rutas del asistente no aceptan tenant_uuid...
En el estado de partida 0aa7290 (sin mis cambios) fallaban esos mismos 4 más la guarda
«no hay interruptor de configuración ni de entorno que dé los textos por aprobados», que ahora PASA (es la que rechazó la CI en la ronda 1).
Los 4 restantes dependen del registro y no tienen relación con el cambio; los cubre el CI del PR.
No se hizo commit; el arquitecto decide si acepta la guarda sola como evidencia.
