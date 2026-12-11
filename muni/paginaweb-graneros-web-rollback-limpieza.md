# paginaweb-graneros — vuelta atrás sin depender del registro y limpieza de GHCR (4-dic-2026)

PR #203 → develop, merge `417373ade88657f3804298987953d24b8372b627`. Sin release a main ni despliegue.

## Cambios

| Commit | Qué |
|---|---|
| `1ffe282` | `desplegar.yml`: la vuelta atrás levanta `${IMAGEN}:${SHA_ANTERIOR}` con `up -d --pull missing` (patrón de atencionvecino `imagen.yml:562`); se quita el override temporal `pull_policy: never`. Usa la copia local tomada antes del despliegue y solo va al registro si falta. Compose del VPS: v5.8.0. |
| `f86aefd` | `limpieza-ghcr.yml`: consulta el tipo de dueño (`gh api users/$OWNER --jq .type`) y usa `/orgs` o `/users`; error explícito si no puede o el tipo es inesperado. |
| `4135a01` | `limpieza-ghcr.yml`: sin `schedule`/cron, solo `workflow_dispatch` (simula por omisión). Pedido del coordinador: borrar imágenes en automático no está autorizado. |

## Verificación

- Local: rojo por nombre (JUnit) de los 5 + 4 + 1 casos nuevos sobre la base, verdes, `actionlint`, `red-team-fuzzer` y
  `universal-pattern-detector --with-semgrep` sin hallazgos, árbol limpio.
- Revisión: carril principal APROBADO por Opus (ronda 2; Copilot en enfriamiento). Carril `web-limpieza-sin-schedule`
  APROBADO por Opus (Copilot sin cuota). agy no se ejecutó en ninguna ronda.
- CI de GitHub en `4135a01`: Pint + Pest (incluye PHPStan nivel 8 y composer audit), Playwright E2E, Redis, gitleaks,
  Trivy: todo `pass`.

## No probado

- Un `docker compose up --pull missing` real en el VPS (solo con dobles; la versión de Compose lo soporta).
- Los Feature de despliegue no arrancaron la app en local (vendor desfasado de muni-mfa): corrieron como Unit con
  `feature-sin-app.sh`; con la app arrancada, solo en CI.

## Observaciones

- El arnés: tres enlaces simbólicos versionados (`public/uploads`, `public/assets`, `public/docs/docs` → `/app/...`)
  impiden consultar a los revisores; en el worktree se quitaron y se marcaron `--skip-worktree` (nada commiteado).
- Codex no puede commitear en worktrees (git del worktree en solo lectura en su sandbox): los commits los hizo el
  arquitecto tras verificar el verde.
- Nota menor pendiente: el comentario de `tests/Unit/LimpiezaGhcrTest.php:24` dice que symfony/yaml lee `on` como
  booleano; lo lee como texto `'on'`.
- El riesgo abierto del informe CVE («vuelta atrás no garantizada») queda mitigado en develop; llega a producción con
  la próxima release.
