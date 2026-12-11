# seg-e2e-develop-r1b — Develop en verde: cinco E2E rotos y mitigación del cuelgue de Setup PHP

Worktree `/home/cesar/ai-worktrees/seg-e2e-develop`, rama `fix/e2e-develop-1dic` desde `origin/develop` (8132d664). El push lo hace el arquitecto. Bloquea el release 2 (#407 develop→main).

## Diagnóstico (CI de #407, run 46646316251, intento 2; los mismos tests fallan en el intento y en su retry, así que son deterministas)

1. `e2e/tests/consola-sala-reflow.spec.ts:116`: a 390 px con «Más» cerrado, el `header` de la sala mide **207 px** y el límite es 200 (`:125`).
2. `e2e/tests/consola-sala-registrar-incidente.spec.ts:103`: después de Esc y reabrir, no existe el textbox `/nombre del informante/i` dentro del diálogo «Registrar incidente». Puede que el diálogo no se reabra, que el campo haya cambiado de nombre o que esté plegado.
3. `e2e/tests/publico-comprobante.spec.ts:81`: hay una strict mode violation. `getByText(/\/consultar/)` dentro de `.sp-comprobante` encuentra 2 elementos: el `<p class="hidden print:block">` y el `<a href=…/consultar#c=…>`. Viene de #403 (consulta por código), que agregó el enlace.
4. `e2e/tests/publico-denuncia-errores.spec.ts:45`: el error «Dinos cuándo ocurrió.» existe, pero queda fuera del viewport (ratio 0) y el foco no lo lleva a la vista.
5. `e2e/tests/publico-presupuesto.spec.ts:41`: el **CLS de /login es 0.198**, y el límite es < 0.1. Lo causa `DIV.card`, que pasa de y=302 y alto=305 a y=102 y alto=705 a los 1060 ms en 4G lenta.
6. **Infra:** `shivammathur/setup-php` se cuelga entre 8 y 33 min en las VM del Xeon. `escenarios-terreno` tiene `timeout-minutes: 12` (`.github/workflows/ci.yml:~1490`). La mitigación propuesta por dev-45 escribe solo configuración en una VM efímera.

**Regla de corrección (arquitecto):**
- Cada rojo se diagnostica con su causa real. Con `git log -S` o `git bisect` sobre `origin/develop` se identifica el commit que lo introdujo, y eso se anota en `reporte.md`.
- Si cambió el **producto** a propósito, por ejemplo un texto o un enlace nuevo, se ajusta el test para que pruebe la intención original **sin debilitarla**: sin quitar aserciones ni subir umbrales.
- Si el producto se **rompió**, se arregla el producto.
- **Prohibido:**
  - subir los 200 px de (1);
  - subir el 0.1 de CLS de (5);
  - quitar `toBeInViewport` de (4);
  - marcar tests como `skip`, `fixme` o `flaky`.


## Por qué existe este slug (arquitecto, 2-dic)

Es la misma ronda que `seg-e2e-develop-r1`, ya construida y APROBADA, sin código nuevo. Se reabre porque su aprobación se apoyó en un `verificacion.txt` que el arquitecto retocó con `_planes/retirar-interrumpidos.py` para cerrar bloques cortados por reinicios del Xeon. El script cambia `rojo=0` a `rojo=RETIRADO` e inserta `fin … exit=interrumpida` y una NOTA: edita líneas existentes y viola la regla «`verificacion.txt` es de solo anexar» (César, 2026-12-01). El archivo viejo y su respaldo se conservan como evidencia. Acá se repite la evidencia con un `verificacion.txt` nuevo, solo anexado. Base de la revisión: `8132d664`. La rama ya integra los merges `ab77ae11` (npm) y `08655af4` (APK): quedan FUERA DE ALCANCE de esta revisión, porque cada uno se revisa en su propio carril (`seg-e2e-npm-r1` y `seg-e2e-apk-r2`). Rojos: el de CLS se repite (`cls-login.sh anterior` arma solo el árbol anterior). Los rojos de Pest de la Tarea 1 y de Playwright y Vitest de la Tarea 2 exigen deshacer el arreglo en un árbol compartido, así que se citan del archivo viejo: son bloques que el script NO tocó (solo tocó las líneas 449 y 15717 de la suite final). El reporte da las líneas exactas.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No, porque son correcciones puntuales de regresiones y de configuración del CI, sin variantes que modelar.

## Tarea 1 — Mitigación del cuelgue de Setup PHP

En **todos** los workflows de `.github/workflows/`, justo **antes** de cada paso `uses: shivammathur/setup-php@…`, agregar:

```yaml
      - name: apt y curl robustos (mitigación CI Xeon, 1-dic)
        run: |
          printf 'Acquire::Retries "3";\nAcquire::http::Timeout "30";\nAcquire::https::Timeout "30";\n' | sudo tee /etc/apt/apt.conf.d/80-ci-xeon >/dev/null
          printf 'speed-limit = 1000\nspeed-time = 60\nretry = 3\nconnect-timeout = 20\nshow-error\n' | sudo tee /root/.curlrc >/dev/null
          printf 'speed-limit = 1000\nspeed-time = 60\nretry = 3\nconnect-timeout = 20\nshow-error\n' > "$HOME/.curlrc"
```

Además, agregar `timeout-minutes: 8` **al paso** de setup-php, no al job.
- Si algún job corre en `ubuntu-latest` sin `sudo` sin contraseña, el paso vale igual porque los runners hosted tienen sudo.
- Si algún job corre en un contenedor sin sudo, documentarlo en `reporte.md` y usar `if: runner.environment == 'self-hosted'` o el equivalente.

**Test:** si el repo tiene tests de contrato de workflows (busca en `tests/` los que lean `.github/workflows`, por ejemplo con `grep -rl "workflows/ci.yml" tests`), agregar uno que exija el paso de mitigación antes de cada setup-php y el `timeout-minutes` en ese paso. Si no los hay, crear `tests/Feature/WorkflowsMitiganCuelgueDeSetupPhpTest.php`, que parsea los YAML con `Symfony\Component\Yaml\Yaml`.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-e2e-develop-r1b 1 [--rojo] '~/bin/carga-segura seg-e2e-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-e2e-develop tests/Feature/WorkflowsMitiganCuelgueDeSetupPhpTest.php'` (o la ruta del test de contrato que corresponda; si cambia, anótalo en reporte.md).

Commit: `ci: reintentos y plazos de apt/curl antes de setup-php para que un cuelgue de descarga no se coma el job`.

## Tarea 2 — Los cinco E2E

1. Preparar el entorno E2E tal como lo hace el CI: leer en `.github/workflows/ci.yml` los jobs «Playwright E2E (1/2)» y «(2/2)» y reproducirlos en local con MariaDB y Redis en contenedores propios (`seg-e2e-*`). Todo lo pesado va por `~/bin/carga-segura seg-e2e-… --`.
2. Reproducir cada rojo con `npx playwright test <spec>:<línea>` desde `e2e/`, aplicar la regla de corrección y dejarlo en verde. Para el (5), corregir la causa del salto de `DIV.card` en /login, por ejemplo reservando el alto con `min-height` o `aspect-ratio` desde el primer render, sin tocar el umbral.
3. Correr los 5 specs juntos.

Verificación:
- `verificar.sh seg-e2e-develop-r1b 2 [--rojo] '<comando exacto de Playwright que corre los 5 specs, igual al del CI>'`. El rojo se registra antes de corregir.
- `verificar.sh seg-e2e-develop-r1b 2 '~/bin/carga-segura seg-e2e-vitest -- npx vitest run'`

Commits: uno por causa, con un mensaje en español que explique el porqué, por ejemplo `fix(login): reserva el alto de la tarjeta para que no salte al cargar`.

## Verificación final

- `verificar.sh seg-e2e-develop-r1b final '~/bin/carga-segura seg-e2e-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-e2e-develop tests/Feature tests/Unit'`
- `verificar.sh seg-e2e-develop-r1b final '~/bin/carga-segura seg-e2e-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-e2e-develop-r1b final '~/bin/carga-segura seg-e2e-tsc -- npx tsc --noEmit'`
- `verificar.sh seg-e2e-develop-r1b final 'red-team-fuzzer .'`
- `verificar.sh seg-e2e-develop-r1b final 'universal-pattern-detector --with-semgrep .'`

Reglas:
- Comandos en primer plano.
- Repetir un comando fallido idéntico.
- **Nunca** editar `verificacion.txt`.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Nada sin commitear fuera de `.superpowers/`.
- No leer `.env` (es copia de `.env.example`; los valores locales van por variables de entorno al lanzar).
- No tocar contenedores que no hayas creado; al terminar, detener los tuyos.
- Playwright con `prefers-reduced-motion`, cerrando el navegador.
- Sin push.

## Fuera de alcance

Telefonía, release 3, push, PR y merge.

## Crítica del plan

Bloqueante del release 2. Se sella con crítica (ARQ_GEMINI_MUNI=1); revisa Opus y confirma Codex.

PLAN_LISTO
