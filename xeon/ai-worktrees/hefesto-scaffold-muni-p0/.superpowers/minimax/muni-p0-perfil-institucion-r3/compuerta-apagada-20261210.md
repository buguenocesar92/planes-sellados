# Compuerta apagada — muni-p0-perfil-institucion-r3 (10-dic)

Tarea final, punto 3: `gitleaks dir . --no-banner --redact --config .gitleaks.toml` sale 1 con 20 `generic-api-key`,
todos dentro de `vendor/` (ignorado por git, desactualizado y no usado en este plan: AWS SDK, phpstan.phar,
symfony/mime, laravel/boost). Ninguno en archivos versionados ni en el diff. Es un error del comando del plan (no
excluye `vendor/`), no un hallazgo. Evidencia equivalente en verde: punto 2 `gitleaks git … --log-opts=HEAD` (974
commits, sin filtraciones) y el job «Secretos (gitleaks)» del CI de la PR. Por eso `revisar` corre con
ARQ_COMPUERTA_ENTREGA=0.
