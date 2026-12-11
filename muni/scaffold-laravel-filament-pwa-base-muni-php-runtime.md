# scaffold-laravel-filament-pwa: imagen base municipal `muni-php-runtime` publicada (2026-11-16)

Cerrado: imagen publicada y pública en GHCR. Verificado el 17-11-2026.

## Qué se hizo y por qué

La imagen pública de FrankenPHP trae go-jose v3 con una vulnerabilidad alta (CVE-2026-116587) que Trivy marca «sin arreglo» y que bloquea la compuerta de imágenes. Se creó una base municipal propia, `muni-php-runtime` (FrankenPHP 1.13.5, Caddy 2.11.9, Alpine, go-jose reemplazado por el commit parchado), en variantes PHP 8.4 y 8.5, para que los sistemas partan de ella.

- **PR #163** (a `develop`) y **release #164** (a `main`): la base y su workflow «Imagen base».
- **PR #165** y **release #166**: arreglo del job de publicación. La primera publicación real (run 43866060738) cayó antes del `bake --push` porque la VM efímera del Xeon no trae PHP y el lector de digests lo necesita; no se publicó nada. El job ahora instala su propio PHP y ensaya el lector de digests antes del push.

## Evidencia verificada hoy

| Qué | Resultado |
|---|---|
| #163 | MERGED a `develop`, merge `b6c1bbf`, CI verde |
| #164 | MERGED a `main`, merge `16e3b4a`, CI verde |
| #165 | MERGED a `develop`, merge `e8b03df`, CI verde |
| #166 | MERGED a `main` el 16-11 17:25 UTC, merge `b4744f8`, CI verde |
| Publicación | run 43918314589 («Imagen base», `workflow_dispatch` sobre `b4744f8`): «Construir, probar y escanear» y «Publicar la base» en éxito |
| Digests | PHP 8.5: `1.13.5-php8.5-2026.11` = `sha256:6270e436…ade811`; PHP 8.4: `1.13.5-php8.4-2026.11` = `sha256:81eda5a8…725102dece`. Consultados hoy al registro **sin credenciales** (HTTP 200) y coinciden con los de la guía de migración |
| Documentación | `docs/IMAGEN-BASE.md` existe en `main` |

## Cómo se comprobó

`gh pr view` / `gh run view`; token anónimo de GHCR y `HEAD` al manifiesto de cada etiqueta (el digest devuelto es el esperado), lo que prueba que son públicas.

## Pendientes y riesgos

- La base no se reconstruye sola cuando aparezcan nuevos CVE de sus capas: hay un job de vigilancia en el CI de cada sistema, pero la renovación de la base es manual.
- Cada sistema debe migrar su `FROM` por su cuenta; ver `base-parchada-migraciones-20261117.md`.
- No ejecuté Trivy ni `docker run` hoy: la verificación de contenido es la del CI («Construir, probar y escanear») y la de los sistemas ya migrados.
