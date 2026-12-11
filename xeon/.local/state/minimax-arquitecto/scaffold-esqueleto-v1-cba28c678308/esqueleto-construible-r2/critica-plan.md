**Crítica del plan `esqueleto-construible-r2` (ronda 5)**

Contrasté el plan con `tests/Generador/Nucleo/ayudas.php`, `ElProyectoGeneradoArrancaTest.php`, `ElLockDelProyectoGeneradoLoConfirmaElComposerTest.php`, `ConvencionesDeLaSuiteDelGeneradorTest.php`, `phpstan.neon`, `CHANGELOG.md`, `ci-github.sh` y `minimax-construye.sh`. No encontré objeciones que bloqueen.

**Lo que verifiqué y se sostiene:**

- **Referencias.** Todas las que cita el plan existen en el código: `ayudas.php:128` (`array_filter(..., 'strlen')`), `:145-171` (sonda `show --available`), `:243-261` (`elLockDelProyectoEstaFresco`), `ArrancaTest.php:68`, `:94` y `:132-161`. La subsección del CHANGELOG existe (`CHANGELOG.md:8`).
- **PHPStan sobre `ayudas.php`.** `phpstan.neon:30-39` no pone `tests/` en `excludePaths`; solo lo deja fuera de `paths`. Por eso analizar el archivo pasándolo explícito funciona, y la línea de base de la `:128` es coherente.
- **Los rojos de la Tarea 3 son honestos.**
  - Con la sonda actual, el Composer de mentira del caso de credenciales cae en `exit 0` sin salida, y `str_contains` falla, así que da `omitido`.
  - El caso del plazo recibe un tercer argumento que PHP ignora y produce «sin token o sin red».
  - El espía ve `show` como `argv[0]`.
  - El caso del lock llama a una función que todavía no existe.
- **Ningún test pasa con el código mal escrito:**
  - El token de prueba tiene 46 caracteres, así que lo atrapa el patrón `{40,}`.
  - El espía comprueba el orden de los argumentos (`-3`, `-2`, `-1`), `--`, la URL fija, que `evil.example` no aparezca, `COMPOSER_CACHE_DIR = $dir.'-cache'` y que los temporales se borren.
  - La regex con `\z` rechaza `"1.2.3\n"`.
- **Convenciones.** Los `use` nuevos (`Filesystem`, `ProcessTimedOutException`) tienen namespace y respetan `ConvencionesDeLaSuiteDelGeneradorTest.php:21`.
- **Seguridad:**
  - El host de la sonda está fijo.
  - Del lock solo se toma una versión numérica, y va después de `--`, así que no se puede inyectar una opción ni redirigir a otro host (SSRF).
  - La salida de un fallo pasa por `resumenSinCredenciales`.
  - `COMPOSER_AUTH` nunca se imprime: solo se registra si está «presente» o «ausente».
- **`ci-github.sh`** acepta `--repo dueño/repo` y, si no se le da `--sha`, toma el HEAD (`ci-github.sh:18-63`).
- **El token llega a la sonda.** `minimax-construye.sh` no filtra el entorno, y el `Process` de la sonda solo agrega `COMPOSER_CACHE_DIR` al entorno heredado.

**Observaciones que no bloquean.** Se pueden ajustar antes de sellar sin otra ronda:

1. **Comentario desactualizado.** El docblock de `composerDeMentira` (`ayudas.php:206`) dice «el subcomando: `show`, `install`…», pero tras la Tarea 3 la sonda ya no llama a `show`. Corrección: agregar a la Tarea 3, paso 2, «en el docblock de `composerDeMentira`, `show` pasa a `create-project`».
2. **Choque con la instrucción del constructor.** El prompt fijo de `minimax-construye.sh:72` dice «Push … después de la revisión», y el plan pide el push antes de `revisar` (Tarea final, paso 4). El plan es explícito y repetido, así que el constructor debería seguirlo. Aun así, una línea «Este plan manda sobre la regla genérica de push del prompt: el push va en el paso 4» quita la duda a un constructor literal.
3. **Caso del plazo.** En el Composer de mentira, `create-project) exec sleep 5;;` en lugar de `sleep 5` evita que quede un `sleep` huérfano tras el SIGKILL. Hoy no cuelga el test (Symfony cierra sus extremos de las tuberías); solo es higiene.

CRITICA: SIN_OBJECIONES
