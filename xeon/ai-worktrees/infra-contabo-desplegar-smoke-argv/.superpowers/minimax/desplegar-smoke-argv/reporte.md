# Reporte de construcción — desplegar-smoke-argv

Rama `feature/desplegar-smoke-argv` desde `feature/hefesto-desplegar` @ 8b13d6d. Plan:
`.superpowers/minimax/desplegar-smoke-argv/plan.md`. Evidencia: `verificacion.txt` (54 bloques, ninguno
interrumpido; `comprobar-entrega.sh` sale 0).

## Qué cambió

| Tarea | Alcance | Commit |
|---|---|---|
| 1 | firma-canales: `validar.yml` y `isla-desplegar` leen `smoke.cmd` como argv | `e01b2ed` |
| 2 | tablero: `tablero-validar.yml`, `tablero.json.j2` e `islas-tablero` leen y corren `smoke.cmd` como argv | `30d8cff` |
| 3 | restauración: sin `consulta` ni `REGEX_CONSULTA`; el conteo es `SELECT count(*) FROM <tabla>` | `f578710` |
| 4 | README: `smoke.cmd` argv y conteos solo por tabla | `98f14cb` |
| — | yamllint: el patrón de shell del smoke va en un escalar plegado (línea de 124 > 120) | `2c4b461` |
| 1 (corrección) | el smoke de firma-canales se prueba con los límites del argv, no con la línea aplanada | `c161262` |
| 2 (corrección) | el smoke del tablero se prueba con los límites del argv, no con la línea aplanada | `e614eb1` |

El rojo 12 del diagnóstico (`proyecto: la isla generada pasa la validación del rol islas junto a portal,
control y calify`) quedó en verde: `tests/hefesto-desplegar.bats` pasa entero.

## Corrección de la revisión 1 (veredicto CAMBIOS)

Los dos hallazgos pedían la misma prueba en dos carriles: los stubs registraban `«$*»`, así que la línea del log
aplanaba los argumentos y el test no distinguía cuatro argumentos de uno con espacios.

- **Los stubs registran ahora el argv con sus límites** (opcional, con `STUB_LOG_ARGV`): cada argumento termina en
  NUL y la llamada se cierra con otro NUL. El log de texto plano sigue igual, para lo demás.
- **Los tests comprueban la cantidad y los valores exactos** de lo que llega tras `exec -T app`: cuatro elementos
  (`php`, `artisan`, `smoke`, `--formato=json`), leídos con `argv_tras` (`tests/ayudante.bash`), que reconstruye
  cada llamada sin aplanar.
- **La prueba detecta el defecto**: con el argv en una sola cadena (`"${smoke_cmd[*]}"` / `"${palabras[*]}"`) el
  `grep` de la línea aplanada sigue cumpliendo, pero la comprobación de límites falla. Se comprobó revirtiendo el
  cambio en los dos scripts y restaurando.
- No se tocó el código de producción: `isla-desplegar` y `islas-tablero` ya pasaban el argv como argumentos
  separados.

## Detalles de implementación que se apartan del literal del plan

- **Una sola expresión por assert.** El plan avisaba de que un `first` sobre `none` o sobre un mapa da error y
  no el mensaje `ISLAS_SMOKE`. La condición del contrato argv quedó encadenada con `and` dentro de una sola
  entrada de `that` (Jinja evalúa en corto), en `roles/islas/tasks/validar.yml` y
  `roles/islas/tasks/tablero-validar.yml`. Así el fallo sale con `fail_msg`, no con una excepción.
- **`re_shell` en escalar plegado.** La regex del plan mide 108 caracteres; con `re_shell: '…'` la línea pasaba
  de 120 y `yamllint` la rechazaba. Va como `re_shell: >-` con el patrón en la línea siguiente (mismo valor).
- **Restauración: las claves exactas se comprueban en bash y en Ansible.** En `hefesto-restauracion` el jq exige
  `(keys | sort) == ["dump","minimo","tabla"]`; en `restauracion-validar.yml` se exige `tabla` en todos los
  conteos y ninguna clave fuera de `dump`, `tabla` y `minimo`. La comprobación de la forma de `tabla` usa
  `selectattr('tabla', 'defined')` (como antes) para que un conteo sin `tabla` no dispare una excepción de Jinja.

## Escaneres

- `red-team-fuzzer .` → 0 ALTO, 0 MEDIO (114 archivos analizados contra `3f3bf5572ce9`).
- `universal-pattern-detector --with-semgrep .` → 0 ALTO, 0 MEDIO, **1 BAJO preexistente y ajeno al carril**:
  `scripts/hefesto-esquema.py:119` («Alta Complejidad Ciclomática (11 ramas)» en `main`). No se corrige: el plan
  pide anotar lo preexistente fuera del carril. Ojo: este escáner solo mira `.php/.ts/.js/.jsx/.tsx/.py/.go/.rs`
  y excluye `tests/`, así que su resultado no cubre el carril tocado (los `.bats`, el YAML y el shell).
- `make secretos` → `no leaks found` (783 commits).
- `shellcheck -x` sobre los tres scripts del carril y `make shellcheck` (todos los scripts del repo, incluidos
  los dos stubs tocados en la corrección) → 0.

## Fuera de alcance, sin tocar

`schemas/isla-v1.schema.json` (ya fijaba el contrato argv), `islas/_presets.yml` (ya usaba argv), `islas/*.yml`,
`group_vars/`, `roles/islas/files/islas-canales`, `bin/hefesto` y el generador de islas. Tampoco se tocó el
`README.md:811` («Nunca lleva conteos, consultas, tablas ni secretos»), que describe el estado y las alertas: la
frase sigue siendo cierta.
