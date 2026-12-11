# hefesto-scaffold — fix-laravel-advisory (aprobado 2026-11-13)

- **Rama:** `bugfix/claude-laravel-advisory`, 2 commits sobre `origin/develop` `0169748`. PR abierto a `develop`.
- **Qué entrega:** `laravel/framework` 13.30.1 → 13.42.0 (cierra CVE-2026-128083, aviso PKSA-yxbx-3c9s-cjt9, que bloqueaba `composer audit` en todos los PR); rasgo `EntradaComoTexto` usado por cinco comandos de consola para que PHPStan nivel 8 vuelva a 0 sin supresiones.
- **Quién hizo qué:** plan Claude (Fable), ampliado a v2 tras el bloqueo del constructor; construcción Claude Sonnet; revisión Codex (aprobado provisional); confirmación Claude Opus (aprobado).
- **Verificación:** `composer audit` sin avisos; PHPStan 0; 732 tests de Unit y Feature; 251 del generador; Pint y escáneres en 0; todo en el stack propio de Hefesto.
- **A tener presente:** Composer movió 22 paquetes transitivos, entre ellos `brick/math` 0.18.0 → 1.0.0 (salto mayor), `guzzlehttp/guzzle` 8.2.0 → 8.5.0 y `nesbot/carbon` 3.13.2 → 3.15.1.
- **Sin ejecutar en local:** `HookPrePushTest` (6 tests; la imagen `hefesto-php-runtime` no trae `git`). Lo cubre el CI del PR.
- **Pendiente:** los sistemas ya generados desde el scaffold siguen con la versión anterior.
