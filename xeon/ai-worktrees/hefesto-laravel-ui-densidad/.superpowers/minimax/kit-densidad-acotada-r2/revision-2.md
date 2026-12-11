He revisado el diff, los commits, la verificación y el código real de las cuatro tareas. Las cuatro cumplen el plan y el único ítem de la revisión 1 quedó resuelto. Ningún ítem bloquea: hay dos desviaciones menores que dejo anotadas abajo.

**Revisión 1.** Su único ítem era la comprobación remota de la tarea final, que salía con 1. Ahora sale con 0 (`verificacion.txt:592-623`): el commit del PR coincide con HEAD, «Bancos de navegador» y «Pint + PHPStan + Pest» están en `pass`, y «CI listo» también. El rojo anterior se debía a la base vieja. La fusión de `develop` (`2d0b554`) lo corrigió, y `db6412a` devuelve la entrada de densidad a `[Sin publicar]`, que es justo lo que exige `DocumentacionDeDensidadTest`.

**Las cuatro tareas, comparadas con el plan:**
- **Tarea 1:** `tests/NombresGlobalesDePruebasUnicosTest.php:34-283` tiene el contrato del plan. El duplicado sembrado a propósito falla con el mensaje exacto («función reglasconselector en EspaciadoYDensidadTest.php:44, ZzNombreRepetidoTemporal.php:2»), y el verde da 7 passed (14 assertions), como estaba medido.
- **Tarea 2:** `tests/EspaciadoYDensidadTest.php:60-75` es literal al plan. El `:root` duplicado sembrado falla con «filament: los doce tokens van en UN solo :root sin media… actual size 2». La hoja queda restaurada y el verde da 40 passed (826 assertions).
- **Tarea 3:** los cinco reemplazos de `tests/EspaciadoYDensidadNavegadorTest.php` (`:14-16`, `:69-70`, `:77-79`, `:108-111`, `:135`) y los cuatro de `tests/navegador/espaciado-y-densidad.py` (`:14-16`, `:23-24`, `:93-97`, `:120-125`) son literales. Los valores esperados salen de `ESCALA`/`COMPACTA` y el umbral es `256 * count(motoresDeBancos())`. El conteo del filtro da 22→21 con una sola coincidencia. El verde da 21 passed (162 assertions) y el banco pasa en CI.
- **Tarea 4:** la regla de `DESIGN.md:161-164` es idéntica a la de «Fuera de alcance». El rojo cae por la frase, el verde da 27 passed y el filtro final da 99→96, con exactamente las tres pruebas de `DensidadDeTablaTest`.

**Seguridad:** no encontré nada. Solo cambian pruebas y documentación. Las carpetas temporales tienen nombre aleatorio y se borran en `finally`, el candado ignora enlaces simbólicos y archivos fuera de su directorio, y no hay secretos. Los dos escáneres de seguridad no dieron ningún hallazgo alto.

**Lo que cambió fuera del plan, que no bloquea:**
1. **Dos commits que el plan no pedía, ambos sobre sus propios archivos de prueba.**
   - `a68fc22` hace que `namespace { }` vuelva al espacio global y cuenta como globales las funciones declaradas dentro de métodos (`NombresGlobalesDePruebasUnicosTest.php:50-54, 74-77, 285-349`). Es más correcto en PHP y la suite completa pasa en CI sin falsos positivos.
   - `574be4a` agrega `pruebasDeDensidadQueFaltan()` y su propia prueba (`DocumentacionDeDensidadTest.php:39-63, 142-180`). Con `$lectores = []` no cambia nada hoy.

   Las dos endurecen lo que pide el plan, sin tocar código del paquete.
2. **La fusión de `develop` trae cambios en `.github/`, `resources/css/` y `src/`.** Vienen de PRs ya fusionados en `develop` (#18, #25, #27, #28, #29, #34, la versión 0.4.0), no de esta ronda. Los commits propios de r2 solo tocan `tests/`, `DESIGN.md` y `CHANGELOG.md`. Por eso la comprobación `git diff --quiet deda85d -- resources/ .github/` (`verificacion.txt:475`) ya no se cumple tal cual en HEAD: el criterio ahora hay que leerlo contra `develop`.

**Observaciones sobre el proceso:**
- **Rojo de la tarea 2 (`verificacion.txt:90`):** MiniMax agregó `&& exit 1; exit 0`, que el comando literal del plan (`plan.md:446`) no trae. Además lo corrió con la aserción ya escrita, así que lo registrado prueba que el defecto sembrado cae, no el hueco previo («2 passed»). Ese hueco quedó medido en el plan y la aserción es nueva en `2a4303a`, así que la evidencia es suficiente. Rehacerlo exigiría sembrar el defecto a mano, y el plan lo prohíbe.
- **Avisos de `comm` (`:205-207`, `:349-351`):** dicen que la entrada «no está en orden ordenado». La igualdad se cumple igual. Para próximos planes conviene fijar `LC_ALL=C` en `sort` y `comm`.
- **Pendientes del arquitecto antes del merge** (`plan.md:745-749`): revisar que no quede «(0 assertions)» en la verificación y revisar a mano las capturas del artefacto de bancos de este HEAD. No le tocaban al constructor.

VEREDICTO: APROBADO
