Revisé el plan contra `cd.yml`, `ci.yml`, `WorkflowDeDespliegueTest.php`, `CdEsperaAlCiYVuelveAtrasTest.php`, `WorkflowRunRamaRealTest.php`, `tests/Support/ExpresionDeActions.php`, `phpunit.xml` y `tests/Pest.php`.

**Lo que está bien:**
- Las líneas citadas son correctas: `cd.yml:49` y `:314` tienen `IMAGEN: ghcr.io/${{ github.repository }}`; `:571` y `:613` son la vuelta atrás y la marca.
- El paso «Aislar la sesión de Docker de este job» existe en `:335`.
- El job `imagen` de `ci.yml:378` etiqueta `rrhh-graneros:ci-…` y no usa `github.repository`, así que no tiene el mismo defecto.
- `CdEsperaAlCiYVuelveAtrasTest.php:119` sigue encontrando `${{ env.IMAGEN }}:${{ env.SHA }}` y `:319` inyecta `IMAGEN` a mano: el cambio no los rompe.
- `ExpresionDeActions::todasLasExpresiones` resuelve `env.IMAGEN` a `''` en los dos escenarios: no aparece ninguna diferencia nueva.

## Objeciones

1. **`actionlint` puede fallar sobre la base, antes de cualquier cambio.** El plan solo comprobó que el binario existe con `command -v` (Reglas, línea 80). Si `shellcheck` está instalado, `actionlint` revisa también los `run:` y muestra los avisos de nivel `info`. El script actual tiene muchos `$COMPOSE` sin comillas (`cd.yml:482-485, 496, 510, 556-557, 571-572, 585, 596, 601`), y eso es SC2086. La verificación quedaría en rojo por algo ajeno a la tarea, y el constructor, que «no toca nada más del workflow», se quedaría bloqueado.
   **Corrección:** antes de sellar, el arquitecto corre `actionlint .github/workflows/cd.yml` sobre 11594e7 y anota el resultado en el plan.
   - Si sale en 0, se deja como está.
   - Si no, se cambia en el comando de verificación por `actionlint -shellcheck= -pyflakes= .github/workflows/cd.yml`, que conserva la validación de la sintaxis y las expresiones de Actions.

2. **Un nombre de imagen escrito directo en una etiqueta pasa todos los tests.** El caso 1 solo mira la clave `IMAGEN` de los bloques `env:`. El caso 2 solo mira los pasos que contienen el texto `IMAGEN`. Si quedara `tags: ghcr.io/${{ github.repository }}:latest` sin pasar por `IMAGEN`, los dos casos pasan. El nuevo caso del Feature tampoco lo atrapa, porque `stripos` busca `ghcr.io/graneros-municipalidad/`, y el texto literal es `ghcr.io/${{ github.repository }}`.
   **Corrección:** agregar al caso 1 del Unit, y al caso reescrito del Feature:
   ```php
   expect(str_contains($texto, '${{ github.repository }}'))->toBeFalse('...')
   ```
   sobre el texto crudo de `cd.yml`. Hoy esa cadena solo aparece en `:49` y `:314`. `vigencia` usa `github.repository` dentro de `if:` (`:70`) y como `REPO: ${{ github.repository }}` (`:94`): hay que aceptar solo esas dos apariciones. Lo más simple es buscar la cadena exacta `ghcr.io/${{ github.repository` en vez de `${{ github.repository }}`.

3. **El caso reescrito de `WorkflowDeDespliegueTest.php:113-122` no fija ni las comillas ni la forma de las aserciones.**
   - Si `'ghcr.io/${GITHUB_REPOSITORY,,}'` se escribe entre comillas dobles, PHP lo interpreta como interpolación `${…}` y da un error de sintaxis.
   - La cabecera del archivo (`:7-13`) prohíbe `toContain()` con mensaje, porque con `not` pasa siempre.

   **Corrección:** exigir literalmente `expect(str_contains($contenido, 'ghcr.io/${GITHUB_REPOSITORY,,}'))->toBeTrue('…')` y `expect(stripos($contenido, 'ghcr.io/graneros-municipalidad/'))->toBeFalse('…')`, lo mismo para `ghcr.io/muni-graneros/`. Siempre con comillas simples y sin `toContain`.

4. **El caso 5 deja sin definir qué es «la referencia» y qué pasa si no está el paso fijador.**
   - «Que la referencia cumpla `/^[a-z0-9.\/_-]+$/`» no dice sobre qué cadena se aplica. Si se aplica al contenido completo, falla por `IMAGEN=` y por el salto de línea.
   - Sobre la base actual no existe el paso fijador, así que `$run` vale `null`. Con `strict_types` eso da un TypeError al armar el `Process`. Igual cuenta como fallo, pero no queda claro.

   **Corrección:** `$referencia = substr(rtrim($contenido, "\n"), strlen('IMAGEN='));` y `expect(preg_match('/^[a-z0-9.\/_-]+$/', $referencia))->toBe(1)`. Antes de ejecutar, `expect($run)->toBeString('construir no tiene el paso fijador')`, para que el rojo del caso 5 sea un fallo legible. Además, la línea 68 debe decir que el caso 5 también falla en rojo, no solo los casos 1 a 4.

5. **Pint aparece solo como comprobación.** El comando de verificación corre `pint --test`, pero ningún paso le pide al constructor formatear antes. El `CLAUDE.md` del repo exige `vendor/bin/pint` sobre los archivos tocados.
   **Corrección:** agregar a la Tarea 1 un paso previo al commit: `./vendor/bin/pint tests/Unit/ImagenEnMinusculasTest.php tests/Feature/WorkflowDeDespliegueTest.php`. Usar rutas explícitas, sin `--dirty`: la imagen php85 no trae git.

6. **Opcional, para que el paso no dependa del shell por defecto del runner.** `${VAR,,}` solo funciona en bash. Si un runner no tiene bash, GitHub corre el `run:` con `sh`, y ahí falla con «Bad substitution». Hoy los dos runners tienen bash: `desplegar` ya usa `[[ ]]` y `pipefail`.
   **Corrección:** agregar `shell: bash` al paso fijador en los dos jobs, y en el caso 2 exigir también `($paso['shell'] ?? null) === 'bash'`. Si se prefiere copiar tal cual lo que hizo atencionvecino, dejar escrito en el plan que esto se descartó a propósito.

CRITICA: OBJECIONES
