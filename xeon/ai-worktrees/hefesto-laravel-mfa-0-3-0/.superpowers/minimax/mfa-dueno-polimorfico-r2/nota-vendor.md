# Nota: vendor/ actualizado sin registro (ítem [REPETIDO] de revision-2.md)

Comando: ~/bin/carga-segura mfa-dueno-polimorfico-r2 -- composer update --no-interaction guzzlehttp/guzzle laravel/framework nesbot/carbon spomky-labs/cbor-php spomky-labs/pki-framework web-auth/webauthn-lib -W
Quién: el arquitecto Opus de la sesión del 10-dic (no el constructor), para que el composer audit local de la tarea final refleje lo que resuelve una instalación limpia dentro de las restricciones de composer.json (composer.lock no se versiona)
Cuándo: 2026-12-10 18:43:41.446966242 -0300 vendor/composer/installed.php
HEAD al ejecutarlo: b056e88 (root.reference de vendor/composer/installed.php)

## Versiones antes (rangos del primer composer audit de la tarea final, verificacion.txt; la versión exacta no quedó registrada)
- web-auth/webauthn-lib: mayor o igual que 5.3.14 y menor que 5.3.18
- spomky-labs/pki-framework: menor que 1.6.4
- spomky-labs/cbor-php: mayor o igual que 3.4.0 y menor que 3.4.3
- laravel/framework: menor que 12.76.0, o mayor o igual que 13.0.0 y menor que 13.46.0
- nesbot/carbon: menor o igual que 3.15.1
- spatie/laravel-passkeys: no consta

## Versiones después (paso 2 de la Tarea 5)
- web-auth/webauthn-lib: 5.3.18
- spomky-labs/pki-framework: 1.6.4
- spomky-labs/cbor-php: 3.5.0
- spatie/laravel-passkeys: 1.8.2
- laravel/framework: 13.46.0
- nesbot/carbon: 3.15.2

## Consecuencia
Las regresiones de las Tareas 1 y 2 se repiten contra este vendor/ (Tarea 5, pasos 6 y 7).
vendor/ y composer.lock no se vuelven a tocar en este slug; huella en vendor.sha256.
El piso seguro (webauthn-lib ^5.3.18, pki-framework >=1.6.4) va en un slug aparte.
