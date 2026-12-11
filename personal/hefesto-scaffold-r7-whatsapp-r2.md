# hefesto-scaffold — r7-whatsapp-r2 (borrador de informe, en curso)

Fecha: 2026-12-02. Estado: **sin cerrar** (CI de la cuenta personal bloqueado por facturación desde ~08:17Z).

## Qué arregla r2
Excepción del driver sin número (`WhatsAppSendFailed`), IDOR en la clave de idempotencia
(`IdempotencyKeyConflict`), RevokeConsent autoriza antes de buscar (sin enumeración), baja atrasada solo cierra
consentimientos otorgados hasta su instante, `pest.sh` fuera de lo versionado. El carril original tenía 9 marcas
`VERIFICAR-RETIRADO`: su evidencia no vale y se rehízo en r2.

## Evidencia remota
- Rojo A (tarea 2): PR #199, run 46836809561, ROJO DEMOSTRADO. PR cerrado sin fusionar.
- Rojo B (tarea 2): PR #204, run 46837758564 (corrido 08:02Z, antes del bloqueo), ROJO DEMOSTRADO. Cerrado.
- Rojo C (tareas 3–6), PR real y verde `final`: pendientes del CI.

## Desvíos
- **C0 (versionar plan.md, rojo-pr.sh y comprobar-tdd.sh) no se hizo: desvío por regla posterior.** El coordinador
  Hefesto (dev-8a, 2-dic) fijó que los planes y artefactos del arquitecto no entran al repo. Además gitleaks marcó
  `generic-api-key` en plan.md:902 (valor de prueba `secreto-de-prueba-r7r2`, falso positivo); no se agregó
  excepción. Los scripts quedan en el estado del carril.
- Sin merge de develop en la rama (C1 del plan; el CI de `refs/pull/N/merge` prueba contra develop). Acordado con
  dev-8a: merge solo si hay conflicto.

## Decisiones de César (2-dic, vía coordinador)
- Seudónimo con clave propia `PSEUDONIMO_KEY`, separada de APP_KEY (r3, Tarea 1).
- Consentimientos revocados se conservan 5 años y luego se purgan (r3, Tarea 2).
- Las líneas 313-314 de la spec de superficies se quedan; el revisor las toma como contexto.

## r7-whatsapp-r3 (decisiones de César del 2-dic)
- Worktree y rama aparte `feature/r7-whatsapp-r3` (sobre 2b7d3640), para que la revisión de r2 no incluya r3;
  `feature/r7-whatsapp-spec` avanza por fast-forward cuando r2 se apruebe.
- 7aab5696/a98b935c: `PSEUDONIMO_KEY` propia (≥32 caracteres, nunca cae a APP_KEY, arranque de producción la exige con
  WhatsApp encendido, seudónimo estable con la misma clave).
- bbe7d4c3/1fd26103: purga definitiva de consentimientos revocados a los 5 años desde `revoked_at`, agendada a diario
  03:50 aunque WhatsApp esté apagado, auditoría con fecha y cantidad sin identificadores.
- **Desvío declarado:** la Tarea 3 (rama local `test/r7-whatsapp-r3-rojo`, b5808c12) la hizo el arquitecto, no el
  constructor: el plan apuntaba a la rama vieja (`feature/r7-whatsapp-spec`) y el constructor se bloqueó con razón.
  Se tomó el mismo archivo desde `feature/r7-whatsapp-r3` y se registró la verificación literal (`RAMA_ROJO_R3_OK`).
  Regla del coordinador para lo próximo: un error así del plan se corrige con un rN, no a mano.

## Encolado (carril propio, después de r3)
- `app/Listeners/RegistrarAcceso.php:68` seudonimiza la IP del registro de accesos con APP_KEY. Propuesta del
  coordinador: los registros nuevos usan PSEUDONIMO_KEY, los viejos no se recalculan (no hay IP original), se documenta
  el corte con fecha y un test comprueba que rotar APP_KEY ya no altera el seudónimo.
