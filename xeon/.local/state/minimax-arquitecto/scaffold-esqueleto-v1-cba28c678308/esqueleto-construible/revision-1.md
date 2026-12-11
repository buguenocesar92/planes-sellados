# Revisión 1 — panel MiniMax meticuloso (provisional)
## Revisor 1: criterios
## Revisión — ronda 1

### Criterios de aceptación, tarea por tarea

**Tarea 1 — la extensión del motor se declara** — CUMPLE.
- `composer.json:16` declara `ext-pdo_mysql`; `composer.lock` con `content-hash` recalculado y sección `platform` con la extensión (`composer.lock:59, 15099-15002`).
- El lock está de acuerdo con el manifiesto: lo prueba el test **preexistente** `tests/Generador/PaquetesEnLaOrganizacionTest.php:139-164`, que calcula el hash con el mismo algoritmo de Composer 2.11 y pasó en la suite completa (3907 verde). Es verificación independiente, no circular.
- `tools/aplicar-motor-db.php:317-336` suma `ext-pdo_pgsql` **sólo** en PostgreSQL (la rama mariadb sale antes, línea 44-47) y deja el lock de acuerdo (`tools/extensiones-del-motor.php:94-143`).
- Sin regresión de build: el `Dockerfile` instala los dos drivers (líneas 16 y 204-212) y el CI también (`ci.yml:46, 174`). El manifest de un proyecto PostgreSQL conserva `ext-pdo_mysql` (la portabilidad corre en MariaDB) y el CI de PostgreSQL no cambia su lista de extensiones → resuelve.
- Rojo de TDD reproducido en `verificacion.txt` (3 failed) ✓.

**Tarea 2 — el generador no entrega un esqueleto muerto** — CUMPLE.
- `generador/Consola/ComandoNew.php:113-119` (constante) y `:428-436` (comprobación); el destino se borra y se sale con error (`ComandoNew.php:404-412`).
- Test de la detección: `tests/Generador/EsqueletoConstruibleTest.php` (rojo: 5 failed) ✓. El proyecto generado real se comprueba en `tests/Generador/Nucleo/ComandoNewTest.php:349` ✓.
- Alcance: sólo afecta a `new` (`ComandoAdd` no llama a `problemasDeConjunto`) y todos los presets se apoyan en `completo`, así que las cinco piezas existen siempre ✓.

**Tarea 3 — la suite arranca el proyecto generado** — CUMPLE en local, **NO VERIFICADO en CI** (ítem 1).

**Fuera de alcance** — respetado: el diff no toca `.github/workflows/`, ni las apps `hefesto-app-*` ✓.

**Verificaciones** — Pint ✓, PHPStan nivel 8 sin errores ✓, suite completa 3907 verde / 15 omitidas / 1 riesgosa con el filtro (salida 0) ✓. El rojo ajeno está bien diagnosticado: lo confirmé en `vendor/hefesto/laravel-candados/src/Candados/ImagenDeProduccion.php:62-66` (regex `^\d+\.\d+\.\d+-php\d+\.\d+` que no acepta la variante `-builder-` de `Dockerfile:172`), y ni el `Dockerfile` ni el paquete están en el diff ✓.

### Ítems de CAMBIOS

1. **`tests/Generador/ElProyectoGeneradoArrancaTest.php:116-136` (con `tests/Pest.php:141-154`) — el test no puede pasar en el CI de una PR, y su diseño convierte ese impossibility en un rojo permanente.** El proyecto generado exige los repos vcs **privados** `hefesto-laravel-shared/ui/candados` (`composer.json:102-112`, `tools/usar-paquete-compartido.php:186`), y en una PR no hay credenciales: `ci.yml:205-229` exporta `COMPOSER_AUTH` sólo dentro de ese paso y el paso Pest (`ci.yml:278-279`) corre sin él; el propio repo lo dice en `generador.yml:171-183` ("Las PR no reciben credenciales para el repositorio privado shared") y `:224-239` ("una PR no recibe credenciales para los paquetes privados que declara el proyecto"). Con el diseño actual ("en el CI no se omite"), ese fallo de entorno se vuelve `RuntimeException` → el job `tests` queda rojo en cada PR, y el plan declara fuera de alcance cambiar el modelo de credenciales del CI, así que no hay arreglo dentro del alcance. **Falta**: (a) evidencia de que el `composer install` del proyecto generado resuelve en el CI de PR sin credenciales — hoy sólo podría sobrevivir por el caché de ficheros de Composer que deja caliente el paso anterior en el mismo runner, y eso hay que probarlo, no suponerlo (`~/.cache/composer` no está en el caché de actions: `ci.yml:51-57` cachea sólo `vendor`); o (b) el rediseño: que el camino de fallo de entorno omita también en CI, dejando el candado fuerte en el job `generado` de `generador.yml` (que sí tiene credenciales en push/manual); o (c) que el CI pase credenciales al subproceso sin romper el modelo "ningún código de la rama corre mientras el token existe".

2. **`tests/Generador/Nucleo/ayudas.php:11` — `use RuntimeException;` es un `use` no compuesto: PHP avisa en cada corrida.** Sale en la evidencia (`verificacion.txt`: *"The use statement with non-compound name 'RuntimeException' has no effect"*), y el suite tiene que hablar con honestidad. **Corrección**: borrar esa línea (la clase es global; `tests/Pest.php:53` la usa sin importarla).

3. **Funciones globales de test sin la guarda que el propio repo exige.** `tests/Generador/ElProyectoGeneradoArrancaTest.php:49` (`resumenSinCredenciales`) y `:60` (`esFallaDeEntorno`), `tests/Generador/EsqueletoConstruibleTest.php:30` (`esqueletoIncompleto`). La convención está escrita en el archivo que este mismo trabajo toco: `tests/Generador/Nucleo/ayudas.php:14-20` — "Pest carga todos los archivos de la suite en un solo proceso, así que una función global no puede definirse en dos tests: acá, con guarda". Una redeclaración es error fatal y tumba la suite entera. **Corrección**: mover las tres a `tests/Generador/Nucleo/ayudas.php` dentro de `if (! function_exists(...))` y hacer `require_once __DIR__.'/Nucleo/ayudas.php';` en los dos archivos (como ya hacen `ExtensionDelMotorEnElProyectoGeneradoTest.php:21` y `MotorPostgresTest.php:16`).

4. **`tests/Generador/EsqueletoConstruibleTest.php:23-27` — el `afterEach` borra todos los `/tmp/scaffold-esqueleto-*`, incluidos los de otra sesión.** Es exactamente el defecto que corrigió el commit 4a7e4ddb para el fixture del motor ("El afterEach borra sólo el directorio que el test creó: antes borraba todos los `/tmp/scaffold-motor-*` y `/tmp/scaffold-ext-*`, incluidos los de otra sesión"), repetido en un archivo nuevo de este mismo carril. **Corrección**: guardar el directorio creado en `$this->destino` y borrar sólo ése, con el patrón de `ExtensionDelMotorEnElProyectoGeneradoTest.php:23-33`.

5. **`tools/extensiones-del-motor.php:111-122` — el ancla acepta una línea sin coma final y el manifiesto se escribe sin validarlo.** La regex `"/^(?<sangria>[ \t]*)\"ext-[a-z0-9_]+\": \"\*\",?$/m"` casa con `"ext-pdo_mysql": "*"` sin coma; la inserción al lado deja JSON inválido, y el archivo se escribe igual. Hoy no muerde (`composer.json:16-17` trae la coma), pero el fallo aparecería después y como mensaje engañoso de `presets/completo/Preset.php:144-146` ("no declara ext-pdo_pgsql"). **Corrección**: exigir la coma en el ancla (`",$`) y/o validar con `json_decode` tras escribir y morir con mensaje propio.

6. **`tests/Generador/ElProyectoGeneradoArrancaTest.php:62` — `esFallaDeEntorno` incluye `404 Not Found` y `403 Forbidden`.** Un defecto del PROYECTO (un paquete inexistente, un repositorio mal declarado) produce los mismos mensajes: fuera del CI el test se omite y esconde justo lo que debe cazar. **Corrección**: dejar en el patrón de entorno sólo lo que sólo el entorno produce (`Could not authenticate`, `Failed to download`, `Connection timed out`, `Network is unreachable`, `Temporary failure in name resolution`, `curl error`) y tratar 401/403/404 como defecto del proyecto (la resolución del caso de credenciales en CI se decide en el ítem 1).

Lo demás que pedía el plan está bien: los tres archivos de test nuevos tienen su rojo reproducido antes del cambio (`verificacion.txt`), los escáneres estáticos dan 0 ALTO/0 MEDIO, y los cambios de alcance (extender la comprobación al manifiesto y su lock, `CHANGELOG.md`) están documentados y son coherentes con la Tarea 1.
## Revisor 2: seguridad
He revisado el diff completo contra el plan sellado, contrastando cada verificación con el código real. Resumen de lo que **sí** queda verificado:

- Las tres tareas existen y coinciden con el plan: `tests/Generador/ExtensionDelMotorEnElProyectoGeneradoTest.php`, `tests/Generador/EsqueletoConstruibleTest.php` (+ `generador/Consola/ComandoNew.php:113-119,432-436`) y `tests/Generador/ElProyectoGeneradoArrancaTest.php`. Los rojos de TDD están en `verificacion.txt` y son atribuibles al cambio (el rojo de Tarea 3 reproduce exactamente el fallo del ancla de `Exclusiones`).
- El algoritmo del `content-hash` de `tools/extensiones-del-motor.php:27-48` es el real de Composer 2.11.3: queda validado por un artefacto ajeno al cambio, el `composer.lock` del repo generado por Composer (`content-hash: f486e70f…`) y por `tests/Generador/PaquetesEnLaOrganizacionTest.php:139-164`, que compara lock y manifiesto con el mismo cálculo y pasa.
- Sin secretos en código ni en logs: la salida de Composer del test pasa por `resumenSinCredenciales()` (`ElProyectoGeneradoArrancaTest.php:49-57`) y el `composer install` usa `--no-scripts --no-plugins` (línea 117). Escáneres: 0 ALTO / 0 MEDIO.
- El rojo de `CandadosDelEcosistemaTest` («imagen base de FrankenPHP») **no** lo causa este carril: ni el `Dockerfile` ni `vendor/hefesto/laravel-candados` están en el diff (NO VERIFICADO por mí con una corrida en el commit base; consistente con el diff y con lo que dice el plan).

Pero hay un defecto que rompe el CI y una ruido de PHP introducidos:

---

## 1. [BLOQUEANTE] El test nuevo deja el job `tests` de CI rojo en todas las PR y en todos los pushes a `main`

**Dónde:** `tests/Generador/ElProyectoGeneradoArrancaTest.php:124-136` (con `tests/Pest.php:141-154`), `.github/workflows/ci.yml:64-88` y `.github/workflows/ci.yml:278-279`.

**Qué está mal:** el proyecto generado declara los paquetes privados `hefesto/laravel-shared` y `hefesto/laravel-ui` (VCS contra `github.com/Hefesto-spa/*`, `composer.json:21-22,100-113`), así que su `composer install` necesita credenciales. En el job `tests` de `ci.yml` **no las hay**: `COMPOSER_AUTH` se exporta únicamente dentro del paso «Instalar dependencias de Composer sin scripts ni plugins» (`ci.yml:64-88`) y el paso «Pest» (`ci.yml:278-279`) no lo hereda; `setup-php` además va con `github-token: ''` (`ci.yml:170-175`). El propio repo ya lo tiene escrito: `generador.yml:224-239` — «una PR no recibe credenciales para los paquetes privados que declara el proyecto» — por eso la instalación del proyecto generado en ese workflow corre **sólo** con `if: github.event_name != 'pull_request'`.

Con eso, en CI la instalación falla, `esFallaDeEntorno()` da true (línea 130) y `seOmitePorHerramientaAusente('red o credenciales de Composer')` (línea 133) **lanza** `RuntimeException` porque `CI=true` en los runners de GitHub (`tests/Pest.php:147-151`): el test falla, el job `tests` falla y el agregador `ci-listo` (`ci.yml:586-603`) deja la PR roja. Y no es una excepción de las PR: el push a `main` tampoco tiene token en ese paso, así que el CI queda rojo siempre. La suite local no lo revela porque la máquina de César sí tiene credenciales de Composer (la verificación muestra el test en verde).

**Corrección exacta:** distinguir «falta la herramienta» de «faltan las credenciales». En `ElProyectoGeneradoArrancaTest.php:130-136`, el fallo por red/credenciales debe ser una **omisión con motivo** (`$this->markTestSkipped(...)`), no el `seOmitePorHerramientaAusente()` que lanza en CI; el candado de «el proyecto roto no se esconde» lo sostiene el primer test (líneas 65-98), que corre siempre y no necesita red (esqueleto + lock de acuerdo con su manifiesto). Y `CHANGELOG.md:31-32` debe decir exactamente eso: hoy promete «Un fallo de red o de credenciales se omite fuera del CI y **falla dentro**», que es incompatible con el modelo de seguridad del CI y es lo que rompe el pipeline. Si la intención es que la instalación corra en CI, hace falta credencial en ese paso, y eso está declarado fuera de alcance en el plan: no pueden ser las dos cosas a la vez.

## 2. [MENOR] Warning de PHP nuevo en cada corrida de la suite

**Dónde:** `tests/Generador/Nucleo/ayudas.php:11`.

**Qué está mal:** `use RuntimeException;` en un archivo sin namespace: PHP 8.5 avisa «The use statement with non-compound name 'RuntimeException' has no effect» en cada arranque de la suite. Aparece en la evidencia, arriba de las dos corridas completas (`verificacion.txt`: «PHP Warning: The use statement with non-compound name 'RuntimeException' has no effect in …/tests/Generador/Nucleo/ayudas.php on line 11»). Es ruido nuevo en el repo y, además, el propio repo trata los warnings como señal (Pest 4 los reporta aparte).

**Corrección exacta:** borrar la línea 11. El archivo no declara namespace, así que `RuntimeException` ya resuelve a la clase global.

## 3. [MENOR] Funciones globales sin la guarda que el propio repo exige

**Dónde:** `tests/Generador/ElProyectoGeneradoArrancaTest.php:49-57` (`resumenSinCredenciales`) y `:60-63` (`esFallaDeEntorno`).

**Qué está mal:** la regla del repo está escrita en `tests/Generador/Nucleo/ayudas.php:14-20`: «Pest carga todos los archivos de la suite en un solo proceso, así que una función global no puede definirse en dos tests: acá, con guarda». El commit `4a7e4ddb` acababa de corregir exactamente eso en los tests del motor y este archivo nuevo reintroduce el patrón.

**Corrección exacta:** mover las dos funciones a `tests/Generador/Nucleo/ayudas.php` con `if (! function_exists(...))`, o envolverlas con la guarda en el propio archivo.

## 4. [MENOR] `afterEach` borra los temporales de otra sesión

**Dónde:** `tests/Generador/EsqueletoConstruibleTest.php:23-27`.

**Qué está mal:** borra **todos** los `/tmp/scaffold-esqueleto-*`, incluidos los que creó otra sesión. Es el mismo antipatrón que el commit `4a7e4ddb` acaba de corregir en los tests hermanos («El afterEach borra sólo el directorio que el test creó: antes borraba todos los /tmp/scaffold-motor-* y /tmp/scaffold-ext-*, incluidos los de otra sesión»).

**Corrección exacta:** guardar el directorio creado en `$this->destino` y borrar sólo ése en el `afterEach`, como hacen `tests/Generador/MotorPostgresTest.php:24-28` y `tests/Generador/ExtensionDelMotorEnElProyectoGeneradoTest.php` (tras el `File::deleteDirectory($this->dir)`).

## 5. [MENOR] El refactor de `MotorPostgresTest` deja copias del proyecto en `/tmp`

**Dónde:** `tests/Generador/MotorPostgresTest.php:18-28` y los tests que vuelven a llamar al helper (p. ej. `:31`, `:36`, `:40`, …).

**Qué está mal:** el `beforeEach` crea una copia y el `afterEach` borra sólo `$this->dir`; pero cada test crea **otra** copia dentro del cuerpo (`$dir = copiaDeUnProyectoParaElMotor();`), que nadie borra. Antes, el `afterEach` globbeaba `scaffold-motor-*` y las limpiaba todas. Resultado: ~9 copias del proyecto (cada una con su `composer.lock`, del orden de 600 KB) por corrida de suite, acumuladas en `/tmp` para siempre.

**Corrección exacta:** que `copiaDeUnProyectoParaElMotor()` registre los directorios que crea (p. ej. en una propiedad del test) y que el `afterEach` borre todos, o que los tests reutilicen `$this->dir` en vez de crear una segunda copia.

## 6. [MENOR] `esFallaDeEntorno()` es demasiado ancha: puede tapar un proyecto realmente roto

**Dónde:** `tests/Generador/ElProyectoGeneradoArrancaTest.php:62`.

**Qué está mal:** el patrón incluye `404 Not Found` y `403 Forbidden`, que son justo la respuesta de la API de GitHub para un repositorio **privado sin credenciales**… y también la respuesta para un paquete público que ya no existe, o un `require` mal escrito. Con la omisión (arreglo del ítem 1), un proyecto generado que no se puede instalar por un defecto propio pasaría por «fallo del entorno» y quedaría sin probar.

**Corrección exacta:** acotar el patrón a señales de credenciales/red (`Could not authenticate`, `requires authentication`, `Failed to download`/`curl error` de los repos privados de `Hefesto-spa`) y dejar fuera el 404/403 genérico; o, mejor, decidir la omisión por el motivo concreto (el `composer install` falló al resolver los repositorios privados) y no por una expresión global sobre la salida.

---

Sobre lo demás del carril: la comprobación de conjunto (Tarea 2) está bien planteada —exige las cinco piezas y borra el destino con `ErrorDeGeneracion`—, y `presets/completo/Preset.php:126-159` verifica que el lock del proyecto quede de acuerdo con su manifiesto **en el momento en que se aplica** el cambio de motor, que es el orden correcto (`generador/Generacion/Ejecutor.php:37-53` aplica y verifica paso por paso). La declaración de `ext-pdo_mysql` en el árbol base y `ext-pdo_pgsql` al pasar a PostgreSQL cumple el criterio de la Tarea 1, y el `content-hash`/`platform` del lock del repo quedaron regenerados (`composer.lock:59,66-70`).
## Revisor 3: tests
Revisión completa. Contrasté el plan, la evidencia y el código real del repo (leí `ComandoNew.php`, `Preset.php`, `aplicar-motor-db.php`, `extensiones-del-motor.php`, `ayudas.php`, los tres tests tocados, `ci.yml`, `generador.yml`, `Dockerfile`, `composer.json`, `docs/PAQUETE-COMPARTIDO.md` y `tests/Pest.php`).

**Lo que sí está bien y verifiqué:** Tarea 1 (`composer.json:16` declara `ext-pdo_mysql`; el lock trae `platform` y hash recalculados; `Dockerfile:16,204-206` ya instalan `pdo_mysql` y `pdo_pgsql` en las dos etapas → declarar `ext-pdo_pgsql` no rompe el build de la imagen). Tarea 2 (la comprobación está dentro de `problemasDeConjunto`, que `comprobarConjunto` (`ComandoNew.php:404-412`) usa para borrar el destino y salir con error; `composer.lock` no está excluido por `Exclusiones::delArbolBase`, así que viaja). Tarea 3 (el test existe, en grupo `lento`, y el CI corre ese grupo: `ci.yml:279` no filtra grupos; el rojo se reprodujo de verdad, `verificacion.txt:187-223`). El CHANGELOG es honesto con lo que dice `generador.yml` (genera en todas las ramas, instala fuera de las PR). La suite completa final está **verde**: `verificacion.txt:737-740` (3907 passed, 15 skipped, 1 risky, exit=0) — el §"Dos verificaciones en rojo" del plan quedó viejo.

Ahora los ítems.

---

## CAMBIOS

**1. El test de punta a punta va a dejar el CI del scaffold en rojo (o voluble según la caché).** `tests/Generador/ElProyectoGeneradoArrancaTest.php:116-136` + `.github/workflows/ci.yml:66-88,278-279`.
El paso «Pest» del job `tests` corre **sin credenciales de Composer**: el `export COMPOSER_AUTH` vive dentro del shell del paso anterior (`ci.yml:70`) y no sobrevive; el paso de autoload se llama explícitamente «sin token» y las guardas (`ci.yml:80-88`) verifican que el token no quede en el home de Composer. Pero el proyecto generado exige los paquetes **privados** `hefesto/laravel-shared` y `hefesto/laravel-ui` (`docs/PAQUETE-COMPARTIDO.md:33,77`: «privado: `composer install` exige un token de lectura»). El `composer install` del proyecto generado no puede resolverlos, y **las dos ramas del manejo de fallo son rojas en CI**: si la salida no casa con `esFallaDeEntorno` → `expect(false)->toBeTrue(...)` (`:131`) falla; si casa → `seOmitePorHerramientaAusente(...)` (`:133`) lanza `RuntimeException` porque `CI` está seteado (`tests/Pest.php:141-154`). El verde local no es reproducible en CI: acá la máquina tiene credenciales de la organización (por eso el test pasó en 15 s); en el runner, el resultado depende de si la caché de archivos de Composer quedó tibia — con la caché de `vendor` caliente (lo habitual), el paso de instalación previo no descarga nada, la caché de archivos queda vacía y el install del test tiene que bajar los paquetes privados **sin token** → rojo. Corrección esperada: el test tiene que separar «falta el token» (omitir, con mensaje explícito) de «el proyecto está roto» (fallar), y el CHANGELOG (`CHANGELOG.md:25-32`) tiene que decir que la instalación completa del proyecto generado la cubre el job `generado` de `generador.yml` (fuera de las PR, con token). La alternativa —darle credenciales al paso Pest— es exactamente el «modelo de seguridad del CI» que el plan declara fuera de alcance (`plan.md:59`): si el arquitecto la elige, tiene que venir con el cambio de CI y con sus guardas, porque el código de la rama pasaría a ver el token.

**2. «El lock está de acuerdo con su manifiesto» se comprueba contra el modelo del repo, no contra Composer (circular).** `tests/Generador/ElProyectoGeneradoArrancaTest.php:96` y `tools/extensiones-del-motor.php:27-48`.
El test compara el `content-hash` del lock con `hashDeContenidoDeComposer()`, que es **la misma función que la herramienta usa para escribirlo**: si el modelo del algoritmo no fuera el de `Locker::getContentHash()` real, el test pasa en verde y el `composer install` del proyecto avisaría «The lock file is not up to date with the latest changes in composer.json» — el síntoma exacto que el CHANGELOG (`CHANGELOG.md:16-20`) dice haber arreglado. NO VERIFICADO: que el modelo (que incluye `config.policy`) sea el de Composer 2.11 — no hay `composer/composer` en `vendor/` para contrastarlo. El repo sí tiene el mismo modelo en `tests/Generador/PaquetesEnLaOrganizacionTest.php:139-164`, que valida el lock del propio scaffold, así que es consistente con la convención del repo, pero no es una prueba. Corrección esperada: el test que ya corre `composer install` (`:116-136`) debe **afirmar que la salida NO contiene «not up to date»** (o ejecutar `composer validate` en el proyecto generado y afirmar que no reporta el lock desfasado). Un lock desfasado **no** hace fallar a `composer install` (avisa e instala lo que el lock dice), así que hoy la comprobación no puede detectarlo. Si el modelo resultara no ser el de Composer, hay que corregir `hashDeContenidoDeComposer()` y regenerar el lock del scaffold con Composer real, no con la función.

**3. `use RuntimeException;` produce un warning de PHP en cada corrida de la suite.** `tests/Generador/Nucleo/ayudas.php:11`.
Está en la evidencia (`verificacion.txt:426`: «PHP Warning: The use statement with non-compound name 'RuntimeException' has no effect»). El archivo no declara namespace, así que el `use` no hace falta; Pint y PHPStan no lo detectan. Corrección: borrar esa línea (`RuntimeException` es global).

**4. El `afterEach` del test nuevo borra los `/tmp` de otras sesiones.** `tests/Generador/EsqueletoConstruibleTest.php:23-27`.
Borra **todos** los `/tmp/scaffold-esqueleto-*`, incluidos los de otra sesión. Es exactamente el patrón que este mismo carril arregló en el commit `4a7e4ddb` («El afterEach borra sólo el directorio que el test creó: antes borraba todos los /tmp/scaffold-motor-* y /tmp/scaffold-ext-*, incluidos los de otra sesión») y que dejó en el archivo nuevo. El repo tiene antecedentes de que eso produce flakes (otra sesión borrando `/tmp/scaffold-imports-*`). Corrección: borrar sólo el directorio que creó el test, como en `ElProyectoGeneradoArrancaTest.php:41-43` y `MotorPostgresTest.php:24-28`.

**5. El refactor del fixture dejó fugando los directorios que él mismo crea.** `tests/Generador/MotorPostgresTest.php:18-28` y las llamadas `copiaDeUnProyectoParaElMotor()` de cada test (`:31,54,68,…`).
El `beforeEach` crea una copia (que el `afterEach` borra) y **cada test crea otra que nadie borra**: 8 directorios por corrida, cada uno con una copia del `composer.lock` del scaffold (~600 KB) → varios MB que quedan en `/tmp` para siempre. El `afterEach` viejo borraba todos los `/tmp/scaffold-motor-*` y no fugaba nada. Corrección: que el helper registre los directorios que crea y el `afterEach` borre esos, o que los tests usen `$this->dir`.

**6. Funciones globales sin guarda en los tests nuevos.** `tests/Generador/ElProyectoGeneradoArrancaTest.php:49,60` y `tests/Generador/EsqueletoConstruibleTest.php:30`.
La convención está escrita en el archivo que este carril reformó (`tests/Generador/Nucleo/ayudas.php:14-20`: «Pest carga todos los archivos de la suite en un solo proceso, así que una función global no puede definirse en dos tests: acá, con guarda») y el commit `4a7e4ddb` la aplicó justamente a `MotorPostgresTest`. Hoy no hay colisión (la suite corre), pero el patrón queda sin cumplir justo en los archivos nuevos, y una redeclaración es fatal en Pest. Corrección: mover `resumenSinCredenciales`, `esFallaDeEntorno` y `esqueletoIncompleto` a `tests/Generador/Nucleo/ayudas.php`, con `function_exists`.

**7. `declararExtensionDelMotor` puede escribir un manifiesto inválido y dejar el proyecto corrupto.** `tools/extensiones-del-motor.php:111-122`.
El ancla `'/^(?<sangria>[ \t]*)"ext-[a-z0-9_]+": "\*",?$/m'` acepta una línea **sin** coma final (la `,?` es opcional) y el reemplazo inserta la extensión nueva después, con coma: si la extensión emparejada es la última del bloque `require`, el resultado queda sin coma entre las dos entradas → JSON inválido. Y el archivo se escribe **antes** de calcular el hash (`:122` antes de `:126`), así que el proyecto queda con el manifiesto roto y el error que se ve es «No se pudo leer el manifiesto … como JSON», que no dice nada del ancla. Hoy no se dispara (`composer.json:16` va seguida de coma), pero la herramienta existe justo para editar manifiestos que pueden cambiar de forma. Corrección: normalizar la coma (asegurarla en la línea emparejada antes de insertar) o insertar la entrada nueva **antes** de la emparejada, y validar el JSON del manifiesto antes de escribirlo.

**8. La herramienta se retira en silencio si el manifiesto ya menciona la extensión, dejando el lock sin sincronizar.** `tools/extensiones-del-motor.php:106-108`.
`if (str_contains($manifiesto, '"'.$extension.'"')) return;`. Si el manifiesto ya declara `ext-pdo_pgsql` pero su lock está desfasado o su `platform` no la trae, la herramienta no hace nada y el `comprobar` del preset (`presets/completo/Preset.php:147-157`) falla después con un mensaje que culpa a la herramienta. Corrección: en vez de volver, comprobar y sincronizar el lock aunque la extensión ya esté declarada.

**9. `esFallaDeEntorno` es demasiado ancha y puede silenciar un proyecto roto.** `tests/Generador/ElProyectoGeneradoArrancaTest.php:62`.
Incluye «404 Not Found» y «403 Forbidden». Un 404 al bajar un paquete (una dependencia que cambió de URL, una versión que ya no existe) **no** es un problema del entorno: es del proyecto. Fuera del CI ese fallo se **omite** (`:134`) y el test queda verde sin comprobar nada — justo el «verde falso» que describe `.ai/rules/tests.md`. Corrección: separar el patrón de credenciales/red (401/403 de la API de GitHub, «could not be found … token», timeouts) del 404 de un paquete, y tratar el 404 de paquete como fallo del proyecto.

---

**Observaciones (no requieren cambios):** el plan quedó desactualizado en su §"Dos verificaciones en rojo" — la evidencia final es verde (`verificacion.txt:737-740`); el rojo de `CandadosDelEcosistemaTest` que el plan describe ya no está en el estado final. La sección `## Fuera de alcance` se respeta: no se tocaron las 27 apps `hefesto-app-*` ni el modelo de seguridad del CI (aunque el ítem 1 lo tensiona). El refactor de `Preset.php` (extraer `comprobarElMotorEnPostgres`) no cambia comportamiento. Sin secretos, sin inyección, sin IDOR/SSRF en el diff: los `Process` van con argv (sin shell) y la redacción de credenciales (`:49-57`) es razonable.
VEREDICTO: CAMBIOS
