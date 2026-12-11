Contrasté el plan r7 con el código actual. No encontré objeciones bloqueantes. La única objeción de la ronda 4 (`inicio_at` y `panel_url` en el correo) ya está en el test (`plan.md:562-563`) y en la Tarea 2 (`plan.md:630`).

**Lo que comprobé contra el repo:**
1. **CI.** El test nuevo de CI (`plan.md:566-595`) pasa con el `ci.yml` actual:
   - El paso del checkout empieza en `- name:` (`.github/workflows/ci.yml:16`), con 6 espacios de sangría.
   - `- uses: actions/setup-node@v4` (`:21`), su `with:` (`:22`) y `node-version: '22'` (`:23`) están en el orden que pide el test.
   - `- run: node --test …` (`:25`) tiene la misma sangría de 6 espacios.
   - Entre el checkout y el test no hay líneas con `if:` ni `continue-on-error:`.
2. **El rojo de la Tarea 1 es real:**
   - `kit.json:9-20` no trae `clase`.
   - `alerta.json:126-130` y `salud.json:299-304` no tienen `saveDataErrorExecution`.
   - La cadena actual es `Webhook → Una por alerta → Config` (`alerta.json:90-123`).
   - El correo lee `labels.alertname` (`alerta.json:71,73`).
3. **`salud.json` cumple el test nuevo sin más cambios.**
   - La URL `={{ $('Config').first().json.base_url }}/api/v1/health` (`:59,128`) da la ruta `/api/v1/health`, que cubre la fila del README con `/v0.146.0/`.
   - `Config` va justo después del disparador (`:205-214`).
   - Las dos salidas de error llegan a `Wait` o al correo (`:236-242`, `:277-283`).
   - El correo lee de Config solo `aviso_para` y `panel_url`, que están declarados (`:25-45`).
4. **`alerta.json` conforme a la Tarea 2 pasa el test de minimización.** Revisé las expresiones del asunto y del texto:
   - `estado`, `severidad`, `alerta_id` (`_id`) e `inicio_at` (`_at`) entran en `CAMPO_PERMITIDO`.
   - `panel_url` está en `cfgNombres` y no lleva acceso más profundo.
   - Ninguna expresión cae en la lista negra ni en `headers|authorization|body`.
5. **Split Out.** Con `include` ausente (el valor por defecto `noOtherFields`), `Split Out` sobre `body.alerts` descarta `headers`. Por eso la credencial Basic que viaja en `Config` (`includeOtherFields: true`) no llega a `Normalizar` ni al correo.
6. **README.** Las correcciones que exigen las Tareas 2 y 3 cubren cada punto que hoy falla:
   - `blob/main` (`README.md:29,31`)
   - `alertname` (`:30`)
   - «incremental o de fecha» (`:11-12`)
   - falta la línea `EXECUTIONS_DATA_MAX_AGE=<n>` (`:69-70`)
   - falta la fila de `n8n-nodes-base.switch` (`:35-44`)

   Los greps de la Tarea 3 no dan falsos rojos. La frase literal de `:21` incluye «severidad normalizada».

**Observaciones que no bloquean** (no cambian el contrato ni el resultado de los tests):
- Los workflows no fijan `settings.saveExecutionProgress: false`. Sin ese ajuste heredan `EXECUTIONS_DATA_SAVE_ON_PROGRESS` de la instancia. Si el cliente lo tiene activado, la salida del `Webhook SigNoz` (con la cabecera `authorization` Basic) se guarda mientras la ejecución corre. Conviene agregarlo en el próximo ciclo de la plantilla o nombrarlo en el README.
- Las URL de GitHub del tag `v0.146.0` (`plan.md:646-649`) y la forma de `SwitchV3` en `n8n-nodes-base@1.64.0` no las pude verificar desde aquí: no hay acceso de red y la búsqueda del paquete en `~/ai-worktrees` se cortó por tiempo. El plan las da por verificadas por el arquitecto.

CRITICA: SIN_OBJECIONES
