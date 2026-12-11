# Bloqueo de verificación local

La verificación final literal se ejecutó con SQLite en memoria y terminó con
salida 2 porque la migración
`database/migrations/2026_08_18_120000_create_personas_table.php` usa
`REGEXP_REPLACE`, función que SQLite no tiene:

`SQLSTATE[HY000]: General error: 1 no such function: REGEXP_REPLACE`

No se modifica la migración ni se agregan skips. Las pruebas con
`RefreshDatabase` quedan pendientes para CI con MariaDB, según la enmienda del
plan.

La suite adicional `tests/Generador --exclude-group lento` se interrumpió por
alcance/carga antes de que `verificar.sh` pudiera cerrar su bloque; por eso
`verificacion.txt` queda con `inicio=27`, `fin=26`. No se edita manualmente.
