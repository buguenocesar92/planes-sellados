# Carga de la matriz final de precios en la feria real (ferias-graneros)

Fecha: 2026-11-07. Fuente revisada: rama `release/ferias-front-20261106` de `muni/venta-puestos` (HEAD `47c9ba4`),
leída con `git show`, sin checkout. **Nada de esto se ejecutó contra producción.**

## 1. Veredicto: la matriz embebida coincide exactamente

`app/src/lib/matrizOficialNov2026.js` (`FILAS_MATRIZ_OFICIAL`) se comparó por programa, celda a celda, con la
matriz oficial entregada: **13 filas × 3 columnas idénticas, sin diferencias**, incluidos:

- Columnas en orden `Residentes La Compañía | Residentes Graneros | Público General` (`TIPOS_PROCEDENCIA_MATRIZ_OFICIAL`).
- Rangos: Molino Sur 1-157 / 159-297 / 299-567 / 569-final; Molino Norte 2-224 / 226-380 / 382-706 / 708-final;
  Tranque 1-196 / 197-233.
- Estacionamientos `[150000, 150000, null]`: `null` = sin precio para Público General (la venta se rechaza con
  «sin precio», no cobra 0 ni hereda otro monto; `resultadoPrecioDinamicoFeria` devuelve `aplica:false`).
- Ambulantes 12.000 ×3; Molino zona no numerada 24.000/36.000/48.000.

Interpretación del código que hay que confirmar con la Municipalidad (no es una diferencia de montos):

- **Sur = impares, Norte = pares, dentro de UN sector «Sector Molino»** (`paridad: "impar"/"par"`). Los rangos son
  consistentes con eso (Sur empieza en 1, Norte en 2), pero si en la feria real Sur y Norte son sectores separados,
  la carga omite las 8 filas de Molino.
- **«final» = `totalPuestos` del sector al momento de cargar.** Si después se agregan puestos al sector, los nuevos
  quedan sin precio hasta volver a cargar la matriz.
- «Zona no numerada», Tranque, Estacionamientos y Ambulantes deben existir como sectores con esos nombres
  (aceptados, sin tildes ni mayúsculas: `molino zona no numerada`/`zona no numerada`/…, `tranque`/`sector tranque`,
  `estacionamientos`/`estacionamiento`, `ambulantes`/`ambulante`; Molino: `molino`/`sector molino`).
  Si falta uno, esa fila se informa como «omitida».

## 2. Vía elegida: UI («Cargar matriz oficial»), sin script nuevo

Basta la UI y es la vía más segura:

- El guardado pasa por `actualizarFeriaConTarifa` (`app/src/hooks/useFirestore.js`): transacción que sube
  `tarifaVersion` y escribe `ferias/{id}/tarifas/{version}` con antes/después/quién/cuándo. Las Rules lo exigen
  (`tarifaRegistrada`, `configuracionFeriaBienFormada`, rol `devs`/`admin` con permiso `editar_feria`). Ese
  historial es el respaldo y el camino de vuelta.
- La equivalencia de procedencia solo se puede escribir por la callable `adminGuardarEquivalencias`, que valida
  contra la matriz guardada, es idempotente y deja bitácora en `historial`.
- Ya existe además un cargador CLI con respaldo, dry-run y rollback (`seed/cargar-matriz-oficial.mjs` +
  `seed/lib/cargaMatrizOficial.mjs`, usa `firebase-admin`, rechaza proyecto distinto de `ferias-graneros`, exige
  `MATRIZ_OFICIAL_AUTORIZADA=ferias-graneros:<tenant>` y `MATRIZ_OFICIAL_ACTOR_UID`). Queda como plan B si la UI
  no está disponible; no se escribió un tercer cargador por REST porque duplicaría lógica ya probada y se saltaría
  las Rules.

### Prerrequisitos (verificar antes, en modo lectura)

1. El frontend desplegado en producción es el del release (`release/ferias-front-20261106` o su merge), con el botón
   «Cargar matriz oficial (nov. 2026)» y `PUBLIC_FUNCIONES_ACTIVAS` activo (sin eso el editor de equivalencias queda
   deshabilitado).
2. Las funciones `adminGuardarEquivalencias` y la de venta del release están desplegadas en `ferias-graneros`.
3. Cuenta `admin` (del municipio de la feria) o `devs` con MFA.
4. Firestore consola → `configuracion/tarifas.montoMaximoVenta`: si existe, debe ser **≥ 150000**; si es menor, toda
   venta de Estacionamientos se rechaza como «sin precio» (`preciosDeVenta`, `app/functions/src/venta/nucleo.js`).
5. Sectores de la feria (diálogo «Sectores y puestos»): nombres según la lista del punto 1 y `totalPuestos` final
   correcto en cada sector (Molino ≥ 708 para que exista el tramo Norte 708-final; Tranque ≥ 233).
6. Anotar `tarifaVersion` actual de la feria (consola Firestore, documento `ferias/<id>`) y exportar el documento
   como respaldo extra (copiar el JSON desde la consola o `gcloud firestore export` de la colección `ferias`, a una
   ruta fuera del repo, permisos 600; contiene solo configuración, no datos de compradores).
7. Hacerlo fuera del horario de venta: las sesiones de vendedor abiertas recibirán «Las tarifas de la feria cambiaron.
   Recarga la página» (`configuracion_desactualizada`) hasta recargar.

### Pasos

1. Gestión de ferias → editar la feria real.
2. Panel «Matriz de precios» → **«Cargar matriz oficial (nov. 2026)»** → confirmar «Cargar en el editor».
   Esto solo cambia el editor; aún no se guarda nada.
3. Revisar el resumen que aparece:
   - **Reglas = 39** (13 filas × 3 procedencias). **Omitidas = 0.** Si hay alguna omitida: **cancelar sin guardar**,
     corregir el sector indicado y repetir.
   - Recuadro «Matriz lista para guardar» en verde (sin cruces ni rangos inválidos).
   - Aviso de «precios faltantes» (`AvisoPreciosFaltantes`): solo debe quedar el hueco esperado de Estacionamientos
     para Público General.
   - Residencias/procedencias: aparecen las tres oficiales al final; se conservan las previas (p. ej. «Local»,
     «Otra Comuna»).
4. **Guardar.** Verificar el toast de guardado y que la bitácora registre el cambio de tarifa con la versión nueva.
5. Comprobar en Firestore (solo lectura): `ferias/<id>.tarifaVersion` = anterior + 1; existe
   `ferias/<id>/tarifas/<nueva>` con `antes`/`despues`; `precios` tiene 39 reglas; `preciosRubros` = `[]`.
6. Cerrar el editor y **volver a abrir la feria** (el editor de equivalencias usa la feria leída al abrir; con la
   copia vieja no ofrecería las categorías nuevas).

## 3. Equivalencia «Otra Comuna» → «Público General»

Carga (después del paso 6, nunca antes: la callable valida contra la matriz **guardada** y rechaza un destino que no
sea categoría de ella):

1. En la feria reabierta, bajo la matriz, bloque «Equivalencias de procedencia».
2. Fila «Otra Comuna» → elegir **Público General** → Guardar. Debe mostrar guardado sin error.
3. Advertencias que puede mostrar: cualquier procedencia sin categoría ni equivalencia (p. ej. **«Local»**) queda
   «sin precio». Decisión pendiente para la Municipalidad: mapear «Local» (¿a Residentes Graneros?) o quitarla de
   las procedencias. No se asume aquí.
4. Firestore (lectura): `ferias/<id>.equivalenciasProcedencia` = `{ "Otra Comuna": "Público General" }` y un
   documento nuevo en `historial` tipo «Equivalencias de procedencia modificadas». Reintentar con la misma tabla no
   escribe nada (idempotente).

Cómo se aplica: `categoriaSegunEquivalencias` traduce la procedencia (sin distinguir mayúsculas ni espacios de borde)
antes de buscar la regla, tanto en el panel (`precioVenta`) como en la venta del servidor (`preciosDeVenta`). Al abrir
una venta desde una inscripción, `ventaPrellenadaConEquivalencia` conserva «Otra Comuna» si la feria la sigue
ofreciendo; el precio igual sale de la columna Público General.

### Verificación con una inscripción de prueba (sin vender)

Usar datos ficticios evidentes (nombre «PRUEBA MATRIZ», RUT de prueba válido en módulo 11 que no sea de una persona
real conocida; nunca datos reales) y procedencia **«Otra Comuna»**:

1. Crear la inscripción de prueba en la feria real.
2. Gestión de puestos → asignar la inscripción a un puesto y abrir la venta prellenada, **sin confirmar**. Comprobar el
   monto por puesto contra la columna Público General:
   - Molino 1 (Sur, impar) → **148.000**; Molino 2 (Norte, par) → **148.000**; Molino 159 → **99.000**;
     Molino 709 (si existe) → **74.000**.
   - Tranque 1 → **132.000**; Tranque 200 → **74.000**.
   - Ambulantes → **12.000**; Molino zona no numerada → **48.000**.
   - Estacionamientos → **sin precio** (la venta no debe poder confirmarse).
3. Control cruzado: misma prueba cambiando la procedencia a «Residentes Graneros» en Molino 1 → **111.000**.
4. Cancelar la venta (no confirmar: confirmarla crea una venta y un comprobante reales) y eliminar la inscripción de
   prueba. Si el entorno no permite borrarla, anularla y dejar constancia en la bitácora.

Alternativa sin tocar producción: replicar el documento de la feria (respaldo del prerrequisito 6) en el emulador y
hacer la misma prueba allí; los montos dependen solo de `precios`, `tiposProcedencia` y `equivalenciasProcedencia`.

## 4. Vuelta atrás

- Matriz: editar la feria y restaurar las reglas de la versión anterior desde `ferias/<id>/tarifas/<nueva>.antes`
  (guardar crea otra versión), o usar el rollback del cargador CLI con el respaldo
  (`node seed/cargar-matriz-oficial.mjs --feria <id> --tenant <tenant> --rollback <ruta>`, primero sin `--escribir`).
- Equivalencia: dejar la fila «Otra Comuna» vacía y guardar (la callable registra el cambio en `historial`).

## Pendientes / no verificado

- No se verificó que producción tenga desplegado este release ni el nombre real de los sectores de la feria.
- No se ejecutó ningún paso contra `ferias-graneros`.
- Decidir qué hacer con la procedencia «Local» (sin categoría en la matriz oficial).
