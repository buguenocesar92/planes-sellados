**Revisión ronda 4: org-ghcr-atencionvecino-r2 (rama `bugfix/ghcr-organizacion`, PR #193)**

**Ítems de la revisión 3**

1. **Rojo de la Tarea 1 con el comando exacto: corregido, con reserva.** `verificacion.txt:168-169` registra con `--rojo` el comando exacto del plan, con salida 1. El verde está en `verificacion.txt:170-172`.
   - El rojo se anexó después del verde (líneas 141-143). Para entonces el archivo ya contenía `muni-php-runtime-malicioso` (`diff.patch:470`), así que ese rojo solo pudo salir con la versión anterior del test restaurada temporalmente.
   - Es reproducible: el diff agrega ese texto, de modo que en `e1c6fa7` el `grep -q` falla.
   - Lo acepto como evidencia del estado anterior, no como un rojo hecho antes de escribir el código.

2. **`actionlint .github/workflows/*.yml` completo: lo acepto con desviación explícita.** Sigue sin haber una ejecución con salida 0 del comando literal (`verificacion.txt:42` no tiene fin; `verificacion.txt:62-63` da salida 124). Lo acepto por cuatro motivos:
   - La traza de `verificacion.txt:173-179` muestra que actionlint queda bloqueado al pasarle los scripts a shellcheck (`externalCommand.wait`, `io.WriteString`, `cmdExecution.run`). Es un bloqueo de la herramienta, no del cambio.
   - El mismo comando también se cuelga sobre `develop` (`develop con shellcheck rc=124`), así que el problema ya existía antes de esta rama.
   - Hay cobertura equivalente:
     - `actionlint -shellcheck=` sobre todos los workflows da salida 0 (`verificacion.txt:48-49` y `144-145`).
     - `lint-workflows.sh` extrae los 30 bloques `run:` y su salida es 0 (`verificacion.txt:150-154`).
     - El YAML parsea (`verificacion.txt:40-41`).
     - Los checks del PR #193 pasan con head = HEAD local `977c7de` (`verificacion.txt:132-140`, `164-166`).
   - Reserva: no pude leer `lint-workflows.sh` (está fuera de los directorios permitidos). Confío en su salida, que se registró desde la sesión del arquitecto, no desde MiniMax.

**Criterios del plan, contra el diff**

- **Tarea 1:**
  - **Mayúsculas.** `imagenOrg_normalizaAMinusculas` cubre las tres formas que pide el plan: `,,}`, `tr '[:upper:]' '[:lower:]'` o un literal en minúsculas.
  - **Expansión en bash.** `imagenOrg_expandeEnBash` ejecuta en bash la misma expresión que usa el workflow. Exige al menos una definición verificada (`revisadas > 0`) e incluye el caso explícito `Graneros-Municipalidad/atencionvecino` → `graneros-municipalidad/atencionvecino`.
  - **Limpieza.** El listado y el `DELETE` se buscan por separado y deben usar la misma variable de prefijo, asignada a `'orgs'` o `'users'` según el tipo de dueño (`diff.patch:528-569`).
  - **Excepción de la imagen base.** Se separan digest y tag y se compara el nombre exacto. Hay un caso que rechaza `-malicioso:1` y casos positivos con tag y con digest (`diff.patch:306-323`, `465-485`).
  - **Sigue en PHPUnit, como corresponde.** Se conservan los casos que ya existían.
- **Tarea 2:** se quitó exactamente ` || github.actor == 'dependabot[bot]'` en `ci.yml` (líneas 45, 176 y 223) y en `secretos.yml:34`. No se tocaron los `if:` de `imagen.yml`, y hay un test que vigila las líneas `runs-on:`.
- **Seguridad:**
  - `Process` recibe los argumentos como arreglo, con `env -i` y una lista blanca sin espacios, comillas, `;`, `|`, `()` ni backticks.
  - La entrada viene de los workflows del propio repo y el entorno lo fija el test, así que no veo una vía de inyección práctica.
  - No hay secretos, IDOR ni SSRF.
- **Alcance:** los helpers se renombraron con el prefijo `imagenOrg_` y `TestCase` entró con el alias `Base`. Es ruido cosmético dentro del mismo archivo de test y no rompe nada. No se tocaron despliegue, composer ni Docker.

**Observación sin bloqueo:** el plan menciona PHPStan en el CI del PR, pero los checks registrados no incluyen un job de PHPStan. Esa es una premisa del plan, no un defecto de esta implementación.

VEREDICTO: APROBADO
