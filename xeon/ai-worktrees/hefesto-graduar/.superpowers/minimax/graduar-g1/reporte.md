# Informe — `graduar-g1`, ronda de corrección (revision-1)

Worktree `~/ai-worktrees/hefesto-graduar` · rama `feature/graduar` · sin push.

La revisión pidió CAMBIOS en seis puntos. Los seis están resueltos, cada uno con su
test primero (rojo registrado) y su commit local.

## Qué se corrigió

| # | Hallazgo | Arreglo | Tarea |
|---|---|---|---|
| 1 | Un MVP podía incluir `graduacion/`, `.gitignore` o los `*.tmp` como enlaces simbólicos y escribir fuera del repo. | `EscrituraSegura` (escritura atómica con temporal **único y exclusivo**: `fopen(..., 'x')` = `O_CREAT\|O_EXCL`) y `Caminos` (se niegan los enlaces; el directorio real tiene que seguir dentro del MVP). | 4 |
| 2 | El estado no estaba ligado al origen, al motor ni al modo: una verificación se reutilizaba en el corte y postgres en mariadb. | `IdentidadDeGraduacion` (huella del MVP validado + motor + modo). El estado la guarda y, al cargar uno de otra graduación, lo que había hecho deja de contar. | 5 |
| 3 | La ruta del E2E se comprobaba sólo de forma léxica: un enlace a un archivo externo pasaba y `hash_file` leía el de afuera. | Se comparan los caminos ya resueltos con el de la raíz (`Caminos::dentroDe`). | 6 |
| 4 | El documento no copiaba `puertos`, que el contrato aprobado exige. | `DocumentoDeGraduacion` los copia del `mvp.json` (la salud con su puerto y su ruta, que el contrato lleva por separado). | 7 |
| 5 | Los nombres de las fases no se validaban: dos del mismo nombre hacían que la segunda se considerara terminada sin correr. | `CorredorDeFases` valida la lista al construirse (slug `[a-z0-9-]+` y único) y lanza `ErrorDeGraduacion` antes de tocar el estado. | 8 |
| 6 | El schema no era equivalente al validador PHP: exigía siempre las claves de un aprobado y admitía un rechazo sin `motivo`; el commit del origen no era obligatorio ni tenía que ser sha. | El schema modela los dos estados con ramas `if/then`: el rechazado exige su motivo y nada más, el aprobado exige todo y su commit de origen como sha de 40 hex. | 9 |

## Desviaciones del plan (con motivo)

1. **`EstadoDeGraduacion::cargar` exige la identidad.** El plan fijaba
   `cargar(string $dirGraduacion): self`; el hallazgo 2 exige que el estado esté
   atado a la graduación, y una identidad opcional se olvidaría. Ahora es
   `cargar(string $dirGraduacion, IdentidadDeGraduacion $identidad): self`.
   Los carriles G2-G4 que lo llamen tienen que pasar la identidad.

2. **El ejemplo del documento se mudó** de
   `tests/Generador/fixtures/graduacion/valido.json` a
   `schemas/graduacion/ejemplo-aprobado.json`. Lo leen dos suites: la de PHP y
   la de Node (que valida el schema con ajv). `schemas/` viaja al proyecto
   generado; `tests/Generador` no —con el ejemplo en los fixtures, el test de
   Node fallaría en todo sistema generado.

3. **El `required` de primer nivel del schema ya no son las claves de un
   aprobado.** El plan pedía que coincidieran; con el schema modelando los dos
   estados, el `required` de primer nivel son las claves que pide cualquier
   documento (`version`, `entidad`, `estado`) y cada estado tiene su rama con
   las suyas. La paridad se comprueba en `GraduacionJsonTest`: el `required` de
   la rama de cada estado tiene que ser el del validador PHP.

4. **Clases nuevas**: `EscrituraSegura` (la escritura atómica), `Caminos` (las
   reglas de los caminos: enlaces y pertenencia) e `IdentidadDeGraduacion` (la
   atadura del estado). El patrón que pide el plan —Command, con `Paso`— se
   mantiene: no se cambió ninguna interfaz de fase.

## Verificación

Todo con `verificar.sh graduar-g1 <tarea> '<comando>'`; el código de salida real
queda en `verificacion.txt`.

| Tarea | Rojo | Verde |
|---|---|---|
| 4 (enlaces) | `pest EscrituraSeguraTest ComandoGraduarTest` → 7 fallos | mismos → 0 |
| 5 (identidad) | `pest EstadoDeGraduacionTest ComandoGraduarTest` → 11 fallos | `pest tests/Generador/Graduar` → 0 |
| 6 (realpath) | `pest OrigenMvpTest CaminosTest` (con el arreglo revertido) → 1 fallo | `pest tests/Generador/Graduar` → 0 |
| 7 (puertos) | `pest ComandoGraduarTest` → 1 fallo | `pest tests/Generador/Graduar` → 0 |
| 8 (nombres) | `pest CorredorDeFasesTest ComandoGraduarTest` → 7 fallos | `pest tests/Generador/Graduar` → 0 |
| 9 (schema) | `node --test schemas/test/graduacion.test.mjs` (con el schema viejo) → 3 fallos | el mismo → 14/14 |
| final | — | `pest tests/Generador` + `node --test schemas/test/*.test.mjs` + `phpstan` + `pint --test` → 0 |

Escáneres (salida 1 = hallazgo alto; ninguno):

- `red-team-fuzzer .` → 0 ALTO, 0 MEDIO.
- `universal-pattern-detector --with-semgrep .` → 0 ALTO, 0 MEDIO, 3 BAJO.

## Lo que queda anotado

- **`ValidadorDeGraduacion` sigue con 390 líneas** (BAJO del escáner: clase
  masiva). Viene de la ronda anterior (`1670ec8`, que lo sacó de
  `GraduacionJson` justamente por grande). Dividirlo otra vez es un refactor
  que esta revisión no pide: queda anotado, no seguido.
- **Un test `risky` en `CiDelNucleoTest`** ("cada excepción del conmutador
  nombra un job que existe"): es pre-existente —`JOBS_SOLO_EN_GITHUB` está
  vacío, así que el bucle no hace ninguna aserción— y no tiene que ver con esta
  ronda.
- **Los warnings del dotenv** en la salida de Pest son del entorno: este
  worktree no tiene `.env` y el `.env.example` no alcanza (no se puede crear
  por las protecciones del arnés). No afectan al código de salida.

## Commits

```
09ac4ea refactor(graduar): el comando y el estado se parten en métodos chicos
d52a396 fix(graduar): el schema modela los dos estados del contrato
c8b9921 fix(graduar): los nombres de las fases se validan antes de tocar el estado
567b562 fix(graduar): el documento lleva los puertos del MVP
d3ce0c4 fix(graduar): el recorrido aprobado tiene que estar de verdad en el MVP
ed41ab7 fix(graduar): el estado se ata a la graduación que lo hizo
68e2d53 fix(graduar): no escribir a través de enlaces simbólicos
```

Sin push: la revisión del arquitecto va primero.
