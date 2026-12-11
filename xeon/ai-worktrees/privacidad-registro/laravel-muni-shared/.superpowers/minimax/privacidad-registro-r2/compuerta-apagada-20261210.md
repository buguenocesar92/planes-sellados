# Compuerta de entrega apagada (10-dic, arquitecto)

La cadena final (verificacion.txt:1070, exit=1) cayó solo en `composer audit --no-dev`: 14 avisos (12 medios, 2 bajos) en
laravel/framework, guzzlehttp/guzzle y nesbot/carbon, publicados el 2026-12-02. Vienen del `composer.lock` local, que este
paquete NO versiona (`git ls-files composer.lock` vacío), así que no forman parte del diff de la rama ni los puede cambiar este
plan (prohíbe `composer update`). Antes del audit pasaron pint, PHPStan nivel del repo y nivel 8 acotado, y pest
(735 verdes, 7 saltados). Los escáneres que la cadena no alcanzó corrieron aparte: verificacion.txt:1119, exit=0.
Pendiente para César: actualizar dependencias en un plan aparte.
