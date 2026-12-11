Revisé el diff contra el plan sellado y contrasté `verificacion.txt` con el código.

- **Expresión de `runs-on`:** `consola.yml` copia carácter por carácter la de `.github/workflows/ci.yml:46`, sin comillas añadidas, y le agrega `timeout-minutes: 30` debajo.
- **Comentario:** está encima de `runs-on`, en español, y dice lo que pide el plan: Xeon si `RUNNER_CI` vale `xeon` y GitHub si no, las PR desde forks siempre a GitHub, y volver a GitHub es borrar la variable. No menciona el caso `dependabot[bot]`, pero el plan no lo exige.
- **Resto del YAML:** no se tocaron los pasos, `on:`, `permissions:` ni `concurrency:`.
- **Prueba:**
  - Se agregó tal cual al final del archivo; las 4 existentes no cambiaron. `Yaml` ya estaba importado (línea 3).
  - Prueba el comportamiento de verdad: compara el valor parseado de ambos YAML, de modo que si `ci.yml` cambia, la prueba obliga a sincronizar.
- **Rojo:** registrado antes del cambio. Falló solo la prueba nueva (1 falla, 4 pasan) y el mensaje de la falla compara la expresión esperada contra `'ubuntu-latest'`. Es coherente con el diff.
- **Verde:** 6 pasan y 0 fallan, como pide el plan.
- **Verificaciones finales:** Pint, PHPStan, `red-team-fuzzer` y `universal-pattern-detector` salieron todas con código 0. El único hallazgo MEDIO del detector está en `tools/aplicar-frontend-terreno.php:669`, un archivo que este diff no toca. Los BAJO también son de otros archivos.
- **Commit:** hay uno solo, con el mensaje exacto del plan, cuerpo de 4 líneas con el porqué (el plan pedía 2-3; diferencia menor, no la cuento como cambio) y sin atribución a ninguna IA. Toca solo las dos rutas permitidas. El árbol quedó limpio y no hubo push.
- **Seguridad:** es solo la clave de runner del workflow; no hay secretos ni otros cambios. Las PR desde forks no llegan al runner propio, porque la expresión las manda a `ubuntu-latest`.
- **Alcance:** nada fuera de lo permitido.

VEREDICTO: APROBADO
