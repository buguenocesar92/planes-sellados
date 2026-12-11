# Manuales de Seguridad Pública de Graneros — entrega del 5 de diciembre de 2026

Carpeta de entrega: `~/Dev/muni/manuales-seguridad-graneros/` (no es un repositorio git).
Edición: **diciembre de 2026** (la anterior era de septiembre de 2026).

---

## 1. Qué se entregó

### 1.1 El manual nuevo (documento único, 13 capítulos)

| Qué | Dónde | Estado |
|---|---|---|
| Texto final con las imágenes puestas | `fuente/manual-completo-del-sistema.md` | 79,3 KB · 119 marcadores de imagen |
| Capturas | `img/manual/captura-*.webp` | 108 archivos |
| Variantes (tema oscuro, teléfono, etc.) | `img/manual/variantes/*.webp` | 13 archivos (solo se usa `captura-25-formulario.webp`) |
| PDF oficial | `pdf/8-Manual-completo-del-sistema.pdf` | 123 páginas · 42,7 MB · v1.3 |

Origen: `~/Dev/reports/muni/seguridad-manual/manual-seguridad-graneros-v4.md` (texto final) más las capturas de
`~/Dev/reports/muni/seguridad-manual/img/`.

**Rutas ajustadas**: en la carpeta de entrega el `.md` vive en `fuente/` y las capturas en `img/manual/`, así que
las 119 referencias pasaron de `img/captura-N.webp` a `../img/manual/captura-N.webp` (y la de la variante, a
`../img/manual/variantes/…`). Comprobado: queda **0** referencias a `img/` sin el `../` y **119** a `../img/manual/`.

**El PDF se regeneró, no se copió.** El PDF que ya existía (`manual-seguridad-graneros-v1.2.pdf`, 119 páginas)
tenía dos problemas:

1. La nota de apertura decía, textualmente, que «las imágenes todavía no están insertadas» y que cada captura
   tenía un marcador `[CAPTURA: …]`. Es falso en el documento impreso (las imágenes están las 118) y estaba
   en la página 5. Se corrigió a: «**Estado de este manual.** Las capturas de pantalla ya están insertadas. Los
   datos que el manual no pudo confirmar llevan la marca `[POR CONFIRMAR: …]`». Es el único cambio de texto.
2.Le faltaban las tres capturas del instalador (1, 2 y 3), que se tomaron a las 08:48 de hoy (otra sesión
   las tomó contra el repo `dispositivos-graneros`, que es el sistema que sirve la página `/instalar`).
   Regenerando, el PDF sale con 110 figuras en vez de 107 y con 123 páginas en vez de 119.

Comando usado (el de la skill `informe-graneros`):

```bash
~/.local/bin/informe-graneros fuente/manual-completo-del-sistema.md \
  -o pdf/8-Manual-completo-del-sistema.pdf \
  --subtitulo "Manual de usuario: instalación, ingreso, roles y flujos" \
  --linea "Dirección de Seguridad Pública · Manual de usuario" \
  --clasificacion "Uso interno" --version "1.3" --fecha "2026-12-05"
```

Revisado a ojo: portada (escudo, título, versión 1.3, fecha 5 de diciembre de 2026, «Uso interno») y una
página interior con figura.

### 1.2 `LEEME.md`

Nuevo, en la raíz de la carpeta: qué hay, qué edición es, cómo se regenera cada cosa, qué cambió respecto de
septiembre, qué falta y qué ajustes se hicieron en la cadena.

---

## 2. Qué se regeneró: los 7 manuales por rol

Los manuales por rol del repo se actualizaron hoy (PR #424, merge `2ed06cd9`), así que los siete PDF se
regeneraron con la misma cadena de siempre (`preparar.py` → `generar-pdf.mjs`).

| PDF | Páginas | Tamaño | Fecha |
|---|---|---|---|
| `1-Manual-del-vecino.pdf` | 36 | 11,0 MB | 05-12 08:48 |
| `2-Manual-del-afectado.pdf` | 9 | 1,1 MB | 05-12 08:48 |
| `3-Manual-del-operador.pdf` | 39 | 15,4 MB | 05-12 08:49 |
| `4-Manual-del-supervisor.pdf` | 24 | 9,6 MB | 05-12 08:49 |
| `5-Manual-del-patrullero.pdf` | 45 | 17,7 MB | 05-12 08:49 |
| `6-Manual-de-jefatura.pdf` | 30 | 9,2 MB | 05-12 08:49 |
| `7-Manual-del-administrador.pdf` | 31 | 6,3 MB | 05-12 08:49 |
| `8-Manual-completo-del-sistema.pdf` | 123 | 42,7 MB | 05-12 08:51 |

Los siete llevan **«Edición: Diciembre 2026»** en la portada (constante `EDICION` de `generar-pdf.mjs`), índice
con números de página verificado y todas sus capturas incrustadas (revísado con `pdfimages -list`: 29, 5, 33, 24,
50, 31 y 26 imágenes, que son las 27/3/31/21/48/29/24 del `.md` más el escudo de portada y el del encabezado).
El documento 8 no lleva esa línea porque usa otra portada (la de `informe-graneros`: escudo, versión 1.3 y
fecha 5 de diciembre de 2026).

### 2.1 Insumo actualizado

- `roles/*.md` → copiados de `origin/develop:docs/manual/roles/` (`git show`), que es el estado del repo hoy.
- `img/roles/**/*.webp` → copiados de `origin/develop:docs/manual/img/roles/`: **171 capturas en WebP**, todas
  las que el repo tiene (verificado: 171 referenciadas = 171 existentes, cero faltantes, cero huérfanas).
  El repo regeneró sus capturas y las pasó de PNG a WebP (commit `adcf9735`), con otra resolución.
- **Las 137 capturas PNG de la edición de septiembre se borraron**: eran las de la edición anterior, con otro
  contenido, y las nuevas los reemplazan una por una. La carpeta pasó de 43 MB a 13 MB.
- `fuente/usuarios/*.md` → regenerados con `preparar.py`.

---

## 3. Verificación

### 3.1 Texto legal (lo pedido: la redacción nueva de la Ley 21.719)

Fórmula buscada: «el sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027».

| PDF | Qué se encontró (con `pdftotext`) |
|---|---|
| `1-Manual-del-vecino.pdf` | «Hoy rige la Ley 19.628. La Ley 21.719 entra en vigencia el 15 de octubre de 2027.» (bloque de la sección 4) y «se tratan conforme a la Ley 19.628, solo para el aviso que los pide» (el pie del sitio) |
| `2-Manual-del-afectado.pdf` | «Hoy rige la Ley 19.628. La Ley 21.719 entra en vigencia el 15 de octubre de 2027.» |
| `3-Manual-del-operador.pdf` | ídem |
| `4-Manual-del-supervisor.pdf` | ídem |
| `5-Manual-del-patrullero.pdf` | ídem |
| `6-Manual-de-jefatura.pdf` | ídem |
| `7-Manual-del-administrador.pdf` | «hoy rige la Ley 19.628; **el sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027**» (fórmula exacta) y el bloque «Hoy rige la Ley 19.628…» |
| `8-Manual-completo-del-sistema.pdf` | «El sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027. Hoy rige la Ley 19.628.» |

En los ocho PDFs: **0 apariciones** del texto viejo como afirmación de base legal. En el manual completo
aparece una vez la frase vieja, pero citada para explicar que el pie del sitio cambió (§3.6 del manual).

### 3.2 El flujo real de la consulta por código

`1-Manual-del-vecino.pdf`: el índice trae «2.6 Consultar en qué va tu aviso (código de seguimiento)» y el texto
dice «Tu «llave» es el **código de seguimiento** que te dan al denunciar» (antes: folio + RUT). «código de
seguimiento» aparece 18 veces en el PDF del vecino. El número de teléfono propio cambió de 1402 a **1511**
(4 menciones en el PDF del vecino, 27 en el manual completo).

### 3.3 Integridad de la cadena

- `preparar.py` terminó con **código 0** y sus controles internos (que prohíben «Defecto conocido», «Hallazgo»,
  «imagen pendiente», «catálogo funcional», `.md)», «video», etc.) pasaron en los siete roles.
- Se comparó, sección por sección, el origen (`roles/`) contra la salida (`fuente/usuarios/`): **no falta
  ninguna sección** salvo las dos que el script quita a propósito (el «Índice» escrito a mano y «Referencias»).
  Esto importa: una expresión regular mal acotada podría haberse comido media sección (pasó, ver 4.4).
- `generar-pdf.mjs` valida que el índice no se mueva entre la primera y la segunda pasada; no saltó.

---

## 4. Ajustes que hubo que hacer en la cadena (y por qué)

El repo se movió de `~/Dev/seguridad-graneros` a `~/Dev/muni/seguridad-graneros`, y los manuales cambiaron.
`preparar.py` fallaba cinco veces seguidas. **No se forzó nada**: cada pasaje se identificó, se buscó su
equivalente en el texto vigente y recién ahí se ajustó el script.

### 4.1 `generar-pdf.mjs`

| Cambio | Por qué |
|---|---|
| `createRequire('/home/cesar/Dev/muni/seguridad-graneros/e2e/package.json')` | El repo se movió: la ruta vieja (`~/Dev/seguridad-graneros`) ya no tiene el código, solo los directorios de infraestructura local (`docker/` y `osrm/`) |
| Escudo: `/home/cesar/Dev/muni/seguridad-graneros/public/vendor/muni-ui/logo-graneros.png` | idem |
| `EDICION`: «Septiembre 2026» → «Diciembre 2026» | La edición que se imprime |
| Nueva función `dimensiones(buf)`: lee el tamaño de la cabecera en **PNG y en WebP** | El script leía solo la cabecera IHDR del PNG. Con las capturas ahora en WebP, `readUInt32BE(20)` leía basura y la columna angosta de las capturas de teléfono se decidía al azar. La función se validó contra `identify` en las **171** imágenes: 0 diferencias |

### 4.2 `preparar.py`

| Pasaje que faltaba | Qué dice ahora el texto vigente | Ajuste |
|---|---|---|
| Enlace a `[Puesta en marcha de un teléfono de patrulla](puesta-en-marcha-telefono.md)` (administrador) | Sigue igual | El patrón de enlaces era `\w+`, que no acepta guiones: se cambió a `[\w-]+` |
| `« (hallazgo del mapa funcional). Los resueltos` (jefatura) | El pasaje se reescribió en `f14d6006` (30-sep): ahora dice «Los incidentes resueltos desde la sala… no piden desenlace…» | Reemplazo tolerante (avisa, no corta) |
| `### 2.13 Resolver un incidente desde la sala — y el defecto conocido` y su bloque «Defecto conocido» (operador) | El texto vigente ya explica de forma nativa cuándo aparece «Resolver…» y ya no dice «defecto conocido» | El bloque completo solo se aplica si el título antiguo reaparece; si no, no se duplica la explicación |
| «vuelve a mostrar para completarlo. Mientras se corrige: **cierra»» y el mensaje «N tramos guardados…» (patrullero) | Ya no existen: el repo los reescribió | Reemplazos tolerantes; el bloque «Defecto conocido: el mensaje «1 tramos guardados»» también |
| `«Resolver…» solo funciona con el incidente «En sitio», aunque la sala muestre el botón antes (defecto conocido).»` (supervisor) | Ya no existe: el texto vigente dice «solo aparece con el incidente «En sitio»» | Reemplazo tolerante |
| «El mapa vive solo en la sala…» / «Filament Shield» | El repo los movió: «Roles» ahora está dentro de «Administración» | Ninguno: el texto del repo ya está bien |

Se agregaron dos ayudas tolerantes al script: `cambiar()` (reemplazo que avisa por pantalla en vez de cortar) y
`quitar_bloque_si_esta()`. Se eligieron porque el script existe justamente para avisar cuando el texto del repo
se movió: cortar la corrida a la primera diferencia esconde el resto.

### 4.3 Un ajuste que avoided un error grave

El reemplazo del supervisor era una expresión regular con `re.S`:
`\*\*Cuándo cancelar y no «resolver».\*\* La sala muestra.*?\)\)\.\n`. Con el texto de septiembre terminaba en la
línea siguiente y funcionaba. **Con el texto vigente se comía desde la sección 2.2 hasta la línea 324** (unos
240 renglones, media sección), porque en el texto nuevo no hay ningún `)).` hasta mucho después. Se cambió a
reemplazo literal del pasaje antiguo. Se comprobó después, sección por sección, que no falta nada en la salida.

### 4.4 Qué no se tocó

- `~/Dev/muni/seguridad-graneros` (repo): **no se modificó nada**. Solo se leyió (`git show`, `git archive`).
- `~/Dev/muni/dispositivos-graneros`: tampoco.
- `~/Dev/reports/muni/seguridad-manual/`: solo se leyó y se copiaron las imágenes. (Ojo: otra sesión está
  trabajando ahí; a las 08:48 agrejó las capturas 1, 2 y 3 y un `capturas-instalador-5dic.md`.)

---

## 5. Bloqueos y pendientes

### 5.1 Faltan 9 capturas del manual completo

El PDF 8 las omite (el generador avisa: «9 imagen(es) no encontradas»):

| Capturas | Qué son | Por qué no están |
|---|---|---|
| 4 y 5 | Instalador de Android y el paso que sigue | Son del sistema `dispositivos-graneros`; falta tomar las dos últimas |
| 66 a 71 y 75 | Telefonía 1511: franja «Sonando», columna de llamadas, «Registrar desde esta llamada», modo laboratorio | La release 3 de telefonía **no está publicada** (sus ramas no son ancestro de `develop`) |

Las 72, 73 y 74 (transcripción en vivo) no se toman a propósito: la función está apagada y el manual la omite.

Las capturas 1, 2 y 3 **sí están** (las tomó otra sesión hoy a las 08:48). La lista de pendientes que trae la
carpeta de origen dice «1 a 5», pero a la hora de armar la entrega ya solo faltaban 4 y 5.

### 5.2 Una captura muestra el texto legal viejo

La figura 2 del manual completo (página 9) es la pantalla «Instalar la app de terreno». Esa pantalla la sirve
`dispositivos-graneros`, y su pie público sigue diciendo:

> «Los datos personales que se entregan en este sistema se tratan **según la Ley 21.719**, solo para el trámite
> que los pide.»

En `seguridad-graneros` ese pie ya se corrigó (commit `8bfcf820`): «se tratan conforme a la Ley 19.628… El
sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027». El sistema del
catálogo de dispositivos no pasó por ese arreglo.

**Es un hallazgo para el municipio y para el código, no para el manual**: o se corrige el pie de
`dispositivos-graneros`, o se retoma la captura cuando el texto esté arreglado. Con el texto como está, el
manual dice una cosa y la pantalla de la figura 2 dice otra.

### 5.3 Tres datos marcados `[POR CONFIRMAR]` en el manual completo

Dependen de una decisión del municipio: el texto definitivo del aviso al informante (§6.5), la marca «de
prueba» de la sala (§7.6) y el nombre de la persona encargada de Gestión de riesgo (§9.4, rol que ya existe en
el panel).

### 5.4 Decisión pendiente del municipio

Si el manual completo (13 capítulos, documento 8) **reemplaza** a los siete manuales por rol o **convive** con
ellos. Los dos caminos están deliverables en la carpeta; el manual 8 no dice «Manual 8 de 7», así que no se
contradice con las portadas de los otros.

---

## 6. Estado final de la carpeta

```
manuales-seguridad-graneros/     (133 MB)
├── LEEME.md                     nuevo
├── fuente/
│   ├── manual-completo-del-sistema.md   nuevo (79,3 KB)
│   ├── preparar.py              ajustado (6 cambios + 2 ayudas)
│   ├── generar-pdf.mjs          ajustado (4 cambios)
│   ├── roles/*.md               8 archivos, de origin/develop (5-dic)
│   └── usuarios/*.md            7 archivos, edición para usuarios (5-dic)
├── img/
│   ├── roles/<rol>/*.webp       171 capturas (de origin/develop)
│   └── manual/                  108 capturas + 13 variantes
└── pdf/                         8 PDF (7 por rol + el manual completo)
```
