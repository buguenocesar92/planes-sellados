# Reporte del constructor: scaffold-tema-kit-linea-r2

## Tareas
- T1 (`72ddadd7`): lista blanca del tema (`Tema`) y script `ScriptDelTema` (`CODIGO` y `hashCsp`), con los tests `TemaTest` y `ScriptDelTemaTest`.
- T2 (`c69089b9`): el sitio público lleva el script del tema con nonce y hash en la CSP; el HTML y el ETag no cambian con la cookie; `encryptCookies` excluye `hf-tema`.
- T3 (`693bc444`): ruta POST `/tema` que guarda `hf-tema` por lista blanca, y `data-hf-theme` en la cáscara privada.
- T4 (`99f86d50`): sección «Tema» en `.ai/rules/sitio-publico.md`.

## Notas
- r2: solo cambiaron los dos comandos de verificación del plan (`grep -qi throttle` en T3 y el grep de `CARGA_MAX` de la verificación final, que ya no se cuenta a sí mismo). El código es el de r1.
- `tests/Feature/TemaGuardadoTest.php` importa `PreventRequestForgery` y `Route` con `use` en vez del nombre completo, por el formato que impone Pint. No cambia lo que se prueba.
- El reporte lo escribió el arquitecto (10-dic) con lo que mostraban `git show --stat` y `verificacion.txt`, a pedido de `revision-1.md`.

## Verificaciones (`verificacion.txt`, líneas `### VERIFICAR fin`)
- tarea=1, 2, 3 y 4: `exit=0`.
- tarea=final: 4 bloques, `exit=0` en cada uno.
- Los tests de `tests/Feature` y el paso final 5 corren en la CI de la PR.
