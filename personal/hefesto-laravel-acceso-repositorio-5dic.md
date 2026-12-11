# hefesto-laravel-acceso — repositorios vcs en la organización (6-dic-2026)

Repo: Hefesto-spa/hefesto-laravel-acceso
Estado inicial: `composer.json` en develop con 3 URLs `github.com/buguenocesar92/hefesto-laravel-{ui,shared,candados}`; CI de develop en rojo desde 75aca41 (ReadmeTest, aviso de tenancy dentro de [0.3.0]).
Qué hice: rama `bugfix/paquetes-en-la-organizacion` → PR a develop → CI verde → merge `--merge` → release a main → CI verde → merge con `AUTORIZAR_MAIN=1`.
PR: #23 https://github.com/Hefesto-spa/hefesto-laravel-acceso/pull/23   Merge develop: b029598   Release main: #24 → 1a17a5e
CI: #23 y #24 en verde (Pint + PHPStan + Pest, Pest sobre MariaDB, Pest sobre PostgreSQL).
Producción: no despliega (es una librería de Composer).

## Cambio
- `composer.json`: 3 repositorios `vcs` pasan a `github.com/Hefesto-spa/hefesto-laravel-*`.
- `tests/RepositoriosEnLaOrganizacionTest.php` (nuevo): todo repo `vcs` en Hefesto-spa y ninguna URL personal en `composer.json`/README. Rojo antes y verde después.
- `CHANGELOG.md` → [Sin publicar] → Corregido. Sin «Rompe»: el consumidor no tiene que hacer nada.

## Verificación
- Composer 2.11.3 (phar con sha256 verificado): `composer update` resuelve candados v0.1.1, shared v0.2.0 y ui v0.2.1 desde github.com/Hefesto-spa; 0 referencias personales en el lock.
- Consumidor temporal (`hefesto/laravel-acceso: ^0.3` más los repos de la organización): `composer install` sin errores y resuelve v0.3.0.
- En local: 192 pasan; Pint y PHPStan en verde.
- Token: el de lectura de `buguenocesar92` por `COMPOSER_AUTH` en el entorno, sin escribirlo en disco ni en el repo.

## A tener en cuenta
- **Diagnóstico del enunciado**: el consumidor **no** recibía un 404 por este `composer.json`. Composer solo lee `repositories` del proyecto raíz (lo comprobé: un consumidor que declara solo el repo del paquete falla con «hefesto/laravel-shared could not be found», no con un 404). Además la URL vieja hoy responde por la redirección de la transferencia. Lo que se rompía es la instalación de desarrollo y la CI del propio paquete en cuanto falle esa redirección. Por eso **no hace falta subir versión**.
- El arreglo de la CI roja de develop (aviso de tenancy) lo hice también, pero una sesión en paralelo mergeó el mismo arreglo en el PR #21 (d26040b) mientras trabajaba; descarté el mío y rehíce la rama sobre la develop nueva.
- **Tag: no empujado.** El pre-push dice «Los tags los empuja César, uno por uno (HUMAN_OVERRIDE=1 solo con su orden)»; este cambio no lo pide. Ojo: [Sin publicar] ya trae cambios **Rompe** del PR #21 (amr del SSO, HMAC con pepper `ACCESO_AUDITORIA_PEPPER`): la próxima versión es la 0.4.0 y la decide César.
- `require-dev` sigue con `hefesto/laravel-candados: ^0.1` y `hefesto/laravel-ui: ^0.2` (existen v0.2.0 y v0.3.0): no lo toqué porque cambia lo que prueba la suite y no es parte de este defecto.
