# Nota del arquitecto (10-dic): evidencia del CI sobre 610c2ae

- `ci-github.sh` sobre `610c2ae` (punta de la PR #146): 5/5 checks verdes, exit 0 (corrida 48638307188).
- `evidencia-ci.sh` (literal del plan) sale 1 sin mensaje: el log de `gh run view --log` trae los códigos ANSI como
  texto literal `^[[…m` (no como byte ESC), así que su `sed 's/\x1b…//'` no los quita y el `awk` nunca encuentra
  `PASS +Tests.Unit.DespliegueExigeEnvironment`. Es un defecto del script de evidencia, no del código.
- `evidencia-ci-ansi-literal.sh` es la misma lógica con un segundo `sed` para la forma literal; sale 0:
  bloque `PASS Tests\Unit\DespliegueExigeEnvironmentProduccionTest` con 3 `✓` («instalan: solo desplegar»,
  «instalar exige produccion», «CI sin environment»), ningún `⨯`, ningún FAIL de regresión.
- El rojo de `ci-github.sh` sobre `f832cf0` fue el paso «Auditoría de dependencias (composer audit)» (14 avisos en
  guzzle, laravel/framework y carbon), resuelto por #148 mezclado en `610c2ae`.
