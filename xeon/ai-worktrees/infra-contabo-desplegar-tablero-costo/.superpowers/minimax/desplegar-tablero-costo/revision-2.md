**Revisión ronda 2 — `desplegar-tablero-costo`**

De la revisión 1 quedaron corregidos los ítems 1 (desinstalación completa, con guarda de `borde_dir` y test), 3 (`plan: null` cae al plan de respaldo o a `intermedio`, y el script acepta el resultado) y 4 (cuatro etapas con `tests/islas-tablero-etapas.bats`). El ítem 2 quedó a medias. Contrasté el diff con el plan y con `verificacion.txt`; no ejecuté nada.

1. **[REPETIDO] `roles/islas/tasks/tablero-validar.yml:97-100`** — `smoke.compose` sigue sin validarse como lista.
   - Qué está mal: el assert solo itera `compose` (`reject('string')`, `length`, `select('match', …)`). Una cadena corta (`compose: "abc"`) o un mapa (`compose: {a: 1}`) pasan, porque se iteran caracteres o claves.
   - Consecuencia: la plantilla escribe ese valor en `/etc/islas/tablero.json` y `islas-tablero` lo rechaza (`type == "array"`) con salida 2 en cada pasada del timer, aunque el `apply` terminó bien.
   - Por qué no lo detectan los tests: los casos actuales (`{}`, `""`, `"docker-compose.endurecido.yml"`) caen por longitud, no por tipo.
   - Corrección: agregar `(smoke is none) or ((compose is sequence) and (compose is not string) and (compose is not mapping))`, igual que ya se hace con `extras`. Sumar los casos `.smoke.compose = "abc"` y `.smoke.compose = {"a": 1}` al test «validar: un tipo inválido…» de `tests/islas-tablero-rol.bats`.

2. **`roles/islas/files/islas-tablero:580`, con las salidas de `:457-460` y las de `publicar()` (`:471-566`)** — queda un temporal en cada pasada fallida.
   - Qué está mal: `MEDICION="$ESTADO/.medicion.$$"` solo se borra en la pasada buena (`:602`) y en los fallos de `json` y de escritura de línea (`:594`, `:597`). Los `fallo estado` de `escribir_estado` y los `fallo html` / `fallo publicar` salen sin borrarlo.
   - Consecuencia: cada hora que falle deja un `.medicion.<pid>` nuevo en `/var/lib/islas-tablero`. El plan pide «sin restos».
   - Corrección: `trap 'rm -f -- "$MEDICION"' EXIT` justo después de definirla, o borrarla antes de cada `fallo`. Agregar `[ -z "$(find "$TABLERO_ESTADO_DIR" -name '.medicion.*')" ]` a los tests de etapa `estado`, `html` y `publicar` de `tests/islas-tablero-etapas.bats`.

3. **`roles/islas/files/islas-tablero:94-98` contra `:288-290`** — la validación acepta un `smoke` que la medición no sabe correr.
   - Qué está mal: `smoke_ok` da por buenos `servicio` y `compose` ausentes (`// "app"`, `// ["docker-compose.endurecido.yml"]`), pero `medir_salud` lee `.servicio` y `.compose[]` sin valor por omisión.
   - Consecuencia: con `{"cmd": "php artisan smoke"}` corre `docker compose … exec -T null …` sin ningún `-f` (no usa el compose endurecido), jq escribe un error por stderr y se dispara `TABLERO_SALUD_FALLA`. El contrato del plan es la forma exacta `{cmd, servicio, compose 1–5}` y «si no, 2 sin llamar a nada».
   - Corrección: en `smoke_ok`, exigir `(.servicio | servicio_ok)`, `(.compose | type == "array")`, longitud 1–5 y `all(compose_ok)` sin `//`; la plantilla ya rellena ambos campos. Agregar `'.islas[0].smoke = {"cmd": "php artisan smoke"}'` a la lista de configuraciones que salen 2 en `tests/islas-tablero-medir.bats` (test «uso y configuración»).

4. **`verificacion.txt`** — la evidencia de dos comandos del plan es anterior a las correcciones.
   - Qué está mal: el bats final de la tarea 6 (12 suites) se corrió por última vez en las líneas 1037-1302 (`1..263`), y el comando completo de la tarea 4 (con `islas.bats`, `alertas-envio.bats`, `estructura.bats`, `isla-calify.bats`, `borde.bats`, `isla-desplegar.bats`) en las líneas 1409-1624 (`1..213`). Ambos son anteriores a los commits `fbafe35`…`d91a413`, que cambiaron `islas-tablero`, `tablero.yml`, `tablero-validar.yml`, `tablero.json.j2` y `hefesto-estado`.
   - Después de esos commits la tarea 4 solo tiene `bats tests/islas-tablero-rol.bats` (línea 2024), y las suites vecinas y `tests/gitleaks.bats` no se volvieron a correr.
   - Corrección: tras arreglar los ítems 1 a 3, repetir con `verificar.sh` y la misma cadena exacta del plan el comando verde de la tarea 4 y el bats `final` de la tarea 6. Correr además `bats tests/islas-tablero-etapas.bats`. Volver a registrar `make shellcheck`, `yamllint -s . && ansible-lint` y `make secretos` sobre el HEAD final.

Sin hallazgos en el resto: el smoke corre solo como la isla con `env -i` y argv, todo valor del HTML pasa por `@html`, y de las fuentes ajenas se copian solo los tres campos validados. `hefesto-estado` no deja elegir el host fuera de la URL https validada, no hay secretos ni tarifas en el código y no se tocaron archivos de otros carriles. `universal-pattern-detector` reporta «0 archivos analizados», así que su resultado no aporta evidencia; no es atribuible al constructor.

VEREDICTO: CAMBIOS
