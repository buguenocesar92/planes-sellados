Revisé el plan contra `docker/docker-entrypoint.prod.sh` (leído completo), `.githooks/pre-commit`, el `Makefile` y `CHANGELOG.md`. Las 14 objeciones de las dos rondas anteriores están aplicadas y no encuentro defectos que obliguen a corregir el plan antes de sellarlo.

**Lo que comprobé y cuadra:**
- **Los dos reemplazos del script calzan.** El reemplazo A coincide con `como_app()` en `docker-entrypoint.prod.sh:14-16`. El B coincide con la línea `:92`, que es la única con `shield:generate`.
- **El nombre de la variable no choca.** No hay ninguna otra variable `paso` en el script.
- **`exit 1` corta el arranque.** `con_un_reintento` se llama como comando suelto y no dentro de un `if`, así que su `exit 1` termina el script. El `if "$@"` solo suspende `set -e` mientras dura el intento.
- **La copia del script corre entera en el test.** El `sleep 2` del bucle de MariaDB (`:74`) no se ejecuta, porque el doble de `php` responde 0 a `db:show`. Por eso las aserciones `^sleep (\d+)$` solo cuentan la espera nueva. Los `chown` (`:31`, `:50`, `:55`) terminan en `|| true`, así que no fallan sin root. El `.env.host` no existe en el directorio temporal. El `exec su-exec … octane:start` (`:111`) cae en los dobles.
- **La reescritura de `/app` cubre todas las apariciones.** El patrón con lookbehind alcanza `:29-32` (precedida de espacio) y `:36` (precedida de `"`).
- **El rojo que espera el plan es coherente con la base.** Con `|| true`, el caso (b) hace un solo intento (`1 is identical to 2`) y el caso (c) sale con 0 (`0 is identical to 1`). Total: `3 failed, 1 passed`.
- **Los candados existentes siguen viendo la orden.** Ni el comentario ni los `echo` nuevos nombran `shield:generate`, y la invocación nueva conserva `--option=permissions` en una sola línea.
- **El CHANGELOG está bien anclado.** `### 2026-12-06 · Dependencias` está en `CHANGELOG.md:5`, debajo de `## Sin publicar`.
- **El pre-commit no debería bloquear el commit.** El Pint de `.githooks/pre-commit:43` termina en `|| true`. PHPStan (`:71-107`) solo revisa los archivos dentro de las rutas de `phpstan.neon` (`app/`), así que deja fuera el test nuevo en `tests/Unit`.
- **Lo que se queda fuera tiene motivo.** El arranque con argumentos (worker/CLI) sale en `:79`, antes de Shield, y el cambio no lo afecta. El riesgo de despliegue está declarado y su aviso es obligatorio en `reporte.md`.
- **No veo riesgos de seguridad.** No hay entrada externa, el nombre del paso es un literal y `SHELL_DE_PRUEBA` solo existe en el test.

**Lo que no pude comprobar:** esta sesión no tiene Bash, así que no ejecuté nada. Estas cifras y comandos los doy por buenos según lo que el arquitecto dice haber medido:
- la lista de `git grep` de 1.6a;
- `IGNORADO` en 1.9;
- `41 passed` y `37 passed`;
- la existencia de `busybox` y de `/tmp/pest-privado-develop-verde/bin`;
- la opción `--base` de los escáneres.

Si alguna no coincide, el plan ya manda a `bloqueo.md`, así que no fallaría en silencio.

**Observaciones que no bloquean:**
1. **Un hook puede borrar el `use`.** Según la memoria del proyecto (`hook-revierte-use-import`), tras crear un archivo un hook puede quitar el primer `use …;`. Si le pasa a la línea de `TestCase`, el rojo de 1.2 da error en vez de `3 failed, 1 passed`, y el plan acaba en `bloqueo.md` sin que el diseño tenga ningún problema. Se evita agregando al final de 1.1: «relee el archivo y comprueba que conserva las dos líneas `use` (`TestCase` y `Process`); si falta una, reponla antes de 1.2».
2. **Pasos de 1.8 en otro orden.** El paso «si Pint reformatea, vuelve a correr 1.4» quedaría más claro antes del bloque de código de 1.8 que después.

CRITICA: SIN_OBJECIONES
