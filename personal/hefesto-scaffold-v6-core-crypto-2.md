# hefesto-scaffold — v6-core-crypto-2 (aprobado por la cadena de IA, 2026-11-13)

- **Rama:** `feature/codex-v6-core-crypto-2`, 8 commits sobre `feature/codex-v6-core-crypto`. PR en borrador.
- **Qué entrega:** topes de Argon2 (256 MiB, 16 pasadas, 8 hilos) contra agotamiento de memoria; `bip39` con `zeroize`; módulo `vault` con clave de datos envuelta por contraseña y por frase de recuperación, subclave por registro y re-envoltura.
- **Quién hizo qué:** plan redactado por un subagente Opus, decisiones y sellado de Claude (Fable); construcción Codex; revisión Gemini (aprobado provisional); confirmación Claude Opus (1 cambio: copia de la clave derivada sin borrar en `expand`; luego aprobado). La confirmación aceptó la expansión HKDF de un bloque hecha con `hmac`.
- **Verificación final:** 47 tests en debug y release, interoperabilidad con PHP, fmt, clippy y escáneres en 0.
- **NO fusionar sin esto:** revisión del diseño de la jerarquía de claves por una persona con competencia en criptografía aplicada. La aprobación de la cadena de IA no la reemplaza.
- **Límites conocidos:** AES-GCM sin compromiso de clave; estado interno de HMAC-SHA256 sin borrar; sin identificador de bóveda en el cifrado de la clave de datos (decidir antes de fijar el formato de exportación).
