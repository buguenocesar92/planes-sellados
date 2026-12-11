# Bloqueo: el plan choca con `tests/Feature/CiSinXeonTest.php`

No hay ningún cambio hecho: el árbol sigue limpio y `verificacion.txt` no existe.

## Qué difiere del plan

La Decisión 5 borra `desplegar.yml` y `migrar.yml`. Un test que **no está en las rutas permitidas** exige que existan, byte a byte:

- `tests/Feature/CiSinXeonTest.php:30-33`: `CI_SIN_XEON_DESPLIEGUE` fija el `sha256` de `desplegar.yml` y de `migrar.yml`.
- `tests/Feature/CiSinXeonTest.php:80-87`, «los workflows son exactamente los cuatro de CI más los dos de despliegue»: compara el listado de `.github/workflows/` con los cuatro de CI más esos dos. Con `imagen.yml` añadido y los otros dos borrados, falla.
- `tests/Feature/CiSinXeonTest.php:98-103`, «el despliegue sigue en el runner de la isla, sin cambios»: lee ambos archivos y espera `['self-hosted', 'isla-hefestocotizador']`. Falla al no existir.

Eso rompe tres casos de `tests/Feature`. El plan pide `pest tests/Feature` en 0, y la verificación final de rutas (`git diff --name-only … | grep -vxE …`) no admite `CiSinXeonTest.php`.

## Otras referencias a los workflows borrados, también fuera de las rutas permitidas

- `.github/actionlint.yaml:1-5` declara las etiquetas `isla-hefestocotizador` y `isla-hefestoscaffold`. No rompe `actionlint imagen.yml`, pero queda obsoleto.
- Los comentarios de `docker-compose.prod.yml:5` y `:29`, `README.md:88-89` y `.env.example:68` nombran `desplegar.yml` y `migrar.yml`. El plan prohíbe tocar `docker-compose.prod.yml`.
- `tools/security/check-workflow-policy.sh:57` solo comenta la política; no hace falta cambiarlo.

## Qué hace falta para seguir

Que el arquitecto elija una de estas dos:

1. Añadir `tests/Feature/CiSinXeonTest.php` a las rutas permitidas, con la instrucción de quitar `CI_SIN_XEON_DESPLIEGUE` y el caso «despliegue sigue en el runner de la isla». El listado esperado pasaría a los cuatro de CI más `imagen.yml`. También hay que ampliar la regex de la verificación final de rutas.
2. Decidir otra cosa para esos tres casos.

Opcionalmente, permitir `.github/actionlint.yaml` (quitar las etiquetas `isla-*`) y `README.md`.

Me detengo aquí, sin tocar nada, hasta tener respuesta.
