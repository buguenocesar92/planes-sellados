# Checklist de salida del turno

Fecha: 2026-09-27 · Estado: **en implementación** · Rama `fase4-completar`.

Funcionalidad P3 del encargo de tanda 2
(`.superpowers/sdd/funcionalidades-faltantes-2026-09-27.md`).

## Qué

Antes de salir a patrullar, el patrullero confirma en el APK una lista corta de siete ítems:
radio, chaleco, luces y sirena, combustible sobre un mínimo, botiquín, extintor y odómetro. Cada
ítem es un sí/no («está» / «falta»). Se envía una sola vez por turno (reenviar sobrescribe el
registro anterior: no es un historial de revisiones, es el estado vigente de ESTE turno).

## Por qué

Hoy la dotación sale a la calle sin dejar constancia de si el equipamiento básico está completo.
Cuando falta algo (la sirena no prende, no hay botiquín) nadie se entera hasta que hace falta y ya
es tarde. Dejarlo registrado le da a la jefatura visibilidad sin agregar un trámite de papel.

## Decisión: registra, no bloquea

La checklist **no impide iniciar el turno ni salir a patrullar**. Un vehículo con el chaleco
faltante sigue siendo el único disponible cuando hay una emergencia: bloquear la salida cambiaría
"salió sin chaleco, y quedó registrado" por "no pudo salir a la emergencia", que es peor. El
servidor sólo registra lo que el patrullero reporta y, si falta algo CRÍTICO (radio o chaleco),
avisa al supervisor — la decisión de salir igual la sigue tomando la dotación.

No es una migración de "abrir turno": el turno lo abre la central (`Turno::abrir()`, desde el
panel) asignando vehículo y dotación; el patrullero no tiene ese paso en el APK. La checklist
cuelga del turno ya abierto, como confirmación de que salió a la calle en condiciones — el mismo
punto donde hoy vive el odómetro de CIERRE (`PatrulleroController::cerrarTurno()`,
`odometro_final` + foto). El ítem "odómetro" de esta checklist reutiliza ese mismo patrón de
confirmación simple (sí/no si el odómetro se revisó y quedó anotado), no agrega una segunda
captura de foto+número: la lectura numérica sigue viviendo sólo en el cierre.

## Datos

Columna `checklist_salida` (JSON, nullable) en `turnos`
(`2026_09_27_190000_agregar_checklist_salida_a_turnos`): un objeto con las siete claves booleanas
más `registrada_en` (ISO 8601). `null` significa "todavía no se registró" — no se distingue de un
turno anterior a este cambio, que es exactamente el mismo caso ("no hay checklist para este
turno").

`Turno::ITEMS_CHECKLIST_SALIDA` es la lista fija y única de claves (servidor, panel y app
comparten el mismo orden); `Turno::ITEMS_CRITICOS_CHECKLIST_SALIDA` (`radio`, `chaleco`) decide
qué dispara el aviso.

## Endpoint

`POST /api/patrullero/checklist-salida`, dentro del mismo grupo de middleware que el resto de la
API de terreno (`auth:sanctum`, `SoloHabilidadDeTerreno`, `SoloPatrulleroConTurno`, `throttle:120,1`),
más un tope propio de 6 por minuto con prefijo propio (`throttle:6,1,checklist-de-salida`): cada envío
con una falta crítica puede notificar a toda la supervisión, y 120 por minuto sería una vía para
inundarla:
sin IDOR porque el turno se resuelve del usuario autenticado (dotación del turno abierto), nunca
de un `turno_id` que mande el cliente — mismo patrón que `turno.cerrar` y `disponibilidad`.
Valida que las siete claves lleguen y sean booleanas (`ValidationException` si falta alguna o si
llega algo que no sea `true`/`false`).

Si `radio` o `chaleco` llegan en `false`, se notifica (`AvisoDeChecklistIncompleta`, canal
`database`) a supervisores y administradores: **no** se agrega a la política de tiempo real
(`PoliticaDeAvisos`/`Aviso`, pensada para el flujo de incidentes con escalamiento y roles fijos);
es un aviso informativo sin escalamiento ni SLA, así que vive aparte. Reenviar la misma
checklist con las mismas faltas críticas no vuelve a avisar: sólo avisa cuando el conjunto de
faltas críticas cambia y no está vacío.

## Panel

El supervisor lo ve en el Infolist del turno (`TurnoInfolist`): una sección con los siete ítems
(icono + texto, nunca sólo color) y, si falta algo crítico, una nota en rojo. Sin checklist
registrada, la sección dice "Sin checklist de salida registrada" en vez de desaparecer — que la
ausencia de dato sea visible es parte del punto.

## Privacidad y permisos (Ley 21.719)

Sin datos personales: son siete banderas de equipamiento y una fecha. El Infolist ya vive detrás
de los permisos existentes del recurso de Turnos (Filament + Shield); esta sección no agrega un
permiso nuevo porque no expone nada que ese recurso no exponga ya.

## Accesibilidad

Los siete ítems son casillas con `<label>` propio (no sólo texto flotante), área táctil ≥ 44×44
(app de terreno = interfaz de campo) y el estado "falta" se comunica en texto, no sólo con color,
tanto en el APK como en el Infolist.

## Tipos

`resources/app-terreno/tipos.ts` se actualiza a mano (no se generan desde Data classes: §3.6 de
la Fase 3, `ContratoDeTiposDeTerrenoTest`): `Patrulla.checklist_salida: ChecklistDeSalida | null` y
la interfaz `ChecklistDeSalida` con las siete claves + `registrada_en`.
