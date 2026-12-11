# Reporte — md-php-validador

Rama `fix/md-php-validador` (worktree `~/ai-worktrees/hefesto-md-php-validador`), base `origin/develop`.
Paquete tocado: `packages/hefesto-php` (nada fuera de `src/Declarativo/{Filament,Laravel}/` y
`tests/Declarativo/`).

## Qué se hizo

### Tarea 1 — Filament ejecuta el Validator del contrato al guardar

- `src/Declarativo/Filament/FilamentServerRules.php` (nuevo): recorre el árbol de componentes del
  formulario (campos sueltos, `Wizard`/`Step`/`Fieldset`) y le pone a cada campo del manifiesto una
  regla de servidor que corre `Validator::validate($manifest, <estado completo del formulario>, <now>,
  partial: false)`. La regla falla el campo con el mensaje de `DeclarativeFieldRule::MENSAJES` de la
  primera regla fallida de ese campo.
- `src/Declarativo/Filament/HasDeclarativeSchema.php`: `declarativeForm()` llama a
  `FilamentServerRules::apply()` después de hidratar el esquema. Es el punto único donde se agrega la
  regla, como pide el contrato.
- `src/Declarativo/Filament/FilamentMapper.php`: solo se corrigió el docblock (el mapper sigue siendo
  «solo presentación»; la validación la agrega `declarativeForm()`).
- `src/Declarativo/Laravel/DeclarativeFieldRule.php`: se reutiliza (no se duplicó la lógica): ahora
  acepta la ruta donde el validador de Laravel anida el payload (`dataPath`) y sustituye `:attribute`
  por el nombre del campo **del manifiesto** (`rut`, no `data.rut`), como ya hacía
  `declarativeValidateOrFail()`.
- Tests: `tests/Declarativo/Filament/Fixtures/FormularioFicha.php` y
  `tests/Declarativo/Filament/ValidacionServidorTest.php` (los cuatro casos del plan, sin ajustes:
  `FICHA_FORM` es válido según `ficha_comercio.ui.schema.json` y `cierra_en` sí declara `after_field`
  sobre `abre_en`). Se agregó un **quinto caso** (el único que va más allá del plan): comprueba que la
  regla también llega a los controles anidados en un `Wizard` (`onboarding_hogar`, un Step por paso) y
  en un `Fieldset` (el `gps_pin` de `remate_cierre`), que es una cláusula explícita del contrato de
  M-1 y que el recorrido del árbol dejaba sin vigilar. Comprobado que el caso detecta la ausencia de
  la regla: quitando `FilamentServerRules::apply()` fallan 4 de los 5 casos.

Verificado en vivo: el error que llega al formulario es el del contrato, no el de Filament —
`El campo rut no es un RUT válido.`, `El campo sku no tiene el formato esperado.`,
`El campo cierra_en debe ser posterior a la fecha de referencia.`

### Tarea 2 — `LaravelRules::for` falla cerrado ante claves extra

- `src/Declarativo/Laravel/LaravelRules.php`: la regla del primer campo del manifiesto ahora también
  reporta las claves que no están en él, aunque nadie registre `after()`. Con `$request->all()` y un
  modelo `$guarded = []` la asignación masiva (`es_admin`) deja de colar.
- `src/Declarativo/Laravel/DeclarativeFieldRule.php`: el error de clave desconocida cae en la propia
  clave (como el del hook `after()`), no en un campo del manifiesto — ver «Desviación 1».
- `LaravelRules::after()` no duplica el error que la regla ya puso (mismo mensaje, misma clave).
- `src/Declarativo/Laravel/DeclarativeFieldRule.php`: **falla cerrado sin validador asignado**. El error
  de las claves desconocidas se colgaba del validador de Laravel con el operador nulo (`?->`): con
  validador (el camino normal) el error caía en la propia clave; sin validador —el uso directo de la
  regla— ese error se perdía y el payload con claves fuera del manifiesto pasaba limpio. Ahora, sin
  validador, la regla llama a `$fail()` con el mensaje `unknown_field` de la **primera clave
  desconocida** (el `Validator` las ordena por `SORT_STRING`, igual que el hook `after()`).
- Tests: los dos casos del plan en `tests/Declarativo/LaravelRulesTest.php`; el resto del archivo sin
  cambios; más un caso unitario nuevo que llama a `DeclarativeFieldRule::validate()` directamente
  (sin `setValidator`) y comprueba que `$fail` recibe un mensaje con `es_admin`.

## Desviaciones del plan (con motivo)

### Desviación 1 — la atribución del error de clave desconocida (Tarea 2, B-1)

El plan pide que el error de la clave desconocida caiga **en el primer campo del manifiesto** y que la
aserción de «rechaza claves fuera del manifiesto (asignación masiva)» pase a `['titulo', 'es_admin']`.
Eso **rompe el test de paridad con los vectores**, que está en el mismo archivo y que el plan prohíbe
tocar («ningún otro test de ese archivo cambia»).

Evidencia (con el código del plan aplicado, ejecutado): el caso `ui_validacion-0023` de
`core-rs/vectores/v1/ui_validacion.json` tiene **exactamente el mismo payload** que el test de
asignación masiva (`REMATE_VALIDO + ['es_admin' => true]`) y espera un solo campo con error
(`es_admin`); con el error en el primer campo el adaptador de Laravel reporta `titulo` además, y el
test de paridad falla:

```
⨯ it paridad con los vectores: mismos campos con error que el Validator
  -Array &0 []
  +Array &0 [ 0 => 'ui_validacion-0023' ]
```

Las dos cláusulas son incompatibles entre sí: el mismo payload no puede reportar `['titulo',
'es_admin']` en un test y `['es_admin']` en el otro.

**Resolución aplicada**: el error de la clave desconocida cae en la propia clave, igual que el del hook
`after()`. Así se cumple el objetivo de B-1 (falla cerrado sin `after()`), se conserva la paridad con
los vectores —que es la promesa central del paquete— y la aserción de asignación masiva queda
`['es_admin']`, sin el cambio que el plan autorizaba. La única diferencia con el plan es **dónde** cae
el error, no si se rechaza el payload.

Esto queda documentado en `bloqueo.md` para que el arquitecto lo ajuste en el contrato.

**Resolución del arquitecto (re-plan del 27-nov):** ratifica esta resolución —el error de la clave
desconocida cae en la propia clave—, fija que la aserción de asignación masiva queda `['es_admin']` y
que el test de paridad con los vectores no se toca, y agrega el punto que faltaba: **fallar cerrado
sin validador asignado** (hecho en `caf11e1`, con su test). Con el contrato ratificado, `bloqueo.md`
queda sin efecto y se borra.

### Desviación 2 — el fixture necesita `@property-read Schema $form`

`tests/Declarativo/Filament/Fixtures/FormularioFicha.php` tal como lo escribió el plan no pasa PHPStan
nivel 8 (`Access to an undefined property ...::$form`): el paquete analiza
`tests/Declarativo/Filament/Fixtures`. Se agregó el docblock `@property-read Schema $form`, que es la
convención que ya usa el repo para propiedades mágicas (`tests/StateMachine/Fixtures/*.php`). Nada
más del fixture cambió.

## Riesgos que quedan (no resueltos por este plan)

1. **Los formatos del estado de Filament no son los del contrato.** Un `TextInput` numérico deja el
   estado como cadena (`'50'`) y un `DateTimePicker` como `'Y-m-d H:i:s'`, mientras el contrato pide
   `int16`/`float64` y RFC 3339. Con la regla de servidor tal como está, un panel real con campos
   numéricos o de fecha recibiría un error de tipo (`no tiene el tipo esperado`) aunque la persona
   haya escrito el valor correcto. El arreglo es del mapper (el widget que sabe el formato del estado),
   no de este plan: los tests del plan escriben el estado ya en el formato del contrato, así que no lo
   detectan. **Pendiente de un plan propio.**
2. **El campo obligatorio vacío lo reporta Filament, no el contrato.** Las reglas de Filament se arman
   con `required` antes que las propias, y Laravel corta la validación del atributo cuando una regla
   implícita falla: el mensaje que ve la persona es «The … field is required.» y no el
   «El campo … es obligatorio.» del contrato. El campo igual se rechaza.
3. **`gps_pin` (`lat_lng`)**: el error del Validator sobre `x` cae en `x.lat` (el primer control del
   fieldset), como pedía el contrato. Pero las coordenadas llegan como cadena y el contrato las espera
   numéricas: mismo punto que el riesgo 1.

## Olores que dejó el escáner y no se corrigieron

`universal-pattern-detector --with-semgrep .` → **0 ALTO, 0 MEDIO, 4 BAJO** (salida 0). Tres BAJO son
`switch`/`match` preexistentes de `FilamentMapper` y `HasDeclarativeSchema`; el cuarto es «Lista larga
de parámetros» en el constructor de `DeclarativeFieldRule` (6 argumentos). El escáner propone un
Builder/Parameter Object, que es justamente el patrón que el plan declaró **no** aplicable («¿Amerita
patrón? No»), así que no se introduce.

## Verificación

Todo con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh md-php-validador …`
(salida real en `verificacion.txt`):

| Verificación | Resultado |
|---|---|
| Tarea 1, rojo: `pest tests/Declarativo/Filament/ValidacionServidorTest.php` | exit 1 (3 de 4 en rojo) |
| Tarea 1, verde: `pest tests/Declarativo` | exit 0 (64 tests) |
| Tarea 2, rojo: `pest tests/Declarativo/LaravelRulesTest.php` | exit 1 (2 de 10 en rojo) |
| Tarea 2, verde: `pest` (paquete entero) | exit 0 (1062 tests, 28512 aserciones) |
| Final: `pest && phpstan analyse --memory-limit=2G --no-progress && pint --test` | exit 0 (1063 tests, PHPStan sin errores, Pint sin cambios) |
| Final: `red-team-fuzzer .` | exit 0 (0 ALTO, 0 MEDIO) |
| Final: `universal-pattern-detector --with-semgrep .` | exit 0 (0 ALTO, 0 MEDIO, 4 BAJO) |
| Final: escáner archivo por archivo (los 8 archivos del diff, tests incluidos) | 0 ALTO, 0 MEDIO en todos |
| Tarea 2 (re-plan), rojo: `pest tests/Declarativo/LaravelRulesTest.php` | exit 1 (1 de 11 en rojo: el caso nuevo sin validador) |
| Tarea 2 (re-plan), verde: `pest` (paquete entero) | exit 0 (1064 tests, 28525 aserciones) |
| Final (re-plan): `pest && phpstan analyse --memory-limit=2G --no-progress && pint --test` | exit 0 (1064 tests, PHPStan sin errores, Pint sin cambios) |
| Final (re-plan): `red-team-fuzzer .` | exit 0 (0 ALTO, 0 MEDIO) |
| Final (re-plan): `universal-pattern-detector --with-semgrep .` | exit 0 (0 ALTO, 0 MEDIO, 4 BAJO) |
| Final (re-plan): escáner archivo por archivo (los 8 archivos del diff, tests incluidos) | 0 ALTO, 0 MEDIO en todos |

## Commits

- `4051f15` — Filament valida en servidor con el Validator del contrato (Tarea 1).
- `1668288` — LaravelRules::for falla cerrado ante claves fuera del manifiesto (Tarea 2).
- `cafd5f8` — Test: la regla de servidor llega a los controles anidados (caso extra del contrato).
- `caf11e1` — La regla falla cerrado cuando no hay validador asignado (punto pendiente del re-plan).

Sin push: la rama queda lista para la revisión.
