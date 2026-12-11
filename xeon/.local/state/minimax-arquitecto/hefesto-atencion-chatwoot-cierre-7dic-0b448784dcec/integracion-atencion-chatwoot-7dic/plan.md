He leído el repo real (`scripts/`, `tests/`, `compose.yaml`, `deploy/`, `ops/`, `sql/`, `catalogo.yaml`, CI), el informe del 6-dic, la skill (`verificar.sh`, `zonas-sensibles.txt`) y las dosreviews previas. Abajo va el plan con cada punto de la crítica resuelto.

---

# Plan · cierre 7-dic · hefesto-atencion-chatwoot-supabase

Repo: `/home/cesar/ai-worktrees/hefesto-atencion-chatwoot-cierre-7dic` · rama `feature/minimax-integracion-atencion-7dic` · base `e4db5e4`
Slug: `integracion-atencion-chatwoot-7dic` · Verificador: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh <slug> <tarea|final> [--rojo] '<cmd>'`

## Diagnóstico

**(1) El manifiesto nunca declara las piezas.** `scripts/backup.py:121` escribe `'piezas': {n: sha256_de(destino / 'data.tar.gz') for n in []}`. La comprehension itera una lista **vacía** → el manifiesto siempre dice `piezas: {}`. Y aunque iterara, hashearía `data.tar.gz` entero, no cada pieza. Consecuencia: `manifest.json` no dice qué contiene el respaldo; `check_backup.py` (que solo mira las cinco claves de `scripts/check_backup.py:21`) nunca lee `piezas` y un respaldo sin pieza pasa la verificación y solo falla al restaurar.

**(2) Drift entre `kit.json` y la receta de despliegue.** `scripts/kit.json:104` exige `DB_HOST` y `scripts/kit.json:106` exige `DB_PASSWORD`; `scripts/kit.json:113` marca `DB_PASSWORD` como secreta. Pero `compose.yaml` solo interpola `POSTGRES_HOST` (líneas 9 y 93) y `POSTGRES_PASSWORD` (líneas 13 y 97): `DB_HOST` y `DB_PASSWORD` **no aparecen en ningún archivo del compose** (`compose.yaml`, `compose.bootstrap.yaml` — este último no interpola nada). `deploy/.env.example:6-22` declara 17 variables y ninguna es `DB_HOST`/`DB_PASSWORD`. `scripts/check-env.py:140-142` (`modo_real`) aborta con `VIOLACION: falta DB_HOST` / `VIOLACION: falta DB_PASSWORD` (rc=3). Alias heredados: `scripts/configure.py:7` tampoco los escribe. `scripts/check-env.py` no tiene ninguna regla que detecte este drift: `modo_ejemplo` (líneas 88-129) solo comprueba que el compose esté cubierto por `.env.example`, nunca al revés.

**(3) Extracción de tar sin filtro y sin acotar.** `scripts/restore.py:50` hace `archive.extractall(temp)` y `scripts/restore_db.py:51` hace `tf.extract(miembro, destino)`, ambos sin `filter=`. `README.md:24` declara Python 3.11+. En 3.12/3.13 el filtro por defecto de `tarfile` es `fully_trusted` y avisa con `DeprecationWarning`; en 3.14 pasa a `data`. La única defensa es `scripts/check_backup.py:48-61` (`valida_tar`), que corre en otro proceso: si se salta o queda desactualizado, la extracción no filtra nada. Además `restore_db.py:46-52` extrae **todos** los archivos del tar, no solo las piezas declaradas.

**(4) Falta el ensayo real.** El informe del 6-dic (`~/Dev/reports/personal/hefesto-atencion-chatwoot-supabase-cierre-5dic.md:11-12`) dice que el ensayo usó *“PostgreSQL 17 y Redis 7.4 efímeros (web/worker = contenedor alpine con el mismo volumen /app/storage, porque la imagen de Chatwoot no está en local)”*: nunca corrió `chatwoot/chatwoot:v4.18.0-ce`, ni el esquema real de Chatwoot, ni pgvector. No hay ningún script de ensayo en el repo (`archivos.txt` no lista ninguno).

**(5) `check_backup.py` no valida las piezas.** `scripts/check_backup.py:64-107` valida manifiesto, `status`, `sha256`, `SHA256SUMS`, rutas del tar y secretos en claro. **Nunca lee la clave `piezas`** ni compara contra `scripts/kit.json`.

**(6) El estado de despliegue es una afirmación no re-verificable.** `catalogo.yaml:31-33` dice `coolify.verificado: true`, `fecha: 2026-12-06`; `catalogo.yaml:49-51` dice `respaldo.ultimo_ensayo.fecha: 2026-12-06`. Hoy la API de Coolify responde **401** y en esta máquina no hay token: el estado “no-desplegado” se apoya en una consulta de hace dos días que ya no se puede repetir. `deploy/README.md:53-57` repite la afirmación.

**Riesgo latente que el ensayo debe destapar (NO VERIFICADO en ejecución):** `compose.yaml:21` fija `REDIS_URL: redis://redis:637` mientras `compose.yaml:52` arranca Redis con `redis-server --requirepass "$$REDIS_PASSWORD"`. Un cliente que solo lee `REDIS_URL` no puede autenticarse (NOAUTH). `docs/SUPABASE.md:29` y `ops/prepare.sh:4` presuponen que la imagen trae `db:chatwoot_prepare` (NO VERIFICADO: no se ha ejecutado la imagen real).

**(7) La restauracion falla en una base REAL: el filtro del TOC deja pasar el `COMMENT` del esquema `public`.** VERIFICADO por ejecucion en este entorno (ensayo real con `pgvector/pgvector:pg17`, `chatwoot/chatwoot:v4.18.0-ce` y `redis:7.4-alpine`, 8-dic). `scripts/restore_db.py:117-118` filtra del TOC la entrada `SCHEMA - public` con `re.match(r'^\d+;\s+\d+\s+\d+\s+SCHEMA\s+-\s+public(?:\s|$)', l)`, pero el TOC de un `pg_dump --schema=public` real trae DOS entradas del esquema `public`: la del esquema (`10; 2615 2200 SCHEMA - public pg_database_owner`, que SI se filtra) y SU COMENTARIO (`5231; 0 0 COMMENT - SCHEMA public pg_database_owner`, que NO se filtra). Al restaurar, `pg_restore` ejecuta `COMMENT ON SCHEMA public IS 'standard public schema';` y aborta con `pg_restore: error: could not execute query: ERROR:  must be owner of schema public` (exit 1). Con el filtro ampliado a las dos entradas, la restauracion completa sin error (verificado: 100 tablas creadas y la fila sembrada recuperada). **Este es el bug que hace que el contrato de restauracion NO funcione hoy contra una base real**; el ensayo del 6-dic no lo detecto porque su `web`/`worker` eran un stub alpine y nunca hubo un `pg_restore` contra un `public` de verdad. En Supabase el `public` lo posee `pg_database_owner` y el rol `chatwoot_app` no es su dueno: el fallo se repetiria en produccion.

**Zona sensible:** el diff toca `compose.yaml`, `.env.example` y `deploy/` → casa con `~/.claude/skills/minimax-con-arquitecto-claude/scripts/zonas-sensibles.txt` líneas 12, 14 y 15 → la aprobación de la cadena quedará **provisional** y exigirá `confirmar` antes de publicar.

**Corrección del borrador anterior (esta sesión, sobre el código real):** el worktree tiene **dos** `.bats` (`tests/env_example.bats` con 6 tests, `tests/backup_restore.bats` con 12 → 18, la cifra del informe del 6-dic) y `scripts/zonas-sensibles.txt` **no** está en el repo (está en la skill). Todo lo de abajo se escribió contra los archivos de este worktree.

## Patrones de diseño (Refactoring Guru)

**No.** Es corrección de causa (comprensión vacía, alias muertos, extracción sin filtro) más un módulo utilitario con dos funciones y tres llamadores; no hay familia de algoritmos intercambiables con un cliente que elija en tiempo de ejecución, que es lo que un patrón de Refactoring Guru describe.

## Corrección punto por punto de la crítica (borrador-1 → este plan)

| # | Objeción | Dónde se resuelve |
|---|---|---|
| 1 | `extrae_piezas(..., ['public.dump'])` rompía `restore_db.py` | T3: dos conjuntos, `PERMITIDAS` (kit) y `pedidas` (a extraer); test que extrae 1 de 3 y no falla |
| 2 | El test “modo real” no podía dar 0 (faltaba `CHAT_HOST`) | T1: `genera_env_sintetico` suma `CHAT_HOST` y valores secretos **distintos** |
| 3 | El ensayo nunca levantaba `web`/`worker` → `backup.py` aborta (`backup.py:73-78`) | T5: `up -d redis web worker` + espera de `healthy` antes de respaldar |
| 4 | Firma del filtro `tarfile` sin verificar | T3: `valida_miembro(miembro, ruta_destino=None)` (acepta 1 y 2 argumentos) + test que **extrae de verdad** |
| 5 | El arreglo de `REDIS_URL` no tenía archivo ni test | T4: `compose.yaml` + test estático en `tests/env_example.bats` |
| 6 | Dos invocaciones distintas de `docker compose` | T5: invariante explícita (el override debe llamarse `compose.override.yaml`) + check del nombre del contenedor |
| 7 | El override no declaraba `depends_on: db` en `worker`/`prepare` | T5: el override los declara |
| 8 | `db:chatwoot_prepare` sin verificar y sin plan B | T5: diagnóstico `rails -T` + plan B `db:migrate` documentado |
| 9 | `rm -rf "$WORK"` con `HEFESTO_ENSAYO_DIR` | T5: solo se borra si el script creó el directorio |
| 10 | Los respaldos antiguos dejan de verificar | T2: nota explícita en el plan y en el informe; el conjunto exigido se aplica solo al software del kit |
| 11 | Documentación prometida y orden de tareas | T2 documenta la regla del digest; **T5 (ensayo) va antes de T6 (catálogo)**; la propagación se registra en el informe |
| 12 | Verificación final con comando inválido y sin `ruff` | Final: un solo `universal-pattern-detector --with-semgrep`, se renderiza `compose.bootstrap.yaml`, se compilan y lintean los `.py`, y `restore_db.py` deja de importar `tarfile` |
| 13 | Test del `DeprecationWarning` dependiente de la versión | T3: el test rojo es de **comportamiento** (traversal), no de warning; el warning queda como aserción secundaria |
| 14 | Se perdía el segundo `restore` con código 5 | T5: el ensayo lo comprueba |
| 15 | El test del catálogo solo cubría un subconjunto | T6: igualdad en ambos sentidos |
| 16 | Diagnóstico contra un árbol distinto | Corregido arriba (dos `.bats`, ruta de zonas sensibles) |
| 17 | `$S` sin definir | Todos los comandos usan la ruta absoluta de `verificar.sh` |
| 18 | Códigos de salida inconsistentes | T3: tabla de códigos; violación de contrato = **2** en los dos scripts; 5 = destino no vacío |

## Tarea 1: contrato de variables del kit, de la receta y del compose

**Archivos**: `scripts/kit.json` (modificar), `.env.example` (modificar), `scripts/check-env.py` (modificar), `tests/ayudante.bash` (modificar), `tests/env_example.bats` (modificar).

**Qué cambiar**

1. `scripts/kit.json` — borrar `DB_HOST` (línea 104) y `DB_PASSWORD` (línea 106) de `env_requeridas`, y `DB_PASSWORD` (línea 113) de `env_secretas`. Queda:
```json
  "env_requeridas": [
    "CHAT_HOST",
    "SECRET_KEY_BASE",
    "REDIS_PASSWORD",
    "POSTGRES_HOST",
    "POSTGRES_USERNAME",
    "POSTGRES_PASSWORD",
    "DB_NAME",
    "DB_SSLMODE"
  ],
  "env_secretas": [
    "SECRET_KEY_BASE",
    "REDIS_PASSWORD",
    "POSTGRES_PASSWORD"
  ],
```
2. `.env.example` — borrar las líneas `DB_HOST=db.REEMPLAZAR.supabase.co` (14) y `DB_PASSWORD=GENERAR` (16). Ninguna variable del compose las usa.
3. `scripts/check-env.py` — añadir dos funciones antes de `modo_ejemplo` (línea 88):
```python
def variables_de_la_receta(raiz):
    """Los NOMBRES de las variables que declara la receta de despliegue."""
    receta = raiz / 'deploy' / '.env.example'
    if not receta.is_file():
        return None
    _, nombres = leer_env(receta)
    return set(nombres)


def compara_contrato_de_receta(raiz, kit, errores):
    """El kit, la receta de despliegue y el compose deben declarar lo mismo.

    Sin esta regla, kit.json puede exigir DB_HOST (un alias que el compose no
    usa) y la receta no declararlo: el despliegue real aborta con
    'VIOLACION: falta DB_HOST' aunque esa variable no exista en ningun sitio.
    """
    declaradas = variables_de_la_receta(raiz)
    if declaradas is None:
        errores.append('falta deploy/.env.example (la receta de despliegue)')
        return
    exigidas = set(kit.get('env_requeridas', []))
    compose_vars = variables_del_compose(raiz)
    for var in sorted(exigidas - declaradas):
        errores.append('falta ' + var + ' en deploy/.env.example (el kit lo exige)')
    for var in sorted(exigidas - compose_vars):
        errores.append(var + ' se exige en el kit pero el compose no la usa: alias muerto')
    for var in sorted(compose_vars - declaradas):
        errores.append('falta ' + var + ' en deploy/.env.example (la usa el compose)')
```
y en `modo_ejemplo`, justo antes del `if errores:` (línea 124), añadir una línea: `compara_contrato_de_receta(raiz, kit, errores)`.
4. `tests/ayudante.bash` — (a) en `genera_env_sintetico` (líneas 12-45) **sustituir** el bloque de variables por este (añade `CHAT_HOST`, quita `DB_HOST`/`DB_PASSWORD`, y da **valores distintos** a cada secreta: `check-env.py:150-155` rechaza dos secretas con el mismo valor y hoy `SECRET_KEY_BASE` y `REDIS_PASSWORD` son idénticos):
```
COMPOSE_PROJECT_NAME=hefesto-kit-prueba
CHAT_HOST=prueba.example.invalid
PUBLIC_URL=https://prueba.example.invalid
APP_URL=https://prueba.example.invalid
APP_HOST=prueba.example.invalid
POSTGRES_HOST=db.prueba.example.invalid
POSTGRES_USERNAME=rol_app_prueba
POSTGRES_PASSWORD=clave-sintetica-de-prueba-0000000000000000
DB_NAME=postgres
DB_USER=rol_app_prueba
DB_SSLMODE=require
JWT_SECRET=secreto-sintetico-de-prueba-0000000000000000
SECRET_PASSWORD=secreto-sintetico-de-prueba-1111111111111111
REDIS_PASSWORD=secreto-sintetico-de-prueba-2222222222222222
SECRET_KEY_BASE=secreto-sintetico-de-prueba-3333333333333333
MB_ENCRYPTION_SECRET_KEY=secreto-sintetico-de-prueba-4444444444444444
ADMIN_PASSWORD=secreto-sintetico-de-prueba-5555555555555555
INITIAL_ADMIN_EMAIL=admin@example.invalid
ALLOWED_EMAILS=operador@example.invalid
SUPPORT_EMAIL=soporte@example.invalid
NOREPLY_EMAIL=no-reply@example.invalid
SUPABASE_DEDICATED_CONFIRMED=true
SUPABASE_DATA_API_DISABLED=true
SMTP_READY=false
SMTP_HOST=
SMTP_USERNAME=
SMTP_PASSWORD=
INITIAL_SETUP_COMPLETE=false
```
   (b) en `repo_temporal` (líneas 48-62) añadir una línea más de copia: `copia_si_existe "$RAIZ/deploy" "$destino/deploy"` (para que el test de la receta encuentre `deploy/.env.example`).
5. `tests/env_example.bats` — añadir al final un `teardown()` que borre `$TMP_REPO` si existe, y estos tres tests:
```bash
@test "check-env.py en modo real acepta un .env sin DB_HOST ni DB_PASSWORD" {
  TMP_REPO="$(mktemp -d)"
  repo_temporal "$TMP_REPO" >/dev/null
  grep -vE '^(DB_HOST|DB_PASSWORD)=' "$TMP_REPO/.env" > "$TMP_REPO/.env.tmp"
  mv "$TMP_REPO/.env.tmp" "$TMP_REPO/.env"
  run python3 "$TMP_REPO/scripts/check-env.py" --modo real
  [ "$status" -eq 0 ]
  [[ "$output" != *"DB_HOST"* ]]
  [[ "$output" != *"DB_PASSWORD"* ]]
}

@test "check-env.py en modo ejemplo rechaza una variable que la receta no declara" {
  TMP_REPO="$(mktemp -d)"
  repo_temporal "$TMP_REPO" >/dev/null
  python3 - "$TMP_REPO/scripts/kit.json" <<'PYEOF'
import json,sys
ruta=sys.argv[1]
kit=json.load(open(ruta))
kit['env_requeridas'].append('VARIABLE_FANTASMA')
json.dump(kit,open(ruta,'w'),indent=2)
PYEOF
  run python3 "$TMP_REPO/scripts/check-env.py" --modo ejemplo
  [ "$status" -eq 3 ]
  [[ "$output" == *"VARIABLE_FANTASMA"* ]]
}

@test "check-env.py en modo ejemplo avisa si la receta no declara una variable del compose" {
  TMP_REPO="$(mktemp -d)"
  repo_temporal "$TMP_REPO" >/dev/null
  grep -v '^CHAT_HOST=' "$TMP_REPO/deploy/.env.example" > "$TMP_REPO/deploy/.env.tmp"
  mv "$TMP_REPO/deploy/.env.tmp" "$TMP_REPO/deploy/.env.example"
  run python3 "$TMP_REPO/scripts/check-env.py" --modo ejemplo
  [ "$status" -eq 3 ]
  [[ "$output" == *"CHAT_HOST"* ]]
}
```

**Verificación** (V = `/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh`)
- Rojo: `bash $V integracion-atencion-chatwoot-7dic 1 --rojo 'bats tests/env_example.bats'` → los 3 tests nuevos fallan (`not ok 7`, `not ok 8`, `not ok 9`) y `verificar.sh` sale **0**.
- Verde: `bash $V integracion-atencion-chatwoot-7dic 1 'bats tests/env_example.bats'` → `1..9` y **9/9 `ok`**, salida 0.

**Criterios de aceptación**
- [ ] `python3 scripts/check-env.py --modo real` sobre un `.env` sin `DB_HOST`/`DB_PASSWORD` sale 0.
- [ ] `python3 scripts/check-env.py --modo ejemplo` sale 0 con el `kit.json` nuevo.
- [ ] `check-env.py --modo ejemplo` sale 3 nombrando `VARIABLE_FANTASMA` si el kit exige una variable que la receta no declara.
- [ ] `check-env.py --modo ejemplo` sale 3 nombrando `CHAT_HOST` si la receta no declara una variable del compose.
- [ ] Ni `.env.example` ni `scripts/kit.json` contienen `DB_HOST` ni `DB_PASSWORD`.

## Tarea 2: digest por pieza en el manifiesto y validación en `check_backup.py`

**Archivos**: `scripts/backup.py` (modificar), `scripts/check_backup.py` (modificar), `deploy/README.md` (modificar), `tests/backup_restore.bats` (modificar).

**Qué cambiar**

1. `scripts/backup.py` — en el bloque del tar (líneas 98-101) acumular el digest de **cada pieza**:
```python
            datos = destino / 'data.tar.gz'
            digests_piezas = {}
            with tarfile.open(datos, 'w:gz') as tf:
                for nombre in piezas:
                    ruta_pieza = escenario / nombre
                    tf.add(ruta_pieza, arcname=nombre)
                    # El digest es de la pieza, no del tar entero: el manifiesto
                    # declara el sha256 de cada pieza.
                    digests_piezas[nombre] = sha256_de(ruta_pieza)
```
   y en el manifiesto (línea 121) sustituir la línea por `'piezas': digests_piezas,`.
   (Los digests se acumulan **dentro** del `with tempfile.TemporaryDirectory` (línea 86): el directorio ya no existe cuando se escribe el manifiesto.)
   Actualizar el docstring (líneas 2-10): la línea 7 pasa a `manifest.json software, version, database, sha256, status + piezas (sha256 de cada pieza)`.
2. `scripts/check_backup.py` — al inicio del archivo, después de `SECRETOS` (línea 27), añadir:
```python
RUTA_KIT = Path(__file__).resolve().parents[1] / 'scripts' / 'kit.json'
KIT = json.loads(RUTA_KIT.read_text()) if RUTA_KIT.is_file() else {}
PIEZAS_DEL_KIT = KIT.get('piezas', [])
SOFTWARE_DEL_KIT = KIT.get('software')
```
   añadir estas dos funciones después de `valida_tar` (línea 61):
```python
def sha256_de_miembro(tf, miembro):
    """sha256 del contenido de un miembro del tar, leido por bloques."""
    flujo = tf.extractfile(miembro)
    if flujo is None:
        return None
    digest = hashlib.sha256()
    for bloque in iter(lambda: flujo.read(1024 * 1024), b''):
        digest.update(bloque)
    return digest.hexdigest()


def valida_piezas(src, manifiesto):
    """El manifiesto declara las piezas del kit y su digest es el del contenido
    real dentro de data.tar.gz."""
    piezas = manifiesto.get('piezas')
    if not isinstance(piezas, dict) or not piezas:
        salir(2, 'El manifiesto no declara las piezas del respaldo')
    with tarfile.open(src / 'data.tar.gz', 'r:gz') as tf:
        miembros = {m.name: m for m in tf.getmembers() if m.isfile()}
        for nombre in sorted(piezas):
            digest = piezas[nombre]
            if not isinstance(digest, str) or len(digest) != 64:
                salir(2, 'Digest invalido de la pieza: ' + nombre)
            if nombre not in miembros:
                salir(2, 'La pieza declarada no esta en data.tar.gz: ' + nombre)
            if sha256_de_miembro(tf, miembros[nombre]) != digest:
                salir(2, 'Digest incorrecto de la pieza: ' + nombre)
        extra = sorted(set(miembros) - set(piezas))
        if extra:
            salir(2, 'Pieza no declarada en el respaldo: ' + ', '.join(extra))
    # El conjunto exigido solo se aplica a los respaldos de este kit: un
    # respaldo de otro software se verifica por sus digests, no por nuestro
    # catalogo de piezas.
    if manifiesto.get('software') == SOFTWARE_DEL_KIT:
        esperadas = set(PIEZAS_DEL_KIT)
        declaradas = set(piezas)
        if declaradas != esperadas:
            faltan = sorted(esperadas - declaradas)
            sobran = sorted(declaradas - esperadas)
            salir(2, 'El manifiesto no declara las piezas del kit. Faltan: '
                 + (', '.join(faltan) if faltan else '-')
                 + '. Sobran: ' + (', '.join(sobran) if sobran else '-'))
```
   llamar `valida_piezas(src, m)` dentro de `verifica()`, justo después de `valida_tar(datos)` (línea 102). Actualizar el docstring (líneas 4-9): el código 2 cubre también “pieza declarada ausente, digest alterado o pieza no declarada”.
3. `deploy/README.md` — en la sección «Respaldo» (después de la línea 48) añadir:
```
El manifiesto declara en `piezas` el sha256 de cada pieza (no el del tar entero).
`check_backup.py` recalcula ese digest dentro de `data.tar.gz` y rechaza el
respaldo si falta una pieza del kit, sobra una, o el digest no coincide.
```
4. `tests/backup_restore.bats` — añadir estos tres tests al final:
```bash
@test "el manifiesto declara el sha256 de cada pieza y coincide con el tar" {
  run bash -c "cd '$TMP_REPO' && python3 scripts/backup.py"
  [ "$status" -eq 0 ]
  dir="$(find "$TMP_REPO/backups" -mindepth 1 -maxdepth 1 -type d | sort -r | sed -n 1p)"
  run python3 - "$dir" <<'PYEOF'
import hashlib,json,sys,tarfile
from pathlib import Path
d=Path(sys.argv[1])
m=json.loads((d/'manifest.json').read_text())
piezas=m.get('piezas')
assert isinstance(piezas,dict) and piezas, 'el manifiesto no declara piezas'
assert set(piezas)=={'public.dump','redis.tar.gz','storage.tar.gz'}, sorted(piezas)
with tarfile.open(d/'data.tar.gz','r:gz') as tf:
    for nombre,digest in piezas.items():
        assert len(digest)==64, 'digest corto: '+nombre
        h=hashlib.sha256(tf.extractfile(tf.getmember(nombre)).read()).hexdigest()
        assert h==digest, 'digest no coincide: '+nombre
PYEOF
  [ "$status" -eq 0 ]
}

@test "check_backup.py rechaza un manifiesto que no declara una pieza exigida" {
  run bash -c "cd '$TMP_REPO' && python3 scripts/backup.py"
  [ "$status" -eq 0 ]
  dir="$(find "$TMP_REPO/backups" -mindepth 1 -maxdepth 1 -type d | sort -r | sed -n 1p)"
  python3 - "$dir/manifest.json" <<'PYEOF'
import json,sys
ruta=sys.argv[1]
m=json.load(open(ruta))
m.setdefault('piezas',{}).pop('redis.tar.gz',None)
json.dump(m,open(ruta,'w'))
PYEOF
  run python3 "$TMP_REPO/scripts/check_backup.py" "$dir"
  [ "$status" -eq 2 ]
}

@test "check_backup.py rechaza el digest alterado de una pieza" {
  run bash -c "cd '$TMP_REPO' && python3 scripts/backup.py"
  [ "$status" -eq 0 ]
  dir="$(find "$TMP_REPO/backups" -mindepth 1 -maxdepth 1 -type d | sort -r | sed -n 1p)"
  python3 - "$dir/manifest.json" <<'PYEOF'
import json,sys
ruta=sys.argv[1]
m=json.load(open(ruta))
m.setdefault('piezas',{})['public.dump']='0'*64
json.dump(m,open(ruta,'w'))
PYEOF
  run python3 "$TMP_REPO/scripts/check_backup.py" "$dir"
  [ "$status" -eq 2 ]
}
```

**Consecuencia que hay que documentar (no es un defecto)**: todo respaldo hecho con el `backup.py` anterior (manifiesto con `piezas: {}`) deja de verificar (`check_backup.py` sale 2) y por tanto no restaura con este kit. Se conservan como archivo; el informe (Tarea 6) lo dice y la recipes de traspaso (`docs/RESPALDOS-TRASPASO.md`) queda fuera de alcance.

**Verificación**
- Rojo: `bash $V integracion-atencion-chatwoot-7dic 2 --rojo 'bats tests/backup_restore.bats -f "manifiesto declara el sha256"'` → falla, `verificar.sh` sale 0.
- Verde: `bash $V integracion-atencion-chatwoot-7dic 2 'bats tests/backup_restore.bats'` → `1..15`, **15/15 `ok`**, salida 0.

**Criterios de aceptación**
- [ ] `manifest.json` contiene `piezas` con las 3 claves y un sha256 de 64 hex cada una.
- [ ] Cada digest coincide con el sha256 del miembro correspondiente dentro de `data.tar.gz`.
- [ ] `check_backup.py` sale 2 si falta una pieza exigida, si sobra una, si el digest no coincide o si el tar trae una pieza no declarada.

## Tarea 3: extracción acotada a las piezas del kit, con filtro propio

**Archivos**: `scripts/kit_piezas.py` (crear), `scripts/restore.py` (modificar), `scripts/restore_db.py` (modificar), `tests/backup_restore.bats` (modificar).

**Qué cambiar**

1. Crear `scripts/kit_piezas.py` (contenido exacto):
```python
#!/usr/bin/env python3
"""Piezas de un respaldo de Hefesto: un solo lugar con las dos reglas.

1. Del tar de un respaldo solo se extraen las piezas declaradas en
   scripts/kit.json. Lo que no sea pieza del kit es un respaldo invalido.
2. La extraccion no depende del filtro por defecto de tarfile: cada miembro se
   valida siempre (ruta relativa, sin .., solo archivo o directorio) y, si la
   version de Python lo trae, se usa ademas el filtro de tarfile (disponible
   desde 3.12 y retroportado a 3.11.4+).

En 3.12 y 3.13 el filtro por defecto de tarfile es 'fully_trusted' y avisa con
DeprecationWarning; en 3.14 pasa a ser 'data'. Extraer sin validar las rutas es
escribir fuera del destino.
"""
import json
import os
import tarfile
from pathlib import Path, PurePosixPath

RAIZ = Path(__file__).resolve().parents[1]
KIT = json.loads((RAIZ / 'scripts' / 'kit.json').read_text())
PERMITIDAS = list(KIT.get('piezas', []))
HAY_FILTRO = hasattr(tarfile, 'data_filter')


class PiezaInvalida(Exception):
    """El respaldo no cumple el contrato de piezas del kit."""


def valida_miembro(miembro, ruta_destino=None):
    """Rechaza rutas fuera del destino y tipos que no sean archivo o directorio.

    Se usa como filtro de tarfile (que lo llama con dos argumentos: miembro y
    ruta de destino) y como validacion previa (que lo llama con uno). La
    decision NO depende nunca del segundo argumento.
    """
    nombre = miembro.name
    if nombre.startswith('/') or os.path.isabs(nombre):
        raise PiezaInvalida('Ruta no admitida (absoluta): ' + nombre)
    if '..' in PurePosixPath(nombre).parts:
        raise PiezaInvalida('Ruta no admitida (salto): ' + nombre)
    if not (miembro.isfile() or miembro.isdir()):
        raise PiezaInvalida('Tipo de entrada no admitido: ' + nombre)
    return miembro


def extrae_piezas(ruta_tar, destino, piezas=None):
    """Extrae SOLO las piezas pedidas de data.tar.gz.

    PERMITIDAS = las piezas del kit (scripts/kit.json): nada mas puede salir
    del tar. piezas = las que se extraen ahora (por defecto, todas las del kit).

    Falla si el tar trae algo que no es pieza del kit, si un miembro tiene una
    ruta no admitida o si falta alguna de las piezas pedidas.
    """
    pedidas = list(PERMITIDAS if piezas is None else piezas)
    destino = Path(destino)
    destino.mkdir(parents=True, exist_ok=True)
    extraidas = []
    with tarfile.open(ruta_tar, 'r:gz') as tf:
        for miembro in tf.getmembers():
            valida_miembro(miembro)
            if not miembro.isfile():
                continue
            if miembro.name not in PERMITIDAS:
                raise PiezaInvalida('Pieza no esperada en el respaldo: ' + miembro.name)
            if miembro.name not in pedidas:
                continue
            if HAY_FILTRO:
                tf.extract(miembro, destino, filter=valida_miembro)
            else:
                tf.extract(miembro, destino)
            extraidas.append(miembro.name)
    faltan = [p for p in pedidas if p not in extraidas]
    if faltan:
        raise PiezaInvalida('El respaldo no trae la pieza: ' + ', '.join(faltan))
    return sorted(extraidas)
```
2. `scripts/restore.py` — **no duplicar** `import sys` (ya está en la línea 5) ni `from pathlib import Path` (línea 8). Añadir después de la línea 12 (`BACKUP_CHECK = ...`):
```python
sys.path.insert(0, str(Path(__file__).resolve().parent))
from kit_piezas import PiezaInvalida, extrae_piezas  # noqa: E402
```
   Sustituir las líneas 48-51:
```python
    with tempfile.TemporaryDirectory(prefix="hefesto-chatwoot-restore-") as temp:
        extrae_piezas(args.backup / "data.tar.gz", Path(temp))
        base = Path(temp)
```
   Y sustituir el bloque final (líneas 61-65) por:
```python
if __name__ == "__main__":
    try:
        raise SystemExit(main())
    except PiezaInvalida as exc:
        print(str(exc), file=sys.stderr)
        raise SystemExit(2)
    except (OSError, RuntimeError, tarfile.TarError) as exc:
        print(str(exc), file=sys.stderr)
        raise SystemExit(5)
```
   (El5 sigue siendo “el destino no está vacío o la restauración falló”: `restore.py:44-47` lo devuelve; una violación del contrato del respaldo es 2.)
3. `scripts/restore_db.py` — **quitar `import tarfile`** (línea 21, quedaría sin uso: F401). Añadir después de la línea 28 (`KIT = json.loads(...)`):
```python
sys.path.insert(0, str(ROOT / 'scripts'))
from kit_piezas import PiezaInvalida, extrae_piezas  # noqa: E402
```
   Sustituir `extrae()` (líneas 46-52) por:
```python
def extrae(respaldo, destino):
    """Extrae SOLO el volcado de la base. Las rutas ya fueron validadas."""
    extrae_piezas(respaldo / 'data.tar.gz', destino, ['public.dump'])
    return destino
```
   y en `main()` (líneas 148-150) sustituir por:
```python
    with tempfile.TemporaryDirectory(prefix='hefesto-restore-') as tmp:
        try:
            destino = extrae(respaldo, Path(tmp))
        except PiezaInvalida as exc:
            print(str(exc), file=sys.stderr)
            raise SystemExit(2)
        muestra_plan(respaldo, KIT.get('piezas', []))
```
4. `tests/backup_restore.bats` — añadir estos tres tests al final:
```bash
@test "kit_piezas rechaza una ruta con .. y una ruta absoluta" {
  TMP_REPO="$(mktemp -d)"
  repo_temporal "$TMP_REPO" >/dev/null
  run python3 - "$TMP_REPO" <<'PYEOF'
import io,sys,tarfile
from pathlib import Path
raiz=Path(sys.argv[1])
sys.path.insert(0,str(raiz/'scripts'))
from kit_piezas import extrae_piezas, PiezaInvalida
ruta=raiz/'malo.tar.gz'
with tarfile.open(ruta,'w:gz') as tf:
    for nombre in ('../escapado.txt','/absoluto.txt'):
        info=tarfile.TarInfo(nombre); info.size=3
        tf.addfile(info, io.BytesIO(b'abc'))
try:
    extrae_piezas(ruta, raiz/'destino')
except PiezaInvalida as exc:
    print('RECHAZADO: '+str(exc))
    raise SystemExit(0)
print('NO RECHAZADO')
raise SystemExit(1)
PYEOF
  [ "$status" -eq 0 ]
  [[ "$output" == *"RECHAZADO"* ]]
  [ ! -e "$TMP_REPO/escapado.txt" ]
}

@test "kit_piezas extrae solo las piezas pedidas y rechaza una pieza no declarada" {
  TMP_REPO="$(mktemp -d)"
  repo_temporal "$TMP_REPO" >/dev/null
  run python3 - "$TMP_REPO" <<'PYEOF'
import io,sys,tarfile
from pathlib import Path
raiz=Path(sys.argv[1])
sys.path.insert(0,str(raiz/'scripts'))
from kit_piezas import extrae_piezas, PiezaInvalida
ruta=raiz/'tres.tar.gz'
with tarfile.open(ruta,'w:gz') as tf:
    for nombre in ('public.dump','redis.tar.gz','storage.tar.gz'):
        info=tarfile.TarInfo(nombre); info.size=3
        tf.addfile(info, io.BytesIO(b'abc'))
destino=raiz/'destino'
extraidas=extrae_piezas(ruta, destino, ['public.dump'])
assert extraidas==['public.dump'], extraidas
assert (destino/'public.dump').is_file()
assert not (destino/'redis.tar.gz').exists()
ruta2=raiz/'cuatro.tar.gz'
with tarfile.open(ruta2,'w:gz') as tf:
    for nombre in ('public.dump','intruso.txt'):
        info=tarfile.TarInfo(nombre); info.size=3
        tf.addfile(info, io.BytesIO(b'abc'))
try:
    extrae_piezas(ruta2, raiz/'destino2')
except PiezaInvalida as exc:
    print('RECHAZADO: '+str(exc))
    raise SystemExit(0)
raise SystemExit('no se rechazo la pieza no declarada')
PYEOF
  [ "$status" -eq 0 ]
  [[ "$output" == *"RECHAZADO"* ]]
  [[ "$output" == *"intruso.txt"* ]]
}

@test "restore_db.py rechaza un respaldo con una pieza no declarada" {
  run bash -c "cd '$TMP_REPO' && python3 scripts/backup.py"
  [ "$status" -eq 0 ]
  dir="$(find "$TMP_REPO/backups" -mindepth 1 -maxdepth 1 -type d | sort -r | sed -n 1p)"
  python3 - "$dir" <<'PYEOF'
import hashlib,io,json,shutil,sys,tarfile
from pathlib import Path
d=Path(sys.argv[1])
orig=d/'data.tar.gz'; nuevo=d/'data.nuevo.tar.gz'
with tarfile.open(orig,'r:gz') as tf, tarfile.open(nuevo,'w:gz') as out:
    for m in tf.getmembers():
        out.addfile(m, tf.extractfile(m) if m.isfile() else None)
    info=tarfile.TarInfo('intruso.txt'); info.size=5
    out.addfile(info, io.BytesIO(b'xxxxx'))
shutil.move(str(nuevo), str(orig))
digest=hashlib.sha256(orig.read_bytes()).hexdigest()
m=json.loads((d/'manifest.json').read_text()); m['sha256']=digest
json.dump(m, open(d/'manifest.json','w'))
(d/'SHA256SUMS').write_text(digest+'  data.tar.gz\n')
PYEOF
  run python3 "$TMP_REPO/scripts/restore_db.py" "$dir" --dry-run
  [ "$status" -eq 2 ]
  [[ "$output" == *"intruso.txt"* ]]
}
```

**Verificación**
- Rojo: `bash $V integracion-atencion-chatwoot-7dic 3 --rojo 'bats tests/backup_restore.bats -f "kit_piezas"'` → falla (el módulo no existe), `verificar.sh` sale 0.
- Verde: `bash $V integracion-atencion-chatwoot-7dic 3 'bats tests/backup_restore.bats'` → `1..18`, **18/18 `ok`**, salida 0.
- Extra (no bloqueante, depende de la versión del intérprete): `python3 -W error::DeprecationWarning scripts/restore_db.py <respaldo> --dry-run` no debe lanzar `DeprecationWarning` en 3.12/3.13 (si el intérprete es ≤3.11.3 la aserción no aplica: el aviso no existe ahí).

**Criterios de aceptación**
- [ ] Un tar con `../x` o `/x` es rechazado por nombre y no escribe nada fuera del destino.
- [ ] `extrae_piezas(tar, dest, ['public.dump'])` sobre un tar con las 3 piezas extrae **una** y no falla.
- [ ] Un tar con una pieza no declarada es rechazado nombrándola, con código de salida 2.
- [ ] `restore_db.py` y `restore.py` no dejan `import tarfile` sin usar y no duplican imports.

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

## Tarea 4: `REDIS_URL` — REFUTADA por el ensayo real (esta tarea se cancela)

> **Cancelada el 8-dic tras verificarla en ejecucion.** El ensayo real (imagen `chatwoot/chatwoot:v4.18.0-ce` con Redis 7.4 real y `--requirepass`) mostro que `web` y `worker` arrancan y quedan **healthy** con `REDIS_URL: redis://redis:637` **sin** contrasena embebida, y el cache de Alfred escribio **79 claves** en el Redis autenticado. Motivo: `chatwoot/lib/redis/config.rb` lee la contrasena **por separado** (`password: ENV.fetch('REDIS_PASSWORD', nil).presence`), no desde la URL; igual hace `config/cable.yml`. El `REDIS_PASSWORD` ya esta en el entorno del compose (`compose.yaml:22`), asi que la URL no necesita llevarla. Cambiar `compose.yaml:21` seria tocar la zona sensible **sin defecto que corregir**: se descarta. La hipotesis del plan (borrador-1) queda registrada para que nadie la repita.

### Tarea 4 original (NO se ejecuta; se conserva como registro)

**Archivos**: `compose.yaml` (modificar), `tests/env_example.bats` (modificar).

**Qué cambiar**

1. `compose.yaml:21` — sustituir:
```yaml
  REDIS_URL: redis://redis:637
```
por:
```yaml
  REDIS_URL: redis://:${REDIS_PASSWORD}@redis:637
```
   Razón: `compose.yaml:52` arranca Redis con `redis-server --requirepass "$$REDIS_PASSWORD"`; una URL sin credenciales no puede autenticarse (NOAUTH). Es la forma documentada por Chatwoot para un Redis con contraseña. La variable `REDIS_PASSWORD` ya está en el entorno (línea 22); no se introduce ninguna variable nueva ni ningún valor en el repo.
2. `tests/env_example.bats` — añadir:
```bash
@test "la URL de Redis del compose lleva la contraseña que exige el servicio" {
  run grep -E '^[[:space:]]*REDIS_URL:.*REDIS_PASSWORD' "$RAIZ/compose.yaml"
  [ "$status" -eq 0 ]
  run grep -E 'requirepass' "$RAIZ/compose.yaml"
  [ "$status" -eq 0 ]
}
```

**Verificación**
- Rojo: `bash $V integracion-atencion-chatwoot-7dic 4 --rojo 'bats tests/env_example.bats -f "URL de Redis"'` → falla, `verificar.sh` sale 0.
- Verde: `bash $V integracion-atencion-chatwoot-7dic 4 'bats tests/env_example.bats'` → `1..10`, **10/10 `ok`**, salida 0.
- Render: `docker compose --env-file .env.example -f compose.yaml config -q` → salida 0 (la variable sigue interpolándose bien).

**Criterios de aceptación**
- [ ] `compose.yaml` declara `REDIS_URL` con `${REDIS_PASSWORD}`.
- [ ] Redis sigue arrancando con `--requirepass` (la prueba lo comprueba).
- [ ] `docker compose --env-file .env.example -f compose.yaml config -q` renderiza sin error.

## Tarea 5: ensayo real de punta a punta con las imágenes reales

**Archivo**: `tests/ensayo-e2e.sh` (crear, ejecutable). **Requiere Docker** (ver «## Docker permitido»).

**Invariantes del ensayo (obligatorios)**
- Todo efímero, en un directorio de trabajo **fuera del repo** (`mktemp -d`), que **solo** se borra si lo creó el script.
- Dos proyectos compose con `COMPOSE_PROJECT_NAME` propio: `hefesto-ensayo-origen-$$` y `hefesto-ensayo-destino-$$`. Nunca se tocan volúmenes ajenos (en particular `atencion-ensayo_*` del ensayo del 6-dic).
- **El override del ensayo debe llamarse `compose.override.yaml`** y vivir en el directorio del proyecto: `scripts/backup.py:34`, `scripts/restore.py:17` y `scripts/restore_db.py:33` llaman `docker compose` **sin `-f`** (confían en el cwd), y Compose solo carga el override automáticamente con ese nombre.
- Secretos aleatorios generados en el momento, escritos con `umask 077` + `chmod 600`, **nunca impresos** ni metidos en el repo.
- El script debe pasar `shellcheck -S style -x` (la CI lo corre sobre `tests/*.sh`, `.github/workflows/ci.yml:18-20`).
- Al terminar: `docker compose down -v --remove-orphans` **solo** en los dos directorios del ensayo.

**Contenido de `tests/ensayo-e2e.sh`** (exacto):
```bash
#!/usr/bin/env bash
# Ensayo real de punta a punta del kit hefesto-atencion.
#
# Que prueba, con las imagenes reales (Chatwoot CE, PostgreSQL 17 con pgvector
# y Redis 7.4):
#   - respaldo (scripts/backup.py) con los servicios de verdad;
#   - verificacion del respaldo (scripts/check_backup.py);
#   - restauracion (scripts/restore.py --confirmar) sobre una base y volumenes
#     NUEVOS y VACIOS;
#   - el web del destino queda healthy y el worker se autentica en Redis.
#
# Reglas (las respeta quien lo ejecute):
#   - todo es efimero y vive en un directorio de trabajo FUERA del repo;
#   - cada proyecto compose tiene su COMPOSE_PROJECT_NAME propio: nunca se
#     tocan volumenes ajenos;
#   - los secretos son aleatorios, se escriben con 0600 y no se imprimen;
#   - al terminar se baja el ensayo con 'down -v' (solo sus dos proyectos).
#
# Uso: bash tests/ensayo-e2e.sh
# Variables: HEFESTO_ENSAYO_DIR (directorio de trabajo; si se pasa, NO se borra)
#            HEFESTO_ENSAYO_CONSERVAR=1 (no borra el directorio al terminar)
set -euo pipefail

RAIZ="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
PROPIO=1
if [ -n "${HEFESTO_ENSAYO_DIR:-}" ]; then
  WORK="$HEFESTO_ENSAYO_DIR"
  PROPIO=0
else
  WORK="$(mktemp -d "${TMPDIR:-/tmp}/hefesto-ensayo-XXXXXX")"
fi
ORIGEN="$WORK/origen"
DESTINO="$WORK/destino"
SUPER="$(python3 -c 'import secrets;print(secrets.token_hex(24))')"
APP="$(python3 -c 'import secrets;print(secrets.token_hex(24))')"
REDIS="$(python3 -c 'import secrets;print(secrets.token_hex(24))')"

log() { printf '[%s] %s\n' "$(date -Iseconds)" "$*"; }
fallo() { log "FALLO: $*"; exit 1; }

limpiar() {
  set +e
  for d in "$ORIGEN" "$DESTINO"; do
    [ -d "$d" ] || continue
    ( cd "$d" && docker compose down -v --remove-orphans >/dev/null 2>&1 )
  done
  if [ "$PROPIO" = "1" ] && [ "${HEFESTO_ENSAYO_CONSERVAR:-0}" != "1" ]; then
    rm -rf "$WORK"
  else
    log "ensayo conservado en $WORK"
  fi
}
trap limpiar EXIT

dco() { local dir="$1"; shift; ( cd "$dir" && docker compose "$@" ); }

requiere() {
  command -v docker >/dev/null 2>&1 || fallo "docker no esta instalado"
  docker compose version >/dev/null 2>&1 || fallo "docker compose v2 no esta disponible"
  docker info >/dev/null 2>&1 || fallo "el daemon de docker no responde"
}

espera_sano() {
  local dir="$1" limite="$2" i=0 id="" estado=""
  while [ "$i" -lt "$limite" ]; do
    id="$(dco "$dir" ps -q web 2>/dev/null || true)"
    if [ -n "$id" ]; then
      estado="$(docker inspect --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' "$id" 2>/dev/null || true)"
    fi
    if [ "$estado" = "healthy" ]; then
      return 0
    fi
    sleep 5
    i=$((i + 5))
  done
  return 1
}

preparar_proyecto() {
  local dir="$1" proyecto="$2" base="$3"
  mkdir -p "$dir"
  cp -R "$RAIZ/scripts" "$RAIZ/ops" "$RAIZ/certs" "$dir/"
  cp "$RAIZ/compose.yaml" "$RAIZ/compose.bootstrap.yaml" "$dir/"
  umask 077
  cat > "$dir/.env" <<EOF
COMPOSE_PROJECT_NAME=$proyecto
CHAT_HOST=ensayo.example.invalid
SECRET_KEY_BASE=$APP
REDIS_PASSWORD=$REDIS
POSTGRES_HOST=db
POSTGRES_USERNAME=chatwoot_app
POSTGRES_PASSWORD=$APP
DB_NAME=$base
DB_SSLMODE=disable
SUPABASE_DEDICATED_CONFIRMED=true
SUPABASE_DATA_API_DISABLED=true
MAILER_SENDER_EMAIL=soporte@example.invalid
SMTP_ADDRESS=127.0.0.1
SMTP_PORT=2525
SMTP_DOMAIN=example.invalid
SMTP_USERNAME=
SMTP_PASSWORD=
SMTP_AUTHENTICATION=plain
PG_SUPER_PASSWORD=$SUPER
COMPOSE_PROFILES=tools,setup
EOF
  chmod 600 "$dir/.env"
  cat > "$dir/compose.override.yaml" <<'EOF'
services:
  db:
    image: pgvector/pgvector:pg17
    command: ["postgres", "-c", "shared_preload_libraries=pg_stat_statements"]
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: ${PG_SUPER_PASSWORD}
      POSTGRES_DB: postgres
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d postgres"]
      interval: 5s
      timeout: 5s
      retries: 60
    networks: [default]
  web:
    depends_on:
      db: {condition: service_healthy}
  worker:
    depends_on:
      db: {condition: service_healthy}
  prepare:
    depends_on:
      db: {condition: service_healthy}
EOF
}

preparar_origen() {
  local dir="$1"
  dco "$dir" up -d db
  dco "$dir" exec -T db psql -U postgres -d postgres -v ON_ERROR_STOP=1 -q \
    -c "CREATE ROLE anon NOLOGIN" -c "CREATE ROLE authenticated NOLOGIN"
  dco "$dir" exec -T db psql -U postgres -d postgres -v ON_ERROR_STOP=1 -q -f - < "$RAIZ/sql/01-supabase.sql"
  dco "$dir" exec -T db psql -U postgres -d postgres -v ON_ERROR_STOP=1 -q \
    -c "ALTER ROLE chatwoot_app PASSWORD '$APP'"
}

preparar_destino() {
  local dir="$1"
  dco "$dir" up -d db
  dco "$dir" exec -T db psql -U postgres -d postgres -v ON_ERROR_STOP=1 -q \
    -c "CREATE ROLE anon NOLOGIN" -c "CREATE ROLE authenticated NOLOGIN" \
    -c "CREATE ROLE chatwoot_app LOGIN PASSWORD '$APP'" \
    -c "CREATE DATABASE chatwoot_restaurado OWNER chatwoot_app"
  dco "$dir" exec -T db psql -U postgres -d chatwoot_restaurado -v ON_ERROR_STOP=1 -q \
    -c "CREATE SCHEMA IF NOT EXISTS extensions" \
    -c "CREATE EXTENSION IF NOT EXISTS pg_stat_statements WITH SCHEMA extensions" \
    -c "CREATE EXTENSION IF NOT EXISTS pg_trgm WITH SCHEMA extensions" \
    -c "CREATE EXTENSION IF NOT EXISTS pgcrypto WITH SCHEMA extensions" \
    -c "CREATE EXTENSION IF NOT EXISTS vector WITH SCHEMA extensions" \
    -c "REVOKE CREATE ON SCHEMA public FROM PUBLIC" \
    -c "REVOKE ALL ON SCHEMA public FROM anon, authenticated"
}

requiere
log "directorio de trabajo: $WORK"
preparar_proyecto "$ORIGEN" "hefesto-ensayo-origen-$$" postgres
preparar_proyecto "$DESTINO" "hefesto-ensayo-destino-$$" chatwoot_restaurado

log "preparando la base de origen (rol, extensiones y CA)"
preparar_origen "$ORIGEN"

log "ejecutando prepare (db:chatwoot_prepare)"
if ! dco "$ORIGEN" --profile setup run --rm prepare > "$WORK/prepare.log" 2>&1; then
  log "----- prepare.log (ultimas 40 lineas) -----"
  tail -40 "$WORK/prepare.log"
  log "----- tareas rake disponibles -----"
  dco "$ORIGEN" --profile setup run --rm --entrypoint sh prepare -c 'bundle exec rails -T 2>&1 | grep -i chatwoot' || true
  log "reintento con db:migrate (solo para el ensayo)"
  dco "$ORIGEN" --profile setup run --rm --entrypoint sh prepare -c 'bundle exec rails db:migrate' > "$WORK/prepare2.log" 2>&1 || {
    tail -40 "$WORK/prepare2.log"
    fallo "prepare fallo: la imagen no trae la tarea de preparacion de Chatwoot"
  }
  log "AVISO: db:chatwoot_prepare no existe en la imagen; el ensayo uso db:migrate"
fi

log "levantando redis, web y worker del origen"
dco "$ORIGEN" up -d redis web worker
if ! espera_sano "$ORIGEN" 900; then
  dco "$ORIGEN" logs --tail 80 web || true
  fallo "el web del origen no quedo healthy"
fi

log "sembrando fila, adjunto y clave de Redis"
dco "$ORIGEN" exec -T -e "PGPASSWORD=$APP" db psql -U chatwoot_app -d postgres -v ON_ERROR_STOP=1 -q \
  -c "CREATE TABLE public.ensayo_atencion (id serial primary key, contenido text not null)" \
  -c "INSERT INTO public.ensayo_atencion (contenido) VALUES ('fila-sintetica-ensayo')"
dco "$ORIGEN" run --rm --no-deps -T --entrypoint sh web -c 'mkdir -p /app/storage/ensayo && printf "adjunto-sintetico-ensayo\n" > /app/storage/ensayo/adjunto.txt'
dco "$ORIGEN" exec -T redis sh -c 'REDISCLI_AUTH="$REDIS_PASSWORD" redis-cli SET ensayo/clave valor-sintetico-ensayo'

log "respaldando"
( cd "$ORIGEN" && python3 scripts/backup.py ) > "$WORK/backup.log" 2>&1 || {
  tail -40 "$WORK/backup.log"
  fallo "backup.py fallo"
}
RESPALDO="$(find "$ORIGEN/backups" -mindepth 1 -maxdepth 1 -type d | sort -r | head -1)"
[ -n "$RESPALDO" ] || fallo "no se genero el respaldo"
log "respaldo: $RESPALDO"
( cd "$ORIGEN" && python3 scripts/check_backup.py "$RESPALDO" --software hefesto-atencion ) || fallo "check_backup.py rechazo el respaldo"

log "simulando la perdida: se borra el esquema, el storage y la clave de Redis del origen"
dco "$ORIGEN" exec -T db psql -U postgres -d postgres -v ON_ERROR_STOP=1 -q \
  -c "DROP SCHEMA public CASCADE" -c "CREATE SCHEMA public" \
  -c "GRANT USAGE, CREATE ON SCHEMA public TO chatwoot_app"
dco "$ORIGEN" run --rm --no-deps -T --entrypoint sh web -c 'find /app/storage -mindepth 1 -delete'
dco "$ORIGEN" exec -T redis sh -c 'REDISCLI_AUTH="$REDIS_PASSWORD" redis-cli FLUSHALL'

log "preparando la base NUEVA y vacia del destino"
preparar_destino "$DESTINO"

log "restaurando sobre base y volumenes nuevos y vacios"
if ! ( cd "$DESTINO" && python3 scripts/restore.py "$RESPALDO" --confirmar CONFIRMAR_RESTAURACION ) > "$WORK/restore.log" 2>&1; then
  tail -40 "$WORK/restore.log"
  fallo "restore.py fallo"
fi

log "comprobando la restauracion"
FILAS="$(dco "$DESTINO" exec -T -e "PGPASSWORD=$APP" db psql -U chatwoot_app -d chatwoot_restaurado -Atc "SELECT count(*) FROM public.ensayo_atencion" | tr -d '[:space:]')"
[ "$FILAS" = "1" ] || fallo "la fila sintetica no se restauro (filas=$FILAS)"
TABLAS="$(dco "$DESTINO" exec -T -e "PGPASSWORD=$APP" db psql -U chatwoot_app -d chatwoot_restaurado -Atc "SELECT count(*) FROM pg_tables WHERE schemaname='public' AND tablename IN ('accounts','users','conversations','ar_internal_metadata')" | tr -d '[:space:]')"
[ "$TABLAS" = "4" ] || fallo "no se restauro el esquema de Chatwoot (tablas=$TABLAS)"
ORIGEN_TABLAS="$(dco "$ORIGEN" exec -T -e "PGPASSWORD=$APP" db psql -U chatwoot_app -d postgres -Atc "SELECT count(*) FROM pg_tables WHERE schemaname='public' AND tablename='ensayo_atencion'" | tr -d '[:space:]')"
[ "$ORIGEN_TABLAS" = "0" ] || fallo "la restauracion toco el origen (tablas=$ORIGEN_TABLAS)"
ADJUNTO="$(dco "$DESTINO" run --rm --no-deps -T --entrypoint cat web /app/storage/ensayo/adjunto.txt | tr -d '\r\n')"
[ "$ADJUNTO" = "adjunto-sintetico-ensayo" ] || fallo "el adjunto no se restauro (valor=$ADJUNTO)"
dco "$DESTINO" up -d redis
sleep 5
VALOR="$(dco "$DESTINO" exec -T redis sh -c 'REDISCLI_AUTH="$REDIS_PASSWORD" redis-cli GET ensayo/clave' | tr -d '\r\n')"
[ "$VALOR" = "valor-sintetico-ensayo" ] || fallo "la clave de Redis no se restauro (valor=$VALOR)"

log "un segundo restore sobre el destino poblado debe negarse"
set +e
( cd "$DESTINO" && python3 scripts/restore.py "$RESPALDO" --confirmar CONFIRMAR_RESTAURACION ) > "$WORK/restore2.log" 2>&1
RC2=$?
set -e
[ "$RC2" -eq 5 ] || { tail -20 "$WORK/restore2.log"; fallo "el segundo restore deberia negarse con 5 (rc=$RC2)"; }

log "levantando web y worker del destino"
dco "$DESTINO" up -d redis web worker
NOMBRE="$(docker inspect --format '{{.Name}}' "$(dco "$DESTINO" ps -q web)" 2>/dev/null | head -1)"
case "$NOMBRE" in
  /hefesto-ensayo-destino-*) : ;;
  *) fallo "el web no pertenece al proyecto del destino ($NOMBRE)" ;;
esac
if ! espera_sano "$DESTINO" 900; then
  dco "$DESTINO" logs --tail 80 web || true
  fallo "el web del destino no quedo healthy"
fi
if dco "$DESTINO" logs worker 2>&1 | grep -Eqi 'NOAUTH|WRONGPASS|invalid password'; then
  dco "$DESTINO" logs --tail 40 worker || true
  fallo "el worker no pudo autenticarse en Redis: revisar REDIS_URL en compose.yaml"
fi

log "ENSAYO OK: fila=1 adjunto=1 redis=1 esquema_chatwoot=4 origen_intacto=1 web=healthy"
```

**Notas de implementación (obligatorias)**
- El `db` del ensayo es `pgvector/pgvector:pg17` (el `compose.yaml` del kit no tiene servicio `db`: en producción la base es Supabase). El servicio `dbtools` del kit (`postgres:17-alpine`, `compose.yaml:90`) se usa para `pg_dump`/`pg_restore` contra ese `db`: por eso el `.env` del ensayo fija `COMPOSE_PROFILES=tools,setup` (el `dbtools` tiene `profiles: [tools]` en `compose.yaml:91` y `prepare` tiene `profiles: [setup]` en `compose.yaml:84`).
- `DB_SSLMODE=disable` es lo que permite la trial con PostgreSQL propio; `ops/preflight.rb:6-8` solo exige `certs/ca.crt` cuando el modo es `verify-full`.
- `prepare` debe correr **antes** de `web`/`worker`: `ops/start.sh:3` llama a `preflight.rb --ready`, que aborta sin las tablas de Chatwoot (`ops/preflight.rb:30-31`).
- Si `db:chatwoot_prepare` no existe en `chatwoot/chatwoot:v4.18.0-ce`, el guion usa `db:migrate` **solo para el ensayo**, lo registra con un `AVISO` y el informe (Tarea 6) lo deja como pendiente para `ops/prepare.sh`.
- Si el ensayo destapa un defecto en `ops/prepare.sh` (tarea de rails equivocada), **única** corrección permitida en este plan: una línea en `ops/prepare.sh`, con el ensayo como prueba, y anotada en el informe.

**Verificación** (no hay test rojo: es un ensayo de integración; su señal es el código de salida y la última línea)
- `bash $V integracion-atencion-chatwoot-7dic 5 'bash tests/ensayo-e2e.sh'` → salida **0** y última línea `ENSAYO OK: fila=1 adjunto=1 adjunto=1 redis=1 esquema_chatwoot=4 origen_intacto=1 web=healthy` (exactamente: `ENSAYO OK: fila=1 adjunto=1 redis=1 esquema_chatwoot=4 origen_intacto=1 web=healthy`).
- `bash $V integracion-atencion-chatwoot-7dic 5 'shellcheck -S style -x tests/ensayo-e2e.sh'` → salida 0.
- Si el ensayo falla: el log queda en `verificacion.txt`; se corrige la **causa** y se repite. No se maquilla el resultado ni se sustituye el ensayo por un stub.

**Criterios de aceptación**
- [ ] El ensayo corre con `chatwoot/chatwoot:v4.18.0-ce`, `pgvector/pgvector:pg17` y `redis:7.4-alpine` reales.
- [ ] La restauración ocurre sobre una base y volúmenes **nuevos y vacíos** (proyecto compose distinto, base `chatwoot_restaurado` recién creada).
- [ ] Se comprueban la fila, el adjunto, la clave de Redis, las 4 tablas de Chatwoot y que el **origen quedó intacto** (no se restauró dos veces).
- [ ] El segundo `restore.py --confirmar` sobre el destino poblado sale con código **5**.
- [ ] El `web` del destino queda `healthy` y el worker no muestra `NOAUTH`/`WRONGPASS`.
- [ ] El script no deja volúmenes ni directorios: al terminar solo se borran sus dos proyectos (`down -v`) y el directorio que creó.
- [ ] Ningún secreto del ensayo aparece en el repo ni en la salida.

## Tarea 6: catálogo, estado de despliegue, informe de cierre

**Archivos**: `catalogo.yaml` (modificar), `deploy/README.md` (modificar), `tests/catalogo.bats` (crear), informe `~/Dev/reports/personal/hefesto-atencion-chatwoot-supabase-cierre-7dic.md` (crear, fuera del repo).

**Qué cambiar**

1. `catalogo.yaml` — sustituir el bloque `despliegue` (líneas 28-36) por:
```yaml
despliegue:
  estado: no-desplegado
  url: null
  coolify:
    verificado: false
    fecha: 2026-12-08
    ultima_consulta_valida:
      fecha: 2026-12-06
      resultado: "la API de Coolify no mostraba ningun recurso de Chatwoot"
    motivo:
      - "La API de Coolify respondio 401: sin token la consulta no verifica nada."
      - "En la maquina de trabajo no hay token de Coolify configurado."
    detalle: >-
      El estado no-desplegado se sostiene en la ultima consulta valida (2026-12-06), no en una
      verificacion de hoy: hoy la API responde 401 y no hay token con que repetirla. No se afirma
      ningun servicio sin observarlo. Desplegar en Coolify y crear el proyecto Supabase quedan
      pendientes de autorizacion.
```
   y actualizar `respaldo.ultimo_ensayo` (líneas 49-51) con el resultado **real** del ensayo de la Tarea 5:
```yaml
  ultimo_ensayo:
    fecha: 2026-12-08
    resultado: "ensayo real con chatwoot/chatwoot:v4.18.0-ce, PostgreSQL 17 con pgvector y Redis 7.4: respaldo verificado y restauracion sobre base y volumenes nuevos y vacios, con el web del destino sano."
    comando: "bash tests/ensayo-e2e.sh"
```
   Si la Tarea 5 **no** pudo ejecutarse, `resultado` dice exactamente por qué y `fecha` es la de la comprobación; nunca se escribe un resultado que no se observó.
2. `deploy/README.md` — (a) sustituir la sección «Estado de Coolify» (líneas 53-57) por el estado del 8-dic-2026: la API responde 401, no hay token en la máquina, el estado `no-desplegado` se sostiene en la última consulta válida (6-dic-2026) y quedan pendientes crear el recurso Compose, el proyecto Supabase y el dominio. (b) Añadir una línea al final de la sección «Respaldo»: `bash tests/ensayo-e2e.sh` reproduce el ciclo completo con las imágenes reales, en un directorio de trabajo aparte y sin tocar volúmenes ajenos.
3. `tests/catalogo.bats` (crear):
```bash
#!/usr/bin/env bats
# El catalogo es el estado auditable del kit: no puede afirmar lo que no se observo.

load ayudante

@test "el catalogo declara el estado de despliegue sin afirmar una verificacion pendiente" {
  run grep -q '^  estado: no-desplegado$' "$RAIZ/catalogo.yaml"
  [ "$status" -eq 0 ]
  run grep -q '^  url: null$' "$RAIZ/catalogo.yaml"
  [ "$status" -eq 0 ]
  run grep -q '^    verificado: false$' "$RAIZ/catalogo.yaml"
  [ "$status" -eq 0 ]
  run grep -q '401' "$RAIZ/catalogo.yaml"
  [ "$status" -eq 0 ]
}

@test "el catalogo declara exactamente las mismas piezas que el kit" {
  kit_piezas="$(python3 -c "import json;print(' '.join(json.load(open('$RAIZ/scripts/kit.json'))['piezas']))")"
  for p in $kit_piezas; do
    run grep -q -- "- $p" "$RAIZ/catalogo.yaml"
    [ "$status" -eq 0 ] || { echo "el catalogo no declara la pieza $p"; return 1; }
  done
  declaradas="$(grep -cE '^    - .+\.(dump|tar\.gz)' "$RAIZ/catalogo.yaml")"
  [ "$declaradas" -eq "$(echo "$kit_piezas" | wc -w)" ]
}

@test "el catalogo declara el ultimo ensayo con fecha y resultado" {
  run grep -q '^  ultimo_ensayo:' "$RAIZ/catalogo.yaml"
  [ "$status" -eq 0 ]
  run grep -q '^    fecha: ' "$RAIZ/catalogo.yaml"
  [ "$status" -eq 0 ]
  run grep -q '^    resultado: ".+"' "$RAIZ/catalogo.yaml"
  [ "$status" -eq 0 ]
}
```
4. Informe `~/Dev/reports/personal/hefesto-atencion-chatwoot-supabase-cierre-7dic.md` con estas secciones: **Qué se corrigió** (digest por pieza en el manifiesto y su validación; alias `DB_HOST`/`DB_PASSWORD` eliminados y regla de drift entre kit, receta y compose; extracción acotada a las piezas con filtro propio; `REDIS_URL` con la contraseña) · **Qué se probó** (la salida real del ensayo de la Tarea 5, con su comando) · **Qué no se pudo verificar** (despliegue: API 401 sin token) · **Qué queda pendiente** (desplegar en Coolify, crear el proyecto Supabase, propagar la regla “el manifiesto declara el sha256 de cada pieza” a `docs/CONTRATO-RESPALDO.md` y a los kits hermanos `hefesto-monitor-uptime-kuma` y `hefesto-respaldo-copia`, y el aviso de que los respaldos anteriores al 8-dic-2026 no verifican con este kit).

**Verificación**
- Rojo: `bash $V integracion-atencion-chatwoot-7dic 6 --rojo 'bats tests/catalogo.bats'` → falla (el catálogo dice `verificado: true` y no tiene `ultimo_ensayo` con fecha nueva), `verificar.sh` sale 0.
- Verde: `bash $V integracion-atencion-chatwoot-7dic 6 'bats tests/'` → `1..10`, `1..18`, `1..3`, todo `ok`, salida 0.
- Evidencia del estado de despliegue (solo lectura, sin credenciales): `code=$(curl -s -o /dev/null -w '%{http_code}' --max-time 8 http://10.77.0.1:8000/api/v1/applications || true); echo "coolify_http=$code"; test ! -e "$HOME/.config/hefesto/coolify-token" && echo "sin token local"` → `coolify_http=401` y `sin token local`.

**Criterios de aceptación**
- [ ] `catalogo.yaml` dice `verificado: false` con fecha 8-dic-2026 y el motivo (401 + token ausente).
- [ ] `catalogo.yaml` no afirma ninguna URL ni servicio desplegado.
- [ ] Las piezas del catálogo coinciden **exactamente** con `scripts/kit.json`.
- [ ] `catalogo.yaml` no afirma ningún ensayo que no se haya ejecutado.
- [ ] `bats tests/` completo en verde.

## Verificación final (tras la Tarea 6)

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh integracion-atencion-chatwoot-7dic final 'bats tests/ && shellcheck -S style -x $(find scripts ops tests -type f \( -name "*.sh" -o -name "*.bash" \)) && python3 -m py_compile scripts/*.py && (command -v ruff >/dev/null && ruff check scripts/ || echo "ruff no instalado: lint omitido") && docker compose --env-file .env.example -f compose.yaml config -q && docker compose --env-file .env.example -f compose.yaml -f compose.bootstrap.yaml config -q && TMP_ENV="$(mktemp)" && sed -E "s/^([[:space:]]*[A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*$/\1__PLACEHOLDER__/" deploy/.env.example > "$TMP_ENV" && docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q; rm -f "$TMP_ENV"'
```
Y, en verificaciones separadas (salida 1 = hallazgo alto: se corrige antes de revisar):
```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh integracion-atencion-chatwoot-7dic final 'red-team-fuzzer .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh integracion-atencion-chatwoot-7dic final 'universal-pattern-detector --with-semgrep .'
```
(El flag `--with-sempeg` del borrador anterior no existe: es un typo. Un solo escáner, no dos.)

**Tamaño del diff estimado**: ~19 KB (T1 ~2,5 KB · T2 ~4 KB · T3 ~4,5 KB · T4 ~0,5 KB · T5 ~7 KB · T6 ~2,5 KB, el informe va fuera del repo). Si se pasa, el orden de entrega es 1 → 2 → 3 → 4 → 5 → 6 y la Tarea 5 va antes que la 6 porque el catálogo no puede afirmar un ensayo que no ocurrió.

## Fuera de alcance

- **Push, PR, merge y publicación**: no se hace ninguno en este plan. La zona sensible (`.env.example`, `compose.yaml`, `deploy/`) deja la aprobación provisional: hace falta `confirmar` antes de publicar.
- **Desplegar en Coolify** y **crear el proyecto Supabase**: pendientes de autorización. No se toca `hefesto-mvps-coolify` ni ningún otro repo, ni la API de Coolify, ni Supabase.
- **`docs/CONTRATO-RESPALDO.md`**: es normativo y compartido con `hefesto-monitor-uptime-kuma` y `hefesto-respaldo-copia`; no se edita (cambiarlo en un solo repo desincroniza las tres copias). La extensión (`piezas` con el sha256 de cada pieza) se documenta en `deploy/README.md` y en el docstring de `scripts/backup.py`; la **propagación** se registra como pendiente en el informe.
- **`ops/preflight.rb`, `ops/health.rb`, `ops/health.rb`, `ops/prepare.sh` y `sql/01-supabase.sql`**: son el contrato de producción; el ensayo los usa tal cual. Única excepción: si el ensayo prueba que `ops/prepare.sh` usa una tarea de rails que la imagen no trae, se permite corregir esa **una línea**, con el ensayo como prueba y anotada en el informe.
- **`docs/RESPALDOS-TRASPASO.md`, `docs/SUPABASE.md`, `docs/ACEPTACION.md`, `docs/COOLIFY.md`, `README.md`**: no se tocan.
- **Los volúmenes y el directorio del ensayo del 6-dic** (`atencion-ensayo_*`, `~/Dev/ai-worktrees/atencion-ensayo`): no se tocan ni se borran.
- **El `.env` real y cualquier secreto**: no se versionan, no se imprimen, no se leen. El `.env` del ensayo es sintético, aleatorio y efímero.
- **`scripts/configure.py`**: genera un `.env` sin `DB_HOST`/`DB_PASSWORD` desde el principio; no requiere cambio.
- **CI**: no se cablea el ensayo e2e a `.github/workflows/ci.yml` (imágenes y minutos no caben en un pull request); queda como script manual documentado.
- **Los kits hermanos** (`hefesto-monitor-uptime-kuma`, `hefesto-respaldo-copia`): no se tocan; su validación de manifiestos queda pendiente de la propagación.

## Docker permitido

**Sí**, solo para la Tarea 5. Alcance exacto: contenedores efímeros con `pgvector/pgvector:pg17`, `redis:7.4-alpine`, `chatwoot/chatwoot:v4.18.0-ce@sha256:faaa58a911cda8f2ab9d717ddf8ca4332163b07da4c5da10711d896e5d667442` y `postgres:17-alpine@sha256:b0f9560a2de083e2cc7382e75f808c7381a32852a7ec49117deedb300e552b24`, en un directorio de trabajo **fuera del repo** (`mktemp -d`), con `COMPOSE_PROJECT_NAME` propio (`hefesto-ensayo-origen-*`, `hefesto-ensayo-destino-*`). Permitido: `docker compose up/down/run/exec/logs/ps/inspect` **solo** dentro de los dos directorios del ensayo y `docker pull` de esas imágenes. Prohibido: tocar volúmenes ajenos (en particular `atencion-ensayo_*`), `docker system prune`, `docker volume rm` sobre volúmenes que no sean de los dos proyectos del ensayo, `docker compose down -v` fuera de esos dos directorios, y cualquier `docker compose` ejecutado en la raíz del repo.

PLAN_LISTO
