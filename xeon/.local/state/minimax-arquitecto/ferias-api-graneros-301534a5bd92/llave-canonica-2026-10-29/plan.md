# Plan: llave del limitador por cuenta canónica (ferias-api-graneros, 2026-10-29)

## Diagnóstico
Revisión de cierre de ferias-api-graneros (comprobado en MariaDB 11): la collation de `users.email` iguala variantes con caracteres ignorables/acentos; el login encuentra la cuenta real pero la llave del limitador sale del texto recibido, así que cada variante tiene su propio cupo y el tope por cuenta se elude. Este repo calcula la llave igual (desde el texto recibido). ALCANCE en este repo: Ingresar::llaveDeCuenta (~237-244). Además ampliar el not_regex del formulario (~93) a /[\p{Z}\p{Cf}\p{Mn}\p{Me}\x{034F}\x{FE00}-\x{FE0F}\x{180B}-\x{180F}]/u y añadir CGJ (U+034F) y VS16 (U+FE0F) al dataset de tests/Feature/CorreoConEspacioUnicodeNoAutenticaTest.php. Este repo usa su propio HuellaDeCuenta::de(): úsalo en lugar de paraLimitador, sin cambiar su fórmula. Pest con env DB_HOST=127.0.0.1 DB_PORT=8002 PATH=/tmp/php85-path:$PATH (o MariaDB desechable); commits con PATH=/tmp/php85-path:$PATH.

## Tarea 1: llave sobre la cuenta canónica
Implementar la especificación siguiente con TDD (tests de la sección "Tests obligatorios" en rojo primero).

### Especificación del arquitecto: llave del limitador por cuenta canónica (2026-10-29)

#### Problema (comprobado en MariaDB 11)
La collation de `users.email` (`utf8mb4_unicode_ci` / `utf8mb4_uca1400_ai_ci`) considera iguales correos que difieren en caracteres ignorables o acentos: `'ana@b.cl' = 'ana\u{034F}@b.cl'` (combining grapheme joiner), `U+FE0F` (selector de variación), NBSP, etc. El login (`Auth::attempt`) encuentra la cuenta real con cualquiera de esas variantes, pero la llave del limitador por cuenta se calcula sobre el texto que envió el cliente: cada variante tiene su propio cupo y el tope por cuenta se elude sin límite (queda solo el tope por origen, inútil contra un ataque distribuido). El validador `email` (egulias) acepta esas variantes.

#### Regla
La llave del limitador por cuenta debe identificar a la CUENTA, no al texto recibido:
1. Si el correo no es texto utilizable (no-string, vacío tras normalizar, UTF-8 inválido) → llave fija `…sin-correo` (sin cambios respecto de v2).
2. Si no, buscar la cuenta con el MISMO proveedor que usa el login: `Auth::guard(<guard del panel/login>)->getProvider()->retrieveByCredentials(['email' => $correo])` (o `User::where('email', $correo)->first()` si el login usa ese modelo directamente; usa lo que el repo realmente use para autenticar).
   - Si existe: llave = prefijo vigente + `HuellaDeCuenta::paraLimitador((string) $usuario->getAttribute('email'))` (el correo CANÓNICO guardado, no el recibido). No usar el id en claro.
   - Si no existe: llave = prefijo + `HuellaDeCuenta::paraLimitador($correo)` (como hoy).
3. Una sola función por repo (p. ej. `Ingresar::llaveDeCuenta`) usada por TODOS los limitadores que dependen del correo (Ingresar del panel, `RateLimiter::for('auth')`, segundas llaves diarias, etc.). No duplicar la búsqueda.
4. Nada observable distinto entre "existe" y "no existe" (mismo formato de llave, mismos mensajes).
5. No cambiar `HuellaDeCuenta::normalizar()` ni `paraRegistro()` (huellas guardadas).

#### Tests obligatorios (Pest, rojo primero)
- Con un usuario `ana@ejemplo.invalid` creado en BD: la llave para `"ana\u{034F}@ejemplo.invalid"`, `"ana\u{FE0F}@ejemplo.invalid"`, `"ANA@ejemplo.invalid"` y `"ana@ejemplo.invalid"` es la MISMA. (Si la collation del entorno de test no iguala alguna variante, el test debe afirmar igualdad solo cuando `User::where('email', $variante)->exists()`; documentarlo.)
- Agotar el cupo con variantes distintas bloquea a la cuenta real (prueba de integración del limitador: N intentos fallidos con variantes ⇒ el siguiente intento con el correo exacto está limitado).
- Correo sin cuenta: llave estable y distinta de la de una cuenta existente; no lanza.
- Los casos de v2 (no-string, vacío, UTF-8 inválido, APP_KEY vacía) siguen pasando.

#### Verificación
Pint, PHPStan nivel 8, Pest de los archivos tocados y de la suite si el entorno lo permite, con MariaDB desechable `mariadb:11` (nombre con PID, puerto único, detenida al terminar; nunca bases reales ni de otras sesiones). Salidas en `verificacion.txt` con `tee -a` y `echo "EXIT=$?"`. Commits con `git commit --only -- <rutas>`, en español, sin atribución a IA.


## Fuera de alcance
`HuellaDeCuenta::normalizar()`/`paraRegistro()`, migraciones, `.githooks/`, symlinks versionados, publicar.

PLAN_LISTO
