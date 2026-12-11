# Reporte — ronda 4 de corrección de `rescate-contrato`

Constructor: sesión MiniMax. Rama `feature/rescate-contrato`. Sin push, sin merge, sin PR.

## Qué pedía la revisión

`revision-4.md` pedía cerrar un defecto de validación: **los campos opcionales de texto aceptaban cadenas vacías o
de solo espacios en blanco**, que el JSON Schema rechaza. La causa es de Laravel, no del código:
`Validator::presentOrRuleIsImplicit()` (`vendor/laravel/framework/src/Illuminate/Validation/Validator.php:899-903`)
salta **todas las reglas que no son implícitas** cuando el valor es una cadena con `trim($value) === ''`. Con eso,
`string`, `regex` y `max` nunca corren sobre una cadena en blanco.

Los tres casos que pedía la revisión, y el defecto que había detrás de cada uno:

| Campo | Regla antes | Qué pasaba | Corrección |
|---|---|---|---|
| `datos.actor` (`:161`) | `['sometimes', 'string', 'regex:/^[A-Za-z0-9_-]{1,64}$/D']` | `{"actor":" "}` pasaba, se persistía en `rescate_comandos.actor`; con 65 tabuladores la columna `string('actor', 64)` habría dado 500 en MariaDB/Postgres en vez de 422 | `filled` |
| `datos.observaciones.*.recurso_id` (`:116`) | `['sometimes', 'string', 'regex:…/D']` | el valor en blanco se guardaba en `rescates.observaciones` | `filled` |
| `datos.motivo` (`:138`) | `['sometimes', 'string', 'max:500']` | 501 espacios pasaban el `max:500` (el schema los rechaza por `maxLength`) | longitud comprobada aparte, antes del `Validator` |

`filled` es la corrección que pedía la revisión porque es **implícita**: corre aunque el valor sea una cadena en
blanco y falla en ese caso (`validateFilled` → `validateRequired` → `is_string($value) && trim($value) === ''`).

Para `motivo` **no** sirve `filled`: el schema admite `""` como motivo (`{"type":"string","maxLength":500}`), así que
llenar de espacios el motivo es un dato válido siempre que quepa. Lo que el schema sí acota es la longitud, y como
`max` tampoco corre sobre una cadena en blanco, la longitud se mide aparte en `ReglasDeDatos::validar()`: si `motivo`
es una cadena de más de 500 caracteres, `ErrorDeComando(422, 'datos_invalidos', null, ['datos.motivo'])`.

### Dos campos más del mismo defecto

El criterio de aceptación de la tarea 6 es «los fixtures del schema y el parser PHP coinciden», y el defecto no era
sólo de los campos de texto: los cinco datos **opcionales** del contrato son `actor`, `recurso_id`, `motivo`,
`paginas_elegidas` y `publicar_parcial`. Los dos últimos tienen el mismo agujero —una cadena en blanco se saltaba la
regla de tipo y el schema la rechaza—, así que se cerraron con el mismo `filled`:

| Campo | Regla antes | Qué pasaba | Corrección |
|---|---|---|---|
| `datos.paginas_elegidas` | `['sometimes', 'array', 'list', 'min:1', 'max:5', …]` | `" "` pasaba: el schema exige un arreglo | `filled` |
| `datos.publicar_parcial` | `['sometimes', 'boolean:strict']` | `" "` pasaba: el schema exige un booleano | `filled` |

Con esto, **los cinco datos opcionales del contrato** se validan como los valida el schema. Los obligatorios ya
estaban cubiertos: `required` es implícita y rechaza la cadena en blanco, y las reglas closure (`integer`, `usd`,
`instante`, `sha256`) siempre van precedidas de `required`.

## Test

Nuevo en `tests/Feature/ComandosTest.php` (no se tocó ningún test existente):

```
it('un dato opcional en blanco es 422: el parser PHP rechaza lo que el schema rechaza', …)   → 7 casos
it('un motivo de más de 500 caracteres es 422 aunque sean espacios', …)                        → 1 caso
```

Cubre los tres casos que pedía la revisión —`actor` en `""`, `" "`, `"\n"` y `str_repeat("\t", 65)`;
`recurso_id => " "`; `motivo` de 501 espacios— y los dos del mismo defecto (`paginas_elegidas` y
`publicar_parcial` en blanco). Cada caso comprueba el **422** con `error.codigo = datos_invalidos`, el nombre del
campo en `error.campos.0` y que **`rescate_comandos` queda en 0 filas**: un 422 no deja rastro.

**Rojo registrado antes del código**: bloque `tarea=6 rojo=1` en `verificacion.txt` (8 tests fallos: *expected 422,
received 409* para los que llegaban a la máquina y *expected 422, received 202* para el motivo de 501 espacios).
**Verde**: bloque `tarea=6 rojo=0` con la suite completa y PHPStan.

## Verificaciones (todas en `verificacion.txt`, con su código real)

| Tarea | Comando | exit |
|---|---|---|
| 6 | `pest --compact` + `phpstan` (rojo, antes del código) | 1 (esperado) |
| 6 | `pest --compact` + `phpstan` | 0 |
| final | `pint && pint --test` | 0 — `passed`, sin cambios |
| final | `phpstan analyse` | 0 — `[OK] No errors` |
| final | `pest --compact` | 0 — **336 passed** (1579 aserciones) |
| final | `node --test schemas/test/*.test.mjs` | 0 — **136 pass, 0 fail** |
| final | `gitleaks dir` sobre los 7 directorios (el del plan) | 0 — 7 × `no leaks found` |
| final | `red-team-fuzzer .` | 0 — 0 ALTO, 0 MEDIO (112 archivos) |
| final | `universal-pattern-detector --with-semgrep .` | 0 — 0 ALTO, 0 MEDIO, 11 BAJO |
| final | `gitleaks detect --log-opts=a8fc3f4..HEAD` (extra) | 0 — `no leaks found` (9 commits) |

Los 47 bloques de `verificacion.txt` tienen su `inicio` y su `fin`. Los de `exit` distinto de 0 son los bloques rojos
(`rojo=1`), que deben fallar.

## Commit

`c667a63` — `fix(rescate): los datos opcionales en blanco se rechazan como en el schema`. 2 archivos, +53/−4.
Sin atribución a IA. Árbol limpio; no hay nada sin commitear.

## Lo que NO se hizo, y por qué

- **Los 11 BAJO del escáner de patrones no se siguieron.** Son los mismos de la ronda anterior (clases extensas,
  métodos largos, el `match` de 23 ramas del despachador y el de 70 de la máquina) y están en archivos que esta ronda
  no tocó. El arquitecto ya decidió en el plan: la máquina es **State declarativo** (tabla de transiciones + contexto,
  sobre `Hefesto\StateMachine`) y el despachador es un `match` sobre el enum cerrado `Comando`, sin Command ni
  Strategy por comando. Quedan anotados, no aplicados.
- **Las observaciones no bloqueantes de `revision-4.md` no se tocaron**: la transición `intervencion_rechazada`
  (`bloqueado → bloqueado`) que podría dar un 409 falso si el `updated_at` cae en el mismo segundo, y el almacén de
  nonces que debería exigir Redis en el manifiesto de la app host. Las dos son del plan B o de la app host, y la
  revisión las marca como no bloqueantes.
- **No hay `bloqueo.md`**: nada de esta ronda invalida el plan, así que no hay nada que replanificar.
- **El informe de `~/Dev/reports/personal/` no se escribió todavía**: el flujo lo pide en el cierre, y el cierre es
  «solo salida 0» de la revisión.

## Riesgo residual que conviene tener presente

El cambio es de validación de entradas: endurece, no afloja. Lo único que podría romper a un cliente legítimo es un
valor que hoy pasaba por estar en blanco —un `actor` vacío o un `motivo` de 501 espacios— y que significara algo
para el portal. `actor` es un identificador opaco (`id_opaco` del schema: 1 a 64 caracteres de `[A-Za-z0-9_-]`), así
que un actor en blanco nunca fue un dato válido; el `motivo` es texto libre del cliente y el schema lo limita a 500
caracteres, así que el límite que se hace cumplir es el del contrato, no uno nuevo.
