# seg-consulta-codigo-r5 — el código no queda en claro en el historial de Inertia

Worktree `/home/cesar/ai-worktrees/seg-consulta-codigo`, rama `feature/consulta-por-codigo`, base = HEAD actual. Sin push. Zona sensible. Hallazgos de la segunda casa (Opus, `~/ai-worktrees/_logs/opus2-consulta-codigo-r4.md`).

## Diagnóstico

1. **[MEDIO] El código queda en claro en el historial del navegador.** La página Inertia del comprobante lleva `recibida.codigo`, e Inertia guarda las props de la página en `history.state` **en claro**. Cualquiera con acceso al navegador (equipo compartido, extensión) lo recupera con «atrás». El punto de entrada es `app/Http/Controllers/DenunciaCiudadanaController.php:102` o `app/Http/Middleware/HandleInertiaRequestsPublico.php:39`.
2. **[BAJO, test]** `tests/Feature/Publico/ComprobanteConCodigoTest.php:106` lee el handler de sesión **antes** de que se guarde, con el driver `array`, así que su `not->toContain` pasa siempre. La versión de emergencia (`:183-201`) sí mide la fila de `sessions`.
3. **[Spec]** Hay que corregir el spec (§ enlace) sobre el historial. `history.replaceState` borra el código de la barra, pero el historial global del navegador ya registró `/consultar#c=CÓDIGO`. El spec debe declararlo como riesgo residual.
4. **Verificado (sin cambios):** en producción el mailer es `graph` (leído el 30-nov), así que el correo con el código no queda en `laravel.log`. Que `.env.example` traiga `MAIL_MAILER=log` es solo para desarrollo.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: se activa una opción de Inertia y se ajustan un test y el spec.

## Tarea 1 — Historial cifrado en las páginas con código

1. **Tests primero (rojo):**
   - **(i1, Pest)** La respuesta Inertia del comprobante de denuncia con código, y la de emergencia si es Inertia, lleva `encryptHistory: true` en el objeto de página (`$response->assertInertia(fn ($p) => $p->where('encryptHistory', true))` o leyendo el JSON `page`).
   - **(i2, Pest)** Las páginas públicas **sin** código (por ejemplo `/consultar` vacía o la portada Inertia, si la hay) **no** se ven afectadas. Fijar el valor que tienen hoy.
2. **Implementación:** activar `Inertia::encryptHistory()` **solo** en las respuestas que llevan código: en el controlador, o en el middleware cuando la página lleve `recibida.codigo`. Revisar en `vendor/inertiajs/inertia-laravel` el API de la versión instalada antes de escribir. Si cifrar el historial exige `Inertia::clearHistory()` al cerrar el flujo, documentarlo.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo-r5 1 [--rojo] '~/bin/carga-segura seg-concod-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consulta-codigo tests/Feature/Publico'`

Commit: `fix(consulta): el historial del navegador va cifrado en las páginas que muestran el código`.

## Tarea 2 — Test del comprobante de denuncia y spec

- Igualar `ComprobanteConCodigoTest.php:106` a la versión de emergencia: medir la fila de `sessions` con el driver `database` tras guardar la sesión.
- En el spec (`docs/superpowers/specs/2026-11-30-consulta-solo-codigo-o-enlace-design.md`, § enlace), corregir la frase sobre el historial y agregar el **riesgo residual**: el historial global del navegador y su sincronización conservan la URL con el fragmento. Mitigaciones: el enlace se puede reemplazar con el canje, y en un equipo compartido se recomienda navegación privada.

Verificación: `verificar.sh seg-consulta-codigo-r5 2 '<el Pest de la Tarea 1>'`.

Commit: `test(consulta): el comprobante de denuncia mide la sesión persistida; el spec declara el riesgo del historial`.

## Verificación final

- `verificar.sh seg-consulta-codigo-r5 final '<el Pest de la Tarea 1>'`
- `verificar.sh seg-consulta-codigo-r5 final '~/bin/carga-segura seg-concod-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-consulta-codigo-r5 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano. Repetir un comando fallido **idéntico**. Una corrida en rojo se registra **solo** con `--rojo`. Citar solo archivos que existan.

## Fuera de alcance

`MAIL_MAILER` (producción ya usa `graph`), el canje repetido (aceptado por el spec), push, PR y merge.

## Crítica del plan

Ronda acotada por hallazgos de revisión; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
