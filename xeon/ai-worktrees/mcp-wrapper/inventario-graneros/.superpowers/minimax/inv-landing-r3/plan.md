# inv-landing-r3: la portada de r2 con muni-ui 0.23.1 y revisión consolidada

## Por qué esta ronda
r2 (`.superpowers/minimax/inv-landing-r2/plan.md`, sellado sobre `0894708`) se construyó entera (commits `aa1df00`,
`3f7897a`, `35e4151`) salvo un punto: `laravel-muni-ui` 0.24.0 no es instalable. MiniMax dejó `bloqueo.md` y el arnés
corta la revisión de r2. Esta ronda acepta el bloqueo y revisa todo junto: la base es `0894708`, así que el diff incluye
la construcción de r2 más el único cambio nuevo (Tarea 1).

Decisión del arquitecto: se queda en 0.23.1. `laravel-muni-mfa` v1.26.3 exige `laravel-muni-ui` hasta `^0.23`;
publicar mfa con `|| ^0.24` lo hace César, fuera de esta ronda. Entre 0.23.1 y 0.24.0 no cambia ningún componente ni el
CSS del kit (solo el recurso ARCOP de privacidad): la portada es idéntica. El bump a 0.24 queda como pendiente aparte.

## Diagnóstico
- `tests/Feature/Sitio/PortadaDisenoAprobadoTest.php:117`: MiniMax cambió la aserción del plan r2
  (`toStartWith('v0.24.')`) por `toStartWith('v0.23.')`. Fijarla a 0.23 rompería el test el día del bump. Debe aceptar
  0.23.1+ o 0.24.x.
- Todo lo demás de r2 (contenido en `config/sitio.php`, componentes del kit, pie solo con el correo, DM Sans, CSS,
  e2e) se revisa contra el plan r2, que sigue vigente salvo el punto del kit.

## Datos de cliente: no

## Patrones de diseño (Refactoring Guru)
**No**: una aserción de versión.

## Reglas del constructor
- Worktree `/home/cesar/ai-worktrees/inv-landing-r3`, rama `feature/dev-2a-landing-r3` (ya contiene r2).
- Solo se modifica `tests/Feature/Sitio/PortadaDisenoAprobadoTest.php`, solo el bloque del comentario y la aserción de
  versión del test «el lock trae el kit de muni-ui con los componentes que usa la portada». Prohibido tocar el resto,
  Docker, `CARGA_MAX*`, composer, npm install, push, `verificacion.txt` y el plan. No leer `.env`.
- Commit: `git -c core.fsmonitor=false commit --only -m '<español, con el porqué>' -- tests/Feature/Sitio/PortadaDisenoAprobadoTest.php`, sin atribución a una IA.

## Tarea 1: la aserción de versión admite 0.23.1+ y 0.24.x
Reemplaza el comentario de 6 líneas y la aserción por exactamente:
```php
    // La 0.24.0 hoy no es instalable: laravel-muni-mfa v1.26.3 exige laravel-muni-ui ^0.23 como
    // máximo. Entre 0.23.1 y 0.24.0 no cambia ningún componente ni el CSS (solo el recurso ARCOP),
    // así que se acepta 0.23.1+ o 0.24.x, para que el bump futuro no rompa este test.
    expect($kit['version'])->toMatch('/^v0\.(23\.[1-9]|24\.)/');
```
El bucle de los componentes queda igual.

Verificación (verde; el rojo de la portada está en la evidencia de r2):
`bash $S/verificar.sh inv-landing-r3 1 '~/bin/carga-segura inv-landing -- /home/cesar/ai-worktrees/.herramientas/inv-landing-r3-pest.sh tests/Feature/Sitio'`

## Tarea 2: recursos, Pint y PHPStan sobre el HEAD final
Sin cambios de código. Verificación:
`bash $S/verificar.sh inv-landing-r3 2 '~/bin/carga-segura inv-landing -- bash -c "cd /home/cesar/ai-worktrees/inv-landing-r3 && npm run build && ./vendor/bin/pint --test && ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress"'`

## Verificación final (arquitecto)
`red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` con salida 0; capturas 1440/390 claro y oscuro;
CI en GitHub con `ci-github.sh`.

## Fuera de alcance
El bump a 0.24 (depende de publicar mfa); la extracción de hero/pasos/rejilla al kit (después de producción).

## Crítica
ARQ_CRITICA_PLAN=0: ronda de una aserción más revisión consolidada; DeepSeek vetado en muni, gemini/agy suspendidos.

PLAN_LISTO
