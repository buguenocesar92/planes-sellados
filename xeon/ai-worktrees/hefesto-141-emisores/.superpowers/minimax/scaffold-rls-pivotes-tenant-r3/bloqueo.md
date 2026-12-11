

## Desbloqueo (10-dic, slug gitleaks-huellas-sinteticas)

La PR Hefesto-spa/hefesto-scaffold#270 (rama `fix/gitleaks-huellas-sinteticas`, PR a `develop`, sin merge: zona
sensible, decide César tras la confirmación de otra casa) agrega a `.gitleaksignore` las huellas de esta rama:
- `d34ec432…:tests/Generador/Importador/Emisores/CredencialesModeloTest.php:generic-api-key:154` (ya la trae el commit 53aaae04 de esta rama; sin hallazgos propios adicionales). Al fusionar develop, `GitleaksIgnoraSoloElFixtureDeObsidianTest.php` (y quizá `.gitleaksignore`) irá a conflicto: tomar la versión de develop, que es superconjunto.
gitleaks lee `.gitleaksignore` desde el árbol de trabajo que hace push: esta rama se desbloquea al **fusionar
`develop` después de que se fusione la #270**. No se cambió código en esta rama.
