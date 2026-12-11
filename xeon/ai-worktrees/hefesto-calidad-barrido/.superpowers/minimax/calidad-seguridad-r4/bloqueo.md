# Bloqueo: Tarea final, `pest tests/Generador` sale 2

`verificar.sh calidad-seguridad-r4 final 'php -d memory_limit=1G vendor/bin/pest tests/Generador'` -> exit=2,
`Tests: 294 failed, 2526 warnings (15634 assertions)`.

- 293 de los 294 fallos son `QueryException SQLSTATE[HY000] [2002] Connection refused (mariadb, 127.0.0.1:3306,
  sistema_test)`: los tests de `tests/Generador/Modulos/**` y `fixtures/modulos/**` necesitan una MariaDB local que
  no esta levantada (`ss -ltn` sin 3306 ni 5432). Levantarla requiere Docker, prohibido sin `## Docker permitido`.
  El otro fallo es del mismo tipo en otra tabla (`caj_pruebas_cobrables`).
- No son los flakes conocidos (ComandoNewTest, UsarPaqueteCompartidoOrdenaImportsTest, ObsidianSyncRestosTest).
- Ademas hay ~2500 warnings `file_get_contents` en `Modulos/Soporte/*` (preexistentes, no tocados por el cambio).
- Foco del cambio: `CiDelNucleoTest.php` en verde (rc 0), pint rc 0. La suite completa corre en CI de GitHub.
Propuesta: el arquitecto acepta como evidencia `pest tests/Generador/CiDelNucleoTest.php` + CI del PR, o permite una MariaDB.
