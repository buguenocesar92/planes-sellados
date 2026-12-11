Revisé la ronda 5. De los 7 ítems de la revisión anterior, 6 quedaron bien corregidos. El ítem 4 está corregido en el código, pero su test de idempotencia no prueba nada.

**Ítems que quedaron corregidos:**
- **1 (escape de la línea del PR):** `lineaDelComandoDelPr` (`generador/Propagacion/Propagador.php:505-527`) escapa cada valor con `escapeshellarg`. El test de `PropagadorTest.php:300-338` ejecuta la línea con un `gh` falso, recibe `$()`, backticks y `;` como texto literal, y comprueba que no se crea `pwned`.
- **2 (rutas como patrones):** `generador/Propagacion/Git.php:80` pasa `--literal-pathspecs` en todas las llamadas, así que `diff`, `add`, `ls-files` y `commit` tratan las rutas como texto. Lo cubren el test de `raro*final.txt` contra `raroXfinal.txt` y el de `GitTest` con `*` y `:` inicial.
- **3 (formato de `--fecha`):** `validarLaFecha` (`Propagador.php:137`) corre antes de todo lo demás y exige ocho dígitos y un día que exista, con `checkdate`. Hay tests de `foo` y de `20261332` que confirman que no queda rama ni worktree, en el propagador y en el comando.
- **4 (mención de la PWA en un comentario):** el aplicador ahora pregunta a `EntradasDeVite::declara()` si la ruta está en `input`, en `tools/aplicar-frontend-terreno.php:183` y `:211`.
- **5 (candado de las entradas de Vite):** el candado reconoce las dos formas de comillas, lee el arreglo `input` sin comentarios y trae casos para ambos falsos.
- **6 (archivo borrado en el scaffold):** el test (`PropagadorTest.php:226-266`) comprueba el contenido en el worktree y en la rama, con aserciones distintas según sea conflicto o rechazo.
- **7 (verificación de la tarea 9):** el registro de MiniMax muestra Pint `passed`, PHPStan `[OK] No errors`, la suite completa con 1590 pasados y 5 saltados, y la comprobación del directorio de pruebas vacío. Todo con exit 0.

**CAMBIOS**

1. `tests/Generador/LaPwaDelPanelEsUnaEntradaDeViteTest.php:268`. La segunda pasada en el caso «mención en un comentario» debería comprobar que la entrada no se duplica, pero no puede fallar nunca. `EntradasDeVite::de()` deduplica su resultado con `array_unique` (`app/Support/EntradasDeVite.php:41`), así que `array_count_values($entradas)['resources/js/pwa.js']` nunca pasa de 1. Si el aplicador insertara la entrada dos veces, el test seguiría en verde. Así no se cumple la parte de «comprobar inserción e idempotencia» que pedía el ítem 4.
   - **Corrección:** después de la segunda pasada, contar sobre el texto del archivo. Por ejemplo:
     - `expect(substr_count($vite, "'resources/js/pwa.js',"))->toBe(1)`: solo la entrada real lleva coma; la del comentario no.
     - O, alternativamente, `expect(substr_count($vite, "'resources/js/pwa.js'"))->toBe(2)`: el comentario más una sola entrada.
   - Además, confirmar que el test falla si se quita la guarda `if (! EntradasDeVite::declara(...))` de `tools/aplicar-frontend-terreno.php:211`.

2. (Menor, no bloquea.) Dos detalles de comentarios:
   - `generador/Propagacion/Git.php:13` dice «Tres reglas» y enumera cuatro: cambiar a «Cuatro reglas».
   - `app/Support/EntradasDeVite.php:21` dice «travels al sistema»: cambiar a «viaja al sistema».

No encontré otros problemas de seguridad en esta ronda:
- El token de GitHub va solo en el entorno del proceso hijo.
- `git` siempre recibe sus argumentos como arreglo, sin pasar por el shell.
- El hallazgo MEDIO de semgrep en `tools/aplicar-frontend-terreno.php:669` ya escapa `$dest` con `escapeshellarg`.

VEREDICTO: CAMBIOS
