# Cotizador de hardware — cierre del plan `cotizador`

Fecha: 2026-11-17. Entidad: Hefesto. Repo: `~/Dev/personal/hefesto-cotizador`, rama
`feature/claude-cotizador`. Plan sellado: `.superpowers/minimax/cotizador/plan.md` (9 tareas).
Evidencia completa: `.superpowers/minimax/cotizador/verificacion.txt`.

## Qué quedó

El cotizador de piezas de hardware con catálogo de ofertas, parámetros de conversión, API pública,
panel Filament con auditoría y pantalla React de cotización. El patrón que el plan eligió es
**Adapter**: `ProcessBomEngine` envuelve la API imperativa de Symfony Process detrás del contrato
estable `BomEngine` (stdin, sin shell, sin argumentos, tope de 1 MiB, timeout, códigos de salida y
validación del contrato).

| Capa | Qué es |
|---|---|
| Datos | `bom_offers`, `quote_settings` (una sola fila) y `quotes`; montos `BIGINT`, JSONB no nulos, seed de ejemplo que se niega a escribir en producción |
| Motor | `ProcessBomEngine` (Adapter) + `EngineContract`: la salida se comprueba entera contra el typespec —claves exactas, listas reales, enums de su lista, cantidades `uint32` |
| API | `POST /api/public/v1/quotes`: 201 con la cotización pactada, 422/429/503 según el caso; Turnstile con URL fija y sin filtrar IP ni agente de usuario |
| Panel | Recursos Filament de ofertas y de parámetros, permisos Shield atados uno a uno, rastro de cambios y marca textual «Ejemplo» |
| Público | Isla React en `/cotizar/`, **sin integrar** en portada ni navegación |

## Verificación

- Suite completa: **879 pasan**, 12 omitidos, 1 risky, salida 0 (`tests/Feature` + `tests/Unit`; los
  27 fallos del scaffold quedan fuera de alcance, corregidos en `hefesto-scaffold` #112 y #113).
- PHPStan nivel 8: `[OK] No errors`. Pint: sin cambios pendientes.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`: 0 altos, 0 medios, salida 0
  (quedan dos avisos BAJO por métodos largos: `store` y `verify`).
- TDD: los cinco rojos de las tareas 5 a 9 se reprodujeron por mutación (se deshizo el arreglo a
  mano, la prueba falló y se restauró el archivo), no se copiaron de la ronda anterior.

## Dictamen del arquitecto

- Ronda 2 — Gemini: **APROBADO-PROVISIONAL**, sin ítems de CAMBIOS.
- Confirmación — Claude (opus): **APROBADO** (salida 0). Ningún pendiente en la cola.

En la confirmación el arquitecto dejó cinco textos en español que el renombrado había dejado a
medias, marcados como no bloqueantes; se corrigieron igual (`75244b7`, `7b584c1`).

## Qué queda pendiente de una decisión humana

- **La pantalla `/cotizar/` está construida y NO integrada**, como manda el plan: ni la portada ni
  la navegación la enlazan. Integrarla requiere la aprobación de César.
- Para probarla de punta a punta falta el binario `hefesto-bom` en el servidor (`HEFESTO_BOM_BIN`),
  que no vive en este repo.
- Sin push, sin merge y sin despliegue: el objetivo de este plan no los incluía.
