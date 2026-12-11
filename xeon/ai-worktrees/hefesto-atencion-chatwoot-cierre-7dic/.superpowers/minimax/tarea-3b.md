## Tarea 3b: el TOC de `pg_restore` deja fuera el `COMMENT` del esquema `public` (bloqueante: hoy la restauracion falla contra una base real)

**Archivos**: `scripts/restore_db.py` (modificar), `tests/backup_restore.bats` (modificar).

**Por que es bloqueante**: ver Diagnostico (7). Con el filtro actual, `restore.py --confirmar` sobre una base REAL termina con `pg_restore: error: could not execute query: ERROR:  must be owner of schema public` y sale 1: el contrato de restauracion no funciona. Verificado el 8-dic contra `pgvector/pgvector:pg17` con las 100 tablas reales de Chatwoot 4.18.0.

**Qué cambiar**

1. `scripts/restore_db.py:117-118` — ampliar el filtro del TOC para excluir las DOS entradas del esquema `public`: la del esquema y su comentario. Sustituir el regex suelto por una funcion importable, para que se pueda probar sin Docker:

```python
def entradas_del_toc(toc):
    """Lineas del TOC que pg_restore debe ejecutar.

    El TOC de un pg_dump --schema=public real trae DOS entradas del esquema
    public: la del esquema (SCHEMA - public) y su comentario
    (COMMENT - SCHEMA public). Las dos se excluyen: el public ya existe en
    Supabase, lo posee pg_database_owner y el rol chatwoot_app no es su
    dueno, asi que ni CREATE SCHEMA ni COMMENT ON SCHEMA pueden ejecutarse.
    """
    def es_del_esquema_public(linea):
        return (re.match(r'^\d+;\s+\d+\s+\d+\s+SCHEMA\s+-\s+public(?:\s|$)', linea)
                or re.match(r'^\d+;\s+\d+\s+\d+\s+COMMENT\s+-\s+SCHEMA\s+public(?:\s|$)', linea))

    return [l for l in toc.splitlines() if not es_del_esquema_public(l)]
```

2. `scripts/restore_db.py` — `restaurar()` debe llamar a `entradas_del_toc(toc)` en vez del regex suelto. La funcion no imprime ni modifica nada.

**El test que lo prueba (TDD, completo)**: un test que use el TOC REAL que emite `pg_restore --list`, copiado del dump del 8-dic, y compruebe que el filtro deja fuera las dos entradas y conserva el resto. La suite no toca Docker, asi que el TOC va en un archivo de texto del test, no generado por `pg_dump`.

El test (anadir a `tests/backup_restore.bats`):

```bash
@test "el filtro del TOC deja fuera el esquema public y su comentario" {
  run python3 - <<'PYEOF'
import os, sys
sys.path.insert(0, os.environ['RAIZ'] + '/scripts')
from restore_db import entradas_del_toc
TOC = '\n'.join([
    '10; 2615 2200 SCHEMA - public pg_database_owner',
    '5231; 0 0 COMMENT - SCHEMA public pg_database_owner',
    '215; 1259 16409 TABLE public conversations postgres',
])
quedan = entradas_del_toc(TOC)
assert not any('SCHEMA - public' in l for l in quedan), quedan
assert not any('COMMENT - SCHEMA public' in l for l in quedan), quedan
assert any('TABLE public conversations' in l for l in quedan), quedan
print('TOC OK')
PYEOF
  [ "$status" -eq 0 ]
  [[ "$output" == *"TOC OK"* ]]
}
```

**Verificacion**
- Rojo: `bash $V integracion-atencion-chatwoot-7dic 3b --rojo 'bats tests/backup_restore.bats -f "TOC"'` → falla, `verificar.sh` sale 0.
- Verde: `bash $V integracion-atencion-chatwoot-7dic 3b 'bats tests/backup_restore.bats'` → todas `ok`, salida 0.

**Criterios de aceptacion**
- [ ] `entradas_del_toc` excluye la entrada `SCHEMA - public` Y la `COMMENT - SCHEMA public`, y conserva el resto del TOC.
- [ ] `restore_db.py` usa esa funcion (no queda regex suelta equivalente).
- [ ] El ensayo de la Tarea 5 restaura la base sin error y recupera la fila sembrada.

