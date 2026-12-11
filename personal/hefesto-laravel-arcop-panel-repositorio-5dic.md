# hefesto-laravel-arcop-panel — repositorios vcs en la organización (6-dic-2026)

Repo: Hefesto-spa/hefesto-laravel-arcop-panel
Estado inicial: `composer.json` en develop con 1 URL `github.com/buguenocesar92/hefesto-laravel-shared`; develop 1 commit por delante de main (Dependabot actions/checkout 4→7).
Qué hice: rama `bugfix/paquetes-en-la-organizacion` → PR a develop → CI verde → merge `--merge` → release a main (incluye el bump de Dependabot) → CI verde → merge con `AUTORIZAR_MAIN=1`.
PR: #11 https://github.com/Hefesto-spa/hefesto-laravel-arcop-panel/pull/11   Merge develop: 0a9187b   Release main: #12 → 3a603f9
CI: #11 y #12 en verde (Pint + PHPStan + Pest).
Producción: no despliega (es una librería de Composer).

## Cambio
- `composer.json`: el repo `vcs` de shared pasa a `github.com/Hefesto-spa/hefesto-laravel-shared.git`.
- `tests/RepositoriosEnLaOrganizacionTest.php` (nuevo), rojo antes y verde después.
- `CHANGELOG.md` → [Sin publicar] → Corregido (sin «Rompe»).

## Verificación
- Composer 2.11.3: `composer update` resuelve shared v0.2.0 desde github.com/Hefesto-spa; 0 referencias personales en el lock.
- Consumidor temporal (`hefesto/laravel-arcop-panel: ^0.2` más los repos de arcop-panel y shared): `composer install` sin errores y resuelve v0.2.0.
- Prueba de alcance: con **solo** el repo de arcop-panel declarado, Composer falla con «hefesto/laravel-shared ^0.2 could not be found», no con un 404. El `repositories` del paquete no le llega al consumidor.
- En local: 106 pasan y 1 se omite; Pint y PHPStan en verde.

## A tener en cuenta
- No hace falta subir versión: el consumidor no usa este `repositories`. **Tag no empujado** (política: los tags los empuja César).
- El enunciado decía «404 al consumidor»: no es exacto (ver arriba). Lo que estaba en riesgo era la CI y el desarrollo del propio paquete, que dependían de la redirección.
