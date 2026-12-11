# Pedido de revisión de código — nucleo-caja-r5c (a2aacc35), 4-dic

Solo lectura, otra casa: construyó Sonnet (Claude) por opción B; revisa Codex (no Opus, misma casa).
- Diff: `git show a2aacc35` (solo tests/Generador/Modulos/Caja/Arranque.php).
- Plan y evidencia: `.superpowers/minimax/nucleo-caja-r5c/plan.md` y `verificacion.txt`
  (rojo 3 failed por su motivo; verde 95 casos, 0 fallos; PHPStan y pint en 0).
- Causa: `new ClassLoader(base_path('vendor'))` + `register(true)` reemplazaba al cargador de Composer en
  `getRegisteredLoaders()` (clave vendorDir), y desaparecían `Illuminate` y `App\` (fallo de CI en #226,
  Caja/Arranque.php:46).

Verifica que el arreglo corrige la causa, que los tests de Comun/ArranqueNoDesplazaAComposerTest y
Requerimientos/AutoloadDelModuloTest detectarían la regresión, y que no hay otro `new ClassLoader(` con vendorDir en tests/.
No objetes estilo. Por hallazgo: qué, archivo:línea, por qué, corrección.
Última línea exacta: REVISION: APROBADO o REVISION: CAMBIOS.
