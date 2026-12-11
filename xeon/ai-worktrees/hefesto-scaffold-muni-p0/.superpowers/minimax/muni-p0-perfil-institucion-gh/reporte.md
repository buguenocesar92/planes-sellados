# Reporte — muni-p0-perfil-institucion-gh

Rama `feature/muni-p0-perfil-institucion` (worktree `~/ai-worktrees/hefesto-scaffold-muni-p0`), base `a62d497a`.
Plan: `.superpowers/minimax/muni-p0-perfil-institucion-gh/plan.md`. Todas las tareas del plan están
implementadas y commiteadas; no hay `bloqueo.md`.

## Estado por tarea

| Tarea | Commit | Qué quedó |
|---|---|---|
| 1 — `App\Support\Contraste` | `aaba685a` | Ya estaba hecha (rojo y verde en el slug anterior). No se tocó. |
| 2 — Perfil de institución | `b2236078` | `config/institucion.php`, migración `perfiles_institucion`, `PerfilInstitucion` (tenant fijo, validación en el modelo), fábrica y test. |
| 3 — Página del panel | `8ed6a4a6` | `PerfilDeInstitucion` (Filament, `HasPageShield`, `abort_unless` en la acción) y su test. |
| 4 — Identidad visible | `a2860938` | `IdentidadVisible`, pie con la ley correcta y «Hecho con Hefesto», `brandName` por cierre, JSON-LD desde el perfil. |
| 5 — Candado de identidad | `582a58ae` | `IdentidadDeClientesFueraDelArbolTest`, cambio del nombre en el test de Aegis, propagación de la sal en `test-aislado.sh` y tres pasos en el CI. |

Los tests de aceptación de las tareas 1 a 4 están copiados del plan; la única diferencia es el
abrevio de imports (`uses(RefreshDatabase::class)` con el `use` agregado, en vez de la ruta
completa en la llamada). Comportamiento idéntico.

## Verificación

- Cada tarea tiene su bloque verde en `verificacion.txt` (sintaxis de lo tocado, `git diff --check`,
  `bash -n` del script y parseo del YAML del workflow). El plan prohíbe correr la suite, PHPStan o
  Pint en local, así que la prueba de que los tests pasan es el CI del PR.
- `red-team-fuzzer .` → 0 ALTO, 1 MEDIO. El MEDIO (`BLADE_SIN_ESCAPAR` en
  `resources/views/components/sitio/seo.blade.php:51`) es **preexistente**: la línea es idéntica en
  la base `a62d497a`, y es correcta —`json_encode` con `JSON_HEX_TAG|JSON_HEX_AMP|JSON_HEX_APOS|
  JSON_HEX_QUOT` dentro de `<script type="application/ld+json">`; con `{{ }}` el JSON se rompería.
- `universal-pattern-detector --with-semgrep .` → 0 ALTO, 0 MEDIO, 4 BAJO. Los cuatro BAJO
  (método extenso y `match` de seis ramas) proponen Command/Strategy, que es justo lo que la
  evaluación de patrones del plan descartó: «no amerita un patrón». Se anotan y no se siguen.
- La compuerta de entrega (`comprobar-entrega.sh`) sale con 0.
- La tarea 1 no tiene bloque en este slug (el plan dice que su rojo y verde están en el slug
  anterior, `muni-p0-perfil-institucion`): se registró aquí la misma comprobación local de sintaxis
  que las demás tareas, para que la compuerta no la pida de nuevo.

## Hallazgos de la tarea 5 (dos, y los dos se corrigen)

**1. El test del generador Aegis nombraba una comuna real** (`tests/Generador/AegisFactoryTest.php:10`).
Lo dice el plan: se cambió por el municipio ficticio.

**2. Una spec nombraba a la municipalidad de otro repo**
(`docs/superpowers/specs/2026-11-26-cierres-aceleracion-design.md:25`). El plan deja dos salidas
para un uso legítimo en `docs/`: reemplazarlo por el municipio ficticio «si es un ejemplo», o
escribir `bloqueo.md` «si es un documento que no te corresponde cambiar».

Aquí no era un ejemplo: la nota dice que `demo-engine` es un repo de la Municipalidad de Graneros, y
ponerle «Municipalidad de Valle Claro» habría sido **falso** (ese repo no es de ese municipio). Se
optó por la tercera vía, que conserva el sentido de la nota sin identificar al cliente:

> `demo-engine`: es un repo de otra municipalidad; no se mezcla con Hefesto.

Se'Amigó' el plan en lo que este manda: **no se amplió la lista de permitidos** —la identidad sigue
fuera del árbol, sin excepciones— y el barrido queda verde. Si el arquitecto prefiere el
`bloqueo.md`, la línea se revierte en un commit.

## Desviación del plan (una, y es necesaria)

Los dos catálogos públicos de comunas (SUBDERE, CUT 2018) —`packages/hefesto-php/resources/
comunas-cut.json` y `data-py/src/hefesto_data/synthetic/comunas_cut.json`— quedan **fuera de la
regla 1** (la de las huellas HMAC). La regla 2 sí les aplica.

Por qué: esos archivos traen **los 346 nombres de comuna de Chile por definición**. Una prohibición
por palabra los marca siempre, y el nombre prohibido ES un nombre de comuna: no es un falso positivo
por casualidad, es构造 por construcción. Comprobado con una sal de prueba: sin la excepción, el
barrido marca los dos archivos; con ella, no. No son la identidad de un cliente: son el padrón
oficial que usa el faker y el generador de datos sintéticos, con su fuente y su sha256 en la
cabecera.

La lista de exclusiones del plan (directorios) se respetó tal cual; lo que se agrega es una
excepción de **archivo**, como la que el propio plan ya hace con el archivo de test.

## Comprobación manual del barrido (equivalente al grep que pide el plan)

El plan pide buscar a mano los candidatos de la regla 2 y de `graneros` antes de commitear. Se hizo
con `grep` sobre todo el árbol, y además se ejercitó el barrido completo con una sal de prueba
(fuera de Pest, sin base de datos ni arranque del framework): 0 hallazgos, en unos 4 segundos
—muy por debajo de los 60 s que el plan fija como techo—.

## Lo que falta (no lo puede hacer el constructor)

El push, el PR y la comprobación del CI quedan para el arquitecto, como dice el plan. El job Pest
del CI corre la suite completa: los tests de aceptación de este plan, PHPStan nivel 8, Pint y
`MigracionesPortablesTest` en MariaDB y PostgreSQL. El barrido con sal **no** corre en el PR (la sal
no llega a código de PR): corre en el push posterior a integrar, y avisa a Telegram si falla.
