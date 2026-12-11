1. `tools/security/check-composer-token.test.sh:160-163,213-218`: el test solo verifica que `COMPOSER_AUTH` exista (`AUTH=set`); no prueba que `jq` lea `env.COMPOSER_GH_TOKEN` ni que Composer reciba el JSON correcto. Corrección: hacer que el falso `jq` valide esa variable y que el falso Composer capture/compare el contenido esperado de `COMPOSER_AUTH`, de modo que un valor vacío o hardcodeado haga fallar el test.

2. `tools/security/check-composer-token.sh:65-66`: no detecta `composer config -g github-oauth...`, equivalente a `--global`, por lo que permitiría escribir credenciales en `auth.json`. Corrección: rechazar tanto `--global` como `-g` y añadir un caso de regresión con el token proveniente de `COMPOSER_GH_TOKEN`.

3. `tools/security/check-composer-token.sh:56-63`: acepta una referencia a `secrets.COMPOSER_GH_TOKEN` en cualquier clave YAML con nombre mayúsculo, aunque no esté bajo `env:`; en un workflow sin `pull_request` podría pasar una clave `with:`. Corrección: validar el contexto YAML y aceptar la referencia únicamente dentro de un bloque `env:`; añadir un test para una referencia bajo `with:` o al nivel del job.

VEREDICTO: CAMBIOS
1. `tools/security/check-composer-token.test.sh:160-163,213-218`: el test solo verifica que `COMPOSER_AUTH` exista (`AUTH=set`); no prueba que `jq` lea `env.COMPOSER_GH_TOKEN` ni que Composer reciba el JSON correcto. Corrección: hacer que el falso `jq` valide esa variable y que el falso Composer capture/compare el contenido esperado de `COMPOSER_AUTH`, de modo que un valor vacío o hardcodeado haga fallar el test.

2. `tools/security/check-composer-token.sh:65-66`: no detecta `composer config -g github-oauth...`, equivalente a `--global`, por lo que permitiría escribir credenciales en `auth.json`. Corrección: rechazar tanto `--global` como `-g` y añadir un caso de regresión con el token proveniente de `COMPOSER_GH_TOKEN`.

3. `tools/security/check-composer-token.sh:56-63`: acepta una referencia a `secrets.COMPOSER_GH_TOKEN` en cualquier clave YAML con nombre mayúsculo, aunque no esté bajo `env:`; en un workflow sin `pull_request` podría pasar una clave `with:`. Corrección: validar el contexto YAML y aceptar la referencia únicamente dentro de un bloque `env:`; añadir un test para una referencia bajo `with:` o al nivel del job.

VEREDICTO: CAMBIOS
