No encontré nada que obligue a corregir el plan. Lo contrasté con el código real.

**Lo que coincide con el repo:**
- **Números de línea.** Los 12 `uses:` de `ci.yml` están donde el plan dice: líneas 86, 89, 106, 111, 184, 257, 329, 332, 340, 382, 459 y 481. `ci-listo` está en `ci.yml:504-510`, con su `needs` en la 507. El comentario del agregador está en la 502. En `consola.yml`, `runs-on` está en la 60 y los `uses` en la 63 y la 66; el job no tiene `timeout-minutes`.
- **El job nuevo no rompe los tests existentes:**
  - `CiHospedadoSinXeonTest.php:77-81` exige que `needs` sea exactamente el resto de los jobs, y el plan suma `politica`. `CiHospedadoSinXeonTest.php:48-56` y `RunnerDeCiFijoTest.php:44-55` exigen `ubuntu-24.04`, y el job lo usa.
  - `CiInstalaNodeParaGenerarConConsolaTest.php:33` y `WorkflowDeDespliegueTest.php:155` solo miran el prefijo `actions/...@`.
  - `PuertaDeAccesibilidadCiTest.php:57` toma 200 caracteres tras «Ejecutar el resto de las E2E», y ese paso no cambia. La ventana de 8 líneas de `PoliticaDeAuditoriaDeDependenciasTest.php:78` tampoco se mueve.
- **Cifra de 46 tests.** La recalculé: 3 nuevos + 8 + 4 + 1 + 3 + 1 + 26 de `WorkflowDeDespliegueTest` = 46.
- **Conteo de los 15 `uses:`.** Da 7 checkout, 2 setup-php, 3 setup-node, 2 cache y 1 upload-artifact. El orden del `sort | uniq -c` coincide con el literal esperado, así que un SHA con un dígito cambiado hace caer la verificación.
- **Rojo esperado.** `bash` sobre un archivo que no existe sale con 127. El `commit-msg.txt` está excluido por `.gitignore:54` (`.superpowers/`).

**Lo que no pude comprobar** (en esta sesión no tenía Bash ni Grep):
- El sha256 del checker canónico, y si el objeto `3fb00346…` está en el clon local del scaffold. El paso 1.3a lo comprueba con `cat-file -e` y `sha256sum -c`, y se detiene si falla.
- Que los cinco SHA correspondan a sus tags. La CI remota lo detectaría: un SHA inexistente hace fallar el job.
- Qué corre el hook pre-commit. Si llamara a Docker, el constructor no puede, y el commit quedaría bloqueado. El plan dice que en el ensayo pasó.
- La línea exacta del resumen de Pest. Si unos tests salieran como «warnings» y otros como «passed», la regex no calzaría. El plan dice que lo ensayó.

**Tres notas que no lo bloquean:**
1. **Token del checkout de `hefesto-registro`** (`ci.yml:184-189`). Ese checkout no lleva `persist-credentials: false`, así que el token `HEFESTO_READ_TOKEN` queda guardado en la config de git del directorio `.hefesto-registro-ci` durante el job `tests`. El problema ya existía y el plan no toca ese paso a propósito. Propongo corregirlo en el PR de la otra sesión.
2. **El checker se puede neutralizar desde el mismo PR.** Un PR puede cambiar a la vez el checker y la constante sha256 del test. El guard detecta errores por descuido, no un cambio malicioso. Si se quiere cerrar eso, la vía es CODEOWNERS sobre `tools/security/` y `.github/workflows/`, fuera de este plan.
3. **Constructor.** El plan dice que el constructor es «sonnet headless», pero el flujo global dice que construye MiniMax. No cambia ningún paso; conviene alinear el texto.

CRITICA: SIN_OBJECIONES
