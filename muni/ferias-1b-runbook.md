# Runbook: grilla 1b (`topes_sector`) en 3 pasos

Proyecto Firebase: `ferias-graneros` (no el `default` de `.firebaserc`). Rama: `hotfix/claude-grilla-mapa-20261124`, PR pendiente a `develop`. Este documento no se ejecutó en producción.

## Regla de oro

El job «Desplegar en Firebase» publica **en una sola corrida hosting + reglas y DESPUÉS las funciones**. Si la exigencia de la grilla viaja en esa misma corrida, toda venta desde el navegador se niega hasta que corra el backfill. Por eso la rama separa dos commits:

- **Commit T3** (`2c97670d`): las reglas y el preflight ACEPTAN y protegen el campo. La venta no cambia.
- **Commit T4** (`899d1033`): las reglas EXIGEN el mapa. El preflight corta el deploy con `sin_topes_sector` si alguna feria no lo tiene.

Nunca publicar reglas anteriores a T3 con el mapa ya escrito: `clavesFeriaAutorizadas()` es una lista cerrada, así que el panel no podría editar ni activar ferias y el preflight viejo cortaría con `claves_no_autorizadas`.

## Antes de empezar

- #156 (bloqueo administrativo) ya está en producción (main `91400fbe`, 8 puestos `bloqueado` según la sesión coordinadora). El backfill solo escribe `ferias/{id}.topes_sector`: no lee ni escribe `puestos`, y los bloqueados no restan del total. Antes y después, contar los `bloqueado`: deben ser los mismos.
- El commit de release A no incluye `899d1033` ni lo posterior.
- Fuera del horario de venta, con alguien que pueda hacer una venta de prueba.
- `DEPLOY_FUNCTIONS=true`, las cuatro `FUNCIONES_*_EXIGIR_MFA=true`, y ningún deploy en curso.
- Anotar el SHA de `main` vigente y el sha256 de `firestore.rules` publicado (resumen del último job): es el punto de comparación.
- Respaldo: guardar un export de la colección `ferias` (solo documentos de feria). No contiene compradores; guardarlo con permisos 600 fuera del repo.

## Paso 1. Funciones (release A, hasta `2c97670d`)

1. Release a `main` con el árbol de `2c97670d`, **sin** `899d1033`.
2. `GH_TOKEN="$(gh auth token --user muni-graneros)" gh workflow run ci-cd.yml -R muni-graneros/venta-puestos --ref main`
3. Comprobar:
   - el job terminó en verde y el sha256 de reglas del resumen es el de `2c97670d`;
   - existen y están ACTIVE, con updateTime de hoy, `grillaPorFeria` y `adminRecalcularGrillaSectores`. `firebase deploy` se salta funciones «sin cambios»: mirar el updateTime, no solo el verde. La primera vez que se crea un trigger puede tardar minutos en recibir eventos;
   - una venta de prueba en la feria activa funciona igual que antes;
   - editar un campo inocuo de una feria desde el panel funciona y, en segundos, su documento tiene `topes_sector`.
- **Si algo falla / revertir:** ninguna regla exige el mapa todavía. Para apagar el trigger: `firebase functions:delete grillaPorFeria --region <REGION de app/functions/src/config.js> --project ferias-graneros`. No hace falta borrar el campo. No volver a las reglas anteriores a T3 si alguna feria ya lo tiene.

## Paso 2. Backfill verificado

Dónde correrlo: lo decide César. Opciones: (a) `node scripts/backfillGrillaSectores.mjs` desde `app/functions` en el checkout de la release A, con credenciales de Admin de `ferias-graneros`; (b) la callable `adminRecalcularGrillaSectores`, con cuenta devs, MFA y App Check. **Hoy no hay workflow ni botón para ninguna de las dos**: la vía (a) necesita una credencial disponible y la (b) un cliente que la llame. Si no hay ninguna, editar cada feria desde el panel también dispara el cálculo, una por una.

1. `node scripts/backfillGrillaSectores.mjs --proyecto ferias-graneros --dry-run`
   - Comprobar que el total de ferias revisadas es el total real, que no hay errores y que **ningún sector queda fuera** del mapa en la feria activa (5 sectores el 24-nov). Un sector fuera (nombre vacío o total inválido) no podrá vender: resolverlo antes de seguir.
2. El mismo comando sin `--dry-run`. Tiene que salir 0 (relee y compara todas las ferias).
3. Repetir `--dry-run`: **0 por cambiar**. Es la condición para el paso 3.
4. Comparar, en solo lectura, los puestos vendidos de la feria activa contra el mapa (el 24-nov calzaban 719 de 719) y contar los que no calcen. Los ya vendidos no se tocan: la regla solo mira la CREACIÓN.
- **Si algo falla / revertir:** el campo no afecta ninguna venta en esta etapa. Corregir y repetir (es idempotente). Para deshacerlo del todo, primero borrar el trigger y después quitar el campo con Admin SDK: al revés, el trigger lo vuelve a escribir.

## Paso 3. Reglas (release B, con `899d1033`)

1. Repetir el `--dry-run` justo antes: 0 por cambiar.
2. Release a `main` con `899d1033` y el mismo `gh workflow run`. Si el preflight corta con `sin_topes_sector`, no se publicó nada: volver al paso 2.
3. Comprobar de inmediato:
   - sha256 de reglas del resumen = el de `899d1033`;
   - venta real de un puesto dentro de rango en un sector simple, y en uno con tilde, Ñ o espacio final si la feria activa lo tiene;
   - Tranque conserva sus etiquetas «A-» y su numeración;
   - un lote de varios puestos, una liberación y un bloqueo/desbloqueo (#156);
   - fuera de rango se niega: probar en una feria de prueba, no en la activa;
   - crear una feria nueva: a los segundos tiene mapa y puede vender;
   - durante la primera hora, sin aumento de `PERMISSION_DENIED` ni errores de `grillaPorFeria`.
- **Revertir:** `git revert 899d1033` (solo ese), release y `workflow_dispatch`. Deja las reglas de T3 (la venta vuelve al control anterior) y el mapa puede quedarse. Alternativa urgente: en la consola de Firebase → Firestore → Reglas → historial, restaurar la versión publicada **en el paso 1**, nunca una anterior; después dejar `main` igual.
  - Disparador para revertir sin discutir: una venta legítima dentro de rango rechazada por permisos. Antes, 30 segundos para mirar si esa feria tiene `topes_sector` y si la clave es el nombre exacto: si falta, el backfill la arregla sin revertir.

## Límites conocidos

- Entre crear una feria o cambiar sus sectores y la escritura del trigger pasan segundos: en esa ventana un sector nuevo no vende desde el navegador. El trigger no reintenta; si un evento se pierde, volver a correr el backfill.
- La venta por servidor (`registrarVenta`) valida con `puestoDeGrilla`, no con el mapa.
- Los puestos extra no usan el mapa.
- `backfillTenant.mjs` comparte el preflight: desde la release B tampoco escribe si una feria no tiene mapa.
- Una feria cuyos sectores quedan todos fuera del mapa (vacío) también corta el preflight de la release B.
- Los puestos fuera de rango que ya existan no se borran.
