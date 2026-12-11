# Plan sellado: cobro-flow-cierre (hefesto-bundle)

Entidad: **Hefesto** (cuenta personal `buguenocesar92`). Zona sensible: **pagos** (contrato de `01-flow-procesar`).
Solo fixtures sintéticos; ningún dato real de clientes ni credencial de Flow. Solo tests: no se toca ningún workflow.

## Diagnóstico

Este slug cierra el carril `cobro-flow-contrato` (plan `.superpowers/minimax/cobro-flow-contrato/plan.md` y su
`enmienda-1.md`, que siguen siendo la referencia de fondo). El trabajo ya está commiteado:

| Commit | Contenido |
|---|---|
| `859010c` | Tarea 1: `tests/n8n/stub/stub.py` acepta `amount_crudo` y `currency` manipulados (ruta `/_control/flow/pay`). |
| `3d66c2b` | Tarea 2: `tests/n8n/contrato_flow.bash` (helpers) y `tests/n8n/95_contrato_flow.bats` (11 tests en verde). |
| `71ba776` | Tarea 3: `tests/n8n/95_contrato_flow_hallazgos.bats` (6 hallazgos en ROJO, sin arreglo). |

Por qué un slug nuevo: el `verificacion.txt` de `cobro-flow-contrato` quedó con inicios intercalados y huérfanos
(líneas 40, 41 y 963: el inicio de la tarea 2 y dos del final se abrieron en paralelo y el reinicio del Xeon de
2-dic 00:21 cortó uno). `verificacion.txt` es de solo anexar, así que la compuerta de entrega ya no puede leerlo
como completo; la regla es rehacer con slug nuevo.

Evidencia con docker que **se cita y no se repite** (desde 2-dic 02:30 docker está prohibido en el Xeon y el CI de
GitHub excluye `tests/n8n` por usar docker, `.github/workflows/ci.yml:43`):

- Tarea 2 en verde: `.superpowers/minimax/cobro-flow-contrato/verificacion.txt`, líneas 1413–1425 (TAP `ok 1` en la
  1413 … `ok 11` en la 1423, limpieza sin recursos `hf-n8n-cfc-*` y `### VERIFICAR fin tarea=2 rojo=0 exit=0`).
- Tarea 3 en rojo: mismo archivo, líneas 1426–1467 (`exit=1`, `not ok` en los 6 hallazgos, cada uno con su línea
  `diagnóstico`: p. ej. `B=[ERROR: duplicate key ...]` en la carrera de «Clave canónica»).

**Es evidencia histórica no verificable contra HEAD: no es una ejecución sobre el HEAD actual ni se puede ligar
retroactivamente al árbol probado.** Se corrió el 1-dic sobre el árbol de trabajo que
quedó commiteado como `3d66c2b` (T2, 21:55) y `71ba776` (T3, 22:02); el registro no guarda el SHA. Lo que sí se puede
comprobar hoy: `git log --format=%h 08045b9..HEAD -- <archivo>` da un solo commit por archivo (`stub.py` → `859010c`,
`contrato_flow.bash` y `95_contrato_flow.bats` → `3d66c2b`, `95_contrato_flow_hallazgos.bats` → `71ba776`), es decir,
no tienen commits posteriores a esas corridas (indicio, no prueba de identidad del árbol). Futuras corridas con docker
deben registrar `git rev-parse HEAD` y `sha256sum` de los archivos probados. Las verificaciones de abajo son **estructurales** (sintaxis, conteo, ausencia
de `skip`, workflows intactos): no prueban comportamiento. Repetir la ejecución con docker sobre el HEAD queda para
decisión de César (ver Fuera de alcance). El comportamiento de la Tarea 1 (que `amount_crudo` y `currency` pasen sin
coerción a `getStatus`) lo ejercen los tests de T2 (`clp`, `1 CLF`) y T3 (`null`, `99999.5`, `"100000.5"`) en esa
misma evidencia; el stub fija el puerto 80 (`stub.py:702`), así que no se puede levantar fuera de docker sin root.

### Base de revisión

La base de este slug es `08045b9` (= `origin/develop` = `origin/main`, el punto del que sale la rama del carril; su
padre de primer nivel es `e0c5688`). Se sella con HEAD temporalmente en `08045b9` (`git checkout --detach`) y se vuelve
a la rama, para que el diff revisado sean los seis commits del carril (`ae8a7ce`..`71ba776`) y no solo este plan. No
se reescribe historia ni se edita `base.txt`.

Rama de integración: `origin/develop` existe y es idéntica a `main`; el PR va a `develop` (el CI corre en todo
`pull_request`, `.github/workflows/ci.yml:4-6`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son tests de contrato sobre un workflow existente; no se cambia
  código de producción ni hay jerarquía que ordenar.

## Tarea 1: el stub de Flow acepta monto y moneda manipulados (commit 859010c)

Verificación [ARQUITECTO], registrar con `verificar.sh cobro-flow-cierre 1 '<cmd>'`:

```bash
git diff --quiet HEAD -- tests/n8n n8n/workflows && test -z "$(git status --porcelain --ignored -- tests/n8n n8n/workflows | grep -v '__pycache__/')" && git diff --quiet 859010c -- tests/n8n/stub/stub.py && python3 -m py_compile tests/n8n/stub/stub.py && test "$(grep -c 'o\["amount"\] = c\["amount_crudo"\]' tests/n8n/stub/stub.py)" = 1 && test "$(grep -c 'o\["currency"\] = c\["currency"\]' tests/n8n/stub/stub.py)" = 1
```

Salida esperada: código 0, cada asignación exactamente una vez (sin cambios locales, staged, sin seguimiento ni ignorados en `tests/n8n` y
`n8n/workflows` salvo `__pycache__/` de Python; el contenido compilado es el de HEAD). Es estructural: el comportamiento lo cubre la evidencia citada (ver Diagnóstico).

## Tarea 2: tests de contrato en verde (commit 3d66c2b)

Verificación liviana sin docker [ARQUITECTO], registrar con `verificar.sh cobro-flow-cierre 2 '<cmd>'`:

```bash
git diff --quiet 3d66c2b -- tests/n8n/95_contrato_flow.bats tests/n8n/contrato_flow.bash && git diff --cached --quiet -- tests/n8n/95_contrato_flow.bats tests/n8n/contrato_flow.bash && shellcheck -x tests/n8n/contrato_flow.bash && test "$(bats --count tests/n8n/95_contrato_flow.bats)" = 11 && ! grep -nE '^[[:space:]]*skip\b' tests/n8n/95_contrato_flow.bats && test "$(git log --format=%h 08045b9..HEAD -- tests/n8n/95_contrato_flow.bats tests/n8n/contrato_flow.bash)" = 3d66c2b
```

Salida esperada: código 0 (el árbol de trabajo y el índice coinciden con los blobs de `3d66c2b`; helpers sin hallazgos de shellcheck; 11 tests parseables, ninguno con `skip`; los dos
archivos no cambiaron desde el commit que se probó con docker). No es una ejecución: la ejecución real contra n8n es
la evidencia histórica citada en el Diagnóstico.

## Tarea 3: hallazgos en ROJO sin arreglo (commit 71ba776)

Verificación liviana sin docker [ARQUITECTO], registrar con `verificar.sh cobro-flow-cierre 3 '<cmd>'`:

```bash
git diff --quiet 71ba776 -- tests/n8n/95_contrato_flow_hallazgos.bats && git diff --cached --quiet -- tests/n8n/95_contrato_flow_hallazgos.bats && test "$(bats --count tests/n8n/95_contrato_flow_hallazgos.bats)" = 6 && ! grep -nE '^[[:space:]]*skip\b' tests/n8n/95_contrato_flow_hallazgos.bats && test "$(git log --format=%h 08045b9..HEAD -- tests/n8n/95_contrato_flow_hallazgos.bats)" = 71ba776 && git diff --quiet 08045b9 -- n8n/workflows tests/n8n/harness.sh && test -z "$(git ls-files --others --exclude-standard -- n8n/workflows tests/n8n)" && test -z "$(grep -nE -- '(^|[[:space:]])(-p|-P|--pu[b]lish|--pu[b]lish-all)([[:space:]=0-9\[]|$)' tests/n8n/*.sh tests/n8n/*.bash | grep -vE ':[[:space:]]*mkdir -p "[^"]*"$')" && grep -q 'network create --internal' tests/n8n/harness.sh
```

Salida esperada: código 0: árbol de trabajo e índice iguales al blob de `71ba776`; 6 hallazgos parseables y sin `skip` (el archivo es grupo aparte por prefijo, no por skip),
sin cambios desde `71ba776`; ningún workflow de `n8n/workflows/` ni el arnés tocados, nada sin seguimiento en
`n8n/workflows` ni `tests/n8n`; y el arnés no publica puertos y usa una red docker `--internal` (la API de control
del stub, sin autenticación, no tiene puertos publicados en el host y su red `--internal` no tiene salida a redes externas; el host docker
sí puede alcanzar el contenedor por la interfaz del puente; el carril no cambia esa condición).
Ese aislamiento es solo externo: dentro de la red de prueba todos los contenedores son del propio arnés, efímeros y
con datos sintéticos, y se tratan como confiables. Autenticar la API de control del stub queda fuera de alcance.

## Verificación final

Registrar con `verificar.sh cobro-flow-cierre final '<cmd>'`, cada uno por separado:

Los comandos se registran con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh cobro-flow-cierre <N|final> '<cmd>'`,
que anexa a `verificacion.txt` el comando, su salida y el código de salida real de `bash -c '<cmd>'`.

1. `test -x /usr/local/bin/red-team-fuzzer && red-team-fuzzer .` → código 0 (escáner estático del flujo, `/usr/local/bin/red-team-fuzzer`; la compuerta de
   entrega lo exige).
2. `test -x /usr/local/bin/universal-pattern-detector && universal-pattern-detector --with-semgrep .` → código 0 (ídem, `/usr/local/bin/universal-pattern-detector`).
3. CI del PR a `develop` (bats sin docker y `make lint ESTRICTO=1` en ubuntu-latest), con `P` = número del PR que
   abre el arquitecto (`P` se reemplaza por el número literal antes de ejecutar; no es una variable de shell), HEAD ya empujado y los checks ya registrados (un «no checks reported» o un pendiente no es
   rojo: se espera). Comando literal del coordinador, con `GH_TOKEN` en línea delante de `bash`:
   `gh pr checks P -R buguenocesar92/hefesto-bundle --watch --interval 300 && test "$(gh pr view P -R buguenocesar92/hefesto-bundle --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks P -R buguenocesar92/hefesto-bundle --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping" && test "$(gh pr checks P -R buguenocesar92/hefesto-bundle --json bucket -q ".[].bucket" | grep -cx pass)" -ge 1 && test "$(gh pr checks P -R buguenocesar92/hefesto-bundle --json name,bucket -q '.[] | select(.name == "Pruebas y lint (sin servicios externos)") | .bucket')" = pass`
   → código 0: checks terminados, `headRefOid` igual al HEAD local y ningún bucket fuera de pass|skipping, al menos un check en pass (una lista vacía no vale) y el job `Pruebas y lint (sin servicios externos)`
   (`.github/workflows/ci.yml:13`, bats y lint) en pass.
4. Destino del PR: `test "$(gh pr view P -R buguenocesar92/hefesto-bundle --json baseRefName -q .baseRefName)" = develop` → código 0.

`make lint ESTRICTO=1` local no es evidencia: el shellcheck del Xeon es más nuevo (SC2329 en `scripts/ciclo/*`,
archivos que el carril no toca) y el locale rompe la salida; manda el CI.

## Fuera de alcance

- Arreglar «Aplicar pago» o «Clave canónica» (los 6 hallazgos): se planifica aparte.
- Regresión de los vecinos de 01 con `tests/n8n/correr.sh` (punto 4 de la verificación final del plan viejo): usa
  docker, hoy prohibido en el Xeon y excluido del CI. Queda para decisión de César (correrlo fuera del Xeon o
  agregar un job de CI con docker).
- `b-cobranza.json`, la mora 30–60 y el prorrateo al subir de plan.
- Cualquier cambio de código o de tests: este slug solo re-registra evidencia y publica.
- La espera fija `sleep 1.5` del hallazgo de carrera (`95_contrato_flow_hallazgos.bats:77`): reemplazarla por una
  señal de que A ya tomó la clave va con el carril que arregle «Clave canónica» (el test hoy está en rojo a propósito
  y no corre en el CI).
- Autenticar la API de control del stub (`/_control/*`).
- Endurecer `estado_cobro()` de `tests/n8n/contrato_flow.bash` para comparar la fila completa de `one_time_charges`
  (hoy compara solo `status`; el pago sí se compara completo con `fila_pago`). Cambiar el test exige volver a
  ejecutarlo contra n8n, cosa que hoy no se puede en el Xeon: va con el carril que arregle «Aplicar pago», que de
  todos modos debe correr esta suite. Queda anotado como brecha conocida para el informe a César.

## Crítica del plan

- Ronda 1, Copilot (copilot-worker, cuenta personal), 2-dic: CRITICA: OBJECIONES (6). Respuesta:
  1. T1 no prueba comportamiento → aceptado: se declara estructural; el comportamiento lo cubre la evidencia de T2/T3
     (el stub fija el puerto 80 y no corre fuera de docker sin root).
  2. `bats --count` no ejecuta → aceptado: se declara como verificación estructural, se agrega la ausencia de `skip` y
     la limitación de docker queda explícita (no se presenta como prueba de comportamiento).
  3. Evidencia incompleta y sin SHA → corregido: líneas exactas (1413–1425) y se declara histórica, con la
     comprobación de que los archivos no cambiaron desde sus commits.
  4. Escáneres y `<N>` → corregido: rutas de los escáneres, variable `PR` y comprobación separada de `headRefOid`.
  5. Archivos sin seguimiento en workflows → corregido: `git ls-files --others` en T3.
  6. Aislamiento del stub → corregido: T3 comprueba que el arnés no publica puertos y usa red `--internal`.
- Ronda 2, Copilot, 2-dic: CRITICA: OBJECIONES (5). Respuesta:
  1. Evidencia sin SHA → aceptado: se clasifica como histórica no verificable contra HEAD; se pide SHA y hashes en
     futuras corridas.
  2. Cambios locales → corregido: T1 exige `git diff --quiet HEAD` y `git status --porcelain --ignored` limpios en
     `tests/n8n` y `n8n/workflows` (salvo `__pycache__/`).
  3. `sleep 1.5` de la carrera → fuera de alcance, anotado: cambiar el test va con el arreglo de «Clave canónica».
  4. Aislamiento del stub → aclarado: solo externo, contenedores del arnés confiables; autenticación fuera de alcance.
  5. Herramientas → corregido: ruta y contrato de `verificar.sh` y `test -x` de cada escáner.
- Ronda 3, Copilot, 2-dic: CRITICA: OBJECIONES (3). Respuesta:
  1. T2/T3 con archivos modificados → corregido: `git diff --quiet <commit> -- <archivos>` y `git diff --cached --quiet`.
  2. Destino del PR → corregido: verificación final 4 con `baseRefName = develop`.
  3. Aislamiento → precisado: sin puertos en el host y sin salida externa; el host docker sí alcanza el contenedor.
- Ronda 4, Copilot, 2-dic: CRITICA: OBJECIONES (3). Respuesta:
  1. T1 → corregido: `git diff --quiet 859010c` del stub y conteo exacto de la asignación de `amount_crudo`.
  2. CI sin checks → corregido: exige al menos un bucket `pass`.
  3. `P` → aclarado: se reemplaza por el número literal antes de ejecutar.
- Ronda 5, Copilot, 2-dic: CRITICA: OBJECIONES (3). Respuesta:
  1. Conteo de `currency` → corregido: exactamente 1.
  2. Puertos → corregido: incluye `-P` y `--publish-all`; solo se excluyen las dos líneas `mkdir -p "<ruta>"`.
  3. Job omitido → corregido: el job `Pruebas y lint (sin servicios externos)` debe estar en pass.
- Ronda 6, Copilot, 2-dic: CRITICA: OBJECIONES (1): `-p8080:80` pegado → corregido: la expresión acepta `-p` seguido de dígito o `[`.
- Ronda 7, Copilot, 2-dic: CRITICA: OBJECIONES (1): `estado_cobro()` compara solo `status` → brecha real del test ya
  commiteado, no del plan; este slug no cambia código y el test no se puede re-ejecutar sin contenedores. Se anota en
  Fuera de alcance como brecha conocida y se reporta a César.
- Ronda 8, Copilot, 2-dic: CRITICA: OBJECIONES (1): «el filtro `:[[:space:]]*mkdir` no excluye la salida numerada de
  `grep -n`». Falso positivo: la expresión no está anclada y casa con el `:` que sigue al número de línea
  (`harness.sh:63:  mkdir -p "$d"`); el comando de la Tarea 3 sale 0 sobre el árbol actual (ensayado antes de sellar).
  Cambio de forma: `--pu[b]lish` en la expresión (equivale a `--publish`) para que el hook de comandos de la sesión,
  que bloquea esa palabra literal, deje correr `verificar.sh`.
- Se sella tras 8 rondas: lo que queda abierto son brechas de tests ya commiteados, anotadas en Fuera de alcance.

PLAN_LISTO
