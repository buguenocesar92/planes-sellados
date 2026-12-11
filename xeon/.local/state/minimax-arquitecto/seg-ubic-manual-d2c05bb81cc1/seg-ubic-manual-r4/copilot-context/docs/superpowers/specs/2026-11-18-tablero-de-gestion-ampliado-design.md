# Tablero de gestión ampliado — diseño (2026-11-18)

Para la jefatura de Seguridad Pública, en el panel Filament (no en la consola React). Tres piezas:
tiempos de respuesta, concentración de incidentes por zona y un informe mensual en PDF.

**Lo primero que hay que saber: buena parte ya existe.** El encargo se leyó como «funciones nuevas», pero
el repo ya tiene un «Tablero de gestión» en producción. Este diseño parte de lo que hay y sólo propone lo que falta.

## 1. Qué existe hoy (verificado en el código)

| Pieza | Dónde | Qué hace | Qué le falta respecto del encargo |
|---|---|---|---|
| Tablero de gestión | `app/Filament/Pages/TableroDeGestion.php`, `app/Services/Reportes/TableroDeGestion.php`, vista `resources/views/filament/pages/tablero-de-gestion.blade.php` | Mediana y P90 desde el aviso hasta la asignación y hasta la llegada, por franja horaria y por tipo; cumplimiento del plazo de la sala mes a mes; filtro por rango de meses (máx. 12); mínimo de 5 casos por grupo; sólo tablas | Tramo hasta el cierre; por sector; por «turno» (ver §3); caché (deuda T2-1 de `docs/PENDIENTE.md:1212`) |
| Reporte de operación | `app/Filament/Pages/ReporteOperacion.php`, `app/Services/Reportes/TiemposDeReaccion.php` | Tramos desde la asignación (aceptar, llegar, resolver, ciclo) con promedio, mediana, P90 y máximo; llegada por prioridad | — |
| Tendencias | `app/Filament/Pages/ReporteTendencias.php`, `app/Services/Reportes/Tendencias.php` | Conteos por tipo, franja y desenlace contra el período anterior; filtro por fechas | — |
| Mapa de calor | `App\Support\Mapa\DatosDelMapa::calor()` (`app/Support/Mapa/DatosDelMapa.php:426`), ruta `consola.sala.mapa.calor` (`routes/consola.php:117`), permiso `ver_capas_del_mapa` | Capa de calor en el mapa de la sala (consola React), filtros por tipo, franja, semana/fin de semana y fechas | **Manda al navegador la coordenada exacta de cada incidente** (sin agregación ni umbral); no hay tabla alternativa; no está en el panel |
| PDF | `barryvdh/laravel-dompdf` v3.1.2 en `composer.json:17` | **Instalada y sin uso**: ninguna clase de `app/`, `routes/` ni `config/` la llama | Todo el informe |
| Permiso | `page_tablero_de_gestion` (`database/seeders/RolesSeeder.php:162`) | Lo tienen jefatura, supervisión y administración | Decidir quién ve lo nuevo (§8) |

Librería de mapas: `maplibre-gl` ^6.9.0 (`package.json:52`). Callejero propio: tabla `calles` y
`database/data/calles-graneros.geojson` (vías con nombre de OpenStreetMap). El mapa de la sala usa teselas
raster de los servidores de OpenStreetMap; la denuncia pública usa teselas propias (`public/teselas/`).

## 2. Marcas de tiempo: cuáles existen y cuán fiables son

Todas están en `incidentes` y las escribe `App\Services\Despacho\Despachador` con la hora **del servidor**.

| Momento | Columna | Quién la escribe | Fiabilidad |
|---|---|---|---|
| Entra el aviso | `created_at` | Al registrar (denuncia, llamada, cámara, pánico) | Buena, con dos sesgos: (a) es la hora de registro, no la de la llamada; (b) una denuncia ciudadana puede contar un hecho pasado (`cuando = otro`, `ocurrido_en`) y nace «por confirmar»: su espera incluye el tiempo hasta que la sala la confirma, y ese paso no tiene columna propia (sólo queda en la bitácora) |
| Se asigna | `asignado_en` | `Despachador::asignar()` (`Despachador.php:188`) | Es la **última** asignación: al devolver a la cola se borra (`:122`, `:716`) y al reasignar se reescribe. La primera asignación sólo está en la bitácora (`activity_log`, canal `despacho`), que se purga a los 365 días (`routes/console.php:138`) |
| El teléfono recibió | `recibido_en` | El APK al bajar el incidente (`PatrulleroController.php:568`) | Técnica, no operativa |
| La patrulla acepta | `aceptado_en` | Toque en el APK (`Despachador.php:282`) | Declarada |
| **Llega** | `en_sitio_en` | Toque «En sitio» en el APK, o la sala/el panel en su nombre (`Despachador.php:301`, `IncidentesTable.php:843`) | **Declarada, no comprobada.** No se cruza con el GPS. Si la patrulla toca sin señal, la acción espera en la cola del APK y el servidor estampa la hora en que le llega, no la del toque (no encontré que el teléfono mande su propia hora; no lo revisé exhaustivamente). Puede marcarse antes o después de la llegada real |
| Se cierra | `resuelto_en` | `Despachador::resolver()` (`:331`) | Buena. Sólo existe si el caso se resolvió; uno cancelado tiene `cancelado_en` |
| Llegada de un apoyo | — | — | **No existe**: `incidente_apoyos` guarda `asignado_en` y nada más |

Consecuencias para el diseño:

- La «llegada» se muestra, pero la pantalla tiene que decir que es declarada. No se inventa una llegada por GPS:
  cruzar `posiciones_vehiculo` con la ubicación del incidente es posible, pero es otro indicador (y vigila a
  funcionarios identificados: materia laboral además de dato personal).
- Las marcas al revés (reloj corrido, corrección a mano) ya se descartan; se mantiene.
- `ArmadorDeCronologia` (`/tmp/ai-worktrees/seguridad-vista-unica-del-caso/app/Support/Caso/ArmadorDeCronologia.php`)
  no está en esta rama y lee caso por caso desde la bitácora: sirve para la ficha, no para agregar. No se depende de él.

## 3. Tiempos de respuesta

**Qué se muestra.** Las dos tablas actuales (por franja y por tipo) con un tercer grupo de columnas,
«Hasta el cierre» (del aviso a `resuelto_en`): casos, mediana y P90. El texto dice que el cierre cuenta sólo
resueltos y que la llegada es declarada. Sin gráficos: son tablas, así que no hace falta alternativa.

**De dónde sale.** Una sola consulta sobre `incidentes` que trae cuatro enteros por aviso asignado
(tipo, hora, y las tres duraciones); percentiles en PHP con el método ya usado (`TiemposDeReaccion::percentil()`).
Sin N+1. El resultado se guarda 10 minutos en caché por rango (cierra la deuda T2-1); sólo cifras y nombres de tipo.

**Lo que NO entra en la primera etapa, y por qué:**

- **Por sector.** No hay sectores: `calles.sector` existe (`2026_09_22_110000_crear_calles.php:28`) pero nadie la
  llena, el GeoJSON no la trae y el incidente no guarda calle ni sector, sólo dirección en texto y coordenadas.
  Falta que la Dirección diga cuáles son los sectores (§8, pregunta 1).
- **Por turno.** «Turno» en este sistema es la salida de una patrulla con su dotación (`Turno`). Un cuadro de
  tiempos por turno es, en la práctica, un cuadro por funcionarios identificables. Lo que hay hoy es por franja
  horaria (madrugada, mañana, tarde, noche), que responde «¿a qué hora se espera más?» sin apuntar a nadie.
  Falta decidir qué se quiso decir (§8, pregunta 2).
- **Filtro por días.** Hoy es por meses porque el cumplimiento es mensual. Pasarlo a días es barato, pero mezcla
  dos granularidades en una pantalla; se deja para cuando se pida.

## 4. Concentración de incidentes (etapa 2)

**Qué se muestra.** Una página del panel «Concentración de incidentes» con filtros (tipo, franja, rango de
fechas) y **siempre una tabla**: zona, casos, porcentaje del total, tipo más frecuente. El mapa es un apoyo
visual de esa misma tabla, no el único portador del dato.

**Agregación mínima.** Nada de puntos. Se cuenta por celda en la base (`GROUP BY ROUND(latitud, 3), ROUND(longitud, 3)`,
~110 m, el mismo redondeo de `cobertura()` y de la vista muro) o por sector si la Dirección los define. Una celda
con menos casos que el umbral no se dibuja ni se lista: se suma a una fila «Zonas con menos de N casos». Umbral
propuesto: 5, el mismo del tablero. Cada celda se nombra por la calle del callejero más cercana a su centro, nunca
por una dirección.

**Mapa.** MapLibre (ya instalado), sin servicios externos: las celdas son polígonos coloreados que arma el
servidor, y de fondo las teselas propias (`public/teselas/`) o, si no están en el servidor, el trazado de
`calles-graneros.geojson`. Ninguna coordenada de denuncia sale del servidor municipal.

**Choque con una decisión vigente.** El 2026-10-02 César decidió que «el mapa operativo vive sólo en la consola»
y que el panel no tiene mapas (`MapasDelPanelTest`). Un mapa nuevo en Filament la contradice. Dos caminos:
(a) en el panel sólo la tabla, y el mapa agregado como capa nueva en el mapa de la sala; (b) excepción explícita
para un mapa estadístico en el panel. Se propone (a) (§8, pregunta 3).

**Hallazgo aparte.** La capa de calor que ya existe manda al navegador la coordenada exacta de cada incidente
a quien tenga `ver_capas_del_mapa`. Con zoom alcanza para ubicar un domicilio. Conviene pasarla a la misma
agregación por celda con umbral, se haga o no esta etapa.

## 5. Informe mensual en PDF (etapa 3)

**Qué trae.** Un mes cerrado: total de avisos y variación contra el mes anterior, tiempos (mediana y P90 de los
tres tramos, por franja y por tipo), cumplimiento del plazo, y la tabla de zonas. Todo sale de los mismos servicios
de las etapas 1 y 2, así el PDF y la pantalla no pueden decir cosas distintas. Sólo agregados y con el mismo mínimo
de casos: ningún nombre, folio, dirección ni coordenada.

**Con qué.** `barryvdh/laravel-dompdf`, que ya está instalada: no se agrega dependencia. Vista Blade propia, tipografía
incluida en dompdf, recursos remotos desactivados. Los gráficos, si los hay, como barras hechas con tablas.

**Cómo se genera.** Un comando programado el día 1 (`routes/console.php`) que encola un trabajo; el PDF queda en el
disco privado y se descarga desde el panel con permiso. Se propone **no** mandarlo adjunto por correo: sólo un aviso
de que está listo (§8, pregunta 5).

**Límite conocido.** dompdf no produce PDF etiquetado (PDF/UA). Si el informe se publica (Concejo, transparencia),
el Decreto N°1/2015 pide un formato accesible: la misma información queda disponible como página del panel y como
planilla, y eso hay que decirlo en el propio informe.

## 6. Reglas comunes

- **Interruptor:** `tablero-de-gestion-ampliado`, apagado por defecto. Apagado, el tablero queda exactamente como hoy.
  Las tres etapas cuelgan del mismo interruptor.
- **Permisos (Shield):** la etapa 1 no agrega ninguno (usa `page_tablero_de_gestion`). Las etapas 2 y 3 traen
  permiso propio con `HasPageShield` y su test candado «sin permiso no se ve ni en el menú».
- **Rendimiento:** conteos con `GROUP BY` en la base, percentiles en PHP sobre enteros, caché de 10 minutos por
  rango en Redis.
- **Migraciones:** la etapa 1 no trae. Los sectores (si se definen) serían una tabla nueva y una columna nueva en
  `incidentes`, ambas aditivas.

## 7. Alternativas descartadas

- **Percentiles en SQL** (`PERCENTILE_DISC`): en MariaDB es función de ventana, no agrega por grupo, y ata el cálculo
  al motor. Ya descartado en el servicio actual.
- **Tabla de hechos precalculada** (resumen diario): son cientos de avisos al mes; el caché de 10 minutos alcanza.
- **Sector = calle más cercana:** `calles` guarda un solo centro por nombre de calle; una calle larga cruza media comuna.
- **Sector = texto de la dirección:** texto libre, y agrupar por dirección identifica domicilios.
- **Llegada calculada por GPS:** es otro dato, no reemplaza al declarado, y es vigilancia de trabajadores.
- **Mapa con teselas o geocodificador externos:** fuera por Ley 21.719.
- **Otra librería de PDF o de gráficos:** dompdf ya está; las tablas bastan.
- **Caché del cumplimiento mensual:** es un solo `GROUP BY`, y su resultado lleva fechas como objetos.

## 8. Preguntas abiertas para César

1. **Sectores.** ¿Qué es un «sector» para la Dirección: cuadrantes, unidades vecinales, poblaciones? ¿Puede
   entregar los límites (un mapa o una lista de calles por sector)? Sin eso, la zona es la celda de ~110 m.
2. **«Por turno».** ¿Franja horaria (lo que ya hay), jornada (mañana/tarde/noche de la dotación) o cada salida de
   patrulla? Lo último mide a funcionarios identificables: requeriría el visto bueno de Jurídica.
3. **Mapa en el panel.** ¿Tabla en el panel y mapa agregado en la sala (propuesto), o excepción a la decisión del
   2 de octubre para un mapa estadístico en Filament?
4. **Quién ve qué.** Propuesta: tiempos, jefatura y supervisión (como hoy); concentración por zona, jefatura y
   administración; informe mensual, sólo jefatura y administración. ¿Supervisión ve el mapa?
5. **Informe.** ¿Quién lo recibe y cómo: descarga desde el panel con aviso por correo (propuesto) o adjunto?
   ¿El Concejo lo recibe de la Dirección o directo del sistema? ¿Se publica?
6. **Umbral por celda.** ¿5 casos, igual que el tablero, o más alto para el mapa?
7. **Denuncias de hechos pasados.** ¿Los avisos con `cuando = otro` cuentan en los tiempos de respuesta, o se
   separan? Hoy cuentan y alargan la mediana.
8. **Capa de calor actual.** ¿Se corrige ya (agregación y umbral) como arreglo aparte?
9. **Plazos.** Los minutos del plazo de la sala (`config/avisos.php`) siguen sin confirmar por la Dirección; el
   informe al Concejo los mostraría como compromiso.
