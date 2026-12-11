Revisé el plan contra el código. Casi todo coincide, pero queda una objeción.

**Lo que comprobé y está bien**
- **Tarea 1 A:** el `TestCase.php` actual ya trae `use DatabaseMigrations;` (`api/tests/TestCase.php:49`) y redefine `runDatabaseMigrations()` (`:62-67`) sin el `migrate:rollback`. La versión de Laravel sí lo hace (`vendor/.../DatabaseMigrations.php:23-27`). La comprobación A0 sale 0 con el código de hoy.
- **Tarea 1 B:**
  - `api/phpunit.xml:13`, `:16` y `:39-46` son lo que el plan dice.
  - El defecto de `BaseLegalPorSistemaTest.php:74` (`assertNotBlank`) y el de `:105-107` (`run()->assertSuccessful()`) existen.
  - El aviso «no declaró ninguna finalidad de tratamiento» sale por `warn()` solo cuando no hay finalidades (`ExportarRatCommand.php:128-129`). El `doesntExpectOutputToContain` lo pilla.
- **Tarea 2:**
  - `crearClinicaConProfesional`, `crearTutorYMascota(Usuario|Clinica, nombre, rut)` y `dentroDe` (`TestCase.php:77-184`) aceptan lo que usa el test nuevo.
  - `anonimizar()` entra sola a la clínica (`Tutor.php:209-221`, `:289-297`).
  - `Pseudonimo::esValido` existe (`Pseudonimo.php:61-67`). El modelo no tiene mutador ni cast sobre `rut` (`Tutor.php:80-85`), así que `ANON-…` se guarda tal cual.
  - El caso «anonimizar dos veces» sí falla con un pseudónimo derivado del RUT.
- **Tarea 3:**
  - Los textos que el test ubica existen: `en_php() {` y la línea `printf '[probar] suite\n'` (`probar.sh:166`).
  - Hoy `--env "COMPOSER_AUTH=` (`probar.sh:90`) no contiene la cadena `--env COMPOSER_AUTH`, así que el rojo cae por la causa correcta.
  - `verificar_imagen.sh:64` ya usa `--secret id=composer_auth,env=COMPOSER_AUTH`.
  - `optimize-autoloader: true` (`composer.json:94`) también vale para el `dump-autoload`, y el único script es `post-autoload-dump` (`:42-44`). Saltarse los scripts en el install no pierde nada.
- **Tarea 4:**
  - `documento_de()` y `jobs_de()` existen en `test_politica_workflows.py:52` y `:65`.
  - La única otra `env` (`ci.yml:63-64`, en `ci-listo`) no usa `secrets.`.
  - El nuevo encabezado no contiene la palabra `secrets.`, así que el conteo `== 2` se cumple.
  - No hay `dependabot.yml`, así que no hay PR sin acceso al token.
- **Acentos:** `verificar_caracteres.py:69-74` acepta tildes, así que «organización» y «declaró» no rompen la verificación estática.

**Objeción**

1. **El cambio que afecta a todas las pruebas se commitea sin correr la suite completa.** La Tarea 1 A cambia cómo se prepara la base en *todas* las pruebas: sin transacción envolvente y sin `rollback`. Según el Diagnóstico (`plan.md:44-48`), con este `TestCase` nunca se ha corrido la suite completa: r2 solo registró dos filtros y G4. Lo único que se compara con `fallos-conocidos.txt` es la Tarea final, después de cuatro commits. Si otras pruebas fallan, o si algún conocido pasa a «SOBRA EN LA LISTA», se descubre al final y hay que replanificar sobre commits ya hechos.

   La justificación de la Parte B («hasta entonces falla, y por eso la Tarea 1 no corre la suite completa», `plan.md:270-271`) no vale para la Parte A. Antes de la Parte B, `tests/Feature/Privacidad/` no está en ninguna testsuite (`phpunit.xml:29-47`), así que el `AnonimizacionDelTutorTest` roto no corre. `PseudonimoTest`, que sí entra por la suite `Unit` (`tests/Unit` es recursivo, `phpunit.xml:31`), pasa con `Pseudonimo.php` presente.

   **Corrección exacta:**
   - En «Tests de aceptación (A)», agregar: «Verde: `probar.sh` completo → exit 0 con `[comparar] sin fallos nuevos` y `conocidos: 10`. Si sale `FALLO NUEVO` o `SOBRA EN LA LISTA`: `bloqueo.md` con esas líneas y PARAR.»
   - En «Verificación (A)», como último comando y antes del Commit A, agregar:
     `env -C "$R" bash "$S/verificar.sh" veterinary-mvp-r3 1 'PROBAR_SIN_RED=1 bash herramientas/probar.sh'`
   - Cambiar la frase de `plan.md:270-271` a «por eso la Parte B no corre la suite completa; la Parte A sí, porque la suite `Privacidad` todavía no existe».

CRITICA: OBJECIONES
