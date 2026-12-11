No edité nada. El plan acierta en la causa de los tres fallos, pero tiene huecos que un implementador sin criterio propio ejecutaría mal. Encontré 11 objeciones.

## Lo que comprobé que está bien
- **Causa del test que falla:** `limpieza-ghcr.yml:62-70` llama a `gh api users/$OWNER --jq .type`. El `gh` falso (`escaneo-archivos-graneros/tests/Unit/LimpiezaGhcrTest.php:152-162`) responde a esa llamada con el listado de versiones, y el script cae en `*) ::error::`. El diagnóstico es correcto.
- **Test de referencia:** existe. `~/ai-worktrees/org-licencias-graneros/tests/Unit/LimpiezaGhcrTest.php:140-219` ya trae `FAKE_TIPO`, `FAKE_TIPO_FALLA`, `FAKE_LLAMADAS` y `$entornoExtra`.
- **Otros `LimpiezaGhcrTest.php`:** en `firma`, `mensajeria`, `personas` y `registro-accesos` no hay ninguno. Solo existe el de escaneo.

## Objeciones

1. **Tarea 1: su verificación no comprueba nada útil.** El comando solo corre `php -l` y un `grep "FAKE_TIPO\|\.type"`. Basta escribir la palabra `FAKE_TIPO` en un comentario para pasarlo, y en `escaneo-archivos-graneros/` no hay `vendor/bin/pest`, así que Pest no puede correr en local.
   **Corrección:** que la verificación compruebe la presencia de `FAKE_TIPO_FALLA`, `FAKE_LLAMADAS`, `'/orgs/muni-graneros/packages/'` y una llamada a `correrLimpiezaGhcr(` con `'false'` como quinto argumento. Además, ordenar que el `gh` falso sea una copia literal de la referencia (`org-licencias-graneros/.../LimpiezaGhcrTest.php:154-174`), comparada con `diff`.

2. **Tarea 1: el caso del borrado no puede pasar en modo simular.** «Exige que el borrado vaya a `/orgs/<dueño>/packages/`», pero con `SIMULAR=true` el script no borra nada (`limpieza-ghcr.yml:184`). Si el implementador copia los casos existentes, que usan `'true'` (líneas 263 y 289), su caso nuevo no verá ningún borrado.
   **Corrección:** decir explícitamente que ese caso corre con `$simular = 'false'`. Debe exigir que `borrados` no quede vacío y que cada línea contenga `-X DELETE /orgs/muni-graneros/packages/container/paquete-de-prueba/versions/`. También que `llamadas` incluya el listado `/orgs/.../versions?per_page=100` y ninguna llamada a `/users/`.

3. **Tarea 1: falta el caso de dueño tipo usuario.** El plan solo prueba `Organization`.
   **Corrección:** añadir un caso con `FAKE_TIPO=User` que exija rutas `/users/muni-graneros/` y ninguna `/orgs/`. Así se cubren las dos ramas del `case` (`limpieza-ghcr.yml:67-68`).

4. **Tarea 2: verifica la versión, no lo que hace fallar el CI.** El CI bloquea con `composer audit --no-dev --format=plain` (`.github/workflows/ci.yml:179`). Comprobar solo `filament/filament >= 3.3.59` puede quedar en verde mientras siguen rojos `filament/forms` o `filament/tables`, u otro aviso nuevo.
   **Corrección:** cambiar el comando por `bash -c 'cd personas-graneros && composer audit --locked --no-dev --format=plain'`, que lee solo el lock y no necesita `vendor`. Correrlo primero con `--rojo`. El chequeo de versión puede quedar como complemento.

5. **Tarea 2: `composer update` necesita acceso al paquete privado.** Aun con `--no-install`, Composer tiene que leer el repo VCS privado `https://github.com/muni-graneros/laravel-muni-shared.git` (`personas-graneros/composer.json:97-101`). También comprueba los requisitos de plataforma contra el PHP local. El CI usa `COMPOSER_AUTH` y PHP 8.4 con extensiones fijas (`ci.yml:126-156`). El plan no dice qué hacer si falta autenticación o extensiones, y el implementador podría improvisar con `--ignore-platform-reqs` o escribiendo un token en `auth.json`.
   **Corrección:** indicar que la autenticación debe estar ya configurada fuera del repo y que, si falla, se detenga y lo reporte. Nunca crear `auth.json`, nunca escribir tokens y nunca usar `--ignore-platform-reqs`. Como mucho, `--ignore-platform-req=ext-*` para extensiones concretas, anotado en el commit. Antes del commit, exigir que `composer.json` no cambie: `git diff --exit-code personas-graneros/composer.json`.

6. **Tarea 3: `min-release-age=14` puede impedir los arreglos.** `deploy/monitoreo/imagen/.npmrc:2` lo fija. Los arreglos de CVE publicados en diciembre (por ejemplo `engine.io` 6.6.12, `ws` 7.5.14/8.23.0, `cross-spawn` 7.1.0 o `tar` 8.0.0) pueden tener menos de 14 días hoy, 3 de diciembre. En ese caso npm se niega a resolverlos o resuelve versiones viejas, y el implementador decidirá solo si apaga el candado.
   **Corrección:** el arquitecto debe decidirlo en el plan. Mi propuesta: no tocar `.npmrc`, y si alguna versión no tiene 14 días, parar y reportar con su fecha de publicación (`npm view <pkg>@<v> time`). La alternativa es autorizar `--min-release-age=0` solo en esa resolución y anotarlo en `PARCHES.md`.

7. **Tarea 3: falta identificar el quinto paquete, y el implementador escribiría su propia verificación.** Leer el log necesita `gh` con el token de `muni-graneros` (regla fija de cuentas), y «agrega su propio comando de verificación» deja el criterio de aceptación en manos de quien construye.
   **Corrección:** el arquitecto lee el log del job 143288416966 antes de sellar. Luego escribe el nombre, la versión, el CVE y el arreglo del quinto paquete, e incluye su condición en el comando `node -e` del plan.

8. **Tarea 3: el comando acepta `cross-spawn` 6.x sin justificación.** La condición `!(x.startsWith("6.")&&!lt(x,"6.0.7"))` da por buena cualquier 6.x desde la 6.0.7. Trivy indica el arreglo en 7.1.0, y nada respalda que la rama 6 esté corregida para CVE-2026-137199.
   **Corrección:** quitar esa excepción y exigir `cross-spawn >= 7.1.0` en todas las entradas. Si una dependencia exige la rama 6 y Trivy no la marca, el arquitecto lo documenta con la salida de Trivy.

9. **Tarea 3: nada comprueba que `package.json` y el lock coincidan.** El build corre `npm ci` (PARCHES.md:28), que falla si `package.json` y `package-lock.json` no cuadran. El comando del plan solo lee el lock.
   **Corrección:** añadir a la verificación una segunda resolución que no cambie nada: `cd deploy/monitoreo/imagen && npm install --package-lock-only --omit=dev --ignore-scripts && git diff --exit-code package-lock.json`. Fijar también la versión exacta de npm (PARCHES.md:28 dice 10.9.8, no «10.x») y comprobarla con `npm --version` antes de empezar.

10. **Tarea 3: `PARCHES.md` quedaría con verificaciones que nadie hizo.** El plan pide llenar la columna «Cómo se verificó», que hoy describe pruebas con `probar-local.sh`, `npm ci` y un SQLite real. Pero prohíbe Docker y `npm ci`, así que el implementador escribiría pruebas que no corrió. `tar` 6→7 se justificó probando que `@louislam/sqlite3` instala su binario con `node-pre-gyp` (PARCHES.md:68-76). Para `tar` 8 no hay ninguna evidencia.
   **Corrección:** ordenar que esa columna diga «pendiente: compuerta y prueba de humo del CI del PR #142». Exigir además actualizar la línea de la base de Trivy (PARCHES.md:47-49) y la sección «Saltos de versión mayor» con el CHANGELOG de `tar` 8, citando su fuente. Si la prueba de humo falla por `tar` 8, la respuesta es volver a planificar, nunca suprimir el hallazgo.

11. **Hay una etiqueta reutilizada y una organización sin comprobar.** `imagen-monitoreo.yml:42` fija `ETIQUETA: 2.5.11-graneros.1`, y el plan prohíbe tocar el workflow. Al fusionar a `main`, esa etiqueta pasa a apuntar a otro contenido, y la isla, fijada por digest, necesita el digest nuevo. Además, el plan usa `-R Graneros-Municipalidad/plataforma-graneros`, mientras que `CLAUDE.md` y el test (`GITHUB_REPOSITORY_OWNER => 'muni-graneros'`, línea 196) usan `muni-graneros`.
   **Corrección:** en «Fuera de alcance», dejar escrito que la etiqueta se reutiliza a propósito o que se pasa a `graneros.2` en otro plan. Avisar a César que hay que actualizar `MONITOREO_IMAGEN_DIGEST` después de publicar. Para la verificación final, confirmar el dueño real con `git remote get-url origin` y usar `GH_TOKEN="$(gh auth token --user muni-graneros)"`.

CRITICA: OBJECIONES
