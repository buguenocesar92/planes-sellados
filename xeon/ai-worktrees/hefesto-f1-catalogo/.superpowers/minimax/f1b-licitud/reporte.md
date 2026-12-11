# F1b — informe de construcción

Plan: `.superpowers/minimax/f1b-licitud/plan.md`. Rama: `feature/fabrica-f1-catalogo`.
Commits: `6bc023e` (tarea 1), `976461c` (tarea 2). Sin push ni PR (fuera de alcance).

## Qué se hizo

**Tarea 1 — `base_licitud` obligatoria y plan acorde** (`schemas/mvp/v1.schema.json`,
`schemas/mvp/fixtures/mvp.ejemplo.json`, `schemas/test/mvp.test.mjs`)

- `$defs.base_licitud`: `enum` con las seis bases de la Ley 21.719 (`consentimiento`,
  `contrato`, `obligacion_legal`, `interes_vital`, `interes_publico`, `interes_legitimo`)
  y `description` que dice que es la base del tratamiento y que `graduar` la copia a
  `graduacion.json`.
- `datos_personales.properties.base_licitud` → `$ref` a esa def.
- `datos_personales.allOf`: con `tiene=true` `base_licitud` es obligatoria; con
  `tiene=false` está prohibida (`"not": {"required": ["base_licitud"]}`). La regla
  previa de `tiene=false` (categorías vacías) queda intacta.
- Raíz: `allOf` con `if`/`then` — si `datos_personales.tiene` es `true`, `plan` no
  puede ser `basico`. La `description` de `plan` lo dice en el esquema.
- Fixture: `base_licitud: "contrato"` y `plan: "intermedio"`.
- Los seis tests de aceptación del plan, textual.

Sin patrón de diseño: el plan dice que no lo amerita y así quedó (un campo nuevo, una
regla condicional y sus tests).

**Tarea 2 — documentación** (`schemas/mvp/README.md`, `schemas/mvp/v1.schema.json`)

- README: la fila de «Quién lo lee» ahora nombra a la fábrica (carril F8) en vez de
  `hefesto desplegar --destino mvp`, con la frase explícita de que `hefesto desplegar`
  no lee este manifiesto y solo toma producción desde `graduacion.json`.
- README: fila nueva `datos_personales.base_licitud` (obligatoria con `tiene=true`,
  prohibida con `tiene=false`, los seis valores, la copia al graduar) y la regla del
  plan en la fila `plan`, `canal`.
- README: se corrigieron las otras dos menciones del mismo error (la etiqueta de la
  imagen y los secretos: ahora «quien despliega») y la lista de consumidores de la
  sección «Qué exige el esquema y qué exige el consumidor».
- Esquema: la `description` raíz dice lo mismo que el README (antes nombraba a
  `hefesto desplegar --destino mvp` como lector).

## Verificaciones (en `verificacion.txt`, con el código de salida real)

| Tarea | Comando | exit |
|---|---|---|
| 1 (rojo) | `cd schemas && node --test test/mvp.test.mjs` | 1 (fallaron 4 de los 6 tests nuevos) |
| 1 (verde) | `cd schemas && npm test` | 0 (137 tests) |
| 2 | `grep -q base_licitud schemas/mvp/README.md && ! grep -q -- '--destino mvp' schemas/mvp/README.md` | 0 |
| final | `cd schemas && npm test` | 0 (137 tests) |
| final | `red-team-fuzzer .` | 0 (0 ALTO, 0 MEDIO, 10 archivos analizados) |
| final | `universal-pattern-detector --with-semgrep .` | 0 (0 ALTO, 0 MEDIO, 0 BAJO) |

El detector de patrones no vio código: solo lee `.php .ts .js .jsx .tsx .py .go .rs`, y
esta tarea cambia `.json`, `.mjs` y `.md`. Para no dejar el escaneo vacío, el test se
escaneó como `.js` (copia en `/tmp`): 0 hallazgos. Semgrep local tampoco encontró nada.

## Pendiente para el arquitecto (no se tocó por alcance)

1. **La spec de la fábrica quedó con lo contrario de F8.** El plan cita
   `docs/superpowers/specs/2026-11-28-fabrica-mvp-design.md:4-6` como la decisión F8,
   pero en la rama esas líneas dicen que la decisión 4 (quién despliega en Coolify)
   «no se mencionó» y que queda la recomendación de «un solo `desplegar` con dos
   destinos». La decisión F8 como la entiende el plan (la fábrica despliega el MVP en
   Coolify) está registrada en el informe de auditoría
   (`~/Dev/reports/personal/hefesto-ciclo-mvp-produccion-huecos-20261129.md`, huecos 4 y
   13: «F8 sin fila ni alcance»), no en la spec. Se siguió al plan, pero la spec
   debería registrar F8.
2. **La spec y el esquema de graduación no conocen la base de licitud.**
   `schemas/graduacion/v1.schema.json` (rama `feature/graduar-g4`) declara
   `datos_personales.base_licitud` como texto libre, sin enum: el MVP ahora obliga a
   una de las seis bases y la graduación las acepta todas. Y el ejemplo de `mvp.json`
   de la spec (línea 132) es inválido con el esquema nuevo (sin `base_licitud`, con
   `plan: "basico"` y datos personales). Ambos quedan fuera del alcance de F1b
   (`schemas/catalogo-modulos/**`, el esquema de graduación y el código PHP).
3. **`$id` y versión siguen en v1**, como manda el plan: el cambio se publica en v1
   porque nadie consume el manifiesto todavía. Cuando lo consuma `scaffold mvp`, la
   incompatibilidad del campo nuevo obliga a subir de versión.
