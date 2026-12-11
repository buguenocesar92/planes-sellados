# Preflight runtime: politica de destino TLS — hefesto-observabilidad-signoz

- **Repo**: `~/Dev/personal/mvp/hefesto-observabilidad-signoz`
- **Rama**: `feature/minimax-tls-destino-8dic` · **HEAD**: `2aef053` (commit local, sin push/PR/merge)
- **Preflight tocado**: `ops/guard_destino.sh`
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
| sin `PGSSLMODE` → aborta | **rojo** con la puerta anterior, **verde** ahora |
| `PGHOSTADDR` remoto → politica remota | **rojo** antes, **verde** ahora ("destino remoto") |
| override con espacios → rechazado | **rojo** antes, **verde** ahora ("no puede cambiar el destino de la conexion") |
| override en URI → rechazado | **rojo** antes, **verde** ahora |
| caso legitimo → verde | **rojo** antes, **verde** ahora ("Destino de la base admitido") |
| el mensaje de exito no aparece si algo falla | verde (verificado en los cuatro casos rojos) |
| el modo de la DSN no coincide con el declarado → aborta | verde |
| el guard no se busca por variable de entorno | verde |

Suite completa del kit: **76 bats en verde, 0 en rojo**.

## Escáneres

- `red-team-fuzzer .` → 0 ALTO, 0 MEDIO
- `universal-pattern-detector --with-semgrep .` → 0 ALTO, 0 MEDIO (BAJO: ver notas)
- `gitleaks detect --source .` → sin secretos

## Notas

- La puerta es shell (es lo que este kit ya tenia) y la invoca el entrypoint del compose (`/opt/hefesto/guard_destino.sh || exit 1`): si el destino no es admisible, la app no arranca.
- Criterio propio de este kit: el destino sale de la DSN del metastore (`SIGNOZ_SQLSTORE_POSTGRES_DSN`), no de una variable suelta; el host efectivo es el de la DSN salvo que haya `PGHOSTADDR`.
- El metastore es el postgres de SU propio compose (destino local, sin TLS): no hay CA que sanear y ese punto no aplica mientras el destino sea local; para un destino remoto el guard exige `verify-full` y la CA, y entonces la frescura si se aplica.
- El compose declara `PGSSLMODE=disable` (el mismo modo que lleva la DSN) y el modo de la DSN tiene que coincidir con el declarado.
- Se ha traido el arreglo del `.gitleaks.toml` (`bd787d5`, que estaba en la rama principal y no en esta): con las dos formas de allowlist a la vez, gitleaks 8.19+ no arranca y el escaneo sale sin revisar nada.
- `universal-pattern-detector` marca 5 BAJO, todos en `scripts/respaldo_contrato.py`: fichero que este cambio NO toca.
