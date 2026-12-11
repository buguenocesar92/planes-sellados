He revisado todo el diff desde `db5d25b` contra el plan sellado. Hay dos commits: `085855e` con la implementación y `5f4cc21` con la evidencia. No encuentro cambios pendientes.

**Tarea 1: el test (`tests/Feature/RepositoriosDeComposerTest.php`)**
- **Caso «el lock sigue al día» (`:96-105`):** guarda `$salida` con la salida normal y la de error. La comprobación de éxito lleva `$salida` como mensaje (`toBeTrue($salida)`) y se mantiene la de `not up to date`. El rojo de `verificacion.txt` confirma que ahora el fallo muestra el motivo que da Composer.
- **Caso nuevo (`:107-162`):** cumple todo lo que pide el plan:
  - lee `ci.yml` y `consola.yml` con `Yaml::parseFile`;
  - filtra los pasos `shivammathur/setup-php@` que tienen `with.tools` y exige exactamente una herramienta que empiece con `composer`, y que sea `composer:2.11.3`;
  - exige que esos pasos sean exactamente 3;
  - exige que el paso siguiente se llame `Versión de Composer` y que su `run`, recortado, sea exacto;
  - prohíbe `composer:v2`, `self-update`, `composer.phar` y `getcomposer.org` en todos los `.yml` y `.yaml` de `.github/workflows/`.
- El rojo falla por los dos motivos que anticipa el plan: el hash calculado con 2.8.9 y `composer:v2` en los workflows.

**Tarea 2: workflows y lock**
- **Workflows:** `ci.yml` (los dos `setup-php`) y `consola.yml` pasan a `tools: composer:2.11.3`. Cada uno tiene encima el comentario de una línea y justo después el paso `Versión de Composer` con el `run` exacto.
- **`composer.lock`:** cambia solo la línea `content-hash`, de `6baf6024…` a `0eb2f999…`. El diff lo confirma, y el segundo comando de verificación terminó con código 0.
- **Un solo commit:** con exactamente los cuatro archivos del plan, y nada fuera de alcance. El `Dockerfile` y `vendor/` no se tocaron.

**Verificaciones**
- **Rojo de la Tarea 1:** código 1, 2 tests fallan y 3 pasan.
- **Verde de la Tarea 2:** 40 tests pasan (322 aserciones), `pest-sin-omitidos` sale OK, `composer validate --strict` con 2.11.3 sale válido y Pint pasa.
- **Final:** los cinco checks del PR #17 pasan, entre ellos «Pint + Pest» y «TypeScript + Vitest + build». `headRefOid` coincide con HEAD (`5f4cc21`) y el `jq -e` devuelve `true`. El diff respalda todo lo que dice `verificacion.txt`: los números de línea y los mensajes del rojo coinciden con el test commiteado.

**Seguridad:** no hay secretos ni entradas sin controlar. Los únicos cambios en el CI fijan una versión y comprueban en ejecución la versión real. Que el CI no verifique el digest del binario quedó declarado como riesgo residual en «Fuera de alcance».

**Revisión anterior:** aprobó sin ítems, así que no hay nada repetido que comprobar.

**Riesgo residual (no bloquea):** un `setup-php` sin `with.tools` se saltaría el conteo e instalaría el Composer por defecto. Hoy no hay ninguno, y el plan acota la comprobación a propósito a los pasos que tienen `tools`.

VEREDICTO: APROBADO
