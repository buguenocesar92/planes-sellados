## Revisión de `import-cli-e2e`, ronda 1

Revisé el diff contra cada tarea del plan y comparé `verificacion.txt` con el código y los tests. El código cumple el plan y no encontré nada que bloquee la aprobación.

**Criterios de aceptación**
- **Tarea 1:** el token de las fórmulas se cambió igual en PHP y en Python, con `(?!\d)` para cerrar el número. `erroresDeForma` y `erroresDeJson` hacen lo que pide el plan, y `ModuloIr::desdeJson` delega bien en ellos. La fixture `regla_expresion_octal.json` tiene un solo defecto. `relations_objeto.json` ya venía del carril 3 y su entrada en `esperados.json` está. Los tests son los del plan, sin cambios.
- **Tarea 2:** la URL de GitHub se reconstruye y nunca se pasa el texto del usuario. La orden de `git clone` sale endurecida y el entorno trae todas las variables heredadas en `false`, incluidas las de `$_ENV`. El tmp se borra en `finally`. El puente lee stdout aunque la salida no sea 0 y conserva la diferencia entre `{}` y `[]`. Ningún test ejecuta git ni uv de verdad.
- **Tarea 3:** se rechaza una ruta peligrosa o repetida antes de escribir nada. La escritura es atómica, también al reemplazar, y `no_determinista` está en `verify`. El cambio en `ComandoModuleTest` se limita al helper y al dataset; además pasó de nombres completos de clase a `use`, lo que no cambia nada.
- **Tarea 4:** con `--desde-ir` no se usa Python. Los errores salen por stderr con salida 1 y stdout queda vacío. El origen se resuelve antes de buscar uv.
- **Tarea 5:** «ya instalado» se comprueba antes del árbol limpio. Las anclas y los conflictos se revisan antes de escribir. El middleware queda registrado una sola vez en `web` y en el panel, y la meta conserva el resto de las claves.

**Seguridad**
- No veo inyección: todos los procesos reciben los argumentos en arreglo y el origen local pasa por `realpath`, así que no puede colarse como opción.
- No veo SSRF: solo se acepta `github.com` estricto, sin redirects y solo por https.
- Las rutas que copia `module add` salen del manifiesto ya verificado y están limitadas a `app/`, `tests/`, `data-py/<slug>/` y las migraciones, con control de enlaces simbólicos y de directorios que apunten fuera del proyecto.
- No hay secretos en el código. El entorno de `uv` se hereda a propósito, porque `--llm` necesita la variable `ANTHROPIC_API_KEY`.

**Verificaciones según `verificacion.txt`**
- La última corrida de `pest --testsuite=Generador` sale verde (exit 0, línea 1039). Las corridas anteriores fallaban con «Cannot redeclare class AtencionClinica», un choque entre tests de emisores que ya existía antes de este carril.
- PHPStan sin `-c` sobre todo el repo da `[OK] No errors`. Las corridas por tarea usaron un `.neon` temporal en `/tmp`, pero esta corrida final con la configuración del repo las cubre.
- Pint pasó y los dos escáneres no reportan hallazgos altos.
- `ruff`, `mypy` y `pytest` de data-py están en verde.

**Desviaciones aceptadas, sin pedir cambios**
1. `generador/Consola/ComandoImport.php:98`: la opción `--version` del plan quedó como `--module-version`. Es necesario, porque la consola de Symfony ya reserva `--version` para la versión de scaffold y declararla de nuevo rompe el comando. Ningún test del plan usa esa opción.
2. `tests/Generador/Importador/ComandoImportTest.php:1527-1544`: el dataset arma sus rutas con `dirname(__DIR__, 3)` en vez de `base_path()`, porque los datasets se resuelven antes de que arranque la app. Los casos que prueba son los mismos.

VEREDICTO: APROBADO
