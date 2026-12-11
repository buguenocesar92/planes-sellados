revisor=agy cuenta 1 (directo, bwrap solo lectura) casa=Google/Gemini
fecha: 2026-12-06T19:43:14-03:00 contexto: git archive HEAD dd70254 + .superpowers/minimax/calify-llaves-backoffice/plan.md
---
Revisión de [plan.md](file:///home/cesar/.cache/agy1.aH2TPY/.superpowers/minimax/calify-llaves-backoffice/plan.md) frente al código del repositorio en solo lectura.

### Evaluación por criterio

1. **Corrección técnica:** Correcta.
   - El consumidor `backoffice` (`uid: 82`, `gid: 82`, `archivos: {app_key, app_key_siguiente}`) cumple íntegramente el contrato de [validar.yml](file:///home/cesar/.cache/agy1.aH2TPY/roles/islas/tasks/validar.yml#L496-L534) y [validar.yml](file:///home/cesar/.cache/agy1.aH2TPY/roles/islas/tasks/validar.yml#L566-L592) sin modificar el rol `islas` ni afectar a otras islas.
   - Reutilizar `APP_KEY` en `app/app_key`, `app/data_encryption_previous_keys` y `backoffice/app_key` (fase 1) es válido en [defaults/main.yml](file:///home/cesar/.cache/agy1.aH2TPY/roles/islas/defaults/main.yml#L205-L222).
   - Mapear `APP_KEY_BACKOFFICE` a `backoffice/app_key_siguiente` en fase 1 evita que caiga en `app.env` ([app.env.j2](file:///home/cesar/.cache/agy1.aH2TPY/roles/islas/templates/app.env.j2#L43-L50)) y mantiene la igualdad entre `secretos_requeridos` y las variables de `secretos_archivos` ([isla-calify.bats](file:///home/cesar/.cache/agy1.aH2TPY/tests/isla-calify.bats#L93-L94)). En fase 2, [secretos-archivo.yml](file:///home/cesar/.cache/agy1.aH2TPY/roles/islas/tasks/secretos-archivo.yml#L48-L60) borra automáticamente `app_key_siguiente` al dejar de declararse.
   - Todas las líneas añadidas a [vars.yml](file:///home/cesar/.cache/agy1.aH2TPY/group_vars/contabo/vars.yml) y [islas-calify-ejemplo.yml](file:///home/cesar/.cache/agy1.aH2TPY/docs/islas-calify-ejemplo.yml) quedan bajo el tope de 120 caracteres de [.yamllint](file:///home/cesar/.cache/agy1.aH2TPY/.yamllint#L3).
   - El largo de `APP_KEY` en [secretos.sops.yaml](file:///home/cesar/.cache/agy1.aH2TPY/group_vars/contabo/secretos.sops.yaml#L40) es efectivamente 51 bytes (68 caracteres base64 sin relleno) y `COMPOSER_GH_TOKEN` está presente en [secretos.sops.yaml](file:///home/cesar/.cache/agy1.aH2TPY/group_vars/contabo/secretos.sops.yaml#L53), lo que explica el rojo previo de `BASE_SECRETOS`.
2. **Archivo:línea del diagnóstico:** Todas las referencias verificadas coinciden con el código, salvo una cita de línea menor en `scripts/isla-secretos.sh` (ver FORMA #1).
3. **Tests:** Completos, literales y ejecutables. Todos los bloques `viejo` de los scripts Python (Tarea 1, Tarea 2 y Tarea F2) coinciden byte a byte y con `count == 1` contra [isla-calify.bats](file:///home/cesar/.cache/agy1.aH2TPY/tests/isla-calify.bats), [multi-servidor.bats](file:///home/cesar/.cache/agy1.aH2TPY/tests/multi-servidor.bats), [vars.yml](file:///home/cesar/.cache/agy1.aH2TPY/group_vars/contabo/vars.yml), [islas-calify-ejemplo.yml](file:///home/cesar/.cache/agy1.aH2TPY/docs/islas-calify-ejemplo.yml), [runbook-isla-calify.md](file:///home/cesar/.cache/agy1.aH2TPY/docs/runbook-isla-calify.md) y [rotacion-secretos.md](file:///home/cesar/.cache/agy1.aH2TPY/docs/rotacion-secretos.md). Los conteos rojo/verde (3 `not ok` de 15 en T1; 2 `not ok` en F2) y el regex de la Tarea 2 sobre el formato `ENC[AES256_GCM,...]` son exactos.
4. **Verificación:** Los comandos locales de T1, T2 y verificación final son exactos y ejecutables (incluidos los 7 archivos `.bats`, `make shellcheck` en [Makefile](file:///home/cesar/.cache/agy1.aH2TPY/Makefile#L91-L92) y los nombres de los 3 jobs de [.github/workflows/ci.yml](file:///home/cesar/.cache/agy1.aH2TPY/.github/workflows/ci.yml#L45-L193)). Hay dos detalles menores solo en la sección del arquitecto (ver FORMA #3 y #4).
5. **Fuera de alcance y riesgos:** Bien delimitados (retiro de `DATA_ENCRYPTION_PREVIOUS_KEYS` a +7 días, bloqueo previo al primer `up` por `app/resend_api_key`, no tocar `roles/islas` ni descifrar sops).

---

### Objeciones

1. **[FORMA]** Cita de línea incorrecta en el diagnóstico para el generador `app_key`:
   - **Evidencia:** [plan.md](file:///home/cesar/.cache/agy1.aH2TPY/.superpowers/minimax/calify-llaves-backoffice/plan.md#L50-L51) cita `scripts/isla-secretos.sh:54`, pero [isla-secretos.sh](file:///home/cesar/.cache/agy1.aH2TPY/scripts/isla-secretos.sh#L54) es `elif $reemplazar; then`; la generación de `app_key` está en [isla-secretos.sh](file:///home/cesar/.cache/agy1.aH2TPY/scripts/isla-secretos.sh#L113).
   - **Corrección:** Cambiar `:54` por `:113` en el diagnóstico.

2. **[FORMA]** Referencias residuales a "15" y omisión de las dos llaves en el paso 3 del runbook:
   - **Evidencia:** La Tarea 1 actualiza [runbook-isla-calify.md](file:///home/cesar/.cache/agy1.aH2TPY/docs/runbook-isla-calify.md#L64), [:83](file:///home/cesar/.cache/agy1.aH2TPY/docs/runbook-isla-calify.md#L83) y [:96](file:///home/cesar/.cache/agy1.aH2TPY/docs/runbook-isla-calify.md#L96), pero quedan sin actualizar «los 15 secretos llegan como archivos» en [runbook-isla-calify.md](file:///home/cesar/.cache/agy1.aH2TPY/docs/runbook-isla-calify.md#L5) y «comprueba que los 15 archivos de secretos existen» en [runbook-isla-calify.md](file:///home/cesar/.cache/agy1.aH2TPY/docs/runbook-isla-calify.md#L130). Además, el paso 3 ([runbook-isla-calify.md](file:///home/cesar/.cache/agy1.aH2TPY/docs/runbook-isla-calify.md#L72-L80)) no menciona generar `DATA_ENCRYPTION_KEY` y `APP_KEY_BACKOFFICE` con `FORMATO=app_key` ni respaldar `DATA_ENCRYPTION_KEY` en Vaultwarden. No afecta a ningún test.
   - **Corrección:** Añadir en el paso 2 de la Tarea 1 los reemplazos para las líneas `:5`, `:72-80` y `:130` de `docs/runbook-isla-calify.md`.

3. **[FORMA]** Salida esperada de la Tarea 0 ligeramente distinta del mensaje real del script:
   - **Evidencia:** [plan.md](file:///home/cesar/.cache/agy1.aH2TPY/.superpowers/minimax/calify-llaves-backoffice/plan.md#L83) indica `«Secretos de calify (contabo): generados ...»`, pero [isla-secretos.sh](file:///home/cesar/.cache/agy1.aH2TPY/scripts/isla-secretos.sh#L94) fija `destino="isla $slug"` y [:163](file:///home/cesar/.cache/agy1.aH2TPY/scripts/isla-secretos.sh#L163) imprime `Secretos de isla calify (contabo): generados ...`.
   - **Corrección:** Ajustar el texto esperado en [plan.md](file:///home/cesar/.cache/agy1.aH2TPY/.superpowers/minimax/calify-llaves-backoffice/plan.md#L83) a `Secretos de isla calify (contabo): generados ...`.

4. **[FORMA]** Variable `$S` sin definir y rutas relativas de dos repos en «Final remoto (solo el arquitecto)»:
   - **Evidencia:** [plan.md](file:///home/cesar/.cache/agy1.aH2TPY/.superpowers/minimax/calify-llaves-backoffice/plan.md#L381-L382) invoca `bash $S/verificar.sh` sin definir `S` en el documento (a diferencia de las tareas anteriores que usan la ruta completa). Además, [plan.md](file:///home/cesar/.cache/agy1.aH2TPY/.superpowers/minimax/calify-llaves-backoffice/plan.md#L386) pasa rutas relativas de dos repos distintos (`docker-compose.endurecido.yml` de `calify-fit-api` y `group_vars/contabo/vars.yml` de `infra-contabo`) en un mismo comando `diff`.
   - **Corrección:** Reemplazar `$S` por `/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` en `:381-382` y usar ruta explícita para el archivo del otro repo en el `diff` de `:386`.

VEREDICTO: SIN OBJECIONES DE FONDO
--- rc=0
