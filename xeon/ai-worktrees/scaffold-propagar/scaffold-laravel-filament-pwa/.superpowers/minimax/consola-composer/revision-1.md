Revisé la tarea `consola-composer` contra el plan sellado y la apruebo.

- **Prueba nueva:** `tests/Generador/Nucleo/WorkflowDeConsolaInstalaVendorTest.php` coincide palabra por palabra con la del plan (§1a).
- **Rojo antes del arreglo:** `verificacion.txt` muestra 3 pruebas fallando y 1 pasando, con salida 2. Las líneas que fallan (57, 67, 82) corresponden al archivo del diff, así que el rojo es real.
- **Verde después:** 5 pruebas pasan (23 aserciones), con salida 0, como pide el plan.
- **Pasos nuevos en `consola.yml`:**
  - «Setup PHP» (líneas 71-81) es idéntico al de `ci.yml:248-258`: el mismo commit fijado, `GITHUB_TOKEN: ''` y las mismas versión de PHP, extensiones, `coverage` y `tools`.
  - «Instalar dependencias PHP» usa exactamente la misma expresión de `COMPOSER_AUTH` que `ci.yml:274` y agrega `--no-scripts`.
  - Los dos van entre el checkout y «Setup Node.js». No se agregó caché ni ningún otro paso.
- **Comentarios:** se explican los tres motivos que pedía el plan (por qué hace falta `vendor/`, por qué `--no-scripts` y que el token no queda en disco). El comentario de «Tipos (tsc --noEmit)», que ya no era cierto, quedó corregido, y la cabecera tiene la línea nueva en «Qué comprueba».
- **Lo que no debía cambiar:** `on:`, `permissions: contents: read`, `concurrency` y `runs-on` siguen igual, sin permisos por job.
- **Alcance:** el diff toca solo los dos archivos autorizados, en un único commit en español y sin atribución a ninguna IA.
- **Seguridad:** no hay secretos escritos en el código. El token entra por `COMPOSER_AUTH` desde el secreto `COMPOSER_GH_TOKEN` (o `github.token` si no existe) y nunca se guarda en `auth.json`. La acción de terceros está fijada a un commit.
- **Verificaciones finales:** pint, PHPStan, `red-team-fuzzer` y `universal-pattern-detector` salieron con código 0. El único hallazgo MEDIO del detector está en `tools/aplicar-frontend-terreno.php`, que este cambio no toca.

Hay una diferencia menor que no bloquea: el cuerpo del commit tiene 4 líneas y el plan pedía 2-3. El contenido sí explica el porqué.

VEREDICTO: APROBADO
