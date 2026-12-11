# Reporte: req-portal-defectos

Siete tareas, un commit local por tarea (sin push). Verificación en `verificacion.txt`.

## Desviaciones del plan
1. **Tarea 1**: con el cast, `PortalListadoTest` («el conteo del listado usa la misma regla…») fallaba porque creaba
   una clarificación con `respuesta => ''` vía modelo y ahora se cifra. Se siembra esa fila con `DB::table` (fila
   heredada), sin cambiar las aserciones.
2. **Tarea 6**: `tests/seguimiento.test.tsx` mockeaba `listar` con arreglos; pasa a la forma `PaginaDeRequerimientos`.
3. **Tarea 7**: `sesion.test.tsx` usa `new URL(..., import.meta.url)` que en jsdom no es `file:`; se lee el layout con
   `join(process.cwd(), 'src/layouts/PortalLayout.astro')`. Mismas aserciones.
4. Tarea 5: `enviando` de `PasoDescribir` pasa a opcional (el test del plan no lo pasa).

## Pendiente / no verificado en local
- Suite completa de Pest, PHPStan completo y `npm run build` (regla del 2-dic): los corre el CI. PHPStan sí corrió por el hook
  de pre-commit sobre los archivos de cada commit (OK).
- El portal no tiene job de CI (Diagnóstico 10): avisar a César.
- `universal-pattern-detector` propone «Command» (nivel BAJO) en un par de archivos; no se sigue (el plan decidió que no amerita patrón).
