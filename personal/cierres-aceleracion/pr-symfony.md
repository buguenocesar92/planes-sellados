Cierra los avisos de seguridad de Composer publicados el 25-nov que hacen fallar `composer audit` en el job «Pint + Pest» de todos los PR a develop:

- symfony/* 8.1.10–8.1.11 → 8.1.12 (CVE-2026-133743, -133746, -133751, -133754, -133755 y relacionados: mailer require_tls/STARTTLS, routing UrlGenerator hacia otro host, etc.).
- league/csv 9.28.0 → 9.30.0 (aviso reportado en los repos municipales).

Solo cambia `composer.lock`; sin cambios de versión mayor. Verificado: `composer validate`, `composer audit --locked` sin avisos, `php artisan --version` (Laravel 13.42.0) y Pest de `tests/Generador/Nucleo`. La suite completa la corre el CI.

Tras el merge, los PR abiertos (#142–#145) deben actualizarse desde develop.
