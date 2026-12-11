# Nota de la Tarea 6 (no bloqueante, para el arquitecto)

El test 7 de `tests/ReintentoConTopeTest.php` («al topar, la tarjeta con error…») no podía pasar con solo el
contrato del plan: `movimiento-reciente.blade.php` leía `$this->huboError` ANTES de evaluar `$this->cambios`
(que es quien lo enciende). Con la base caída, el primer dibujo mostraba «Todavía no hay movimiento en lo que
administras» aunque `huboError` terminaba en `true` (defecto previo, verificado con un test desechable).
Arreglo mínimo, en un archivo del alcance: `@php($this->cambios)` antes del `@if ($this->huboError)` de esa vista.
El test no se tocó. `requiere-tu-atencion.blade.php` no lo necesitó (no es lo que prueba el test).

# BLOQUEO real de la Tarea 6: test 7 falla en su propio `afterEach`

Con el arreglo de la vista el CUERPO del test 7 pasa (`assertSee('No se pudo leer…')`, región viva vacía, 4 llamadas,
`reintentoEnEspera` true, texto de espera). Pero el test deja `database.default = 'no-existe'` y el
`afterEach(fn () => DB::disableQueryLog())` de `tests/ReintentoConTopeTest.php:49` resuelve esa conexión y lanza
`InvalidArgumentException: Database connection [no-existe] not configured.` → el test se reporta FAIL.
No se puede resolver desde el código del paquete (es el facade DB del framework). Corrección sugerida al plan, no
aplicada: en el test 7 usar `config()->set('activitylog.database_connection', 'rota')` con una conexión sqlite rota (como el
6.º de AlcanceEnSqlTest) o restaurar `database.default` antes del `afterEach`. Efecto: `composer test` queda con
1 fallo (solo ese test; 70 pasan).
