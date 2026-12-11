# Bloqueo: la verificación final de PHPStan no queda en verde

Las tareas 1 y 2 están completas y commiteadas (`b7db3e3`, `3969924`). Solo queda este punto.

## PHPStan (`final`, exit=1)

2 errores `array.invalidKey` en `personas-graneros/app/Console/Commands/GeocodeAddresses.php:108-109`.

`phpstan.neon` analiza solo `app/`. `app/`, `phpstan.neon` y `composer.lock` son idénticos a la base `9a07e98`,
así que el diff de esta rama no cambia lo analizado. No se ejecutó PHPStan sobre un checkout aparte de la base.
Corregirlo es tocar código de aplicación que el plan no incluye. No se tocó.

## Para el arquitecto: aviso del revisor automático de seguridad (MEDIUM, sin aplicar)

El job `servicios` solo usa paquetes públicos y antes instalaba sin token. Con el plan (y el test, que exige el mismo
valor en cada paso que instala) ahora `composer install` recibe `secrets.COMPOSER_GH_TOKEN || github.token`. Los
scripts y plugins de Composer de esos cuatro servicios pueden leerlo mientras corre el paso.

Sugerencia: usar solo `github.token` en `servicios` (o ningún token, como antes) y dejar el secreto en `personas`.
Exige cambiar la tercera aserción de `CiSinTokenEnDiscoTest` y el plan, por eso no se hizo.
