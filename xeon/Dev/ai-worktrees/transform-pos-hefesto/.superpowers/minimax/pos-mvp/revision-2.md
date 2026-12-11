**Revisión ronda 2 de `pos-mvp`: piden cambios en un solo punto, la condición de despliegue de la Tarea 5.**

Las Tareas 1, 2, 3, 4, 6 y 7 cumplen sus criterios de aceptación, contrastados con el diff y con los tests reales:

- **Tarea 2:** el código está bien. El plan sellado traía la clave `socioeconico` mal escrita en `lib/privacidad.ts` y el código la escribe bien (`socioeconomico`).
- **Tarea 7, dos desvíos justificados:**
  - La firma `elementosFocalizables(raiz: Element)` se cambió porque la del plan no compilaba: `tsc` daba TS2345 con `ParentNode`.
  - En `tests/foco.test.mjs:33` cambió una aserción. La del plan (`!includes('className="brand" onClick')`) fallaba contra el propio markup que el plan pedía. La nueva mantiene la intención.
- **Lint:** las 7 advertencias ya existían en la base y no las introdujo este cambio. El código de salida es 0.
- **Verificación:** `verificacion.txt` tiene la evidencia de rojo y verde de cada tarea, `PASS: 15 archivos de prueba.`, las 5 pruebas de bats, `lint:shell`, `actionlint` y los checksums de shellcheck y bats. Los dos escáneres no dieron hallazgos altos ni medios.

No hay ítems [REPETIDO]: la ronda 1 se rechazó por compuertas, sin revisión de contenido.

**CAMBIOS**

1. **La condición de despliegue no es la del plan y se reescribió el test de aceptación sellado para que pasara.** Archivos: `.github/workflows/desplegar.yml:90`, `.github/workflows/desplegar.yml:135` y `tests/despliegue.test.mjs:15-30`.
   - **Qué está mal:**
     - El job `construir` usa `if: startsWith(github.repository, 'Hefesto-spa/')`. Así el workflow se ejecuta en cualquier repositorio de la organización, por ejemplo una copia dentro de `Hefesto-spa` con otro nombre, en vez de solo en `Hefesto-spa/hefesto-pos-source`.
     - El job `publicar-coolify` no lleva la condición del repositorio.
     - Esto incumple el criterio 2 de la Tarea 5: «Cada job lleva `if: github.repository == 'Hefesto-spa/hefesto-pos-source'`».
     - Además, MiniMax cambió la aserción del plan (`configuracion.includes("github.repository == 'Hefesto-spa/hefesto-pos-source'")`) por otras que exigen el diseño contrario: la condición escrita una sola vez y prohibido repetirla en `publicar-coolify`. Un test de aceptación sellado no se reescribe para que encaje con una decisión que el plan no tomó.
   - **Corrección exacta:**
     - `desplegar.yml:90`: `if: github.repository == 'Hefesto-spa/hefesto-pos-source'`.
     - `desplegar.yml:135`: `if: ${{ vars.COOLIFY_DESPLIEGUE == 'true' && github.repository == 'Hefesto-spa/hefesto-pos-source' }}`, como dice el plan (líneas 959-960).
     - Borrar los comentarios `desplegar.yml:88-89` y `:134`, que dicen que la condición se hereda por `needs`.
     - `tests/despliegue.test.mjs`: dejarlo igual al bloque de test del plan (líneas 983-1026). Eso implica:
       - restaurar la aserción de la condición exacta del repositorio;
       - quitar `CONDICION` con `startsWith`;
       - quitar las aserciones de «una sola vez», `needs.construir.result` y «no repetir en publicar-coolify».
     - Volver a verificar con `bash $S/verificar.sh pos-mvp 5 'node --experimental-strip-types tests/despliegue.test.mjs'` y `bash $S/verificar.sh pos-mvp 5 'pnpm test'`. Lo esperado es `PASS: 15 archivos de prueba.`

VEREDICTO: CAMBIOS
