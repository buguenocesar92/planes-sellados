Revisé el plan contra `tests/Feature/ImagenBaseLiberaDiscoTest.php`, `.github/workflows/ci.yml`, `.github/workflows/imagen-base.yml` y `.github/scripts/guardia-runs-on.test.sh`. Casi todo se sostiene; encontré dos objeciones.

**Lo que se sostiene:**
- Los textos de la Tarea 2 existen una sola vez:
  - `->and($pasos[$libera]['if'] ?? null)->toBe("runner.environment == 'github-hosted'")` está en `tests/Feature/ImagenBaseLiberaDiscoTest.php:28`.
  - `, solo en GitHub` está en `:10`.
  - `toHaveKey('uses')` aparece una vez, en `:29`.
- En `imagen-base.yml:49` y `:87` los pasos «Liberar disco del runner hospedado» ya no tienen `if`.
- La última línea de `guardia-runs-on.test.sh:71` imprime «todos los casos pasan».
- `tests/Unit/CiSinXeonTest.php` existe.

## Objeciones

1. **La última evidencia del arquitecto falla siempre, aunque el test pase (Tarea final, línea 171).**
   - El CI corre `php -d memory_limit=1G ./vendor/bin/pest` sin `--compact` (`.github/workflows/ci.yml:166`). Pest escribe una línea por caso con el título del `it(...)`.
   - Ese título dice «la imagen base **liberan** disco» (`ImagenBaseLiberaDiscoTest.php:10`). El patrón `imagen base libera disco` no lo encuentra: después de «libera» viene una «n», no un espacio, y además `grep -E` distingue mayúsculas.
   - Lo único que encuentra el patrón es la cabecera `PASS  Tests\Feature\ImagenBaseLiberaDiscoTest`, una sola línea. El conteo da `1` y no cumple `[2-9]`.
   - Resultado: la compuerta no se puede cumplir y la revisión queda bloqueada para siempre.
   - **Corrección:** cambiar la tubería del final por
     `| grep -F "liberan disco antes de preparar buildx, siempre (el CI corre en ubuntu-latest)" | grep -cE "✓" | grep -qx 2`.
     Así se cuentan solo las dos líneas de caso (construir y publicar). La cabecera `PASS` deja de entrar en la cuenta. Si un caso falla, aparece con `⨯` y el conteo baja a 1.

2. **La Tarea 1 no dice qué hacer si el merge trae el Xeon en un workflow nuevo (líneas 73–80).**
   - El plan reconoce que puede pasar: la Tarea 2, paso 3, existe para cambiar `runs-on:` en los workflows que traiga develop.
   - Pero la segunda línea de verificación de la Tarea 1 (`if git grep -nE "xeon-ci|RUNNER_CI" -- .github/workflows; then exit 1; fi`) se registra antes, con `verificar.sh`. En ese caso quedaría en `verificacion.txt`, que solo admite anexar, una evidencia con salida 1 que el plan da por buena. Tampoco dice si eso es un bloqueo o se sigue.
   - **Corrección:** correr ese `git grep` primero fuera de `verificar.sh`, como comprobación previa.
     - Si no encuentra nada, se registra con `verificar.sh` igual que ahora.
     - Si encuentra algo y todas las coincidencias son líneas `runs-on:`, no se registra en la Tarea 1. Se anota en `notas.md` con la salida literal y el caso pasa a la Tarea 2, paso 3, cuyo comprobador ya lo cubre.
     - En cualquier otro caso, se escribe `bloqueo.md` y se para.
   - La primera línea de verificación (contador de commits y `merge-base`) queda como está.

CRITICA: OBJECIONES
