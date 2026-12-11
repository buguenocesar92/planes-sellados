VEREDICTO: CAMBIOS

# Crítica de `mora-calendario` (0021), solo lectura, base `8b69ea3`

Lo verifiqué contra el código de `origin/main` @ `8b69ea3`, contra la 0020 (`fix/auditoria-rls` @ `325f4a1`) y contra el bundle
(`hefesto-bundle-cobro-mora-30-60`). El diagnóstico es correcto: los CHECK de `0001`, el guardián de `0009:113-161`, el GRANT por
columna de `0009:168-178`, `is_registry_admin()` en `0005:61-65` (`pg_has_role(current_user, …)`, verdadero para el superusuario) y
el `idle_in_transaction_session_timeout` de `n8n_writer` en `0008:134`.

Aviso: el constructor ya empezó antes de esta crítica. `tests/99_mora_1_esquema.bats` existe en el worktree sin seguimiento.

## BLOQUEANTES

### B1. Los pisos de 30 y 60 días se pueden saltar desde el registro (secciones Diseño pieza 4 y Tarea 3)
- **Dónde:** Tarea 3, `scheduled_actions_delete_guard` (`permanent_delete` «idéntico a 0009») y `provisioning_runs_calendar_guard`,
  que solo mira `retire` y `dump_delete`. En la base, `0009:33-35` ya declara que la run `delete` no tiene guardia.
- **Qué falla:** el plan pone guardia a las runs `retire` («un bug o una credencial de n8n no adelanta la run aunque no pase por
  `scheduled_actions`»). Pero deja abiertos dos caminos más duros que el retiro, y ninguno exige volcado:
  1. `n8n_writer` crea una run `cancel` y programa `permanent_delete` con `reason_ref='cancel:<uuid>'` a `now()+7 días`. Eso borra a
     los 7 días, sin volcado y sin `cancelled_at`. El test `92_dinero_congelado.bats:128-136` lo deja pasar con un tenant que ni
     siquiera está cancelado.
  2. `n8n_writer` crea una run `delete` del tenant en cualquier momento. No hay guardia de calendario.
- **Escenario:** una credencial de n8n robada (o un bug del bundle) borra a un tenant cancelado ayer y se salta el día 30, el 60 y
  el volcado. Es justo lo que el encargo pide impedir («que n8n_writer no pueda saltarse los pisos»). El «Riesgo residual» del plan
  solo menciona que n8n llame al despachador del host directamente, no estos dos caminos dentro del registro.
- **Corrección (una de dos):**
  - (a) Cerrarlos. `permanent_delete` con origen `cancel:` exige `cancelled_at` y `run_at >= cancelled_at + 30 días`. La run
    `delete` solo nace si `cancelled_at + 30 días <= clock_timestamp()` o si el tenant está `hibernated` con su `trial:` vigente. Hay
    que reescribir explícitamente en el plan el test `92:128-136`, que hoy usa un tenant sin `cancelled_at`. El bundle ya programa a
    `cancelled_at + 31`, así que no se rompe.
  - (b) Que César decida mantenerlos abiertos hasta el relleno. En ese caso, declararlo en la cabecera y en el README como camino que
    se salta los pisos, con fecha de cierre, y no afirmar «los pisos cierran la falsificación desde el registro».

### B2. `cancelled_at` y `retired_at` se pueden antedatar con una transacción larga (Tarea 1, `tenants_calendar_freeze`)
- **Dónde:** `NEW.cancelled_at < now() - interval '5 minutes'` y lo mismo para `retired_at`.
- **Qué falla:** `now()` es la hora en que **empezó la transacción**. `n8n_writer` puede hacer `SET idle_in_transaction_session_timeout = 0`
  (lo fija `0008:134`, pero cada sesión lo puede cambiar), abrir `BEGIN`, esperar días y luego hacer `UPDATE tenants SET cancelled_at = now()`.
  El valor queda en la hora de inicio de la transacción, pasa el control y el piso de `retire` se adelanta todo lo que haya esperado.
  Con `retired_at` pasa lo mismo, y adelanta el `dump_delete`. El repo ya cerró este mismo vector para `audit_log.occurred_at` en 0018
  (README:441, «crece con chain_seq aunque la transacción haya empezado antes»).
- **Corrección:** usar `clock_timestamp()` en los dos extremos del rango (y también en el piso de `provisioning_runs_calendar_guard`,
  por coherencia). Agregar un test estructural: `pg_get_functiondef` de `tenants_calendar_freeze` no contiene `now()`. Un test temporal
  real es inviable con 5 minutos de tolerancia.

## MENORES

- **M1. El relleno contradice el contrato.** La sección B de la Tarea 5 programa `retire` a `cancelled_at + 60 días` «(contrato del
  bundle)», pero el «Cómo lo ve el bundle» del mismo plan dice `cancelled_at + 30 días`. En el diagnóstico del bundle (§5 y §9.4) la
  voluntaria tiene «día 0 = cancelación». Hay que fijar un solo valor y justificarlo. Hoy el error va hacia el lado seguro (retira más
  tarde), pero el README y el bundle quedarían con dos verdades.
- **M2. Conteo esperado incorrecto en la Tarea 3.** Dice «27 tests (… + 6 de `acciones:`)», pero `92_dinero_congelado.bats` tiene 5
  `acciones:` (líneas 128, 138, 144, 167 y 181). Son 26.
- **M3. La decisión 1 («la suscripción vieja no revive») no la hace cumplir la base.** `subscriptions` no tiene guardia de
  transiciones (solo `subscriptions_touch`, `0001:382`). `n8n_writer` puede hacer `cancelled → active`. `deshacer_cancelacion` no lo
  hace, y eso está bien. Si se quiere la garantía en la base: un trigger que vuelva terminal `cancelled` para quien no sea
  `registry_admin`. Si no, declararlo fuera de alcance.
- **M4. Choque con el carril `registro-tls`.** El README y la cabecera del script indican `PSQL="psql -h <host> -U <login>"`. Con el
  pg_hba del anexo final, el login humano solo entra por `127.0.0.1` dentro de `db`. Hay que documentar
  `PSQL="docker exec -i -e PGPASSWORD control-db psql -h 127.0.0.1 -U <login> -d hefesto_registry"`, con `PGPASSWORD` en el entorno.
- **M5. `Makefile`.** Esta rama cambia `SCRIPTS` y `registro-tls` cambia el comentario de `test-isla-arranque`. Es un conflicto
  trivial de rebase; avisarlo al orquestador.

## NOTAS (verificado, sin cambios)

- **Privilegios:** no hay ninguno más que los declarados.
  - `n8n_writer`: `UPDATE (retired_at)` sin `INSERT`, y `EXECUTE` de `deshacer_cancelacion`. `cancel_cycle` no se puede escribir,
    porque `tenants` tiene GRANT por columna desde `0009:168-178`.
  - `registry_admin`: lo declarado.
  - `ops_reader`: dos columnas sin PII.
  - Ninguna función nueva es ejecutable por `PUBLIC`, `portal_reader` ni `registry_seeder`.
- **Exención de `registry_owner` en el congelador:** ninguna otra función `SECURITY DEFINER` de `registry_owner` ejecutable por n8n
  escribe `cancelled_at` ni `retired_at`. `anonimizar_tenant` (`0010:108-133`) solo toca PII; las purgas y la auditoría no tocan
  `tenants`.
- **`deshacer_cancelacion`:** no revive dinero ni suscripciones (no toca `subscriptions`, `payments`, `billing_credits`). Sobre la
  carrera con una run `retire`: el `FOR UPDATE` del deshacer contra el `FOR SHARE` de los guardianes, en READ COMMITTED y con
  snapshot por sentencia en plpgsql, serializa bien. No hay interbloqueo. `dump_delete` queda fuera de lo que anula, y está bien.
- **Bundle:** ya escribe `cancelled_at = coalesce(cancelled_at, now())` y `CASE … ELSE t.cancelled_at`, así que es compatible con el
  congelador. `params->>'motivo' = 'dunning'` coincide con el bundle.
- **0020:** solo reemplaza vistas `v_portal_*` y no agrega vistas ni funciones. No choca con la 0021, salvo por el README.
- **Test de tabla temporal (Tarea 3):** discrimina de verdad. Con nombres sin calificar y `search_path = pg_catalog, pg_temp`, el
  falso origen pasaría.
- **Inherente al diseño:** n8n puede cancelar a cualquier tenant en cualquier momento; el piso del retiro cuenta desde la
  cancelación, no desde la mora. `meta.verified_at`/`delete_after` son informativos y el piso real es `retired_at`.
- **Reglas del flujo:** se cumplen. 6 tareas, TDD con `--rojo`, `carga-segura`, sin docker directo, `## Fuera de alcance` y
  `PLAN_LISTO`.
