# Carril «herramientas» (Fase 1) — xeon-x99, 2026-11-27

Cuatro herramientas de terceros auditadas antes de instalarlas. Las cuatro se compilaron o instalaron desde
fuente en un commit fijo. Ninguna falló la auditoría: no hay exfiltración, ofuscación ni binarios
precompilados en el build. Las cuatro quedan **aptas con condiciones**, y las condiciones están aplicadas en la
instalación. Ningún repo se modificó: lectura en bwrap sin red y con `/home` de solo lectura donde se pudo, y
`git status` igual antes y después.

Fuentes auditadas: `~/src/audit-20261127/<herramienta>` (`pins.txt`). Auditorías estáticas: 4 subagentes
`auditor-seguridad` en paralelo; yo verifiqué a mano los puntos que el de rtk dejó abiertos.

| Herramienta | Tag | Commit | Instalada en | sha256 del binario |
|---|---|---|---|---|
| rtk-ai/rtk | v1.2.1 (último estable; los `dev-1.3.0-rc.*` no) | d0f0399a5ff8cd1d81325a033f0b2d8864d665f6 | `~/.local/bin/rtk` | 52ef6fe550f93daacb3c0ea4c6fff4b19265f04e307dc471f6a7cf04deec9b7f |
| erkamyaman/safe-anything | v1.1.0 | 09a7269eac49000f6cee64af2f94d2ce05da64be | `~/.local/bin/safe-anything` | b240b480f3d396471bfe239cb7f8dc038b327a4666c74fdbeb8286e20f278a30 |
| Heyosseus/sloppy | v1.8.3 | 885218d43ab2f8626d6e4ea8e5b58b4d04264467 | `~/.local/share/sloppy-1.8.3` → `~/.local/bin/sloppy` | (PHP; el dist de Packagist es idéntico a `src/` y `bin/` del checkout, `diff -rq` limpio) |
| Graphify-Labs/graphify (PyPI `graphifyy`) | v0.9.121 | 6f2359fe67983a653207b2b4f8377d1d59fc90e1 | venv `~/.local/share/graphify-0.9.121` → wrapper `~/.local/bin/graphify` | — |

**Build de Rust:** `cargo fetch --locked` (bajó solo fuentes de crates.io; ninguna dependencia git en los dos
`Cargo.lock`). Después `cargo build --release --locked --offline` dentro de bwrap `--unshare-net`, con `/home` de
solo lectura salvo el directorio del repo (`~/src/audit-20261127/scripts/build-sinred.sh`). rtk tardó 5m26s y
safe-anything 1m12s; ambos salieron con código 0.

---

## 1. rtk 1.2.1 — APTO CON CONDICIONES (instalado y activo)

**Auditoría:**
- `build.rs` solo une los TOML de `src/filters/` y valida módulos; no usa red ni lanza procesos.
- `.cargo/config.toml` solo fija `RUST_MIN_STACK`.
- Los binarios versionados son imágenes de `.github/assets` y fixtures `.gz` de tests. No hay ejecutables.
- No hay auto-update.
- **Telemetría:** la URL se compila con `option_env!("RTK_TELEMETRY_URL")` (`src/core/telemetry.rs:17`). Mi build no
  la define, así que el binario no tiene destino de telemetría. Igual quedó `RTK_TELEMETRY_DISABLED=1` en el
  `env` de settings y `[telemetry] enabled=false`.
- **Otras salidas de red, todas a pedido:** `rtk pipeline` contra GitHub, el clasificador de `pipeline.toml`
  (que exige `rtk trust`) y `llm-proxy`. No definir nunca `RTK_TRUST_PROJECT_FILTERS`.
- **Licencia:** el crate `engine/` es BUSL-1.1 y va en el build por defecto. Uso interno sin redistribución; para un
  binario solo Apache-2.0 hay `--no-default-features` (Ley 17.336: no redistribuir este binario).
- **Datos locales:** `~/.local/share/rtk/{history,recall}.db` con permisos 600; el directorio con 700.
  - `recall.db` guarda la salida cruda de cada comando (sirve para `rtk recall`). Retención fijada en 7 días.
    Nunca sale del equipo, pero puede contener PII de los tests municipales. Si se quiere evitar, usar
    `[retriever] mode="disabled"`.
- **Hook:** conserva el código de salida (`src/core/runner.rs:310,373`), y si el comando falla reenvía stderr
  completo (`:406`).
  - Solo emite `permissionDecision:"allow"` cuando una regla allow de Claude ya cubre el comando; si no, no decide.
  - Los hooks PreToolUse corren en paralelo sobre el comando original, así que `guard-bash.sh` y
    `arquitecto-guard-push.sh` siguen viendo el comando real, y un deny gana.

**Qué comprimía y por eso se excluyó** (verificado con el binario):
- `phpstan` → `rtk phpstan`: máximo 10 archivos y 5 mensajes por archivo, solo la primera línea
  (`src/cmds/php/phpstan_cmd.rs:76,177-186`).
- `pest` → `rtk pest`: si pasa de 120 líneas muestra las 80 primeras y las 40 últimas
  (`src/cmds/php/test_output.rs:53-58`).
- `git diff` / `git show` se reformatean.
- `git log` omite cuerpos de commit («[+2 lines omitted]»).

**Configuración (`~/.config/rtk/config.toml`, 600)** — `exclude_commands` (regex por segmento) deja intactos:
- `verificar.sh`, `claude-arquitecto.sh`, `minimax-construye.sh` y `claude-sub-construye.sh`;
- `phpstan`, `pest`, `phpunit`, `paratest`, `rector`, `pint` y `php artisan test`;
- `git diff`, `git show`, `range-diff`, `format-patch`, y `git log` con `-p`, `--patch` o `--stat`;
- `tsc`, `playwright`, `vitest`, `jest`, `ruff`, `mypy`, `pytest`, `bats`, `shellcheck` y `semgrep`;
- `red-team-fuzzer`, `universal-pattern-detector`, `safe-anything`, `sloppy` y `sloppy-auditar`;
- `gh pr checks|diff|view`, `gh run view|watch` y `cargo test|clippy`.

Resultado de `rtk rewrite`:
- **Quedan sin reescribir:** `git diff`, `git -C x diff`, `git show`, `git log -p`, `vendor/bin/phpstan`,
  `vendor/bin/pest`, `php artisan test`, `bash …/verificar.sh`, `npx tsc`, `gh pr checks`, `cargo test` y
  `cd x && vendor/bin/pest`.
- **Se reescriben:** `git status`, `git log --oneline`, `docker ps`, `gh pr list`, `cargo build` y `ls`.
- `cat archivo` pasa a `rtk read`, que da salida idéntica byte a byte (lo comprobé en un .php y en 3000 líneas).
- Para saltarse rtk en un comando suelto: anteponer `RTK_DISABLED=1`.

**Trampa encontrada:** si `config.toml` no parsea (por ejemplo, falta `max_width` en `[display]`), rtk vuelve
**en silencio** a la configuración por defecto, sin exclusiones. Tras editarlo, comprobar con `rtk config` (no
debe decir `missing field`) y con `RTK_BIN=~/.local/bin/rtk bash <scratchpad>/rtk-exclusiones.sh`.

**settings.json:**
- Respaldo en `~/.claude/settings.json.bak-20261127`.
- Cambios, según el `jq -S` diff: un PreToolUse `Bash` con `/home/cesar/.local/bin/rtk hook claude` (timeout 10),
  agregado al final de la lista existente, y `env.RTK_TELEMETRY_DISABLED=1`.
- No usé `rtk init -g`, porque además inyecta `@RTK.md` en `~/.claude/CLAUDE.md`. No toqué
  `~/.config-claude/settings.json`: el canónico ya diverge del vivo (2 PreToolUse frente a 6).
- El hook está vivo: `git status` en esta sesión ya salió comprimido, y `rtk gain` registró 74 comandos de las
  sesiones abiertas en los primeros minutos.

**Ahorro medido (bytes de salida, sin rtk frente a con rtk):**

| Comando | Antes | Después | Ahorro |
|---|---|---|---|
| `git log -20` (laravel-muni-shared) | 8139 | 3723 | 54 % |
| `git log --oneline -50` | 4259 | 3970 | 6 % |
| `docker ps` (49 contenedores) | 16722 | 1937 | 88 % |
| `git status` | 306 | 71 | 76 % |
| `ls -la` | 1801 | 614 | 65 % |

**Códigos de salida conservados:**

| Caso | rtk | git nativo |
|---|---|---|
| `git diff --exit-code` con cambios | 1 | 1 |
| ruta inexistente | 128 | — |
| `docker inspect` fallido | 1 | — |

**Riesgo residual:** `rtk grep` y `rtk rg` agrupan y truncan (200 resultados, 25 por archivo) y marcan lo
omitido. En auditorías que cuentan ocurrencias, usar `RTK_DISABLED=1 grep …` o `grep -c`.

**Revertir:** quitar la entrada `rtk hook claude` de `settings.json` (o restaurar el `.bak-20261127`) y borrar
`~/.local/bin/rtk`. En `~/Dev/ai-core/.tools/bin/rtk` hay un rtk 1.1.0 previo para Codex; no lo toqué.

## 2. safe-anything 1.1.0 — APTO CON CONDICIONES (instalado)

**Repo con 5 días de vida y 14 autores:** re-auditar cada versión nueva.

**Auditoría** (leí todo `src/`, unas 5.400 líneas):
- No hay `build.rs`, `unsafe`, `include_bytes!` ni base64 largos.
- Las 120 dependencias vienen de crates.io; ninguna de git.
- No hay telemetría ni auto-update. Lee solo bajo la ruta escaneada y no toca `~/.ssh` ni `~/.aws`.
- **Su única red es OSV.dev** (`src/deps.rs:433-539`, `https://api.osv.dev/v1`), **activa por defecto**. Envía
  nombre, ecosistema y versión de cada paquete de los lockfiles, incluidos los privados. **En muni, siempre
  `--offline`.**
- `npx safe-anything` y `action.yml` bajan binarios precompilados sin verificar: no usarlos. Solo este build.
- El MCP (`safe-anything mcp`, stdio) acepta cualquier ruta absoluta y consulta OSV salvo `offline:true`.
  No lo registré.

**CLI real** (clap, `src/main.rs:22-63`): `safe-anything [PATH] [flags]`. `PATH` vale `.` por defecto y puede ser
carpeta o archivo.

| Flag | Defecto | Nota |
|---|---|---|
| `--json` | off | Choca con `--sarif` |
| `--sarif` | off | SARIF 2.1.0 por stdout |
| `--sarif-file F` | — | Escribe el SARIF del mismo escaneo; se combina con `--json` |
| `--offline` | off | Sin OSV |
| `--severity low\|medium\|high\|critical` | `low` | Filtra lo que se reporta. Se aplica **antes** que `--fail-on` |
| `--fail-on low\|medium\|high\|critical\|never` | `high` | Umbral del exit 1 |
| `--include-tests` | off | En tests, por defecto solo cuentan los tokens reales |
| `--list-rules` | — | Con `--json` imprime un array de reglas |
| `--baseline F` | — | Oculta los hallazgos conocidos |
| `--write-baseline F` | — | Guarda regla, ruta y hash de línea; sale 0 |

- Para escanear una carpeta llamada `mcp`, pasar `./mcp`.
- Para ignorar un hallazgo: comentario `safe-anything:ignore [regla…]` en la línea o en la anterior, o la ruta en
  `.safe-anything-ignore`.

**JSON (`--json`):**
```
{ "findings":[{ "rule":"code.sql-injection", "family":"code|secret|agent|mobile|config|dependency",
    "severity":"low|medium|high|critical", "path":"relativa/a/la/raíz", "line":N, "message":"…", "fix":"…",
    "snippet":"…", "cwe":"CWE-89", "owasp":"A03:2021 Injection", "learn_more":"https://…" }],
  "files_scanned":N, "packages_checked":N, "elapsed_ms":N,
  "dependency_check":{"status":"skipped"|"done"} | {"status":"failed","detail":"…"} }
```
Va ordenado por path, line y rule.
- `snippet` de reglas de secretos: muestra como máximo 4 caracteres.
- `snippet` de reglas de código, config y agente: **va sin enmascarar**. El integrador no debe guardar ni reenviar
  `snippet`.
- SARIF: critical y high pasan a `error`, medium a `warning`, low a `note`. Incluye `security-severity` y no lleva
  snippet.

**Códigos de salida** (verificados):

| Código | Cuándo |
|---|---|
| 0 | Nada alcanza el umbral, o `--fail-on never` |
| 1 | Algún hallazgo con severidad ≥ `--fail-on` (fixtures de código: 82 hallazgos) |
| 2 | Ruta inexistente, valor inválido, baseline ilegible o error de clap |

**Trampa para cve-watcher:** si OSV falla, el exit sigue en **0**. Hay que tratar
`dependency_check.status=="failed"` como fallo; sin red da `"OSV query failed: … name resolution"`.

**Lo que no escanea:** salta lo que está en `.gitignore` (incluidos un `.env` ignorado y el `composer.lock` de
los paquetes que lo ignoran), `vendor/`, `node_modules/` y archivos de más de 2 MiB.

**Corrida de prueba sobre `~/Dev/muni/laravel-muni-shared`** (bwrap `--unshare-net`, `/home` de solo lectura,
`--offline --json`):
- 298 archivos, 57 ms, **0 hallazgos**, exit 0.
- `packages_checked=0`, porque `composer.lock` está en el `.gitignore:3` del paquete.
- Salida sin snippets: `~/Dev/reports/muni/devsecops-20261127/safe-anything-laravel-muni-shared.json`, en el árbol
  de informes muni para no mezclar entidades.

## 3. sloppy 1.8.3 — APTO CON CONDICIONES (instalado; hook NO activado, solo modo reporte)

**Auditoría:**
- No es composer-plugin. No tiene scripts post-install, red, telemetría, eval ni phar en el repo.
- En `require` solo trae nikic/php-parser, symfony/console, finder, process y yaml, más polyfills.
- **Riesgo R1:** ejecuta como PHP `config/sloppy.php`, `sloppy.php`, `.sloppy.php` y `sloppy-architecture.php` del
  proyecto analizado. Nunca usarlo sobre repos ajenos.
- `fix` lanza el rector y el pint del proyecto y reescribe archivos.
- **Instalación:** proyecto composer aislado con `--no-plugins --no-scripts`, `allow-plugins=false` y la versión
  exacta `1.8.3`.

**CLI:**
- **Solo lectura:** `scan`, `diff <base> [--merge-base]`, `review`, `ci [--base] [--scan] [--report F]` y
  `health [--json]`.
- **Comunes:** `--project`, `--config`, `--path[]`, `--rule[]`, `--min-confidence`, `--fail-on` y
  `--format console|json|sarif|markdown|github|gitlab|rector`.
- **Exit:** 0 ok, 1 hallazgos sobre `--fail-on`, 2 error.

**Hook de Claude Code:** no reescribe archivos. Agrega PostToolUse sobre `Edit|Write|MultiEdit` y un `Stop` que
devuelven `decision:block` con los hallazgos para que el agente corrija, sin rector ni pint. Aun así **no lo
activé**:
1. `sloppy agents install` solo escribe por proyecto (`.claude/settings*.json` y además un bloque en
   `CLAUDE.md` o `CLAUDE.local.md`), es decir, tocaría repos.
2. Un hook global manual bloquearía el `Stop` de todas las sesiones de todos los repos, incluidos los
   constructores headless, y ejecutaría la config PHP del proyecto en cada edición.

Queda en modo reporte. Para activarlo en un repo propio (otro carril):
`sloppy agents install --local --dry-run --project=<repo>`, revisar, y repetir sin `--dry-run`.

**Integración CI/auditoría:** `~/.local/bin/sloppy-auditar [-b BASE] [-f FORMATO] [-F SEVERIDAD] [-s] [REPO]`.
- Corre `sloppy diff <base> --merge-base` (o `scan` con `-s`). La base por defecto es la primera que exista de
  origin/develop, develop, origin/main y main.
- Corre en bwrap sin red con `/home` de solo lectura, y con `core.fsmonitor=false` inyectado vía
  `GIT_CONFIG_COUNT`.
- Se niega a correr (exit 2) si el repo trae config PHP de sloppy, salvo `SLOPPY_CONFIAR_CONFIG=1`.
- Pasa tal cual el exit de sloppy.
- Verificado:
  - hefesto-portal contra develop: 0 nuevos;
  - laravel-muni-shared contra develop: 0 nuevos, exit 0;
  - laravel-muni-shared con `-b HEAD~5 -F low`: exit 1;
  - ruta inexistente: exit 2;
  - base inexistente: exit 2;
  - `shellcheck` limpio.
- **Desvío del pedido:** el script quedó en `~/.local/bin` y no en `~/Dev/scripts/`. `~/Dev/scripts` es un repo
  git con gitflow propio, otra sesión tiene el marcador y está en una rama ajena
  (`feature/mavis-gate-wrapper-v2-2026-10-20`), y su `CLAUDE.md` exige worktree y PR a develop. Integrarlo ahí
  es un carril de código aparte (plan, constructor, revisión). Pendiente.

**Escaneo completo, solo lectura y sin red:**

| Repo | Score | Hallazgos | high | medium | low | Reglas más frecuentes |
|---|---|---|---|---|---|---|
| laravel-muni-shared | 64/100, needs_attention | 33 | 18 | 7 | 8 | SL107 (excepción tragada) ×12, SL102 ×6, SL101 ×5 |
| hefesto-portal | 87/100, healthy | 56 | 23 | 15 | 18 | SL107 ×17, SL101 ×12 |

JSON en `~/Dev/reports/muni/devsecops-20261127/sloppy-laravel-muni-shared.json` y
`~/Dev/reports/personal/devsecops-20261127/sloppy-hefesto-portal.json`.

## 4. graphify 0.9.121 — APTO CON CONDICIONES (instalado; local y sin LLM forzado)

**Auditoría:**
- Build estándar con setuptools. Sin telemetría, auto-update, eval ni blobs.
- Las gramáticas tree-sitter son wheels de PyPI, dependencias normales.
- **La extracción semántica usa LLM por defecto:** `extract` sin `--code-only` elige proveedor según la API key
  que haya en el entorno.
- **Riesgo serio:** `cluster-only` y `label` ponen nombre a las comunidades con LLM, y sin key recurren a
  `claude -p` si el CLI está en el PATH (`graphify/llm.py:4065-4081`).
- Cada comando refresca solo skills viejas en `~/.claude` y similares (se apaga con `GRAPHIFY_NO_AUTO_REFRESH=1`).
- `install`, `hook install` y `claude install` escriben `AGENTS.md`, `CLAUDE.md` y hooks git en el repo
  analizado: no usarlos.
- Los HTML de `tree` y `callflow-html` cargan d3 y mermaid de CDN sin SRI. El `graph.html` normal sí trae SRI.

**Instalación:**
- `uv export --frozen --no-dev` → `uv pip install --require-hashes` (32 deps del `uv.lock` con hash) → el paquete
  desde el checkout, `--no-deps`, sin extras.
- **Wrapper `~/.local/bin/graphify`:**
  - quita del entorno las API keys (Anthropic, OpenAI, Gemini, Kimi, DeepSeek, Azure, AWS y Ollama);
  - fuerza `GRAPHIFY_BACKEND=none`, que apaga todos los backends, incluido `claude -p`;
  - fija `GRAPHIFY_NO_AUTO_REFRESH=1` y `PYTHONHASHSEED=0`;
  - siempre ejecuta dentro de bwrap `--unshare-net`, así que nada sale aunque falle un flag.

**Grafos generados** con `extract <repo> --code-only --out <fuera>` y luego `cluster-only --no-label`:

| Repo | Nodos | Aristas | Comunidades | Tiempo | Salida |
|---|---|---|---|---|---|
| laravel-muni-shared | 2256 | 4142 | 159 | 5,6 s | `~/.cache/graphify-out/muni/laravel-muni-shared/graphify-out/` |
| hefesto-portal | 14168 | 32400 | 647 | — | `~/.cache/graphify-out/personal/hefesto-portal/graphify-out/` |

- Los dos `GRAPH_REPORT.md` dicen `Token cost: 0 input · 0 output`.
- No se creó ningún `graphify-out/` dentro de los repos, y `git status` de ambos quedó igual.

**Antecedente:** `~/Dev/ai-core` ya tenía un grafo del 2026-11-06, de graphify v0.9.103 vía `uvx --from graphifyy`
(wrapper `.tools/bin/graphify`), con 1795 nodos y costo 0 tokens. Ese mismo `graphify install` dejó reglas en
`ai-core/AGENTS.md`. No lo toqué.

## 5. codebase-memory

| Proyecto | Nodos | Aristas | Estado |
|---|---|---|---|
| `home-cesar-Dev-muni-laravel-muni-shared` | 1781 | 4730 | ready |
| `home-cesar-Dev-personal-hefesto-portal` | 16324 | 76206 | ready |

- laravel-muni-shared: 0 skipped y 0 parse_partial.
- hefesto-portal: 0 skipped y 19 parse_partial (SQL, CSS y algunos Blade; ver `index_status`).
- Ya existía un proyecto `home-cesar-Dev-laravel-muni-shared` con otra raíz (`~/Dev/laravel-muni-shared`). No lo
  toqué.

## Pendientes y avisos
1. `sloppy-auditar` en el repo `~/Dev/scripts`: carril de código con gitflow (worktree y PR a develop), por las
   causas de arriba.
2. Hook de sloppy: no activado, a propósito. Activarlo por repo con `--local` es decisión de cada carril.
3. rtk: decidir si `recall.db` (salida cruda local, 7 días) es aceptable para Ley 21.719 en repos muni; la
   alternativa es `[retriever] mode="disabled"`. Vigilar `rtk grep`, que trunca.
4. safe-anything: avisar al carril cve-watcher de `--offline` obligatorio en muni, del exit 0 cuando OSV falla y
   de que `snippet` va sin enmascarar.
5. La herramienta de lectura me bloqueó el `rm` de dos temporales en `/tmp/claude-1000` (`sl.json`, `sl.err`,
   `rtk-home/`). Contienen salida de sloppy sin secretos y una config rtk de prueba; quedan por borrar.
6. Hookify de `~/Dev/.claude` bloquea `cd x && <lectura relativa>`; los comandos del informe usan rutas
   absolutas.
