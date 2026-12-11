No hay cambios que pedir: la implementación cumple el plan sellado (r4) en todos sus puntos.

**Diff contra el plan** (desde `e8e8530`, 4 archivos: `.env.example`, `docker-compose.prod.yml`, `tests/Unit/ImagenOrganizacionTest.php`, `tests/Unit/RedisEndurecidoTest.php`)
- **Archivos dentro del alcance.** Son exactamente los cuatro que fija el plan (Tarea final, paso 4). No se tocó `Dockerfile`, `CiSinXeonTest`, `composer.*` ni ningún workflow.
- **`docker-compose.prod.yml:15` y `:44`.** Las dos líneas `image:` usan ahora `${APP_IMAGE:?APP_IMAGE es obligatoria, p. ej. ghcr.io/graneros-municipalidad/credenciales-graneros:<sha>}`. `pull_policy: always` se mantiene y el mensaje no lleva `": "`. Son 2 líneas cambiadas y 2 borradas, como pide el plan.
- **`.env.example:7-9`.** Agrega 3 líneas comentadas después de `APP_URL`, sin valores reales ni secretos.
- **`ImagenOrganizacionTest.php`.**
  - La guardia `RuntimeException` del glob y `GLOB_BRACE` con `*.{yml,yaml}` están implementadas.
  - `imagenOrgJobs` pasa por esa guardia.
  - `runs-on` se lee del YAML y se normaliza (texto, lista, mapa con `labels`/`group`), con lista blanca `/^ubuntu-(latest|\d+\.\d+)$/`.
  - La lista blanca de dueños de `ghcr.io` usa la regex del plan (`/i` y puerto opcional).
  - La imagen exacta se compara con `PARSE_CUSTOM_TAGS`.
  - Los datasets coinciden con el plan: 6 de dueño, 8 de runner y 3 de ubuntu aceptado. Se conservan los casos de `github.repository`, mayúsculas, `IMAGEN` y `environment produccion`.
- **`RedisEndurecidoTest.php`.**
  - Se añadió `APP_IMAGE` al entorno de `configEfectiva`.
  - El caso nuevo usa `--env-file /dev/null` y `'APP_IMAGE' => false`, y comprueba tanto que Compose falle como el mensaje `APP_IMAGE es obligatoria` en la salida de error. Prueba el comportamiento real de Compose, no solo el texto del archivo.
- **Commits.** Son dos, `3b4fa74` (rojo) y `7f48a29` (verde), con los mensajes literales del plan y sin atribución a IA.

**Evidencia en `verificacion.txt`, contrastada con el diff**
- **Tarea 1.**
  - HEAD era `3b4fa74` y los SHA-256 coincidían con los archivos de referencia.
  - El arnés local dio 14 casos en rojo y 12 en verde, igual que lo medido en el plan.
  - `ci-github.sh` salió con 1.
  - `evidencia-ci.sh rojo` dio exactamente 15 FAILED (14 de Imagen y 1 de Redis), con el rojo de Redis por el motivo esperado. Pint y PHPStan estaban en verde.
- **Tarea 2.**
  - El SHA de `ImagenOrganizacionTest.php` es `d9c138e1…`, el del archivo final de referencia.
  - En el rojo intermedio el único caso en rojo fue el de la imagen exacta.
  - Las comprobaciones de numstat de `.env.example` y del compose pasaron.
  - El arnés local dio 26 casos en verde.
  - La compuerta del PR #115 (abierto, base `develop`, head `HEAD~1`) pasó.
  - El CI de `7f48a29` tiene los 4 checks en verde.
  - `evidencia-ci.sh verde` reporta 26 casos de Imagen pasados y el caso de Redis pasado, no saltado. PHPStan nivel 8 está en verde.
- **Tarea final.** Pasaron `php -l`, el arnés en verde, `lint-workflows` (0 hallazgos nuevos), la lista de archivos exacta, `red-team-fuzzer` (0 ALTO) y `universal-pattern-detector` (0 hallazgos).

**Seguridad.** No hay secretos en el código: en los tests solo hay constantes de prueba (`clave-de-prueba`, `self::CONTRASENA`). Tampoco hay entrada externa ni vectores de inyección, IDOR o SSRF; los cambios son un test y la configuración de Compose.

**Pendiente fuera de esta revisión** (está en el plan, no lo bloquea):
- Hay que actualizar el cuerpo del PR #115 con la advertencia de que en el VPS ningún comando de Compose sobre el compose de producción funcionará sin `APP_IMAGE`.
- Si con una `APP_IMAGE` inexistente Compose recurre al `build:` heredado sigue sin comprobarse.
- El paso a `main` espera a que César confirme `APP_IMAGE` en el `.env` del VPS.

VEREDICTO: APROBADO
