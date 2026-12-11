# hefesto-laravel-ui — repositorios vcs en la organización (6-dic-2026)

Repo: Hefesto-spa/hefesto-laravel-ui
Estado inicial: `composer.json` en develop con 1 URL `github.com/buguenocesar92/hefesto-laravel-shared`; además el bloque `repositories` del README (ui y shared) y la `homepage` de `scripts/gen-registry.py` apuntaban a la cuenta personal. develop 1 commit por delante de main (CI en ubuntu-24.04 + «CI listo»).
Qué hice: rama `bugfix/paquetes-en-la-organizacion` → PR a develop → CI verde → merge `--merge` → release a main (incluye el commit de CI pendiente) → CI verde → merge con `AUTORIZAR_MAIN=1`.
PR: #34 https://github.com/Hefesto-spa/hefesto-laravel-ui/pull/34   Merge develop: be00fcf   Release main: #35 → 901d947
CI: #34 y #35 en verde (Pint + PHPStan + Pest, CI listo, Bancos de navegador).
Producción: no despliega (es una librería de Composer).

## Cambio
- `composer.json`: el repo `vcs` de shared pasa a la organización.
- `README.md`: el bloque `repositories` que copia el consumidor (ui y shared) pasa a la organización. **Esto sí le importa al consumidor**: quien lo copió debe cambiar la URL.
- `scripts/gen-registry.py`: `homepage` del registry a `github.com/Hefesto-spa/hefesto-laravel-ui`.
- `tests/RepositoriosEnLaOrganizacionTest.php` (nuevo), que cubre composer.json, el README y gen-registry.py. Rojo antes y verde después.
- `CHANGELOG.md` → [Sin publicar] → Corregido (sin «Rompe»).

## Verificación
- Composer 2.11.3: `composer update` resuelve shared v0.2.0 desde github.com/Hefesto-spa; 0 referencias personales en el lock.
- Consumidor temporal (`hefesto/laravel-ui: ^0.3` más los repos de ui y shared): `composer install` sin errores y resuelve v0.3.0.
- En local: 1684 pasan y 31 se omiten; Pint y PHPStan en verde. Los 14 fallos de la primera corrida venían del entorno («No está node_modules/alpinejs»): el worktree no tenía `npm ci`, y con él pasan.

## A tener en cuenta
- No hace falta subir versión. **Tag no empujado** (pre-push: los tags los empuja César).
- El enunciado decía «404 al consumidor»: por el `composer.json` no es exacto, porque Composer solo lee `repositories` del proyecto raíz. Por el README sí es el riesgo real: quien copiaba el bloque dependía de la redirección de la transferencia.
