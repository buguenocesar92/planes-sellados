# Reporte r7-whatsapp-r2

## Commits (sobre b913bcb4)
- T3: test `05a000b4`, fix `969b82ff` (excepción del driver sin datos)
- T4: test `a8efced8`, fix `e18e5d35` (idempotencia por destinatario)
- T5: test `c3438f1e`, fix `ad93bfb1` (autorizar antes de buscar)
- T6: test `9efdd20c`, fix `a6bcad07` (baja con instante)
- T7: `2b7d3640` (pest.sh fuera de lo versionado)

## Ramas de rojo remoto (locales, sin push)
- test/r7-whatsapp-r2-rojo-a `4cf2ab641bd3177b1e981fae991abaa9411d1e7e`
- test/r7-whatsapp-r2-rojo-b `0d9858baeedcaa4b257229d7038992f7425d17cf`
- test/r7-whatsapp-r2-rojo-c `1a8651ee78f9accfd9de1089ee5541eb3ff1f8d4`

## Notas
- Rojos locales: t1, t3, t4, param (tarea 1) y BajaConInstanteTest (tarea 6), todos exit=1.
- Los tests con base (tareas 3 a 6 y las ramas A, B, C) no se corrieron en local: los da el CI.
- comprobar-tdd.sh imprime "comm: la entrada no está en orden ordenado" y aun así termina en TDD_OK.
- El hook de seguridad señaló `revokeByHash` con corte por instante (reloj). Es el diseño del plan, con riesgo aceptado.
- `universal-pattern-detector` solo reportó BAJO de estilo (`crear` con 7 parámetros, preexistente); sin patrón, según el plan.
