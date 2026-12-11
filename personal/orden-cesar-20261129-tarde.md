César, 29-nov 11:50 (vía dev-b4). ORDEN: terminar todo. Roles vigentes: orden-roles-20261129.md (Fable 5.2 arquitecto,
MiniMax construye —si no hay saldo haiku/sonnet—, revisa Antigravity/Codex/Claude; máximo de subagentes; todo lo pesado
por ~/bin/carga-segura). Prioridad de CI: seguridad → inventario → resto muni → Hefesto. No esperes confirmación: sigue.

MUNI (cada sesión, en SUS repos):
1. Cierra tus PR abiertos: CI verde estricto (todos pass/skipping sobre el headRefOid) y fusiona a develop. A main solo
   con el runbook del repo (AUTORIZAR_MAIN lo da César/dev-b4): deja el PR develop→main listo y avisa a dev-b4.
2. CVE y Dependabot: deja en cero los avisos abiertos (composer audit, npm audit, alertas de GitHub).
3. Últimas versiones: PHP 8.6, Laravel, Filament, Livewire y dependencias al día; reporta qué repo queda atrás y por qué.
HEFESTO: sigue tus carriles. Además revisa el ciclo completo MVP → producción (scaffold, import, graduar, studio, CI/CD,
despliegue Contabo, observabilidad, respaldo): lista huecos y mejoras de funcionalidad y CONSTRÚYELOS con el flujo
(spec → plan sellado → construcción → revisión). CI de Hefesto va después de la muni: avanza en local.
Al terminar cada bloque: una línea en ~/Dev/reports/<muni|personal>/avance-20261129.md (repo, qué, estado, qué falta).
