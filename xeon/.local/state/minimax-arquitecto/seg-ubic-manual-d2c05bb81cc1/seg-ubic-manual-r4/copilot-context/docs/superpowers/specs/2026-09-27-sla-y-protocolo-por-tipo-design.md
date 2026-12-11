# SLA propio y protocolo por tipo de incidente

Fecha: 2026-09-27 · Backlog ítem `docs/superpowers/backlog/2026-09-23-sala-y-ecosistema-ideas.md:161`.

## Qué

Cada `TipoIncidente` puede llevar su propio SLA (los cuatro plazos que hoy son un único juego
global en `config/avisos.php`) y un texto corto de protocolo que el operador lee en la ficha del
incidente. Un tipo sin SLA propio sigue midiéndose con el global, exactamente como hoy: esta tarea
es aditiva, nunca cambia el comportamiento de un tipo que no se edita.

## Por qué

Hoy `App\Support\Consola\PlazoDeLaSala` y `resources/js/consola/sala/sla.ts` miden TODOS los
incidentes contra el mismo juego de umbrales (`panico_min`, `denuncia_min`, `sin_atender_min`,
`asignado_min`), leídos de `config/avisos.php`. En la práctica una «riña» y un «ruido molesto» no
deberían tener la misma urgencia de asignación, y hoy no hay forma de decirlo sin tocar la
configuración global (que afecta a todos los tipos a la vez). El protocolo («qué hacer primero»)
tampoco existe: hoy sólo hay `ayuda` (para el vecino, en el formulario de denuncia) y nada para el
operador en la sala.

## Datos

Migración sobre `tipos_incidente` (columnas NULLABLE a propósito: NULL es la señal «usa el
global», no un cero, y ningún tipo existente cambia de comportamiento al aplicarse):

| Columna | Tipo | Notas |
|---|---|---|
| `sla_panico_min` | `unsignedSmallInteger`, nullable | Igual que `avisos.escalar.panico_minutos` |
| `sla_denuncia_min` | `unsignedSmallInteger`, nullable | Igual que `avisos.escalar.denuncia_minutos` |
| `sla_sin_atender_min` | `unsignedSmallInteger`, nullable | Igual que `avisos.escalar.sin_atender_minutos` |
| `sla_asignado_min` | `unsignedSmallInteger`, nullable | Igual que `avisos.escalar.asignado_minutos` |
| `protocolo` | `text`, nullable | Texto corto para el operador; el tope de longitud lo pone el formulario (2000), no la columna |

SQL de revisión en `docs/migraciones/2026-09-27-sla-propio-y-protocolo-tipos-incidente.sql.txt`.
No se aplica sola a producción.

### Resolución null → global

`App\Data\Consola\Sala\UmbralesDeSlaData::paraTipo()` (nuevo método estático) recibe los cuatro
valores posibles del tipo (`?int` cada uno, pueden venir todos, algunos o ninguno en null) y un
`UmbralesDeSlaData` global opcional (por defecto `desdeConfig()`), y devuelve un `UmbralesDeSlaData`
completo aplicando `??` campo a campo. `PlazoDeLaSala::paraIncidente()` pasa a usar
`UmbralesDeSlaData::paraTipo($incidente->tipo?->sla_panico_min, …)` en vez de `desdeConfig()` a
secas: el «Enterado» de un vencido (`EnteradoDeAlertaController`) ya mide con las reglas del tipo
sin cambiar su propia firma.

`resources/js/consola/sala/sla.ts` gana `resolverUmbrales(incidente, umbralesGlobales): Umbrales`,
el mismo cálculo, y `evaluarSla()` la llama internamente: los cuatro sitios que ya invocan
`evaluarSla(incidente, sala.umbrales, ahora)` (`TarjetaDeIncidente`, `MapaVivo`, `alertas.ts`,
`filtros.ts`) siguen pasando el umbral **global** sin saber nada de tipos; la resolución ocurre
adentro, a partir de los campos `sla_*_min` que ahora trae `Incidente` (generados desde
`IncidenteDeSalaData`).

**Paridad PHP↔TS**: se extiende `tests/fixtures/plazos-de-la-sala.json` con una sección
`resolucion` (casos `{nombre, tipo: {sla_panico_min, sla_denuncia_min, sla_sin_atender_min,
sla_asignado_min}, esperado: Umbrales}`), corrida por `PlazoDeLaSalaTest` (PHP) y `sla.test.ts`
(Vitest), igual que el patrón ya usado para `evaluar()`.

### Data classes y tipos generados

- `IncidenteDeSalaData` (la tarjeta) gana `sla_panico_min`, `sla_denuncia_min`,
  `sla_sin_atender_min`, `sla_asignado_min` (los cuatro `?int`, tal cual vienen del tipo — SIN
  resolver contra el global: la resolución es responsabilidad de quien mide el plazo, no del dato).
  `ArmadorDeSala::armar()` ya carga la relación `tipo`, así que no hay consulta nueva.
- `FichaDeIncidenteData` (Task 3, el modal) gana `protocolo: ?string`, leído de
  `$incidente->tipo?->protocolo` en `ArmadorDeFicha::armar()`.
- Los tipos de TypeScript se regeneran con `npm run types:generate` (nunca a mano);
  `TiposGeneradosAlDiaTest` lo cobra.

## Panel Filament

`TipoIncidenteForm` gana cinco campos, todos opcionales (vacío = usa el global):

- Cuatro `TextInput::numeric()` para los `sla_*_min`, con `->minValue(1)` y `->maxValue(1440)` (24
  horas: un SLA de incidente no tiene sentido más allá de un día, y evita que un typo de un
  operador deje un plazo de años) — enteros positivos, tope razonable, como pide el encargo.
- Un `Textarea::make('protocolo')` con `->maxLength(2000)` y ayuda de que lo ve el operador en la
  ficha, nunca el vecino.

La Policy existente (`TipoIncidentePolicy`, ya cablea `create_tipo_incidente` /
`update_tipo_incidente`) **no cambia**: son columnas nuevas del mismo modelo, no un recurso ni una
página nueva, así que no aplica Shield (`HasPageShield`/`HasWidgetShield` son para páginas y
widgets, no para campos de un formulario existente).

## Sala: dónde se ve el protocolo

`FichaDeIncidente.tsx` (el modal de la ficha) agrega una sección «Protocolo» entre el relato y los
antecedentes, sólo si `ficha.protocolo` no es null/vacío. Texto plano, `whitespace-pre-wrap` igual
que el relato. No se toca `atajos.ts`, `AyudaDeAtajos.tsx` ni `LeyendaDelMapa.tsx` (pedido explícito
del encargo: son de otra sesión en paralelo).

## Privacidad (Ley 21.719)

El SLA y el protocolo son configuración del catálogo, redactada por la jefatura antes de que exista
un incidente concreto: igual que `ayuda` y `desvio_a` (migración 2026-09-22), no puede llevar datos
de una persona real porque se escribe sin saber a quién va a aplicarse. Límite editorial, no
técnico — documentado en el `helperText` del formulario, mismo patrón que el resto del catálogo.

## Accesibilidad

`TextInput`/`Textarea` de Filament ya traen label asociado y error en texto (no sólo color) por
convención del panel; nada nuevo que verificar ahí. En la ficha, la sección «Protocolo» es un
`<section>` con `<h3>` igual que «Relato» y «Antecedentes»: mismo patrón de encabezados que ya usa
el lector de pantalla para navegar la ficha.
