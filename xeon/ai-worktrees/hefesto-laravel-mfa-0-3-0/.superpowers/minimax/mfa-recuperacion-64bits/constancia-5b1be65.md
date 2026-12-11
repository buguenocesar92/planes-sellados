# Constancia sobre el commit 5b1be65 (respuesta al hallazgo 2 de revision-1.md)

El commit 5b1be65 («saca .superpowers del control de versiones») NO lo hizo el constructor. Lo hizo el arnés del
arquitecto (la sesión Claude del carril mfa) por orden escrita de dev-8c (2-dic). Esa orden dice: «No `.superpowers/`
en PRs; nunca `git add -f` de planes; si un PR los lleva, sacarlos con `git rm -r --cached` en un commit propio».

Fue `git rm -r --cached`: los planes de todos los slugs y `.superpowers/minimax/siguientes.md` siguen en disco, sin
seguimiento de git. MFA-W11 y W16 siguen en `.superpowers/minimax/siguientes.md`.

No se revierte.
