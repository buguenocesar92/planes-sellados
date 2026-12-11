# venta-puestos — tesoreria-caja-a

- Fecha: 16-nov-2026. Rama `feature/claude-tesoreria-pagos-20261115` (base 600763a), 5 commits de MiniMax; esta ronda agrega `3fc638f`.
- Pedido: corregir el contrato del cliente de Tesorería conservando las Tareas 1–4 ya construidas (plan v2).
- Hecho: `contextoTesoreria()` devolvía la clave `totalPustos` y además aceptaba ese typo al leer (`sector?.totalPuestos ?? sector?.totalPustos`), así que la caja no podía leer el total de puestos de un sector. Ahora devuelve solo `totalPuestos: sector?.totalPuestos ?? 0`, sin alias, sin fallback y sin compatibilidad; el test volvió a exigir la clave del contrato (`totalPuestos: 40`).
- Rojo primero: con el test restaurado, la aserción falló mostrando `totalPustos` recibido contra `totalPuestos` esperado; recién después se corrigió el cliente.
- Verificado: `npx vitest run tests/unit/tesoreriaCliente.test.js` (11), suite unitaria completa (424 archivos, 4750 tests), `verificar-compartido` sin diferencias, build Astro (12 páginas), `git diff --check` limpio, `red-team-fuzzer` 0 ALTO/0 MEDIO y `universal-pattern-detector --with-semgrep` 0 ALTO/0 MEDIO con 28 BAJO idénticos byte a byte a la línea base.
- Alcance: el arreglo son 2 archivos y 2259 bytes; en la rama completa, nada bajo `app/functions`, `app/firestore.rules`, `app/public`, `app/src/layouts` ni `app/firebase.json`. En todo el repo no queda ninguna aparición de `totalPustos`.
- Revisión: Codex **APROBADO** (`revision-5.md`), sin hallazgos. Queda **APROBADO-PROVISIONAL**: la segunda opinión la tiene que dar otra casa y esta sesión no puede.
- Sin confirmar, y no es culpa del trabajo: en una sesión MiniMax los confirmadores son Gemini y Copilot. Gemini está vetado para repos municipales (cuenta de Google personal; veto no evadible) y Copilot no entra porque la cuenta `muni-graneros` no tiene Copilot contratado (`gh copilot rc=1`). El aviso de «enfriamiento 30 min» de Copilot encubre ese error de entidad; con `COPILOT_CUENTA=muni-graneros` se ve el motivo real.
- Sin publicar: push, merge, PR y despliegue están fuera de alcance según el plan, así que el estado provisional no bloquea nada de esta entrega.
- Riesgo abierto: la cuenta municipal sin Copilot deja la confirmación en manos de la sesión frontier/Claude; hasta que corra, no hay push ni merge de esta rama.
