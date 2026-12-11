# spaudit-corregido: anonimato por huellas (r3, 2-dic)

- Carril solo Claude (datos de cliente): construyó sonnet, revisó y aprobó Claude (opus). Ningún otro proveedor vio el código.
- Qué: el probador de anonimato deja de llevar la lista de términos en el código; usa una lista de huellas no versionada, comprueba que no entre a git (`ls-files`) y agrega `diff`; tests nuevos (12) y suite completa (46) en verde; escáneres locales sin semgrep en 0.
- Evidencia: el r2 quedó con un bloque de verificación abierto (corte de 10 min del Bash headless esperando carga-segura); r3 con el mismo código re-registró los verdes del plan.
- **No publicado.** La historia anterior a 3f386bb tiene los términos en claro: el plan exige publicar SIN esa historia (commit huérfano o repositorio nuevo con el árbol final). Esa forma la decide César. Antes del commit aplastado, el orquestador debe borrar con `shred -u` los archivos sin seguimiento de `.superpowers/` que contienen la lista base64 y comprobar el índice.

## Publicación (3-dic)
Commit huérfano `95cc59e` (decisión de César) en la rama `bugfix/claude-anonimato-huellas-publicacion` de
`buguenocesar92/spaudit-corregido`, sin historia previa. `probar_anonimato.py todo` en verde antes del push. Las copias
sin versionar con la lista codificada (`auditoria-anonimizar/plan.md` y `probar_anonimato.py`) se borraron con `shred -u`;
el índice quedó vacío. No hay PR posible (sin historia común con main): integrar a main lo decide César.
