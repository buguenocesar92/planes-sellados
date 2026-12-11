# Estado de carriles — 21-nov ~12:30 (cuota semanal de Claude agotada hasta el 22-nov 13:00)

Scripts y logs: /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad (mm4-*.log, dev-*.log, r8.log).

## Seguridad
- R8 en develop (PR #284); PR a main #285 con CI corriendo; desplegar.sh lo mergea y despliega (APLICAR_MIGRACIONES solo en esa corrida). Luego cola-r9c.sh arma R9 (incidentes en vivo + accesibilidad + APK servidor validado).

## Otros sistemas (solo develop; NO a producción hasta confirmar variables)
- En develop: credenciales (purgas, límite de intentos), control-acceso (purgas), dispositivos, rrhh.
- CI en curso → develop: discapacidad #123, feria #137, licencias #154.
- laravel-muni-acceso #15: CI rojo (CandadosDeAccesoTest, el segundo factor de la subida Livewire) → Codex planifica la corrección, MiniMax construye, se republica.
- ferias-api #106: merge a develop bloqueado por PR abiertos a main de OTRA sesión (#83 hotfix redis, #84 assets en la imagen). Decisión de César.
- paginaweb (= web-graneros, mismo remoto): ronda 2 (los enlaces public/assets, uploads y docs/docs hacia /app se ocultan con skip-worktree antes de revisar).
- Codex planifica (sin Claude): muni-shared (entero + retención 0), muni-mfa (tope diario), credenciales bitácora, control-acceso auditoría, feria timeout Webpay, licencias vigencias.

## Pendiente de César
- Variables de producción a confirmar antes de llevar a main: ver los PR (sección «Antes de llevar a producción»). El chequeo automático de valores efectivos no corrió (cuota).
- licencias routes/web.php:456: throttle encadenado tras ->group() que no aplica (activar = límite nuevo).
- Allowlist strix-guard seguridad-graneros: stopword "de-prueba" agregada.
- Servicios ci-xeon-podador y ci-xeon-cve-autofix en failed (sin diagnosticar; cve-autofix pausado a propósito el 19-nov).
