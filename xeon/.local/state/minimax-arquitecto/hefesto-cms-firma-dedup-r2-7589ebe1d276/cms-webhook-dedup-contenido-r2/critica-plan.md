Contrasté el plan con el código del worktree, el de la rama vieja (`/home/cesar/ai-worktrees/hefesto-cms-webhook-dedup-contenido`) y los scripts `verificar.sh` y `comprobar-entrega.sh`. Casi todo lo que cité coincide con el código real:

- **Test de firma:** el caso `:89-97` existe tal como lo describe.
- **Controlador y servicio:** el controlador llama a `enqueueWebhook` en varias líneas, con `hash('sha256', $request->getContent())`. El servicio hace `$event->body_sha256 !== null && ! hash_equals(...)`, y la migración declara `char('body_sha256', 64)->nullable()`.
- **Ventana v1:** `config/headless.php` lee `HEFESTO_CMS_WEBHOOK_ACCEPT_V1` con `true` por omisión.
- **Nombres de los tests:** los cuatro nombres literales y el prefijo `it(` coinciden.
- **Compuerta:** `comprobar-entrega.sh:126` ignora los bloques `--rojo`.
- **Escapes:** los de los comandos más enredados (T2 «motivo», T3 ROJO3, T4 `\$bodySha256`, T5 `sed`/`printf`) quedan bien tras los dos `bash -c`.

Queda una objeción de fondo y dos menores.

1. **Tarea 5: el orden de las secciones del CHANGELOG choca con lo que hará `git cherry-pick`.** En la rama vieja, `e0cf5426` insertó `### Webhook CMS: deduplicación por contenido` **antes** de `### Firma v2 del webhook CMS (inequívoca)`. Se ve en `CHANGELOG.md:8` y `:14` del worktree viejo: el bloque va justo debajo de `## Sin publicar`. Tras la Tarea 3, el contexto de ese parche (`## Sin publicar` + línea vacía + `### Firma v2 …`) es el mismo en la base nueva, y los cambios de develop quedan más abajo, después de las dos viñetas de la firma. Por eso el cherry-pick casi seguro entra **sin conflicto**, con la sección del dedup primero. El paso 3 solo dice qué hacer si hay conflicto, así que el constructor no tendrá instrucción para este caso. El comando de la línea 292 (que espera la firma primero) saldría con 1, y la compuerta quedaría en rojo para siempre en (5, cadena). **Corrección:** alinear la expectativa con la historia original.
   - En la línea 292, cambiar el `printf` a `"### Webhook CMS: deduplicación por contenido" "### Firma v2 del webhook CMS (inequívoca)"`.
   - En el paso 3, cambiar «justo después de la de la firma v2» por «justo ANTES de la de la firma v2, como la deja `e0cf5426`».
   - Agregar: «si el cherry-pick entra sin conflicto, no se toca `CHANGELOG.md`».
   - Si prefieres conservar «firma primero», el paso tiene que ser `git cherry-pick -x --no-commit e0cf5426`, reordenar, y `git -c core.fsmonitor=false commit -C e0cf5426` con la línea `cherry picked from` agregada a mano. Ese camino es más frágil; recomiendo el primero.

2. **Tarea 1: el `--rojo` de `FirmaVectoresTest` (línea 120) no tiene «motivo».** Pasaría con cualquier fallo, por ejemplo memoria, una clase que falta o `vendor/` a medias, no solo por el caso `:89-97`. Todas las demás tareas exigen esa comprobación. **Corrección:** agregar después de la línea 120:
   ```
   bash "$S/verificar.sh" cms-webhook-dedup-contenido-r2 1 'bash -c "out=\$(~/bin/carga-segura cfd2-firma-develop-motivo -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Contrato/FirmaVectoresTest.php 2>&1); echo \"\$out\" | grep -qE \"FAILED.*los archivos de firma que lee la app solo traen las funciones\" && echo \"\$out\" | grep -qE \"Tests:[[:space:]]+1 failed\""'
   ```
   Agregar también: «si sale ≠ 0: `bloqueo.md` y PARAR».

3. **Tarea final: la suite de GitHub depende de que la ruta del webhook siga limitada a 60 peticiones.** El test `pasado el límite de la ruta, el webhook responde 429…` (`HeadlessRebuildWebhookTest.php:358-369` de la rama vieja) supone que el límite de la ruta sigue en 60. El plan midió que develop no tocó `app/Services/HeadlessApi/*`, pero no midió `routes/` ni la configuración del limitador en los 643 commits. Si develop cambió ese límite, la CI sale en rojo y se va a un `-r3` evitable. **Corrección:** agregar a la Tarea 4 un verde local que confirme que el limitador de `/api/v1/webhooks/cms` sigue en 60 por minuto en `8b0321ca`. Por ejemplo, `git diff --stat <merge-base> 8b0321ca -- routes/api.php app/Providers` vacío, o un `grep` del limitador con su valor. Si cambió, `bloqueo.md` y PARAR antes de publicar.

CRITICA: OBJECIONES
