# Crítica de otra casa — limitadores-rutas-cacheadas (ronda 12)

- Cuenta: agy cuenta 1 (~/.gemini de César), invocación directa, repo en solo lectura (bwrap)
- Casa: Google Antigravity / Gemini (agy por defecto (agy1.sh)), ARQ_GEMINI_MUNI=1 — no Claude
- Fecha: 2026-12-07 00:11 -0300
- Plan criticado: sha256 d1162281f3fe053e

revisor=agy cuenta 1 (directo, bwrap solo lectura) casa=Google/Gemini
fecha: 2026-12-07T00:07:20-03:00 contexto: git archive HEAD ae618a7 + .superpowers/minimax/limitadores-rutas-cacheadas/plan.md
---
Se contrastó [plan.md](file:///home/cesar/.cache/agy1.JMao51/.superpowers/minimax/limitadores-rutas-cacheadas/plan.md) contra el código real del repositorio:

- **Despliegue y causa raíz**: verificados [.github/workflows/desplegar.yml](file:///home/cesar/.cache/agy1.JMao51/.github/workflows/desplegar.yml#L810-L823), [docker/docker-entrypoint.prod.sh](file:///home/cesar/.cache/agy1.JMao51/docker/docker-entrypoint.prod.sh#L80) y [bootstrap/app.php](file:///home/cesar/.cache/agy1.JMao51/bootstrap/app.php#L32-L42).
- **Los 11 limitadores, sus cuerpos, rangos de comentarios, referencias colgantes y `use`**: verificados línea a línea en [app/Providers/AppServiceProvider.php](file:///home/cesar/.cache/agy1.JMao51/app/Providers/AppServiceProvider.php#L307-L322), [routes/api.php](file:///home/cesar/.cache/agy1.JMao51/routes/api.php#L11-L108), [routes/consola.php](file:///home/cesar/.cache/agy1.JMao51/routes/consola.php#L9-L158), [routes/terreno.php](file:///home/cesar/.cache/agy1.JMao51/routes/terreno.php#L16-L333) y [routes/web.php](file:///home/cesar/.cache/agy1.JMao51/routes/web.php#L6-L93), así como la ausencia de limitadores en [routes/sitio.php](file:///home/cesar/.cache/agy1.JMao51/routes/sitio.php), [routes/api/inventario-telemetria.php](file:///home/cesar/.cache/agy1.JMao51/routes/api/inventario-telemetria.php), [routes/api/inventario-auditorias.php](file:///home/cesar/.cache/agy1.JMao51/routes/api/inventario-auditorias.php), [routes/channels.php](file:///home/cesar/.cache/agy1.JMao51/routes/channels.php) y [routes/console.php](file:///home/cesar/.cache/agy1.JMao51/routes/console.php).
- **Configuración, pruebas y herramientas**: verificados [config/inventario.php](file:///home/cesar/.cache/agy1.JMao51/config/inventario.php#L149-L155), [config/broadcasting.php](file:///home/cesar/.cache/agy1.JMao51/config/broadcasting.php#L47), [tests/Pest.php](file:///home/cesar/.cache/agy1.JMao51/tests/Pest.php#L21-L23), [tests/bootstrap.php](file:///home/cesar/.cache/agy1.JMao51/tests/bootstrap.php#L22-L27), [phpstan.neon](file:///home/cesar/.cache/agy1.JMao51/phpstan.neon#L20-L22), [app/Http/Controllers/QrLegadoController.php](file:///home/cesar/.cache/agy1.JMao51/app/Http/Controllers/QrLegadoController.php#L30), [app/Http/Controllers/Api/V1/SaludController.php](file:///home/cesar/.cache/agy1.JMao51/app/Http/Controllers/Api/V1/SaludController.php#L29-L50), [CLAUDE.md](file:///home/cesar/.cache/agy1.JMao51/CLAUDE.md#L159) y [.ai/rules/reglas-y-boost.md](file:///home/cesar/.cache/agy1.JMao51/.ai/rules/reglas-y-boost.md#L47).
- **Cobertura de tests y seguridad**: los centinelas (`1201..1205`) evitan falsos verdes por colisión de valores; la prueba de subprocesos con `APP_ROUTES_CACHE` (arranque consola + HTTP con `APP_RUNNING_IN_CONSOLE=false` y barrido de middlewares cacheados) y las pruebas estructurales (búsqueda en `routes/` y tokenización con profundidad de llaves en `AppServiceProvider::boot()`) verifican el arreglo de forma concreta y sin introducir riesgos de seguridad ni tocar la base de datos.

Nota menor no bloqueante:

1. `[FORMA]` En `plan.md:370` se dice «si las cinco sondas están sanas», pero [app/Http/Controllers/Api/V1/SaludController.php](file:///home/cesar/.cache/agy1.JMao51/app/Http/Controllers/Api/V1/SaludController.php#L29-L50) ejecuta cuatro sondas (`db`, `redis`, `cola`, `ocr`) y devuelve cinco booleanos incluyendo `ok`. Corrección exacta: cambiar «las cinco sondas» por «las cuatro sondas (`db`, `redis`, `cola`, `ocr`)». No afecta qué se construye ni el criterio de verificación (`código distinto de 500 y JSON con la clave ok`).

CRITICA: SIN_OBJECIONES
--- rc=0
