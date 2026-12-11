## Crítica del plan `ci-pr-token-mismo-repo` (quinta ronda)

Comparé el plan con `.github/workflows/ci.yml`, `tools/ci/probar-auth-composer.sh`, `tools/dev/test-aislado.sh` y los tests de `ci.yml` que el plan incluye en la verificación. No encontré ninguna objeción que bloquee.

**Lo que comprobé y cuadra:**

- **Rangos de línea.** Los pasos de instalación están en `ci.yml:112-143` (`tests`) y `:291-322` (`e2e`). El comentario falso «Nunca reciben el token» está en `:112-113` y `:291-292`, y no aparece en ningún otro lugar. El paso `Pest` está en `:162-173` y su expresión `:167` coincide con `EXPRESION_TOKEN_FUERA_DE_PR`.
- **El rojo es real.**
  - La prueba 1 falla: cada job tiene hoy dos pasos que cumplen el filtro.
  - La prueba 2 falla: `$pasos[0]` es el paso «push/manual confiable», que declara `${{ secrets.COMPOSER_GH_TOKEN }}`.
  - La prueba 3 falla: el nombre «Instalar dependencias (push/manual confiable)» no coincide con `PASOS_DE_INSTALACION_DEL_CI`, así que el test le exige la expresión «fuera de PR» y no la tiene.
  - La prueba 4 falla porque el comentario falso existe.
  - La prueba 5 pasa: la base ya tiene `export COMPOSER_AUTH=` y la guardia de `grep` después de `composer install`.
- **El filtro de la prueba 1 es correcto.**
  - En `e2e` deja fuera «Instalar dependencias Frontend (Root)», que no corre `composer install`.
  - También deja fuera «Instalar dependencias E2E», que tiene `working-directory`.
  - En `tests` deja fuera «Dependencias del paquete hefesto/php», que no empieza por «Instalar».
- **`probar-auth-composer.sh` queda en verde.** Tras el cambio hay 3 líneas `export COMPOSER_AUTH` (dos instalaciones y Pest) y 3 declaraciones (2 `d_repo` y 1 `d_cond`). Los `grep -c` sobre `generador.yml` e `integracion-nucleo.yml`, que no existen, devuelven vacío; la aritmética lo toma como 0. El punto 5 no ve los pasos de instalación porque no corren `./vendor/bin/pest`.
- **Tests existentes que siguen pasando.**
  - `PoliticaDeAuditoriaDeDependenciasTest.php:70-103` sigue en verde: el comentario «advisories» queda pegado a `policy.advisories.block` dentro de la ventana de 8 líneas.
  - `PuertaDeAccesibilidadCiTest.php` busca el paso de accesibilidad por texto, no por posición, así que no le afecta que haya un paso menos.
- **`test-aislado.sh:73`.** Usa `TEST_AISLADO_MOTOR=postgres`, que además es su valor por defecto. Acepta varias rutas como argumentos de Pest.
- **Ejecución del test.**
  - `Symfony\Component\Yaml\Yaml` ya se usa en `CiInstalaNodeParaGenerarConConsolaTest.php:5`.
  - Con `strict_types` no hay `TypeError` si algo falta: la cadena de `expect` lanza el error antes de llegar a los `substr` que reciben `false`.
- **Seguridad.**
  - Un fork queda excluido porque `head.repo.full_name` no coincide; si el repositorio de origen se borró, ese valor es `null` y tampoco coincide.
  - No se usa `pull_request_target`.
  - El token se pasa en `COMPOSER_AUTH`, no en argv ni en disco.
  - El riesgo frente a actores con escritura pero sin permiso `workflows` está declarado y aceptado.
  - Lo único que no pude comprobar es la afirmación del secreto de la organización (`plan.md:27`). Si falta, se nota en el cierre remoto, que es el criterio del plan.

**Nota menor (no bloquea):** el test se exige «literal» y la verificación corre `pint --test` sobre todo el árbol. No hay `pint.json` en la raíz, así que aplica el preset Laravel. El texto parece cumplirlo: comas finales, `! ` con espacio y concatenación sin espacios. Aun así convendría añadir un respaldo: si Pint marca solo espacios en ese archivo, el constructor puede correr `tools/dev/test-aislado.sh ci_token --pint` y anotarlo en `reporte.md`, sin cambiar ningún token del código.

CRITICA: SIN_OBJECIONES
