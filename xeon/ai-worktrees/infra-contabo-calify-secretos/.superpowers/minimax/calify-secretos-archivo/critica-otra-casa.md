revisor=agy cuenta 1 (directo, bwrap solo lectura) casa=Google/Gemini
fecha: 2026-12-06T19:46:17-03:00 contexto: git archive HEAD dd70254 + .superpowers/minimax/calify-secretos-archivo/plan.md
---
Revisión del plan [plan.md](file:///home/cesar/.cache/agy1.SU2Evs/.superpowers/minimax/calify-secretos-archivo/plan.md) contra la copia de solo lectura del repo `infra-contabo`.

> **Alcance de verificación:** todo lo citado dentro de `infra-contabo` se comprobó directamente contra los archivos. Las citas al repo externo `calify-fit-api` en `52baa55` (`docker-compose.endurecido.yml`, `config/mail.php:56`, `README-despliegue:44`, `Dockerfile:61-68`) no son accesibles desde esta copia aislada; el paso de verificación del plan (línea 250) las contrasta en ejecución real mediante `diff`.

### Evaluación por criterio

1. **Corrección técnica:** correcta.
   - `RESEND_API_KEY` ya existe en [secretos.sops.yaml](file:///home/cesar/.cache/agy1.SU2Evs/group_vars/contabo/secretos.sops.yaml#L52), por lo que no hace falta tocar sops ni mover `BASE_SECRETOS`.
   - Añadir `resend_api_key: RESEND_API_KEY` bajo `secretos_archivos.app.archivos` (82:82, modo `0400`) y `RESEND_API_KEY` a `secretos_requeridos` en [vars.yml](file:///home/cesar/.cache/agy1.SU2Evs/group_vars/contabo/vars.yml#L201-L213) y [islas-calify-ejemplo.yml](file:///home/cesar/.cache/agy1.SU2Evs/docs/islas-calify-ejemplo.yml#L47-L59) pasa [validar.yml](file:///home/cesar/.cache/agy1.SU2Evs/roles/islas/tasks/validar.yml#L496-L591) sin modificar `roles/islas`.
   - Sin duplicación: [app.env.j2](file:///home/cesar/.cache/agy1.SU2Evs/roles/islas/templates/app.env.j2#L43-L49) excluye automáticamente toda variable presente en `islas_secretos_archivos_todos` ([defaults/main.yml](file:///home/cesar/.cache/agy1.SU2Evs/roles/islas/defaults/main.yml#L205-L222)), sacando `RESEND_API_KEY` del `.env` y dejando `COMPOSER_GH_TOKEN` en él.
   - El fixture + `comparar_con_fixture` (usando `LC_ALL=C comm -3` + `sed` + `grep .`) detecta tanto faltantes (`FALTA`) como sobrantes (`SOBRA`) y se autoprueba en ambas direcciones.
2. **Archivo:línea del diagnóstico:** verificados todos los del repo (1 imprecisión menor de rango, ver FORMA-1).
3. **Tests:** completos y literales. Todos los `viejo` de los scripts Python coinciden exactamente (`count == 1`) con los archivos actuales, las longitudes YAML quedan bajo el tope de 120 de [.yamllint](file:///home/cesar/.cache/agy1.SU2Evs/.yamllint#L3), el paso 1 falla en los 4 casos indicados y el paso 2 deja los 32 tests en verde (16 en `isla-calify.bats`, 6 en `rotacion-doc.bats`, 10 en `islas-secretos-archivo.bats`).
4. **Verificación:** comandos locales, de diff y de commit exactos y ejecutables (`git add` previo al `git diff --name-only HEAD` y al `git commit --only`; nombres de jobs y tests remotos coinciden con [ci.yml](file:///home/cesar/.cache/agy1.SU2Evs/.github/workflows/ci.yml#L45-L193) y [multi-servidor.bats](file:///home/cesar/.cache/agy1.SU2Evs/tests/multi-servidor.bats#L151)). Un detalle menor con `$S` en Final remoto (ver FORMA-4).
5. **Fuera de alcance y riesgos:** bien acotados (rojo heredado en `multi-servidor.bats`, choque con `calify-llaves-backoffice`, resolución de `composer_auth` con `--env-file` marcada `NO VERIFICADO`, sin cambios en `roles/islas`).

---

### Objeciones

- **[FORMA] Rango de líneas impreciso en diagnóstico**
  - **Evidencia:** [plan.md](file:///home/cesar/.cache/agy1.SU2Evs/.superpowers/minimax/calify-secretos-archivo/plan.md#L44) cita `tests/isla-calify.bats:93-99` para «cada VARIABLE de un archivo está en `secretos_requeridos`, y viceversa», pero esa aserción está en [isla-calify.bats](file:///home/cesar/.cache/agy1.SU2Evs/tests/isla-calify.bats#L92-L94) (las líneas 95-99 son el chequeo de renderizado de `app.env.j2`).
  - **Corrección:** cambiar `tests/isla-calify.bats:93-99` por `tests/isla-calify.bats:92-94`.

- **[FORMA] Conteos «15» rezagados en el runbook**
  - **Evidencia:** el paso 2 actualiza el conteo de 15 a 16 en [runbook-isla-calify.md](file:///home/cesar/.cache/agy1.SU2Evs/docs/runbook-isla-calify.md#L64) y [runbook-isla-calify.md](file:///home/cesar/.cache/agy1.SU2Evs/docs/runbook-isla-calify.md#L96), pero deja «los 15 secretos llegan como archivos» en [runbook-isla-calify.md](file:///home/cesar/.cache/agy1.SU2Evs/docs/runbook-isla-calify.md#L5) y «comprueba que los 15 archivos de secretos existen y no están vacíos» en [runbook-isla-calify.md](file:///home/cesar/.cache/agy1.SU2Evs/docs/runbook-isla-calify.md#L130).
  - **Corrección:** añadir en el script del paso 2 dos `reemplazar(RB, ...)` cambiando `los 15 secretos llegan como archivos` → `los 16 secretos llegan como archivos` y `comprueba que los 15 archivos de secretos existen` → `comprueba que los 16 archivos de secretos existen`.

- **[FORMA] Comentario de cabecera rezagado en `tests/isla-calify.bats`**
  - **Evidencia:** [isla-calify.bats](file:///home/cesar/.cache/agy1.SU2Evs/tests/isla-calify.bats#L3) sigue diciendo `los 15 archivos de secretos que monta el`.
  - **Corrección:** actualizar el comentario a `los archivos de secretos que monta el` (o `los 16 archivos...`) en el paso 1.

- **[FORMA] Variable `$S` sin definir en «Final remoto»**
  - **Evidencia:** [plan.md](file:///home/cesar/.cache/agy1.SU2Evs/.superpowers/minimax/calify-secretos-archivo/plan.md#L288-L289) invoca `bash $S/verificar.sh ...`, mientras el resto del plan usa la ruta literal `/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh` y no define `S=`.
  - **Corrección:** reemplazar `$S/verificar.sh` por `/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh` en las líneas 288-289.

VEREDICTO: SIN OBJECIONES DE FONDO
--- rc=0
