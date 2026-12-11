# Bloqueo r4 — Tarea 1, paso 5 (verde), 4.º comando

Comando (verificacion.txt, tarea=1): `<PEST $(grep -rlE "getRoutes\(\)" tests | LC_ALL=C sort)>` → rc=1
`Tests: 3 failed, 310 passed (2088 assertions)`

Los 3 fallos son de `tests/Feature/App/MiSistemaTest.php` (:42, :77, :87), no de security.txt:
`Property [sistema.tenant.estado] does not exist.` / `Property [sistema.tenant.subdominio] does not exist.`

Causa: entorno, no el diff. `phpunit.xml:57` fuerza `REGISTRY_HOST=registry-test` (PostgreSQL del registro,
nombre que solo resuelve en la red Docker del stack); `pest.sh` corre Pest en el host y
`getent hosts registry-test` no resuelve. `MiSistemaTest` falla igual corrido solo (3 failed, 6 passed).
El diff (4 rutas de security.txt) no toca `App/MiSistema*` ni `app/Registry`.

Diagnóstico fuera de verificar.sh (no es evidencia sellada): los otros 20 archivos con `getRoutes()`
(sin MiSistemaTest) → `304 passed`.

Lo demás de la Tarea 1 quedó en verde en verificacion.txt: rojo correcto (2 failed, 22 passed), focal 24 passed,
pint --test passed, tests/Feature/Sitio 128 passed, `! grep SetCacheHeaders routes/sitio.php`.

Estado: código aplicado en el working tree, **sin commit** (el paso 5 no quedó entero en verde). La Tarea final
repite el mismo comando y fallará igual con este `pest.sh`. Decisión del arquitecto: excluir MiSistemaTest del
candado en el host (o dejarlo a la CI), o dar a pest.sh acceso al registry-test.
