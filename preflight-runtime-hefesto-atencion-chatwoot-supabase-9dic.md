# Preflight runtime: politica de destino TLS — hefesto-atencion-chatwoot-supabase

- **Repo**: `~/Dev/personal/mvp/hefesto-atencion-chatwoot-supabase`
- **Rama**: `feature/minimax-tls-destino-8dic` · **HEAD**: `6765bdb` (commit local, sin push/PR/merge)
- **Preflight tocado**: `ops/preflight.rb`
- **Guard canonico**: `scripts/tls_destino.sh` sha `c075b94caede7efa…` (byte a byte, sin tocar)
- **Verificador canonico**: `scripts/verificar_base_de_datos.sh` sha `64e11e5d13124a17…` (byte a byte, sin tocar)

## Las cinco comprobaciones

1. `PGSSLMODE` declarado y exportado: sin el, el preflight aborta (no inventa ningun modo).
2. Host efectivo = `PGHOSTADDR` si existe; el nombre del certificado es `PGHOST`.
3. Overrides de destino rechazados **variable por variable**, con las fronteras de su
   formato (conninfo: espacios; URI: `?`, `&` y `,`).
4. CA saneada con frescura: se borra antes de invocar el guard y, si el guard no la
   reescribe, el preflight aborta (no es de esta ejecucion).
5. El mensaje de exito sale **despues** de la puerta (el guard), nunca antes.

## Los dos patrones del revisor

- **El guard no se localiza por variable de entorno**: ruta canonica relativa al
  repo (`__DIR__`, `__dir__`, `dirname "$0"`), sin `TLS_DESTINO_GUARD` ni similar.
- **El guard recibe un entorno minimo con lista blanca** (`PATH`, `TMPDIR`,
  `LANG`/`LC_ALL` y la CA saneada): no le llegan las credenciales de la base.
- **Todas las variables de modo TLS** que leen los clientes desplegados se validan
  contra el modo canonico, se rechazan si divergen, para un destino remoto se exige
  `verify-full` en todas y **se normalizan** (exportan) al modo validado.

## Casos de runtime (bats, codigo de salida real)

| Caso | Resultado |
|---|---|
| sin `PGSSLMODE` → aborta | **rojo** con el preflight anterior, **verde** ahora |
| `PGHOSTADDR` remoto → politica remota | **rojo** antes, **verde** ahora (mensaje del guard: "destino remoto") |
| override con espacios → rechazado | **rojo** antes, **verde** ahora ("no puede cambiar el destino de la conexion") |
| override en URI → rechazado | **rojo** antes, **verde** ahora |
| caso legitimo → verde | **rojo** antes, **verde** ahora ("Destino de la base admitido") |
| el mensaje de exito no aparece si algo falla | verde (verificado en los cuatro casos rojos) |
| CA saneada con frescura (destino remoto + CA sintetica) | verde: el fichero viejo se borra y lo reescribe el guard |
| una variable de modo dice otra cosa → aborta | verde |
| el guard no se busca por variable de entorno | verde |

Suite completa del kit: **46 bats en verde, 0 en rojo**.

## Escáneres

- `red-team-fuzzer .` → 0 ALTO, 0 MEDIO
- `universal-pattern-detector --with-semgrep .` → 0 ALTO, 0 MEDIO (BAJO: ver notas)
- `gitleaks detect --source .` → sin secretos

## Notas

- Se retira `ops/guard_destino.sh` (la puerta de shell): su criterio queda en el preflight Ruby, que es el que corre en el arranque del contenedor. Dos copias del criterio es una de las cosas que esta tarea elimina.
- Variables de modo del kit: `PGSSLMODE` (canonica), `POSTGRES_SSLMODE` y `POSTGRES_SSL_MODE` (esta ultima es la que lee de verdad el adaptador de Rails de Chatwoot; el compose la declara ahora con valor literal `verify-full` y `POSTGRES_SSL_ROOT_CERT`).
- `DB_SSLMODE` **no** se valida aqui: el compose de este kit no la declara, luego ningun cliente desplegado la lee (queda inerte). En el env ficticio del comprobador el valor `disable` sigue siendo un DETECTOR (delata que el compose lo lea), no un error del runtime: el criterio queda igual en shell y en runtime.
- `universal-pattern-detector` marca 6 BAJO, todos en `scripts/backup.py`, `scripts/check_backup.py` y `scripts/check-env.py`: ficheros que este cambio NO toca (venían del historial de la rama).
