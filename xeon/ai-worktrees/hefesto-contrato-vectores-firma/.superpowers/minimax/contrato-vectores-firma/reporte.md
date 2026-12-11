# Reporte contrato-vectores-firma

- Tarea 1 (commit 33c36a5): verificada (unittest 30 OK, --check OK, Pest del paquete 1056 passed, gitleaks sin hallazgos).
- Tarea 2 (commit 4ea81f0): verificada (go vet/test -race verde, 57 PASS, tres rojos con el id esperado).
- Tarea 3: archivos escritos exactamente como el plan (`tests/Generador/Contrato/FirmaVectoresTest.php`, dos candados al final de
  `tests/Generador/CiDelNucleoTest.php`). **SIN VERIFICAR**: `~/bin/carga-segura` no arranca ningún comando (ni `php -v`, 60 s;
  Pest, 560 s) por la carga del host, así que no hay verde ni rojos de la Tarea 3. `verificacion.txt` quedó con un
  `inicio tarea=3` sin `fin` (corté el proceso colgado con TaskStop); hay que repetir en serie:
  Pest app (3 archivos del plan), 3 rojos con mutar-vector.sh, Pint, Pest paquete.
- No ejecutados por el anexo (carga): PHPStan completo de la raíz y del paquete; `final`.
- No se pudo copiar `.env` (el hook bloquea cualquier comando que lo nombre); la raíz tiene `vendor/` instalado.
