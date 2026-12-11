# hefesto-scaffold — v6-core-wasm (aprobado por la cadena de IA, 2026-11-14)

- **Rama:** `feature/claude-v6-core-wasm` = `develop` + rama del PR #75 + 6 commits. PR en borrador.
- **Qué entrega:** crate `hefesto-wasm-bindings` y paquete `@hefesto/core-wasm` 0.x: RUT, IVA con `bigint`, bóveda con manejador opaco y frase de recuperación; build reproducible con `wasm-bindgen` 0.2.130 (167 KB, 66 KB con gzip); workflow `core-wasm.yml`.
- **Quién hizo qué:** plan redactado por un subagente Opus (con prototipo), decisiones y sellado de Claude (Fable); construcción Claude Sonnet; revisión Gemini (aprobado provisional); confirmación Claude Opus (aprobado). Se pidió la confirmación a Codex, pero el script usó Claude: la otra casa que lo revisó fue Gemini.
- **Verificación:** 28 tests de Node con los vectores de los crates, clippy nativo y wasm32, política de workflows, escáneres en 0.
- **NO fusionar sin esto:** la revisión humana de criptografía del PR #75, del que depende.
- **Límites conocidos:** memoria lineal de Wasm legible desde JavaScript; copias de la clave en la pila tras liberar; bloques de Argon2 sin borrar.
- **Pendiente:** prueba en navegador real con Playwright; migrar el job de CI a la imagen `hefesto-kernel-build`; `rust-toolchain.toml` sin el destino wasm32 declarado.
