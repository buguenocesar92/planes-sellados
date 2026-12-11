# Reporte u5-busqueda-teclado-r2

Composer: `Composer version 2.11.3 2026-11-24 10:14:18`

## Tarea 1

- `composer update` (24 actualizaciones del lock, idénticas al diagnóstico): framework 13.45.0→13.46.0, guzzle
  8.6.2→8.7.0, psr7, prompts, `symfony/*` 8.2.0→8.2.1, polyfills 1.44, `webmozart/assert` (dev) 2.5.1→2.6.0.
- `package:discover` salió 0. `git status` tras el update: solo `composer.lock`; nada que restaurar en `public/` ni
  `bootstrap/cache/`.
- Desviación: en `avisos.json` las fuentes se llaman `GitHubRepository`, no `GitHub`. La verificación 6 (literal) cae
  entonces al `advisoryId` (`PKSA-…`). El CHANGELOG lleva los dos IDs por aviso (GHSA y PKSA), así cumple el paso 4
  («los siete GHSA») y la verificación 6. El séptimo aviso no es solo el de `whereRelation()`: el lote real trae
  GHSA-4829-mfp9-g3rr (whereRelation) y GHSA-fm9p-5jp3-v552 (open redirect en `enforceSameOrigin()`), siete en total.
- Versiones del commit: 13.46 y 8.7, las esperadas.

## Tarea final

- PHPStan (`carga-segura u5r2-stan`): `[OK] No errors`, salida 0; la cola de carga arrancó sin intervención.
- `red-team-fuzzer .`: 0 ALTO, 0 MEDIO, salida 0.
- `universal-pattern-detector --with-semgrep .`: salida 0; sus sugerencias de patrón (p. ej. Command por un método
  de 229 líneas) son sobre código que esta tarea no toca y el plan decidió que no amerita patrón: se anotan, no se siguen.
