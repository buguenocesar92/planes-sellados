# Plan: correcciones de copilot-review (voucher + CI/CD), ronda 2 (la ronda 3 es la ÚLTIMA)

Repo `/home/cesar/Dev/muni/ferias-api-graneros`, rama `feature/claude-api-inscripciones`. Reglas: TDD, commit por
tarea `git commit --only -- <rutas>`, español Conventional Commits, sin Co-Authored-By, sin push, sin tocar `.claude/`.
Verificación con `2>&1 | tee -a .superpowers/minimax/copilot-voucher-r2/verificacion.txt`: `make test`, PHPStan en el
contenedor (incluir `tests/` si phpstan.neon no lo hace, sin bajar el nivel), Pint, bats con PATH limpio,
`npm run test:js`, `composer audit`.

NO tocar `resources/aviso-privacidad-v1.txt` ni `docs/aviso-privacidad-v1.txt`: la v1 es el registro histórico de lo
que se aceptó; su texto y su huella no cambian (decisión del arquitecto).

## Tarea 1 — La cola no guarda datos personales
`app/Notifications/InscripcionRecibida.php:34-36` y `PuestoAsignado.php:32-34` reciben `array $datos` con nombre y RUT
parcial, que quedan serializados en Redis. Cambiar a que reciban solo `string $feriaId, string $inscripcionId` (y el
tipo), y que `toMail()` (en el worker) lea la feria y la inscripción con `RepositorioFerias` y arme `DatosVoucher` ahí.
Si al ejecutarse la inscripción ya no existe, el correo no se envía (y se registra sin datos personales); si leer la
feria falla, se arma con `feria = null` como hoy. Ajustar los controladores y los tests existentes solo en la firma y
en cómo se capturan. Test nuevo: la notificación serializada (`serialize($n)`) no contiene el nombre, el RUT (completo
ni parcial), el teléfono ni el correo de la inscripción de prueba.

## Tarea 2 — El runner verificado con valores fijos
`deploy/isla-ferias-api.sh:~46`: `URL_RUNNER`, versión y `SHA256_RUNNER` son constantes `readonly`; solo se pueden
reemplazar si `ISLA_MODO_PRUEBA=1` (que usan los bats). Test bats: sin `ISLA_MODO_PRUEBA`, un `SHA256_RUNNER` en el
entorno no cambia la suma usada; con `ISLA_MODO_PRUEBA=1` sí.

## Tarea 3 — Tests null-safe
`tests/Feature/Ferias/VoucherCorreoTest.php:64,75,111`: comprobar `instanceof` de la notificación capturada antes de
usarla y que el fragmento de `parse_url` sea `string` antes de `parse_str`, fallando explícito si no. PHPStan nivel 8
sin errores sobre ese archivo.

## Fuera de alcance
Todo lo demás.

PLAN_LISTO
