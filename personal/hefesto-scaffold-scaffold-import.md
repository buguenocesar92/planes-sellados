# hefesto-scaffold · `scaffold import` y `scaffold module` — APROBADO (local, sin push)

- Fecha: 2026-11-26 · Rama integradora local `feature/scaffold-import` (HEAD 8b19ff4, desde `origin/develop` 83a43b8)
- Worktree: `~/ai-worktrees/hefesto-import` · Diseño: `docs/superpowers/specs/2026-11-26-scaffold-import-design.md`
- Arquitecto y revisor: Claude Opus 5.5 · Constructores: Claude Sonnet headless · Planificadores: 5 subagentes Opus

## Carriles (todos con `VEREDICTO: APROBADO` de Opus)

| Carril | Contenido | Rondas |
|---|---|---|
| 1 import-ir-contrato | esquemas IR/resumen/manifiesto, TypeSpec + candado, ValidadorIr, `module list/verify` | 4 (NUL en expresión, regex sin `/D`) |
| 2 import-parsers-py | scanner seguro + parsers SQL/Prisma/Django/SQLAlchemy/TypeORM/Drizzle/Laravel, 4 fixtures | 1 |
| 3 import-semantica-py | etiquetador PII monótono, sintetizador, overlay LLM (Anthropic opt-in), FastAPI | 1 |
| 4 import-emisores-datos | migraciones portables + RLS, modelos EncryptedSeguro, hash HMAC, tenant scope, middleware pgsql | 3 (octal `010`, `--a`) |
| 5 import-emisores-ui | Filament 5, policies Shield, tests emitidos, FastAPI del módulo | 1 |
| fix tests emisores | convivencia de tests 4/5 en un proceso Pest | 2 |
| 6a import-cli-e2e | `{}` vs `[]`, Compilador atómico, clon GitHub endurecido, puente data-py, `import`, `module add` | 1 |
| 6b import-e2e-modulo | módulo `veterinaria` versionado, e2e 4 fixtures, PG17+MariaDB11 con RLS, importador fuera de proyectos | 3 (MariaDB nunca corría) |
| cierre | step-up MFA sin bypass por `Gate::before`, tests del importador aislados | 1 |

## Verificación final sobre 8b19ff4
`pest --testsuite=Generador` 0 · PHPStan nivel 8 `[OK]` · Pint 0 · `module verify veterinaria` ok · data-py: ruff,
format, mypy strict, bandit, pytest (396), pip-audit 0 · smoke `scaffold import` de la fixture supabase → 21 archivos,
`module verify` ok, PII en `encrypted_seguro`. Portabilidad PG17/MariaDB11: 14 aserciones (contenedores desechables).

## Pendiente para César
- Push/PR a `develop`: no hecho (orden 26-nov 17:30). Ramas locales listas.
- Fallos previos de `develop`, fuera de alcance: `MigracionesPortablesTest` en MariaDB (`migrate:reset` deja tablas),
  semgrep `tainted-filename` en `app/Support/Despliegue/SecretosDeArchivo.php:41,45`, 7 avisos `composer audit`
  (symfony/*, league/csv) → `composer update` en otra rama.
- Decisiones tomadas por el arquitecto (revertibles): `--module-version` (Symfony reserva `--version`); módulos en
  `app/Modulos/<S>`; recursos anidados nunca expuestos por headless; `hefesto/laravel-mfa` y `laravel-arcop-panel` no
  existen → gate `step-up-mfa` fail-closed y mapa ARCOP en `manifest.json`.
- Fuera de alcance de esta entrega: `modulo.tsp` por módulo, `frontend/`, emisión Rust, parser OpenAPI, paneles B2B.
