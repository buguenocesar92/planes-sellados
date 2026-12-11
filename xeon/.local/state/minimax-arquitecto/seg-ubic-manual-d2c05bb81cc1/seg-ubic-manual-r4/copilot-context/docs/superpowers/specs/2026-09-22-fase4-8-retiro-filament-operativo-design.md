# Fase 4.8 — Retiro de Filament operativo · Documento de diseño

Fecha: **2026-09-22** · Repo `seguridad-graneros` · Rama `fase4-completar`.

**Fuente del alcance:** análisis de brechas, sección (D) **Fase 4.8**: F4-70, F4-71 y el apagado
definitivo del interruptor de las páginas operativas.

**Plan de ejecución:** `docs/superpowers/plans/2026-09-22-fase4-8-retiro-filament-operativo.md`.

**Depende de:** 4.2, 4.4 y 4.6 **en producción y usadas un mes** (decisión B de César: las páginas
operativas de Filament son el respaldo durante ese mes). **No se arranca antes.** F4-71 sí puede
hacerse hoy: es administración y se queda en Filament.

---

## 1. Objetivo

Dejar **una sola superficie por rol**: el operador entra y ve solo la consola; el supervisor ve la
consola y, en Filament, lo que administra (relevo, reportes de turno, reasignación); jefatura y
administrador siguen en Filament y abren la consola en modo pared, solo lectura.

## 2. Alcance

### El interruptor `consola-react` (nace en la entrega 1 de la consola; aquí se retira)

- Lo define `docs/superpowers/specs/2026-09-22-consola-tiempo-real-design.md` §7: nace
  **apagado**; al encenderlo, `Despacho`, `MapaOperativo` y `ResumenOperativo` dejan de
  registrarse en la navegación y responden 403, y `homePath()` manda a operador y supervisor a
  `/consola/sala`. Apagarlo devuelve todo como hoy: **ese es el respaldo durante el mes**.
  > **Nota (2026-09-26):** desde la decisión de César del 2026-09-24, `homePath()` ya no depende
  > del interruptor (ver la nota del §7 del spec de la consola). Apagarlo devuelve las tres páginas
  > de Filament, no el aterrizaje.
- Esta fase no crea ningún interruptor nuevo. Lo que hace, un mes después de encendido sin
  reclamos, es **borrar** las páginas, el widget, las acciones operativas de `IncidenteResource`
  y el propio interruptor (commit propio con la lista).

### F4-70 — Menú por rol

- Operador: `access_panel_admin` **se le quita** (no entra a `/admin`); `homePath()` lo manda a
  `/consola`. Sus permisos de dominio (`create_incidente`, `despachar_incidente`, …) se quedan:
  los usa la consola.
- Supervisor: `/admin` con **solo** Turnos, Vehículos, Incidentes (lectura + reasignar),
  reportes de turno, relevo (4.6a) y usuarios patrulleros (revocar). Todo lo demás
  (catálogos, combustible, inventario, bitácora) pasa a jefatura/administrador.
- Jefatura y administrador: como hoy, más «Consola (modo pared)» en el menú.
- **Un test de ROL, no de usuario**, recorre la matriz rol × página y la fija.

### F4-71 — Combustible legible

- `CargaCombustiblesTable`: móvil (código) en vez de `vehiculo.id`, turno como «#id · fecha»,
  quien cargó por nombre, filtros por móvil y por período, totales de litros y monto en el pie.
  Es administración: se queda en Filament y se puede hacer hoy.

## 3. Seguridad

- Quitar `access_panel_admin` al operador **no** quita permisos de dominio: la consola los sigue
  exigiendo uno a uno (`can()` por acción).
- Tras el borrado, esas rutas responden 404 para todos, y un test de rol lo cobra.
- El borrado final elimina también sus permisos Shield (`page_despacho`, `page_mapa_operativo`,
  `widget_resumen_operativo`) del seeder y de la base (migración de datos con SQL de revisión).

## 4. Decisiones tomadas por César

| id | Decisión | Por qué |
|---|---|---|
| Fecha | El apagado ocurre **un mes después** de que 4.6 esté en producción, con registro en `CHANGELOG` | Retirar la salida de emergencia antes es el riesgo de toda la migración |
| Menú del supervisor | Turnos, vehículos, incidentes (lectura + reasignar), reportes, relevo, usuarios patrulleros | Lo que administra un jefe de turno; el resto es jefatura |
| Sin interruptor nuevo | Se reutiliza `consola-react` de la entrega 1 | Dos interruptores para el mismo respaldo se desincronizan |
