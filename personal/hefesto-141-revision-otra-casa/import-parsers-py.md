# import-parsers-py — revisión Codex (otra casa), 2026-12-04 07:29

codex
Resultado: CAMBIOS. Hay un hallazgo medio vigente en HEAD.

1. `data-py/src/hefesto_data/importer/parsers/sql_ddl.py:324`

   El parser tokeniza todo el archivo antes de descartar `INSERT/UPDATE/DELETE/MERGE`. Una sentencia de datos malformada puede abortar el archivo completo.

   Escenario:

   ```sql
   INSERT INTO datos VALUES ('sin cerrar;
   CREATE TABLE buena (id int);
   ```

   Produce `ParseFailure` y no extrae `buena`, contradiciendo el descarte seguro de datos. Corrección: identificar y neutralizar sentencias de datos antes de tokenizarlas; añadir regresión para datos malformados seguidos de DDL. No hay commit posterior que lo corrija.

Problemas medios históricos del carril —corregidos en HEAD—: symlinks con alias hacia `.env` (`scanner.py:84`), expansión ilimitada de enums (`summary.py:43`) y filtración de claves controladas por el origen en errores de esquema (`summary.py:145`). Fueron corregidos por `0a69b58c` y `420fe7d8`.

No encontré SSRF, IDOR, deserialización ejecutable ni ejecución del código origen. La batería completa no pudo ejecutarse por incompatibilidad local de pytest y ausencia de directorio temporal usable; sí verifiqué directamente las cuatro fixtures principales.

REVISION: CAMBIOS
