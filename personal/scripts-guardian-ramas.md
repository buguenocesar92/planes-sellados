# guardian-ramas: strix-guard, secretos en hefesto-scaffold y republicación (29→30-nov)

Entidad PERSONAL. Orden: `orden-guardian-ramas-20261129.md`. Repo `buguenocesar92/scripts`, PR **#27**
(`bugfix/claude-guardian-ramas` → main, abierto y sin fusionar). Arquitecto Fable 5.2. Constructores: MiniMax sin
saldo (rc=6), así que construyó Claude sonnet headless y la allowlist la construyó haiku. Revisión: Codex y Copilot sin
cuota, Antigravity sin sesión; aprobó Claude Fable en la ronda 3 (aprobación definitiva). La crítica de DeepSeek no
estuvo disponible.

## 1. Bug del pre-push «no se pudo leer la lista de refs»

**Causa, con evidencia.** Git 2.53 invoca `pre-push` aunque no haya nada que publicar, y deja fuera del stdin las refs
al día y las rechazadas. Lo reproduje en un repo de prueba: un `push -u` de una rama al día muestra
`hook llamado, lineas=0` y luego `Everything up-to-date`.

Los 22 casos del 29-nov se reparten así:
- **20 ramas al día sin upstream:** el sha local era igual al de origin.
- **2 ramas non-fast-forward:** `hefesto-scaffold fix/headless-zero-exposure-*`.

El wrapper V2 tomaba la lista vacía como «perdida» y salía 1.

**Arreglo (PR #27).**
- Si la lista vacía llega por un pipe, el push no publica nada: no se escanea, el hook previo corre igual y su error
  se propaga.
- Si stdin no es un pipe (TTY, `/dev/null`, archivo), sigue bloqueando.
- Lleva 4 tests nuevos, entre ellos un push al día y un non-fast-forward con git real.

**No desplegado.** Cambia el sha256 del `strix-guard`, que pinean decenas de repos, municipales incluidos, y cada repo
lleva su propia copia versionada del wrapper. Instalarlo exige el procedimiento coordinado de pins: queda para César y
dev-b4. Mientras tanto, el bug ya no bloquea la publicación, porque `publicar-ramas-hefesto` ya no empuja ramas al
día ni divergentes (punto 3).

## 2. Secretos en las 12 ramas de hefesto-scaffold

**Reescaneo.** Pasé gitleaks 8.30.1 por cada rama, sobre el rango `--not --remotes=origin`. Encontró 27 hallazgos
únicos en 7 commits.

**Clasificación.** Los 27 son falsos positivos. Los clasifiqué por la forma del token y el contexto enmascarado, sin
imprimir ningún valor:

| Commit | Archivo | Regla | Motivo |
|---|---|---|---|
| 1167b9b | `.claude/skills/seguridad-web/*/SKILL.md` (16+4) | curl-auth-header / curl-auth-user | Ejemplos de pentest vendorizados: `Bearer USER_TOKEN`, `invalid_token_here`, URLs `target.example.com` sin credenciales |
| 1167b9b | `…/performing-cryptographic-audit-of-application/scripts/process.py:282` | generic-api-key | Muestra de código vulnerable dentro de un string |
| 3bf22d1 | `packages/hefesto-mobile-ui/tests/outbox-engine.test.ts:336` | generic-api-key | Cookie XSRF ficticia de un test |
| 58a9458 | `packages/hefesto-php/tests/Declarativo/Sync/ReadmeSyncTest.php:43` | generic-api-key | Textos esperados del README (nombre de algoritmo) |
| 73eee3e, 8968f97, b468743, 6067e15 | `tests/Generador/ObsidianSyncTest.php:282,289` y copias en `.superpowers/` | generic-api-key | Entradas sintéticas del sanitizador |

No apareció ningún hallazgo real.

**Allowlist del operador.** La entrada nueva excluye cada hallazgo por commit y ruta a la vez (condición `AND`):
- Va en `~/Dev/scripts/strix-guard/allowlist/hefesto-scaffold.toml`, con respaldo en
  `~/.local/state/strix-guard-allowlist-hefesto-scaffold.bak-20261130`.
- El formato pasó de `[allowlist]` a `[[allowlists]]`, porque gitleaks 8.30 rechaza mezclar los dos.
- No se versiona: `strix-guard/.gitignore` excluye `allowlist/` a propósito. El constructor lo detectó y no forzó el
  `add -f`.

**Medido con la allowlist nueva.**
- Las 12 ramas dan 0 hallazgos; sin la allowlist, 6 de las 12 sí dan.
- Un commit nuevo en la misma ruta, con un token, se sigue detectando.

**Detalle por rama.**
- El informe de `strix-guard secreto` se escribe ahora por rango (`<repo>-secretos-<sha12>.txt`). Va en el PR #27.
- `publicar-ramas-hefesto` escribe el detalle de cada push en `<log>.d/<repo>__<rama>.log`.

## 3. Republicación (30-nov 00:54)

Corrí `~/bin/publicar-ramas-hefesto` con la versión revisada, instalada con `mv` atómico y con respaldo en
`~/.local/state/publicar-ramas-hefesto.bak-20261130`. Log en `publicar-ramas-hefesto-20261130.log` y detalle en `.log.d/`.

| Resultado | N | Detalle |
|---|---|---|
| OK | 25 | Incluye las 12 ramas que estaban bloqueadas por secretos |
| AL-DIA | 40 | Ya estaban en origin; solo se les configuró el upstream |
| DIVERGE | 18 | No se forzaron. 7 son `develop` locales divergentes de origin (shared, acceso, mfa, candados, arcop-panel, ui, arcop-open-gen-auditor) y 3 son `bugfix/strix-rango-remoto-20261104` |
| FALLA | 11 | Todas por la política de nombres del Xeon (`audit/`, `codex/`, `docs/`, `feat/`, `fix/`) |
| SALTA-POLITICA | 18 | `tmp/`, `respaldo/`, `chore/`, `h4/`, `limpio/`, que no se empujan |
| SALTA (ya en develop/main) | 40 | No aportan nada |
| SALTA-REPO | 2 | Repos públicos, que se deciden aparte |

En toda la corrida: 0 «no se pudo leer la lista de refs» y 0 «secretos detectados».

## Ramas para que decida César

Solo se listan las que tienen trabajo que no está en ninguna rama remota. Las bloqueadas por política no se
renombraron.

- **hefesto-arcop-open-gen-auditor:**
  - `chore/deps-20261128` (+2, actions/checkout v7);
  - `fix/strix-gate-rango-20261031` (+1).
- **hefesto-laravel-arcop-panel:** `tmp/rango-remoto-1793756870` (+2, rango del gate).
- **hefesto-laravel-shared:** `chore/deps-20261128` (+2).
- **hefesto-portal:**
  - `chore/deps-20261128` (+3);
  - `respaldo/api-chat-antes-rebase` (+12);
  - `respaldo/rediseno-con-assets` (+7, del 29-nov).
- **infra-contabo:**
  - `tmp/rango-remoto-1793756876` (+2);
  - `feat/isla-leadfinder` (+1).
- **recordatorios:** `fix/cve-20261029`, bloqueada por nombre (no medí si su contenido ya está en remoto).
- **Divergentes:** las 18 de la tabla, sobre todo los 7 `develop` locales. Hace falta decidir si se rebasan o se
  descartan; no se forzó ninguna.

Las demás bloqueadas (`h4/cierre-*`, `limpio/main`, `tmp/resolve-12`, `audit/pr-6-*`, `feat/operacion-campanas-*`,
`codex/pr32-origin-main`, `feat/sub-plan-c-n8n`, `docs/*`) ya están contenidas en otra rama remota.

## Pendientes

- **Fusionar el PR #27** (César). El repo prohíbe el merge directo a main por un agente; no hay CI en ese repo.
- **Desplegar el `strix-guard` nuevo** con el procedimiento coordinado de pins, incluidos los repos municipales
  (César y dev-b4).
- **Observaciones no bloqueantes de la revisión 3:**
  - una aserción sin efecto en `publicar-ramas-hefesto.bats:89`;
  - se registra `AL-DIA` aunque falle `--set-upstream-to`;
  - la línea `FIN` cuenta todo el log del día, incluidas corridas anteriores.
- **Posible hueco, sin verificar:** creo que gitleaks carga por defecto un `.gitleaksignore` de la raíz escaneada. Si
  es así, un repo podría silenciarse a sí mismo. No lo medí; conviene comprobarlo y, si se confirma, pasar un
  `--gitleaks-ignore-path` fijo.
