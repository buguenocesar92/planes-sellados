Hay 4 objeciones, ninguna grave; el plan se sostiene en lo esencial. Revisé el plan contra el código real: las líneas citadas coinciden (`docker-compose.prod.yml:15,44`, `ImagenOrganizacionTest.php:12-33,66-82,145-157`, `RedisEndurecidoTest.php:211-246,339-345`, `ci.yml:98`, `phpstan.neon:6-7`). Los conteos cuadran con los archivos de referencia:
- **Rojo:** 14 casos fallan y 12 pasan. Varios de esos 12 pasan sin revisar nada en la fase roja, porque el `glob` viejo, sin `GLOB_BRACE`, devuelve `[]`. No afecta el resultado.
- **Final:** 26 casos.
- **Tarea 2, paso 3 (rojo intermedio):** solo falla «exige APP_IMAGE…».

También comprobé que las 5 objeciones de la crítica anterior están resueltas. Lo que queda:

1. **El caso nuevo de Redis depende del `.env` local, y el propio plan empuja a romperlo.**
   - **Dónde:** `RedisEndurecidoTest.r3.php:913-924`.
   - **Problema:** Compose carga solo el `<raíz>/.env` para la interpolación. `'APP_IMAGE' => false` quita la variable del entorno del proceso, pero no del `.env`. El paso 4b de la Tarea 2 documenta en `.env.example` la línea `# APP_IMAGE=ghcr.io/graneros-municipalidad/...`. Quien la descomente en su `.env` local, como hará cualquiera que pruebe producción, verá este test en rojo aunque el código esté bien. `ci.yml:5-6` cuenta con `make test` local. En el CI no pasa porque el `.env` sale de `.env.example` con la línea comentada.
   - **Corrección:**
     - Añadir `'--env-file', '/dev/null'` al comando de ese caso, antes de `'config'`, para aislarlo del `.env`. Las variables obligatorias ya las pasa el propio test.
     - Regenerar `RedisEndurecidoTest.r3.php` y actualizar su SHA-256 en el diagnóstico y en el paso 2 de la Tarea 1.
     - `evidencia-ci.sh` no cambia: sigue exigiendo el caso pasado y no saltado en el CI. Eso confirma que `--env-file /dev/null` funciona con el Compose de `ubuntu-latest`.

2. **Un job que llama a un workflow reutilizable de otro repo esquiva la lista blanca de runners (pedido 3).**
   - **Dónde:** `ImagenOrganizacionTest.final.php:66-79`.
   - **Problema:** `imagenOrgRunnersPropios` solo mira `runs-on`. Un job así no lleva `runs-on`, por ejemplo `jobs: { desplegar: { uses: Graneros-Municipalidad/infra/.github/workflows/deploy.yml@main } }`. Hoy da `[]` y pasa en verde, aunque el workflow llamado corra en `self-hosted`. Eso contradice «no se permite ningún runner propio» (`plan.md:35`). Los workflows locales (`./.github/workflows/...`) sí quedan cubiertos, porque los recorre el mismo glob.
   - **Corrección (una de dos):**
     - **(a)** En `imagenOrgRunnersPropios`, contar como infractor todo job cuyo `uses` no empiece por `./.github/workflows/`. Añadir el dataset `'workflow reutilizable ajeno' => ["jobs:\n  a:\n    uses: otra-org/infra/.github/workflows/x.yml@main\n"]`. Después regenerar `.rojo.php` y `.final.php` con sus SHA. Los conteos pasan a 15 en rojo y 12 en verde en el arnés, 27 en el final, y 16 `FAILED` en `evidencia-ci.sh` (`[[ "$total" == 16 && "$propios" == 15 ...]]`, `'16 failed'`, `n == 27`). Ajustar `arnes.sh:14-29,35,39` y el texto del plan (`:65-66`, `:72-74`, `:115`).
     - **(b)** Si César no lo quiere ahora, anotarlo de forma explícita en `## Fuera de alcance`: «jobs con `uses:` a workflows de otro repo: el candado de runners no los cubre».

3. **La regla de orden contradice los pasos.**
   - **Dónde:** `plan.md:91-92` dice «Primero el `--rojo`, luego el verde».
   - **Problema:** el paso 2 de cada tarea (Tarea 1 en `:106`, Tarea 2 en `:138`) registra una verificación verde, la del SHA-256, antes del `--rojo` de los pasos 3. Un constructor que siga el plan al pie de la letra puede reordenar pasos o abrir `bloqueo.md` por la contradicción.
   - **Corrección:** reescribir la regla así: «En cada tarea, el `--rojo` del test va antes de su verificación en verde; la comprobación del SHA-256 de los archivos copiados puede registrarse antes».

4. **La lista blanca solo ve el host literal `ghcr.io`, y `Fuera de alcance` no lo dice.**
   - **Dónde:** `imagenOrgDuenosAjenos` (`.final.php:81-89`).
   - **Problema:** no detecta el registro viejo de GitHub (`docker.pkg.github.com/muni-graneros/...`). El plan solo excluye las referencias armadas con variables (`:188-189`).
   - **Corrección:** añadir a `## Fuera de alcance`: «Registros distintos del literal `ghcr.io` (por ejemplo `docker.pkg.github.com`): el candado no los cubre».

CRITICA: OBJECIONES
