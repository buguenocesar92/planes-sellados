# seg-consulta-codigo-r6 — ajustes de la parada de diseño aprobada por César

Worktree `/home/cesar/ai-worktrees/seg-consulta-codigo`, rama `feature/consulta-por-codigo`, base = HEAD actual. Esta rama ya incluye la fusión de `bugfix/telefono-1511-configurable` (PR #394, el teléfono configurable). Sin push. César aprobó la parada (30-nov ~16:00, vía dev-ec) con estas decisiones y ajustes.

## Diagnóstico

1. **Fuente del código.** El campo del código usa `system-ui`, y el spec (§10) pide monoespaciada. César decidió **monoespaciada**.
2. **Tema.** `/consultar` y el canje tienen un solo tema oscuro fijo en el layout (`resources/views/consulta/layout.blade.php`, o el que usen estas vistas), que no sigue `prefers-color-scheme`. César decidió **claro y oscuro según `prefers-color-scheme`**, con contraste AA en ambos.
3. **El 1402.** Ya resuelto por la fusión de #394. Falta comprobar que no quede ningún `1402` en las vistas de consulta ni en el canje, incluidas `resultado.blade.php` y `recuperar`.
4. **Área táctil del enlace del teléfono.** Mide 32×19 px. El mínimo es 24×24 y lo ideal 44×44 (WCAG 2.5.8).
5. **`GET /consultar/recuperar`** responde `Cache-Control: no-cache` y debe ser **`no-store`**, como el resto de la consulta.
6. **El canje entrega el código, pero no muestra el estado del aviso** (spec §5.2). Tras un canje válido, el vecino debe ver el estado, igual que en una consulta con código.
7. **El corte del canje** (90 días) se cuenta desde el día **siguiente** a la publicación. Esto ya está en `docs/DESPLIEGUE.md`: verificar que el texto lo diga sin contradicción.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: son ajustes de vista, CSS y una respuesta.

## Tarea 1 — Tema claro y oscuro, fuente monoespaciada y área táctil

1. **Tests primero (rojo, Pest):**
   - **(d1)** El HTML de `/consultar`, el resultado y `/consultar/recuperar` incluye estilos con `@media (prefers-color-scheme: light)` y `(prefers-color-scheme: dark)`, o variables `light-dark()`. Afirmar la presencia del mecanismo elegido.
   - **(d2)** El `input` del código lleva una clase o estilo con `font-family` monoespaciada, por ejemplo `ui-monospace, SFMono-Regular, Menlo, Consolas, monospace`.
   - **(d3)** El enlace del teléfono lleva la clase de área táctil, con `min-height:44px` y `display:inline-flex`/`padding` equivalente.
   - **(d4)** `GET /consultar/recuperar` responde `Cache-Control` con `no-store`.
   - **(d5)** Ninguna vista bajo `resources/views/consulta/` contiene `1402`.
2. **Implementación:**
   - Definir los colores del layout de consulta como variables, con una paleta clara además de la oscura actual. Usar los tokens del sitio público si existen: buscar en `resources/views/sitio/` y `resources/css/`.
   - Contraste AA en ambos temas: texto 4,5:1 y bordes de control 3:1. Anotar en `reporte.md` los pares de colores con su contraste calculado.
   - Campo del código monoespaciado.
   - Enlace del teléfono con área de 44×44: `display:inline-flex; align-items:center; min-height:44px; padding-inline:…`.
   - `no-store` en `recuperar`, con el mismo middleware o cabecera que usa `/consultar`.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo-r6 1 [--rojo] '~/bin/carga-segura seg-concod-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consulta-codigo tests/Feature/Publico tests/Feature/Sitio'`

Commit: `feat(consulta): tema claro y oscuro, código en monoespaciada y teléfono con área táctil de 44 px`.

## Tarea 2 — El canje muestra el estado del aviso

1. **Test primero (rojo, Pest)**, **(c1)**: tras un canje válido (folio + RUT de un aviso anterior al corte), la respuesta muestra el código nuevo **y** el estado del aviso: el mismo bloque de estado y la línea de tiempo que ve una consulta con código. Un canje fallido sigue con la respuesta uniforme de hoy.
2. **Implementación:** tras emitir el código, reutilizar la vista o el componente del resultado de la consulta (`resultado.blade.php` o su parcial) para mostrar el estado. **No duplicar** la lógica de qué se muestra. Mantener las cabeceras `no-store`, `no-referrer` y `noindex`.

Verificación: `verificar.sh seg-consulta-codigo-r6 2 [--rojo] '<Pest de la Tarea 1>'`.

Commit: `feat(consulta): el canje muestra el estado del aviso junto con el código nuevo`.

## Tarea 3 — Corte del canje y CHANGELOG

- Verificar que `docs/DESPLIEGUE.md` diga, sin contradicciones, que `CONSULTA_CANJE_CORTE` se fija al **día siguiente** de la publicación y que los 90 días cuentan desde ahí.
- `CHANGELOG.md`: tema claro y oscuro, monoespaciada, área táctil y estado en el canje.

Verificación: `verificar.sh seg-consulta-codigo-r6 3 '~/bin/carga-segura seg-concod-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consulta-codigo tests/Feature/DocumentacionAlDiaTest.php'`

Commit: `docs(consulta): corte del canje al día siguiente de publicar y ajustes de la parada`.

## Verificación final

- `verificar.sh seg-consulta-codigo-r6 final '<Pest de la Tarea 1>'`
- `verificar.sh seg-consulta-codigo-r6 final '~/bin/carga-segura seg-concod-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-consulta-codigo-r6 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano. Repetir un comando fallido **idéntico**. Una corrida en rojo se registra **solo** con `--rojo`. Citar solo archivos que existan.

## Fuera de alcance

La lógica de búsqueda y de cifrado (ya aprobada), la PWA, push, PR y merge.

## Crítica del plan

Ajustes de diseño aprobados por César; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
