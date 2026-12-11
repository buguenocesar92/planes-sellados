Hay tres objeciones que conviene corregir antes de sellar el plan; ninguna cuestiona el enfoque. Revisé el plan contra `.github/workflows/imagen-base.yml`, `tests/Feature/ImagenBaseTest.php`, `tests/Pest.php`, `tools/dev/imagen-base.sh` y `actionlint-sin-nuevos.sh`.

**Lo que está bien:**
- Ambos jobs tienen el paso `docker/setup-buildx-action` («Preparar la construcción»): `imagen-base.yml:49-50` y `:71-72`.
- `runner.environment == 'github-hosted'` deja fuera al Xeon.
- El paso usa `run:` propio, sin acciones de terceros, así que el candado de SHA (`ImagenBaseTest.php:298-303`) no se ve afectado.
- Insertarlo antes de buildx no altera el orden setup-php < login < bake que exige `ImagenBaseTest.php:355-364`.
- `tests/Pest.php:19-21` no activa `RefreshDatabase`, así que el test corre sin base de datos.
- `symfony/yaml` ya se usa en `ImagenBaseTest.php:343`.

## Objeciones

1. **El comando de verificación de los tests que leen workflows puede repetir un archivo.** El paso de grep (plan:93) también encontrará `tests/Feature/ImagenBaseLiberaDiscoTest.php`, porque su línea 53 contiene `.github/workflows`. El comando de plan:103 ya pasa ese archivo explícitamente, así que quedaría dos veces. Pest puede fallar al registrar dos veces los mismos tests, o correrlos por duplicado. Además, el grep puede traer archivos de `tests/Generador/` con otros requisitos de entorno, y el plan no dice qué hacer con ellos.
   **Corrección:** fijar la lista así: `grep -rlE 'imagen-base\.yml|\.github/workflows' tests --include=*.php | grep -v ImagenBaseLiberaDiscoTest | sort -u`. Indicar que un fallo de entorno en `tests/Generador/**` se anota en `bloqueo.md` y no se ajusta el paso para esquivarlo.

2. **El test pasaría con un paso que no borra nada.** Solo busca texto suelto (plan:72-74). Por ejemplo, `run: echo /usr/share/dotnet /usr/local/lib/android; df -h` pasa en verde sin liberar disco. Tampoco comprueba `set -euo pipefail`.
   **Corrección:** reemplazar las tres aserciones `toContain` por:
   ```php
   $run = (string) $pasos[$libera]['run'];
   expect($run)->toContain('set -euo pipefail')
       ->and($run)->toMatch('#^\s*sudo rm -rf\b[^\n]*\s/usr/share/dotnet\b#m')
       ->and($run)->toMatch('#^\s*sudo rm -rf\b[^\n]*\s/usr/local/lib/android\b#m')
       ->and(substr_count($run, 'df -h /'))->toBe(2);
   ```
   El conteo de `df -h /` sostiene el criterio de plan:119, que pide ver el antes y el después.

3. **No hay plan B si la limpieza no alcanza, y no habría cómo saberlo.** `imagen-base.sh:111` construye las tres variantes con `buildx bake --load` usando el driver por defecto de `setup-buildx-action` (docker-container). Ese driver guarda la caché en el contenedor de BuildKit y además copia la imagen al almacén de Docker. Después, `:141` agrega un `docker save` por variante. Plan:14 afirma «~14 GB» sin medir cuánto ocupa todo esto. Si sigue sin espacio, el log solo mostraría el `df` previo a construir.
   **Corrección:** agregar en `construir`, después de «Construir, probar y escanear», el paso `- name: Disco al terminar` con `if: always() && runner.environment == 'github-hosted'`, que corra `df -h /` y `docker system df`. Añadir a plan:119: «si aun así falla por disco, `bloqueo.md` con ambas salidas; no tocar `imagen-base.sh` ni el driver sin replanificar».

## Detalles menores (no bloquean)

4. Para la ruta, usar `base_path('.github/workflows/imagen-base.yml')` en vez de `dirname(__DIR__, 2)`, como hace el test existente (`ImagenBaseTest.php:277` y `:341`).
5. Antes de `pint --test` (plan:105), correr `vendor/bin/pint tests/Feature/ImagenBaseLiberaDiscoTest.php` para formatear. Si no, un fallo de estilo deja una salida roja en `verificacion.txt` (que no se puede borrar) y hay que repetir el comando.

No encontré riesgos de seguridad: el paso no usa secretos ni entradas controlables por un atacante, y el `sudo` corre solo en el runner hospedado.

CRITICA: OBJECIONES
