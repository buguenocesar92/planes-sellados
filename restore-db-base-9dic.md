# restore_db.py: la base de destino se valida y se contrasta con la de la app

- **Repo:** `/home/cesar/Dev/personal/mvp/hefesto-archivo-paperless-supabase`
- **Rama:** `plan/w3-archivo-paperless-supabase-2026-10-20`
- **HEAD tras el cambio:** `28c32fbe16aefea4d6e1e1d73533685f29906e26`
- **Commit:** `28c32fb fix(respaldo): la base de destino se validaba como nombre y se contrasta con la de la app`
- **Fecha:** 2026-12-09
- **Publicación:** ninguna (commit local; sin push, sin PR, sin merge)

## Qué se corrigió

`scripts/restore_db.py` usaba el nombre de la base de destino **sin validar** como
argumento de conexión (`--dbname=`), y ese valor venía del `PGDATABASE` del servicio
`dbtools` con un `.strip()`. Tres problemas:

1. **libpq interpreta el valor.** Una cadena con comillas, espacios, `=` o forma de
   URI/conninfo no es un nombre de base: es otra conexión. La puerta podía mirar
   una base y el `pg_restore` escribir en otra.
2. **`strip()` normalizaba un valor que libpq consume en crudo.** La forma *stripped*
   y la *raw* pueden interpretarse distinto (`archivo ` ≠ `archivo`).
3. **Nadie comprobaba que esa base fuera la de la aplicación.** Un fichero de
   override podía separar la puerta y la app.

Además, en el **árbol base** (`df52366`, sin los cambios del guard `460bc07`) la
puerta miraba la base por defecto del contenedor y el `pg_restore` escribía en
`postgres` fijo: se restauraba en otra base, la base del kit quedaba vacía **y el
script informaba éxito (código 0)**.

## Los cinco casos (verificados en `tests/base_destino.bats`)

| # | Caso | Resultado |
|---|------|-----------|
| a | Base válida (`archivo`) | **Verde**: exit 0; la puerta y el restore usan `archivo` |
| b | Base con comillas/espacios/`=` (`archivo " OR "1"="1`, `archivo del kit`) | **Rechazada**: exit 5, mensaje `Base de destino no válida: …`; la puerta no corre y el restore no arranca |
| c | Base en forma URI/conninfo (`postgresql://usuario:clave@otrohost:5432/otra`) | **Rechazada**: exit 5; el mensaje **no** imprime la clave de la URI |
| d | `PGDATABASE` de `dbtools` distinta de la de `app` | **Rechazada**: exit 5, `La base de destino (…) y la de la aplicacion (…) no son la misma`; ni la puerta ni el restore corren |
| e | La puerta y el restore usan la misma base | **Verde**: el test compara los dos archivos anotados por el stub y ambos valen `archivo` |

Casos extra (fail-closed): valor con espacio final y valor con salto de línea
embebido → exit 5 (no se normaliza el valor); `app` sin `PAPERLESS_DBNAME` → exit 5.

## Ficheros tocados

| Fichero | Cambio |
|---------|--------|
| `scripts/restore_db.py` | `sin_salto_final()` (quita **solo** el salto de línea de `printenv`), `valor_mostrable()` (una línea, sin credenciales, acotado), `base_destino()` valida el identificador, nueva `base_aplicacion()` (lee `PAPERLESS_DBNAME` del servicio `app`), comparación de ambas bases en `main()` |
| `tests/base_destino.bats` | Nuevo: los cinco casos + los extra |
| `tests/stubs/docker` | `printenv` service-aware (`dbtools:PGDATABASE`, `app:PAPERLESS_DBNAME`); `-v/--volume` y demás con valor se saltan con su argumento para poder leer el nombre del servicio |

No se tocaron `tls_destino.sh`, `estado-coolify.sh`, `coolify-check.sh` ni
`respaldo_contrato.py` (los editan otros carriles).

## Verificación

- `bats tests/` → **28/28 verde** (11 previos + 17 nuevos).
- `python3 -m py_compile scripts/*.py` → OK. `shellcheck -S warning -x` sobre
  `scripts/coolify-check.sh` y `tests/stubs/docker` → OK.
- `red-team-fuzzer .` → **0 ALTO, 0 MEDIO** (rc 0).
- `universal-pattern-detector --with-semgrep .` → **0 hallazgos** (rc 0).
- `gitleaks detect --source . --no-banner --redact` → **no leaks** (rc 0).

Reproducción del fallo preexistente (stub de docker, sin Docker real):

```
ARBOL BASE (df52366):  puerta=[]  restore=postgres  exit 0  "Esquema restaurado"
                       (la base del kit, kit_base, quedó vacía y se informó éxito)
HEAD + guard:          puerta=kit_base  restore=kit_base  exit 0
HEAD + este arreglo:   puerta=kit_base  restore=kit_base  exit 0
   base en forma URI:  exit 5, puerta=[]  restore=[]
   app con otra base:  exit 5, puerta=[]  restore=[]
```

## ¿Queda cerrado el fallo preexistente?

**Sí, el de "restaura en otra base e informa éxito".** El guard `460bc07` ya ató
puerta y `pg_restore` al mismo `PGDATABASE`; este cambio cierra el resto del
diferencial: el nombre se valida como identificador plano (una URI ya no puede
redirigir la conexión a otro servidor) y se exige que sea la base de la app, de
modo que un override que separe la puerta y la app aborta con código 5 en vez de
separarlas.

## Pendiente

1. **Sin Docker en este carril** (no hay `## Docker permitido`): no se pudo correr
   `docker compose --env-file .env.example -f compose.yaml config --quiet` (el paso
   de CI) ni un ensayo contra un PostgreSQL real. `compose.yaml` no se tocó.
2. **`docker compose run app` exige el `.env` completo.** El servicio `app` declara
   `ARCHIVE_HOST`, `ADMIN_PASSWORD`, `ADMIN_EMAIL`, `PAPERLESS_SECRET_KEY` y
   `BROKER_PASSWORD` como obligatorias; si faltan, la resolución de la base de la app
   falla y la restauración **aborta con 5** (fail-closed, no degrada). Conviene
   confirmarlo en el ensayo real.
3. **Perfil `tools`:** `dbtools` está en `profiles: [tools]`; se asume que
   `docker compose run <servicio>` habilita el perfil del servicio (comportamiento de
   Compose v2). Verificar en el host real.
4. **CI en GitHub:** solo se corrió la suite local; la CI (compose + py_compile +
   shellcheck + bats + gitleaks + trivy) queda para el push que otra carril decida.
5. **Revisión de código** pendiente del revisor (Copilot) — este carril no la lanza.
