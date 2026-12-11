# Compuerta de apertura de formularios de inscripción — diagnóstico y diseño (8-nov-2026)

Diagnóstico **de solo lectura**. No se cambió código, configuración ni datos.
Fuentes: `origin/main` de `venta-puestos` (ca4bcd8) y de `ferias-api-graneros` (fb8114b), y la rama
`origin/feature/claude-ferias-panel-20261108` de `web-graneros` (PR #145, a066094). En producción (Firestore
`ferias-graneros`, REST con el token del owner) solo se leyeron la **forma** y la configuración de la feria
`wtRy7JllD8EOFrES4tRX`, además de las fechas del `historial` de apertura y cierre. No se leyó ningún dato personal.

## 0. Qué pasó (con evidencia)

- `historial` registra un `inscripciones_abiertas` de `wtRy7JllD8EOFrES4tRX` el **2026-11-04T20:03:30Z**, escrito
  desde el panel (`Inscritos.jsx:365-383`). Luego viene `inscripciones_cerradas` el 2026-11-08T22:48:50Z. Fueron
  4 días y medio abiertos.
- En ese momento el documento de la feria **no tenía `citasPago`** (ver `duplicados-rut-y-cita-automatica-20261108.md`
  §B.1) y el espejo **no tenía `abreEn`/`cierraEn`**. Nada del sistema lo exige, así que el interruptor se activó sin
  ningún control.
- Estado actual de la feria (leído el 9-nov a las 01:06Z): ya tiene `citasPago` con 5 fechas (23–27 nov) de 200
  cupos cada una, más `horario` y `lugar`. El espejo sigue sin `abreEn`/`cierraEn`. La matriz de tarifas cubre
  los 5 sectores × 3 categorías. «Estacionamientos × Público General» tiene `precio: null`, es decir, «no aplica»
  explícito.

---

## 1. Todos los caminos que dejan `abierta = true` o exponen el formulario

`inscripciones_publicas/{id}` es el espejo público. `abierta` es la única bandera, y la leen la API, el formulario
público, el catálogo y, a través del catálogo, el sitio.

### 1.1 Panel (`venta-puestos`, cliente con reglas)

| # | Camino | Archivo:línea | ¿Puede dejar `true`? | Control actual |
|---|---|---|---|---|
| P1 | Interruptor «Inscripciones abiertas» de **Inscritos** | `app/src/components/Inscritos.jsx:365-383` (acción), `:632-655` (switch); escribe con `escrituraAperturaEspejo` (`app/src/lib/inscritos.js:230-232`) | **Sí** (este fue el camino del 4-nov) | Solo `puedeGestionar` y las reglas (`devs`/`admin`, feria `activa`). **No mira citas, tarifas, fechas ni ventana** |
| P2 | Guardar o crear una feria → `actualizarEspejoPublico` | `GestionFerias.jsx:872-893`, llamada en `:988`, `:1019`, `:1108`, `:1172` | **Mantiene** el `true` previo (`nuevaAbierta = activa===false ? false : espejo.abierta===true`, `:877`). Una feria nueva nace en `false` | Si se edita una feria abierta y se le quitan datos (tarifas, sectores), sigue abierta |
| P3 | Activar o desactivar la feria | `GestionFerias.jsx:1083-1092` | No: desactivar cierra el espejo en el mismo lote. Activar no reabre | OK |
| P4 | Duplicar, crear desde plantilla (Cloud Function `crearFeriaDesdePlantilla`) | `app/functions/src/plantillas/crearFeriaDesdePlantilla.js:107-119` | No: `activa:false, abierta:false` | OK. Las citas no se copian (`citasPagoIntactas` y la función no las lleva) |
| P5 | Formularios sin feria: «Abrir» | `app/src/components/GestionFormularios.jsx:110` → `app/src/lib/formulariosCliente.js:159` → API `POST /formularios/{id}/estado` | **Sí** (sin feria) | Lo valida la API (ver A2) |
| P6 | Formulario público | `app/src/components/FormularioInscripcion.jsx:381-386` | Solo **expone** el formulario: lo muestra si `abierta===true`, la config se puede leer y la ventana (`configFormulario.js:198-204`) está abierta. Sin `abreEn`/`cierraEn` ⇒ «abierta» | Solo es un aviso. La que decide es la API |

### 1.2 Reglas de Firestore (`app/firestore.rules`)

- `match /inscripciones_publicas/{feriaId}` (`:1562-1567`): `create, update` exigen `devs`/`admin` y
  `espejoPublicoBienFormado` (`:1535-1555`).
- Lo que **sí** impide hoy:
  - claves fuera de `camposEspejoPanel()` (`:1531-1533`). El panel **no puede** escribir `abreEn`, `cierraEn`,
    `maxInscripciones`, `preguntas` ni `comunas*`; esos campos solo los escribe la API;
  - tipos;
  - `municipioId` distinto del de la feria;
  - `abierta=true` con la feria `activa != true` (`:1554`);
  - un espejo sin feria (`:1539-1540`).
- Lo que **no** impide: abrir una feria sin citas, sin tarifas, sin fechas, sin ventana, terminada o fuera de plazo.
- `ferias/{id}` (`:1097-1108`): `citasPagoIntactas()` (`:221-224`) impide que el navegador toque `citasPago`.
  `configuracionFeriaBienFormada()` (`:193-212`) solo valida tipos y tamaños, nunca que la configuración esté completa.
- Las inscripciones no se crean por reglas: `ferias/{id}/inscripciones` tiene `create: if false` (`:1265-1271`).
  Todo alta pasa por la API, y por eso **la API es la barrera decisiva**.

### 1.3 API (`ferias-api-graneros`, Admin/REST, **no pasa por reglas**)

| # | Camino | Archivo:línea | Comentario |
|---|---|---|---|
| A1 | Crear formulario sin feria con `abrir:true` | `FormularioAdminController.php:83-95` → `GestionFormularios::crear` (`app/Ferias/Formularios/GestionFormularios.php:211-258`, `'abierta' => $abrir` en `:233`) | Nace abierto sin ventana ni cupo |
| A2 | `POST /api/v1/formularios/{id}/estado` | `routes/ferias.php:270`, `FormularioAdminController.php:127-135` (`exigirSinFeria: true`) → `GestionFormularios::cambiarEstado` (`:363-392`, escritura `:384`) | Solo exige que exista y que no esté vinculado (`:380`). No valida ventana ni configuración |
| A3 | Artisan `ferias:formulario-estado {id} --abrir` | `app/Console/Commands/FormularioEstado.php:21-41` → `cambiarEstado($formId, $abrir)` **sin** `exigirSinFeria` | **Abre también el espejo de una feria normal**, sin reglas ni `activa` |
| A4 | Artisan `ferias:formulario-crear --abrir` | `app/Console/Commands/FormularioCrear.php:22-49` | Igual que A1 |
| A5 | Artisan `ferias:formulario-configurar` (cambia `abreEn`/`cierraEn`) | `FormularioConfigurar.php:23-52` → `GestionFormularios::configurar` (`:275-335`) | Es el **único** camino para poner ventana a una feria normal: el panel no puede (reglas) y la API web exige `sinFeria` (`FormularioAdminController.php:121`) |
| A6 | Vincular formulario a feria | `GestionFormularios::vincular` (`:491-552`) → `FirestoreRest::congelarParaVincular` (`app/Ferias/Firebase/FirestoreRest.php:1950-1977`) | Solo **cierra** el origen (`abierta:false, vinculadoA`) |
| A7 | Alta de inscripción | `InscripcionController::inscribir` (`app/Http/Controllers/Ferias/InscripcionController.php:106`). Controles: `abierta` (`:173-181`), config legible (`:185-191`), ventana `abreEn/cierraEn` (`:194-201`), feria `activa===true` (`:232-241`), tenant (`:247-253`), feria terminada (`:262-266`), cupo (`:331-347`). Precondición de escritura sobre el espejo abierto (`FirestoreRest.php:1597-1625`) | **No valida citas, tarifas, normas, fechas de la feria (salvo «terminada»), ni que exista ventana**. Sin `abreEn`/`cierraEn` ⇒ siempre «abierta» (`ConfiguracionFormulario.php:217-228`) |
| A8 | Catálogo público `GET /api/v1/ferias` | `CatalogoController.php:17-60` → `FirestoreRest::catalogoFerias` (`:60-130`, fusiona `ferias` + espejo) → `ProyeccionFeriaPublica::desde` (`app/Ferias/ProyeccionFeriaPublica.php:102-176`) | `abierta` = espejo ∧ config legible ∧ ventana ∧ ¬terminada. **No mira `activa`** (`:136`: una feria inactiva con el espejo abierto, cosa posible vía A3 o REST, figura abierta) ni la configuración completa |
| A9 | Confirmación por correo | `ConfirmacionController::confirmar` (`:94`; `:184` mira «terminada») | No mira `abierta` (correcto: la persona ya se inscribió) |

### 1.4 Operación manual y scripts

- PATCH REST del owner (procedimiento de `cierre-formularios-20261108.md`, «Cómo reabrir»). Se salta las reglas.
  Solo lo frena la API (A7).
- `app/scripts/backfillTenant.mjs`, `preflightDatosReglas.mjs`: no tocan `abierta`.

### 1.5 Sitio (`web-graneros`, PR #145)

- Sincronización cada 5 min (`routes/console.php:71`): `CatalogoDeFerias::sincronizar` (`app/Services/Ferias/CatalogoDeFerias.php:72-140`)
  pide `GET /api/v1/ferias?estado=abierta` y `normalizar` (`:215-218`) descarta lo que no es `abierta===true`.
  Una feria nueva entra con `activo=false` (`:178-188`). Las que dejan de venir pasan a `abierta_en_api=false` (`:127-135`).
- «Publicar en el sitio» = `activo` de `FormularioEmbebido`. Visibilidad: `scopeVisibles` / `esVisible`
  (`app/Models/FormularioEmbebido.php:155-161`, `:200-206`) = `activo ∧ enVentana ∧ (feria_id NULL ∨ abierta_en_api)`.
- Agujero: un **formulario manual** (`feria_id NULL`) cuya URL apunte a `ferias…/inscripcion/<id>` se muestra sin
  importar el estado en la API (`:160`, `:205`). Además, el sitio es cosmético: la URL pública del formulario
  funciona aunque el sitio no la enlace.

---

## 2. Qué necesita una feria para recibir inscripciones válidas

Modelo real: `ferias/{id}` (panel + API), `inscripciones_publicas/{id}` (espejo) y MariaDB de la API (textos y
plantillas). La inscripción pública es **solo para forasteros**: `tipoProcedencia` lo fija el servidor en
`'Otra Comuna'` (`NormalizadorInscripcion.php:44`, `:171-174`), y el vecino **no elige sector**.

| Código | Requisito | Dónde vive | «Completo» si… | Casos borde | ¿Bloquea? |
|---|---|---|---|---|---|
| `nombre` | Nombre | `ferias.nombre`, espejo `nombre` | texto recortado de 3–120 sin controles | solo espacios | Sí |
| `activa` | Feria activa | `ferias.activa` | `=== true` (bool) | `"true"` o `1` no valen | Sí |
| `fechas_feria` | Inicio y fin | `ferias.fechaInicio/fechaFin` (**timestamp** en prod; en plantillas `YYYY-MM-DD`). Se leen con `FechaFeria::dia` (`app/Ferias/FechaFeria.php`, zona `America/Santiago`) | las dos se pueden leer, fin ≥ inicio y fin ≥ hoy en Chile | fin < inicio; feria terminada (`FechaFeria::terminada`, `:127-129`); timestamp 15:00Z = 12:00 en Chile; año bisiesto | Sí |
| `ubicacion` | Lugar de la feria | `ferias.ubicacion` | texto no vacío | — | Sí |
| `sectores` | Sectores con puestos | `ferias.sectores[] {nombre,totalPuestos}` | ≥1 sector con `totalPuestos ≥ 1` | sector con 0 puestos: se ignora (aviso) | Sí |
| `procedencia_forastero` | Procedencia del formulario | `ferias.tiposProcedencia` + `equivalenciasProcedencia` | `'Otra Comuna'` está en `tiposProcedencia` y su categoría (`categoriaSegunEquivalencias`, `precioDinamicoFeria.js:241`) existe en la matriz (`categoriasDeMatriz`, `:250`) | equivalencia hacia una categoría sin reglas | Sí |
| `tarifas` | Matriz sector × categoría | `ferias.precios[] {sector, desde, hasta, paridad, residencia\|categoria, precio\|precios{}, noAplica, prioridad}` y `preciosRubros[]`. Se resuelve con `resultadoPrecioDinamicoFeria` (`precioDinamicoFeria.js:266`). `configuracion/tarifas` es **solo** el tope global `montoMaximoVenta`, no la matriz (`scripts/verificarTarifas.mjs`) | para la categoría del forastero, **cada puesto 1..totalPuestos de cada sector** resuelve a un precio entero > 0 **o** a «no aplica» explícito (`precio:null`/`noAplica:true`), y al menos un sector tiene precio > 0. Base existente: `tramosSinPrecio` (`app/functions/compartido/precioVenta.js:215`), que hoy no distingue categoría | precio 0 o vacío; tramo sin cubrir (p. ej. reglas 1–157 en un sector de 1000); regla sin `residencia` que tapa todo; precio > `montoMaximoVenta` (aviso); todo «no aplica» ⇒ bloquea | Sí |
| `citas` | Citas de pago | `ferias.citasPago {fechas[{fecha YYYY-MM-DD,cupo 1..1000}], horario, lugar, version}`, escrita solo por la API (`GestionCitasPago::guardar`, `app/Ferias/Citas/GestionCitasPago.php:97-155`; validación `CitasPago::validarEntrada`, `app/Ferias/Citas/CitasPago.php:81-139`) | ≥1 fecha **> hoy en Chile** con cupo; `horario` y `lugar` no vacíos; toda fecha usable < `fechaInicio` (se paga antes de la feria); **última fecha ≥ día de `cierraEn`** (si no, quien se inscribe al final se queda sin cita); fechas ≥ día de `abreEn` | fecha de hoy (`repartir` usa `> hoy`, `CitasPago.php:220-237`); fecha posterior a la feria; suma de cupos < `maxInscripciones` (aviso); feriado o fin de semana: la API **no tiene** la lista de feriados (solo el panel: `app/src/lib/feriadosChile.js`, `citasPago.js:36-45`) ⇒ aviso, salvo que se porte; `horario` vacío con fechas (la API ya lo rechaza al guardar) | Sí (los feriados: aviso) |
| `ventana` | Apertura y cierre de inscripciones | **Ya existen**: espejo `abreEn`/`cierraEn` (instantes con zona; `ConfiguracionFormulario::CLAVES`, `ConfiguracionFormulario.php:27`, `:148-151`). Hoy son opcionales y el panel no puede escribirlos | los dos presentes, `abreEn < cierraEn`, `cierraEn > ahora`, `cierraEn ≤` 00:00 Chile del `fechaInicio` | null hoy significa «siempre abierta», y eso es lo que hay que prohibir para ferias; cierre antes de apertura (ya se rechaza); `abreEn` sin zona (ya se rechaza); cambio de hora en Chile (se convierte con `America/Santiago`, nunca con un offset fijo en la UI) | Sí |
| `normas` | Bases/normas del comprobante | `ferias.normasComprobante` + `fechaLlegada` (o `fechaInicio`) + `llegadaDesde/Hasta` (por defecto) → `NormasComprobante::desde` (`app/Ferias/NormasComprobante.php:94-125`). Si falta, `NormasIncompletas` y el voucher no se envía | `desde()` sin `faltantes` | texto con un día que no es el de la feria; tokens `{{…}}` sin resolver | Sí |
| `tenant` | Municipio | `ferias.municipioId` = espejo = `config('ferias.tenant_id')` | iguales (`FormularioSinFeria::feriaDelTenant`) | — | Sí |
| `config_formulario` | Configuración del formulario legible | espejo (`ConfiguracionFormulario::desdeArreglo`) | no es null | — | Sí |
| `cupo` | Cupo máximo | espejo `maxInscripciones` (1..100000) | opcional; si existe, ≤ Σ cupos de citas futuras (si no, aviso) | 0 no es válido (ya se rechaza) | Aviso |
| `rubros` | Rubros/giros | `ferias.rubros` | **no se exige**: el giro es texto libre (`NormalizadorInscripcion.php:146-150`); la feria 8-dic tiene `rubros: []` | — | No |
| `bases_url` | Enlace a bases | **no existe** el campo | proponer `basesUrl` opcional (https y host en lista blanca), mostrado en el formulario y en el correo | — | No (aviso) |
| — | Correo remitente | global `MAIL_FROM_ADDRESS` (`config/mail.php:87`), no por feria | lo revisa `ferias:doctor` / arranque, no esta compuerta | — | No |
| — | Plantillas de correo y textos | MariaDB de la API (`ConfiguracionFeriaController`, `EventoDeCorreo` con 4 eventos). Tienen texto por defecto | — | — | No |
| — | Banner y descripción | sitio (`FormularioEmbebido.banner`) y `ferias.descripcion` | — | — | No |
| `agendaPagos` | Agenda heredada por bloques/puestos | `ferias.agendaPagos` | heredada; las citas la reemplazan. No se exige | — | No |

Campos muertos: `pagoLugar`, `pagoHorario`, `pagoFechaLimite` se leen en `DatosVoucher::pago` (`app/Ferias/Voucher/DatosVoucher.php:444-449`),
pero **nadie los escribe** y las reglas los prohíben (`clavesFeriaAutorizadas`, `firestore.rules:173-191`). La
compuerta no los debe usar.

**Formularios sin feria** (`sinFeria:true`, sin `ferias/{id}`): no tienen tarifa, citas ni normas. La API los
acepta sin agenda (`InscripcionController.php:219-230`). Requisitos mínimos: `nombre`, `tenant`,
`config_formulario` y **`ventana` obligatoria**. Al vincularlos (`vincular`), las inscripciones se copian a la feria
destino y **no heredan nada automáticamente**: la cita llega solo con «Asignar citas» de la feria destino. Propuesta:
`prevalidarVinculo` (`GestionFormularios.php:457`) avisa si el destino no está `lista`. No bloquea, porque vincular no
abre nada.

---

## 3. «Total a pagar» del comprobante: cómo se calcula y por qué salió «No registrado»

- La vista `resources/views/ferias/pdf/voucher.blade.php:162` imprime
  `Total a Pagar: {{ $monto($esPuesto ? $d->total : null) }}`, y `$monto(null)` = «No registrado» (`:35-38`).
- En el **comprobante de inscripción** (`tipo != 'puesto'`) el total es **siempre null por diseño**: la persona no
  tiene sector ni puesto, así que no hay monto. `DatosVoucher::total` (`DatosVoucher.php:375-395`) solo suma los
  `monto` de `puestosAsignados`, y además devuelve null si falta alguno.
- Ninguna configuración lo habría arreglado: con tarifas completas también saldría «No registrado». **Las 322
  personas recibirán siempre ese texto en el comprobante de inscripción**, aunque la feria esté lista.
- «Sin fecha de pago»: el bloque «Cita de pago» (`voucher.blade.php:176-196`) solo sale si la inscripción tiene
  `citaPago`, y la cita no se asigna al confirmar (ver el informe de duplicados, §B). El bloque «Datos de Pago»
  (`:198-226`) es **solo para puestos**.
- Propuesta (decisión de César): en la inscripción, **no imprimir «Total a pagar»**. En su lugar, poner «Monto: se
  informa al asignar el puesto» o, mejor, «Valor según sector: desde $min hasta $max», calculado con la matriz para
  la categoría del forastero. Esto solo es posible si `tarifas` está completo, lo que da otro motivo para la
  compuerta. Cita al confirmar: ver §B.5 del informe de duplicados.

---

## 4. Diseño en capas (defensa en profundidad)

Principio: **una sola definición de «lista»** (en PHP, en la API) y **una sola puerta de apertura** (la API). El
panel deja de escribir `abierta=true`. Hoy la apertura vive en el cliente con reglas que no pueden iterar listas,
y por eso nunca va a poder validar citas ni la matriz.

### (a) Función pura «feria lista para inscripciones»

- `ferias-api-graneros/app/Ferias/Preparacion/PreparacionDeFeria.php` (nuevo):
  `evaluar(?array $feria, array $espejo, CarbonInterface $ahora, ?int $topeMonto = null): Preparacion`
  → `Preparacion{ bool $lista, list<Faltante{codigo, texto}> $faltantes, list<Faltante> $avisos }`.
  - Los códigos son los de la tabla §2 (`nombre`, `activa`, `fechas_feria`, `ubicacion`, `sectores`,
    `procedencia_forastero`, `tarifas`, `citas`, `ventana`, `normas`, `tenant`, `config_formulario`).
  - Los textos van en español, para operadores. Ejemplos: «Faltan las fechas de cita de pago», «El sector Tranque no
    tiene precio para Público General en los puestos 158 a 233», «La última cita (27-nov) es anterior al cierre de
    inscripciones (30-nov)», «Falta la fecha de apertura de inscripciones».
  - Reusa `FechaFeria`, `CitasPago::desdeFeria`, `ConfiguracionFormulario::desdeArreglo` y `NormasComprobante::desde`.
    La matriz necesita portar a PHP la resolución (`resultadoPrecioDinamicoFeria` + `categoriaSegunEquivalencias`)
    **solo para la categoría del forastero**, recorriendo tramos. No hace falta recorrer los 1000 puestos uno a uno:
    basta con los cortes de `desde`/`hasta`.
  - Variante sin feria: `evaluar(null, $espejo, …)` exige solo `nombre`, `tenant`, `config_formulario` y `ventana`.
- Paridad con el panel: el panel **no** reimplementa la regla. La pide a la API (`GET …/preparacion`, abajo). Si más
  adelante se quiere aviso instantáneo en el editor de feria, se agrega `app/functions/compartido/preparacionFeria.js`
  probado contra el **mismo archivo de casos** (`tests/fixtures/preparacion-feria.casos.json`, copiado en los dos
  repos con verificación de hash en CI).

### (b) Panel

- `Inscritos.jsx:620-656`: el switch pasa a ser «Programar inscripciones» (ver f) y llama a la API. Si
  `GET /api/v1/ferias/{id}/preparacion` responde `lista:false`, el control queda `disabled` (`aria-disabled` +
  `aria-describedby`) y se muestra la **lista de faltantes en texto** (`<ul>`), con enlaces a «Citas de pago»,
  «Editar feria → Tarifas», etc.
- `cambiarApertura` (`Inscritos.jsx:365-383`) solo escribe directo para **cerrar** (`abierta:false`, es inmediato
  y nunca debe depender de la API). Abrir pasa a `POST /api/v1/ferias/{id}/inscripciones/estado`.
- `GestionFerias.jsx:877`: después de guardar una feria abierta, volver a consultar `preparacion`. Si dejó de
  estar lista, mostrar un aviso «La feria quedó incompleta: las inscripciones se rechazarán hasta completarla».
  No se cierra solo, porque la API ya rechaza (d).
- `GestionFormularios.jsx`: «Abrir» deshabilitado con la lista de faltantes de la variante sin feria.

### (c) Reglas de Firestore

**Recomendado: el navegador no puede abrir.** En `espejoPublicoBienFormado` (`firestore.rules:1535-1555`) agregar:

```
&& (d.get('abierta', false) == false
    || (resource != null && resource.data.get('abierta', false) == true))
```

Con esto el panel puede crear y editar el espejo y cerrarlo, pero no pasar de `false` a `true`. P2
(`actualizarEspejoPublico`) sigue funcionando porque reescribe el mismo valor. La apertura la hace la API con Admin.

Si se decide mantener la apertura desde el cliente (no recomendado), estas comprobaciones **sí** caben en reglas
con el `get(ferias/{id})` que la regla ya hace:

- `feria.activa == true`;
- `feria.nombre.size() >= 3`;
- `feria.ubicacion.size() > 0`;
- `feria.fechaFin is timestamp && feria.fechaFin > request.time`;
- `feria.sectores.size() > 0`;
- `feria.precios.size() > 0`;
- `'Otra Comuna' in feria.tiposProcedencia`;
- `feria.citasPago.fechas.size() > 0`;
- `feria.citasPago.horario.size() > 0` y `feria.citasPago.lugar.size() > 0`;
- `resource.data.abreEn != null && resource.data.cierraEn > request.time` (el panel no los escribe; los trae
  `resource`);
- `normasComprobante.size() > 0`.

Lo que **no** cabe en reglas, porque no hay bucles: que cada fecha de cita sea futura y anterior a la feria; los
feriados; la cobertura de la matriz por sector, categoría y tramo; la equivalencia de procedencia; las normas sin
tokens. Se podría aproximar con un campo derivado escrito por la API (`citasPago.ultimaFecha` timestamp, o un sello
`preparacion {lista, version, evaluadoEn}`), pero un sello calculado por el cliente no es confiable. Por eso las
reglas son una capa de respaldo y la barrera real es (d).

Prueba de reglas con el patrón de `app/tests/reglas/espejoConfiguracion.rules.test.js`.

### (d) API (la barrera que no se puede saltar)

1. **Alta** (`InscripcionController::inscribir`): después del tenant y de «terminada» (`:262-266`), llamar a
   `PreparacionDeFeria::evaluar($feria, $espejo, now())`. Si `!lista`, responder
   **`423 {codigo:'no_disponible', mensaje:'Las inscripciones para esta feria aún no están disponibles.'}`** y
   `registrar('rechazada','no_lista')` con los **códigos** de los faltantes en el log, nunca los textos. Al público
   no se le dan detalles internos. Para el formulario sin feria, la variante reducida.
   - La ventana pasa a ser **obligatoria**: con `abreEn` o `cierraEn` null ⇒ faltante `ventana` (hoy null = abierta,
     `ConfiguracionFormulario.php:217-228`). Fuera de la ventana sigue respondiendo el 403 actual (`:194-201`).
   - El front: `app/src/lib/respuestaInscripcion.js:97` mapea 423 → mismo aviso «aún no disponibles».
     `FormularioInscripcion.jsx` no muestra el formulario si el catálogo dice `lista:false`.
   - Con esto, aunque `abierta` sea `true` por A3, por un PATCH REST o por una regla vieja, **no entra ninguna
     inscripción**.
2. **Nuevo endpoint de feria**: `GET /api/v1/ferias/{id}/preparacion` → `{lista, faltantes[], avisos[]}` y
   `POST /api/v1/ferias/{id}/inscripciones/estado {abierta, abreEn?, cierraEn?}`. Middleware igual que citas
   (`routes/ferias.php:291`: `auth:sanctum`, `abilities:ferias:formularios`, `AutorizarFormularios`).
   - Si `abierta=true` y `!lista` ⇒ `422 {codigo:'feria_incompleta', faltantes}`.
   - Escribe `abierta`, `abreEn` y `cierraEn` con `updateMask` y la precondición `updateTime`.
   - Deja traza en `activity_log` y la entrada `historial` `inscripciones_abiertas`, que hoy solo escribe el panel.
3. **`POST /formularios/{id}/estado`** (`GestionFormularios::cambiarEstado`, `:363-392`) y **`crear` con
   `abrir:true`** (`:211-258`): aplicar `evaluar(null, …)` antes de escribir. Sin ventana ⇒ 422 `formulario_incompleto`.
4. **Artisan** `ferias:formulario-estado --abrir` y `ferias:formulario-crear --abrir`: la misma validación y **sin
   bypass**. Además, `FormularioEstado` debe rechazar un id de feria normal (hoy `exigirSinFeria=false`) o pasar por
   el camino de feria del punto 2.
5. **Catálogo** (`ProyeccionFeriaPublica::desde`, `:102-176`): agregar `lista` (bool) y
   `abierta = abierta ∧ activa ∧ lista ∧ ventana ∧ ¬terminada`. El catálogo ya fusiona el documento de la feria
   (`FirestoreRest.php:84-95`), así que evaluar no requiere lecturas extra. Con `?estado=abierta`, una feria no
   lista no sale. No se publican los faltantes.
6. **Confirmación** (A9): sin cambios. Quien ya se inscribió confirma igual.

### (e) Sitio

- `CatalogoDeFerias::normalizar` (`:215-218`): exigir `abierta === true && lista === true`. Lo primero ya implica lo
  segundo con (d.5), pero exigirlo explícito protege contra una API vieja.
- Filament «Publicar en el sitio» (`FormularioEmbebidoResource`): el toggle `activo` queda deshabilitado con el
  texto «La feria no está abierta o no está lista en el sistema de ferias» cuando `feria_id` no es null y
  `!abierta_en_api`.
- Formularios manuales: al guardar, si la URL es de `ferias…/inscripcion/<id>` (`UrlDeFormularioDeFeria`), se fija
  `feria_id` desde la URL para que pasen por la sincronización. Así se cierra el agujero de `FormularioEmbebido.php:160/:205`.
- Aviso: el sitio es solo una vitrina. La URL directa del formulario sigue existiendo, y por eso (d) es lo que manda.

### (f) Apertura programada

Encaja sin infraestructura nueva: `abreEn`/`cierraEn` ya existen y la API, el catálogo y el front ya los respetan.

- El control del panel pasa a ser **«Programar inscripciones»**, con los campos «Abren el» y «Cierran el» (fecha y
  hora en Chile, convertidas con `America/Santiago`) y el botón «Programar». La API valida `lista` **al programar**
  y la vuelve a validar **en cada alta**. Guarda `abierta:true` (que ahora significa «habilitada») y la ventana.
- El estado se muestra en texto: «Programadas: abren el lunes 9 de noviembre a las 00:00 y cierran el …», «Abiertas
  hasta …», «Cerradas» o «No se pueden programar: faltan …».
- «Cerrar ahora» sigue siendo inmediato y directo (`abierta:false`).
- No hace falta cron. La sincronización del sitio (cada 5 min) recoge la apertura con ≤5 min de retraso, que es
  aceptable. Si no lo es, ver `sitio-planificador-diagnostico.md`.
- Para la feria 8-dic: hoy solo le falta `ventana`. Al ponerla, `cierraEn` debe caer en o antes del 27-nov (la
  última cita), o hay que agregar fechas de cita.

---

## 5. Tests de aceptación por capa

### API — `tests/Unit/Ferias/PreparacionDeFeriaTest.php` (Pest, puro, `CarbonImmutable` fijo en `America/Santiago`)

1. `feria completa → lista true, faltantes []` (fixture = forma real de la 8-dic + `abreEn/cierraEn`).
2. `sin citasPago → faltante 'citas' con texto «Faltan las fechas de cita de pago»`.
3. `citas con fechas todas ≤ hoy → 'citas'` (incluye una fecha = hoy: no cuenta, igual que `repartir`).
4. `cita posterior a fechaInicio → 'citas'`; `última cita < día de cierraEn → 'citas'`; `cita antes del día de abreEn → 'citas'`.
5. `horario '' o lugar '   ' con fechas → 'citas'`.
6. `cita en feriado nacional (2026-12-08) → aviso, lista sigue true` (o faltante, si se porta la lista de feriados y César lo decide).
7. `sin abreEn o sin cierraEn → 'ventana'`; `cierraEn ≤ ahora → 'ventana'`; `cierraEn > 00:00 Chile del fechaInicio → 'ventana'`.
8. `fechaFin < fechaInicio → 'fechas_feria'`; `feria terminada (fin ayer en Chile, 23:59 UTC-3) → 'fechas_feria'`; `fechaInicio timestamp 2026-12-07T15:00Z se lee 7-dic`.
9. Tarifas:
   - `sector con totalPuestos 233 y reglas 1–157 para la categoría → 'tarifas' con «puestos 158 a 233»`;
   - `precio 0 → 'tarifas'`;
   - `precio null explícito (no aplica) en un sector → lista true`;
   - `todos los sectores no aplica → 'tarifas'`;
   - `paridad par sin la impar → 'tarifas'`.
10. `tiposProcedencia sin 'Otra Comuna' → 'procedencia_forastero'`; `equivalencia Otra Comuna→X sin reglas X → 'procedencia_forastero'`.
11. `normas con fechaLlegada ilegible y sin fechaInicio → 'normas'`.
12. `activa '1' (texto) → 'activa'`; `sectores [] → 'sectores'`; `sector con 0 puestos se ignora`.
13. `sin feria: nombre + tenant + ventana → lista`; `sin feria sin ventana → 'ventana'`, y no exige citas ni tarifas.
14. Los textos de faltantes no contienen datos personales (`not->toContain('@')`).

### API — Feature

- `InscripcionNoListaTest`:
  - espejo `abierta:true` + feria sin citas ⇒ **423** `codigo no_disponible`, mensaje genérico, cero escrituras
    (`RepositorioEnMemoria` sin inscripciones) y log `rechazada/no_lista` con `['citas']`;
  - con citas completas ⇒ 201;
  - `abierta:true` sin `abreEn` ⇒ 423;
  - antes de `abreEn` ⇒ 403 «aún no abren» (sin cambios);
  - 423 también con App Check válido. El orden de los controles se mantiene: App Check va antes.
- `AperturaDeFeriaTest`:
  - `POST /ferias/{id}/inscripciones/estado {abierta:true}` con feria incompleta ⇒ 422 `feria_incompleta` con
    `faltantes[].codigo`, y el espejo no cambia;
  - completa ⇒ 200, escribe `abierta, abreEn, cierraEn` con `updateMask`, deja `activity_log` + `historial`;
  - `{abierta:false}` siempre ⇒ 200;
  - sin la ability ⇒ 403;
  - otro tenant ⇒ 404.
- `GET /ferias/{id}/preparacion` ⇒ la misma lista que la unidad, y 401 sin sesión.
- `FormularioEstadoConPreparacionTest`: `POST /formularios/{id}/estado {abierta:true}` sin ventana ⇒ 422;
  `crear abrir:true` sin ventana ⇒ 422; artisan `ferias:formulario-estado <idDeFeria> --abrir` ⇒ código ≠ 0 y el
  espejo no cambia.
- `ProyeccionFeriaPublicaTest`:
  - espejo abierto + feria incompleta ⇒ `abierta:false, lista:false, estado:'cerrada'`;
  - espejo abierto + `activa:false` ⇒ `abierta:false`;
  - catálogo `?estado=abierta` no la lista;
  - completa y dentro de la ventana ⇒ `lista:true, abierta:true`;
  - no expone `faltantes` ni `citasPago`.

### Reglas — `app/tests/reglas/aperturaSoloApi.rules.test.js` (emulador)

- `admin crea un espejo con abierta:true → PERMISSION_DENIED`.
- `admin cambia abierta false→true → PERMISSION_DENIED`.
- `admin cambia abierta true→false → OK`.
- `admin re-guarda el espejo abierto sin tocar abierta (actualizarEspejoPublico) → OK`.
- `devs false→true → PERMISSION_DENIED` (la apertura es solo de la API).
- Las pruebas actuales de `espejoConfiguracion.rules.test.js` y `feriaInactiva.rules.test.js` siguen en verde.

### Panel — Vitest + Playwright

- `Inscritos.preparacion.test.jsx`:
  - con `preparacion {lista:false, faltantes:[{codigo:'citas',texto:'Faltan las fechas de cita de pago'}]}` el
    control «Programar» tiene `aria-disabled="true"` y la lista muestra ese texto (`getByRole('list')`);
  - con `lista:true` queda habilitado y al enviar llama a `POST …/inscripciones/estado` con `abreEn/cierraEn` ISO
    con zona;
  - «Cerrar ahora» escribe `setDoc` con `abierta:false` sin llamar a la API.
- `GestionFerias.test.jsx`: guardar una feria abierta que deja de estar lista muestra el aviso en texto.
- E2E (`playwright`): con la feria del emulador sin citas, el botón está deshabilitado y se ve la lista. Con citas y
  ventana, se programa, y el formulario público muestra «aún no abren» antes de `abreEn` y el formulario después.
  Capturas en claro y oscuro, escritorio y móvil, más el recorrido por teclado.

### Sitio — Pest (PR #145)

- `SincronizacionDeFeriasTest`: un item con `abierta:true, lista:false` no crea la fila. Uno con
  `abierta:true, lista:true` la crea con `activo:false`.
- `InterruptorDePaginaDeFeriasTest`: una fila con `feria_id` y `abierta_en_api:false` tiene el toggle deshabilitado
  con el texto explicativo.
- `FormularioManualConUrlDeFeriaTest`: guardar un formulario manual con URL `…/inscripcion/<id>` fija `feria_id`, y
  si no está `abierta_en_api` no es visible.

---

## Riesgos y decisiones para César

1. **Feriados en citas: ¿aviso o bloqueo?** La API no tiene la lista de feriados. Bloquear implica portar
   `feriadosChile.js` a PHP y mantener dos listas.
2. **«Total a pagar» en el comprobante de inscripción**: hay que decidir el texto: quitarlo, «se informa al asignar»
   o el rango «desde–hasta».
3. Mientras (d) no esté desplegado, **cualquier** `abierta:true` (panel, artisan, REST) vuelve a abrir sin
   control. Hasta entonces, el procedimiento de reapertura debe exigir revisar a mano la lista §2.
4. Las 322 inscripciones ya recibieron comprobante sin cita. Cuando se asignen, «Asignar citas» envía
   `CitaDePagoAsignada` con el PDF corregido. Antes conviene depurar los duplicados y las personas jurídicas
   (informe de duplicados).
5. El cambio toca reglas, API, panel y sitio: son cuatro despliegues. El orden seguro es **API (d) → reglas (c) →
   panel (b/f) → sitio (e)**. Con la API primero, la puerta queda cerrada aunque el resto se atrase.
