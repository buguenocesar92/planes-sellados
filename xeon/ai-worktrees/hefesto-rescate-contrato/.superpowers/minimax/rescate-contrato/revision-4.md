## Revisión ronda 4 — `rescate-contrato`

Encontré un defecto de validación que bloquea: los campos opcionales de texto aceptan cadenas vacías o de solo espacios en blanco, que el JSON Schema rechaza. Todo lo demás cumple el plan.

**Lo que contrasté y está bien**

- **Tarea 1:** el diff de la spec toca solo §7.8, la fila 1 de §13 y la frase de §16.9.
- **Tarea 2:** los schemas `comun`, `comando` y `evento` coinciden con las tablas del plan y `rescate.test.mjs` es el del plan. No abrí los schemas de pregunta, diagnóstico, plan y prueba ni los fixtures uno a uno; me apoyo en que el test Node los valida (136 pass, 0 fail).
- **Tareas 3 a 6:** las 113 transiciones de `DefinicionDeLaMaquina` coinciden una a una con la tabla del plan, y `MaquinaRescate`, el outbox, el middleware de firma y el despachador siguen sus algoritmos. Los tests son los del plan; las únicas diferencias son los imports que ordenó Pint y el test del salto de línea de la ronda anterior. `EsqueletoTest` y el tramo central de `ReferenciaDeLaMaquinaTest` no los leí línea a línea.
- **`verificacion.txt`:** rojo y verde de las 6 tareas, y la batería final repetida después del último commit (`c5b2ca3`): Pint `passed`, PHPStan `[OK] No errors`, Pest `328 passed`, Node `# fail 0`, gitleaks `no leaks found`, ambos escáneres con 0 ALTO y salida 0.
- **Alcance:** según `log.txt`, los 8 commits tocan solo la spec, `schemas/rescate`, `schemas/test/rescate.test.mjs` y `packages/hefesto-rescate`. No pude listar las cabeceras de `diff.patch` (sin grep en esta sesión), así que esto se apoya en el `--stat` de cada commit.
- **Seguridad:** sin secretos literales, comparaciones con `hash_equals`, sin `Log::` ni volcado de cuerpos.

**Cambios pedidos**

1. `packages/hefesto-rescate/src/Comandos/ReglasDeDatos.php:161` (`datos.actor`) y `:116` (`datos.observaciones.*.recurso_id`): una cadena vacía o de solo blancos pasa la validación.
   - **Causa:** las reglas son `['sometimes', 'string', 'regex:…/D']`. Laravel no ejecuta reglas no implícitas cuando el valor es una cadena con `trim($value) === ''` (`vendor/laravel/framework/src/Illuminate/Validation/Validator.php:899-903`), así que `string` y `regex` se saltan.
   - **Efecto en `actor`:** `{"actor":"\n"}` o `{"actor":" "}` responde 202 y queda persistido en `rescate_comandos.actor` (`Despachador.php:110`). El schema lo rechaza (`id_opaco` exige 1 a 64 caracteres de `[A-Za-z0-9_-]`). Con 65 o más tabuladores o saltos, la columna `string('actor', 64)` debería rechazarlo en MariaDB estricto o Postgres y dar 500 en vez de 422; esto último lo deduzco, no lo ejecuté. SQLite no limita longitud, por eso la suite no lo ve.
   - **Efecto en `recurso_id`:** el valor en blanco se guarda en `rescates.observaciones`.
   - **Relación con la ronda anterior:** es la misma clase de defecto que `c5b2ca3` dice cerrar («el parser PHP coincide con el JSON Schema»). Su test (`ComandosTest.php:252`) solo cubre `"usr_1\n"`, no el valor entero en blanco.
   - **Corrección:** agregar `filled` (regla implícita) en ambas líneas: `['sometimes', 'filled', 'string', 'regex:…/D']`.
   - **Caso `motivo` (`ReglasDeDatos.php:138`):** el `max:500` también se salta con más de 500 blancos. El schema admite `""`, así que ahí no sirve `filled`. Comprobar la longitud de forma explícita en `validar()` antes del `Validator`: si `motivo` es string y `mb_strlen > 500`, lanzar `ErrorDeComando(422, 'datos_invalidos', null, ['datos.motivo'])`.
   - **Test nuevo en `ComandosTest.php`:**
     - `aprobar_plan` con `actor` en `""`, `" "`, `"\n"` y `str_repeat("\t", 65)` da 422 `datos_invalidos` con `error.campos.0 = datos.actor`, y `RescateComando::query()->count()` queda en 0.
     - `observar_plan` con `recurso_id => " "` da 422 con `datos.observaciones.0.recurso_id`.
     - `cancelar_rescate` con `motivo` de 501 espacios da 422 con `datos.motivo`.
   - **Verificación:** repetir la de la tarea 6 y la batería final completa.

**Observaciones que no bloquean (para el plan B)**

- **Transición `intervencion_rechazada` (bloqueado → bloqueado, fila 100 del plan):** `HasDeclarativeStateMachine.php:64-70` trata 0 filas afectadas como `TransitionDenied`. MariaDB cuenta filas cambiadas, no encontradas. Si `updated_at` cae en el mismo segundo que la escritura anterior, el UPDATE no cambia nada y daría un 409 falso. No lo verifiqué en MariaDB (la suite corre en SQLite). Viene del diseño del plan y del trait, que no se puede tocar aquí.
- **Almacén de nonces:** si `HEFESTO_RESCATE_NONCE_STORE` queda sin definir y el caché por defecto no es compartido entre workers de Octane, la protección contra repetición se debilita. Conviene exigir Redis en el manifiesto de la app host.

VEREDICTO: CAMBIOS
