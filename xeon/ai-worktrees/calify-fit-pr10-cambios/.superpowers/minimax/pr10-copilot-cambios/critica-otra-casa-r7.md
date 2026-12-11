cuenta=cbuguenom3lla (Copilot cuenta 2, gh-student2) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T18:28:47-03:00 contexto: git archive HEAD 37d0592 + .superpowers/minimax/pr10-copilot-cambios/plan.md
---
1. [FONDO] `.superpowers/minimax/pr10-copilot-cambios/plan.md:25,546,659-661`: si el GET previo al login devuelve 2xx, `confirmarBorradoPendiente` borra la marca (`:539`); por eso el GET posterior, condicionado a que siga la marca, no ocurre. La prueba solo exige algún GET y que el último dé 200, así que pasa con una sola consulta. Además, el flujo actual de `AppContext.tsx:347` limpia el aviso al iniciar sesión. Conserva la marca hasta la comprobación posterior al login y haz que la prueba exija el orden GET–login–GET y el aviso final.

2. [FONDO] `.superpowers/minimax/pr10-copilot-cambios/plan.md:521,612-634`: el falso responde 410 antes de comprobar la sesión y usa un `accountDeleted` global; no distingue la sesión que borró la cuenta de otra sesión. La prueba llamada «410 a la sesión vieja» no verifica, entonces, la garantía indicada en `plan.md:25`; un 410 de otra sesión podría borrar datos locales. Modela la sesión que recibió el borrado y comprueba que una sesión distinta no recibe `account_deleted` ni dispara la limpieza.

3. [FONDO] `.superpowers/minimax/pr10-copilot-cambios/plan.md:539,421-424`: cualquier 2xx de `GET /me` elimina la marca sin confirmar, aunque sea un 204 o una respuesta 200 inválida de un proxy. Eso puede reactivar la sincronización si la cuenta realmente fue borrada. Exige una respuesta válida de la API —y que corresponda a la cuenta autenticada— antes de declarar «viva»; prueba respuestas 2xx sin el contrato esperado y verifica que la marca persiste.

4. [FORMA] `.superpowers/minimax/pr10-copilot-cambios/plan.md:9,13`: las referencias a `account.ts:363-366`, `368-376` y `300-304` no coinciden con los bloques actuales: el `catch` está en `364-367`, la rama de respuesta no-ok en `372-379` y `retryHint` en `298-303`. Actualiza esas citas.

CRITICA: OBJECIONES
--- rc=0
