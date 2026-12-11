# F1 — catálogo de módulos v1 y esquema de `mvp.json` v1

Rama `feature/fabrica-f1-catalogo`. Tres tareas, tres commits:

| Commit | Qué |
|---|---|
| `ea8b2ab` | `schemas/catalogo-modulos/v1.schema.json`, `schemas/catalogo-modulos/v1.json`, `schemas/test/catalogo-modulos.test.mjs` |
| `4a52d3a` | `schemas/mvp/v1.schema.json`, `schemas/mvp/fixtures/mvp.ejemplo.json`, `schemas/test/mvp.test.mjs` |
| `a129a43` | `schemas/catalogo-modulos/README.md`, `schemas/mvp/README.md` |

Sin patrón de diseño: el plan dice que no lo amerita y no se introdujo ninguno.

## Decisiones que el plan dejó abiertas

1. **`datos_personales` de los módulos que el plan no nombró.** El plan lo fija
   solo para `arcop`, `pagos` y `requerimientos` (todos `true`). Para
   `login-mfa`, `notificaciones`, `reportes` y `sii` quedó `false`: son
   módulos que no tienen un tratamiento de datos personales propio, y el
   campo obliga a que quede escrito (no es opcional). Si el arquitecto prefiere
   `true` en `login-mfa` o `notificaciones` (MFA con correo y huella, y
   notificaciones a personas identificables), es un cambio de una línea en
   `schemas/catalogo-modulos/v1.json`.
2. **Versión de los módulos: `1.0.0` para los siete.** El plan no la fija por
   módulo; el ejemplo de la spec usa `1.0.0` para `arcop`, y el test de
   `mvp.json` exige que la versión del manifiesto sea la misma que la del
   catálogo.
3. **`reportes` usa `^3.1`**, que es la restricción de
   `barryvdh/laravel-dompdf` en el `composer.json` raíz (la que pide el plan).
4. **`env` de `requerimientos`**: las 12 variables `REQUERIMIENTOS_*` que
   documenta el README del módulo en la rama `feature/req-api`
   (`ANONIMIZADOR_TOKEN`, `ANONIMIZADOR_URL`, `COMPROBANTE_KEY`,
   `COMPROBANTE_KEYS_PREVIAS`, `COMPROBANTE_KID`, `GATEKEEPER_TOKEN`,
   `GATEKEEPER_URL`, `GITHUB_RAMA_BASE`, `GITHUB_REPOS`, `GITHUB_TOKEN`,
   `GITHUB_WEBHOOK_SECRET`, `MARCA`). La rama se pudo leer: no hizo falta
   dejar `env: []` ni anotarlo como pendiente.
5. **`$schema` en `mvp.json`**: el plan lo lista entre los campos «todos
   obligatorios salvo los marcados», así que es obligatorio y vale el `$id` del
   esquema (`urn:hefesto:schema:mvp:v1`), igual que en el catálogo. El
   fixture lo trae.
6. **`dominios_extra` es el único campo opcional** de `mvp.json`: es el único
   que el plan marca como tal.

## Lo que se agregó al plan, y por qué

- **La regla del runtime `ninguno` quedó en el esquema, no solo en el test.**
  El plan la describe (`ninguno` es solo para `planificado`) y su test la
  comprueba sobre los datos. JSON Schema la puede expresar, así que quedó
  expresada en los dos sentidos: un runtime `ninguno` obliga a `planificado`, y
  un módulo `planificado` obliga a `ninguno` en producción y en MVP.
- **Tres mutaciones más en el test del catálogo**, para cubrir esa regla:
  runtime `ninguno` en un módulo que no está planificado, `ninguno` solo en un
  lado, y módulo planificado con runtime real. Se escribieron primero y
  fallaron (la primera versión de la regla, con `properties` hermano en vez
  de `anyOf`, no disparaba).
- **Un test más en `mvp.test.mjs`**: los ids de módulo del ejemplo son únicos.
  JSON Schema no puede expresar «único por propiedad» (solo `uniqueItems`
  sobre el objeto entero), así que la regla queda en el test.
- **`uniqueItems: true`** en `dominios_extra`, `env_requeridas`, `modulos` y
  `e2e_aprobados`: son arreglos donde un duplicado exacto nunca es válido.

## Herramientas de escaneo: lo que sí y lo que no se pudo revisar

- `red-team-fuzzer .` revisó el diff completo (10 archivos): **0 ALTO, 0 MEDIO**.
- `universal-pattern-detector --with-semgrep .` informó **«0 archivos
  analizados»**: solo lee `.php`, `.ts`, `.js`, `.jsx`, `.tsx`, `.py`, `.go` y
  `.rs`, y este carril es `.json`, `.mjs` y `.md`. Para no dejar el código sin
  revisar, los dos `.mjs` se copiaron como `.js` en un directorio temporal y
  ahí el escáner sí los leyó (2 archivos): **0 ALTO, 0 MEDIO, 0 BAJO**. Los
  `.json` (los dos esquemas y los dos archivos de datos) quedan fuera del
  alcance de esa herramienta: los revisó a mano el test de contrato, que
  valida el ejemplo y rechaza nueve mutaciones del catálogo y trece de
  `mvp.json`.

## Fuera de alcance, respetado

No se tocó `schemas/core`, `schemas/statemachine`, `schemas/typespec` ni sus
tests; no se tocaron los workflows (`.github/workflows/esquemas-ui.yml` ya
corre `schemas/**`); no hay código PHP ni comandos del CLI (eso es F3); no hay
push ni PR.

## Verificaciones

Todas registradas con `verificar.sh` en `verificacion.txt`, con su código de
salida real:

| Tarea | Comando | Rojo |
|---|---|---|
| 1 | `cd schemas && npm ci && node --test test/catalogo-modulos.test.mjs` | sí (sin esquema) y sí (la regla de `ninguno` no disparaba) |
| 2 | `cd schemas && node --test test/mvp.test.mjs && npm test` | sí (sin esquema) |
| 3 | `cd schemas && npm test` | — |
| final | `red-team-fuzzer .` / `universal-pattern-detector --with-semgrep .` | — |

Suite completa del paquete `schemas`: **128 tests, 128 en verde**.

---

# Ronda de corrección (revisión 1)

La revisión pidió **CAMBIOS** en un punto: el plan exige que en `modulos` los
ids sean únicos, y el esquema no lo garantiza. `uniqueItems: true` sobre
objetos `{id, version}` solo rechaza entradas idénticas, así que
`[{"id":"login-mfa","version":"1.0.0"},{"id":"login-mfa","version":"2.0.0"}]`
pasaba la validación.

**El esquema no puede cambiar**: JSON Schema 2020-12 no exige unicidad por
clave (no hay forma de decir «cada `id` aparece una vez» sobre un arreglo de
objetos). La corrección es la que indicó la revisión: dejar la limitación
escrita, como ya está en el catálogo.

| Commit | Qué |
|---|---|
| `8cc8db4` | `schemas/mvp/v1.schema.json` (descripciones), `schemas/test/mvp.test.mjs` (contrato + dos tests) |
| `239f4ca` | `schemas/mvp/README.md` (sección nueva), `schemas/test/mvp.test.mjs` (test del README) |

## Qué se hizo

1. **`properties.modulos.description`** lleva ahora la frase que pedía la
   revisión: los `id` son únicos y cada uno existe en el catálogo con esa
   versión y sin estar `planificado`; JSON Schema no lo expresa y lo comprueban
   el test de contrato y el consumidor (`scaffold mvp`, `graduar`, `desplegar`).
2. **La `description` raíz** del esquema dice lo mismo, en el mismo tono que
   la del catálogo: aquí solo se expresa la forma de cada campo.
3. **`schemas/mvp/README.md`** tiene la sección «Qué exige el esquema y qué
   exige el consumidor», con las tres reglas que el esquema no valida y quién
   las comprueba. El párrafo de «cómo se agrega un módulo pedido» apunta a
   esa sección.
4. **El test de contrato** (`schemas/test/mvp.test.mjs`) dejó de mirar solo el
   fixture: la función `revisarModulos()` comprueba las tres reglas (ids
   únicos, existencia en el catálogo con la misma versión, nada `planificado`)
   y un test nuevo demuestra el hueco y su cierre: el esquema acepta el
   manifiesto con `login-mfa` dos veces, y el contrato lo rechaza.
5. **Dos tests de documentación**: uno exige que la descripción del esquema
   diga la limitación y el otro que el README tenga la sección con las tres
   reglas. Sin ellos, la corrección podía perderse en una edición futura sin
   que nada lo notara.

`uniqueItems: true` se dejó en `modulos`: sigue rechazando la entrada
idéntica repetida, que es un subconjunto de la regla que el esquema no
alcanza.

## Verificaciones de la ronda

| Tarea | Comando | Rojo |
|---|---|---|
| 2 | `cd schemas && node --test test/mvp.test.mjs` | sí (falta la nota en la descripción del esquema) |
| 3 | `cd schemas && node --test test/mvp.test.mjs` | sí (falta la sección del README) |
| 3 | `cd schemas && npm test` | — |
| final | `cd schemas && npm test` | — |
| final | `red-team-fuzzer .` | — |
| final | `universal-pattern-detector --with-semgrep .` | — |

Suite completa del paquete `schemas`: **131 tests, 131 en verde**. Los dos
`.mjs` del diff se copiaron como `.js` en un directorio temporal y se pasaron
al detector (`--todo`): **0 ALTO, 0 MEDIO, 0 BAJO**. Los `.json` y el `.md`
quedan fuera del alcance de esa herramienta: los valida el test de contrato.

