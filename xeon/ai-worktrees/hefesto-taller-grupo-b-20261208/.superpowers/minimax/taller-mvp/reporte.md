# Reporte ronda 2 — taller-mvp

Commits: be4f3a2 (ítems 1-4, Tarea 5), 35079fe (ítem 5, Tarea 4).

1. Tablero sin cota: `vista=limita(...)` calculado una vez en app/page.tsx y usado por la lista y el kanban. Test rojo/verde en tests/privacidad.test.mjs.
2. "a lo veinte" -> "a lo más veinte" en lib/privacidad.ts, docs/PRIVACIDAD.md y README.md; test que falla si reaparece.
3. Configuración muestra ETIQUETAS_BASE[s.base]; aserción en privacidad.test.mjs.
4. aria-label="Buscar clientes"; aserción en teclado.test.mjs.
5. catalogo.yaml:35 reescrito con el texto de la revisión; aserción en despliegue.test.mjs.

Verificación: Tarea 5 y 4 en rojo (--rojo) y verde; final: suite completa rc=0, red-team-fuzzer rc=0, universal-pattern-detector rc=0. git status limpio fuera de .superpowers (tsbuildinfo regenerado por typecheck restaurado).

No resuelto: observación "mostrando 20 de N" (no bloqueante) — no implementada, requiere texto y estado nuevos en la UI; queda como mejora.
