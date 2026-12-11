1. `app/Console/Commands/FormularioVincular.php:68`: se obtiene la lista de inscripciones antes de congelar el formulario en la línea 78. Una inscripción concurrente puede entrar entre ambas operaciones, quedar en el origen y no copiarse nunca. Corrige el flujo para congelar primero y consultar `estadosDeInscripciones()` después; conserva la consulta previa solo para `--dry-run`. Añade un test de regresión que inserte una inscripción durante esa ventana y verifique que se copia.

VEREDICTO: CAMBIOS
1. `app/Console/Commands/FormularioVincular.php:68`: se obtiene la lista de inscripciones antes de congelar el formulario en la línea 78. Una inscripción concurrente puede entrar entre ambas operaciones, quedar en el origen y no copiarse nunca. Corrige el flujo para congelar primero y consultar `estadosDeInscripciones()` después; conserva la consulta previa solo para `--dry-run`. Añade un test de regresión que inserte una inscripción durante esa ventana y verifique que se copia.

VEREDICTO: CAMBIOS
