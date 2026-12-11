# hefesto-scaffold — v6-core-crypto (aprobado 2026-11-13)

- **Rama:** `feature/codex-v6-core-crypto` (worktree `/tmp/ai-worktrees/hefesto-scaffold-codex-v6-core-crypto`), 8 commits sobre `origin/develop` `0169748`. Sin push ni PR.
- **Qué entrega:** crate `hefesto-crypto` en `core-rs/`: Argon2id en formato PHC interoperable con PHP, sobre AES-256-GCM versionado, índice ciego HMAC-SHA256, frase BIP-39 de 24 palabras y árbol de Merkle RFC 6962. Solo crates de RustCrypto y `bip39`; sin `unsafe`.
- **Quién hizo qué:** plan Claude (Fable); construcción Codex (3 rondas); revisión 1 Gemini (aprobado provisional); confirmación Claude Opus (ronda 2: 2 cambios; ronda 3: aprobado). DeepSeek no criticó el plan (sin saldo).
- **Verificación final:** fmt, clippy `-D warnings`, 22 tests en debug y release, interoperabilidad con PHP en los dos sentidos, `red-team-fuzzer` y `universal-pattern-detector` en 0 (el segundo re-ejecutado por el arquitecto fuera del sandbox de Codex).
- **Correcciones durante el carril:**
  - Plan v2: un caso de test de Merkle era imposible (prueba de 8 hojas con `tree_size = 7`); error del arquitecto, demostrado por Codex. Consecuencia documentada en el README: la raíz no fija el tamaño del árbol.
  - Confirmación: secretos intermedios de `recovery` sin `Zeroizing` y caso negativo de `interop_php.sh` que aceptaba cualquier salida distinta de 0. Corregidos en `301e74b` y `266ca1e`.
- **Observaciones para la oleada 2 (no bloquean):**
  - El `bip39::Mnemonic` intermedio no se borra de memoria (feature `zeroize` de `bip39`).
  - `password::verify` acepta cualquier memoria que traiga el PHC: poner un tope antes de exponerlo por FFI o WebAssembly (riesgo de DoS).
  - Falta para `calify-fit`: jerarquía de claves (clave de datos envuelta), cifrado por bloques y formato de exportación.
- **Pendiente:** push y PR a `develop` (después de L1); al integrar, regenerar `core-rs/Cargo.lock`. Recomendada una auditoría externa antes de usarlo con datos reales.
