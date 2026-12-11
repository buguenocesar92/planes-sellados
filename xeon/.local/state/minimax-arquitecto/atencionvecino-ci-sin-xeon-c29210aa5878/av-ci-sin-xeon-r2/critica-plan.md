Revisé el plan contra el código. Casi todo coincide con el repo:

- **SHAs:** `fd15a3bdcc8f…` es la punta real de `ci/sin-xeon` y `d3cb3ab7…` es la de `origin/develop`, según los refs del repo principal.
- **Bloque de `imagen.yml`:** son 4 líneas de comentario en `.github/workflows/imagen.yml:47-50`. El `awk` cuenta 4 antes de `jobs:` (el `concurrency:` de la línea 40 reinicia el contador). `desplegar` corre en `[self-hosted, municipal]` (`imagen.yml:213`).
- **Errata del test:** está en `tests/Unit/CiSinXeonTest.php:40`. Es la única aparición de `menta` en el archivo, así que `grep -c menta` = 0 tras renombrar es un control válido.
- **Comentario borrado:** ningún test depende de las líneas 49-50. `DespliegueTrasCiTest.php:104-110` comprueba el `permissions.packages` y el `runs-on`, no el comentario.
- **`.superpowers/`:** está ignorado (`.gitignore:46`), así que los controles con `git status --porcelain` no fallan por el plan ni por la evidencia.
- **Comprobador:** `/home/cesar/.local/share/sin-xeon/comprobar-sin-xeon.py` existe y hace lo que el plan dice.
- **`ci-github.sh`:** acepta `--repo dueño/repo` (`ci-github.sh:20-24`).

Queda una objeción que rompe la Tarea 2:

1. **El commit de la Tarea 2 falla tal como está escrito (plan.md:109).** El comando es:
   `git -c core.fsmonitor=false commit --only -- .github/workflows/imagen.yml tests/Unit/CiSinXeonTest.php -m "ci: …"`
   Todo lo que va después de `--` git lo toma como ruta. Entonces `-m` y el mensaje se leen como pathspecs, y git corta con `error: pathspec '-m' did not match any file(s) known to git`. El constructor, que sigue el plan al pie de la letra, no podrá commitear. Además, la verificación posterior al commit (plan.md:110) fallaría o lo mandaría a `bloqueo.md`.
   **Corrección exacta:** dejar `-m` antes de `--`:
   `git -c core.fsmonitor=false commit --only -m "ci: el comentario de imagen.yml dice solo dónde corren los jobs y el test del Xeon nombra bien su primer caso" -- .github/workflows/imagen.yml tests/Unit/CiSinXeonTest.php`
   Conviene también que la regla general de plan.md:50 diga explícitamente «`-m "<mensaje>"` va antes de `--`».

CRITICA: OBJECIONES
