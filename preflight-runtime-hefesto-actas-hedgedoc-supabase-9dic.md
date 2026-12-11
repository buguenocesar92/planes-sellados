# Preflight runtime: politica de destino TLS — hefesto-actas-hedgedoc-supabase

- **Repo**: `~/Dev/personal/mvp/hefesto-actas-hedgedoc-supabase`
- **Rama**: `feature/minimax-tls-destino-8dic` · **HEAD**: `c309cfa` (commit local, sin push/PR/merge)
- **Preflight tocado**: `ops/preflight.cjs (NUEVO) + ops/config.cjs`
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
| sin `PGSSLMODE` → aborta | **rojo** (el preflight no existia), **verde** ahora |
| `PGHOSTADDR` remoto → politica remota | **rojo** antes, **verde** ahora ("destino remoto") |
| override con espacios → rechazado | **rojo** antes, **verde** ahora ("no puede cambiar el destino de la conexion") |
| override en URI → rechazado | **rojo** antes, **verde** ahora |
| caso legitimo → verde | **rojo** antes, **verde** ahora ("Destino de la base admitido") |
| el mensaje de exito no aparece si algo falla | verde (verificado en los cuatro casos rojos) |
| una variable de modo dice otra cosa → aborta | verde |
| el guard no se busca por variable de entorno | verde |

Suite completa del kit: **57 bats en verde, 0 en rojo**.

## Escáneres

- `red-team-fuzzer .` → 0 ALTO, 0 MEDIO
- `universal-pattern-detector --with-semgrep .` → 0 ALTO, 0 MEDIO (BAJO: ver notas)
- `gitleaks detect --source .` → sin secretos

## Notas

- Este kit **no tenia preflight**: el destino se juzgaba dentro del config de la app. Ahora hay un preflight (`ops/preflight.cjs`, el mismo lenguaje que el resto de scripts de `ops/`) que `ops/config.cjs` carga al arrancar: su codigo de salida es el veredicto y la app no abre la conexion si el destino no es admisible.
- El preflight llama al **verificador canonico** (`scripts/verificar_base_de_datos.sh`) sobre la plantilla del compose cuando se puede ejecutar (hace falta python3 con PyYAML y la plantilla delante: en el host si, en el contenedor no). Su codigo de salida es parte del veredicto. La puerta de despliegue (`scripts/coolify-check.sh`) encadena el mismo verificador.
- Variables de modo: `PGSSLMODE` (canonica) y `CMD_DB_SSLMODE` (la que lee el config de HedgeDoc). El compose declara las dos con valor literal.
- `universal-pattern-detector` marca 6 BAJO, todos en `scripts/respaldo_contrato.py` y `scripts/restore.py`: ficheros que este cambio NO toca.
- Nota de carril: el commit de este cambio se llevo por delante el trabajo del otro carril en este repo (el comprobador volvia a llevar su copia del parser de DSN y la suite perdia los casos de la puerta). Se restauro en el commit siguiente (`c309cfa`).
