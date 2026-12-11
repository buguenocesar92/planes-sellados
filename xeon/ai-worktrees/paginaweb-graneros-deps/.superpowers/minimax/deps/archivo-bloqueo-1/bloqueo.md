# Bloqueo: Tarea 1 (Composer #185) se contradice

El plan pide a la vez:

- llevar `spatie/laravel-permission` de 7.4.2 a **8.5.1 o más** (lista de #185, comando `update` y punto 4); y
- que **ningún paquete suba de versión mayor** (punto 4, verificación 4 `sin-mayores.sh` y «Fuera de alcance»).

7.x → 8.x es un salto mayor, así que no se pueden cumplir ambas. `sin-mayores.sh` marcaría
`MAYOR spatie/laravel-permission 7.4.2 -> 8.5.1` y saldría con 1. El diagnóstico dice además que #185 no trae saltos
mayores, y eso no es así.

## Evidencia (`composer.lock` de 1aa574c frente a la rama de #185)

- `spatie/laravel-permission`: base 7.4.2, PR 8.5.1.
- No está en `require` ni en `require-dev`. En el lock del PR, el único paquete que lo requiere es
  `bezhansalleh/filament-shield`.
- filament-shield 4.2.0 acepta `^6.0|^7.0`. La 4.3.1 acepta `^6.0|^7.0|^8.0`, así que según su restricción
  **no obliga** a subir a la 8.

## Opciones para el arquitecto

- **A (propuesta): dejar la 8 fuera.** Quitar `spatie/laravel-permission` de la lista del `update` y exceptuarlo del
  punto 4, de modo que quede en 7.x. Falta comprobar que `--with-dependencies` no lo suba igual al actualizar shield;
  si lo sube, fijarlo con `--with spatie/laravel-permission:^7.4`.
- **B: aceptar el salto mayor.** Exceptuarlo en `sin-mayores.sh` y en el punto 4. Antes hay que revisar su guía de
  actualización (no la revisé) y probar roles, permisos y migraciones. Toca autorización (zona sensible) y la suite
  Feature queda fuera del alcance local.

## Estado

Sin commits y sin verificaciones registradas. No se ejecutó `composer update` ni `install`. `composer.json` tuvo una
edición mínima que se revirtió con `git checkout`. Lo único añadido fue un `git fetch` de la rama de #185.

Aviso para el reintento: `COMPOSER_AUTH` no está definido en el entorno. El plan permite pasarlo solo en el entorno
del comando, con el token de la cuenta `muni-graneros`.
