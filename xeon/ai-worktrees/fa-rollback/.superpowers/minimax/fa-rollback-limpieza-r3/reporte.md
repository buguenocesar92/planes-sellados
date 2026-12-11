# Reporte r3

Commit de cierre: fd147c5 fix(ghcr): la limpieza solo corre a mano y por omisión simula, sin cron

## Salidas finales (tal cual)

### a
```

   PASS  Tests\Unit\VueltaAtrasPullMissingTest
  ✓ it la vuelta atrás levanta la imagen anterior con --pull missing     0.02s  
  ✓ it solo la vuelta atrás usa --pull missing: el despliegue normal si… 0.01s  
  ✓ it si el registro ya no tiene la imagen anterior, la vuelta atrás u… 0.13s  
  ✓ it un despliegue sano no usa --pull missing                          0.12s  

   PASS  Tests\Unit\LimpiezaGhcrTest
  ✓ it la limpieza solo corre a mano: sin schedule ni cron               0.01s  
  ✓ it por omisión simula: solo borra quien desmarca simular a mano, y los comentarios no prometen cron
  ✓ it con dueño organización lista los paquetes por /orgs               0.04s  
  ✓ it con dueño usuario lista los paquetes por /users                   0.04s  
  ✓ it si no puede consultar el tipo de dueño falla sin listar ni borra… 0.02s  
  ✓ it con un tipo de dueño inesperado falla sin listar ni borrar nada   0.01s  
  ✓ it borrar usa el mismo prefijo que listar y no queda ningún /users/$OWNER fijo

   PASS  Tests\Unit\ImagenEnMinusculasTest
  ✓ it ningún env: arma la imagen con github.repository tal cual
  ✓ it ningún env: global, de job ni de paso declara IMAGEN
  ✓ it construir y desplegar fijan IMAGEN en minúsculas antes de usarla with ('construir')
  ✓ it construir y desplegar fijan IMAGEN en minúsculas antes de usarla with ('desplegar')

   WARN  Tests\Feature\DespliegueVuelveAtrasTest
  ! it un despliegue sano deja la imagen nueva, el checkout del SHA y l… 0.66s  
  ! it vuelve a la versión anterior y verifica su salud si falla el pas… 0.11s  
  ! it vuelve a la versión anterior y verifica su salud si falla el pas… 0.12s  
  ! it vuelve a la versión anterior y verifica su salud si falla el pas… 0.12s  
  ! it vuelve a la versión anterior y verifica su salud si falla el pas… 0.13s  
  ! it vuelve a la versión anterior y verifica su salud si falla el pas… 0.25s  
  ! it vuelve a la versión anterior y verifica su salud si falla el pas… 0.16s  
  ! it si se migró y algo falla después, avisa que el esquema NO vuelve… 0.14s  
  ! it si el sitio nuevo no responde vuelve, y avisa si la versión ante… 0.25s  
  ! it un workflow_run con un SHA que no es posterior a lo desplegado s… 0.05s  
  ! it un workflow_run con un SHA posterior a lo desplegado se desplieg… 0.15s  
  ! it el workflow_dispatch despliega aunque el SHA no sea posterior: e… 0.14s  
  ! it si git no puede comparar los commits, falla antes de cualquier c… 0.05s  
  ! it el preflight de arranque corre con la imagen nueva antes de leva… 0.14s  
  ! it si el preflight falla aborta sin migrar ni tocar el sitio → file… 0.07s  
  ! it si el preflight falla en el primer despliegue no intenta volver…  0.07s  
  ! it un .env con sintaxis inválida detiene el preflight sin imprimir…  0.08s  
  ! it un preflight que falla por una variable sigue diciendo cuál corr… 0.08s  
  ! it un preflight correcto deja seguir el despliegue → file_get_conte… 0.17s  
  ! it tras vaciar la caché deja el latido del vigilante, sin enviar av… 0.13s  
  ! it si no se puede dejar el latido, avisa y el despliegue sigue sin…  0.13s  
  ! it la vuelta atrás también deja el latido después de vaciar la cach… 0.16s  

   WARN  Tests\Feature\WorkflowDeDespliegueTest
  ! it el workflow de despliegue existe y es válido → file_get_contents… 0.05s  
  ! it no lleva ningún secreto escrito dentro → file_get_contents(/home… 0.04s  
  ! it el despliegue no se dispara hasta que el servidor esté preparado… 0.03s  
  ! it no queda ningún nombre del sistema del que se copió → file_get_c… 0.03s  
  ! it el job desplegar se salta mientras RUTA_DESPLIEGUE no esté defin… 0.04s  
  ! it el deploy solo corre migrate --force detrás de la compuerta APLI… 0.04s  
  ! it el despliegue comprueba el arranque de la imagen nueva antes de…  0.04s  
  ! it respalda solo la base de datos y nunca pasa --force → file_get_c… 0.04s  
  ! it el entrypoint de producción no migra: solo informa migrate:statu… 0.04s  
  ! it el worker de producción usa el entrypoint que prepara .env y sec… 0.04s  
  ! it app y worker no pueden adquirir nuevos privilegios → file_get_co… 0.04s  

   WARN  Tests\Feature\HigieneDeWorkflowsTest
  ! it cada workflow declara permisos de solo lectura a nivel de archiv… 0.06s  
  ! it solo los jobs que publican imágenes piden escritura, y solo sobr… 0.04s  
  ! it las acciones de terceros van clavadas a un commit → file_get_con… 0.03s  
  ! it gitleaks se instala verificando su checksum → file_get_contents(… 0.03s  
  ! it la limpieza de GHCR limpia el paquete del repositorio donde corr… 0.03s  
  ! it el paso del emulador de Firestore no esconde sus fallos → file_g… 0.04s  

   WARN  Tests\Feature\HigieneDeDespliegueTest
  ! it la imagen no se lleva credenciales ni historial → file_get_conte… 0.04s  
  ! it la imagen no se lleva el token de los paquetes privados ni sesio… 0.03s  
  ! it el candado del despliegue también busca el token de composer → f… 0.03s  
  ! it el README dice las versiones que el repo tiene de verdad → file_… 0.04s  
  ! it el .env de ejemplo no trae ninguna clave de aplicación → file_ge… 0.03s  
  ! it en desarrollo la contraseña de plantilla no molesta → file_get_c… 0.03s  
  ! it en desarrollo la contraseña de plantilla de los respaldos no mol… 0.03s  
  ! it el .env de ejemplo ya no trae una contraseña de respaldos de pla… 0.03s  
  ! it el candado no tumba el build de la imagen → file_get_contents(/h… 0.03s  
  ! it el .env de ejemplo declara las variables que config/ necesita pa… 0.03s  
  ! it desplegar.yml exporta APP_IMAGE antes de cualquier uso de $COMPO… 0.03s  
  ! it los respaldos avisan a la dirección configurada y se guardan en…  0.03s  
  ! it la imagen base de FrankenPHP está fijada a una versión parcheada… 0.03s  
  ! it la etapa final parte de la base municipal parchada, no del Frank… 0.04s  
  ! it fija por digest la imagen de la herramienta de extensiones PHP d… 0.04s  
  ! it la imagen sabe decir si está sana, y lo dice con una shell → fil… 0.04s  

   WARN  Tests\Feature\ComposerEnElBuildTest
  ! it vendor/ se compila en su propia etapa del Dockerfile, no en el a… 0.04s  
  ! it el entrypoint de producción no vuelve a instalar composer al arr… 0.03s  
  ! it el compose de producción ya no pasa el token de composer por env… 0.03s  
  ! it el workflow de despliegue pasa el token de composer como secreto… 0.04s  

   WARN  Tests\Feature\DespliegueEsperaAlCiTest
  ! it la isla autentica la descarga privada con un token temporal de s… 0.04s  
  ! it el despliegue NO se dispara con el push a main: espera a que el…  0.05s  
  ! it la construcción solo sigue si el CI de ese commit terminó en suc… 0.03s  
  ! it Dependabot no va al runner autoalojado que publica la imagen → f… 0.04s  
  ! it el despliegue usa el commit que pasó el CI, no la punta de main…  0.04s  
  ! it el redespliegue manual también exige un CI verde para ese commit… 0.03s  
  ! it ningún paso run interpola secretos: van por env → file_get_conte… 0.04s  
  ! it dos despliegues no se pisan: la concurrencia es fija y no cancel… 0.04s  
  ! it :latest solo se mueve si el SHA sigue siendo la punta de main, e… 0.04s  
  ! it el paso de despliegue sabe qué evento lo disparó → file_get_cont… 0.04s  

   PASS  Tests\Unit\TokenDeComposerSinDiscoTest
  ✓ it ningún workflow guarda credenciales de Composer en disco          0.03s  
  ✓ it setup-php no recibe ningún token, porque si lo recibe lo escribe… 0.01s  
  ✓ it cada paso que descarga paquetes con Composer recibe el token por… 0.01s  
  ✓ it COMPOSER_AUTH no se declara a nivel de workflow ni de job: solo…  0.01s  
  ✓ it la etapa vendor no copia el secreto ni lo guarda con composer config
  ✓ it un token crudo llega a composer install como COMPOSER_AUTH y no…  0.02s  
  ✓ it un auth.json completo llega tal cual como COMPOSER_AUTH y no toc… 0.01s  
  ✓ it sin secreto, o con el placeholder vacío, instala sin COMPOSER_AUTH with dataset "sin archivo"
  ✓ it sin secreto, o con el placeholder vacío, instala sin COMPOSER_AUTH with dataset "archivo vacío"

   PASS  Tests\Unit\WorkflowRunRamaRealTest
  ✓ it el evaluador lee como GitHub: la condición vieja no se cumple co… 0.01s  
  ✓ it tras el CI verde de main llega hasta instalar aunque la rama por defecto sea develop
  ✓ it ninguna expresión del workflow depende de cuál sea la rama por defecto del repositorio
  ✓ it a mano solo instala desde main
  ✓ it sin RUTA_DESPLIEGUE no instala, ni tras el CI ni a mano

   WARN  Tests\Feature\Integracion\MigracionDeSeudonimizacionPendeTest
  ! it la seudonimización del registro de accesos queda para aplicar a…  0.04s  

  Tests:    70 warnings, 29 passed (1151 assertions)
  Duration: 5.89s

```

### b
```
rc=0   Tests:    70 warnings, 29 passed (1151 assertions)
```

### e
```
red-team-fuzzer — escáner estático de patrones de seguridad (no hace fuzzing)
Objetivo: /home/cesar/ai-worktrees/fa-rollback
Alcance:  diff contra 0cf0fae379f6 · 4 archivos analizados
Hallazgos: 0 ALTO, 0 MEDIO

Resultado: sin hallazgos en las reglas estáticas (esto no prueba ausencia de vulnerabilidades).
```

### f
```
universal-pattern-detector — olores de código (heurísticas) + semgrep local opcional
Objetivo: /home/cesar/ai-worktrees/fa-rollback
Alcance:  diff contra 0cf0fae379f6 · 0 archivos analizados · semgrep: /home/cesar/.config/universal-pattern-detector/semgrep-rules.yml
Hallazgos: 0 ALTO, 0 MEDIO, 0 BAJO

Sin hallazgos (heurísticas limitadas: esto no certifica calidad ni seguridad).
```

## Sin probar
Ningún test local prueba que `--pull missing` gane sobre `pull_policy: always`: los tests usan un `docker` falso. Queda sin probar hasta la primera vuelta atrás real o una prueba con un daemon de verdad. El fallo original **no se reprodujo** con un daemon real (el test 3 lo supone).

«si la copia local se podó y el registro tampoco la tiene, Compose intenta construir la imagen en el servidor (`build:` de `docker-compose.yml:9,63`). Añadir `--no-build` a la vuelta atrás queda como mejora aparte»

PHPStan nivel 8 y las suites completas van al CI de GitHub sobre el commit publicado; no se corrieron en local.

## Prerrequisitos para César
- Compose v2 con `up --pull` en el servidor.
- La imagen `ghcr.io/graneros-municipalidad/ferias-api-graneros:<SHA en pie>` debe existir tras el cambio de dueño (o hacer un `docker tag`).
- Para borrar con `/orgs/…`, el repo debe tener rol **Admin** sobre el paquete en «Manage Actions access» de GHCR (o definir `GHCR_LIMPIEZA_TOKEN`); si no, la primera ejecución con `simular=false` deja avisos «No se pudo borrar…» y el job queda verde sin borrar nada.

## Evidencia heredada de r2
```
1:### VERIFICAR inicio tarea=1 rojo=1 cmd=/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest tests/Unit/VueltaAtrasPullMissingTest.php
352:### VERIFICAR inicio tarea=2 rojo=1 cmd=/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest tests/Unit/LimpiezaGhcrTest.php
511:### VERIFICAR inicio tarea=3 rojo=1 cmd=/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest tests/Unit/LimpiezaGhcrTest.php
---
59:### VERIFICAR inicio tarea=1 rojo=0 cmd=/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest tests/Unit/VueltaAtrasPullMissingTest.php
438:### VERIFICAR inicio tarea=2 rojo=0 cmd=/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest tests/Unit/LimpiezaGhcrTest.php
567:### VERIFICAR inicio tarea=3 rojo=0 cmd=/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest tests/Unit/LimpiezaGhcrTest.php
---
53:  [90mTests:[39m    [31;1m2 failed[39;22m[90m,[39m[39m [39m[32;1m2 passed[39;22m[90m (8 assertions)[39m
67:  [90mTests:[39m    [32;1m4 passed[39;22m[90m (10 assertions)[39m
181:  [90mTests:[39m    [33;1m70 warnings[39;22m[90m,[39m[39m [39m[32;1m18 passed[39;22m[90m (1111 assertions)[39m
186:rc=0   Tests:    70 warnings, 18 passed (1111 assertions)
432:  [90mTests:[39m    [31;1m4 failed[39;22m[90m,[39m[39m [39m[32;1m1 passed[39;22m[90m (8 assertions)[39m
447:  [90mTests:[39m    [32;1m5 passed[39;22m[90m (16 assertions)[39m
500:  [90mTests:[39m    [33;1m21 warnings[39;22m[90m,[39m[39m [39m[32;1m14 passed[39;22m[90m (639 assertions)[39m
559:  [90mTests:[39m    [31;1m2 failed[39;22m[90m,[39m[39m [39m[32;1m5 passed[39;22m[90m (19 assertions)[39m
578:  [90mTests:[39m    [32;1m7 passed[39;22m[90m (30 assertions)[39m
```

El bloque `tarea=3 rojo=0` de `verificacion.txt:565-566` (exit=1) es el control contradictorio de r2; lo sustituye el control de claves YAML de la Tarea 1 de r3.

- «`volver_atras()` anuncia "El sitio volvió…" aunque el `up` falle (`set +e`, `desplegar.yml:353`, aviso en `:379`); que revise el código de salida queda como mejora aparte.»
- «Los paquetes del dueño anterior (`ghcr.io/muni-graneros/…`) quedan fuera de la limpieza: solo actúa sobre `ghcr.io/<dueño actual>/<repo>`.»
- «`SIMULAR` usa `format('{0}', inputs.simular) == 'false'` porque en Actions `null == false` es verdadero: sin eso, un input ausente borraría.»
