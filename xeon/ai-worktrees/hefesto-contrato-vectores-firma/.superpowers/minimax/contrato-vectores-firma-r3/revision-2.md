El hallazgo anterior sobre la salvedad CMS quedó corregido en `README.md:33-34` y protegido por `test_generar.py:331-336`.

1. `core-rs/vectores/README.md:30-34`: falta la frase obligatoria del plan: “`verify_v1`/`verify_v2` de `firma_upstream` son especificación para el backend que verifique la firma; en Go solo prueban `UpstreamSignature` (el gateway no tiene verificador de upstream)”. Añadirla.

2. `core-rs/vectores/v1/test_generar.py:371-408`: faltan `CONTEOS_EXACTOS`/`test_conteo_exacto_por_funcion` y `test_cms_verify_ancla_el_valido_y_la_precedencia_por_id`. Añadir los conteos del plan y anclar por ID `verify-0001`, `0038`, `0039`, `0040` y `0041` con sus salidas completas.

3. `.superpowers/minimax/contrato-vectores-firma-r3/verificacion.txt:53-226`: no hay evidencia registrada para la suite completa de `packages/hefesto-php` ni para los dos PHPStan, aunque el plan exige esos comandos y sus salidas verdes. Registrar las verificaciones exactas del plan (`pest-paquete`, `phpstan` y `phpstan-paquete`), con `Tests: … passed` y `[OK] No errors`.

No detecto IDOR, SSRF, inyección ni secretos reales en el alcance revisado.

VEREDICTO: CAMBIOS
El hallazgo anterior sobre la salvedad CMS quedó corregido en `README.md:33-34` y protegido por `test_generar.py:331-336`.

1. `core-rs/vectores/README.md:30-34`: falta la frase obligatoria del plan: “`verify_v1`/`verify_v2` de `firma_upstream` son especificación para el backend que verifique la firma; en Go solo prueban `UpstreamSignature` (el gateway no tiene verificador de upstream)”. Añadirla.

2. `core-rs/vectores/v1/test_generar.py:371-408`: faltan `CONTEOS_EXACTOS`/`test_conteo_exacto_por_funcion` y `test_cms_verify_ancla_el_valido_y_la_precedencia_por_id`. Añadir los conteos del plan y anclar por ID `verify-0001`, `0038`, `0039`, `0040` y `0041` con sus salidas completas.

3. `.superpowers/minimax/contrato-vectores-firma-r3/verificacion.txt:53-226`: no hay evidencia registrada para la suite completa de `packages/hefesto-php` ni para los dos PHPStan, aunque el plan exige esos comandos y sus salidas verdes. Registrar las verificaciones exactas del plan (`pest-paquete`, `phpstan` y `phpstan-paquete`), con `Tests: … passed` y `[OK] No errors`.

No detecto IDOR, SSRF, inyección ni secretos reales en el alcance revisado.

VEREDICTO: CAMBIOS
