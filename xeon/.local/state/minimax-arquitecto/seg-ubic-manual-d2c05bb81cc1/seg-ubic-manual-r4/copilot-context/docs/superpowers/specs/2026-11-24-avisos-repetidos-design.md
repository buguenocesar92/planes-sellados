# F3 — Detectar avisos repetidos (diseño)

Fecha: 2026-11-24. Pedido por César. Rama `feature/claude-avisos-repetidos-20261124` desde `origin/develop` (ef1f1e7f).

## Objetivo

Cuando entra un aviso (ciudadano o de patrulla), la central ve una **propuesta** de agruparlo con los incidentes
ABIERTOS del mismo tipo o de un tipo afín, a menos de `radio_m` (200 m por omisión) y `ventana_min` (30 min por
omisión) de él. Nunca se agrupa solo: agrupa un operador con `agrupar_incidente`, con confirmación explícita, y queda en
`activity_log` (`log_name=despacho`, `description=agrupacion`, que ya escribe `Despachador::agrupar()`).

## Qué existe hoy (develop, #292 y #294) y en qué difiere F3

Hay dos mecanismos que hoy no se hablan:

| | `AgrupadorDeIncidentes::candidatos()` (panel Filament) | `PosibleMismoHecho::de()` (ficha de la consola) | F3 |
|---|---|---|---|
| Dónde | modal «Agrupar con otro incidente» de `IncidentesTable` | sección «Posible mismo hecho» de la ficha | las dos |
| Iniciativa | el operador abre el modal y elige | se muestra sola al abrir la ficha | se muestra sola |
| Mismo tipo | **en cualquier lugar** | a ≤ 200 m | a ≤ radio |
| Otro tipo | **cualquier tipo** a ≤ 300 m | nunca | **solo afines**, a ≤ radio |
| Ventana | ± 6 **horas** | ± 60 min | ± 30 min |
| Estados | solo abiertos, sin agrupar | todo menos Cancelado (ofrece **Resueltos** y agrupados) | solo abiertos, sin agrupar |
| Alcance (Gestión de riesgo) | sí (`AlcanceDeIncidentes::aplicar`) | **no** (no hacía falta: mismo tipo = mismo grupo) | sí: con afines entre grupos hace falta |
| Pánico | excluido (turno y tipo) | excluido solo por `turno_origen_id` | excluido por turno y por tipo |
| Acción | agrupar | solo «No es el mismo hecho» (descartar) | descartar **y agrupar con confirmación** |

F3 no inventa una tercera vía: **la ficha de la consola pasa a usar el criterio F3** (un detector nuevo, compartido) y
gana el botón «Agrupar»; el **panel conserva sus candidatos amplios** (son la lista de lo que *se puede* agrupar) y
marca primero, y preselecciona, los que F3 *propone*. La ejecución sigue siendo `AgrupadorDeIncidentes`, que ya valida
todo de nuevo bajo bloqueo en `Despachador::agrupar()`. `Despachador` **no se toca**.

Invariante: toda propuesta F3 es también candidato de `AgrupadorDeIncidentes::esCandidato()` (el detector filtra por
él), así que agrupar una propuesta nunca choca con «El principal no es candidato», aunque alguien configure F3 más
ancho que la agrupación.

## Decisiones

1. **Un detector compartido** (`App\Services\Despacho\DetectorDeAvisosRepetidos`): consulta acotada, sin estado
   (Octane), con el operador como parámetro explícito para el alcance. Lo usan la ficha y el panel.
   - Alternativa descartada: endurecer `AgrupadorDeIncidentes::candidatos()`. Cambiaría lo que el panel permite agrupar
     y lo que `Despachador` revalida (`esCandidato`), que es de otra rama (`aviso-proximidad`) y de #292/#294.
   - Alternativa descartada: persistir propuestas al crear el aviso (listener en cola + tabla). Se ponen viejas en
     cuanto el otro caso se cierra o se agrupa, y obligan a invalidar. Calcular al leer es exacto y la consulta es barata.
2. **Tipos afines en `config/despacho.php`** (`mismo_hecho.afines`), como **lista de grupos de códigos**: cada grupo es
   un conjunto de tipos afines entre sí, simétrico por construcción.
   - Por qué no una tabla: no hay pantalla para mantenerla, exigiría migración, recurso Filament y auditoría propia, y
     la afinidad cambia muy rara vez. En config queda versionada y revisada en el PR. Los códigos son estables (los
     siembra `TiposIncidenteSeeder` con `updateOrCreate` por `codigo`); un test exige que todo código de `afines` exista
     en el seeder.
   - Por qué no el `grupo` del tipo: es demasiado ancho («Personas» junta VIF, delito sexual y riña; «Emergencias» junta
     inundación e incendio).
   - Valor inicial conservador: `robo`/`hurto`, `incendio_estructural`/`incendio_pastizal`,
     `ruidos_molestos`/`consumo_via_publica`, `arbol_o_cable_caido`/`dano_por_sismo`. VIF y delito sexual no son afines
     de nada a propósito.
3. **Umbrales**: `mismo_hecho.radio_m` = 200, `ventana_min` = 30, `maximo` = 5, con variables opcionales
   `DESPACHO_AVISOS_REPETIDOS_RADIO_M`, `..._VENTANA_MIN`, `..._MAXIMO` (`VariableDeEntorno::entero`). César pidió que
   fueran configurables por despliegue; esto reemplaza el «sin variable de entorno a propósito» anterior.
4. **Consulta espacial**: la tabla usa `latitud`/`longitud` DECIMAL(10,7), no POINT. Se filtra en la base por
   `tipo_incidente_id IN (...)` + `created_at BETWEEN` (índice `incidentes_tipo_incidente_id_created_at_index`), luego
   la caja (bounding box, índice `[latitud, longitud]`), con `LIMIT 200` y orden por cercanía en el tiempo; la distancia
   exacta se calcula en PHP con `Geo::distanciaEnMetros()`. Columnas explícitas y `with('tipo:id,codigo,nombre,grupo')`:
   una consulta para los candidatos, sin N+1. **No hace falta migración**: los índices ya existen.
5. **Sin coordenadas**: se mantiene la regla actual de la ficha (misma dirección escrita normalizada), **solo para el
   mismo tipo**. Un afín exige coordenadas en los dos.
6. **Alcance**: el detector aplica `AlcanceDeIncidentes::aplicar($consulta, $operador)`. Gestión de riesgo no entra a
   la consola (`SoloOperacionDeLaCentral`), pero el panel sí: ahí el detector también recibe a la persona.
7. **Datos personales**: la propuesta lleva solo id, folio, tipo, estado, dirección del hecho, hora, distancia y si es
   afín. Nunca relato, nombre, RUT, teléfono ni correo del reportante (la consulta ni los selecciona).
8. **Agrupar desde la ficha**: `POST /consola/sala/incidentes/{incidente}/mismo-hecho/{otro}/agrupar` con
   `confirmado: true` obligatorio (422 sin él). Exige `agrupar_incidente`, `view` de los dos (403), que el par sea
   propuesta vigente (409) y delega en `AgrupadorDeIncidentes::agruparEnLote([$incidente, $otro])`: el más antiguo queda
   de principal y un pánico nunca es principal (la regla ya está ahí). En la UI la confirmación es en dos pasos dentro de
   la misma fila (la ficha ya es un `<dialog>`; un modal encima rompe la trampa de foco).
9. **Interruptor**: todo sigue detrás de `sugerencia-de-mismo-hecho` (apagado por omisión). Con él apagado, el panel se
   comporta exactamente como hoy.

## Cambios conscientes de comportamiento

- La ficha deja de ofrecer avisos **Resueltos** y **ya agrupados** como «posible mismo hecho»: no se pueden agrupar.
- La ventana por omisión de la ficha pasa de 60 a 30 min.
- El texto de la sección cambia de «el sistema no une ni cierra nada» a «Nada se agrupa sin que lo confirmes».

## Riesgos

- IDOR: un operador de la consola pide agrupar con un `{otro}` fuera de su alcance → `Gate::authorize('view')` antes
  de cualquier escritura (403), y `AgrupadorDeIncidentes` lo revalida.
- Carrera: dos operadores agrupan el mismo par → la segunda petición cae en `AgrupacionInvalida` (409), no en 500.
- Rendimiento: una sola consulta con tope, sin consultas por candidato.

## Fuera de alcance

Agrupación automática, persistir propuestas, notificar por Telegram o Reverb al entrar un aviso, cambiar la consulta
de `AgrupadorDeIncidentes::candidatos()` o la validación de `Despachador`, pantalla para administrar afinidades.
