# Hallazgos de Codex pendientes (2026-10-29)

Codex hizo las dos revisiones en solo lectura. Las pruebas que dependían del sistema de archivos no corrieron, porque su sandbox no permite escribir en `/tmp`.

## copilot-review-fix (rama fix/copilot-review-lista-blanca): NO instalar todavía
- ALTO: la regex de PII deja pasar `RUT12345678-5`, `123456789-5` (sin guion) y `12.345.678–5` (guion largo). Hay que ampliar la regex y la normalización y, ante la duda, omitir el archivo.
- MEDIO: los lockfiles se saltan `tiene_pii` y las líneas name/version salen literales. Hay que sanear también el resumen.
- MEDIO: el manifiesto registra los bytes del diff original y no los del resumen enviado. Hay que registrar los bytes y el hash de lo que realmente viaja.
- MEDIO: `mkdir -p -m 700` no corrige un directorio que ya existe con 0755. Hay que validar el dueño y los permisos y fallar cerrado.
- Falta probar a fondo: espacios y saltos de línea en rutas, symlinks, submódulos, borrados, cambios de modo y binarios `.php`.

La skill (`config-claude-copilot`, ronda 2) usa la misma regex de RUT. Verificar que su anexo cubra estos formatos.

## M9 (rama feature/rg-m9): integrable, con una ronda menor después
- MEDIO: `universal-pattern-detector:1713-1718`. Las rutas relativas de los `results` de semgrep se resuelven contra el cwd y no contra la raíz. Hay que usar `_ruta_semgrep`.
- MEDIO: `_dirs_ilegibles_git` (UPD:960-976, PD:888-905) no decodifica las rutas citadas de git (`caf\303\251/`). Hay que pasar `-c core.quotepath=off` a ls-files o decodificar los escapes C.
- BAJO: `_no_analizado` no deduplica la misma ruta en forma relativa y absoluta. Solo pasa en llamadas directas.
- Paridad entre los dos detectores: sin divergencias.
