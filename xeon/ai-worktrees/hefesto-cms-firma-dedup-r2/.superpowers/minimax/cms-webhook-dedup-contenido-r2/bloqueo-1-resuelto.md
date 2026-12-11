# Bloqueo — cms-webhook-dedup-contenido-r2, Tarea 1 («motivo» del rojo conocido de FirmaVectoresTest)

Fecha: 2026-12-10. Constructor: sesión Claude (Sonnet). Se PARA según el plan («si sale ≠ 0: bloqueo.md y PARAR»).

## Estado
- Tarea 0: verde (las dos verificaciones exit 0).
- Tarea 1: cherry-pick de `9ee97709` hecho sin conflicto → commit `b466e904`.
  - ROJO1 `--rojo` exit=1 (bien); ROJO1 verde, unittest (38 OK), `generar.py --check` (VECTORES_OK): exit 0.
  - `--rojo` de `FirmaVectoresTest` (cfd2-firma-develop): exit=1, `Tests: 1 failed, 3 warnings (84 assertions)` — el rojo conocido se cumple.
  - **«motivo» (cfd2-firma-develop-motivo): exit=1** ← bloqueo.
  - Pest del paquete `packages/hefesto-php`: exit 0 (1057 passed).
- Tareas 2–5 y final: sin empezar. Árbol limpio en `b466e904`.

## Causa (diagnosticada, no es del código)
El fallo de Pest ES el caso esperado (único caso fallido: «los archivos de firma que lee la app solo traen las funciones…»),
pero las dos expresiones del «motivo» no casan con la salida real de Pest, que viene con colores ANSI aunque se capture
en una variable y que recorta el nombre del caso:

```
  ^[[41;1m FAILED ^[[49;22m ^[[1mTests\Generador\Contrato\FirmaVectoresTest^[[22m ^[[90m>^[[39m it los archivos de fM-bM-^@M-&
  ^[[90mTests:^[[39m    ^[[31;1m1 failed^[[39;22m^[[90m,^[[39m^[[39m ^[[39m^[[33;1m3 warnings^[[39;22m^[[90m (84 assertions)^[[39m
```
(`cat -v`). Medido: `grep -qE "FAILED.*los archivos de firma que lee la app solo traen las funciones"` → 1 (la línea
FAILED trae el nombre recortado a «it los archivos de f…»; la línea `⨯` lo trae completo hasta «…funciones qu…» pero sin
`FAILED`), y `grep -qE "Tests:[[:space:]]+1 failed"` → 1 (entre `Tests:` y `1 failed` hay códigos de color).

## Lo que el arquitecto tiene que decidir (re-plan)
- Corregir la cadena del «motivo» de la Tarea 1, p. ej. `pest --colors=never …` y buscar el caso en la línea `⨯`/`FAILED`
  por un prefijo que no se recorte (o quitar los colores con `sed -E "s/\x1b\[[0-9;]*m//g"`).
- Mismo riesgo en el «motivo» de la Tarea 5 (`FAILED.*el contrato del webhook CMS declara las respuestas` +
  `Tests:[[:space:]]+1 failed`) y posiblemente en el de la Tarea 2 (`Call to undefined method …signV2\(\)`), que no se corrieron.
- Como el slug ya tiene un `fin tarea=1 rojo=0 exit=1` del «motivo», ver si la compuerta exige rehacer la evidencia en `-r3`
  o basta con registrar en verde la misma cadena corregida (cadena distinta = par distinto; el par viejo queda en rojo).
