# hefesto-laravel-mfa — repositorios vcs en la organización (6-dic-2026)

Repo: Hefesto-spa/hefesto-laravel-mfa
Estado inicial: `composer.json` en develop con 2 URLs `github.com/buguenocesar92/hefesto-laravel-{ui,shared}`; `tests/Feature/DocumentacionTest.php` fijaba la URL vieja de shared.
Qué hice: rama `bugfix/paquetes-en-la-organizacion` → PR a develop → CI verde → merge `--merge` → release a main → CI verde → merge con `AUTORIZAR_MAIN=1`.
PR: #22 https://github.com/Hefesto-spa/hefesto-laravel-mfa/pull/22   Merge develop: 52edfdd   Release main: #23 → 9ff48a1
CI: #22 y #23 en verde (CI listo; Pest + PHPStan + Pint + audit en 8.4 y 8.5).
Producción: no despliega (es una librería de Composer).

## Cambio
- `composer.json`: 2 repos `vcs` a `github.com/Hefesto-spa/hefesto-laravel-*`.
- `DocumentacionTest`: la aserción sobre la URL de shared pasa a la de la organización.
- `tests/Feature/RepositoriosEnLaOrganizacionTest.php` (nuevo), rojo antes y verde después.
- `CHANGELOG.md` → [Sin publicar] → Corregido (sin «Rompe»).

## Verificación
- Composer 2.11.3: `composer update` resuelve shared v0.2.0 y ui v0.2.1 desde github.com/Hefesto-spa; 0 referencias personales en el lock.
- Consumidor temporal (`hefesto/laravel-mfa: ^0.1` más los repos de mfa, ui y shared): `composer install` sin errores. Resuelve **v0.1.0**, que arrastra shared v0.1.0 y ui v0.1.0.
- En local: 341 pasan; Pint y PHPStan en verde.

## A tener en cuenta
- No hace falta subir versión por este cambio. **Tag no empujado** (política del pre-push: los tags los empuja César).
- **Pendiente previo, fuera de este alcance**: main tiene un commit `release: 0.2.0` (9c13921) y [Sin publicar] trae cambios incompatibles (step-up que ya no falla abierto, activitylog obligatorio, shared/ui ^0.2), pero **no existe el tag v0.2.0**. El consumidor sigue recibiendo la v0.1.0 de octubre. Etiquetar es decisión de César; antes conviene que el CHANGELOG diga a qué versión corresponde [Sin publicar].
