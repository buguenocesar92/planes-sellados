# Nota del arquitecto (2-dic 04:30): PHPStan acotado de la Tarea 2, exit=1

- Errores en `database/seeders/RolesSeeder.php:128` (`argument.type`, `Collection::merge()`) y `:139` (`return.type` de `permisosDeAdministrador()`).
- El diff del constructor en el seeder solo agrega 2 líneas en `$permissions` (:55-56). No toca esas funciones.
- Hipótesis: es un artefacto de analizar archivos sueltos, porque develop pasa el PHPStan completo del CI, o es un error previo.
- Lo que manda el coordinador:
  - Si el PHPStan completo del CI lo marca, se mira `git blame`.
  - Si es previo, queda fuera de alcance y se reporta aparte; no se arregla en este PR.
