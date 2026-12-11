1. [REPETIDO] `.github/workflows/ci.yml:333`: el check `TypeScript + Vitest + build` sigue fallando según `verificacion.txt:6525`; el diff solo instala `age` en otro job. Corrección: resolver el fallo del job y registrar una verificación final completamente verde.

2. [REPETIDO] `.github/workflows/desplegar.yml:611`: si falla `age` al cifrar un respaldo heredado, el `.sql` claro queda intacto; el test `tests/Feature/DespliegueVuelveAtrasTest.php:502` incluso afirma ese comportamiento. Corrección: garantizar que ningún `.sql` claro sobreviva al fallo y ajustar el test para comprobarlo.

3. `.github/workflows/desplegar.yml:585`: el cifrado de respaldos heredados solo ocurre si el contenedor MariaDB está corriendo. Sin contenedor, los `.sql` claros permanecen. Corrección: procesar y podar heredados fuera de esa condición; agregar un test sin base corriendo y con un legado claro.

4. `.github/workflows/desplegar.yml:428`: `grep` valida por líneas, por lo que un valor multilínea cuyo primer renglón sea válido puede pasar la expresión exacta. Corrección: validar el valor completo con `[[ "$RESPALDO_AGE_RECIPIENTE" =~ ^age1[0-9a-z]{58}$ ]]` y cubrir una entrada multilínea.

VEREDICTO: CAMBIOS
1. [REPETIDO] `.github/workflows/ci.yml:333`: el check `TypeScript + Vitest + build` sigue fallando según `verificacion.txt:6525`; el diff solo instala `age` en otro job. Corrección: resolver el fallo del job y registrar una verificación final completamente verde.

2. [REPETIDO] `.github/workflows/desplegar.yml:611`: si falla `age` al cifrar un respaldo heredado, el `.sql` claro queda intacto; el test `tests/Feature/DespliegueVuelveAtrasTest.php:502` incluso afirma ese comportamiento. Corrección: garantizar que ningún `.sql` claro sobreviva al fallo y ajustar el test para comprobarlo.

3. `.github/workflows/desplegar.yml:585`: el cifrado de respaldos heredados solo ocurre si el contenedor MariaDB está corriendo. Sin contenedor, los `.sql` claros permanecen. Corrección: procesar y podar heredados fuera de esa condición; agregar un test sin base corriendo y con un legado claro.

4. `.github/workflows/desplegar.yml:428`: `grep` valida por líneas, por lo que un valor multilínea cuyo primer renglón sea válido puede pasar la expresión exacta. Corrección: validar el valor completo con `[[ "$RESPALDO_AGE_RECIPIENTE" =~ ^age1[0-9a-z]{58}$ ]]` y cubrir una entrada multilínea.

VEREDICTO: CAMBIOS
