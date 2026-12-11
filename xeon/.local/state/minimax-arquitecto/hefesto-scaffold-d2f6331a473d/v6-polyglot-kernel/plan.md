# Plan maestro V6 — Núcleo políglota de `hefesto-scaffold` (Rust + Go + Python)

- **Entidad:** Hefesto / KraftDo SpA (`buguenocesar92`). Nada municipal entra ni sale de este plan.
- **Arquitecto:** Claude (Fable 5.2), sesión del 2026-11-13. **Base de todo el trabajo:** `origin/develop` en `0169748`.
- **Naturaleza de este documento:** es el mapa. No se sella ni se construye directamente: cada carril tiene su propio plan sellable (máximo 6 tareas, con tests de aceptación completos) en su worktree. Copias de lectura en `lanes/` junto a este archivo.

## 1. Qué se encontró (Fase 0, resumen)

| Hecho | Consecuencia para el plan |
|---|---|
| El checkout principal está en `feature/headless-api-openapi-contract`, **117 commits detrás** de `origin/develop`, con dos archivos de hooks modificados por otra sesión | Nadie construye en el checkout principal. Todo sale de `origin/develop` en worktrees bajo `/tmp/ai-worktrees/` |
| `develop` ya tiene un mecanismo de extensión: presets `tipo: opcional` (`presets/python-fastapi`, `aegis-control-plane`, `terreno`, `mvp-supabase`) activados con `--con=a,b` (`generador/Consola/ComandoNew.php:450`) y ordenados por `Registro::ordenar` (`generador/Generacion/Planificador.php`) | Los flags `--with-rust-wasm`, `--with-go-gateway` y `--with-polars` son **alias** de tres presets opcionales. No se inventa un sistema nuevo |
| El preset `completo` copia el árbol entero del scaffold salvo `Exclusiones::delArbolBase()` | Los directorios raíz nuevos se excluyen en L1; si no, viajarían a todos los proyectos generados |
| `develop` ya tiene `ComandoDoctor`, `ComandoAegis`, `ComandoSecurity`, `ComandoEvidence` y un outbox en Laravel (`app/Models/HeadlessRebuildOutbox.php`, `app/Services/HeadlessApi/ProcessRebuildOutbox.php`) | `hefesto-doctor` (Fase 3) y el relevo del outbox (L7) **extienden** eso; no lo duplican |
| En el Xeon no hay `rustc`, `cargo`, `wasm-pack`, `go`, `typst`, `cue`, `rea`, `rae` ni Understand-Anything. PHP es 8.4.27 (con Argon2id y FFI) | L1, L2 y L3 están **bloqueados por toolchain**. L4 (Python/uv) puede empezar ya |
| No existe ningún repo `hefesto-app-*` | La «Oleada 3: 29 verticales» de la Fase 2 no tiene insumo: queda fuera hasta que César decida |

## 2. Decisiones de arquitectura tomadas (y por qué)

1. **Ninguna primitiva criptográfica ni motor CRDT se escribe a mano.** Cripto: crates de RustCrypto y `bip39`. CRDT: se envuelve una librería existente (Automerge o Yrs) tras un registro de decisión. Lo propio es la composición y los formatos.
2. **El núcleo no reemplaza nada en la oleada 1.** `RutHelper` de PHP y la criptografía de Laravel siguen en uso; el crate de Rust se prueba **por paridad** contra ellos. El reemplazo llega con el puente FFI/Wasm (oleada 2) y solo donde un consumidor real lo pida.
3. **La base de datos no cambia.** `scaffold.json` ya admite `mariadb` (por defecto) y `postgres`. El relevo del outbox (L7) soporta los dos. PostgreSQL con RLS como estándar único es una decisión pendiente de César (contradice el `CLAUDE.md` vigente).
4. **Python queda acotado a analítica por lotes** (`data-py/`), sin red y sin pandas. Es una excepción explícita a «Python solo para visión o ML», limitada a este módulo.
5. **El gateway es un proxy autenticado, no un plano de control autónomo.** Self-healing, aprovisionamiento y cobranza automática quedan en la oleada 3 y requieren decisión: un demonio que modifica código o corta servicio sin una persona mirando contradice la regla vigente de los daemons.
6. **Herramientas de terceros sin auditar no entran al flujo:** Understand-Anything, `morluto/rea` y `reverse-api-engineer` no se instalan ni se usan hasta auditarlas (corren con acceso a los repos y, `rae`, a sesiones de navegador). El grafo de la Fase 0 se hizo con `codebase-memory`.
7. **Ingeniería inversa de sistemas de terceros (CAS Chile, Fonendo/ClaveÚnica) queda fuera** de este plan: es terreno municipal dentro de un documento de Hefesto y toca la Ley 17.336.

## 3. Oleada 1 — cuatro carriles en paralelo (planes escritos)

| Carril | Slug | Qué entrega | Constructor | Revisor (otra casa) | Worktree / rama | Estado |
|---|---|---|---|---|---|---|
| L1 | `v6-core-chile` | Workspace `core-rs/`, crate `hefesto-chile` (RUT con paridad PHP, IVA, UF/UTM, tipos DTE y cuadratura), exclusiones del generador, CI Rust | MiniMax | Copilot → Codex → Claude | `/tmp/ai-worktrees/hefesto-scaffold-minimax-v6-core-chile` · `feature/minimax-v6-core-chile` | Sellado · construyendo |
| L2 | `v6-core-crypto` | Crate `hefesto-crypto`: Argon2id (PHC, interoperable con PHP), sobre AES-256-GCM, índice ciego HMAC versionado, BIP-39 de 24 palabras, Merkle RFC 6962 | Codex | Gemini → Claude (zona sensible: provisional + `confirmar`) | `/tmp/ai-worktrees/hefesto-scaffold-codex-v6-core-crypto` · `feature/codex-v6-core-crypto` | Sellado · construyendo |
| L3 | `v6-gateway-go` | `gateway-go/`: proxy con lista de IP, límite de tasa, Bearer, firma HMAC anti-repetición y JWT de Cloudflare Access; imagen distroless; CI Go | Antigravity | Copilot → Codex → Claude (zona sensible) | `/tmp/ai-worktrees/hefesto-scaffold-antigravity-v6-gateway-go` · `feature/antigravity-v6-gateway-go` | Sellado · construyendo |
| L4 | `v6-data-polars` | `data-py/`: sobre JSON determinista, pipeline `reconcile` en Polars, CLI `hefesto-data`, validador de URL para conectores, CI Python | MiniMax | Copilot → Codex → Claude | `/tmp/ai-worktrees/hefesto-scaffold-minimax-v6-data-polars` · `feature/minimax-v6-data-polars` | Sellado · construyendo |
| L10 | `v6-base-images` | `docker/base/`: imágenes `hefesto-php-runtime` (producción), `hefesto-kernel-build` (Rust 1.100.0 + Go 1.27.4 + Wasm, solo CI) y `hefesto-data-runtime` (Python 3.12 + uv), fijadas por digest, con smoke, Trivy, `bake` y workflow mensual a GHCR con firma Cosign | Codex (después de L2) | Gemini → Claude (zona sensible) | `/tmp/ai-worktrees/hefesto-scaffold-codex-v6-base-images` · `feature/codex-v6-base-images` | Plan sellado · espera a Codex |

**Papel de cada IA** (todas trabajan, ninguna se revisa a sí misma):

| IA | Construye | Revisa |
|---|---|---|
| Claude (Fable) | Nada (arquitecto: planes, tests de aceptación, integración) | Confirma las aprobaciones provisionales y es el último eslabón de cada cadena |
| DeepSeek | — | Critica **cada plan antes de sellarlo** (`sellar` lo invoca); solo ve planes y fragmentos redactados |
| Codex | L2 | Segundo revisor de L1, L3 y L4 |
| Antigravity (Gemini) | L3 | Primer revisor de L2 |
| MiniMax | L1 y L4 | — (no puede aprobar zonas sensibles) |
| Copilot | — | Primer revisor de L1, L3 y L4 (`COPILOT_ARQUITECTO_MODEL=auto`) |

Regla de cruce: Copilot y Codex comparten proveedor (GPT), así que **ninguno de los dos revisa lo que construyó Codex** (L2 lo revisa Gemini y lo confirma Claude). Lo que construye Gemini (L3) no lo revisa Gemini.

### 3.1 Vectores de prueba

Todos los vectores de los cuatro planes se **calcularon**, no se recordaron: script `vectores.py` (Python: `argon2-cffi`, `cryptography`, `mnemonic`, `hashlib`, `hmac`, `decimal`) corrido el 2026-11-13. Contraste externo: la raíz de Merkle de 8 hojas coincide con el vector publicado de Certificate Transparency (`5dc9da79…4328`) y los DV de RUT coinciden con el algoritmo de `hefesto-laravel-shared/src/RutHelper.php:67`.

### 3.2 Secuencia de ejecución por carril

```bash
S="$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts"
export GH_TOKEN="$(gh auth token --user buguenocesar92)"     # nunca gh auth switch
WT=/tmp/ai-worktrees/hefesto-scaffold-<agente>-<slug>; cd "$WT"

# 1. Sellar (DeepSeek critica antes; salida 2 = objeciones: se corrige el plan y se vuelve a sellar)
bash $S/claude-arquitecto.sh sellar <slug>

# 2. Construir
bash $S/minimax-construye.sh <slug>                                   # L1, L4 (MiniMax)
codex exec -s workspace-write -C "$WT" --skip-git-repo-check \
  --color never "$(cat prompt-<slug>.txt)"                            # L2 (Codex)
agy -p "$(cat prompt-<slug>.txt)" --model gemini-4-argon-high \
  --dangerously-skip-permissions                                      # L3 (Antigravity)

# 3. Comprobar que el constructor no tocó el arnés de revisión
find ~/.config-claude/skills -newer <marca-de-inicio> -type f

# 4. Revisar con la cadena del carril (tabla de arriba)
ARQUITECTO_CADENA=<cadena> COPILOT_ARQUITECTO_MODEL=auto bash $S/claude-arquitecto.sh revisar <slug>
#    2 = CAMBIOS → volver al paso 2 · 4 = provisional → confirmar · 0 = aprobado

# 5. Confirmar lo provisional (zonas sensibles: L2, L3 y los workflows de CI)
bash $S/claude-arquitecto.sh confirmar <slug>
```

Notas de lanzamiento que hay que comprobar en el momento, no asumir:
- **Codex en un worktree:** el directorio git real está en `~/Dev/personal/hefesto-scaffold/.git/worktrees/…`, fuera del área de escritura de `workspace-write`. Si el commit falla, se agrega ese directorio como escribible (o los commits los hace el arquitecto con `git commit --only` tras verificar, sin editar código).
- **Codex sin red:** L2 necesita descargar crates. Si el sandbox no tiene red, el arquitecto corre `cargo fetch` después de que Codex escriba `Cargo.toml`, y Codex continúa con `--offline`.
- **Antigravity:** sondear cada modelo con `agy --model <m> -p "responde solo OK"` y pasar al siguiente ante `RESOURCE_EXHAUSTED`.
- **MiniMax:** `minimax-construye.sh` elige la cuenta con saldo; salida 6 = ninguna cuenta con saldo.

### 3.3 Integración de la oleada 1

Orden fijo: **L1 → L2 → L3 → L4**, cada uno por PR a `develop` (nunca commit directo), solo con salida 0 o provisional confirmado.

1. L1 primero: crea `core-rs/` y las tres exclusiones del generador.
2. L2: rebase sobre `develop` ya con L1. Los tres archivos raíz son idénticos (se fusionan solos). Conflicto esperado y único: `core-rs/Cargo.lock` → se regenera con `cargo generate-lockfile` y se vuelve a correr `cargo test --workspace --locked`.
3. L3 y L4: sin archivos compartidos con nadie.
4. Tras cada merge: comprobar `MERGED` y el `oid` antes de seguir; un deploy a la vez; **sin** `--delete-branch` sobre `develop`.
5. Cierre de rama según `reglas-operativas`: `/code-review high`, `/simplify`, y `/security-review` en L2 y L3. L2 amerita `/code-review ultra`, que lo lanza César.

## 4. Oleada 2 — se sella cuando la oleada 1 esté en `develop`

Los planes de esta oleada citan `archivo:línea` del código de la oleada 1, que todavía no existe: por eso no se sellan hoy.

| Carril | Slug | Tareas (cada una con su test primero) | Depende de |
|---|---|---|---|
| L5 | `v6-scaffold-flags` | (1) Preset opcional `rust-wasm` (`presets/rust-wasm/preset.json` + `Preset.php` que copia `core-rs/` al proyecto). (2) Preset `go-gateway`. (3) Preset `polars`. (4) Flags `--with-rust-wasm`, `--with-go-gateway`, `--with-polars` en `ComandoNew` como alias que agregan a `opcionales`, con test en `tests/Generador/Nucleo/ComandoNewTest.php`; `scaffold esquema --escribir` regenera `presets/esquema.json`. (5) Paso de los tres flags por `agent-harness/cli_anything_hefesto/cli.py` con su test. (6) Job en `generador.yml` que genera un proyecto con los tres y corre `cargo test`, `go test` y `pytest` adentro. Los candados existentes (gitleaks, semgrep, PHPStan 8, Pest) no se tocan: `ContratosDePresetsTest` cubre los presets nuevos sin escribirle nada | L1, L3, L4 |
| L6 | `v6-core-wasm` | Crate `hefesto-wasm-bindings` (`wasm-bindgen`) que expone `rut`, `iva`, `password::derive_key`, `aead`, `blind_index`, `recovery`; paquete `@hefesto/core-wasm` con tipos TS generados; tests en Node con los mismos vectores; presupuesto de tamaño del `.wasm`; Argon2id de 64 MiB probado en navegador real (Playwright) | L1, L2 · requiere `wasm-pack` |
| L7 | `v6-gateway-outbox` | Relevo del outbox en Go: lee la tabla que Laravel escribe **en la misma transacción** que el cambio de negocio, entrega con `idempotency_key`, reintentos con retroceso exponencial y tope, `SELECT … FOR UPDATE SKIP LOCKED`, MariaDB y PostgreSQL, destino fijado por configuración (nunca por la fila) | L3 |
| L8 | `v6-core-ffi-php` | `cdylib` + cabecera `cbindgen`; envoltorio PHP FFI en `hefesto-laravel-shared` (otro repo, misma entidad, su propio plan); test de paridad `RutHelper` ↔ Rust con 10 000 RUT generados; `HasBlindIndex` para Eloquent | L1, L2 |
| L9 | `v6-core-crdt` | Registro de decisión Automerge vs Yrs con un prototipo medido; crate `hefesto-crdt` como envoltorio fino; test de convergencia con tres réplicas y entregas desordenadas | L1 · decisión de César sobre el primer consumidor (POS o terreno) |

## 5. Oleada 3 — requiere decisiones de César antes de planificar

- **Zero-Touch Provisioning** y **Dunning** (`READ_ONLY_TENANT` al día 5): cortan o crean servicio de clientes de forma automática. Falta definir la compuerta humana y la base legal del aviso.
- **Self-healing con guardrails:** contradice «ningún daemon hace commits sin una persona mirando». Opción compatible: que solo **diagnostique y abra un PR**, sin fusionar.
- **`hefesto-crdt` en producción** dentro del POS: el POS es el único proyecto serio de Hefesto y va en isla rootless; se toca en su propio repo y plan.

## 6. Fase 2 — modularización (`v6-modular-ecosystem`)

Se planifica después de L5 (necesita los presets opcionales funcionando). Alcance corregido respecto de la Biblia V6:

1. **Estándar de módulo:** `modules/<slug>/manifest.cue` declara crates/wasm de `core-rs`, rutas del gateway, recursos Filament, migraciones, pipelines y plantillas. Requiere `cue` instalado. Comandos nuevos `scaffold module:verify <slug> --json` y `scaffold module:install <slug>` (mismo patrón que `ComandoAdd`).
2. **Qué es un módulo y qué no:** un módulo es **código propio** con dominio (`calify-fit`, `ordenia`, `hefesto-anonimizador`, `hefesto-probanza`, `hefesto-portal`, `hefesto-registro`, `recordatorios`). Los ~55 kits `hefesto-<función>-<producto>` son compose de software de terceros para Coolify: **no se modularizan**, se quedan en `hefesto-mvps-coolify`.
3. **Regla vigente que se respeta:** MVP = Coolify + Supabase; proyecto serio (POS) = isla rootless. Modularizar no mueve a nadie de infraestructura ni de subdominio.
4. **Antes de extraer nada:** cada repo origen tiene que estar limpio. Hoy no lo están (`ordenia` 28 archivos sin commitear, `ordenia-docker-coolify-supabase` 42 y mismo remoto, `hefesto-facturacion-chile-libredte` 24, `hefesto-portal` 23). Primer paso de la Fase 2: un inventario por repo de qué es trabajo vivo y qué es resto.
5. **Cola:** Oleada A — `calify-fit` (consume `hefesto-crypto` vía Wasm: es el primer consumidor real de L6), `hefesto-anonimizador`, `hefesto-probanza` (consume `merkle`), `ordenia`. Oleada B — `hefesto-pos` + `hefesto-facturacion-chile-libredte` (consumen `hefesto-chile`), `hefesto-lead-finder` (a Polars), `hefesto-portal`. **Sin oleada de verticales:** no existen los repos.
6. **Extracción:** con `codebase-memory` (ya instalado) en lugar de Understand-Anything, hasta que este se audite.

## 7. Fase 3 — infraestructura (`infra-contabo`, slug `v6-infra-doctor`)

Se planifica en su repo, en su propio worktree, después de la oleada 1:

1. Imagen `hefesto-runtime-base` fijada por digest (Rust + Go + PHP + FrankenPHP), reconstrucción mensual, publicada en GHCR; **esta imagen resuelve también el bloqueo de toolchain** si César prefiere no instalar nada en el host.
2. Caché de CI en el Xeon y tope de 2 runners por cgroups: se coordina con el CI existente del Xeon (`ci-xeon`, `RUNNER_CI=xeon`), que no se toca desde este plan.
3. Despliegue de `hefesto-gw` delante de cada isla rootless en Contabo; el upstream solo escucha en la red interna.
4. `hefesto-doctor --check --json`: **extiende** `ComandoDoctor` y `bin/aegis-doctor`, no los duplica. `--fix-all` queda acotado a acciones reversibles y listadas; nada de migraciones, borrados ni reinicios de base de datos.
5. Respaldos 3-2-1-1-0 en R2 con retención inmutable: se apoya en `docs/RESPALDOS-RECUPERACION.md` y en `hefesto-respaldo-kopia`.

## 8. Riesgos señalados

| Riesgo | Mitigación en el plan |
|---|---|
| Criptografía mal compuesta aunque las primitivas sean correctas | Vectores independientes, interoperabilidad con PHP, revisor de otra casa, `/security-review`, y recomendación de auditoría externa antes de usarla con datos reales |
| Dos normalizaciones de RUT → índices ciegos distintos para la misma persona | Paridad exacta con `RutHelper` en L1; `Rut::canonical()` como única entrada del índice |
| Gateway mal configurado que arranca sin autenticación | Falla cerrado: sin ningún factor configurado, no arranca (L3, Tarea 1) |
| SSRF por upstream o JWKS controlados por el cliente | Ambos salen solo de la configuración; redirecciones desactivadas (L3) |
| Datos personales en mensajes de error o en logs | Tests explícitos de «no filtra valores» en L3 y L4 |
| Un constructor edita los tests o el arnés para pasar la revisión | Regla en cada plan + `find … -newer` tras construir + plan y veredictos fuera del repo |
| Datos reales en el repo (`data-py`) | Solo datos sintéticos; advertencia de Ley 21.719 en el README |
| Disco: `/` al 84 % (146 GB libres) con worktrees y `target/` de Rust | `core-rs/.gitignore` con `/target`; limpiar worktrees al fusionar |

## 9. Decisiones pendientes de César

1. ~~Toolchain~~ **Resuelto el 2026-11-13:** César autorizó instalar. Rust 1.100.0 (`rustup`, `~/.cargo`) y Go 1.27.4 (tarball oficial con suma verificada, `~/.local/opt/go`), enlazados en `~/.local/bin`. Las imágenes base Docker son el carril L10. Pendiente de este punto: `core-rs.yml` (L1) no puede instalar Rust con `curl … | sh` porque `tools/security/check-workflow-policy.sh` lo prohíbe; se revisa al terminar L1 y, cuando L10 publique, los workflows pasan a correr dentro de `hefesto-kernel-build`.
2. **Base de datos:** ¿PostgreSQL con RLS pasa a ser el estándar de Hefesto, o sigue MariaDB por defecto?
3. **Herramientas de terceros:** ¿se auditan Understand-Anything, `rea` y `rae`, o se descartan?
4. **Oleada 3:** ¿el self-healing solo diagnostica y abre PR?
5. **Verticales:** ¿se elimina la «Oleada 3» de la Biblia, o se crean desde cero con otro plan?
6. **Biblia V6:** está en `~/Dev/biblia_de_arquitectura_definitiva_v6_0_…md`, fuera de cualquier repo y con referencias municipales (CAS Chile, Fonendo). Conviene moverla a `hefesto-scaffold/docs/` sin esas secciones.
