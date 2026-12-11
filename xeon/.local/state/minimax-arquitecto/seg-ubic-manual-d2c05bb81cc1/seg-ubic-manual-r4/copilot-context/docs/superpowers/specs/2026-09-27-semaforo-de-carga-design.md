# Semáforo de carga de la sala

Fecha: 2026-09-27 · Estado: **implementado** · Rama `fase4-completar`.

Cubre el ítem del backlog `docs/superpowers/backlog/2026-09-23-sala-y-ecosistema-ideas.md:105`
(«Semáforo de carga: incidentes abiertos por patrulla disponible, con un aviso de "saturación" para
pedir refuerzo»), listado como P1 en
`.superpowers/sdd/funcionalidades-faltantes-2026-09-27.md`.

## Qué

Un indicador en `BarraDeSala` (`/consola/sala`) que dice, en todo momento, qué tan cargada está la
central: cuántos incidentes abiertos hay por cada patrulla `disponible` ahora mismo, en tres
niveles — **Normal**, **Exigida**, **Saturada** — con texto e ícono (nunca solo color).

## Por qué

El operador ve la cola y el mapa, pero no tiene una lectura rápida de si la central está al límite.
Con la central saturada (muchos incidentes, pocas patrullas libres), conviene pedirle refuerzo a
Jefatura antes de que se acumulen los SLA vencidos. El semáforo no decide nada por sí mismo: sólo
hace visible una relación que hoy hay que calcular a ojo.

## Cálculo

`patrullas_disponibles` = patrullas con turno abierto y `estado_despacho` crudo `disponible` (el
mismo criterio que ya usa `contar()` en `sala/store.ts` para el contador «Patrullas disponibles»:
NO el `estado_despacho_para_mostrar` de H5, que es sólo para pintar el mapa).

`incidentes_abiertos` = todos los incidentes que la sala tiene cargados (sin confirmar + pendientes
+ en curso: son, por construcción del store, los únicos que quedan en `estado.incidentes`).

- Sin patrullas disponibles: **Saturada** si hay algún incidente abierto, **Normal** si no hay
  ninguno (no hay carga que atender).
- Con patrullas disponibles: `ratio = incidentes_abiertos / patrullas_disponibles`.
  - `ratio >= saturada_por_patrulla` → **Saturada**.
  - `ratio >= exigida_por_patrulla` → **Exigida**.
  - si no → **Normal**.

Umbrales en `config/avisos.php` → `carga.exigida_por_patrulla` (por defecto 1) y
`carga.saturada_por_patrulla` (por defecto 2), como el resto de `avisos.escalar`: un punto de
partida razonable, no una política aprobada por la Dirección de Seguridad Pública.

El cálculo real vive en `App\Support\Consola\CargaDeLaSala::evaluar()`, con las MISMAS reglas que
`resources/js/consola/sala/carga.ts` (`evaluarCarga()`). Es la misma idea que ya usa el SLA
(`PlazoDeLaSala` / `sla.ts`): el servidor fija la regla, el cliente la repite con lo que ya tiene en
el store — sin pedir nada nuevo y sin esperar un evento propio de Reverb, así que el semáforo se
mueve al instante con cada incidente creado/cerrado y cada cambio de `estado_despacho` que ya llega
por `patrulla/posicion`.

## Dato que viaja

`App\Data\Consola\Sala\UmbralesDeCargaData` (nuevo), con `exigida_por_patrulla` y
`saturada_por_patrulla`. Se agrega como `umbrales_carga` a `SalaData` (que arma `ArmadorDeSala`), y
viaja tanto en la carga inicial (`Inertia::render('Sala', ...)`) como en cada reconciliación
(`GET /consola/sala/estado`). No es un dato personal: son dos números de configuración.

En el cliente, `Sala.umbrales_carga` es **opcional** (mismo tipo hecho a mano que el resto de
`sala/tipos.ts`, no el generado): si no llega —una versión vieja de la página cacheada, o un test que
no lo declara— el store cae a los valores por defecto (1 y 2, los mismos que trae `config/avisos.php`
sin variables de entorno), nunca a `undefined`.

## Permisos

Ninguno nuevo: el semáforo vive en la misma `BarraDeSala` que ya exige `view_any_incidente`
(`SalaController::sala()`/`estado()`). No hay Filament de por medio (no es una página ni un widget).

## Privacidad (Ley 21.719)

Cero datos personales: sólo cuenta incidentes y patrullas, ninguno con nombre, dirección exacta ni
identidad. Los mismos números que ya viajan en `SalaData.incidentes`/`patrullas`.

## Accesibilidad (WCAG 2.2 AA)

- El color nunca es el único portador: cada nivel lleva texto («Normal» / «Exigida» / «Saturada») y
  una forma (`●` / `▲` / `■`, el mismo vocabulario que ya usa `sla.ts` para sus niveles).
- Colores reutilizados de `TarjetaDeIncidente.tsx` (`CLASE_DE_NIVEL`), ya verificados en este
  código en claro y oscuro: `text-green-800`/`dark:text-green-300` (Normal),
  `text-amber-800`/`dark:text-amber-300` (Exigida), `text-red-800`/`dark:text-red-300` (Saturada).
- `role="status"` con `aria-label="Carga de la sala"` (mismo patrón que «Estado de la conexión» en
  la misma barra): sólo re-anuncia cuando el TEXTO del nivel cambia, porque es lo único que hay
  dentro de la región viva — el detalle numérico (cuántos incidentes, cuántas patrullas) va en un
  `<span>` aparte, fuera de la región viva, visible siempre pero sin disparar un anuncio en cada
  incidente nuevo (mismo criterio que la hora de «Última actualización» en la propia `BarraDeSala`).
- Sin animación, sin `title` (tooltip no accesible en móvil): el detalle es texto normal, siempre
  visible.

## Fuera de alcance

- No dispara ninguna acción automática (no pide refuerzo solo): sólo informa. Pedir apoyo sigue
  siendo una decisión del operador o de Jefatura.
- No hay Filament de por medio: no aplica el checklist de permisos de página/widget del `CLAUDE.md`
  del repo.
