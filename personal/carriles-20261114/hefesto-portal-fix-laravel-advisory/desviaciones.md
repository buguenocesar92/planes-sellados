# Desviaciones

- `composer update laravel/framework --with-dependencies` cambió en `composer.lock`, además de `laravel/framework`
  (v13.30.1 → v13.42.0), lo que ese paquete arrastra. Dos cambios merecen nota:
  - `brick/math` 0.18.0 → 1.0.0: salto de versión mayor, arrastrado por `laravel/framework`.
  - Alta de `symfony/polyfill-time` v1.42.0 (paquete nuevo en el lock).
  Ningún paquete `filament/*` cambió de versión.
- El script post-update de Composer (`filament:upgrade`) reescribió los assets publicados en `public/js/filament` y
  `public/css/filament` aunque Filament no cambió de versión. Se descartaron para que el commit contenga solo
  `composer.lock`, como exige el plan. Quien despliegue debe correr `php artisan filament:upgrade` como siempre.
- La primera corrida de la suite se hizo con una imagen equivocada (`hefesto-php-runtime:local`, de otro repo). No
  vale como evidencia; la corrida válida es la registrada después con `hefesto-portal-app:latest`.
