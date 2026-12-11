No quedan pendientes. La revisión 4 ya había aprobado y no dejó ítems abiertos. Revisé de nuevo todo el diff desde `a3b78ba`.

**Criterios de aceptación**
- **Tarea 1:** `api_get` sale con 0 solo cuando el cuerpo es JSON válido, que ahora comprueba `json_valido`.
  - Ya no usa `mktemp` y siempre llama a `gh api -i`. El stderr de `gh` se descarta con `2>/dev/null`.
  - Antes de usar la caché valida el cuerpo guardado y, si está corrupto, lo borra.
  - El 304 se sirve desde la variable y solo si antes mandó el etag.
  - Con un 200 primero responde y después guarda la caché como puede, con `api_get_guardar`. Si algo falla al guardar, borra la caché de esa ruta y sus temporales.
  - Un 200 con `gh` distinto de 0 o con JSON inválido da error y no toca la caché.
  - Cuando falla imprime una sola línea fija y nunca el cuerpo ni las cabeceras.
  - `jobs_en_cola` avisa con el repo y el código, y no escribe `cache-cola`, `cola-runs`, `cola-release` ni `progreso`.
  - En `runners_esperando`, un resultado que no es número da `99` y no se guarda en caché.
  - En `test-prestamo-despachador.bats` cambió solo el `gh` falso: imprime la línea de estado cuando recibe `-i`/`--include`, y ninguna aserción se tocó.
  - `estado_runner` y `estado_run` siguen reconociendo `HTTP 404`.
- **Tarea 2:** están los tres menores:
  - el texto nuevo de la sonda;
  - el tope de 3000 para `CI_APP_RENOVAR_S`;
  - la poda de los `.app-token.*`.

  También los comentarios, la documentación y `tests/test-cuota-propia-menores.bats`, que se registró rojo antes del código y verde después.
- **Commit `fe63b24`:** arregla un caso que el plan exige («en éxito, stderr vacío»). Una redirección `>>` que falla al abrir el archivo escribía en el stderr original. Viene con su test (`tests/test-api-get-stderr-limpio.bats`), registrado rojo y luego verde. Toca también `api()` con el mismo arreglo, que es inocuo: se pasa un poco de lo que nombra el plan, pero va en la dirección de su contrato y no lo bloqueo.

**Verificación (`verificacion.txt` comparado con el diff)**
- Tras el último commit se repitieron con `carga-segura` el rojo y el verde de la tarea 3 y las cinco verificaciones finales (líneas 1550–2019). Todas salieron con 0: 405 bats sin `not ok`, `test-despachador.sh` en verde, `shellcheck` limpio y los dos escáneres con 0 hallazgos.
- El número de tests cuadra con el diff: 402 más los 3 tests nuevos dan 405.
- `universal-pattern-detector` analizó 0 archivos porque no cubre shell; ese 0 no dice nada sobre este cambio.

**Seguridad:** no encontré inyección, porque los nombres de la caché son el sha256 de la ruta y el aviso del journal es texto fijo. El token no se escribe en disco ni sale por stderr, y no hay secretos en el código.

**Alcance:** los cambios a `app-token.sh`, `vendor/github-app/ORIGEN` y `nota-arquitecto.md` aparecen en el diff porque la base indicada (`a3b78ba`) es anterior. Vienen de la rama de abajo (`1b011e5` y `2aa0a03`, del plan `despachador-cuota-propia`), no de este trabajo.

VEREDICTO: APROBADO
