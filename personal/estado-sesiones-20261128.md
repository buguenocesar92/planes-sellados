# Estado de sesiones tras el reinicio (28-nov)

Sesiones reabiertas en tmux con Remote Control (nombre tmux = nombre en Remote Control). En VS Code:
Tasks: Run Task → «Claude: abrir todas las sesiones» (o automático al abrir ~/Dev).

| tmux | sesión | Estado reportado | Espera |
|---|---|---|---|
| hefesto-requerimientos | dev-1b (antes dev-2a) | 6 ramas intactas, aprobadas en local con develop integrado | CI: #145 (relanzar jobs por caché composer), #143, luego req-api/R1/mejoras. César: visto bueno de capturas de R6 (portal) |
| plane-graneros | dev-8f | sin código pendiente, todo aprobado | CI: push de pilas tras Graneros. César: fusionar scripts#14→#15 y ci-xeon#30, crear identidad-git-muni.env, encender Plane/timer, cuenta Google personal, firma por entidad |
| hefesto-obsidian | dev-8d | obsidian-fix-restos construido (falta revisión Antigravity); obsidian-fix-avisos relanzado desde tarea 3 | CI: push/PR feature/obsidian-sync. César: autorizar push y si se exporta OBSIDIAN_VAULT_PATH |
| coordinador-dev-1e | dev-2e (ex dev-1e) | coordina. Seguridad: R7 en producción; R8 #374 dividido: R8a (E2E medianoche, setup-java, healthchecks) subiéndose con dev-6f (ex dev-49), prefork a R9 tras diagnóstico. CI muni 6 slots solo seguridad; CI personal detenido | César: token Hefesto con acceso a los 9 hefesto-laravel-*, 2 compuertas de inventario, 7 saltos de major, firma de main de dispositivos/ferias-api |
| seguridad-graneros-dev49 | dev-6f (ex dev-49) | reabierto; recibe R8a | turnos de CI |
| inventario-graneros | dev-74 (devsecops-20261127) | En develop: ferias #131/#132, dispositivos #142, scaffold-pwa #195, seguridad #375, dahua #26, network #47. Evaluación PHP 8.6 en 2 subagentes vía carga-segura | CI: plataforma #129 (luego #128), cas #8 (luego #7). César: activar Actions en inventario-graneros (#1 sin workflows), encender QUEUE_PREFORK en prod (#374), mergear ai-core #3 y vigilancia-ia #1 |
| muni-ui-deps | dev-48 (barrido deps muni) | aprobados cas, network_discovery, dahua-reports; 10 en cola de a uno por carga-segura (Filament 5.12 con shield y mfa fijados; scaffold, dahua-bridge, muni-ui en ronda 2) | CI: 10 PR de composer-audit y token. César: release a main de dispositivos y ferias-api (AUTORIZAR_MAIN) y 7 saltos de major |
| hefesto-md-crud | dev-09 (motor declarativo) | #147, #150, #151 ya en develop; pilas md-sync y md-preset con develop integrado; md-php-validador y md-endurece-menor aprobados; verificando suites por carga-segura | CI de Hefesto para abrir los PR de a uno. Sin decisiones de César |
| venta-puestos | dev-f0 | 8 PR a develop (#168-#175) sin fusionar; #168 y #170-#174 con CI en curso; #169 y #175 rojos por carreras contra disparadores del emulador: reconstruye los arreglos (MiniMax, revisa Antigravity) | César: #165 (puestos extra) |
| inventario-graneros-2 | dev-08 | código terminado e integrado en local (716beea, suite verde); empujando feature/inventario-olas-1-2 por carga-segura para PR a develop | CI: turno de dev-49. César: si strix-guard bloquea, aprobar ~/Dev/reports/muni/inventario-graneros-allowlist-propuesta.toml |
| hefesto-import | dev-96 | sin código local; #148 y #149 en develop; worktree intacto (07da503) | #141: que el coordinador corrija COMPOSER_GH_TOKEN (404 en hefesto-laravel-*) y CI de Hefesto para relanzar sus 2 jobs rojos |
