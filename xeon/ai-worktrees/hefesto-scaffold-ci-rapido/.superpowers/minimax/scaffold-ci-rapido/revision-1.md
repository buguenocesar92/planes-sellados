Le reviso las verificaciones y el diff contra el plan; aquí va el resultado.

**Resultado:** las dos tareas cumplen el plan. Apruebo sin cambios bloqueantes; dejo dos detalles menores y dos riesgos para la publicación.

**Tarea 1 (todo el CI en ubuntu-24.04, sin el Xeon)**
- Los 24 jobs de los 14 workflows usan ahora `runs-on: ubuntu-24.04`. Se quitaron los comentarios del conmutador y no se tocaron `desplegar.yml` ni `migrar.yml`.
- `.github/actionlint.yaml` quedó solo con la etiqueta `isla-hefestoscaffold` y el comentario que pide el plan.
- `CiDelNucleoTest.php` sigue el plan: renombra la constante a `RUNS_ON_HOSPEDADO`, borra `JOBS_SOLO_EN_GITHUB` y su test, y actualiza título y mensaje.
- `check-toolchain-pins.test.sh:319-321` coincide con el texto del plan.
- `CiHospedadoSinXeonTest.php` coincide con el plan.
- Verificación: el rojo falló con 2 tests, como se esperaba; el verde y la comprobación de alcance salieron con código 0.

**Tarea 2 (ci.yml reutilizable)**
- `workflow_call` declara `COMPOSER_GH_TOKEN` como secreto opcional, y la concurrencia usa el grupo `ci-nucleo-…`.
- El job nuevo `estatico` va primero y no lleva `env` ni `services`. Pint, PHPStan y `composer audit` salieron de `tests`.
- En `estatico`, `tests` y `e2e`, un único paso recibe el token, con el texto exacto del plan y la expresión que se lo niega a los forks. El autoload se arma después, sin token.
- Pest quedó sin `env`. Los 5 checkouts llevan `persist-credentials: false`.
- El E2E cachea los navegadores con el id, la clave y la lógica de `install-deps` que pide el plan.
- Los ajustes en `WorkflowGeneraUnProyectoTest.php`, `probar-guardia-token.sh` (3 1 1, total 5) y `probar-auth-composer.sh` (punto 5 invertido para el Pest de `ci.yml`) se limitan a lo autorizado.
- Verificación: el rojo falló con 6 tests, como se esperaba. El verde y la comprobación de alcance salieron con 0.
- La verificación final también salió con 0: sin hallazgos de los escáneres ni de gitleaks, y GitHub marca 26 de 26 checks en verde sobre `1f0b424`, con el job nuevo «Pint + PHPStan + audit» en verde.

**Seguridad:** no veo inyección, secretos en el código ni `pull_request_target`, y nadie usa `secrets: inherit`. El token ya no llega a Pest ni a código de la rama: solo entra a la instalación, que corre sin scripts ni plugins, y dos guardias impiden que quede en `vendor`, en la caché o en el home de Composer. Que las PR del mismo repo reciban el token es el cambio de política que aprobó el coordinador.

**Detalles menores (no bloquean):**
- `tests/Generador/ImagenDelGatewayTest.php:88-89`: los comentarios dicen «GitHub hospedado» y no «ubuntu-24.04» como pide el plan. Los mensajes de las aserciones sí lo dicen.
- `tools/ci/probar-auth-composer.sh:300-306`: la rama `else` nunca se ejecuta, porque la marca de Pest solo se activa en `ci.yml`. Es inofensiva.

**Riesgos para la publicación (fuera del alcance del constructor):**
- El check nuevo «Pint + PHPStan + audit» no está entre los checks obligatorios de la protección de rama. Si no se agrega a `main` y `develop`, un fallo de PHPStan, Pint o del audit ya no bloquea el merge, cosa que antes sí hacía al ir dentro de «Pint + Pest».
- Al llamar `ci.yml` desde una app, el job `tests` crea la base de portabilidad y el E2E asume la estructura del scaffold. Hay que validarlo en el plan piloto de calify.

VEREDICTO: APROBADO
