1. [REPETIDO] `tests/Unit/ImagenEnMinusculasTest.php:95-97`: el test excluye cualquier referencia que contenga `$`, no solo expresiones `${...}`. Así no detectaría una imagen dinámica con mayúsculas. Corrección: analizar únicamente referencias de imagen y excluir solo `${...}`; las referencias restantes deben compararse contra `strtolower()`.

2. [REPETIDO] `.github/workflows/imagen.yml:77-95`: en `construir`, el paso que define `IMAGEN` no es el primero, aunque el plan lo exige explícitamente. Corrección: mover “Nombrar la imagen en minúsculas” al índice 0 y conservar la validación de CI antes del checkout/build; actualizar el test existente para comprobar esa garantía material.

VEREDICTO: CAMBIOS
1. [REPETIDO] `tests/Unit/ImagenEnMinusculasTest.php:95-97`: el test excluye cualquier referencia que contenga `$`, no solo expresiones `${...}`. Así no detectaría una imagen dinámica con mayúsculas. Corrección: analizar únicamente referencias de imagen y excluir solo `${...}`; las referencias restantes deben compararse contra `strtolower()`.

2. [REPETIDO] `.github/workflows/imagen.yml:77-95`: en `construir`, el paso que define `IMAGEN` no es el primero, aunque el plan lo exige explícitamente. Corrección: mover “Nombrar la imagen en minúsculas” al índice 0 y conservar la validación de CI antes del checkout/build; actualizar el test existente para comprobar esa garantía material.

VEREDICTO: CAMBIOS
