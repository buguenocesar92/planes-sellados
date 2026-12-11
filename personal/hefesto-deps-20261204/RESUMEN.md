# Agrupación de dependabot en hefesto-scaffold (2026-12-04)

Ninguno de los 10 PR estaba superado por develop. Se cerraron los 10 con el comentario «Agrupado en #N.» después de crear el PR agrupado.

| Grupo | PR nuevo | Reemplaza (cerrados) | Head SHA (CI verde) | behind_by | Revisión Codex |
|---|---|---|---|---|---|
| npm e2e | #232 | #220, #171, #138 | 710c162b | 0 | APROBADO |
| npm raíz | #233 | #172 | 5ab4d3a9 | 0 | APROBADO |
| GitHub Actions | #234 | #170, #169, #137, #135 | 4cff2112 | 0 | APROBADO |
| Docker | #235 | #168, #167 | 2ec04c2a | 0 | PENDIENTE (Codex sin cuota hasta las 15:49) |

Superados cerrados: ninguno.

## CI
Los cuatro PR tienen `gh pr checks` con código 0, cada check en pass o skipping (Firma Cosign, Provenance y Publicar quedan skipping porque solo corren en main), y `headRefOid` igual al HEAD local. Antes de esa comprobación se hizo merge de origin/develop en cada rama porque develop había avanzado 21 commits.

## Notas
- #232: el lock de e2e salió con playwright-core 1.65.2 al regenerarlo, así que se partió del lock del PR de dependabot (#138) y se añadieron marked 18.4.0 y axe-core/playwright 4.14.1. Quedó playwright y playwright-core en 1.65.1; solo cambian los paquetes anunciados y axe-core 4.14.1.
- #233: el lock arrastra transitivas (rolldown 1.2.19 a 1.3.4, oxc 0.156 a 0.160, postcss 8.5.34, napi-windows-process-start-time nuevo). No hay mayores directas. Se quitaron @emnapi, @napi-rs/wasm-runtime y @tybys/wasm-util del lock.
- #235: además del bump, se actualizó `CustomVersion=FrankenPHP v1.14.0` y el comentario de la receta en el Dockerfile, porque `FrankenphpParcheadoTest` exige que coincida con la versión de la etapa de parche. Los tres digests (composer, frankenphp y builder 1.14.0) se comprobaron con `docker buildx imagetools inspect` y coinciden. Queda sin revisar si la receta del parche go-jose sigue siendo necesaria en 1.14.0.
- #235: la revisión de Codex se cortó por cuota («You've hit your usage limit ... try again at 3:49 PM»). Por indicación del coordinador no se pasa a otra casa; se repite a las 15:49 con el mismo comando, con `-C /home/cesar/ai-worktrees/hefesto-deps-docker`. Ese comando cambia solo en el worktree, y la salida va a `docker-codex.md`.
- Los informes de Codex están en esta carpeta (`*-codex.md`). El de docker no tiene veredicto.
- Los worktrees están en ~/ai-worktrees/hefesto-deps-{npm-e2e,npm-raiz,actions,docker}. No se fusionó nada.

## go-jose en FrankenPHP 1.14.0 (4-dic, 12:53)

El parche sigue haciendo falta. El binario oficial de `dunglas/frankenphp:1.14.0-php8.5.13-alpine@sha256:45b44e67…`
(extraído y leído con `go version -m`) enlaza `github.com/go-jose/go-jose/v3 v3.0.5`, que es la versión afectada por
CVE-2026-116587. La etapa `frankenphp-parcheado` de #235 se queda como está.
