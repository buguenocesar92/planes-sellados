# laravel-muni-shared: sugerencias acotadas a una comuna (23-nov-2026)

Pedido de César (vía dev-b4): en seguridad-graneros las sugerencias de dirección deben ser solo de Graneros (hoy aparecen de Machalí).

- Firma: `Geocoder::sugerencias(string $q, int $limite = 6, ?string $comuna = null): array`.
- Con comuna: filtro en el servidor contra `city`/`district`/`locality` normalizados (sin tildes, minúsculas, sin espacios); `county` (provincia) no cuenta. Para Graneros se envía además `bbox=-70.9,-34.2,-70.6,-33.95` a Photon y se piden `$limite*5` resultados antes del filtro.
- Sin comuna (o vacía): idéntico a antes (mismos parámetros, sin bbox, misma clave de caché).
- Política intacta: host fijo, User-Agent, tope `geocoder:photon`, caché 12 h solo de respuestas reales (clave con la comuna), logs sin el texto consultado ni la comuna.
- PR a develop #36, mergeado d51387d. Release PR #37 (`release/1.26.0` → main) sin mergear: lo mergea dev-b4 con la autorización de César; luego tag v1.26.0 sobre el oid y back-merge main→develop.
- Verificación: rojo y verde registrados (10 tests nuevos), Pest 717 pasan, `composer test:mariadb` 722 pasan, PHPStan, Pint, red-team-fuzzer y universal-pattern-detector sin hallazgos altos. Revisión: APROBADO (Claude Opus; Gemini vetado en muni, Copilot y Codex sin cuota). Construyó Sonnet headless (MiniMax sin saldo, rc=6).
- Commits: b69e803 (spec), 54bc1a8 (`src/Geocoder.php`, `tests/GeocoderSugerenciasComunaTest.php`), d4a14de (`CHANGELOG.md`, `README.md`); en `release/1.26.0`, el CHANGELOG fechado.
- Pendiente: el bump a ^1.26 en seguridad-graneros y usar `$comuna = 'Graneros'` en sus campos de dirección (carril de seguridad).
