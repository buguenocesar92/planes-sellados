1. `app/Models/Proyecto.php:139-141` — `trim($repo) === ''` acepta cadenas solo con espacios como `null`, aunque el plan solo permite la cadena vacía y exige que cualquier otro valor cumpla el patrón `dueño/nombre`. Corrección: usar `if ($repo === '')`, dejar que el regex rechace espacios y añadir un test para `'   '`.

VEREDICTO: CAMBIOS
1. `app/Models/Proyecto.php:139-141` — `trim($repo) === ''` acepta cadenas solo con espacios como `null`, aunque el plan solo permite la cadena vacía y exige que cualquier otro valor cumpla el patrón `dueño/nombre`. Corrección: usar `if ($repo === '')`, dejar que el regex rechace espacios y añadir un test para `'   '`.

VEREDICTO: CAMBIOS
