Ya leí el plan, la evidencia y todo el código del rango (webhook, cliente, lista blanca, sincronizador, puente, jobs y workflow). Este es el resultado.

**La evidencia frente al plan:** las cinco verificaciones tienen sus marcas de inicio y fin con `exit=0`, y los comandos son los que pide el plan.
- **Tarea 1:** las cinco clases de test salen en `PASS`, pero en el CI remoto sobre e4326739. El plan ya declara esa limitación.
- **`red-team-fuzzer`:** 0 hallazgos.
- **`universal-pattern-detector`:** solo hallazgos BAJO, y el plan ya decidió que no amerita patrón.
- **HEAD y árbol de trabajo:** HEAD es 2f8aa5c3 y el árbol está limpio, así que no hay cambios fuera de alcance.
- **Final estricto del PR:** `FINAL-OK`.

**El webhook está bien:**
- Verifica la firma HMAC con `hash_equals` antes de leer el cuerpo y exige un secreto de al menos 16 caracteres.
- Limita el tamaño del cuerpo y el payload solo aporta repo y rama, que se cruzan con la lista blanca. El estado real lo vuelve a pedir el job.
- El host de la API de GitHub es una constante, no sigue redirecciones y codifica cada segmento de la URL.
- La lista blanca de repos tiene validación estricta.
- El workflow de ejemplo pasa título, cuerpo y rama por variables de entorno, así que un título malicioso no ejecuta nada.
- Los tests prueban de verdad el rechazo de firmas inválidas, de repos ajenos, el 503 sin secreto, el 413 y el throttle.

Este carril no cambia código: según el plan, los dos hallazgos van a un carril nuevo.

1. **Un PR mergeado contra cualquier rama despliega el requerimiento.**
   - **Dónde:** `presets/modulos/requerimientos/src/GitHub/ClienteGitHub.php:93-122`, `presets/modulos/requerimientos/src/GitHub/SincronizadorDeTrazas.php:59-92`.
   - **Qué pasa:** `prsDeRama` no devuelve la rama destino del PR (`base.ref`) y el sincronizador da por desplegado cualquier PR mergeado de la rama `feat/req-…`. Alguien con permiso de escritura en el repo puede abrir un PR de esa rama hacia una rama descartable y mergearlo. El requerimiento pasa a `desplegado_auditado` sin que el código llegue a `develop` ni a `main`. La API de GitHub `GET /pulls?head=owner:rama&state=all` no filtra por destino.
   - **Corrección esperada:** que `prsDeRama` incluya `'base' => self::texto($pr['base']['ref'] ?? null)` en cada elemento (y en su `@return`). Que el sincronizador solo trate un PR como mergeado, y solo aplique `desplegar`, si su `base` es la rama base configurada (`requerimientos.github.rama_base`, saneada como en `GitHubBridgeService::ramaBase()`). Si no lo es, se registra el PR como `abierto`/`mergeado` sin desplegar.
   - **Test que falta en `SincronizarTrazasTest`:** un PR mergeado con `base.ref = 'otra-rama'` debe dejar el requerimiento en `EnConstruccion` y no llamar a `desplegar`.

2. **El job del webhook no tolera la carrera que ya se corrigió en el comando.**
   - **Dónde:** `presets/modulos/requerimientos/src/GitHub/SincronizarTraza.php:30-38`.
   - **Qué pasa:** el commit 2f8aa5c3 hizo que el comando programado tolere la `TransicionRechazada` cuando el job ya desplegó el requerimiento. El caso simétrico queda sin cubrir: si el comando despliega mientras corre el job, `sincronizar()` lanza `TransicionRechazada`, el job falla y gasta reintentos con backoff, y deja ruido en `failed_jobs`.
   - **Corrección esperada:** capturar `TransicionRechazada` en `handle()` y terminar sin error, porque el requerimiento ya fue desplegado por la otra vía.
   - **Test que falta:** un requerimiento en un estado donde `desplegar` se rechaza, con un PR mergeado, debe ejecutar el job sin excepción.

VEREDICTO: CAMBIOS
