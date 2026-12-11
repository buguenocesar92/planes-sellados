# Bloqueo i141-fix-stepup-mfa-r4 — push cortado por strix-guard (10-dic-2026)

Construcción completa (3 commits sobre f425e822: 2b64e6c5, 159875f5, b95a9ab2), verificaciones en verde y revisión
Opus APROBADO (revision-1.md). El push de la rama `fix/import-stepup-mfa` lo rechaza el pre-push (strix-guard,
gitleaks 8.30.1, reglas por defecto) sobre `b95a9ab2 --not --remotes=origin`:

    [generic-api-key] tests/Generador/Importador/Emisores/CredencialesModeloTest.php:154 — valor redactado (x4)

Son valores sintéticos de un test (`'api_key' => 'clave-sintetica-…'`) que vienen de commits anteriores de la rama
(d34ec432, c1d272ed: carril credenciales-r2), no de este plan. Están en la historia: cambiar el archivo no los saca.
No se rodea el hook. Salida propuesta (plan rN sellado o decisión de César): huellas en `.gitleaksignore` con su
justificación escrita y actualizar `tests/Feature/GitleaksIgnoraSoloElFixtureDeObsidianTest.php`, que fija la lista
exacta. Mismo caso que `r7-whatsapp-r5` en el worktree hefesto-r7-whatsapp-r3 (mismo repo): conviene resolverlos juntos.
Sin push no hay PR ni CI.


## Desbloqueo (10-dic, slug gitleaks-huellas-sinteticas)

La PR Hefesto-spa/hefesto-scaffold#270 (rama `fix/gitleaks-huellas-sinteticas`, PR a `develop`, sin merge: zona
sensible, decide César tras la confirmación de otra casa) agrega a `.gitleaksignore` las huellas de esta rama:
- `d34ec432…:tests/Generador/Importador/Emisores/CredencialesModeloTest.php:generic-api-key:154`
- `1a811ee2…:tests/Generador/Importador/Emisores/CredencialesModeloTest.php:generic-api-key:154` (el escaneo del hook sobre `b95a9ab2 --not --remotes=origin` reporta esta, no c1d272ed)
gitleaks lee `.gitleaksignore` desde el árbol de trabajo que hace push: esta rama se desbloquea al **fusionar
`develop` después de que se fusione la #270**. No se cambió código en esta rama.
