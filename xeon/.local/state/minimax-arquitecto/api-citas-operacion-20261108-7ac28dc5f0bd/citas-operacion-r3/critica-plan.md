# Crítica del plan `citas-operacion-r3`

Contrasté el plan con el código. Lo que el plan da por hecho y se confirma:

- **Los tres usos de `'throttle:6,1'`** están en `routes/ferias.php:582`, `:598` y `:618`.
- **El filtro del test** está en `CuposPropiosTest.php:122-131`.
- **La guarda** está en `AsistenciaDeCitaTest.php:207-208`.
- **El cerrojo no se suelta.** Está en `ReenvioDeCitas.php:70-77`, así que de la 2.ª a la 6.ª petición responden 409 `ocupado`.
- **El estado de las pruebas lo permite.** `CACHE_STORE=array` (`phpunit.xml:31`) y `Cache::flush()` (`EscenarioCitas.php:41`) dejan el cubo limpio en cada test. `uid-gestor` puede operar la feria (`EscenarioCitas.php:56`).
- **El orden de los middleware sirve.** En el grupo del aviso, el throttle va antes que `AutorizarFormularios`, que es middleware de ruta (`ferias.php:598` y `:603`). Por eso el cuerpo vacío no importa.
- **La CI corre Pest sin `--parallel`** (`ci.yml:164`). Por eso el log muestra cada test con su ✓.

La corrección de fondo es correcta y mínima, y la prueba con peticiones reales sí detectaría un cubo por IP o un cubo separado para la lista y el aviso. Quedan dos ambigüedades que un implementador sin criterio propio no resolvería bien:

1. **El criterio del rojo (Tarea 1, paso 2) se puede leer de dos maneras.** Dice que la salida «debe contener exactamente estas cuatro líneas». El comando arranca la aplicación completa (`bootstrap/app.php` más los providers) con PHP 8.5, y además pasa por `carga-segura` y `verificar.sh`. Cualquier aviso de deprecación o línea de cabecera del envoltorio sumaría líneas a la salida. Un constructor literal lo tomaría como «rojo falso» y pararía, o lo daría por bueno aunque falte una línea.
   **Corrección:** «Entre las líneas de la salida que empiezan por `sin prefijo:` o `con el prefijo masivo:` deben estar exactamente estas cuatro y ninguna otra, en cualquier orden. Las demás líneas (avisos de PHP, cabeceras de `carga-segura`) no cuentan. Si alguna de esas líneas falta o sobra, es un rojo falso: para y reporta».

2. **El plan no dice qué hacer si Pint falla (Tarea 1, paso 5, y Tarea final, paso 2).** Solo indica cómo actuar ante un fallo de hook, del rojo o del grep del paso 4b. Si `pint --test` sale 1 por el formato de los casos nuevos (por ejemplo, la línea larga con `fn ($m) =>`), el constructor queda sin instrucción. Arreglarlo por su cuenta tampoco es obvio: el plan dice «no toques nada más».
   **Corrección:** agregar al paso 5: «Si sale 1, corre `PATH=/tmp/php85-citas-r2/bin:$PATH ~/bin/carga-segura citas-r3-pint -- ./vendor/bin/pint routes/ferias.php tests/Feature/Ferias/CuposPropiosTest.php tests/Feature/Ferias/Citas/AsistenciaDeCitaTest.php`. Comprueba con `git diff` que solo cambió el formato de esas líneas y repite el mismo `verificar.sh` del paso 5. Si Pint toca algo fuera de las líneas de esta ronda, para y reporta».

No revisé dos cosas porque las herramientas de solo lectura no me lo permitieron:

- **El envoltorio `/tmp/php85-citas-r2/bin/php`:** un hook bloqueó el Glob, así que no pude confirmar que exista.
- **Si otro test afirma `'throttle:6,1'`:** no tengo grep. El paso 4b del plan lo detecta y manda a parar, así que no lo marco como objeción.

CRITICA: OBJECIONES
