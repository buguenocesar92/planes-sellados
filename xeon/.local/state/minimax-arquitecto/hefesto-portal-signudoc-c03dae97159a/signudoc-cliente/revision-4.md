**Veredicto: cambios.** El código de las tareas 1–4 sigue igual que en la ronda 3, que se aprobó. Lo nuevo es el commit `bea3281`: la `Idempotency-Key` pasa a ser `hp:sha256(tenant en minúsculas + "\n" + referencia)`. El plan pedía la referencia a secas, pero el cambio está bien hecho y con razón: el portal comparte una sola llave de SignuDoc, y con la referencia sola dos clientes con la misma referencia podían recibir el sobre del otro. Lo acepto como desviación justificada. El problema es que no hay verificación de ese commit y que la documentación quedó contradiciendo al código.

1. **Falta verificar el commit `bea3281`** (`verificacion.txt:11170`, `:11252` y `:11263`). Todo lo que hay en el archivo es anterior a ese commit:
   - La suite completa da `2693 passed`. La línea base de develop es 2629, así que hay 64 tests nuevos, que es lo que había antes de `bea3281`. Con los dos tests que agrega (`dos tenants con la misma referencia…` y `…con prefijo hp: y 67 caracteres`) deberían ser 66, o sea 2695.
   - `universal-pattern-detector` ubica `crearSobre` en `SignuDocClient.php:35`. Con `claveDeIdempotencia()` agregado arriba, hoy está cerca de la línea 47.
   - En los tramos que pude leer no aparecen esos dos tests nuevos. Tampoco aparece la salida de PHPStan ni la de Pint; un tramo central del archivo quedó sin leer.

   **Corrección:** volver a correr con `verificar.sh` sobre el HEAD actual:
   - `verificar.sh signudoc-cliente 1 '…pest tests/Unit/Firma tests/Feature/Firma/SignuDocClientTest.php'`
   - `verificar.sh signudoc-cliente 2 '…pest tests/Feature/Firma tests/Feature/AislamientoDeModelosTest.php tests/Feature/AislamientoPorTenantTest.php'`
   - `verificar.sh signudoc-cliente final '<comando final del plan: phpstan && pint --test && pest>'`, más `pest-contra-linea-base.sh`, `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`

   Lo esperado: PHPStan sin errores, Pint limpio, 85 fallas como la línea base, 0 fallas en `tests/Feature/Firma` y `tests/Unit/Firma`, y `2695 passed`.

2. **La documentación contradice el cambio de `bea3281`.** Ese commit tocó solo el cliente y sus tests:
   - **`docs/firma-signudoc.md:91-93`** dice que la referencia debe ser única «en todo el portal, no solo dentro del tenant» porque la `Idempotency-Key` se comparte. Eso ya no es cierto.
     - **Corrección:** decir que la referencia debe ser estable y única dentro del tenant. La clave que se manda es `hp:` + sha256(tenant_uuid en minúsculas + "\n" + referencia), así que dos tenants pueden repetir referencia sin cruzarse. `metadata.portal_ref` sigue llevando la referencia tal cual.
   - **`docs/firma-signudoc.md:77`** tiene el comentario «va como Idempotency-Key».
     - **Corrección:** «de ella (y del tenant) se deriva la Idempotency-Key».
   - **`app/Firma/DocumentoFirmable.php:19-20`** tiene en su docblock «va como `Idempotency-Key`».
     - **Corrección:** «de ella y de `tenantUuid()` se deriva la `Idempotency-Key` (`SignuDocClient::claveDeIdempotencia`), así que mandarlo dos veces no crea dos sobres».
   - **`CHANGELOG.md:30-34`**: agregar una línea que diga que la clave de idempotencia queda acotada al tenant: `hp:` + sha256(tenant + referencia).

VEREDICTO: CAMBIOS
