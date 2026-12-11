.superpowers/minimax/postgres-por-omision/plan.md:200 — `$input->getOption('db')` es `mixed` (`vendor/symfony/console/Input/InputInterface.php:108`); las ramas `$opcion !== null` pueden devolver un valor no string en una tupla declarada `array{string,string}`, haciendo fallar PHPStan nivel 8 o el contrato: hay que rechazar explícitamente todo valor no `string|null`.

.superpowers/minimax/postgres-por-omision/plan.md:219 — Solo se exige que `scaffold.json.nombre` no esté vacío; no se contrasta con el `slug`, nombre o entidad de `.scaffold-meta.json`, por lo que un manifiesto copiado de otro proyecto puede aportar otro motor y producir respaldos incorrectos.

.superpowers/minimax/postgres-por-omision/plan.md:212 — Aceptar cualquier `esquema >= 1` contradice `generador/Generacion/Meta.php:28`, cuyo único esquema conocido es `1`; faltan rechazo y test para esquemas futuros/desconocidos.

.superpowers/minimax/postgres-por-omision/plan.md:193 — `is_link`/`is_file`/`filesize`/`file_get_contents` y `realpath` operan en llamadas separadas: una sustitución concurrente puede eludir tanto el rechazo de enlaces como el límite de 1 MiB; los tests estáticos de enlaces y tamaño no prueban esa garantía.

.superpowers/minimax/postgres-por-omision/plan.md:1052 — El “candado” regex no detecta formas reales de defaults como `addOption(..., Manifiesto::DB_MARIADB)` (`generador/Consola/ComandoProvision.php:52`) ni `'default' => Manifiesto::DB_MARIADB` (`generador/Manifiesto/Esquema.php:29`), así que no prueba que la decisión quede exclusivamente en la entidad.

VEREDICTO: CAMBIOS