Contrasté el plan con el código del worktree en `5200e9b`. No encontré defectos que bloqueen.

**Lo que comprobé**

- **Datos medidos:** los números de línea y los fragmentos citados coinciden con el código.
  - `README.md:45` y `:82-85` son las dos menciones a `DB_SSL_PARAMS`; `:102-105` y `:135-137` son los puntos de anclaje.
  - En ambos composes, `LISTMONK_db__params` es literal (`compose.yaml:30`, `:51`) y el guard está montado en `:52` y `:74`, cada uno terminado en `:ro]`.
  - `ops/preflight.sh:19` y `ops/configure.sh:6` usan `GUARD="${TLS_GUARD:-/opt/hefesto/tls_destino.sh}"`.
  - `scripts/coolify-check.sh` define `VERIFICADOR_BASE` en `:395` y lo llama con `bash "$VERIFICADOR_BASE"` en `:408`; el comentario de `:393` no contiene esa cadena.
  - `scripts/verificar_base_de_datos.sh:20` empieza por `for candidato in "$SCRIPT_DIR/tls_destino.sh"`.
- **Recuentos de los candados:** son correctos.
  - Test 6: dos líneas `LISTMONK_db__params: sslrootcert=/run/supabase/ca.crt ` por fichero.
  - Test 7: tres líneas que terminan en `: verify-full` (`:13`, `:25`, `:50`). El comentario de `:9` no cuenta.
  - Test 1: `git ls-files '*tls_destino.sh'` devuelve solo `scripts/tls_destino.sh`; `tests/tls_destino.bats` no casa.
- **Las 11 mordidas:** repasé cada `sed`/`printf`/`cp` contra su línea real. Cada una cambia la línea que su candado mira y deja los otros seis en `ok`. La mordida 9 tumba la segunda aserción del test 6, y la 10 tumba el test 4 por la llamada de `:408`.
- **Regresión:** `tests/receta.bats` y `tests/env_example.bats` no miran el texto del README, así que la Tarea 1 no choca con ellos. El diff de `receta.bats:6` sigue igual porque no se toca ningún compose.
- **Requisitos de la compuerta:**
  - `.gitignore:11` ignora `.superpowers/`, así que `verificacion.txt` no ensucia los `git status --porcelain` de la Tarea 2 (paso 4) ni de la Tarea final (comando 10).
  - `comprobar-entrega.sh` no exige un bloque `--rojo` por tarea (regla 4 = un bloque verde por `## Tarea N`), así que la Tarea 2 sin rojo pasa. Las mordidas cumplen ese papel.
  - Los dos escáneres están en la Tarea final.
- **Seguridad:** no hay inyección, SSRF, IDOR ni secretos. Las mordidas trabajan solo dentro de `$T` (creado con `mktemp -d` y con `set -u`). No se toca ningún fichero de producción.

**Observaciones menores (no bloquean)**

1. **Números de línea que se mueven.** En el paso 3b, `README.md:82-85` se refiere al fichero original. Si el implementador borra primero la fila de `:45` y luego edita por número, se corre una línea. Igual lo detectaría el test 4 («según el modo TLS» seguiría presente) y la regla de parar y reportar. Mejor sería anotar en el plan: «los números de línea son del fichero original; localizar cada zona por su texto».
2. **Comentario desactualizado.** `scripts/coolify-check.sh:13` todavía dice «ver el bloque canonico de abajo», pero ese bloque ya no está en el fichero. El plan deja fuera de alcance los scripts de producción. Conviene anotarlo en el informe de cierre como pendiente para la rama del catálogo canónico.

CRITICA: SIN_OBJECIONES
