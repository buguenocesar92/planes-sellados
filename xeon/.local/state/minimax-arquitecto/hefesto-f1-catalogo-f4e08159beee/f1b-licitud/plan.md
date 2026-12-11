# F1b: `mvp.json` declara la base de licitud y no admite plan básico con datos personales

Pedido de dev-09 (graduar) el 29-nov y auditoría del ciclo MVP → producción
(`~/Dev/reports/personal/hefesto-ciclo-mvp-produccion-huecos-20261129.md`).

## Diagnóstico

- `schemas/mvp/v1.schema.json:180-200`: `$defs.datos_personales` tiene `additionalProperties: false` y solo `tiene`
  y `categorias`. No existe `base_licitud`, y graduar lo exige para cada actividad con datos personales
  (`hefesto-graduar-g4/generador/Graduar/DocumentoDeGraduacion.php:220-222`; `schemas/graduacion/v1.schema.json:126`).
- `schemas/mvp/fixtures/mvp.ejemplo.json:37-41`: el ejemplo trae `datos_personales.tiene=true` y `plan: "basico"`,
  y desplegar rechaza esa combinación (plan básico sin respaldo cifrado de datos personales).
- `schemas/mvp/v1.schema.json:69`: `plan` es un enum `basico|intermedio|premium` sin relación con `datos_personales`.
- `schemas/mvp/v1.schema.json:143-155`: `puertos.health` ya es `{puerto, ruta}`, así que no se toca.
- `schemas/mvp/README.md:24` dice que `hefesto desplegar <cliente> --destino mvp` lee el manifiesto. Por la
  decisión F8 de la spec de la fábrica (`docs/superpowers/specs/2026-11-28-fabrica-mvp-design.md:4-6`), el MVP en
  Coolify lo despliega la fábrica y `desplegar` solo toma producción.
- Tests: `schemas/test/mvp.test.mjs` (Ajv2020 strict, mutaciones que deben fallar). Se corren con
  `cd schemas && npm test` (`schemas/package.json:6`).

## Patrones de diseño (Refactoring Guru)
- ¿La solución amerita un patrón de diseño? **No.** Es un campo nuevo de un JSON Schema, una regla condicional y
  sus tests. Regla de conveniencia: un patrón solo conviene cuando hay comportamiento que variar, y aquí no lo hay.

## Tarea 1: `base_licitud` obligatoria con datos personales y plan acorde

Cambios en `schemas/mvp/v1.schema.json`:
- `$defs.datos_personales.properties.base_licitud`: `enum` con `consentimiento`, `contrato`, `obligacion_legal`,
  `interes_vital`, `interes_publico` e `interes_legitimo` (bases de la Ley 21.719). Va con una `description` que
  diga que es la base de licitud del tratamiento y que graduar la copia a `graduacion.json`.
- Cuando `tiene` es `true`, `base_licitud` es obligatoria. Agregarlo al `if/then` existente o como un `if/then`
  nuevo dentro de `allOf`, sin romper la regla actual de `tiene=false`.
- Cuando `tiene` es `false`, `base_licitud` está prohibida (`"not": {"required": ["base_licitud"]}`).
- En la raíz: si `datos_personales.tiene` es `true`, `plan` no puede ser `basico` (`if/then` en la raíz, dentro de
  `allOf` si ya hay otro).

Fixture `schemas/mvp/fixtures/mvp.ejemplo.json`: `"base_licitud": "contrato"` dentro de `datos_personales` y
`"plan": "intermedio"`.

Tests de aceptación, que se agregan al final de `schemas/test/mvp.test.mjs` y usan los helpers existentes
`ejemplo()` y `validar`:

```js
test("con datos personales, base_licitud es obligatoria", () => {
  const m = ejemplo();
  delete m.datos_personales.base_licitud;
  assert.equal(validar(m), false);
});

test("base_licitud solo admite las bases de la Ley 21.719", () => {
  for (const base of ["consentimiento", "contrato", "obligacion_legal", "interes_vital", "interes_publico", "interes_legitimo"]) {
    const m = ejemplo();
    m.datos_personales.base_licitud = base;
    assert.equal(validar(m), true, `${base}: ${JSON.stringify(validar.errors)}`);
  }
  for (const base of ["", "Contrato", "porque si", "legitimo"]) {
    const m = ejemplo();
    m.datos_personales.base_licitud = base;
    assert.equal(validar(m), false, base);
  }
});

test("sin datos personales, base_licitud no va", () => {
  const m = ejemplo();
  m.datos_personales = { tiene: false, categorias: [], base_licitud: "contrato" };
  assert.equal(validar(m), false);
  m.datos_personales = { tiene: false, categorias: [] };
  assert.equal(validar(m), true, JSON.stringify(validar.errors));
});

test("plan básico con datos personales se rechaza", () => {
  const m = ejemplo();
  m.plan = "basico";
  assert.equal(validar(m), false);
  m.plan = "premium";
  assert.equal(validar(m), true, JSON.stringify(validar.errors));
});

test("plan básico sin datos personales se acepta", () => {
  const m = ejemplo();
  m.datos_personales = { tiene: false, categorias: [] };
  m.plan = "basico";
  assert.equal(validar(m), true, JSON.stringify(validar.errors));
});

test("el ejemplo declara contrato y plan intermedio", () => {
  const m = ejemplo();
  assert.equal(m.datos_personales.base_licitud, "contrato");
  assert.equal(m.plan, "intermedio");
});
```

Si la forma exacta de `datos_personales` con `tiene=false` que el esquema actual acepta no es
`{tiene:false, categorias:[]}`, ajustar SOLO ese literal en el test a la forma válida actual y explicarlo en el
commit. Nunca debilitar una aserción.

Verificación roja (antes de tocar el esquema): `cd schemas && node --test test/mvp.test.mjs`
Verificación verde: `cd schemas && npm test`

## Tarea 2: documentación

`schemas/mvp/README.md`:
- En la tabla de campos, una fila para `datos_personales.base_licitud`: obligatoria si `tiene=true`, cuáles son los
  valores y que la copia graduar. También la regla de que `plan: basico` no admite datos personales.
- La línea 24: quien lee el manifiesto para el MVP es `scaffold mvp` (F8, despliegue en Coolify), no
  `hefesto desplegar --destino mvp`. `hefesto desplegar` solo toma producción, a partir de `graduacion.json`.

Verificación: `grep -q base_licitud schemas/mvp/README.md && ! grep -q -- '--destino mvp' schemas/mvp/README.md`

Verificación final (con `verificar.sh … final`):
- `cd schemas && npm test`
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`

## Archivos permitidos

- `schemas/mvp/v1.schema.json`
- `schemas/mvp/fixtures/mvp.ejemplo.json`
- `schemas/test/mvp.test.mjs`
- `schemas/mvp/README.md`

## Fuera de alcance

- El campo `demo` / `demo-manifiesto.json` (espera el acuerdo con graduar).
- `schemas/catalogo-modulos/**`, el esquema de graduación y cualquier código PHP.
- `$id` y versión del esquema: el cambio se publica como v1, porque nadie lo consume todavía.
- Push o PR.

PLAN_LISTO
