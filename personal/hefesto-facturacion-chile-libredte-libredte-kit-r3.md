# libredte-kit-r3 (10-dic)

- r3 resuelve el hueco del plan r2: DTE sintético en `billing_dteemitido` con un `billing_receptor` sintético y `tipo_dte_id` por `billing_tipodte.codigo=33`.
- Además: sandbox viejo ya no rompe el ensayo (`age-keygen -o` no sobrescribe), `trap` antes de crear nada, guarda de restos en `logs/`, shellcheck limpio, `up -d --wait` de dependencias, destino ocupado probado sobre un fichero del respaldo.
- Commit `ebb2303` (más `9cf4edc`, `f39c668` de r2). Ensayo real con Docker en verde. Revisión Opus APROBADO (base 67ef0c8). Plan sellado forzado tras 5 rondas.
- `develop` creado en el remoto desde main (22aebd1). Push BLOQUEADO por strix-guard: falso positivo generic-api-key en `catalogo.yaml:33` (hash del Core API usado como etiqueta de imagen); requiere allowlist del operador.

## Publicación (10-dic)

- Allowlist del operador `strix-guard/allowlist/hefesto-facturacion-chile-libredte-libredte-kit.toml` (solo el SHA de catalogo.yaml:33). Push sin --no-verify: gate limpio.
- PR #2 a develop abierta. Sin merge: el repo no tiene ningún workflow de CI (`.github/workflows` no existe), así que no hay CI verde que cumpla la condición.
