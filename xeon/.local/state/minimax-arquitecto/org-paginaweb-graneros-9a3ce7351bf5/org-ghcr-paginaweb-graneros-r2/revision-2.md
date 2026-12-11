MiniMax hizo el código tal como lo pide el plan, pero la evidencia no alcanza para aprobar: el job «Pint + Pest» falla en GitHub y nadie lo ha diagnosticado.

**Lo que cumple el plan:**
- **Workflow:** `.github/workflows/desplegar.yml:248-249` agrega exactamente las dos líneas del paso 3. Tienen 4 espacios de sangría y van entre `runs-on` (`:247`) y `timeout-minutes` (`:250`). No cambió ningún otro job ni ninguna otra clave.
- **Test nuevo:** `tests/Unit/DespliegueExigeEnvironmentProduccionTest.php` coincide letra por letra con el contenido exigido en el plan. Sigue el estilo de los otros tests de `tests/Unit`: usa `dirname(__DIR__, 2)` y `Symfony\Component\Yaml\Yaml`, igual que `ImagenEnMinusculasTest.php:5,12`.
- **Rojo:** es válido. Hubo 1 fallo, justo «todo job que instala…», con `desplegar.yml:desplegar`, y 3 pasados (`verificacion.txt:31`). Corrió una sola vez.
- **Verde de la tarea 1 y tarea final:** salida 0, con 57 pasados (los 53 medidos en la base más los 4 nuevos). Pint pasó, `lint-workflows rc=0`, y los dos escáneres no encontraron nada.
- **Alcance:** hay un solo commit y no hay merges. Solo cambian los 2 archivos permitidos y no quedan archivos sin rastrear. El mensaje del commit es el literal del plan y no atribuye nada a la IA.
- **Seguridad:** el cambio no agrega secretos, inyecciones ni hosts controlados por el cliente. Declarar el environment endurece el despliegue; con la política de ramas `develop`/`main`, `main` no queda bloqueado.

**CAMBIOS**

1. **`verificacion.txt:413-420`: el CI de GitHub falla y no hay diagnóstico.** El job «Pint + Pest» terminó en `failure` sobre `3150df3` (run `48629390264`, job `149448849797`) y el paso registró `exit=1`. Esto importa porque la regresión de los 6 tests de `tests/Feature` del plan (`CiE2eBloqueaEnPushAMainTest`, `DespliegueVuelveAtrasTest`, `DespliegueSinDependenciaDelRegistroTest`, `NingunJobFijoEnGithubTest`, `PaquetePrivadoEnCiYDespliegueTest` y `ShieldNoReescribeLasPoliciesTest`) no se demostró en local. Allí los 54 casos de esos archivos dan advertencias `file_get_contents(...)`, no aprobados (`verificacion.txt:43-133`). Así, el único lugar donde esos tests corren de verdad es el CI, y está en rojo. Para pasar falta un dato:
   - Anexar con `verificar.sh` el log del job fallido (`gh run view 48629390264 --log-failed`), con los nombres de los tests que fallan.
   - Si la falla ya existe en develop: anexar también el resultado del mismo job sobre `88d7eb0` o `97895d5`, que muestre el mismo fallo, y dejarlo reportado como algo ajeno a este cambio.
   - Si la causa es este diff (por ejemplo, un test que lee las claves del job `desplegar`, o funciones globales repetidas al cargar toda la suite): corregirlo con un commit nuevo, sin relajar aserciones, y volver a correr `ci-github.sh` hasta obtener `exit=0`.

VEREDICTO: CAMBIOS
