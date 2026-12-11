# hefesto-scaffold — v6-base-images (aprobado 2026-11-13)

- **Rama:** `feature/codex-v6-base-images` (worktree `/tmp/ai-worktrees/hefesto-scaffold-codex-v6-base-images`), 7 commits sobre `origin/develop` `0169748`. Sin push ni PR.
- **Qué entrega:** `docker/base/` con `hefesto-php-runtime` (producción), `hefesto-kernel-build` (Rust 1.100.0 + Go 1.27.4 + Wasm, solo CI) y `hefesto-data-runtime` (Python 3.12 + uv); `docker-bake.hcl`; `tools/dev/base-images.sh`; workflow mensual `base-images.yml` (GHCR, Cosign, atestación); `docs/IMAGENES-BASE.md`; candado `tests/Generador/ImagenesBaseTest.php`.
- **Quién hizo qué:** plan Claude (Fable); construcción Claude Sonnet sin interfaz; revisión 1 Gemini (aprobado provisional); confirmación Claude Opus (pidió 1 cambio: `all` dejaba pasar un smoke fallido; corregido en `dab6671`; aprobado). DeepSeek no criticó el plan (freno de secretos por falso positivo; además sin saldo).
- **Verificación final (después del arreglo):** `base-images.sh all` 0 (tres `SMOKE_OK`, Trivy sin hallazgos), 81 tests, `pint --test`, política de workflows, `red-team-fuzzer` y `universal-pattern-detector` en 0.
- **Desviaciones:** FrankenPHP 1.13.5 (la 1.13.4 trae CVE-2026-78661 alto con arreglo); el plan se corrigió a v2 (comando de Pint inservible desde worktree) y la compuerta mecánica se apagó una vez por el intento en rojo que quedó registrado.
- **Pendiente:**
  - El `Dockerfile` raíz sigue en FrankenPHP 1.13.4 (mismo CVE): carril propio.
  - `tools/dev/base-images.sh` viaja a los proyectos generados sin `docker/base/`: excluir cuando se consuman las imágenes.
  - `test-aislado.sh`: `--pint` falla desde worktrees y no deduce el stack `scaffold-laravel-filament-pwa-*`.
  - Publicación: el job `publicar` exige `main`; el `schedule` corre en la rama por defecto.
  - Push, PR a `develop` y primera publicación: sin hacer, a la espera de César.
