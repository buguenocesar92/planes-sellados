Revisé el plan contra el código del worktree, que hoy está en el commit 0aa7290 de la ronda 1. La idea central se sostiene: llevar la clave a `config/portal.php` y devolver `config/legal.php` tal como está en develop resuelve el fallo de CI. La guarda está en `tests/Feature/App/AltaTest.php:254-258` y solo vigila `config/legal.php`. El test 4 («abierto por configuración») falla si el middleware sigue leyendo `legal.registro_abierto`, así que detecta una migración a medias. Quedan tres objeciones:

1. **El comentario de `.env.example` seguirá nombrando el archivo viejo.** En `.env.example:291` dice `# Registro público (config/legal.php). Solo CIERRA: …`. El plan (línea 89) solo exige «un comentario de qué hace la variable», y como el bloque ya existe de la ronda 1, quien construya lo dejará igual. Ningún test lo detecta.
   **Corrección:** cambiar el criterio a «el comentario existente en `.env.example:291` cambia `config/legal.php` por `config/portal.php`; el resto del bloque, líneas 291-294, se conserva». Y agregar esta verificación:
   `bash $S/verificar.sh portal-registro-cerrado-r2 1 '! grep -n "config/legal.php" .env.example'` → 0.

2. **Los E2E locales y la CI no bloqueante quedarán con el registro cerrado, y el plan prohíbe arreglarlo.**
   - `e2e/bin/levantar-e2e:25-41` pasa las variables con `-e` (por ejemplo `TURNSTILE_ENABLED=false` en `:34`) pero no `PORTAL_REGISTRO_ABIERTO`. El contenedor lee el `.env` copiado de `.env.example`, que trae `false`.
   - El script aprueba los textos con `DemoPortalSeeder` (`:47`), así que antes el registro quedaba abierto. Ahora `/registro`, `/asistente` y `/app/estudio/nuevo` responderán 503, y esas rutas las usan `e2e/tests/portal/portal.ts:74`, `alta.spec.ts`, `estudio.spec.ts`, `a11y-portal.spec.ts` y `asistente.spec.ts`.
   - La línea 77 («Nada más») impide tocar ese script.
   - **Corrección:** sumar `e2e/bin/levantar-e2e` a la lista de archivos de la Tarea 1, con el criterio «agregar `-e PORTAL_REGISTRO_ABIERTO=true \` inmediatamente después de `-e TURNSTILE_ENABLED=false \` (`:34`)». Verificación: `bash $S/verificar.sh portal-registro-cerrado-r2 1 'grep -q -- "-e PORTAL_REGISTRO_ABIERTO=true" e2e/bin/levantar-e2e'` → 0.
   - También hay que incluir ese archivo en el `--only` del commit. En la CI, `ci.yml:371-379` hace `cp .env.example .env` para el job E2E. Ese paso no bloquea (`ci.yml:454-456`, `continue-on-error: true`), pero agregar ahí un `sed` que deje `PORTAL_REGISTRO_ABIERTO=true` mantiene útiles esas corridas. El plan debe decidir esto de forma explícita, sea dentro del alcance o en «Fuera de alcance».

3. **El diagnóstico describe develop, pero se construye sobre la ronda 1.** La línea 60 dice que las líneas citadas «no cambiaron desde c599f64», pero el worktree está en 0aa7290:
   - El middleware ya tiene el cierre en `RegistroPublicoHabilitado.php:33-36`, leyendo `legal.registro_abierto` en `:34`, y su docblock en `:14-21` cita `legal.registro_abierto`.
   - `phpunit.xml:42-43` y `proximamente.blade.php:5-6` ya están hechos.
   - Quien construya sin criterio propio puede reescribir o duplicar lo que ya está.

   **Corrección:** agregar una sección «Estado de partida (0aa7290)» con este texto: «`proximamente.blade.php` y `phpunit.xml` ya cumplen; no se tocan. En el middleware solo cambian `legal.registro_abierto` → `portal.registro_abierto` en `:34` y la cita del docblock en `:19`. `config/legal.php` vuelve a `origin/develop`. En `config/portal.php` se agrega la clave y se actualiza su docblock, `:1-12`».

   Añadir también la verificación `bash $S/verificar.sh portal-registro-cerrado-r2 1 '! grep -rn "legal.registro_abierto" app config resources tests'` → 0, para que no quede ninguna referencia a la clave vieja, tampoco en comentarios.

CRITICA: OBJECIONES
