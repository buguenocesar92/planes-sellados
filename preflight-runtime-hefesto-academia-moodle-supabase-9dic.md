# Preflight runtime: politica de destino TLS — hefesto-academia-moodle-supabase

- **Repo**: `~/Dev/personal/mvp/hefesto-academia-moodle-supabase`
- **Rama**: `feature/minimax-tls-destino-8dic` · **HEAD**: `91bd51c` (commit local, sin push/PR/merge)
- **Preflight tocado**: `scripts/preflight.php`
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
| sin `PGSSLMODE` → aborta | **rojo** con el preflight anterior, **verde** ahora (mensaje: "El modo TLS de la conexion no esta declarado (PGSSLMODE)") |
| `PGHOSTADDR` remoto → politica remota | **rojo** antes, **verde** ahora (mensaje del guard: "destino remoto") |
| override con espacios (`host = 10.0.0.1`) → rechazado | **rojo** antes, **verde** ahora ("no puede cambiar el destino de la conexion") |
| override en URI (`?hostaddr=…`) → rechazado | **rojo** antes, **verde** ahora (mismo mensaje) |
| caso legitimo → verde | **rojo** antes, **verde** ahora ("Destino de la base admitido") |
| el mensaje de exito no aparece si algo falla | verde (verificado en los cuatro casos rojos) |
| CA saneada con frescura (destino remoto + CA sintetica) | verde: el fichero de una ejecucion anterior se borra y lo reescribe el guard |
| una variable de modo dice otra cosa → aborta | verde ("no coincide con el validado") |
| el guard no se busca por variable de entorno | verde (con `TLS_DESTINO_GUARD=/bin/true` el destino remoto se sigue rechazando) |

Suite completa del kit: **62 bats en verde, 0 en rojo** (`bats tests/`).

## Escáneres

- `red-team-fuzzer .` → 0 ALTO, 0 MEDIO
- `universal-pattern-detector --with-semgrep .` → 0 ALTO, 0 MEDIO (BAJO: ver notas)
- `gitleaks detect --source .` → sin secretos

## Notas

- El compose declara `PGSSLMODE`, `PGHOST` y `PGPORT` con valores literales (no interpolados), para que el destino se pueda LEER y el modo no se degrade desde el entorno.
- Variables de modo del kit: `PGSSLMODE` (canonica) y `DB_SSLMODE` (la que lee `docker/config.php`). `DB_SSLMODE` SI se valida aqui porque el compose la declara para la app; en el env ficticio del comprobador el valor `disable` es un DETECTOR (si el compose lo leyera, el render lo delataria), no un error del runtime.
- `universal-pattern-detector` marca **0 BAJO** en este repo (los ficheros que toca el cambio no tienen olor).
