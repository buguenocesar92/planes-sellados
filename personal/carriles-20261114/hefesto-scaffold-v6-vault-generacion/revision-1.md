1. [core-rs/crates/hefesto-wasm-bindings/src/crypto.rs:147-148](file:///tmp/ai-worktrees/hefesto-scaffold-codex-v6-vault-generacion/core-rs/crates/hefesto-wasm-bindings/src/crypto.rs#L147-L148) (`unlock_with_password_gen`) y [core-rs/crates/hefesto-wasm-bindings/src/crypto.rs:168-169](file:///tmp/ai-worktrees/hefesto-scaffold-codex-v6-vault-generacion/core-rs/crates/hefesto-wasm-bindings/src/crypto.rs#L168-L169) (`unlock_with_phrase_gen`):
   - **Qué está mal:** `let seen = generation_of(seen)?;` se ejecuta **antes** de envolver `password` (`Vec<u8>`) y `phrase` (`String`) en `Zeroizing::new(...)`. Si `generation_of(seen)` falla y retorna `Err` temprano, la contraseña o frase de recuperación se suelta (`drop`) sin `Zeroizing` y no se borra su copia en la memoria lineal de Wasm. Esto incumple la regla de la Tarea 4 (`plan.md:902`: «`seen` y `generation` se convierten con `generation_of` **antes** de derivar la clave (antes de Argon2id), y después de envolver la contraseña o la frase en `Zeroizing`») y la regla general de secretos (`plan.md:81`).
   - **Corrección exacta esperada:**
     - En `unlock_with_password_gen` (`core-rs/crates/hefesto-wasm-bindings/src/crypto.rs:147-148`), invertir el orden para envolver primero la contraseña en `Zeroizing`:
       ```rust
       let password = Zeroizing::new(password);
       let seen = generation_of(seen)?;
       ```
     - En `unlock_with_phrase_gen` (`core-rs/crates/hefesto-wasm-bindings/src/crypto.rs:168-169`), invertir el orden para envolver primero la frase en `Zeroizing`:
       ```rust
       let phrase = Zeroizing::new(phrase);
       let seen = generation_of(seen)?;
       ```

VEREDICTO: CAMBIOS
