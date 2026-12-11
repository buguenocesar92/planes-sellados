# Plan: core-rs-serde-json-audit

Repo: `hefesto-scaffold` (Hefesto-spa), worktree `~/ai-worktrees/hefesto-core-rs-serde-json-audit`, rama
`bugfix/core-rs-serde-json-audit` desde `origin/develop` (`b912da6f`). Entidad: Hefesto.

Objetivo: dejar en verde el job «cargo audit (RustSec)» de `.github/workflows/core-rs.yml`, que hoy está rojo en
develop (push) y en toda PR que toque `core-rs/**` (`core-rs.yml:24-32`), subiendo solo `serde_json` en `core-rs/Cargo.lock` a la versión corregida.

## Diagnóstico

1. `core-rs/Cargo.lock:695-696`: `serde_json` fijado en `1.0.154`.
2. `.github/workflows/core-rs.yml:196-204`: el job `auditoria` instala `cargo-audit 0.23.0` (`--locked`) y corre
   `cargo audit` en `core-rs`; sale 1 si hay una vulnerabilidad.
3. Log del run 48650059618 (develop, 10-dic): `error: 3 vulnerabilities found!`, todas contra `serde_json 1.0.154`:
   - RUSTSEC-2026-0650 «Parsing Value from untrusted input can overflow stack» → `Upgrade to >=1.0.157`.
   - RUSTSEC-2026-0649 «Deserializing RawValue from Map skips JSON validation» → `Upgrade to >=1.0.157`.
   - RUSTSEC-2026-0659 «Deserialization of `bool` in a map key can produce non-UTF-8 error message» → `>=1.0.156`.
   Además informa como *allowed warnings* (no fallan) `serde`, `serde_core` y `serde_derive` `1.0.229` yanked.
4. La versión mínima corregida es `1.0.157` y es la última publicada (`cargo info serde_json`: `latest 1.0.157`).
   Los `Cargo.toml` de los crates piden `serde_json = "1.0.154"` (caret: admite 1.0.157), así que no se tocan.
   `cargo update -p serde_json --precise 1.0.157 --dry-run` solo mueve `serde_json v1.0.154 -> v1.0.157`. El arquitecto
   lo aplicó en una copia temporal de `core-rs/` y `diff -U0` dio exactamente 4 líneas: `version` 1.0.154→1.0.157 y
   `checksum` e7e9cc8b…→debc07d7… (la lista `dependencies` de `serde_json` no cambia).

## Patrones de diseño (Refactoring Guru)

No aplica ninguno: el cambio es la subida de parche de una dependencia en `Cargo.lock`, sin código nuevo ni estructura
que diseñar.

## Tarea 1: subir serde_json a 1.0.157 en Cargo.lock

Test de aceptación (ya existe, es el propio auditor; `cargo-audit 0.23.0` está instalado en `~/.cargo/bin` y
`cargo audit` lo encuentra; comprobado por el arquitecto: hoy sale 1 con las tres RUSTSEC):

1. Rojo, antes del cambio. El comando sale 0 solo si ninguna de las tres RUSTSEC aparece en la salida; hoy sale 1
   porque `grep -c` da 3. Sin `pipefail` a propósito: con él la cadena saldría siempre distinto de 0 (`cargo audit` sale 1
   antes del cambio y `grep -c` sale 1 cuando cuenta 0 después). Que el auditor sí corrió lo prueba el `cargo audit` a
   secas del paso 4, obligatorio. No agregues `!` ni cambies la cadena: el verde del paso 4 debe repetirla idéntica.
   `bash $S/verificar.sh core-rs-serde-json-audit 1 --rojo 'env -C core-rs cargo audit 2>&1 | tee /dev/stderr | grep -cE "RUSTSEC-2026-06(49|50|59)" | grep -qx 0'`
   (sale 1 mientras haya 3 coincidencias). Justo después, el segundo rojo:
   `bash $S/verificar.sh core-rs-serde-json-audit 1 --rojo 'env -C core-rs cargo audit'`
2. Cambio: `env -C core-rs cargo update -p serde_json --precise 1.0.157`. No editar el lock a mano, no usar
   `cargo update` sin `-p`, no tocar ningún `Cargo.toml`.
3. Alcance, antes del commit (exactamente 4 líneas cambiadas: versión y checksum de serde_json, vieja y nueva; si no da
   4, para y repórtalo):
   `bash $S/verificar.sh core-rs-serde-json-audit 1 'test "$(git diff -U0 -- core-rs/Cargo.lock | grep -cE "^[-+][^-+]")" = 4 && git diff -U0 -- core-rs/Cargo.lock | grep -q "^+version = \"1.0.157\"" && test "$(git diff --name-only)" = "core-rs/Cargo.lock" && test -z "$(git status --porcelain --untracked-files=all | grep -v "^ M core-rs/Cargo.lock$")"'`
4. Verde: los **tres** comandos tienen que salir 0, en serie y por separado (el primero repite idéntico el comando del
   rojo y lo cierra; no vale solo, porque el `cargo audit` a secas es el que prueba que el auditor corrió y no encontró nada):
   - `bash $S/verificar.sh core-rs-serde-json-audit 1 'env -C core-rs cargo audit 2>&1 | tee /dev/stderr | grep -cE "RUSTSEC-2026-06(49|50|59)" | grep -qx 0'`
   - `bash $S/verificar.sh core-rs-serde-json-audit 1 'env -C core-rs cargo audit'`
   - `bash $S/verificar.sh core-rs-serde-json-audit 1 'env -C core-rs cargo test --workspace --locked'`

Commit: `git commit --only -m "core-rs: subir serde_json a 1.0.157 por RUSTSEC-2026-0650/0649/0659 (cargo audit rojo en develop)" -- core-rs/Cargo.lock`

## Tarea 2: entrada en CHANGELOG.md

Añadir bajo `## Sin publicar` (arriba de la primera sección existente) una sección:

```
### Núcleo Rust: serde_json 1.0.157 por avisos de RustSec

- `core-rs/Cargo.lock` sube `serde_json` de 1.0.154 a 1.0.157, la versión que corrige RUSTSEC-2026-0650
  (desbordamiento de pila al parsear `Value` de entrada no confiable), RUSTSEC-2026-0649 (`RawValue` desde un `Map`
  sin validar el JSON) y RUSTSEC-2026-0659 (mensaje de error no UTF-8 con claves `bool`). El job «cargo audit» de
  `core-rs.yml` estaba rojo por eso en develop (push) y en toda PR que tocara `core-rs/`. Solo cambia el lock.
```

Verificación (la sección tiene que ser el primer `###` de `## Sin publicar`): `bash $S/verificar.sh core-rs-serde-json-audit 2 'awk "/^## Sin publicar/{s=1;next} /^## /{s=0} s && /^### /{print; exit}" CHANGELOG.md | grep -qx "### Núcleo Rust: serde_json 1.0.157 por avisos de RustSec" && awk "/^## Sin publicar/{s=1;next} /^## /{s=0} s" CHANGELOG.md | grep -q "RUSTSEC-2026-0650"'`

Commit: `git commit --only -m "CHANGELOG: serde_json 1.0.157 en el núcleo Rust" -- CHANGELOG.md`

## Tarea final

- `bash $S/verificar.sh core-rs-serde-json-audit final 'env -C core-rs cargo audit'`
- `bash $S/verificar.sh core-rs-serde-json-audit final 'env -C core-rs cargo test --workspace --locked'`
- `bash $S/verificar.sh core-rs-serde-json-audit final 'env -C core-rs cargo test --workspace --locked --release'`
- `bash $S/verificar.sh core-rs-serde-json-audit final 'env -C core-rs cargo test -p hefesto-wasm-bindings --features bom --locked'`
- `bash $S/verificar.sh core-rs-serde-json-audit final 'env -C core-rs cargo test -p hefesto-wasm-bindings --features statemachine --locked'`
- `bash $S/verificar.sh core-rs-serde-json-audit final 'env -C core-rs cargo clippy -p hefesto-wasm-bindings --all-targets --features bom --locked -- -D warnings'`
- `bash $S/verificar.sh core-rs-serde-json-audit final 'env -C core-rs cargo clippy -p hefesto-wasm-bindings --all-targets --features statemachine --locked -- -D warnings'`
- `bash $S/verificar.sh core-rs-serde-json-audit final 'env -C core-rs cargo clippy --workspace --all-targets --locked -- -D warnings'`
- `bash $S/verificar.sh core-rs-serde-json-audit final 'test "$(git diff --name-only origin/develop...HEAD | sort | tr "\n" " ")" = "CHANGELOG.md core-rs/Cargo.lock "'`
- `bash $S/verificar.sh core-rs-serde-json-audit final 'red-team-fuzzer .'`
- `bash $S/verificar.sh core-rs-serde-json-audit final 'universal-pattern-detector --with-semgrep .'`

Nota: `universal-pattern-detector` no analiza `Cargo.lock` (solo `.php/.ts/.js/.py/.go/.rs`); un «0 archivos analizados»
es lo esperado y solo cumple la compuerta de entrega (`comprobar-entrega.sh` regla 5), no prueba nada sobre el lock.

## Fuera de alcance

- Los avisos *yanked* de `serde`/`serde_core`/`serde_derive 1.0.229` (no fallan el audit; otro slug si se decide).
- Cualquier otro crate del lock, los `Cargo.toml`, el workflow `core-rs.yml` y la versión de `cargo-audit`.
- `npm`/wasm del núcleo (`hefesto-wasm-bindings` no lleva `serde_json` en el paquete publicado).
- Push, PR y merge (los hace el arquitecto).

PLAN_LISTO
