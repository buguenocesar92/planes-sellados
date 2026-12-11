## Revisión: rehacer la firma v2 del webhook CMS sobre develop (ronda 1)

Apruebo: los cuatro commits se reaplicaron tal como pide el plan y la evidencia de cada tarea coincide con lo que el plan exigía. Las dos objeciones de las revisiones anteriores quedaron resueltas: PHPStan corre ahora sobre el proyecto completo y la evidencia es nueva, en un slug nuevo.

**Rama y commits**
- Hay 4 commits sobre la base fija `8b0321ca`, cada uno con el mensaje original literal y sin atribución a IA.
- La verificación final confirma que `8b0321ca..HEAD` toca exactamente los 17 archivos que lista el plan y que el árbol queda limpio, sin el `.bak` de la mutación de Go.

**Rojo y verde de cada tarea, contrastados con la salida completa de `verificacion.txt`**
- **Tarea 1 (vectores):** el rojo da `FAILED (failures=5, errors=3)`. Los tres `KeyError` son los esperados (`sign_v2-0001`, `sign_v2-0008`, `verify_v2-0001`), y también fallan `test_el_readme_documenta_la_firma_v2_del_cms` y `test_esquema_de_cada_suite`. El verde da 38 tests OK, `--check` sin cambios, 1057 tests de Pest del paquete y gitleaks limpio.
- **Tarea 2, mutación:** la salida dice «alterado firma_cms_webhook-verify_v2-0001 (veredicto)» y Pest falla justo en ese id (`valid false` frente a `true`).
- **Tarea 2, firma de la base:** Pest falla con `Call to undefined method …CmsWebhookSignature::signV2()`, como pide el plan. Después los dos archivos se restauraron (`git diff --quiet` sale 0).
- **Tarea 2, verde:** Pest de los tres archivos, Pint y PHPStan completo sin rutas (`[OK] No errors`).
- **Tarea 3 (Go):** con la mutación a `^sha256=…$`, solo falla el subtest «con la cabecera propia la firma v2 del webhook viaja intacta». En verde pasan `gofmt`, `go vet` y `go test -race`, y aparecen exactamente 7 `--- PASS`.
- **Tarea 4 (documentación):** el único conflicto fue `CHANGELOG.md`. El bloque nuevo quedó primero dentro de `## Sin publicar` (`CHANGELOG.md:8-13`) y `numstat` da `6 0`. Las dos copias del contrato son idénticas, el patrón es `^(sha256|v2)=[a-f0-9]{64}$` y el cliente Astro está al día.
- **Tarea final:** `red-team-fuzzer` da 0 ALTO; los avisos MEDIO son secretos de prueba dentro de los vectores. `universal-pattern-detector` da 0 ALTO, en el barrido y archivo por archivo, con «1 archivos analizados» en cada uno.

**Código (sin cambios respecto de lo ya revisado)**
- `CmsWebhookSignature.php:34-44`: la firma v2 antepone el contexto y el largo en bytes del `event_id` (`strlen`).
- `CmsWebhookSignature.php:73-83`: compara en tiempo constante con `hash_equals`, revisa el formato antes de comparar y antes de todo exige un `event_id` válido.
- `CmsWebhookSignature.php:92-101`: si la ventana de v1 está mal configurada, rechaza y solo deja aviso cuando el HMAC es válido, así que nadie sin el secreto puede llenar el log.
- `config/headless.php:74-76` convierte la ventana a booleano o null y fija el emisor solo a `v1` o `v2`.
- `CloudflareGitRebuilder.php:203-205` elige la versión de firma según esa configuración.
- No encontré inyección, IDOR, SSRF nueva ni secretos reales en el código.

**Pendiente, ya declarado en el plan:** los tests con base de datos, entre ellos `HeadlessRebuildWebhookTest`, no se corrieron en local y su rojo no se reprodujo en ninguna ronda. Quedan para el criterio de cierre en la CI de GitHub después del push.

Las «warnings» que muestra Pest en los verdes son del entorno, no de este cambio: el worktree no tiene `.env` y lo que falla es su lectura (`file_get_contents`). Los códigos de salida fueron 0.

VEREDICTO: APROBADO
