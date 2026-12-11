# hefesto-laravel-ui — banco de la línea original: ui-sistema con «no-preference» (PR #25)

Fecha: 2026-12-04. Rama `feature/claude-kit-linea-original`. HEAD `3a48d67`.

## Causa (comprobada en CI)

El slug de diagnóstico `banco-linea-sistema-diag` (`4a9bf5b`, run 47281812791) midió, con Playwright 1.65.2 y
Chromium 159.0.8154.6, que al emular `no-preference` el navegador responde `light=True` y `no-preference=False`. Por eso
el fondo de `ui-sistema` sale crema. El CSS (`resources/css/hefesto-ui.css:208`) es correcto. Lo obsoleto era la
expectativa del banco. Sigue sin explicar por qué el banco pasó el 3-dic con el mismo pin: de ese run ya no queda el log.

## Cambio (`3a48d67`, solo pruebas)

- `tests/navegador/linea-original.py`:
  - `ESPERADO["ui-sistema"]` queda solo con `light` y `dark`, con comentario y docstring que explican el porqué;
  - el bucle salta los esquemas que la página no espera (primera línea del bucle);
  - imprime `RECORRIDOS <motor> <n>`.
- `tests/LineaOriginalNavegadorTest.php`:
  - un candado estático con las claves exactas de las 9 páginas y la posición del salto;
  - en el banco real, el conteo exacto: Chromium 52 y Firefox 24.
- El CSS no se tocó. Si «sistema sin preferencia» debe verse claro u oscuro es una decisión de diseño de César.

## Construcción y revisión

- Construyó **Codex** con la opción B (`banco-sistema-construye.sh`). La crítica de Codex hizo 5 objeciones y las 5
  quedaron incorporadas antes de sellar. Sellado con la excepción de Brain (`ARQ_CRITICA_PLAN=0`).
- Hubo un **defecto mío en el plan.** El final remoto buscaba `RECORRIDOS chromium 52` en el log de Actions, pero Pest
  solo imprime la salida del banco cuando el test falla. El `revisar` de `banco-linea-sistema` devolvió CAMBIOS por
  compuerta mecánica. dev-8e autorizó el slug de solo evidencia `banco-linea-sistema-evidencia`, que verifica con el
  nombre del test del banco real (ver `banco-linea-sistema/notas.md`). Además, `final-remoto.sh` tenía un falso
  negativo por SIGPIPE con `pipefail`, ya corregido.
- **Revisión: APROBADO, definitivo.** Fuera de zona sensible. Modelo aprobador según `consultas.log`:
  `claude-opus` (2026-12-04T06:17:34). Una nota menor: la aclaración del docstring quedó pegada a la frase del
  activador explícito y no a la de «Sistema». Es redacción mía del plan y no afecta el comportamiento.

## Final remoto sobre `3a48d67`

`FINAL-REMOTO OK pr=25 head=3a48d67 run=47302946514`:
- `headRefOid = HEAD` e `isCrossRepository = false`;
- «Bancos de navegador» una sola vez y en `pass`;
- «Pint + PHPStan + Pest» en `pass`;
- en el log, `✓ it en Chromium y Firefox: tema que gana…` y `Tests: 586 passed (3306 assertions)`.

## Antes del merge (los pide dev-8e)

1. `behind_by=0` contra `develop`. **Hoy está en 2**: falta traer `develop` y repetir los checks y el final remoto.
2. `workflow-token-sha` en `develop`, porque trae `--fail-on-incomplete` en los workflows.
3. #26 (densidad): traer `develop` después del merge de #25.
