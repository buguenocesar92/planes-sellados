# Plan sellado — Carril L2d `v6-vault-generacion`: generación en el sobre de DEK (`0x03`) para detectar el retroceso de estado

- **Repo:** `hefesto-scaffold` (Hefesto / KraftDo SpA, cuenta `buguenocesar92`). Nada municipal.
- **Worktree:** `/tmp/ai-worktrees/hefesto-scaffold-codex-v6-vault-generacion` · **Rama:** `feature/codex-v6-vault-generacion` · **Base:** `origin/develop` (`07c9e94`, que ya contiene el PR #83 «sobre de bóveda v2, rotación de clave de datos y piso en verify»).
- **Constructor:** Codex. **Revisión:** otra casa que el constructor: `ARQUITECTO_CADENA=gemini,claude,claude-api` (nunca Copilot ni Codex: comparten proveedor con quien construyó). Todo el carril es **zona sensible** (criptografía): la aprobación queda provisional hasta `confirmar` de Claude.
- **Origen:** el límite que dejó escrito el plan `v6-vault-v2` (su Decisión 8 y su «Fuera de alcance»: «un contador de generación o de época en la AAD […] y cualquier formato `0x03`»).
- **Junto a este plan** (`.superpowers/minimax/v6-vault-generacion/`):
  - `vectores.py` y `vectores.json`: todos los vectores, calculados con `argon2-cffi`, `cryptography` y `mnemonic` (implementaciones independientes de Rust). Ejecutado el 2026-11-14 con salida 0; incluye las comprobaciones de los casos negativos (cada sobre que «no abre» se intenta abrir y tiene que dar `InvalidTag`; cada sobre «auténtico pero viejo» se abre y tiene que entregar la DEK).
  - `prototipo.diff`: implementación de referencia de los 14 archivos (se aplica con `git apply` en la raíz del repo). Con ella aplicada en este worktree, los cuatro comandos de la «Verificación final» salieron 0 el 2026-11-14 (Diagnóstico 14). Es una ayuda, no el contrato: el constructor puede partir de ella, pero responde por lo que entrega; el contrato son las firmas y los tests de cada tarea.
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

## Diagnóstico

Todas las rutas son relativas a `core-rs/` salvo que se diga otra cosa. Líneas leídas en el worktree (`07c9e94`).

1. **El problema: retroceso de estado (rollback).** `crates/hefesto-crypto/src/vault.rs:133-145` (`wrap_dek_for`) y `:149-174` (`unwrap_dek_for`) sellan y abren el sobre `0x02` con la AAD `"hefesto/vault/dek/v2" ‖ 0x00 ‖ vault_id` (`:124-130`). Nada en el sobre ni en la AAD dice **qué versión** del estado de la bóveda es. Tras rotar la DEK (`rotate_record`, `:244-256`), el sobre viejo y los registros viejos siguen siendo criptográficamente válidos: un servidor malicioso, o un respaldo viejo restaurado, los devuelve y el cliente los acepta. El README lo reconoce (`crates/hefesto-crypto/README.md:31`: «La AAD no lleva contador de generación, así que un servidor puede devolver el sobre y los registros anteriores a una rotación sin que el cliente lo detecte») y también el del paquete (`npm/core-wasm/README.md:98`: «ni impide que el servidor devuelva el estado anterior a la rotación»).
2. **El crate no tiene estado y así debe seguir.** `vault.rs` son funciones puras (`:28-256`); `README.md:13`: «El crate no gestiona, custodia ni rota claves». La detección solo puede ser: el sobre **declara** una generación autenticada y quien llama **compara** con la última que recuerda.
3. **Formatos actuales.** `vault.rs:14-21`: `WRAP_VERSION = 0x01`, `WRAP_VERSION_V2 = 0x02`, `MAX_VAULT_ID_LEN = 128`, `WRAPPED_DEK_LEN = 62` (`1 + aead::OVERHEAD + 32`), etiquetas `DEK_AAD` y `DEK_AAD_V2`. Cada ruta lee solo su versión: `unwrap_dek` (`:82-101`) responde `UnsupportedVersion(byte)` si el primer byte no es `0x01`, y `unwrap_dek_for` (`:158-160`) si no es `0x02`. El orden de errores al abrir es: id inválido → vacío → versión → largo → autenticación (`:154-166`). `validate_vault_id` (`:113-122`): 1 a 128 bytes ASCII visibles.
4. `crates/hefesto-crypto/src/aead.rs:14-34` (`seal`: `0x01 ‖ nonce(12) ‖ ct ‖ tag(16)`, nonce aleatorio) y `:36-62` (`open`: largo → `InvalidEnvelope`, versión → `UnsupportedVersion`, lo demás → `AuthenticationFailed`) se reutilizan tal cual. Ninguna función pública recibe el nonce. **No hace falta ninguna dependencia nueva** y `Cargo.lock` no cambia.
5. **`CryptoError` no tiene un error para «retroceso» y agregarlo toca cuatro archivos.** `crates/hefesto-crypto/src/error.rs:2-13`: diez variantes, sin `#[non_exhaustive]`; `Display` en `:15-32`. Lo recorren con `match` exhaustivo los bindings (`crates/hefesto-wasm-bindings/src/error.rs:14-27`): **una variante nueva no compila hasta agregarle su código ahí**. Dos tests listan las variantes a mano: `crates/hefesto-crypto/tests/error.rs:5-16` y `crates/hefesto-wasm-bindings/tests/error_codes.rs:9-42` (el par de `Rng` está en `:37`). Buscado con `grep -rl "CryptoError::"`: fuera de esos archivos solo la usan los módulos del crate y sus tests, sin `match` exhaustivo. Fuera de `core-rs/` no hay consumidores del crate ni del paquete (el único archivo que los nombra es `.github/workflows/core-wasm.yml`).
6. **Bindings.** `crates/hefesto-wasm-bindings/src/crypto.rs:49-52`: `pub struct Vault { dek: Zeroizing<[u8; 32]> }`. Cinco constructores terminan en `Ok(Vault { dek })` (`:59`, `:80`, `:102`, `:113`, `:125`). Métodos del formato `0x02`: `unlockWithPasswordFor` (`:83-103`, **7 parámetros**), `unlockWithPhraseFor` (`:116-126`), `wrapWithPasswordFor` (`:150-169`, `&self` + 6), `wrapWithPhraseFor` (`:178-183`), `reseal` (`:206-213`). Ninguna función exportada acepta ni devuelve una clave.
7. **Enteros de 64 bits por Wasm.** El patrón del repo para no truncar es `crates/hefesto-wasm-bindings/src/chile.rs:56-57`: recibir `js_sys::BigInt` y convertir con `i64::try_from(JsValue::from(value))`, que falla si no es `bigint` o no cabe. Comprobado el 2026-11-14 en el prototipo con `u64::try_from(JsValue::from(value))`: rechaza `-1n`, `2n**64n`, `2n**64n + 5n`, `2n**70n`, `1` (number), `1.5`, `'1'`, `null`, `undefined`, `true` y `{}`, y acepta `2n**64n - 1n`. En el `.d.ts` el parámetro queda como `bigint` y un getter `u64` queda como `readonly generation: bigint`.
8. **`clippy::too_many_arguments` (comprobado el 2026-11-14).** Con un parámetro más, `unlock_with_password_gen` (8 parámetros) y `wrap_with_password_gen` (`&self` + 7) superan el umbral de 7 y `cargo clippy … -D warnings` falla en los dos destinos (nativo y `wasm32`) con `-D clippy::too-many-arguments`. No hay ningún `#[allow]` en `crates/*/src` salvo el del módulo de tests de `vault.rs:260`. La Tarea 4 autoriza `#[allow(clippy::too_many_arguments)]` en **esas dos funciones y solo en ellas**.
9. **Tests existentes que fijan el comportamiento actual** (buscados con `grep` de `WRAP_VERSION`, `UnsupportedVersion`, `unsupported_version`, `62`, las listas de API y las listas de errores):
   - `crates/hefesto-crypto/tests/vault_dek_v2.rs` y `vault_dek.rs`: fijan `0x01` y `0x02`. **No se tocan**: este plan no cambia ninguna función existente.
   - `crates/hefesto-crypto/tests/error.rs:5-16` y `crates/hefesto-wasm-bindings/tests/error_codes.rs:9-42`: listas de variantes y de códigos. La Tarea 1 **autoriza agregar** la variante nueva (texto exacto ahí).
   - `npm/core-wasm/test/contrato.test.mjs:18-22` lista **exactamente** los métodos estáticos y de instancia de `Vault` (la propiedad `generation` aparece en `Object.getOwnPropertyNames(Vault.prototype)`), y `:28-44` las firmas del `.d.ts`: la Tarea 4 **tiene que** cambiar esas tres partes (autorizado ahí, con el texto exacto). `:45` prohíbe en el `.d.ts` las palabras `dek`, `kek` (como palabra suelta), `nonce`, `exportKey`, `rawKey`, sin distinguir mayúsculas: los doc-comments de los ítems exportados llegan al `.d.ts`. `:60` prohíbe en el código Rust de los bindings `console`, `web_sys`, `println!`, `eprintln!`, `dbg!`. `:68-69` fija el presupuesto de tamaño (450 KiB crudo, 128 KiB con gzip). La lista de exportaciones del módulo (`:13-17`) **no cambia**: no se agregan funciones sueltas.
   - `crates/hefesto-crypto/tests/readme.rs` y `npm/core-wasm/test/readme.test.mjs` exigen cadenas en los README: se **agregan** tests nuevos y no se quita ninguna cadena exigida. Comprobado: ninguno exige la frase «La AAD no lleva contador de generación» ni «estado anterior a la rotación», que este plan reescribe.
   - `npm/core-wasm/test/memoria.test.mjs:21-32` cuenta las copias de la DEK en la memoria lineal y solo exige `antes == 0`, `desbloqueada >= 1` y `tras free() < desbloqueada`. `npm/core-wasm/README.md:60` cita la medición (`antes=0 desbloqueada=3 tras free()=2`) y `:84` el tamaño (`176779 bytes, 69209 bytes con gzip -9`): con el prototipo esos valores cambian (Diagnóstico 14) y la Tarea 4 pide actualizar las dos líneas con lo que impriman los tests.
10. **CI** (`.github/workflows/`, raíz del repo): `core-rs.yml:77` `cargo fmt --all -- --check`, `:82` `cargo clippy --workspace --all-targets --locked -- -D warnings`, `:87` `cargo test --workspace --locked`; `core-wasm.yml:78` `cargo clippy -p hefesto-wasm-bindings --target wasm32-unknown-unknown --locked -- -D warnings`, `:83` `bash scripts/check-reproducible.sh`, `:88` `node --test test/*.test.mjs` (Node 26 en CI; en este equipo Node v22.23.2, que cumple `engines >= 22`). Este plan **no toca ningún workflow**.
11. **Entorno, comprobado el 2026-11-14 en este equipo:** `wasm-bindgen 0.2.130` está en `~/.cargo/bin`, que **no está en el `PATH`** de la sesión (`cargo` se resuelve por un enlace en `~/.local/bin`): sin ajustar el `PATH`, `scripts/build.sh` sale con 1 («Falta wasm-bindgen»). Por eso todos los comandos de Wasm de este plan empiezan con `export PATH="$PATH:$HOME/.cargo/bin"`. El destino `wasm32-unknown-unknown` del toolchain `1.100.0` ya está instalado. No se descarga nada: no hay crates nuevos y `cargo --locked` encuentra todo en `~/.cargo/registry`. `php` 8.4 está en el host (lo usa `interop_php.sh`).
12. **Línea base, con los comandos exactos de la «Verificación final» sobre `07c9e94` (2026-11-14, en este worktree):** `cargo fmt --all -- --check` sin diferencias; los dos `clippy` limpios; `cargo test --workspace --locked`: **119 passed, 0 failed**, igual con `--release`; `bash crates/hefesto-crypto/tests/interop_php.sh`: `INTEROP_PHP_OK`; `bash scripts/check-reproducible.sh`: `CORE_WASM_REPRODUCIBLE_OK`; `node --test test/*.test.mjs`: **39 pass, 0 fail**.
13. **Rojos comprobados el 2026-11-14 sobre el código actual (con los tests de este plan copiados al worktree y retirados después):**
    - Tarea 1: no compila; `error[E0432]: unresolved imports` de `check_generation` y `next_generation`, y `error[E0599]: no variant […] named StaleGeneration`.
    - Tarea 2 (con la Tarea 1 hecha): no compila; `error[E0432]: unresolved imports` de `unwrap_dek_gen`, `wrap_dek_gen`, `WRAPPED_DEK_GEN_LEN`, `WRAP_VERSION_V3`.
    - Tarea 3: compila; falla `el_readme_documenta_la_generacion_que_detecta_y_que_no` con `falta en el README: hefesto/vault/dek/v3` (2 passed, 1 failed).
    - Tarea 4: `build.sh` termina con `CORE_WASM_BUILD_OK` y `node --test test/boveda-gen.test.mjs` da 9 fallos (los métodos `…Gen` no existen: `Function.prototype.apply was called on undefined` o el código de error no coincide).
14. **Prototipo (2026-11-14).** Con `prototipo.diff` aplicado **en este worktree** (y retirado después: `git status --short` vacío) se corrieron los cuatro comandos literales de la «Verificación final»: el comando de Rust, Wasm y Node salió 0 (`INTEROP_PHP_OK`, `CORE_WASM_REPRODUCIBLE_OK`, 49 tests de Node en `pass` y 0 en `fail`); el `git diff --exit-code` salió 0; `red-team-fuzzer .` salió 0 (0 ALTO, 0 MEDIO); y `universal-pattern-detector --with-semgrep .` salió 0 con un único hallazgo BAJO, informativo: `vault.rs` queda en 394 líneas y supera su umbral de 350 (no se divide el módulo: ver «Fuera de alcance»). En una copia del prototipo en el scratchpad: `cargo test --workspace --locked`: **137 passed** (+5 `vault_generation`, +12 `vault_dek_gen`, +1 `readme`), igual con `--release`; `node --test test/*.test.mjs`: **49 pass** (+9 `boveda-gen`, +1 `readme`); `.wasm` de 186147 bytes (72111 con gzip −9), dentro del presupuesto; `memoria.test.mjs` imprime `antes=0 desbloqueada=4 tras free()=3` (una copia residual más que hoy: ver Riesgos 5).
15. **Los tests muerden (2026-11-14).** Nueve mutaciones del prototipo, una a la vez, hacen fallar `vault_dek_gen` o `vault_generation`: comparar la generación antes de autenticar (3 tests fallan), no compararla (3), aceptar la generación 0 al abrir (1) o al envolver (1), dejar la generación fuera de la AAD (5), ponerla en little-endian (4), comparar con `<=` (4), comparar truncando a `u32` (3) y `next_generation` con vuelta a 0 (1).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Son cuatro funciones puras sin estado añadidas a un módulo que ya es así, y cada formato de sobre tiene su propia función de entrada a propósito: que la versión la elija quien llama, y no un despachador, es lo que impide la degradación silenciosa a un formato sin generación. Un Strategy o un State por versión de formato escondería justo esa decisión.

## Decisiones de diseño

El dueño pidió avanzar sin preguntas: en cada punto se tomó la opción más conservadora y se deja escrita con su porqué.

1. **Formato nuevo `0x03`, no una extensión del `0x02`.** La generación tiene que ir en el sobre (para «devolverla al abrir») y en la AAD (para que no se pueda alterar). Extender `0x02` daría dos sobres `0x02` de largos y AAD distintos bajo el mismo byte de versión, y la ruta `0x02` tendría que aceptar los dos: el servidor devolvería el sobre **sin** generación anterior a la migración y pasaría sin aviso, que es exactamente el retroceso que se quiere detectar. Con un byte nuevo se conserva la regla del módulo («cada ruta lee solo su versión», `vault.rs:158-160`): `unwrap_dek_gen` responde `UnsupportedVersion(2)` a un `0x02`. Los formatos `0x01` y `0x02` siguen leyéndose y escribiéndose por sus funciones de siempre, que **no cambian**.
2. **Formato.** `0x03 ‖ generación (8 bytes, big-endian) ‖ 0x01 (aead) ‖ nonce(12) ‖ DEK cifrada(32) ‖ etiqueta(16)` = **70 bytes** (`WRAPPED_DEK_GEN_LEN`). AAD = `"hefesto/vault/dek/v3" ‖ 0x00 ‖ generación (8 bytes, big-endian) ‖ vault_id`. La generación va **antes** del identificador porque tiene ancho fijo: la codificación es inyectiva sin más separadores. La generación viaja en claro (no es secreta) y autenticada.
3. **Generación `u64` de 1 a `u64::MAX`; el 0 está reservado.** `seen = 0` significa «este cliente nunca vio ninguna» y acepta cualquier generación; por eso ningún sobre puede llevar la generación 0: `wrap_dek_gen(…, 0)` → `InvalidParams`, y un sobre auténtico con generación 0 (sellado por otra implementación) → `InvalidEnvelope`. Se prefirió a `Option<u64>` porque cruza igual por Wasm (`bigint`) y no deja dos formas de decir «sin memoria».
4. **Funciones `_gen`, no un tipo `VaultBinding { vault_id, generation }`.** Al envolver la generación es una entrada; al abrir es una **salida** (lo que entra es `seen`): un mismo tipo para las dos direcciones invitaría a pasar como «vista» la generación que se acaba de leer del propio sobre, que no detecta nada. Dos funciones con parámetros con nombre son más simples y más difíciles de usar mal.
5. **`seen` es un parámetro obligatorio de `unwrap_dek_gen`.** Devolver la generación y confiar en que quien llama la compare después es fácil de olvidar: con el parámetro, no se puede abrir un sobre `0x03` sin decir qué se recuerda (aunque sea `0`). La función devuelve además la generación para que el cliente la guarde como su nuevo `seen`.
6. **Primero se autentica, después se compara.** El encabezado no está autenticado hasta descifrar. Si se comparara antes, un atacante que altera el encabezado obtendría `StaleGeneration` en vez de `AuthenticationFailed` y el error dejaría de significar «el servidor devolvió un estado auténtico pero viejo». Así, `StaleGeneration` solo sale de un sobre que el dueño de la clave selló de verdad. La DEK descifrada de un sobre rechazado se descarta dentro de `Zeroizing`.
7. **Variante nueva `CryptoError::StaleGeneration`, código Wasm `stale_generation`.** El plan anterior evitó agregar variantes porque no hacía falta; aquí es el objetivo: el consumidor tiene que distinguir «retroceso» de «contraseña equivocada» para avisar a la persona y no reintentar. Sin datos: no lleva ni la generación vista ni la presentada. Rompe los `match` exhaustivos sobre `CryptoError`: solo hay uno (Diagnóstico 5) y se actualiza en la misma tarea, así el workspace nunca queda sin compilar.
8. **`check_generation(seen, presented) -> Result<(), CryptoError>`** es la comparación pura: `presented < seen` → `StaleGeneration`; igual o mayor → `Ok(())` (releer el mismo estado no es un retroceso). No valida el 0: eso lo hacen `wrap_dek_gen` y `unwrap_dek_gen`. **`next_generation(current) -> Result<u64, CryptoError>`** existe para que nadie escriba `seen + 1` con desborde: en `u64::MAX` devuelve `InvalidParams` y nunca da la vuelta a 0 (que sería un retroceso fabricado por el propio cliente). `next_generation(0) == 1` es la primera generación.
9. **No se agregan `rewrap_gen` ni `upgrade_wrapped_gen`.** Cambiar la contraseña es `unwrap_dek_gen` + `wrap_dek_gen` con la misma generación, y migrar desde `0x02` es `unwrap_dek_for` + `wrap_dek_gen`: dos líneas que el README documenta y los tests ejercitan. Menos superficie que revisar.
10. **Un cambio de contraseña conserva la generación; una rotación de DEK la incrementa en todos sus sobres** (contraseña y frase). Lo decide quien llama; el README lo dice. La generación no protege frente a quien conoce una contraseña vieja y tiene el sobre viejo (esa persona abre la DEK sin pasar por el cliente).
11. **Bindings.** Se agregan `Vault.unlockWithPasswordGen`, `Vault.unlockWithPhraseGen`, `wrapWithPasswordGen`, `wrapWithPhraseGen` y la propiedad de solo lectura `generation` (`bigint`; `0n` en los manejadores creados con `create` o abiertos sin generación). `seen` y `generation` cruzan como `bigint` con conversión explícita sin truncar (Diagnóstico 7); un valor inválido da `invalid_params` (no se crea un código nuevo; la tabla del README se amplía). La conversión se hace **antes** de Argon2id (fallar barato). **No se exportan** `checkGeneration` ni `nextGeneration`: en JS son `a < b` y `a + 1n` sobre `bigint`, y el desborde lo rechaza `wrapWith…Gen`. La lista de exportaciones del módulo no cambia.
12. **La generación liga el sobre, no los registros.** Ligar cada registro a la generación obligaría a cambiar `RECORD_VERSION` y a re-sellar todo en cada rotación aunque no cambie la DEK. No hace falta para el ataque descrito: sobre nuevo + registros viejos ya falla por autenticación (otra DEK), y sobre viejo + registros viejos lo detecta la generación. Lo que queda sin cubrir se documenta (Riesgos 3).

## Riesgos y límites que quedan

1. **La detección depende de la memoria del cliente.** Un cliente nuevo o que perdió su almacenamiento abre con `seen = 0` y acepta un estado viejo completo y coherente. Cerrarlo exige un ancla externa al servidor (generación firmada, registro de transparencia, segundo dispositivo): fuera de alcance. Los dos README tienen que decirlo sin adornos.
2. **`seen` guardado en el servidor vigilado no sirve**, y la memoria es por dispositivo: cada cliente detecta solo lo que él mismo vio.
3. **Dentro de una misma generación** el servidor puede devolver una versión anterior de un registro u omitir registros. No lo cubre este plan.
4. **Migración `0x02` → `0x03`:** hereda el límite de siempre; el consumidor debe recordar que la bóveda migró y no volver a aceptar `0x02` para ella.
5. **Una copia residual más de la clave de datos en la memoria lineal de Wasm (medido).** Al agregar el campo `generation` al manejador, `memoria.test.mjs` pasa de `desbloqueada=3 tras free()=2` a `desbloqueada=4 tras free()=3` en el prototipo (también para los métodos antiguos). El test sigue en verde y el README ya advierte que quedan copias en la pila y que la memoria lineal no es aislamiento, pero es un retroceso medible: la Tarea 4 obliga a actualizar la cifra del README con lo que imprima el test. Si el constructor encuentra una forma de exponer la generación **sin** aumentar esas copias y sin cambiar el contrato de la Tarea 4, puede usarla y anotarla en `desviaciones.md`; no es obligatorio.
6. **Sin revisión humana de un especialista.** Como todo `vault`, esta composición es propia; los README siguen diciéndolo.

## Reglas para el constructor (valen para todas las tareas)

- TDD: primero el test (rojo con `bash $S/verificar.sh v6-vault-generacion <N> --rojo '<cmd>'`), después el código mínimo, después el verde con `bash $S/verificar.sh v6-vault-generacion <N> '<cmd>'`. Con `--rojo`, **leer la salida**: el rojo tiene que ser el que describe la tarea, no un `build.sh` que no encontró `wasm-bindgen`.
- Un commit local por tarea: `git commit --only -- <rutas>`. Mensaje en español con el porqué, Conventional Commits. **Sin `Co-Authored-By` ni atribución a IA.** Nunca `--no-verify`. No se reescribe historia (sin `rebase`, `squash` ni `--amend`). Si el sandbox no deja escribir en el `.git` del worktree, no se fuerza: se deja el trabajo sin commitear, se anota en `desviaciones.md` y se sigue con la tarea siguiente.
- No tocar nada fuera de los archivos listados en cada tarea. **No tocar** `core-rs/Cargo.toml`, `core-rs/Cargo.lock`, `core-rs/rust-toolchain.toml`, ningún `Cargo.toml` de crate, `.github/`, `npm/core-wasm/scripts/`, `npm/core-wasm/package.json`, `crates/hefesto-chile/`, ni los módulos `aead`, `blind_index`, `merkle`, `recovery`, `password`. No tocar `.superpowers/` (salvo `bloqueo.md` y `desviaciones.md` de este slug), `~/.claude`, `~/.config-claude` ni el arnés de revisión. No `push`, PR ni merge. No instalar toolchains ni herramientas.
- **Si falta un archivo que el plan no lista y el cambio es de una línea y obvio, hazlo, anótalo en `.superpowers/minimax/v6-vault-generacion/desviaciones.md` (archivo, línea, motivo) y continúa; solo detente con `bloqueo.md` si exige una decisión de diseño.**
- **Las funciones existentes no cambian** de firma, de formato ni de errores: `wrap_dek`, `unwrap_dek`, `rewrap`, `wrap_dek_for`, `unwrap_dek_for`, `upgrade_wrapped`, `rewrap_for`, `seal_record`, `open_record`, `rotate_record` y los métodos Wasm que ya existen. Sus tests no se tocan.
- **Sin dependencias nuevas.** `Cargo.lock` no cambia (la verificación final lo comprueba). Prohibido implementar a mano Argon2, AES, GCM, HMAC, SHA-2, PBKDF2 o HKDF-Extract.
- `#![forbid(unsafe_code)]`. Sin `unwrap()`/`expect()`/`panic!` fuera de tests. Sin red, sin reloj, sin sistema de archivos y **sin estado** (ni `static`, ni cachés) dentro de los crates: la generación «vista» la guarda quien llama. Aritmética de la generación solo con operaciones comprobadas (`checked_add`), nunca `wrapping_*` ni conversiones `as` que trunquen.
- Aleatoriedad solo del sistema (`getrandom`, ya envuelta en `aead::seal`). Ninguna función pública nueva acepta un nonce ni una sal.
- Todo material secreto, **también el intermedio** (la DEK abierta de un sobre que después se rechaza por generación, contraseña, frase), en `zeroize::Zeroizing`. La AAD, el identificador de bóveda y la generación no son secretos.
- Los errores no llevan datos: ni claves, ni contraseñas, ni frases, ni identificadores, **ni generaciones** (ni la vista ni la presentada). La única variante nueva de `CryptoError` es `StaleGeneration` y el único código Wasm nuevo es `stale_generation`.
- Bindings: ninguna función exportada acepta ni devuelve una clave de datos, una clave derivada ni un nonce. Los doc-comments de los ítems exportados llegan al `.d.ts`: no pueden contener `dek`, `kek` ni `nonce` (en ninguna capitalización), y el código Rust de los bindings no puede contener `console`, `web_sys`, `println!`, `eprintln!` ni `dbg!` (`contrato.test.mjs` lo vigila).
- Los comandos de Wasm y Node empiezan con `export PATH="$PATH:$HOME/.cargo/bin"` (Diagnóstico 11). `dist/` y `target/` están ignorados por git y no se commitean.
- Identificadores en inglés; comentarios, mensajes y documentación en español.
- Los tests de este plan son el contrato: el constructor puede pasarles `cargo fmt` y hacer los ajustes mínimos que exija el linter, pero **no puede cambiar, quitar ni debilitar casos, vectores ni aserciones**, ni tocar los tests existentes salvo los cambios que las Tareas 1, 3 y 4 autorizan expresamente. Si un vector parece equivocado, se escribe `bloqueo.md` con la evidencia; no se edita el vector. Los vectores salen de `vectores.json`.

## Tarea 1

**Error de retroceso y las dos funciones puras de generación.**

Archivos (rutas desde la raíz del repo):
- `core-rs/crates/hefesto-crypto/src/error.rs` (agregar la variante y su texto).
- `core-rs/crates/hefesto-crypto/src/vault.rs` (agregar `check_generation` y `next_generation`).
- `core-rs/crates/hefesto-crypto/tests/vault_generation.rs` (nuevo).
- `core-rs/crates/hefesto-crypto/tests/error.rs` (**autorizado: agregar** una línea, abajo).
- `core-rs/crates/hefesto-wasm-bindings/src/error.rs` (agregar el código; sin esto el workspace no compila: Diagnóstico 5).
- `core-rs/crates/hefesto-wasm-bindings/tests/error_codes.rs` (**autorizado: agregar** un par, abajo).

Contrato exacto:

```rust
// crates/hefesto-crypto/src/error.rs — variante nueva, al final del enum (después de `Rng`):
/// La generación presentada es anterior a la última que el cliente vio (retroceso de estado).
StaleGeneration,
// y en `Display`: Self::StaleGeneration => "generación anterior a la ya vista",

// crates/hefesto-crypto/src/vault.rs:
/// Compara la generación que presenta un sobre con la última que el cliente recuerda haber visto.
/// `presented < seen` → `StaleGeneration`; igual o mayor → `Ok`. `seen == 0` significa «nunca vi
/// ninguna» y acepta cualquier generación. Función pura: guardar `seen` es de quien llama.
pub fn check_generation(seen: u64, presented: u64) -> Result<(), CryptoError>;

/// Generación que sigue a `current`; `next_generation(0)` es la primera de una bóveda.
/// En `u64::MAX` devuelve `InvalidParams`: nunca da la vuelta.
pub fn next_generation(current: u64) -> Result<u64, CryptoError>;

// crates/hefesto-wasm-bindings/src/error.rs — rama nueva en `crypto_code`:
CryptoError::StaleGeneration => "stale_generation",
```

Reglas:
- `check_generation` compara los `u64` completos, sin signo y sin truncar. No trata el 0 de forma especial.
- `next_generation` usa `checked_add(1)`.
- El texto de `Display` de la variante nueva no contiene dígitos ni datos.
- `StaleGeneration` va al final del enum; ninguna otra variante cambia de nombre ni de orden.

Test completo (`core-rs/crates/hefesto-crypto/tests/vault_generation.rs`):

```rust
#![allow(clippy::unwrap_used, clippy::expect_used, clippy::panic)]

use hefesto_crypto::vault::{check_generation, next_generation};
use hefesto_crypto::CryptoError;

const RETROCESO: Result<(), CryptoError> = Err(CryptoError::StaleGeneration);

#[test]
fn check_generation_acepta_la_misma_generacion_o_una_mayor() {
    for (seen, presented) in [
        (0, 0),
        (0, 1),
        (1, 1),
        (1, 2),
        (2, 900),
        (255, 256),
        (u64::from(u32::MAX), u64::from(u32::MAX) + 1),
        (0, u64::MAX),
        (u64::MAX - 1, u64::MAX),
        (u64::MAX, u64::MAX),
    ] {
        assert_eq!(
            check_generation(seen, presented),
            Ok(()),
            "{seen} {presented}"
        );
    }
}

#[test]
fn check_generation_rechaza_una_generacion_menor_que_la_vista() {
    for (seen, presented) in [
        (1, 0),
        (2, 1),
        (900, 2),
        (256, 255),
        // Cruce de los 32 bits: una comparación truncada a u32 lo aceptaría.
        (u64::from(u32::MAX) + 1, u64::from(u32::MAX)),
        (1 << 32, 1),
        // Cruce del bit de signo: una comparación con signo lo aceptaría.
        (1 << 63, (1 << 63) - 1),
        (u64::MAX, 1),
        (u64::MAX, 0),
        (u64::MAX, u64::MAX - 1),
    ] {
        assert_eq!(
            check_generation(seen, presented),
            RETROCESO,
            "{seen} {presented}"
        );
    }
}

#[test]
fn next_generation_avanza_de_a_uno_y_no_da_la_vuelta() {
    // La primera generación de una bóveda es la que sigue a «nunca vi ninguna» (0).
    assert_eq!(next_generation(0), Ok(1));
    assert_eq!(next_generation(1), Ok(2));
    assert_eq!(
        next_generation(u64::from(u32::MAX)),
        Ok(u64::from(u32::MAX) + 1)
    );
    assert_eq!(next_generation(u64::MAX - 1), Ok(u64::MAX));
    // Desborde: nunca vuelve a 0 ni a 1 (eso sería un retroceso fabricado por el propio cliente).
    assert_eq!(next_generation(u64::MAX), Err(CryptoError::InvalidParams));
}

#[test]
fn la_generacion_siguiente_siempre_pasa_y_la_anterior_nunca() {
    for actual in [0, 1, 2, 41, u64::from(u32::MAX), 1 << 63, u64::MAX - 1] {
        let siguiente = next_generation(actual).unwrap();
        assert_eq!(check_generation(actual, siguiente), Ok(()), "{actual}");
        assert_eq!(check_generation(siguiente, actual), RETROCESO, "{actual}");
        assert_eq!(check_generation(siguiente, siguiente), Ok(()), "{actual}");
    }
}

#[test]
fn el_error_de_retroceso_es_propio_y_no_lleva_datos() {
    let error = check_generation(18_446_744_073_709_551_615, 4_242_424_242).unwrap_err();
    assert_eq!(error, CryptoError::StaleGeneration);
    for otro in [
        CryptoError::AuthenticationFailed,
        CryptoError::InvalidParams,
        CryptoError::InvalidEnvelope,
        CryptoError::InvalidContext,
    ] {
        assert_ne!(error, otro);
    }
    let texto = error.to_string();
    assert!(!texto.is_empty() && texto.len() < 120);
    // Ni la generación vista ni la presentada: el mensaje no lleva ningún dígito.
    assert!(!texto.bytes().any(|b| b.is_ascii_digit()), "{texto}");
    assert!(!format!("{error:?}").bytes().any(|b| b.is_ascii_digit()));
}
```

Cambios autorizados en tests existentes (y solo estos):
- `core-rs/crates/hefesto-crypto/tests/error.rs`: en el arreglo `todos`, después de `CryptoError::Rng,` (`:15`), se agrega la línea `CryptoError::StaleGeneration,`.
- `core-rs/crates/hefesto-wasm-bindings/tests/error_codes.rs`: en el arreglo `pares`, después del par de `Rng` (`:37`), se agrega:

```rust
        (
            crypto_code(CryptoError::StaleGeneration),
            "stale_generation",
        ),
```

Verificación:
- Rojo: `bash $S/verificar.sh v6-vault-generacion 1 --rojo 'cd core-rs && cargo test -p hefesto-crypto --locked --test vault_generation'`
  - Rojo esperado: no compila; `error[E0432]: unresolved imports` de `check_generation` y `next_generation`, y `error[E0599]` porque `CryptoError` no tiene `StaleGeneration`.
- Verde: `bash $S/verificar.sh v6-vault-generacion 1 'cd core-rs && cargo fmt --all -- --check && cargo clippy --workspace --all-targets --locked -- -D warnings && cargo clippy -p hefesto-wasm-bindings --target wasm32-unknown-unknown --locked -- -D warnings && cargo test --workspace --locked'`
- Salida esperada: sin diferencias de formato; los dos clippy sin advertencias; al menos 5 passed en `vault_generation`, al menos 1 en `error` y al menos 1 en `error_codes`; al menos 124 passed en el workspace; 0 failed.

Criterios de aceptación: los tests pasan sin tocar casos; los dos tests existentes solo cambiaron en la línea y el par autorizados; el `match` de `crypto_code` sigue siendo exhaustivo (sin rama comodín `_`); ninguna otra variante ni código cambió.

## Tarea 2

**Sobre de DEK `0x03`: ligado a la bóveda y a una generación, con detección de retroceso al abrir.**

Archivos:
- `core-rs/crates/hefesto-crypto/src/vault.rs` (agregar; nada de lo existente cambia).
- `core-rs/crates/hefesto-crypto/tests/vault_dek_gen.rs` (nuevo).

Contrato exacto (se agrega a `vault.rs`):

```rust
/// Versión del sobre de DEK ligado a una bóveda y a una generación.
pub const WRAP_VERSION_V3: u8 = 0x03;
/// Largo del sobre `0x03`: el de `0x02` más los 8 bytes de la generación (70).
pub const WRAPPED_DEK_GEN_LEN: usize = WRAPPED_DEK_LEN + 8;

/// Sobre `0x03`: la DEK queda ligada a `vault_id` y a `generation` por la AAD, y la generación
/// viaja en claro en el encabezado. `generation == 0` está reservada («nunca vi ninguna») →
/// `InvalidParams`. Nonce nuevo en cada llamada.
pub fn wrap_dek_gen(kek: &[u8; 32], dek: &[u8; 32], vault_id: &str, generation: u64) -> Result<Vec<u8>, CryptoError>;

/// Abre solo sobres `0x03` y devuelve la DEK con la generación autenticada del sobre.
/// `seen` es la última generación que el cliente recuerda haber visto para esa bóveda (0 si no
/// recuerda ninguna): un sobre auténtico de una generación menor → `StaleGeneration`. Quien llama
/// guarda la generación devuelta como su nuevo `seen`.
pub fn unwrap_dek_gen(kek: &[u8; 32], wrapped: &[u8], vault_id: &str, seen: u64) -> Result<(Zeroizing<[u8; 32]>, u64), CryptoError>;
```

Formato y reglas:
- Sobre: `0x03 ‖ generation.to_be_bytes() (8) ‖ aead::seal(kek, dek, aad)`; largo `WRAPPED_DEK_GEN_LEN` (70).
- AAD: `b"hefesto/vault/dek/v3" ‖ [0x00] ‖ generation.to_be_bytes() (8) ‖ vault_id.as_bytes()`. La etiqueta es una constante privada.
- `wrap_dek_gen`: `vault_id` inválido (mismas reglas de `validate_vault_id`) → `InvalidContext`; después `generation == 0` → `InvalidParams`. En ese orden.
- `unwrap_dek_gen`, orden de errores:
  1. `vault_id` inválido → `InvalidContext` (antes de mirar el sobre);
  2. sobre vacío → `InvalidEnvelope`;
  3. primer byte distinto de `0x03` → `UnsupportedVersion(byte)` (también para sobres `0x01` y `0x02`);
  4. largo distinto de 70 → `InvalidEnvelope`;
  5. la generación se lee de los bytes `1..9` del sobre y con ella se arma la AAD; clave, AAD o datos que no coinciden → `AuthenticationFailed` (los errores de `aead::open` salen sin traducir: el byte de versión AEAD alterado sigue dando `UnsupportedVersion`);
  6. **solo después de autenticar:** generación 0 → `InvalidEnvelope`;
  7. generación menor que `seen` → `StaleGeneration` (con `check_generation`).
- La DEK descifrada no sale de `Zeroizing`, tampoco cuando el sobre se rechaza en los pasos 6 o 7.
- No se agregan `rewrap_gen` ni `upgrade_wrapped_gen` (Decisiones 9).

Test completo (`core-rs/crates/hefesto-crypto/tests/vault_dek_gen.rs`):

```rust
#![allow(clippy::unwrap_used, clippy::expect_used, clippy::panic)]

use std::sync::OnceLock;

use hefesto_crypto::password::Params;
use hefesto_crypto::vault::{
    check_generation, generate_dek, next_generation, open_record, password_kek, recovery_kek,
    rotate_record, unwrap_dek, unwrap_dek_for, unwrap_dek_gen, upgrade_wrapped, wrap_dek_for,
    wrap_dek_gen, WRAPPED_DEK_GEN_LEN, WRAPPED_DEK_LEN, WRAP_VERSION_V2, WRAP_VERSION_V3,
};
use hefesto_crypto::CryptoError;

const SMALL: Params = Params {
    memory_kib: 19_456,
    iterations: 2,
    parallelism: 1,
};
const SALT: [u8; 16] = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16];
const CERO: &str = "abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon art";

const VAULT_A: &str = "vault:8f14e45f-ceea-467f-a9d1-2b5c3e7d9a10";
const VAULT_B: &str = "vault:8f14e45f-ceea-467f-a9d1-2b5c3e7d9a11";
const DEK: &str = "a0a1a2a3a4a5a6a7a8a9aaabacadaeafb0b1b2b3b4b5b6b7b8b9babbbcbdbebf";
const DEK_NUEVA: &str = "c0c1c2c3c4c5c6c7c8c9cacbcccdcecfd0d1d2d3d4d5d6d7d8d9dadbdcdddedf";
// Sobre 0x02 de referencia (el de tests/vault_dek_v2.rs), para VAULT_A.
const W2_PWD: &str = "0201303132333435363738393a3b3999e1ce04dbf4d877ae6a0936c3285aaadde84add63a464be2fae5cafed58c7f81df025e6b9b1c3d21946084c7afbf3";
// Sobres 0x03: 0x03 ‖ generación(8, big-endian) ‖ 0x01 ‖ nonce(12) ‖ DEK cifrada(32) ‖ etiqueta(16),
// con AAD = "hefesto/vault/dek/v3" ‖ 0x00 ‖ generación(8, big-endian) ‖ VAULT_A.
const W3_PWD_G1: &str = "03000000000000000101606162636465666768696a6b2305b194f2edb1cf274b620aefa5ead3bc644b4001fb6a772db4180918db33c153690653deb8c3b0c51c6f50a9d635c4";
const W3_REC_G1: &str = "030000000000000001016c6d6e6f7071727374757677c687ae0349befeab0f0b440cf79eb4a97b80dac66b6f9d8bc5128226e700abeae516f2eb69b0b020134681eb4bf94f25";
// Generación 2: el sobre posterior a una rotación (envuelve DEK_NUEVA).
const W3_PWD_G2: &str = "0300000000000000020178797a7b7c7d7e7f80818283b6b50d700171aa5d78cf04d1d485d3119ab5f1b7270878ff14803ef9f6b14f6f32594588594cd2dc47007b10e395268d";
const W3_PWD_GMAX: &str = "03ffffffffffffffff018485868788898a8b8c8d8e8fc4027ff71c21531da67f2471ebf2c89eb3aff3af89a38f47d15f41a2f65a0d38380e61f5fafb3695f0ad2616674fa7f7";
// Generación 0x0102030405060708: fija el orden de los bytes.
const W3_PWD_ORDEN: &str = "03010203040506070801909192939495969798999a9b3b8525da25f92bab84bb5eb9fbfac1284cdeab00965a5c6ded8b5d9cd191a9b39ce1b5c6e512ff93886d687260984428";
// Mismo nonce, KEK, DEK y generación que W3_PWD_G1, pero sellado para VAULT_B.
const W3_PWD_G1_B: &str = "03000000000000000101606162636465666768696a6b2305b194f2edb1cf274b620aefa5ead3bc644b4001fb6a772db4180918db33c15b87462db88dc99d2f73fec66829671a";
// Mismo nonce, KEK, DEK y encabezado (generación 1) que W3_PWD_G1; solo cambia la AAD del sellado.
const W3_NEG_AAD_V2: &str = "03000000000000000101606162636465666768696a6b2305b194f2edb1cf274b620aefa5ead3bc644b4001fb6a772db4180918db33c113e2a5fcfdeae294d23b0388e1f03fd6";
const W3_NEG_SIN_AAD: &str = "03000000000000000101606162636465666768696a6b2305b194f2edb1cf274b620aefa5ead3bc644b4001fb6a772db4180918db33c1f9323e3018c8006c06455a729411f625";
const W3_NEG_SIN_GENERACION: &str = "03000000000000000101606162636465666768696a6b2305b194f2edb1cf274b620aefa5ead3bc644b4001fb6a772db4180918db33c1d33f3946cca0b7c629a82a7f96f690ad";
const W3_NEG_SIN_ID: &str = "03000000000000000101606162636465666768696a6b2305b194f2edb1cf274b620aefa5ead3bc644b4001fb6a772db4180918db33c1a1d81af0305946d3a7f1a9fd691cb749";
const W3_NEG_ID_ANTES: &str = "03000000000000000101606162636465666768696a6b2305b194f2edb1cf274b620aefa5ead3bc644b4001fb6a772db4180918db33c1dd118bcaf64d3e0d260f2cc0c9b1e434";
const W3_NEG_LITTLE_ENDIAN: &str = "03000000000000000101606162636465666768696a6b2305b194f2edb1cf274b620aefa5ead3bc644b4001fb6a772db4180918db33c1bbe081e1f64310c8bfd90319552b2672";
const W3_NEG_SIN_SEPARADOR: &str = "03000000000000000101606162636465666768696a6b2305b194f2edb1cf274b620aefa5ead3bc644b4001fb6a772db4180918db33c1a775969c5be20923c8513b38002ed88b";
const W3_NEG_ETIQUETA_V2: &str = "03000000000000000101606162636465666768696a6b2305b194f2edb1cf274b620aefa5ead3bc644b4001fb6a772db4180918db33c1753578186e2452b3f52bd81d26f1ba34";
// Sobre AUTÉNTICO con generación 0 (encabezado y AAD coherentes), sellado fuera de Rust.
const W3_PWD_G0: &str = "03000000000000000001606162636465666768696a6b2305b194f2edb1cf274b620aefa5ead3bc644b4001fb6a772db4180918db33c1510b47bd8808a0542eda332ee266a955";
// Registro A sellado con DEK y con DEK_NUEVA (los de tests/vault_rotate.rs).
const A: &str = "activity:2026-11-13";
const CLARO: &[u8] = b"{\"pasos\":1234}";
const RECORD_A: &str =
    "010118191a1b1c1d1e1f202122237bcfee7f68660d0175b4b4c1ead3144049813500937569a717a1ff6ed72b";
const RECORD_A_NUEVA: &str =
    "010148494a4b4c4d4e4f5051525357e09050255c9700c362d30a59cb0cf2e62100173f5c39735c2b05a50cc8";

const FALLA: Result<(), CryptoError> = Err(CryptoError::AuthenticationFailed);
const RETROCESO: Result<(), CryptoError> = Err(CryptoError::StaleGeneration);

fn unhex(s: &str) -> Vec<u8> {
    (0..s.len())
        .step_by(2)
        .map(|i| u8::from_str_radix(&s[i..i + 2], 16).unwrap())
        .collect()
}

/// KEK de la contraseña de prueba. Argon2id se calcula una sola vez para todo el archivo.
fn kek_pwd() -> [u8; 32] {
    static KEK: OnceLock<[u8; 32]> = OnceLock::new();
    *KEK.get_or_init(|| *password_kek(b"password", &SALT, SMALL).unwrap())
}

/// Abre y descarta la DEK: deja solo el resultado y la generación.
fn abrir(sobre: &[u8], vault_id: &str, seen: u64) -> Result<u64, CryptoError> {
    unwrap_dek_gen(&kek_pwd(), sobre, vault_id, seen).map(|(_, generation)| generation)
}

#[test]
fn kat_el_sobre_v3_abre_y_devuelve_su_generacion() {
    let (dek, generation) = unwrap_dek_gen(&kek_pwd(), &unhex(W3_PWD_G1), VAULT_A, 0).unwrap();
    assert_eq!(&dek[..], &unhex(DEK)[..]);
    assert_eq!(generation, 1);

    let (dek, generation) =
        unwrap_dek_gen(&recovery_kek(CERO).unwrap(), &unhex(W3_REC_G1), VAULT_A, 1).unwrap();
    assert_eq!(&dek[..], &unhex(DEK)[..]);
    assert_eq!(generation, 1);

    let (dek, generation) = unwrap_dek_gen(&kek_pwd(), &unhex(W3_PWD_G2), VAULT_A, 1).unwrap();
    assert_eq!(&dek[..], &unhex(DEK_NUEVA)[..]);
    assert_eq!(generation, 2);

    let (dek, generation) =
        unwrap_dek_gen(&kek_pwd(), &unhex(W3_PWD_GMAX), VAULT_A, u64::MAX).unwrap();
    assert_eq!(&dek[..], &unhex(DEK)[..]);
    assert_eq!(generation, u64::MAX);

    // Los ocho bytes del encabezado son la generación en big-endian.
    assert_eq!(
        abrir(&unhex(W3_PWD_ORDEN), VAULT_A, 0),
        Ok(0x0102_0304_0506_0708)
    );
    assert_eq!(abrir(&unhex(W3_PWD_G1_B), VAULT_B, 0), Ok(1));
}

#[test]
fn kat_un_sobre_autentico_de_una_generacion_anterior_es_retroceso() {
    // El ataque que cierra v3: tras rotar (generación 2), el servidor devuelve el sobre de la
    // generación 1. Es auténtico (abre sin memoria), pero el cliente que ya vio la 2 lo rechaza.
    assert_eq!(abrir(&unhex(W3_PWD_G1), VAULT_A, 0), Ok(1));
    assert_eq!(abrir(&unhex(W3_PWD_G1), VAULT_A, 1), Ok(1));
    assert_eq!(abrir(&unhex(W3_PWD_G1), VAULT_A, 2).map(|_| ()), RETROCESO);
    assert_eq!(
        abrir(&unhex(W3_PWD_G1), VAULT_A, u64::MAX).map(|_| ()),
        RETROCESO
    );
    assert_eq!(
        unwrap_dek_gen(&recovery_kek(CERO).unwrap(), &unhex(W3_REC_G1), VAULT_A, 2).map(|_| ()),
        RETROCESO
    );
    assert_eq!(abrir(&unhex(W3_PWD_G2), VAULT_A, 3).map(|_| ()), RETROCESO);
    assert_eq!(abrir(&unhex(W3_PWD_GMAX), VAULT_A, u64::MAX), Ok(u64::MAX));
    assert_eq!(
        abrir(&unhex(W3_PWD_ORDEN), VAULT_A, 0x0102_0304_0506_0709).map(|_| ()),
        RETROCESO
    );
}

#[test]
fn el_retroceso_solo_se_declara_sobre_un_sobre_autentico() {
    // Con clave equivocada, otra bóveda o datos alterados el error es de autenticación aunque la
    // generación del encabezado sea menor que la vista: `StaleGeneration` nunca sale de un sobre
    // que no se pudo autenticar.
    let otra_kek = recovery_kek(CERO).unwrap();
    assert_eq!(
        unwrap_dek_gen(&otra_kek, &unhex(W3_PWD_G1), VAULT_A, 2).map(|_| ()),
        FALLA
    );
    assert_eq!(abrir(&unhex(W3_PWD_G1), VAULT_B, 2).map(|_| ()), FALLA);
    let mut roto = unhex(W3_PWD_G1);
    roto[69] ^= 1;
    assert_eq!(abrir(&roto, VAULT_A, 2).map(|_| ()), FALLA);
    // Id inválido y formato inválido también van antes que la generación.
    assert_eq!(
        abrir(&unhex(W3_PWD_G1), "", 2).map(|_| ()),
        Err(CryptoError::InvalidContext)
    );
    assert_eq!(
        abrir(&unhex(W3_PWD_G1)[..69], VAULT_A, 2).map(|_| ()),
        Err(CryptoError::InvalidEnvelope)
    );
}

#[test]
fn kat_la_generacion_alterada_no_abre() {
    // «Subir» un sobre viejo para que pase la comparación, o bajar uno nuevo: la generación va en
    // la AAD, así que cualquier cambio del encabezado rompe la autenticación.
    let viejo = unhex(W3_PWD_G1);
    for generation in [0u64, 2, 7, u64::MAX] {
        let mut alterado = viejo.clone();
        alterado[1..9].copy_from_slice(&generation.to_be_bytes());
        assert_eq!(
            abrir(&alterado, VAULT_A, 0).map(|_| ()),
            FALLA,
            "{generation}"
        );
        assert_eq!(
            abrir(&alterado, VAULT_A, 2).map(|_| ()),
            FALLA,
            "{generation}"
        );
    }
    let mut nuevo_bajado = unhex(W3_PWD_G2);
    nuevo_bajado[1..9].copy_from_slice(&1u64.to_be_bytes());
    assert_eq!(abrir(&nuevo_bajado, VAULT_A, 0).map(|_| ()), FALLA);
    // El cuerpo de la generación 1 con el encabezado de la 2, y al revés.
    let mut mezcla = unhex(W3_PWD_G2)[..9].to_vec();
    mezcla.extend_from_slice(&viejo[9..]);
    assert_eq!(abrir(&mezcla, VAULT_A, 0).map(|_| ()), FALLA);
}

#[test]
fn kat_el_sobre_de_otra_boveda_o_de_otra_kek_no_abre() {
    assert_eq!(abrir(&unhex(W3_PWD_G1_B), VAULT_A, 0).map(|_| ()), FALLA);
    assert_eq!(abrir(&unhex(W3_PWD_G1), VAULT_B, 0).map(|_| ()), FALLA);
    assert_eq!(
        unwrap_dek_gen(&recovery_kek(CERO).unwrap(), &unhex(W3_PWD_G1), VAULT_A, 0).map(|_| ()),
        FALLA
    );
    assert_eq!(abrir(&unhex(W3_REC_G1), VAULT_A, 0).map(|_| ()), FALLA);
}

#[test]
fn kat_la_aad_es_etiqueta_separador_generacion_e_id_y_nada_mas() {
    for (nombre, sobre) in [
        ("AAD del formato 0x02", W3_NEG_AAD_V2),
        ("sin AAD", W3_NEG_SIN_AAD),
        ("sin generación", W3_NEG_SIN_GENERACION),
        ("sin id", W3_NEG_SIN_ID),
        ("id antes que la generación", W3_NEG_ID_ANTES),
        ("generación little-endian", W3_NEG_LITTLE_ENDIAN),
        ("sin separador", W3_NEG_SIN_SEPARADOR),
        ("etiqueta v2", W3_NEG_ETIQUETA_V2),
    ] {
        assert_eq!(
            abrir(&unhex(sobre), VAULT_A, 0).map(|_| ()),
            FALLA,
            "{nombre}"
        );
    }
}

#[test]
fn la_generacion_cero_esta_reservada() {
    let kek = kek_pwd();
    let dek = generate_dek().unwrap();
    // No se puede envolver con la generación 0 («nunca vi ninguna»).
    assert_eq!(
        wrap_dek_gen(&kek, &dek, VAULT_A, 0).map(|_| ()),
        Err(CryptoError::InvalidParams)
    );
    // Un sobre auténtico de generación 0, sellado por otra implementación, se rechaza por formato.
    assert_eq!(
        abrir(&unhex(W3_PWD_G0), VAULT_A, 0).map(|_| ()),
        Err(CryptoError::InvalidEnvelope)
    );
    // Pero solo si es auténtico: con otra bóveda sigue siendo un fallo de autenticación.
    assert_eq!(abrir(&unhex(W3_PWD_G0), VAULT_B, 0).map(|_| ()), FALLA);
    // El id inválido se informa antes que la generación inválida.
    assert_eq!(
        wrap_dek_gen(&kek, &dek, "", 0).map(|_| ()),
        Err(CryptoError::InvalidContext)
    );
}

#[test]
fn las_versiones_no_se_cruzan_ni_se_degradan() {
    let kek = kek_pwd();
    let w2 = unhex(W2_PWD);
    let w3 = unhex(W3_PWD_G1);
    // Cada ruta lee solo su versión: devolver el sobre 0x02 anterior a la migración no pasa.
    assert_eq!(
        abrir(&w2, VAULT_A, 0).map(|_| ()),
        Err(CryptoError::UnsupportedVersion(2))
    );
    assert_eq!(
        unwrap_dek_for(&kek, &w3, VAULT_A).map(|_| ()),
        Err(CryptoError::UnsupportedVersion(3))
    );
    assert_eq!(
        unwrap_dek(&kek, &w3).map(|_| ()),
        Err(CryptoError::UnsupportedVersion(3))
    );
    assert_eq!(
        upgrade_wrapped(&kek, &w3, VAULT_A).map(|_| ()),
        Err(CryptoError::UnsupportedVersion(3))
    );
    // Cambiar solo el byte de versión deja un largo que la otra ruta no acepta.
    let mut v3_como_v2 = w3.clone();
    v3_como_v2[0] = 0x02;
    assert_eq!(
        unwrap_dek_for(&kek, &v3_como_v2, VAULT_A).map(|_| ()),
        Err(CryptoError::InvalidEnvelope)
    );
    let mut v2_como_v3 = w2.clone();
    v2_como_v3[0] = 0x03;
    assert_eq!(
        abrir(&v2_como_v3, VAULT_A, 0).map(|_| ()),
        Err(CryptoError::InvalidEnvelope)
    );
    // Reescribir el encabezado completo tampoco convierte un formato en el otro: la AAD difiere.
    let mut recortado = vec![0x02];
    recortado.extend_from_slice(&w3[9..]);
    assert_eq!(recortado.len(), WRAPPED_DEK_LEN);
    assert_eq!(unwrap_dek_for(&kek, &recortado, VAULT_A).map(|_| ()), FALLA);
    for generation in [1u64, 2, u64::MAX] {
        let mut estirado = vec![0x03];
        estirado.extend_from_slice(&generation.to_be_bytes());
        estirado.extend_from_slice(&w2[1..]);
        assert_eq!(estirado.len(), WRAPPED_DEK_GEN_LEN);
        assert_eq!(
            abrir(&estirado, VAULT_A, 0).map(|_| ()),
            FALLA,
            "{generation}"
        );
    }
    assert_eq!(WRAP_VERSION_V2, 0x02);
    assert_eq!(WRAP_VERSION_V3, 0x03);
    assert_eq!(WRAPPED_DEK_LEN, 62);
    assert_eq!(WRAPPED_DEK_GEN_LEN, 70);
}

#[test]
fn ida_y_vuelta_v3() {
    let kek = kek_pwd();
    let dek = generate_dek().unwrap();
    for generation in [1u64, 2, 255, 256, 1 << 32, 1 << 63, u64::MAX] {
        let a = wrap_dek_gen(&kek, &dek, VAULT_A, generation).unwrap();
        let b = wrap_dek_gen(&kek, &dek, VAULT_A, generation).unwrap();
        assert_ne!(a, b, "nonce nuevo en cada envoltura");
        assert_eq!(a.len(), WRAPPED_DEK_GEN_LEN);
        assert_eq!(a[0], WRAP_VERSION_V3);
        assert_eq!(&a[1..9], &generation.to_be_bytes()[..]);
        let (abierta, leida) = unwrap_dek_gen(&kek, &a, VAULT_A, generation).unwrap();
        assert_eq!(&abierta[..], &dek[..]);
        assert_eq!(leida, generation);
        assert_eq!(abrir(&a, VAULT_A, 0), Ok(generation));
        assert_eq!(abrir(&a, VAULT_B, 0).map(|_| ()), FALLA);
        if generation < u64::MAX {
            assert_eq!(
                abrir(&a, VAULT_A, generation + 1).map(|_| ()),
                RETROCESO,
                "{generation}"
            );
        }
    }
}

#[test]
fn rechaza_manipulacion_y_formatos_v3() {
    let w = unhex(W3_PWD_G1);
    for i in 0..w.len() {
        let mut roto = w.clone();
        roto[i] ^= 0x01;
        let esperado = match i {
            // 0x03 ^ 1 = 0x02: versión de bóveda ajena a esta ruta.
            0 => Err(CryptoError::UnsupportedVersion(2)),
            // Byte de versión del sobre AEAD.
            9 => Err(CryptoError::UnsupportedVersion(0)),
            // Generación (1..=8), nonce, DEK cifrada y etiqueta.
            _ => FALLA,
        };
        assert_eq!(abrir(&roto, VAULT_A, 0).map(|_| ()), esperado, "byte {i}");
        // Ningún byte alterado se confunde con un retroceso.
        assert_eq!(abrir(&roto, VAULT_A, 2).map(|_| ()), esperado, "byte {i}");
    }
    assert_eq!(
        abrir(&[], VAULT_A, 0).map(|_| ()),
        Err(CryptoError::InvalidEnvelope)
    );
    assert_eq!(
        abrir(&w[..69], VAULT_A, 0).map(|_| ()),
        Err(CryptoError::InvalidEnvelope)
    );
    assert_eq!(
        abrir(&w[..62], VAULT_A, 0).map(|_| ()),
        Err(CryptoError::InvalidEnvelope)
    );
    let mut largo = w.clone();
    largo.push(0);
    assert_eq!(
        abrir(&largo, VAULT_A, 0).map(|_| ()),
        Err(CryptoError::InvalidEnvelope)
    );
}

#[test]
fn identificadores_de_boveda_invalidos_v3() {
    let kek = kek_pwd();
    let dek = generate_dek().unwrap();
    let largo = "a".repeat(129);
    let invalido = Err(CryptoError::InvalidContext);
    for id in [
        "",
        " ",
        "con espacio",
        "a\0b",
        "salto\n",
        "bóveda",
        largo.as_str(),
    ] {
        assert_eq!(
            wrap_dek_gen(&kek, &dek, id, 1).map(|_| ()),
            invalido,
            "{id:?}"
        );
        assert_eq!(
            abrir(&unhex(W3_PWD_G1), id, 0).map(|_| ()),
            invalido,
            "{id:?}"
        );
    }
    // El id inválido se rechaza antes de mirar el sobre.
    assert_eq!(abrir(&[], "", 0).map(|_| ()), invalido);
    let maximo = "a".repeat(128);
    let w = wrap_dek_gen(&kek, &dek, &maximo, 1).unwrap();
    assert_eq!(abrir(&w, &maximo, 1), Ok(1));
}

#[test]
fn migracion_desde_v2_y_rotacion_con_deteccion_de_retroceso() {
    // Lo que hace el consumidor, de punta a punta, con la memoria `seen` del lado del cliente.
    let kek = kek_pwd();
    let mut seen = 0u64; // cliente que todavía no vio ninguna generación

    // 1. Migración explícita desde 0x02: se abre por la ruta `_for` y se envuelve con la primera
    //    generación.
    let dek_vieja = unwrap_dek_for(&kek, &unhex(W2_PWD), VAULT_A).unwrap();
    let primera = next_generation(seen).unwrap();
    assert_eq!(primera, 1);
    let sobre_1 = wrap_dek_gen(&kek, &dek_vieja, VAULT_A, primera).unwrap();
    let (abierta, generation) = unwrap_dek_gen(&kek, &sobre_1, VAULT_A, seen).unwrap();
    assert_eq!(&abierta[..], &dek_vieja[..]);
    seen = generation;
    let registro_viejo = unhex(RECORD_A);
    assert_eq!(
        &open_record(&abierta, A, &registro_viejo).unwrap()[..],
        CLARO
    );

    // 2. Rotación: DEK nueva, generación siguiente, registros pasados a la DEK nueva.
    let dek_nueva = generate_dek().unwrap();
    let segunda = next_generation(seen).unwrap();
    let sobre_2 = wrap_dek_gen(&kek, &dek_nueva, VAULT_A, segunda).unwrap();
    let registro_nuevo = rotate_record(&dek_vieja, &dek_nueva, A, &registro_viejo).unwrap();
    let (abierta, generation) = unwrap_dek_gen(&kek, &sobre_2, VAULT_A, seen).unwrap();
    assert_eq!(generation, 2);
    seen = generation;
    assert_eq!(
        &open_record(&abierta, A, &registro_nuevo).unwrap()[..],
        CLARO
    );

    // 3. Retroceso completo y coherente: el servidor (o un respaldo viejo) devuelve el sobre y el
    //    registro anteriores a la rotación. El cliente que recuerda `seen = 2` lo detecta.
    assert_eq!(
        unwrap_dek_gen(&kek, &sobre_1, VAULT_A, seen).map(|_| ()),
        RETROCESO
    );
    assert_eq!(check_generation(seen, primera), RETROCESO);
    // Tampoco pasa el sobre 0x02 de antes de la migración.
    assert_eq!(
        unwrap_dek_gen(&kek, &unhex(W2_PWD), VAULT_A, seen).map(|_| ()),
        Err(CryptoError::UnsupportedVersion(2))
    );

    // 4. Lo que NO se detecta: un cliente nuevo, sin memoria, acepta el estado viejo completo.
    let (sin_memoria, generation) = unwrap_dek_gen(&kek, &sobre_1, VAULT_A, 0).unwrap();
    assert_eq!(generation, 1);
    assert_eq!(
        &open_record(&sin_memoria, A, &registro_viejo).unwrap()[..],
        CLARO
    );

    // 5. Estados mezclados: sobre nuevo con registro viejo ya fallaba por autenticación.
    assert_eq!(open_record(&abierta, A, &registro_viejo).map(|_| ()), FALLA);
    // Y con los vectores fijos: el sobre de la generación 2 abre el registro rotado, no el viejo.
    let (kat_nueva, _) = unwrap_dek_gen(&kek, &unhex(W3_PWD_G2), VAULT_A, 0).unwrap();
    assert_eq!(
        &open_record(&kat_nueva, A, &unhex(RECORD_A_NUEVA)).unwrap()[..],
        CLARO
    );
    assert_eq!(
        open_record(&kat_nueva, A, &unhex(RECORD_A)).map(|_| ()),
        FALLA
    );
    // El sobre 0x02 sigue leyéndose por su propia ruta (la migración no lo invalida por sí sola).
    assert_eq!(wrap_dek_for(&kek, &dek_vieja, VAULT_A).unwrap().len(), 62);
}
```

Verificación:
- Rojo: `bash $S/verificar.sh v6-vault-generacion 2 --rojo 'cd core-rs && cargo test -p hefesto-crypto --locked --test vault_dek_gen'`
  - Rojo esperado: no compila, `error[E0432]: unresolved imports` de `unwrap_dek_gen`, `wrap_dek_gen`, `WRAPPED_DEK_GEN_LEN`, `WRAP_VERSION_V3`.
- Verde: `bash $S/verificar.sh v6-vault-generacion 2 'cd core-rs && cargo fmt --all -- --check && cargo clippy --workspace --all-targets --locked -- -D warnings && cargo test -p hefesto-crypto --locked'`
- Salida esperada: sin diferencias de formato; clippy sin advertencias; al menos 12 passed en `vault_dek_gen`; `vault_dek` (6), `vault_dek_v2` (9), `vault_rotate` (5) y `vault_record` (6) siguen en verde sin haberse tocado; 0 failed.

Criterios de aceptación: los 12 tests pasan sin tocar vectores; la AAD es exactamente etiqueta, separador, generación big-endian e id (lo prueban los ocho sobres negativos calculados fuera de Rust); `StaleGeneration` solo sale de un sobre autenticado (lo prueban `el_retroceso_solo_se_declara_sobre_un_sobre_autentico` y el recorrido byte a byte con `seen = 2`); ninguna función nueva recibe un nonce ni guarda estado.

## Tarea 3

**README del crate: qué garantiza la generación y qué no.**

Archivos:
- `core-rs/crates/hefesto-crypto/README.md` (ampliar; no se quita ninguna cadena que exijan los dos tests existentes).
- `core-rs/crates/hefesto-crypto/tests/readme.rs` (**autorizado: agregar** el test de abajo al final; los dos tests existentes no se tocan).

Test que se **agrega al final** de `core-rs/crates/hefesto-crypto/tests/readme.rs`:

```rust
#[test]
fn el_readme_documenta_la_generacion_que_detecta_y_que_no() {
    for imprescindible in [
        "hefesto/vault/dek/v3",
        "0x03",
        "wrap_dek_gen",
        "unwrap_dek_gen",
        "check_generation",
        "next_generation",
        "StaleGeneration",
        "WRAPPED_DEK_GEN_LEN",
        "big-endian",
        "retroceso",
        "`seen`",
        "sin memoria",
        "ancla externa",
        "no la guarda el servidor",
        "cada dispositivo",
        "después de autenticar",
    ] {
        assert!(
            README.contains(imprescindible),
            "falta en el README: {imprescindible}"
        );
    }
    // El límite que cerró este formato ya no se describe como abierto.
    assert!(!README.contains("La AAD no lleva contador de generación"));
}
```

README del crate: contenido obligatorio, en prosa propia y en español (el texto del prototipo sirve de referencia). Las cadenas que exige el test son literales y distinguen mayúsculas: tienen que aparecer así al menos una vez.
1. Tabla de «Bóveda» (`README.md:19-25`): una fila nueva para el sobre ligado a una bóveda y a una generación, con la etiqueta `hefesto/vault/dek/v3`. Las filas `v1` y `v2` se quedan.
2. La frase de `README.md:31` «La AAD no lleva contador de generación, así que un servidor puede devolver el sobre y los registros anteriores a una rotación sin que el cliente lo detecte» **se reemplaza**: el sobre `0x02` no lleva generación y con él ese retroceso no se detecta; para detectarlo está el sobre `0x03`. La frase literal vieja no puede quedar (el test lo comprueba). «no revoca» se conserva.
3. Sección nueva sobre la generación:
   - el problema (retroceso de estado tras una rotación: servidor malicioso o respaldo viejo);
   - el formato: `WRAPPED_DEK_GEN_LEN` = 70 bytes (`0x03`, generación en 8 bytes big-endian, `0x01` de AEAD, nonce de 12, DEK cifrada de 32, etiqueta de 16) y la AAD exacta (etiqueta, `0x00`, generación en 8 bytes big-endian, identificador);
   - la generación: `u64` de 1 a `u64::MAX`, el 0 reservado para «nunca vi ninguna»;
   - `wrap_dek_gen` y `unwrap_dek_gen` con `seen`; `StaleGeneration` solo para un sobre auténtico de generación menor; la comparación se hace **después de autenticar** (un sobre alterado da `AuthenticationFailed`, nunca `StaleGeneration`); un sobre auténtico de generación 0 da `InvalidEnvelope`;
   - `check_generation` y `next_generation` (no da la vuelta: `InvalidParams` en `u64::MAX`);
   - uso: en una rotación, **todos** los sobres de la DEK nueva (contraseña y frase) llevan `next_generation(seen)`; un cambio de contraseña sin rotación conserva la generación; tras cada apertura correcta el cliente guarda la generación devuelta como su nuevo `seen`; migración desde `0x02` con `unwrap_dek_for` + `wrap_dek_gen`, recordando que la bóveda migró para no volver a aceptar `0x02`.
4. **Qué garantiza y qué no** (con estas ideas, todas):
   - garantiza la detección **solo si** el cliente recuerda `seen`;
   - el crate no guarda nada: `seen` vive en el cliente y **no la guarda el servidor** al que se quiere vigilar;
   - un cliente **sin memoria** (instalación nueva, otro navegador, almacenamiento borrado) no puede detectar un retroceso: eso exige un **ancla externa** al servidor, fuera de este crate;
   - la memoria es por cliente: **cada dispositivo** detecta solo lo que él mismo vio;
   - la generación liga el sobre, no los registros: dentro de una misma generación el servidor puede devolver una versión anterior de un registro u omitir registros;
   - no revoca nada de lo ya filtrado.

Verificación:
- Rojo: `bash $S/verificar.sh v6-vault-generacion 3 --rojo 'cd core-rs && cargo test -p hefesto-crypto --locked --test readme'`
  - Rojo esperado: compila; falla `el_readme_documenta_la_generacion_que_detecta_y_que_no` con `falta en el README: hefesto/vault/dek/v3`; los otros 2 pasan.
- Verde: `bash $S/verificar.sh v6-vault-generacion 3 'cd core-rs && cargo fmt --all -- --check && cargo clippy --workspace --all-targets --locked -- -D warnings && cargo test --workspace --locked'`
- Salida esperada: sin diferencias de formato; clippy sin advertencias; al menos 3 passed en `readme`; al menos 137 passed en el workspace; 0 failed.

Criterios de aceptación: el README cubre los cuatro puntos completos (no solo las cadenas del test) y no promete más de lo que el formato da; los dos tests existentes de `readme.rs` siguen en verde sin haberse tocado; `Cargo.lock` sin cambios.

## Tarea 4

**Bindings Wasm: aceptar la generación al envolver y exponerla al abrir, sin que ninguna clave cruce a JS.**

Archivos:
- `core-rs/crates/hefesto-wasm-bindings/src/crypto.rs` (agregar el campo, el auxiliar privado, cuatro métodos y un getter; los métodos existentes solo cambian en el literal del manejador).
- `core-rs/npm/core-wasm/test/boveda-gen.test.mjs` (nuevo).
- `core-rs/npm/core-wasm/test/contrato.test.mjs` (**autorizado: cambiar** solo lo indicado abajo).
- `core-rs/npm/core-wasm/test/readme.test.mjs` (**autorizado: agregar** el test de abajo al final).
- `core-rs/npm/core-wasm/README.md` (ampliar).

Contrato exacto (`crypto.rs`; nombres de parámetros exactos, porque llegan al `.d.ts`):

```rust
// El manejador gana un campo privado. Los cinco constructores existentes
// (`:59`, `:80`, `:102`, `:113`, `:125`) pasan a `Ok(Vault { dek, generation: 0 })`.
pub struct Vault {
    dek: Zeroizing<[u8; 32]>,
    generation: u64,
}

// Auxiliar privado, mismo patrón que `amount` en chile.rs:56-57.
/// `bigint` de JS → generación `u64`, sin truncar: lo que no es `bigint`, es negativo o no cabe
/// en 64 bits sin signo es `invalid_params`.
fn generation_of(value: js_sys::BigInt) -> Result<u64, JsError>;
// = u64::try_from(JsValue::from(value)).map_err(|_| crypto_error(CryptoError::InvalidParams))

// Dentro de `#[wasm_bindgen] impl Vault`:
#[allow(clippy::too_many_arguments)]
#[wasm_bindgen(js_name = unlockWithPasswordGen)]
pub fn unlock_with_password_gen(
    #[wasm_bindgen(unchecked_param_type = "Uint8Array")] password: Vec<u8>,
    #[wasm_bindgen(unchecked_param_type = "Uint8Array")] salt: &[u8],
    memory_kib: u32,
    iterations: u32,
    parallelism: u32,
    #[wasm_bindgen(unchecked_param_type = "Uint8Array")] wrapped: &[u8],
    vault_id: &str,
    seen: js_sys::BigInt,
) -> Result<Vault, JsError>;

#[wasm_bindgen(js_name = unlockWithPhraseGen)]
pub fn unlock_with_phrase_gen(
    phrase: String,
    #[wasm_bindgen(unchecked_param_type = "Uint8Array")] wrapped: &[u8],
    vault_id: &str,
    seen: js_sys::BigInt,
) -> Result<Vault, JsError>;

#[allow(clippy::too_many_arguments)]
#[wasm_bindgen(js_name = wrapWithPasswordGen)]
pub fn wrap_with_password_gen(
    &self,
    #[wasm_bindgen(unchecked_param_type = "Uint8Array")] password: Vec<u8>,
    #[wasm_bindgen(unchecked_param_type = "Uint8Array")] salt: &[u8],
    memory_kib: u32,
    iterations: u32,
    parallelism: u32,
    vault_id: &str,
    generation: js_sys::BigInt,
) -> Result<Vec<u8>, JsError>;

#[wasm_bindgen(js_name = wrapWithPhraseGen)]
pub fn wrap_with_phrase_gen(&self, phrase: String, vault_id: &str, generation: js_sys::BigInt) -> Result<Vec<u8>, JsError>;

/// Generación autenticada del sobre con que se abrió este manejador; `0n` si se creó con
/// `create` o se abrió con un método sin generación.
#[wasm_bindgen(getter)]
pub fn generation(&self) -> u64;
```

Reglas:
- Son los métodos `…For` (`crypto.rs:83-183`) con `vault::unwrap_dek_gen` / `vault::wrap_dek_gen`: contraseña y frase en `Zeroizing`, sal por `salt16`, errores por `crypto_error`. Los métodos `unlock…Gen` guardan en el manejador la generación que devuelve `unwrap_dek_gen`.
- `seen` y `generation` se convierten con `generation_of` **antes** de derivar la clave (antes de Argon2id), y después de envolver la contraseña o la frase en `Zeroizing`.
- `#[allow(clippy::too_many_arguments)]` va **solo** en `unlock_with_password_gen` y `wrap_with_password_gen` (Diagnóstico 8). Ningún otro `#[allow]`.
- Tipos TS resultantes (los comprueba `contrato.test.mjs`): `seen: bigint`, `generation: bigint`, `readonly generation: bigint`.
- No se exportan `checkGeneration`, `nextGeneration` ni ningún método de migración (Decisiones 11). Los métodos existentes siguen leyendo y escribiendo su formato.
- Los doc-comments de los ítems nuevos no contienen `dek`, `kek` ni `nonce` en ninguna capitalización (hablan de «clave de datos», «sobre», «bóveda», «generación»).

Test completo (`core-rs/npm/core-wasm/test/boveda-gen.test.mjs`):

```js
import test from 'node:test';
import assert from 'node:assert/strict';
import { core, codigo, hex, texto, utf8 } from './cargar.mjs';

const { Vault, generateSalt, recoveryGenerate } = core;

const SMALL = [19456, 2, 1];
const SALT = Uint8Array.from({ length: 16 }, (_, i) => i + 1);
const CERO = `${'abandon '.repeat(23)}art`;
const VAULT_A = 'vault:8f14e45f-ceea-467f-a9d1-2b5c3e7d9a10';
const VAULT_B = 'vault:8f14e45f-ceea-467f-a9d1-2b5c3e7d9a11';
const U64_MAX = 2n ** 64n - 1n;
// Sobre 0x02 de referencia (el de boveda-v2.test.mjs), para VAULT_A.
const W2_PWD = hex('0201303132333435363738393a3b3999e1ce04dbf4d877ae6a0936c3285aaadde84add63a464be2fae5cafed58c7f81df025e6b9b1c3d21946084c7afbf3');
// Sobres 0x03 (70 bytes), calculados fuera de Rust con vectores.py.
const W3_PWD_G1 = hex('03000000000000000101606162636465666768696a6b2305b194f2edb1cf274b620aefa5ead3bc644b4001fb6a772db4180918db33c153690653deb8c3b0c51c6f50a9d635c4');
const W3_REC_G1 = hex('030000000000000001016c6d6e6f7071727374757677c687ae0349befeab0f0b440cf79eb4a97b80dac66b6f9d8bc5128226e700abeae516f2eb69b0b020134681eb4bf94f25');
// Generación 2: el sobre posterior a una rotación (envuelve la clave de RECORD_A_NUEVA).
const W3_PWD_G2 = hex('0300000000000000020178797a7b7c7d7e7f80818283b6b50d700171aa5d78cf04d1d485d3119ab5f1b7270878ff14803ef9f6b14f6f32594588594cd2dc47007b10e395268d');
const W3_PWD_GMAX = hex('03ffffffffffffffff018485868788898a8b8c8d8e8fc4027ff71c21531da67f2471ebf2c89eb3aff3af89a38f47d15f41a2f65a0d38380e61f5fafb3695f0ad2616674fa7f7');
const W3_PWD_ORDEN = hex('03010203040506070801909192939495969798999a9b3b8525da25f92bab84bb5eb9fbfac1284cdeab00965a5c6ded8b5d9cd191a9b39ce1b5c6e512ff93886d687260984428');
const W3_PWD_G1_B = hex('03000000000000000101606162636465666768696a6b2305b194f2edb1cf274b620aefa5ead3bc644b4001fb6a772db4180918db33c15b87462db88dc99d2f73fec66829671a');
const W3_NEG_AAD_V2 = hex('03000000000000000101606162636465666768696a6b2305b194f2edb1cf274b620aefa5ead3bc644b4001fb6a772db4180918db33c113e2a5fcfdeae294d23b0388e1f03fd6');
const W3_NEG_SIN_GENERACION = hex('03000000000000000101606162636465666768696a6b2305b194f2edb1cf274b620aefa5ead3bc644b4001fb6a772db4180918db33c1d33f3946cca0b7c629a82a7f96f690ad');
const W3_NEG_LITTLE_ENDIAN = hex('03000000000000000101606162636465666768696a6b2305b194f2edb1cf274b620aefa5ead3bc644b4001fb6a772db4180918db33c1bbe081e1f64310c8bfd90319552b2672');
// Sobre auténtico con generación 0, sellado fuera de Rust.
const W3_PWD_G0 = hex('03000000000000000001606162636465666768696a6b2305b194f2edb1cf274b620aefa5ead3bc644b4001fb6a772db4180918db33c1510b47bd8808a0542eda332ee266a955');
const A = 'activity:2026-11-13';
const CLARO = '{"pasos":1234}';
const RECORD_A = hex('010118191a1b1c1d1e1f202122237bcfee7f68660d0175b4b4c1ead3144049813500937569a717a1ff6ed72b');
const RECORD_A_NUEVA = hex('010148494a4b4c4d4e4f5051525357e09050255c9700c362d30a59cb0cf2e62100173f5c39735c2b05a50cc8');

const abrirGen = (wrapped, seen = 0n, vaultId = VAULT_A, clave = 'password') =>
    Vault.unlockWithPasswordGen(utf8(clave), SALT, ...SMALL, wrapped, vaultId, seen);
/** Abre, lee la generación y libera el manejador. */
const generacionDe = (wrapped, seen = 0n, vaultId = VAULT_A) => {
    const v = abrirGen(wrapped, seen, vaultId);
    try {
        return v.generation;
    } finally {
        v.free();
    }
};
const conGeneracion = (sobre, generacion) => {
    const copia = sobre.slice();
    new DataView(copia.buffer).setBigUint64(1, generacion);
    return copia;
};

test('KAT v3: el sobre abre por contraseña y por frase y expone su generación', () => {
    const porClave = abrirGen(W3_PWD_G1);
    const porFrase = Vault.unlockWithPhraseGen(CERO, W3_REC_G1, VAULT_A, 1n);
    const rotada = abrirGen(W3_PWD_G2, 1n);
    try {
        assert.equal(typeof porClave.generation, 'bigint');
        assert.equal(porClave.generation, 1n);
        assert.equal(porFrase.generation, 1n);
        assert.equal(texto(porClave.openRecord(A, RECORD_A)), CLARO);
        assert.equal(texto(porFrase.openRecord(A, RECORD_A)), CLARO);
        assert.equal(rotada.generation, 2n);
        assert.equal(texto(rotada.openRecord(A, RECORD_A_NUEVA)), CLARO);
        assert.equal(codigo(() => rotada.openRecord(A, RECORD_A)), 'authentication_failed');
    } finally {
        porClave.free();
        porFrase.free();
        rotada.free();
    }
    // 64 bits sin signo y en big-endian: ni negativo ni truncado a 53 bits.
    assert.equal(generacionDe(W3_PWD_GMAX, U64_MAX), 18446744073709551615n);
    assert.equal(generacionDe(W3_PWD_ORDEN), 0x0102030405060708n);
    assert.equal(generacionDe(W3_PWD_G1_B, 0n, VAULT_B), 1n);
});

test('retroceso: un sobre auténtico de una generación anterior a la vista da stale_generation', () => {
    assert.equal(generacionDe(W3_PWD_G1, 0n), 1n);
    assert.equal(generacionDe(W3_PWD_G1, 1n), 1n);
    assert.equal(codigo(() => abrirGen(W3_PWD_G1, 2n)), 'stale_generation');
    assert.equal(codigo(() => abrirGen(W3_PWD_G1, U64_MAX)), 'stale_generation');
    assert.equal(codigo(() => Vault.unlockWithPhraseGen(CERO, W3_REC_G1, VAULT_A, 2n)), 'stale_generation');
    assert.equal(codigo(() => abrirGen(W3_PWD_G2, 3n)), 'stale_generation');
    assert.equal(codigo(() => abrirGen(W3_PWD_ORDEN, 0x0102030405060709n)), 'stale_generation');
    // En el borde superior: la generación máxima no es retroceso frente a sí misma ni a la anterior.
    assert.equal(generacionDe(W3_PWD_GMAX, U64_MAX - 1n), U64_MAX);
    assert.equal(generacionDe(W3_PWD_GMAX, U64_MAX), U64_MAX);
});

test('el retroceso solo se declara sobre un sobre auténtico', () => {
    assert.equal(codigo(() => abrirGen(W3_PWD_G1, 2n, VAULT_A, 'Password')), 'authentication_failed');
    assert.equal(codigo(() => abrirGen(W3_PWD_G1, 2n, VAULT_B)), 'authentication_failed');
    assert.equal(codigo(() => abrirGen(W3_PWD_G1_B, 2n)), 'authentication_failed');
    assert.equal(codigo(() => abrirGen(W3_REC_G1, 2n)), 'authentication_failed');
    assert.equal(codigo(() => Vault.unlockWithPhraseGen(CERO, W3_PWD_G1, VAULT_A, 2n)), 'authentication_failed');
    // «Subir» la generación de un sobre viejo, o bajar la de uno nuevo, rompe la autenticación.
    for (const g of [0n, 2n, 7n, U64_MAX]) {
        assert.equal(codigo(() => abrirGen(conGeneracion(W3_PWD_G1, g), 0n)), 'authentication_failed', `${g}`);
        assert.equal(codigo(() => abrirGen(conGeneracion(W3_PWD_G1, g), 2n)), 'authentication_failed', `${g}`);
    }
    assert.equal(codigo(() => abrirGen(conGeneracion(W3_PWD_G2, 1n))), 'authentication_failed');
    for (const sobre of [W3_NEG_AAD_V2, W3_NEG_SIN_GENERACION, W3_NEG_LITTLE_ENDIAN]) {
        assert.equal(codigo(() => abrirGen(sobre)), 'authentication_failed');
    }
});

test('manipulación byte a byte y formatos del sobre v3', () => {
    for (let i = 0; i < W3_PWD_G1.length; i++) {
        const roto = W3_PWD_G1.slice();
        roto[i] ^= 0x01;
        const esperado = i === 0 || i === 9 ? 'unsupported_version' : 'authentication_failed';
        assert.equal(codigo(() => abrirGen(roto, 2n)), esperado, `sobre v3, byte ${i}`);
    }
    assert.equal(W3_PWD_G1.length, 70);
    assert.equal(codigo(() => abrirGen(new Uint8Array())), 'invalid_envelope');
    assert.equal(codigo(() => abrirGen(W3_PWD_G1.slice(0, 69))), 'invalid_envelope');
    assert.equal(codigo(() => abrirGen(Uint8Array.of(...W3_PWD_G1, 0))), 'invalid_envelope');
});

test('generaciones inválidas: cero, negativas, fuera de 64 bits o que no son bigint; nada se trunca', () => {
    const v = abrirGen(W3_PWD_G1);
    try {
        const envolver = (g) => v.wrapWithPasswordGen(utf8('password'), SALT, ...SMALL, VAULT_A, g);
        // 2n**64n truncado sería 0n; 2n**64n + 5n truncado sería 5n.
        for (const g of [0n, -1n, 2n ** 64n, 2n ** 64n + 5n, 2n ** 70n, 1, 1.5, '1', null, undefined]) {
            assert.equal(codigo(() => envolver(g)), 'invalid_params', `wrapWithPasswordGen ${String(g)}`);
            assert.equal(codigo(() => v.wrapWithPhraseGen(CERO, VAULT_A, g)), 'invalid_params', `wrapWithPhraseGen ${String(g)}`);
        }
        // `seen` admite 0n («no recuerdo ninguna»), pero tampoco se trunca: 2n**64n no es 0n.
        for (const seen of [-1n, 2n ** 64n, 2n ** 64n + 1n, 2, '2', null, undefined]) {
            // Llamada directa: el valor por omisión de `abrirGen` taparía el caso `undefined`.
            assert.equal(codigo(() => Vault.unlockWithPasswordGen(utf8('password'), SALT, ...SMALL, W3_PWD_G1, VAULT_A, seen)),
                'invalid_params', `seen ${String(seen)}`);
            assert.equal(codigo(() => Vault.unlockWithPhraseGen(CERO, W3_REC_G1, VAULT_A, seen)), 'invalid_params', `seen ${String(seen)}`);
        }
        const maxima = envolver(U64_MAX);
        assert.equal(generacionDe(maxima, U64_MAX), U64_MAX);
    } finally {
        v.free();
    }
    // Un sobre auténtico de generación 0 se rechaza por formato; con otra bóveda, por autenticación.
    assert.equal(codigo(() => abrirGen(W3_PWD_G0)), 'invalid_envelope');
    assert.equal(codigo(() => abrirGen(W3_PWD_G0, 0n, VAULT_B)), 'authentication_failed');
});

test('las rutas no se cruzan: ni 0x02 ni 0x01 pasan por los métodos Gen, ni 0x03 por los otros', () => {
    assert.equal(codigo(() => abrirGen(W2_PWD)), 'unsupported_version');
    assert.equal(codigo(() => Vault.unlockWithPhraseGen(CERO, W2_PWD, VAULT_A, 0n)), 'unsupported_version');
    assert.equal(codigo(() => Vault.unlockWithPasswordFor(utf8('password'), SALT, ...SMALL, W3_PWD_G1, VAULT_A)), 'unsupported_version');
    assert.equal(codigo(() => Vault.unlockWithPhraseFor(CERO, W3_REC_G1, VAULT_A)), 'unsupported_version');
    assert.equal(codigo(() => Vault.unlockWithPassword(utf8('password'), SALT, ...SMALL, W3_PWD_G1)), 'unsupported_version');
    // Reescribir el encabezado no convierte un formato en el otro.
    const recortado = Uint8Array.of(0x02, ...W3_PWD_G1.slice(9));
    assert.equal(recortado.length, 62);
    assert.equal(codigo(() => Vault.unlockWithPasswordFor(utf8('password'), SALT, ...SMALL, recortado, VAULT_A)), 'authentication_failed');
    const estirado = Uint8Array.of(0x03, 0, 0, 0, 0, 0, 0, 0, 1, ...W2_PWD.slice(1));
    assert.equal(estirado.length, 70);
    assert.equal(codigo(() => abrirGen(estirado)), 'authentication_failed');
    // Los manejadores sin generación la informan como 0n.
    const creada = Vault.create();
    const v2 = Vault.unlockWithPasswordFor(utf8('password'), SALT, ...SMALL, W2_PWD, VAULT_A);
    assert.equal(creada.generation, 0n);
    assert.equal(v2.generation, 0n);
    creada.free();
    v2.free();
});

test('migración desde 0x02, rotación y detección del retroceso con la memoria del cliente', () => {
    const frase = recoveryGenerate();
    const sal = generateSalt();
    let seen = 0n; // lo que este cliente recuerda; vive fuera de Wasm y fuera del servidor

    // 1. Migración: se abre el sobre 0x02 por su ruta y se envuelve con la primera generación.
    const deV2 = Vault.unlockWithPasswordFor(utf8('password'), SALT, ...SMALL, W2_PWD, VAULT_A);
    const sobre1 = deV2.wrapWithPasswordGen(utf8('clave'), sal, ...SMALL, VAULT_A, seen + 1n);
    deV2.free();
    assert.equal(sobre1.length, 70);
    assert.equal(sobre1[0], 0x03);
    const vieja = Vault.unlockWithPasswordGen(utf8('clave'), sal, ...SMALL, sobre1, VAULT_A, seen);
    seen = vieja.generation;
    assert.equal(seen, 1n);
    assert.equal(texto(vieja.openRecord(A, RECORD_A)), CLARO);

    // 2. Rotación: bóveda nueva, generación siguiente para los dos sobres, registros con reseal.
    const nueva = Vault.create();
    const sobre2 = nueva.wrapWithPasswordGen(utf8('clave'), sal, ...SMALL, VAULT_A, vieja.generation + 1n);
    const sobre2Frase = nueva.wrapWithPhraseGen(frase, VAULT_A, vieja.generation + 1n);
    assert.notDeepEqual(nueva.wrapWithPhraseGen(frase, VAULT_A, 2n), sobre2Frase, 'nonce nuevo en cada envoltura');
    const rotado = vieja.reseal(A, RECORD_A, nueva);
    vieja.free();
    nueva.free();
    const actual = Vault.unlockWithPasswordGen(utf8('clave'), sal, ...SMALL, sobre2, VAULT_A, seen);
    seen = actual.generation;
    assert.equal(seen, 2n);
    assert.equal(texto(actual.openRecord(A, rotado)), CLARO);
    const porFrase = Vault.unlockWithPhraseGen(frase, sobre2Frase, VAULT_A, seen);
    assert.equal(porFrase.generation, 2n);
    assert.equal(texto(porFrase.openRecord(A, rotado)), CLARO);
    porFrase.free();

    // 3. Retroceso completo y coherente: vuelven el sobre y el registro anteriores a la rotación.
    const abrirViejo = (recordado) => Vault.unlockWithPasswordGen(utf8('clave'), sal, ...SMALL, sobre1, VAULT_A, recordado);
    assert.equal(codigo(() => abrirViejo(seen)), 'stale_generation');
    assert.equal(codigo(() => abrirGen(W2_PWD, seen)), 'unsupported_version');
    assert.equal(codigo(() => Vault.unlockWithPhraseGen(frase, sobre2Frase, VAULT_A, seen + 1n)), 'stale_generation');

    // 4. Lo que NO se detecta: un cliente sin memoria acepta el estado viejo completo.
    const sinMemoria = abrirViejo(0n);
    assert.equal(sinMemoria.generation, 1n);
    assert.equal(texto(sinMemoria.openRecord(A, RECORD_A)), CLARO);
    sinMemoria.free();

    // 5. Cambio de contraseña: mismo manejador, misma generación.
    const sobre2Otra = actual.wrapWithPasswordGen(utf8('otra clave'), sal, ...SMALL, VAULT_A, actual.generation);
    actual.free();
    const conOtra = Vault.unlockWithPasswordGen(utf8('otra clave'), sal, ...SMALL, sobre2Otra, VAULT_A, seen);
    assert.equal(conOtra.generation, 2n);
    assert.equal(texto(conOtra.openRecord(A, rotado)), CLARO);
    conOtra.free();
});

test('identificadores inválidos, parámetros inválidos y manejador liberado', () => {
    const v = abrirGen(W3_PWD_G1);
    for (const id of ['', ' ', 'con espacio', 'a\0b', 'bóveda', 'a'.repeat(129)]) {
        assert.equal(codigo(() => abrirGen(W3_PWD_G1, 0n, id)), 'invalid_context', JSON.stringify(id));
        assert.equal(codigo(() => Vault.unlockWithPhraseGen(CERO, W3_REC_G1, id, 0n)), 'invalid_context', JSON.stringify(id));
        assert.equal(codigo(() => v.wrapWithPasswordGen(utf8('password'), SALT, ...SMALL, id, 1n)), 'invalid_context', JSON.stringify(id));
        assert.equal(codigo(() => v.wrapWithPhraseGen(CERO, id, 1n)), 'invalid_context', JSON.stringify(id));
    }
    assert.equal(codigo(() => Vault.unlockWithPasswordGen(utf8('x'), SALT, 1024, 2, 1, W3_PWD_G1, VAULT_A, 0n)), 'invalid_params');
    assert.equal(codigo(() => Vault.unlockWithPasswordGen(utf8('x'), SALT.slice(0, 15), ...SMALL, W3_PWD_G1, VAULT_A, 0n)), 'invalid_salt');
    assert.equal(codigo(() => Vault.unlockWithPhraseGen('no es una frase', W3_REC_G1, VAULT_A, 0n)), 'invalid_mnemonic');
    v.free();
    assert.throws(() => v.generation);
    assert.throws(() => v.wrapWithPhraseGen(CERO, VAULT_A, 1n));
});

test('los errores de v3 no llevan la contraseña, la frase, el identificador ni las generaciones', () => {
    const claveDePrueba = 'mi-clave-de-prueba-123';
    const falla = codigo(() => abrirGen(W3_PWD_G1, 2n, VAULT_A, claveDePrueba));
    assert.equal(falla, 'authentication_failed');
    assert.ok(!falla.includes(claveDePrueba) && !falla.includes(VAULT_A));
    const retroceso = codigo(() => abrirGen(W3_PWD_ORDEN, 72623859790382857n));
    assert.equal(retroceso, 'stale_generation');
    assert.doesNotMatch(retroceso, /[0-9]/);
    assert.ok(!codigo(() => Vault.unlockWithPhraseGen(CERO, W3_PWD_G1, VAULT_A, 0n)).includes('abandon'));
    assert.doesNotMatch(codigo(() => abrirGen(W3_PWD_G1, 2n ** 64n + 77n)), /[0-9]/);
});
```

Cambios autorizados en `core-rs/npm/core-wasm/test/contrato.test.mjs` (y solo estos):
- La lista de estáticos (`:18-19`) pasa a ser:

```js
    assert.deepEqual(propias(core.Vault, ['length', 'name', 'prototype']),
        ['create', 'unlockWithPassword', 'unlockWithPasswordFor', 'unlockWithPasswordGen', 'unlockWithPhrase',
            'unlockWithPhraseFor', 'unlockWithPhraseGen']);
```

- La lista de métodos de instancia (`:20-22`) pasa a ser:

```js
    assert.deepEqual(propias(core.Vault.prototype, ['constructor']),
        ['free', 'generation', 'openRecord', 'reseal', 'sealRecord', 'wrapWithPassword', 'wrapWithPasswordFor',
            'wrapWithPasswordGen', 'wrapWithPhrase', 'wrapWithPhraseFor', 'wrapWithPhraseGen']);
```

- En el arreglo de firmas del `.d.ts` (`:28-44`), después de la línea de `reseal` (`:43`), se agregan:

```js
        /static unlockWithPasswordGen\(password: Uint8Array, salt: Uint8Array, memory_kib: number, iterations: number, parallelism: number, wrapped: Uint8Array, vault_id: string, seen: bigint\): Vault/,
        /static unlockWithPhraseGen\(phrase: string, wrapped: Uint8Array, vault_id: string, seen: bigint\): Vault/,
        /wrapWithPasswordGen\(password: Uint8Array, salt: Uint8Array, memory_kib: number, iterations: number, parallelism: number, vault_id: string, generation: bigint\): Uint8Array/,
        /wrapWithPhraseGen\(phrase: string, vault_id: string, generation: bigint\): Uint8Array/,
        /readonly generation: bigint/,
```

  La lista de exportaciones del módulo (`:13-17`), la prohibición de palabras en el `.d.ts` (`:45`) y el presupuesto de tamaño (`:68-69`) **no cambian**.

Test que se **agrega al final** de `core-rs/npm/core-wasm/test/readme.test.mjs`:

```js
test('el README documenta la generación, qué detecta y qué no', () => {
    for (const imprescindible of [
        'unlockWithPasswordGen', 'unlockWithPhraseGen', 'wrapWithPasswordGen', 'wrapWithPhraseGen', '`generation`',
        '0x03', 'stale_generation', 'retroceso', '`seen`', '`0n`', 'sin memoria', 'ancla externa',
        'no la guarda el servidor', 'cada dispositivo',
    ]) assert.ok(README.includes(imprescindible), `falta en el README: ${imprescindible}`);
});
```

README del paquete (`core-rs/npm/core-wasm/README.md`): contenido obligatorio (el texto del prototipo sirve de referencia). Las cadenas que exige el test son literales y distinguen mayúsculas.
1. «Qué expone» (`:11`): agregar `Vault.unlockWithPasswordGen`, `Vault.unlockWithPhraseGen`, `wrapWithPasswordGen`, `wrapWithPhraseGen` y la propiedad de solo lectura `generation`.
2. Tabla de errores: `invalid_params` (`:29`) pasa a cubrir también una generación que no es un `bigint` entre `1n` y `2n**64n - 1n`; fila nueva `stale_generation`: el sobre es auténtico pero de una generación anterior a la que el cliente dijo haber visto.
3. La frase de `:98` «ni impide que el servidor devuelva el estado anterior a la rotación» se ajusta: con los sobres `0x02` no se detecta; para eso están los métodos con generación. «no revoca» se conserva.
4. Sección nueva sobre la generación: el problema; el sobre `0x03` de 70 bytes; la generación es un `bigint` de `1n` a `2n**64n - 1n` y nada se trunca; `seen` al abrir (`0n` si no se recuerda ninguna) y `stale_generation`; un sobre alterado da `authentication_failed`, nunca `stale_generation`; la propiedad `generation` del manejador (`0n` en los creados con `Vault.create()` o abiertos sin generación) y que el cliente la guarda como su nuevo `seen`; rotación (`Vault.create()`, los **dos** sobres con `vieja.generation + 1n`, registros con `reseal`); cambio de contraseña con la misma generación; migración desde `0x02` (abrir con `…For`, envolver con `…Gen` y `1n`, recordar que migró).
5. **Qué garantiza y qué no**, con las mismas ideas del README del crate: solo si el cliente recuerda `seen`; el paquete no guarda nada y `seen` no la guarda el servidor vigilado; un cliente sin memoria no detecta el retroceso y eso exige un ancla externa; cada dispositivo detecta solo lo que él vio; la generación liga el sobre y no los registros.
6. Actualizar las dos mediciones con lo que impriman los tests tras el build de esta tarea: la línea «Tamaño medido» (`:84`) con `hefesto_core_wasm_bg.wasm: … bytes, … bytes con gzip -9` de `contrato.test.mjs`, y la línea de `:60` con `copias de la DEK en memoria lineal: antes=… desbloqueada=… tras free()=…` de `memoria.test.mjs` (Riesgos 5). Las demás mediciones solo se tocan si su test imprime otro valor.

Verificación:
- Rojo: `bash $S/verificar.sh v6-vault-generacion 4 --rojo 'export PATH="$PATH:$HOME/.cargo/bin" && bash core-rs/npm/core-wasm/scripts/build.sh && cd core-rs/npm/core-wasm && node --test test/boveda-gen.test.mjs'`
  - Rojo esperado: el build termina con `CORE_WASM_BUILD_OK` y los 9 tests fallan porque los métodos `…Gen` no existen. Si la salida dice «Falta wasm-bindgen», el rojo no vale: revisar el `PATH`.
- Verde: `bash $S/verificar.sh v6-vault-generacion 4 'export PATH="$PATH:$HOME/.cargo/bin" && cd core-rs && cargo fmt --all -- --check && cargo clippy --workspace --all-targets --locked -- -D warnings && cargo clippy -p hefesto-wasm-bindings --target wasm32-unknown-unknown --locked -- -D warnings && cargo test --workspace --locked && cd npm/core-wasm && bash scripts/check-reproducible.sh && node --test test/*.test.mjs'`
- Salida esperada: sin diferencias de formato; los dos clippy sin advertencias; al menos 137 passed en el workspace; `CORE_WASM_REPRODUCIBLE_OK`; al menos 49 tests de Node en `pass` y 0 en `fail`.

Criterios de aceptación: los 9 tests de `boveda-gen` pasan sin tocar vectores; `boveda.test.mjs`, `boveda-v2.test.mjs`, `memoria.test.mjs` y `worker.test.mjs` quedan intactos y en verde; `contrato.test.mjs` solo cambió en las tres partes autorizadas y sigue pasando (incluida la prohibición de `dek|kek|nonce` en el `.d.ts` y el presupuesto de tamaño); ninguna generación se trunca al cruzar a Wasm; el build es reproducible; las dos mediciones del README coinciden con lo que imprimen los tests; `dist/` no se commitea.

## Verificación final (antes de `revisar`)

```bash
bash $S/verificar.sh v6-vault-generacion final 'export PATH="$PATH:$HOME/.cargo/bin" && cd core-rs && cargo fmt --all -- --check && cargo clippy --workspace --all-targets --locked -- -D warnings && cargo clippy -p hefesto-wasm-bindings --target wasm32-unknown-unknown --locked -- -D warnings && cargo test --workspace --locked && cargo test --workspace --locked --release && bash crates/hefesto-crypto/tests/interop_php.sh && cd npm/core-wasm && bash scripts/check-reproducible.sh && node --test test/*.test.mjs'
bash $S/verificar.sh v6-vault-generacion final 'git diff --exit-code 07c9e94 -- core-rs/Cargo.lock core-rs/Cargo.toml core-rs/rust-toolchain.toml core-rs/crates/hefesto-crypto/Cargo.toml core-rs/crates/hefesto-wasm-bindings/Cargo.toml core-rs/npm/core-wasm/package.json .github'
bash $S/verificar.sh v6-vault-generacion final 'red-team-fuzzer .'
bash $S/verificar.sh v6-vault-generacion final 'universal-pattern-detector --with-semgrep .'
```

Los cuatro tienen que salir 0. `git status --short` limpio (o, si el sandbox no dejó commitear, solo los 14 archivos listados en las tareas). Salida 1 de un escáner = hallazgo alto: se corrige; los escáneres no prueban ausencia de vulnerabilidades.

Después de construir, el arquitecto comprueba que la skill y el arnés de revisión no cambiaron y reproduce a mano el caso frontera (abrir el sobre de la generación 1 con `seen = 2`): una aprobación del revisor significa «el plan se cumplió», no «el programa funciona».

## Fuera de alcance

- **Guardar `seen`:** dónde y cómo lo persiste el cliente (IndexedDB, llavero), cómo se sincroniza entre dispositivos y qué se le muestra a la persona cuando aparece `stale_generation`. Es del consumidor (primer candidato: la bóveda de `calify-fit`).
- **El ancla externa** para clientes sin memoria: generación firmada, registro de transparencia, confirmación desde otro dispositivo.
- Ligar los **registros** a la generación, cambiar `RECORD_VERSION`, o detectar el retroceso u omisión de registros dentro de una misma generación.
- `rewrap_gen`, `upgrade_wrapped_gen`, un tipo `VaultBinding`, y exportar `checkGeneration` / `nextGeneration` por Wasm.
- Deprecar o retirar los formatos `0x01` y `0x02` y sus funciones y métodos.
- La orquestación de la rotación (recorrer registros, reanudar, guardar los dos sobres mientras dura): sigue siendo del consumidor, como en `v6-vault-v2`.
- Dividir `vault.rs` en submódulos: el detector de patrones lo marca como hallazgo BAJO por largo (394 líneas), pero partir el archivo en este carril mezclaría un movimiento de código con un cambio criptográfico y haría ilegible el diff para el revisor.
- Reducir las copias residuales de la clave de datos en la memoria lineal de Wasm más allá de `Zeroizing`.
- Dependencias nuevas, cambios en `Cargo.lock`, en el toolchain o en los workflows de CI.
- FFI hacia PHP y el formato de almacenamiento del consumidor.
- `push`, PR, merge, publicación del paquete npm e instalación de herramientas.
- Auditoría externa: este plan no la reemplaza; los README siguen diciendo que la composición no tiene revisión humana de un especialista.

PLAN_LISTO
