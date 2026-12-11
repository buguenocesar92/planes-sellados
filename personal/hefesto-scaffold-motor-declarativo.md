# hefesto-scaffold — Motor declarativo multi-lenguaje (26-nov-2026)

Rama local: `feature/motor-declarativo` (worktree `~/ai-worktrees/hefesto-md-base`), sin push. 194 archivos, +19 017 líneas sobre origin/develop 83a43b8.

## Qué quedó
- Contrato TypeSpec (`schemas/core/hefesto-ui.tsp`, decoradores `@modulo @ui @table @flow @validation @offline @security`) → `schemas/modulos/*.ui.schema.json` con candado `schema_sha256`; `./scaffold schema:compile|schema:verify --json`; CI `esquemas-ui.yml`.
- Rust `hefesto-validator` + `@hefesto/validator-wasm` (build reproducible); Python `hefesto_crud` (Pydantic v2, router FastAPI, PolarsSpec); `@hefesto/astro-ui` (Form/Table/Flow/Detail); `@hefesto/mobile-ui` (IndexedDB AES-GCM, SQLite aditivo, outbox UUIDv7, step-up que falla cerrado); PHP `Hefesto\Declarativo` (Validator, LaravelRules, trait Filament 5, StepUpMfaGate deny-all).
- Spec única: `docs/superpowers/specs/2026-11-26-motor-declarativo-design.md`; 61 vectores `core-rs/vectores/v1/ui_validacion.json`.
- `./scaffold test --all`; arnés `tools/motor-declarativo/paridad.mjs` (Rust/Wasm, Python y PHP idénticos en 61 vectores + rechazo de 3 manifiestos adulterados); CI `motor-declarativo.yml`.
- Parche de seguridad preexistente: symfony 8.1.12 (7 CVE) + league/csv 9.29.1; `SecretosDeArchivo` contenido por `realpath`.

## Verificación (corrida por el arquitecto)
- 7 carriles APROBADOS por Opus. `test --all`: todos los planes del núcleo en verde; `lint --strict` 0; `security --sbom --sast --sca` 0; paridad ok.
- Suite Laravel raíz contra MariaDB 11 + Redis 7 efímeros (`~/ai-worktrees/suite-raiz.sh`): 1457 passed, 6 skipped, 2 risky, 0 fallos (148 s). PHPStan raíz: sin errores.

## Pendiente / decisiones
- 27-nov: PR #142 fusionado a develop (5549530) con CI verde estricto (18 pass + 2 skipping). Auditoría de seguridad Opus: 2 altos, 4 medios y 2 bajos, corregidos en md-seguridad antes del merge. Release develop→main pendiente (el CI tiene prioridad muni).
- Los 3 módulos de ejemplo y `esquemas-ui.yml` viajarían al proyecto generado: decidir.
- Fuera de alcance: servidor `/api/v1/sync/batch`, app Tauri real, `hefesto/laravel-mfa`, integrar astro-ui al preset.
- DeepSeek sin saldo: ningún plan tuvo crítica externa.

## Mejoras listas en local (27-nov, Fable construye, Opus revisa; sin PR hasta que se libere el CI)
- `feature/md-preset` (7 commits): preset opcional `motor-declarativo`; el motor sale del árbol base. Suite del generador exit 0; `red-team-fuzzer` 0.
- `feature/md-sync` (5 + 5 commits): `POST /api/v1/sync/batch` en hefesto-php y corrección de los 5 medios y 2 bajos de su auditoría; job de CI de hefesto-php. 1175 tests PHP y 123 Vitest en verde.
- `fix/md-crud-lecturas` (3 commits): lecturas de `hefesto_crud` con auth, sin campos `encrypt` y filtradas por dueño (aviso de dev-41). 445 pytest, ruff y mypy en verde.
- `feature/md-cliente-version` (3): versión del servidor por registro en el cliente offline. 165 Vitest.
- `feature/md-astro-preset` (4) y `feature/md-astro-ci` (2): frontend Astro desde los manifiestos y su CI con Wasm. Generador, PHPStan y red-team-fuzzer en verde.
- `feature/md-sync-pull` (5 + 3): `GET /api/v1/sync/pull` con cursor cifrado (XChaCha20-Poly1305) y `engine.pull()`; auditoría Opus: 1 medio + 3 bajos, corregidos y M-1 verificado con su reproductor.
- 27-nov 17:47: se agotó Fable (vuelve el 4-dic). Relevo: construye sonnet y revisa Antigravity (gemini-4-argon-high), con Opus de respaldo; las auditorías de seguridad las hace Opus.
- Esperando CI: PR a develop de los 8 carriles (orden: md-crud-lecturas, md-sync, md-cliente-version, md-sync-pull, md-preset, md-astro-preset, md-astro-ci) y release develop→main. La integración local de los primeros 6 sobre develop no tiene conflictos y deja las suites en verde.

## Constructor por carril (aviso pedido por César, 27-nov)

| Carril | Constructor | Revisor |
|---|---|---|
| md-preset, md-sync, md-sync-fix, md-cliente-version, md-crud-lecturas, md-astro-preset, md-movil | Claude Fable 5.2 | Opus |
| md-contrato, md-rust, md-python, md-php, md-astro, md-integracion | Claude Sonnet | Opus |
| md-astro-ci | Fable (ronda 1, se agotó la cuota a las 17:47) → Sonnet (ronda 2) | Antigravity → Opus |
| md-sync-pull, md-sync-pull-fix, md-crud-owner | Claude Sonnet (relevo de Fable) | Antigravity (gemini-4-argon-high) |
| md-seguridad | Claude Sonnet | Opus |

MiniMax no construyó ningún carril de este trabajo. Desde el 27-nov a la noche rige otra regla: se sondea MiniMax antes de cada ronda y construye si tiene saldo; si no, construye Claude haiku o sonnet. `~/ai-worktrees/carril.sh` ya la aplica y deja la línea `CONSTRUCTOR=` en el log de cada ronda.
