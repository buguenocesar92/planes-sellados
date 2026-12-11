# Preflight runtime: politica de destino TLS — hefesto-formularios-formbricks

- **Repo**: `~/Dev/personal/mvp/hefesto-formularios-formbricks`
- **Rama**: `feature/minimax-tls-destino-8dic` · **HEAD**: `43dc503` (commit local, sin push/PR/merge)
- **Preflight tocado**: `ops/check-env.cjs`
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
| `PGHOSTADDR` remoto → politica remota | **rojo** antes, **verde** ahora ("destino remoto") |
| override con espacios → rechazado | **rojo** antes, **verde** ahora ("no puede cambiar el destino de la conexion") |
| override en URI → rechazado | **rojo** antes, **verde** ahora |
| caso legitimo → verde | **rojo** antes, **verde** ahora ("Destino de la base admitido") |
| el mensaje de exito no aparece si algo falla | verde (verificado en los cuatro casos rojos) |
| una variable de modo dice otra cosa → aborta | verde (el modo de la DSN no coincide con el declarado) |
| el guard no se busca por variable de entorno | verde |

Suite completa del kit: **71 bats en verde, 0 en rojo**.

## Escáneres

- `red-team-fuzzer .` → 0 ALTO, 0 MEDIO
- `universal-pattern-detector --with-semgrep .` → 0 ALTO, 0 MEDIO (BAJO: ver notas)
- `gitleaks detect --source .` → sin secretos

## Notas

- Se retira `ops/guard_destino.cjs` (el modulo aparte): su criterio queda dentro del preflight, que es el que corre en el arranque del contenedor.
- El destino de este kit es LOCAL (el postgres de su propio compose, sin TLS): no hay CA que sanear y ese punto no aplica; el codigo lo deja escrito y, si el destino pasara a ser remoto, el guard exigiria `verify-full` y la CA.
- Variables de modo: `PGSSLMODE` (canonica, la declara el compose con valor literal) y el modo de la DSN (`?sslmode=disable`), que es el que usa la app: tienen que decir lo mismo.
- El compose declara `PGSSLMODE: disable` en el servicio web; el comprobador tambien lo pasa al `check-env.cjs` que ejecuta.
- `universal-pattern-detector` marca **0 BAJO** en este repo.
