# venta-puestos — inscritos-xlsx

**Fecha:** 2026-11-22
**Rama:** `feature/claude-inscritos-xlsx-20261122`
**Estado:** APROBADO (revisión del arquitecto, `revision-1.md`)

## Qué se hizo

Botón «Exportar Excel» en *Exportar inscritos*: un XLSX con las mismas columnas que el CSV y el PDF,
pero ordenado por N.º de atención (primero los que tienen cita, por fecha y luego por número de
atención ascendente; las demás quedan al final, en su orden original) y con filtro en todas las
columnas. El encabezado queda inmovilizado y el N.º de atención se escribe como número, para que el
filtro y el orden de Excel sean numéricos.

Lo ven los mismos roles que el CSV y el PDF (devs y admin); el contacto sigue siendo solo del
administrador con permiso. El CSV y el PDF no cambian de orden.

## Cómo se hizo

- `app/src/lib/inscritosXlsx.js`: generador puro de XLSX (ZIP OOXML con fflate 0.8.3, MIT, sin
  dependencias). Seis partes: `[Content_Types].xml`, `_rels/.rels`, `xl/workbook.xml`,
  `xl/_rels/workbook.xml.rels`, `xl/styles.xml` y `xl/worksheets/sheet1.xml`. Los textos pasan por
  escape de XML (quita caracteres prohibidos y medios caracteres sueltos) y **nunca son fórmulas**:
  un texto que empieza con `=`, `+`, `-` o `@` queda literal, así que no hay inyección de fórmulas
  al abrir el archivo.
- `app/src/lib/exportarInscritos.js`: `FORMATOS` con `xlsx`, el texto del botón y
  `ordenarPorAtencion` (estable ante empates, no muta la lista).
- `app/src/components/Inscritos.jsx`: la rama `xlsx` en `exportar()` y el tercer botón, con los
  mismos `aria-disabled` y `aria-describedby` que CSV y PDF. Sin hooks nuevos ni reordenados.

## Verificación

- Tests nuevos: `inscritosXlsx.test.js` (9), `exportarInscritosXlsx.test.js` (5),
  `inscritosExportarExcel.test.js` (3).
- Suite unitaria completa en verde: 5740 tests (515 archivos).
- `npm --prefix app run build` en verde.
- `red-team-fuzzer .`: 0 ALTO, 0 MEDIO. `universal-pattern-detector --with-semgrep .`: 0 ALTO,
  0 MEDIO, 15 BAJO (todos preexistentes: archivos grandes y métodos extensos ya conocidos).
- El XLSX generado se abrió con un lector OOXML real: hoja «Inscritos», autofiltro `A1:D4`,
  encabezado inmovilizado en `A2`, el N.º de atención como número y los textos literales.

## Desvío

`app/tests/unit/exportarInscritos.test.js`: el caso de formato desconocido usaba `{ formato: "xlsx" }`
como ejemplo y pasó a `{ formato: "doc" }`. El plan solo autorizaba cambiar la aserción de
`FORMATOS`, pero con `xlsx` como formato válido ese caso ya no podía rechazarlo; el test sigue
cubriendo lo mismo (un formato desconocido).

## Pendiente / a considerar

- El ícono de la bitácora para `inscritos_exportados` sigue siendo «CSV» (`estiloTipoEvento.js`),
  aunque ahora la exportación puede ser en XLSX. Es cosmético y quedó fuera del alcance del plan.
- No hubo push ni PR: el plan no los pedía. La rama queda local y commiteada.
