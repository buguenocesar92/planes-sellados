# atencionvecino: test de Redis y migración a la base municipal parchada (2026-11-16)

Cerrado y en producción. Verificado el 17-11-2026 contra GitHub y el servidor (solo lectura).

## Qué se hizo y por qué

- **PR #167** (a `develop`): test de que el Redis de producción sobrevive a reinicios del contenedor, con ejecución en el CI. Motivo: el defecto de `/tmp/redis.conf` que dejó a otras islas en 502 el 16-nov.
- **PR #168** (a `develop`): la imagen parte de `muni-php-runtime` (PHP 8.4, FrankenPHP 1.13.5 con go-jose parchado, CVE-2026-116587) en vez de la imagen pública de FrankenPHP. Según el PR: mismas versiones y extensiones, Trivy de 1 alto a 0, imagen ~60 MB mayor.
- **PR #169** (release `develop`→`main`): lleva ambos a producción.

## Evidencia verificada hoy

| Qué | Resultado |
|---|---|
| #167 | MERGED a `develop`, merge `7b70656`; checks verdes (Pint + PHPUnit, gitleaks, Trivy, Shellcheck + Bats) |
| #168 | MERGED a `develop`, merge `4943281`; checks verdes |
| #169 | MERGED a `main` el 16-11 20:38 UTC, merge `555c303`; checks verdes |
| CI de `main` | runs 43951898743 (CI) y 43951898840 (Secretos) sobre `555c303`: éxito |
| Despliegue | run 43953378835 «Imagen y despliegue» (`workflow_run`): «Construir, revisar y publicar la imagen» e «Instalar en el VPS municipal» en éxito |
| Servidor (isla `app-atencion`) | `frankenphp` y `worker` corren `atencionvecino:555c303d…` (healthy); PHP 8.4.27 dentro del contenedor |

## Cómo se comprobó

`gh pr view` y `gh run view`; `docker ps` y `php -v` dentro del contenedor, solo lectura.

## No verificado por mí hoy

- Que la imagen en ejecución tenga la base parchada se infiere del merge y del despliegue; no ejecuté Trivy sobre la imagen en el servidor. Su etiqueta de base no aparece en los metadatos de la imagen.
- Redis (`redis:7-alpine`, sin healthcheck en el compose) lleva ~12 h arriba; no lo reinicié.

## Pendientes y riesgos

- Repo modelo para el resto de las migraciones (ver `base-parchada-migraciones-20261117.md`).
- El CI de la rama de la migración tuvo un rojo previo (run 43862841722) que se corrigió antes del merge; el estado final es verde.
