# Hefesto: todo lo que falta (para la sesión MiniMax, 7-dic)

Úsalo junto con `~/Dev/reports/arranque-minimax-cerebro.md`, que fija las reglas, y con `~/Dev/reports/planes-para-minimax.md`, que tiene las rutas y el orden. MiniMax trabaja solo lo marcado **[MINIMAX]**. El resto se deja como está y se anota si encuentra algo.

## 1. Lo que MiniMax puede hacer solo ahora (planes sellados, no sensibles)
- **[MINIMAX]** `docs-legal-31-dias-r5` (hefesto-portal): docs del calendario legal. Destraba parte del release #61.
- **[MINIMAX]** `kit-arriendos-odoo-r3` y `kit-cotizaciones-odoo-r3`: el de cotizaciones continúa trabajo sin commitear; ese árbol no se borra.
- **[MINIMAX]** `carga-segura-prioridad` v11 (`~/ai-worktrees/config-claude-carga-prioridad`): los trabajos de producción de Hefesto pasan primero en la cola.
- **[MINIMAX]** `cierre-ci-vina` e `imprenta-suite-real` (dev-c9), si figuran como «no» en el índice.
- **[MINIMAX]** El bump a `laravel-muni-shared` 1.28.0 NO: es muni y no es de esta lista.
- **NO:** los kits n8n de dev-9f marcados «crítica fuera del arnés (PLAN=0)» ni los 32 «NO CONSTRUIR». Esperan a Codex (10-dic).

## 2. Esperan a Codex (10-dic): sensibles, sellados
- **Calify, bloquean abrirla:** `respaldos-contabo`, `calify-secretos-archivo`, `aislar-backoffice-de-api`, `separar-llaves-backoffice` y `calify-llaves-backoffice`, y `sentry-sin-cuerpos`.
- **Scaffold #249, en este orden:** `RLS r5`, `credenciales-r2`, `emisores-datos` con los pivotes, `stepup-mfa-r2`, `llm-privacidad-r2` y `compose-redes-aisladas-r2`.
- **Portal (release #61):** `portal-registro-cerrado-r3`, `registro-0020-contexto-r4` y `tope-ia-concurrencia-r4`.
- **Registro:** `panel-reader-v2`. **Recordatorios:** `isla-propia-sin-muni-r4`.
- **Odoo:** `distribuidora-odoo-admin-passwd-r4` y `mantenciones-odoo-admin-passwd-r4` (clave maestra).
- **Skill:** `revisores-home-lista-blanca` v8 y `copilot-cuota-por-cuenta`.

## 3. Sin plan sellado todavía (los escribe o critica Codex el 10-dic)
- **Scaffold:** `module-add r3`, `importer-py r3`, contrato de isla, propagación de AuthorizesRequests.
- **Calify:** arreglos de eliminar cuenta (calify-fit #10), Health Connect con app Capacitor en Play y foto con IA (Anthropic, solo con ZDR). Los specs ya están aprobados.
- **Correo (Sección T):** el repo `hefesto-laravel-correo`. Spec aprobado, plan sensible.
- **Hefesto Servicios** (5 apps en una base): plan sellado, pero espera a que se cierre #249.
- **DTE:** el redactor del spike, que hoy deja nombre y domicilio del emisor; es precondición para volver a correrlo.
- **Kits n8n:** unos 32, con plan a la medida cada uno.
- **El resto:** traspaso de 83 MVP y Bolsillo.

## 4. Lo que solo puede hacer César (MiniMax no lo intenta)
- **Calify:** crear el bucket R2 `hefesto-servidor-respaldos` y su token, cargar los 4 valores y las 2 claves restic, y guardarlas en Vaultwarden. Además, la Tarea 0 de las llaves del backoffice, los puntos A con el abogado y aprobar la política de privacidad en el panel.
- **Registro:** confirmarle a dev-71 en su chat la migración 0001-0020 con pg_dump previo, si todavía no lo hizo.
- **Packagist:** reservar el vendor «hefesto».
- **Bolsillo:** el token de la CNE y WhatsApp Business.
- **Identidad git de muni:** dar el OK (comando en el resumen de contexto-presupuesto).

## 5. Reglas para MiniMax en Hefesto
- Org `Hefesto-spa`, con el token de la cuenta personal o admin según el script. Nunca usa infraestructura municipal.
- Merge a develop solo con `ci-github.sh` en 0 (guardando el rc antes de cualquier pipe) y `--match-head-commit`. Nunca a main.
- Los repos con el ruleset «CI listo» no aceptan PR en rojo ni atrasados.
- Si un plan sensible aparece como «no» por error, NO lo construye y lo anota.
