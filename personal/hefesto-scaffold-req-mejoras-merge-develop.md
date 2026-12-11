# hefesto-scaffold: req-mejoras-merge-develop aprobado (1-dic)

Rama `feature/req-mejoras`, merge 1100d468 (padres a04017d5 y d86a8095 de req-datapy, que trae develop 94ed15a7). Local, sin push: el PR va después de la cadena #145 → #143.
- **Conflicto:** `tests/Feature/MigracionesPortablesTest.php`. develop y req-mejoras arreglaron por separado el mismo defecto: `tablasDe()` veía tablas de otras bases en MariaDB. Queda la versión de develop, que es más estricta y lanza un error si la conexión no informa su esquema. Del lado de req-mejoras se conservan su `use QueryException` y su test de aceptación sin cambios.
- **Verificación:**
  - Rojo previo exit=1.
  - pest del archivo + Generador: 644 pasan, 8 se saltan (sin hosts de portabilidad).
  - Además, contra una MariaDB local real, con root y con un usuario sin privilegios: los dos tests de `tablasDe` pasan.
  - pint y PHPStan sin errores; red-team-fuzzer 0 ALTO y 0 MEDIO; universal-pattern-detector 9 BAJO, todos ajenos al cambio.
- **Construcción y revisión:** construyó MiniMax y revisó Opus 5.5, que lo aprobó en la ronda 1 (Copilot sin cuota y Codex no respondió en la cadena).
- **Observación:** MiniMax escribió en `verificacion.txt` la contraseña de la MariaDB desechable. Ese archivo no está versionado.
