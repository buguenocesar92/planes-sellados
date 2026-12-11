# Reporte del constructor — vault2fa-mvp-r2 (10-dic)

Constructor: Sonnet. Todas las verificaciones están en `verificacion.txt` (solo anexadas).

## Commits (sobre e4dee81)

| Tarea | Commit | Verificación |
|---|---|---|
| 1 túnel SSH exacto | `1692a7f` | 5 rojos uno a uno (rc 0 con `--rojo`); suite coolify 20 OK; shellcheck 0; sin comparaciones por subcadena 0 |
| 2 cuenta personal | `bb1bc29` | rojo (2 fallos); verde 15 OK; `.github/` sin el literal; 1 sola aparición en test_despliegue.py |
| 3 CATALOGO.md | `84782e0` | rojo (2 FAIL + 1 ERROR); verde 14 OK; check-secrets OK |
| 4 puerta TLS | `93551bc` | verde 9/9 en la rama; rojo (a) sin guard: 7 `not ok` (3,4,5,6,7,8,9) y el bats viejo da `ok 3`; rojo (b) guard `exit 1`: `not ok 3` y el bats viejo da `ok 3`. Worktree temporal borrado |
| 5 privacidad | `d6850b2` + `454e7fe` | rojo buscador `[]` (`[] is not true`); rojo tope 50 (`50 != 20`); suite 12 OK; los 3 nombres del plan con `ok` |
| 6 capturas | `3cf4b5b` | `uv run … capturas.py` → 8 capturas comprobadas (tamaño, firma, IHDR), 4 datos + 4 sin-api |
| final | — | herramientas OK; **Ran 91 tests OK**; bats 15/15; lint:shell 0; check-secrets OK; gitleaks sin fugas; red-team-fuzzer 0 ALTO/0 MEDIO; pattern-detector rc 0 (solo BAJO preexistente en `api/server.py:93`); árbol limpio |

## Desvío respecto del plan (Tarea 5)

La primera corrida de la verificación de los tres nombres salió **exit=1** (queda registrada en `verificacion.txt`;
el commit `d6850b2` se hizo encadenado antes de ver ese resultado). Causa: el test fusionado
`test_el_endpoint_exige_token_y_devuelve_el_registro` deja sin cerrar el `HTTPError` 401 de `call()`. Su
`ResourceWarning` se imprime en medio de la línea verbose, el `ok` cae en otra línea y el `grep` contaba 2. Lo corregí
en el mismo archivo con `with e:` en el `except` del helper `call()` (commit `454e7fe`), sin tocar ninguna aserción. Las
dos verificaciones de la Tarea 5 se repitieron en verde después.

## Revisión de las 8 capturas (Read de cada PNG)

- `consola-datos-{claro,oscuro}-{escritorio,movil}.png`: la tabla tiene dos filas («Carpeta de ejemplo»,
  «respaldo-de-ejemplo.txt», 2.0 KB). Almacenamiento dice «Conectado · carga máxima 1.0 MB». La privacidad muestra
  las 5 filas con los valores sintéticos (Ley 21.719 art. de ejemplo…) y la paginación «1–2 de 2 elementos». El tema
  oscuro aplica la paleta oscura (acento ámbar) y el claro la clara (acento verde). En móvil la tabla se corta a la
  derecha («Última m…»): la envoltura de la tabla hace scroll horizontal.
- `consola-sin-api-{claro,oscuro}-{escritorio,movil}.png`: «API no disponible en la captura» se lee sobre la tabla
  en las 4. Almacenamiento dice «Sin conexión» y la privacidad dice «No se pudo consultar la base legal del sistema.».
  El error sale como texto plano, sin caja de peligro: es el defecto conocido de «Fuera de alcance». El contador
  muestra «—» y la paginación «No se pudo consultar el almacenamiento».
- Observaciones que no corrijo (fuera de alcance):
  1. En sin-api, «← Anterior» y «Siguiente →» aparecen habilitados, porque `render()` no corre cuando falla `load()`.
  2. En escritorio, el fondo oscuro de la barra lateral termina a los 800 px de la captura de página completa. Parece
     una barra lateral de alto fijo, propia del `full_page`, y no confirmé si pasa también al hacer scroll real.

## Sin hacer

Nada pendiente del plan. No hice push, PR ni merge, no usé Docker y no abrí ningún `.env*`.
