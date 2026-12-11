# Anexo del coordinador: pruebas adversariales de la auditoría

El plan dice (Diagnóstico, "Aviso previo") que el arquitecto no pudo leer las pruebas de la auditoría. Están copiadas aquí:
`.superpowers/minimax/s1s2-cierre-2026-10-29/auditoria-tests/` (`s1.test.js`, `s2.test.js`, `s2estado.test.js`, `hist.test.js`).

Úsalas así:
1. Antes de cambiar las reglas, córrelas contra el emulador de PRUEBAS (puerto 8380, `firebase.test.json`; nunca el 8181 de desarrollo). Hoy los `it` de ataque dan verde = el ataque pasa. Guarda esa salida en `verificacion.txt` como línea base.
2. Al terminar las Tareas 1 a 4, vuelve a correrlas contra el HEAD final y deja la salida en `verificacion.txt`: los ataques de S1 (SECUESTRO, ORÁCULO POR ESCRITURA) y de S2 (ANULAR/VACIAR/SOBRESCRIBIR sin ticket, AUTOAUTORIZACIÓN, ticket reutilizado entre ferias) deben quedar DENEGADOS. Las que fallen porque esperan "permitido" son la prueba de que el ataque se cerró: explícalo caso por caso.
3. `hist.test.js` (historial falsificable) y las de `user_sessions` son fuera de alcance: córrelas solo para registrar que no cambiaron.

Las pruebas importan las reglas desde la ruta del repo; si una ruta relativa no resuelve desde aquí, ajusta SOLO la ruta de import en tu copia, no la lógica del test. No las copies a `app/tests/` tal cual: los tests nuevos del repo son los que pide el plan.

## Ronda 2 (2026-10-29): retoma desde donde quedó
La Tarea 1 ya está aplicada en el árbol de trabajo SIN commit (`app/firestore.rules`, `ticketVendedor.rules.test.js`, `ticketAutorizacion.rules.test.js` y el nuevo `strixCierreS2.rules.test.js`). El bloqueo de la ronda 1 (`bloqueo-ronda1-resuelto.md`) lo resolvió el arquitecto con la sección **1b-bis** del plan re-sellado. No rehagas lo aplicado: verifícalo, aplica 1b-bis, corre la suite, haz el commit de la Tarea 1 y sigue con las Tareas 2 a 5.

## Ronda 3 (2026-10-29)
Tareas 1 y 2 commiteadas (`7c19e37`, `6b100fa`). La Tarea 3 está aplicada en el árbol SIN commit. El bloqueo de la ronda 2 (`bloqueo-ronda2-resuelto.md`) lo resolvió el arquitecto en la sección **3b-bis** del plan. Aplica 3b-bis, deja la suite en verde, commitea la Tarea 3 y sigue con las Tareas 4 y 5, incluida la corrida final de `auditoria-tests` contra el HEAD final (paso 2 de este anexo).
