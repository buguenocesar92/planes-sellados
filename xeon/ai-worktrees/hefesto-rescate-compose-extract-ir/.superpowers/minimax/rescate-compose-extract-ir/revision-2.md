**Revisión ronda 2: `rescate-compose-extract-ir`**

El diff se limita a los archivos que permite el plan: `docker-compose.endurecido.yml` (solo los dos marcadores), las dos herramientas en `tools/`, `presets/rescate`, `esquema.json` regenerado, los tests, los fixtures y `README-despliegue.md`. No hay nada fuera de alcance. Los tests de las tareas 1, 2 y 3 coinciden literalmente con el plan. Hay una sola desviación: en el caso del `Planificador` se agrega `'postgres'` como octavo argumento de `Proyecto`. Está justificada en `decisiones-t2.md`, porque `presets/completo/Preset.php:108` solo programa `aplicar-motor-db` con postgres. La herramienta cumple las reglas de marcadores y las de idempotencia.

`verificacion.txt` trae 14 bloques y todos cerraron; la tarea final terminó con salida 0 en sus seis comandos:
- Pest: 280 tests, 1645 aserciones.
- PHPStan completo: `[OK] No errors`.
- Pint: `passed`.
- gitleaks: 5 commits revisados, `no leaks found`.
- Fuzzer: 0 ALTO y 0 MEDIO.
- Detector de patrones: 0 ALTO, 0 MEDIO y 4 BAJO de diseño, que el plan ya descartó.

Cada tarea tiene su rojo antes del verde. Todos los tests salen como «warning»: son los avisos de dotenv por falta de `.env` que ya registra la línea base del plan, y el código de salida con `--fail-on-skipped` es 0. La revisión 1 no dejó ítems, así que no hay [REPETIDO].

Encontré dos huecos en el validador (zona sensible), los dos en modo fuente:

1. **`tools/compose-extract-ir/ValidadorComposeExtractIr.php:1061-1066` (`tmpfsEndurecido`): no cumple la regla 14 («cada `tmpfs` … lleva `noexec`, `nosuid` y `nodev`»).**
   - **Qué está mal:** si `tmpfs` no es un arreglo, la función devuelve `true` sin revisar nada. Compose acepta `tmpfs` como texto suelto, así que con `extract-ir` y `tmpfs: "/tmp:rw,exec"` o `tmpfs: "/data"`, `motivo()` devuelve `null`. El candado da por endurecido un servicio con tmpfs ejecutable o fuera de `/tmp` y `/run`.
   - **Corrección exacta:** al inicio de la función:
     - si `is_string($tmpfs)`, usar `$tmpfs = [$tmpfs]`;
     - si `$tmpfs === null`, devolver `true`;
     - cualquier otro valor que no sea arreglo devuelve `false`.
   - **Test:** sumar al dataset de «cada variación del ok cae en su motivo» en `tests/Generador/ComposeExtractIrValidadorTest.php`:
     - `'extract-ir con tmpfs en texto ejecutable' => $e['tmpfs'] = '/tmp:rw,exec'` → `'extract_ir_sin_endurecer'`;
     - `'extract-ir con tmpfs en texto endurecido' => $e['tmpfs'] = '/tmp:rw,noexec,nosuid,nodev'` → `null`.

2. **`tools/compose-extract-ir/ValidadorComposeExtractIr.php:336` (`redExternaInvalida`, modo fuente): solo rechaza `external === true`.**
   - **Qué está mal:** la forma de mapa (`external: {name: otra-red}`, que Compose sigue tratando como red externa) pasa la regla 3. Después, `internal: true` se lee del YAML, pero en una red externa ese valor no se aplica. El validador acepta así una `rescate-ir` cuyo aislamiento real lo define otra parte. El modo renderizado ya lo rechaza (`!== false`), así que los dos modos no aplican el mismo criterio.
   - **Corrección exacta:** en modo fuente, `return (array_key_exists('external', $red) && $red['external'] !== false) || array_key_exists('name', $red);`.
   - **Test:** sumar al mismo dataset:
     - `'red external en mapa' => $c['networks']['rescate-ir']['external'] = ['name' => 'otra']` → `'red_externa'`;
     - `'red external false en fuente' => $c['networks']['rescate-ir']['external'] = false` → `null`.

Ninguna de las dos correcciones cambia los fixtures ni sus sha256. Después hay que repetir el verde de la Tarea 1 y la verificación final con los comandos literales del plan, en serie.

Una observación que no bloquea, porque el defecto está en el contrato del plan y no en lo construido: `bloque($compose, $proyecto)` llama a `motivo()` sin `$secretos`, así que en modo renderizado siempre lanza `InvalidArgumentException`. Hoy nadie lo usa en ese modo. Si infra lo va a usar, la firma necesita `?string $secretos`.

VEREDICTO: CAMBIOS
