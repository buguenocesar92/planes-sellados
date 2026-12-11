# Bloqueo: la Tarea 1 se contradice (no se ejecutó nada)

Comprobado el 2026-11-28 comparando el `composer.lock` del PR #175 con la base 7046988, con el mismo criterio de
versión mayor que usa `dev26/deps/sin-mayores.sh` (en 0.x, un salto de menor cuenta como mayor). No se corrió el
script sobre el worktree ni `composer update`.

Saltos que el criterio marca como mayores:

1. `spatie/laravel-permission` 7.4.2 -> 8.5.1
   - La Tarea 1 lo lista y el punto 4 exige quedar en >= 8.5.1.
   - El mismo punto 4 dice «Ningún paquete sube de versión mayor», la verificación 4 (`sin-mayores.sh`) saldría 1
     y «Fuera de alcance» excluye los saltos mayores.
   - Es transitiva: no está en `composer.json`; en el lock del PR solo la requiere `bezhansalleh/filament-shield`.
     Shield 4.2.0 admite `^6.0|^7.0`; 4.3.1 admite `^6.0|^7.0|^8.0`.
   - La app la usa directamente (`app/Models/User.php`, `config/permission.php`, `database/seeders/RolesSeeder.php`,
     `UserResource`, `OnboardingTourResource`, `ProvisionEnvironment`, `config/octane.php`). Toca autorización.
     No se revisaron la guía de actualización de la 8 ni si exige migraciones o cambios de config.
2. `muni-graneros/laravel-muni-ui` 0.21.0 -> 0.23.0
   - El paso 1 exige `^0.23` en `composer.json`, pero `sin-mayores.sh` cuenta 0.21 -> 0.23 como salto mayor.

Por lo tanto, el paso 1, el punto 4 y la verificación 4 no se pueden cumplir a la vez.

## Decisión que falta (arquitecto)

- A (propuesta): dejar `spatie/laravel-permission` en 7.x (shield 4.3.1 lo admite): sacarlo de la lista y del
  comando `composer update`, y fijar cómo impedir que `--with-dependencies` lo suba (p. ej. `--with
  spatie/laravel-permission:^7.4`; no probado). La 8 va en una tarea propia.
- B: autorizar el salto a 8.x como excepción, con revisión de la guía de actualización y de autorización.
- En ambos casos, para muni-ui: autorizar la excepción 0.21 -> 0.23 en la verificación 4, o excluirlo (queda
  `^0.21` en `composer.json`).

## Estado

Sin commits ni cambios en archivos versionados. Tareas 2 (npm) y 3 (e2e) sin ejecutar, por la instrucción de
detenerse; por sus diffs de `package.json` no dependen de la Tarea 1 en lo declarado (`npm run build` no se probó).
