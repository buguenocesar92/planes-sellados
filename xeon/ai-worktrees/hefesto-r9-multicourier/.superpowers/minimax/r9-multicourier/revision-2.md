1. `tests/Feature/Shipping/ShippingSurfacesTest.php:1` — Falta el archivo de pruebas de superficies; no aparece en `verificacion.txt` ni cubre la autorización, el precio servido por el backend ni las vistas sin PII. Corrige agregando y ejecutando literalmente las pruebas de aceptación de superficies.

2. `tests/Feature/Shipping/ShippingPurgedLabelTest.php:44` — El test existe, pero no aparece como ejecutado en `verificacion.txt`; el resumen final reporta `1621 passed` sin incluir esta suite. Corrige verificando que los cinco casos de etiquetas y avisos tardíos contra envíos depurados sean parte de la corrida verde.

VEREDICTO: CAMBIOS
