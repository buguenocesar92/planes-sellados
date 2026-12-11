# Pedido de revisión — resolución del conflicto del merge 15803633 en #212 (4-dic)

Solo lectura. Revisa SOLO la resolución del conflicto, no el resto del merge.

- Merge: `15803633` (padres: 63426d8f = rama #212, y origin/develop con #231, #196 y #224).
- Único conflicto: `phpstan.neon`, bloque `scanDirectories` dentro de «sólo-en-el-scaffold».
  - La rama (#212, módulo comun) escaneaba Chile, Core, Crypto y StateMachine de `packages/hefesto-php/src`.
  - develop (módulo POS) escaneaba Chile y Core.
  - Resolución: la unión de los cuatro (incluye los dos de POS), con un comentario que nombra los dos módulos. `Declarativo` y `Testing` siguen sin escanearse, por el `ignoreErrors` de `tools/motor-declarativo/runtime-php.php`.
- Comandos: `git show 15803633 -- phpstan.neon`, `git diff 63426d8f 15803633 -- phpstan.neon` y `git diff 15803633^2 15803633 -- phpstan.neon`.
- Evidencia: PHPStan del árbol fusionado dio `[OK] No errors`.

Comprueba que la resolución conserva lo que necesitan los dos lados, que no deja un `ignoreErrors` sin uso, que no escanea de más (Declarativo y Testing) y que no quedan marcadores de conflicto.
No objetes estilo. Última línea exacta: REVISION: APROBADO o REVISION: CAMBIOS.
