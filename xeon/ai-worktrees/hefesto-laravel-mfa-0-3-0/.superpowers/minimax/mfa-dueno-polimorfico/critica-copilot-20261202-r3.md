1. **La objeción de la ronda 2 queda parcialmente resuelta.** `Semver::satisfies()` comprueba correctamente si cada versión de prueba cae dentro de la restricción de `conflict`, y los casos detectan errores comunes. Pero solo prueba versiones puntuales: una restricción incorrecta que coincida con esos seis valores y deje pasar otras versiones incompatibles también pasaría el test.

2. **Corrección exacta:** además de los casos parametrizados, afirma la restricción prevista antes de evaluarla: `expect($restriccion)->toBe('<0.3 || >=0.4');`. Así, cualquier cambio a una regla incorrecta falla el test; las comprobaciones con Semver verifican los límites representativos.

CRITICA: OBJECIONES
