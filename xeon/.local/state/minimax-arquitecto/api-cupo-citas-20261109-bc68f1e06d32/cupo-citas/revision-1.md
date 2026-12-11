1. `.github/workflows/desplegar.yml:222-253`, `README-despliegue.md:142-163`, `app/Console/Commands/UnaInscripcionPorRut.php:1-469`, `app/Http/Controllers/Ferias/ModificarDatosController.php:1-472`, `routes/ferias.php:97-132` y sus tests relacionados: hay cambios de despliegue de secretos, unicidad por RUT y modificación de datos fuera de T1–T5. En `InscripcionController.php:376-472` y `FirestoreRest.php:1957-...` están mezclados con el cambio de cupos. Corrección: eliminar esos commits/hunks ajenos y conservar únicamente lo necesario para cupos de citas.

2. `status.txt:1`: queda un archivo sin rastrear cuyo nombre y contenido no están disponibles, por lo que no se puede revisar todo el cambio entregable. Corrección: incorporar ese archivo al diff revisable o eliminarlo si no pertenece a la tarea.

3. `tests/Feature/Ferias/CupoCitasApiTest.php:61-71,135-151`: las pruebas no verifican completamente los efectos exigidos: la primera solo compara el conteo, no que el estado previo quede intacto ni que se registre `cupo_citas`; la segunda tampoco verifica `sin_cupo_citas` ni que no se envíe una notificación adicional. Corrección: conservar una instantánea completa, afirmar los registros exactos y comprobar que la confirmación no produce efectos laterales.

4. `app/Ferias/Firebase/FirestoreRest.php:191-207`: la integración nueva que conecta `DisponibilidadDeCitas` con el catálogo no tiene una prueba que fuerce `agotadas=true` ni otra que cubra la excepción y el fallback. `tests/Unit/Ferias/CatalogoFirestoreTest.php:36-106` solo cubre el camino normal. Corrección: añadir pruebas de catálogo para `abierta=false`, `estado=cerrada`, `motivoCierre=cupos_agotados`, y para fallo de lectura con `report()` y salida anterior.

VEREDICTO: CAMBIOS
1. `.github/workflows/desplegar.yml:222-253`, `README-despliegue.md:142-163`, `app/Console/Commands/UnaInscripcionPorRut.php:1-469`, `app/Http/Controllers/Ferias/ModificarDatosController.php:1-472`, `routes/ferias.php:97-132` y sus tests relacionados: hay cambios de despliegue de secretos, unicidad por RUT y modificación de datos fuera de T1–T5. En `InscripcionController.php:376-472` y `FirestoreRest.php:1957-...` están mezclados con el cambio de cupos. Corrección: eliminar esos commits/hunks ajenos y conservar únicamente lo necesario para cupos de citas.

2. `status.txt:1`: queda un archivo sin rastrear cuyo nombre y contenido no están disponibles, por lo que no se puede revisar todo el cambio entregable. Corrección: incorporar ese archivo al diff revisable o eliminarlo si no pertenece a la tarea.

3. `tests/Feature/Ferias/CupoCitasApiTest.php:61-71,135-151`: las pruebas no verifican completamente los efectos exigidos: la primera solo compara el conteo, no que el estado previo quede intacto ni que se registre `cupo_citas`; la segunda tampoco verifica `sin_cupo_citas` ni que no se envíe una notificación adicional. Corrección: conservar una instantánea completa, afirmar los registros exactos y comprobar que la confirmación no produce efectos laterales.

4. `app/Ferias/Firebase/FirestoreRest.php:191-207`: la integración nueva que conecta `DisponibilidadDeCitas` con el catálogo no tiene una prueba que fuerce `agotadas=true` ni otra que cubra la excepción y el fallback. `tests/Unit/Ferias/CatalogoFirestoreTest.php:36-106` solo cubre el camino normal. Corrección: añadir pruebas de catálogo para `abierta=false`, `estado=cerrada`, `motivoCierre=cupos_agotados`, y para fallo de lectura con `report()` y salida anterior.

VEREDICTO: CAMBIOS
