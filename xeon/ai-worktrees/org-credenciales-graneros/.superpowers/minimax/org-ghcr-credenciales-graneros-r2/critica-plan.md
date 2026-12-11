**Crítica del plan `org-ghcr-credenciales-graneros-r2`**

Lo que comprobé y está bien:
- La base del Diagnóstico es correcta:
  - `docker-compose.prod.yml:15` y `:44` siguen con `ghcr.io/muni-graneros/credenciales-graneros:latest`.
  - `pull_policy: always` está en las líneas 16 y 45.
  - `!override` está en las líneas 24, 26, 47, 64 y 77.
  - `tests/Pest.php:16-18` enlaza `TestCase` solo a `Feature`.
  - `CiSinXeonTest.php:14` usa `dirname(__DIR__, 2)` y `:22` tiene la guardia `not->toBeEmpty()`.
  - El job de CI se llama «Pint + Pest» (`ci.yml:35`), `pint --test` está en `ci.yml:102` y el comentario de la imagen en `ci.yml:139-141`.
- `ci-github.sh` acepta `--repo` y usa la cuenta `muni-graneros` para `Graneros-Municipalidad` (`ci-github.sh:80-81`). `lint-workflows.sh` existe.
- Las comillas de los comandos funcionan con el `bash -c "$comando"` de `verificar.sh:175`.
- El `numstat` de 3 líneas agregadas y 2 quitadas cuadra con los tres cambios de la Tarea 2.

No pude leer `e8dc60a:tests/Unit/ImagenOrganizacionTest.php`, porque solo tengo lectura de archivos y no `git show`. Por eso la objeción 1 queda condicionada a lo que diga ese archivo.

**Objeciones**

1. **La guardia de la Tarea 2 no evita un verde vacío en el único caso que importa.**
   - El caso «deja en la cuenta de usuario solo la imagen base municipal» une los archivos con `imagenOrgArchivos('.github/workflows/*.yml') + imagenOrgArchivos('docker-compose*.yml')` (plan, línea 96). En PHP, `+` es una unión por clave, no una concatenación.
   - Si `imagenOrgArchivos()` devuelve una lista con índices 0, 1… (lo normal al llenar `$x[] = …` dentro del `foreach (glob(...))` de la línea 16), los dos workflows (`ci.yml`, `secretos.yml`) ocupan las claves 0 y 1. Los dos compose quedan descartados y el caso nunca lee `docker-compose.prod.yml`: pasaría en verde con la imagen vieja.
   - La guardia nueva solo comprueba que el `glob` del compose no esté vacío, no que el compose esté en `$archivos`. Por eso la frase de la línea 133 («la guardia … garantiza que el caso del compose leyó el archivo») no está demostrada.
   - **Corrección:** antes de sellar, el arquitecto cita en el Diagnóstico el cuerpo real de `imagenOrgArchivos()` (líneas 14-24 de `e8dc60a`) y deja escrito qué tipo de claves devuelve.
     - Si es una lista: la Tarea 2 cambia también la línea 68 a `array_merge(imagenOrgArchivos(...), imagenOrgArchivos(...))`.
     - En cualquier caso, la guardia pasa a comprobar la colección que se usa de verdad, por ejemplo `expect(implode("\n", array_map('strval', array_keys($archivos))).implode("\n", array_map('strval', $archivos)))->toContain('docker-compose.prod.yml')` o su equivalente según la estructura real.
     - Hay que recalcular el SHA-256 esperado y el `numstat` (V2 de la Tarea 2) y corregir la línea 133.

2. **El rojo del caso distintivo nunca se demuestra con el test, solo con un `grep`.**
   - La línea 136 lo admite. Sumado a la objeción 1, nada impide que el test pase igual con el compose viejo y con el nuevo.
   - **Corrección:** agregar una comprobación del arquitecto en el CI. Después del verde del PR, se empuja a una rama descartable (`tmp/ghcr-r2-rojo`, sin PR o con PR en borrador) un commit que revierte solo `docker-compose.prod.yml:15`. Se confirma en el log de «Pint + Pest» que falla exactamente ese caso y luego se borra la rama.
   - Si esto se considera demasiado costoso, al menos hay que aplicar la objeción 1 y quitar de la línea 133 la afirmación de garantía.

3. **El comando de `ci-github.sh` (línea 127) no fija el directorio ni el commit.**
   - `ci-github.sh:58-59` toma `git rev-parse HEAD` del directorio actual. Lo demás del plan exige `env -C /home/cesar/ai-worktrees/org-credenciales-graneros`, pero este comando no lo lleva. Si el arquitecto lo corre desde otra ruta, mira el CI de otro commit.
   - **Corrección:** `env -C /home/cesar/ai-worktrees/org-credenciales-graneros bash …/verificar.sh org-ghcr-credenciales-graneros-r2 final 'bash …/ci-github.sh --repo Graneros-Municipalidad/credenciales-graneros --sha "$(git rev-parse HEAD)"'`.

4. **La Verificación 1 de la Tarea 1 no cubre otros archivos de despliegue.**
   - `grep -rnF ghcr.io/muni-graneros/ docker-compose*.yml .github/workflows` deja fuera `Dockerfile`, `docker/`, `Makefile`, `README*`, `docs/` y `.env.example`. Si un script o runbook de despliegue del repo nombra la imagen vieja, sigue apuntando a ella.
   - **Corrección:** en el Diagnóstico, registrar la salida de `git grep -nF 'muni-graneros/credenciales-graneros' origin/develop` (todo el árbol). Cada resultado fuera del compose se enumera como «fuera de alcance» con su motivo o se agrega como tarea.

CRITICA: OBJECIONES
