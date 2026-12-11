# venta-puestos — puestos-compuerta (compuerta de apertura, apertura solo por la API y topes de puestos)

Rama `feature/claude-puestos-y-compuerta-panel-20261108` · worktree
`~/Dev/muni/.worktrees/vp-puestos-compuerta-20261108` · base `d1bc665` · plan
`.superpowers/minimax/puestos-compuerta/plan.md` (sellado).

**Revisión del arquitecto: APROBADO** (Codex, ronda 9, salida 0; la ronda 6 había aprobado el
conjunto y las rondas 7 y 8 fueron correcciones). Sin push ni merge: el plan los deja fuera de
alcance.

## Qué quedó

| Tarea | Qué | Commit |
| --- | --- | --- |
| 1 | Reglas: el navegador no abre inscripciones (solo la API, con Admin), `topesRubro` con forma válida en la feria | `196dbfa` |
| 2 | Hora de Chile (`horaChile.js`), estado y validación de la ventana (`aperturaInscripciones.js`) y el cliente de la API (`aperturaCliente.js`) | `196dbfa` |
| 3 | «Programar inscripciones» en el panel: el interruptor se reemplaza por el componente, que solo cierra | `196dbfa` |
| 4 | Aviso tras guardar una feria que quedó incompleta, enlaces `?accion=` y faltantes en los formularios sin feria | `196dbfa` |
| 5 | `topePuestos.js`: 3 consecutivos del mismo sector y topes por rubro (puro y compartido) | `196dbfa` |
| 6 | La Function `registrarVenta` aplica los dos topes dentro de la transacción | `196dbfa` |
| 7 | Panel: los topes en `GestionPuestos` y el editor de topes por rubro en la feria | `196dbfa` |
| corrección | La paridad declarada en `sectores[]` sin matriz de precios aplica paso dos | `f5ce97a` |
| corrección | El GET de preparación afirma URL y método; «Cerrar ahora» nunca llama a `fetch` | `d1e0304`, `7d698ad` |
| corrección | El select de topes ofrece los rubros de la feria | `14a0a76` |
| corrección | La hora de Chile rechaza las fechas que no existen en el calendario | `da15b0c` |
| corrección | Con error, «Programar» deja de mandar otra inscripción | `8ba3fab` |
| corrección | La bitácora del cierre no copia el nombre de la feria | `7489cd3` |
| corrección | «Ya tiene N puestos» cuenta los puestos válidos y únicos | `d96dd57` |
| corrección | La edición con código conserva los topes por rubro de la feria | `afbc8ff` |

## Las tres rondas de corrección

1. **Revisión 3 — la hora.** `isoAChileLocal` usaba solo `Date.parse`, que normaliza el 30 de febrero
   («2026-02-30T00:00:00Z» salía como «2026-03-01T21:00») en vez de devolver «». Ahora un ISO 8601 con
   zona se valida contra el calendario antes de convertir, con la misma forma que acepta la API
   (`ConfiguracionFormulario::PATRON_FECHA`) y con la misma idea que su ida y vuelta. `estadoApertura`
   usa el mismo parseo.
2. **Revisión 4 — el botón que parecía pausado.** Tras un POST fallido, «Programar» quedaba con
   `aria-disabled="true"` pero la guarda de `programar()` no miraba el error: otro clic volvía a
   hacer el POST. La guarda ahora incluye `Boolean(error)`.
3. **Revisión 5 — la bitácora y la cuenta.** El log `inscripciones_cerradas` guardaba el nombre de la
   feria (el plan manda registrar solo códigos e ids): ahora la descripción es «Inscripciones
   cerradas» y los detalles son `{ feriaId }`. Y `yaTiene` se restaba con la cantidad bruta de los
   puestos nuevos, así que con un puesto repetido contaba mal: ahora cuenta los puestos válidos y
   únicos que el inscrito ya tiene.

## Verificación (en `verificacion.txt`, tareas 1 a 7 y `final`)

- Suite unitaria de la app: **3754 en verde** (335 archivos), 1 saltada.
- Las tres zonas horarias del navegador (Santiago, UTC, Tokio, Nueva York) con el mismo resultado.
- Funciones: unitarios **272 en verde** (20 archivos) e integración **37 en verde** (2 archivos, con
  el emulador de auth, firestore y functions).
- `copiarCompartido --verificar`: el código compartido con las funciones coincide byte a byte.
- Build: `astro build` en verde (11 páginas).
- `red-team-fuzzer`: 0 ALTO / 0 MEDIO. `universal-pattern-detector --with-semgrep`: 0 ALTO / 0 MEDIO,
  52 BAJOS (la línea base heredada, sin hallazgos nuevos).
- Rojo antes de cada arreglo: con el código previo, la fecha inexistente pasaba, el segundo clic
  volvía a la API, la bitácora llevaba el nombre de la feria, la cuenta de puestos salía mal y la
  rama de edición con código no cargaba los topes por rubro.
- Suite de reglas: 71 archivos, 1003 pruebas en verde (última ronda, con el emulador).

## Última corrección (revisión 8)

La rama que abre el editor de la feria tras el código de autorización del admin no cargaba los topes
por rubro de forma explícita: dependía del despliegue del objeto (`...feria`), y si el campo no
venía, el guardado los sobrescribía con una lista vacía. Ahora carga
`topesRubro: Array.isArray(feria.topesRubro) ? feria.topesRubro : []`, igual que la edición directa,
con un test que abre el panel como `admin`, autoriza la edición y comprueba que los topes siguen en
el formulario y en la carga que se guarda (`afbc8ff`).

## Notas

- La API (rama `api-compuerta-apertura-20261108` de `ferias-api-graneros`) y el sitio
  (`web-graneros`) quedan fuera de alcance: este plan solo construye el panel que las consume.
- Fuera de alcance según el plan: las correcciones con código que cambian el RUT de un puesto
  vendido, la validación de los topes en las reglas para el modo cliente, y el copiado de
  `topesRubro` al duplicar una feria.
- La rama queda lista para que César decida el merge y el despliegue.
