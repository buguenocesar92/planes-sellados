# hefesto-portal: retoma 4-dic (madrugada)

Orden de Brain vía dev-8e: prioridad producción en Contabo. Repo en la org `Hefesto-spa/hefesto-portal`.

## Bloqueo común de CI
- «Pint + Pest» falla en todas las PR en el checkout de `buguenocesar92/hefesto-registro` (403). Lo resuelve el
  carril org-hefesto-spa de dev-8e más el paso (f) de César (agregar hefesto-registro al token fine-grained de la org).
  No toco ci.yml, desplegar.yml ni migrar.yml.
- `composer audit` rompía por laravel/framework 13.42.0 (CVE-2026-142611/142634/142626): **#52** sube a 13.45.0, solo
  composer.lock; va primero cuando se destrabe el checkout de registro. Después, mergear develop en cada rama.

## PR
| PR | Estado |
|---|---|
| #36 | cerrada/reabierta (evento de la org); CI en curso |
| #37 signudoc | develop fusionado (573c4cc; conflicto solo CHANGELOG); vendor reinstalado; PHPStan del hook OK |
| #47 subdominio | develop fusionado (40eaa68) + arreglo post-fusión (a295f94, Codex): `problemas(false)` y test de cookie por la VPN. Local: 211 tests de arranque/cookies/VPN en verde |
| #48 tope-ia | develop fusionado (173b4a9); local: 176 tests de arranque y topes en verde |
| #49 subencargados | r3 (5fa6072 + 7530027, Codex): R2 solo por https y fila «no activo» con proveedor encendido. Verde 38/38 + PHPStan + escáneres; **Gemini APROBADO** (ronda 3; rondas 1-2 por compuertas y un test de dos filas) |
| #50 a11y | Codex: APROBADO (solo bajos) |
| #51 panel-oscuro | Codex: APROBADO (sin hallazgos); parada visual de César antes de main |
| #31 sitio astro | develop fusionado (ca66b65); textos de Ley 21.719 correctos («entra en vigencia el 15 de octubre de 2027») |

Conflictos de #37/#47/#48/#31 resueltos por Codex. Revisión de cierre (Claude, por falta de Gemini/Copilot,
autorizado por dev-8e): `git show --remerge-diff` de cada fusión y tests locales de las zonas tocadas. El arreglo de
#47 (**a295f94, construido por Codex**) entra en la misma revisión de cierre Claude: diff completo (2 archivos,
`problemas(false)` y `REMOTE_ADDR` de la VPN en el test), comprobado que Secure sigue exigido en
`ArranqueDeProduccion.php:62` y que `CookieDeSesionDeHostExacto` cubre `__Host-`/Domain/Path, y 211 tests locales en
verde. Sin objeciones. `pest.sh` es un script local (`~/.local/state/portal-pest`), no del repo.

## Infra
- `pest.sh` resolvía mal un worktree relativo (`.`): el XML temporal apuntaba a `/tmp/./tests`. Arreglado con
  `realpath`; caso bats nuevo (6/6, rojo contra la versión vieja).

## Pendientes
- Transporte: rechazar endpoints `http` de discos en el arranque (objeción de Codex a r3, fuera de alcance): carril aparte.
- `/legal/subencargados` en la matriz axe (hallazgo bajo de #49).
- `astro-origenes-endurecer`: sellado 4-dic en 058e5d2 con la excepción de Brain (crítica de Codex: 3 altas, 3 medias,
  1 baja, incorporadas). **Constructor: Codex escribió los tests de la tarea 1 y se quedó sin cuota (hasta 05:48);
  construyó Claude Sonnet headless** (permitido por la regla del 3-dic, declarado aquí). Un bloqueo del constructor
  (el plan chocaba con el test existente de `AREA_CLIENTE_ORIGENES`, `/app`) se resolvió re-sellando el plan.
  Commits 98bc688, 063b75d, 2fb77ae, c29b0ab; verde por tarea, 95 tests, Pint y escáneres limpios. Sonnet agregó que
  `normalizar()` rechace comas (fuera de la letra del plan; lo evalúa el revisor). Auditoría a–e limpia. Revisión de Codex
  (revision-1): código conforme a las 4 tareas y dentro del alcance, coma incluida; solo pide la evidencia de CI
  (rc 2 por eso). Push y **PR borrador #54** a develop; falta el CI (bloqueado por el 403 común) para la ronda final.
- `textos-21719-guardia`: crítica de Codex (05:55, 10 objeciones) incorporada completa y sellado 4-dic en 058e5d2 con
  la excepción de Brain (`ARQ_CRITICA_PLAN=0`, «agy sin sesión, 4-dic», veredicto literal anexado). Constructor: Codex.
  Bloqueo 1 (falso positivo con la fecha de publicación de la Ley 21.855 en el borrador de la política) resuelto con una
  excepción de fecha de publicación y re-sellado. Commits 21e1773, 5b07929, b8b310f, 46b7e20. Revisión: **Claude**
  (Gemini sin sesión, Copilot comparte proveedor con Codex): ronda 1 CAMBIOS (cercanía en bytes; ventana UTF-8),
  ronda 2 **APROBADO**. 119 tests, Pint y escáneres limpios. **PR borrador #55** a develop.
  Falta la confirmación de una tercera casa (dev-8e, 4-dic): Copilot, con contexto acotado al diff
  (`COPILOT_MAX_BYTES=0`: solo plan, diff, verificación y revisiones, 520 KB). Dos intentos: enfriamiento y luego
  `gh copilot rc=1` (no disponible). Si confirma, constructor (Codex) y confirmador (Copilot) son ambos GPT. Queda
  esperando a Gemini (agy sin sesión desde 03:36, requiere que César inicie sesión de nuevo). Copilot agotó la cuota
  mensual (HTTP 402, avisado por dev-8e): no se reintenta; la decisión la escaló a Brain. Pendiente aparte (objeción 6): validar al guardar en el panel los textos de
  `site_contents`/`legal_documents`, que el guardia de archivos no ve.
  **4-dic: Brain sacó a gemini de la cadena** (agy desde el arnés rota el token de César): la confirmación de #55 con
  Gemini ya no se hace por el arnés; cadena `codex,copilot,claude` con regla de casas.
- Lista de producción §1–§4: enviada a dev-8e (faltan 4.4 deploy key y 4.6 revisores; el resto sin evidencia).
