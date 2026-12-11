# Plan: una receta sin ingredientes rinde 0 en la calculadora (hefesto-app-panaderia)

## Objetivo
Dejar verde el CI de develop y main. Hoy falla `RendimientoDeRecetaTest::test_una_receta_sin_ingredientes_no_produce_nada`
(`Failed asserting that 40.0 is identical to 0.0`, run 47672102292 de main). Decisión de César del 6-dic, vía CEREBRO:
una receta sin ingredientes da **0** en la calculadora, en coherencia con `RegistradorDeTanda`, que ya bloquea registrar
una tanda en ese caso (`recetaSinIngredientes`).

## Diagnóstico
- `api/app/Services/Produccion/CalculadoraDeRendimiento.php:68`: `$rendimientoTanda = (float) $receta->rendimiento_cantidad;`
  informa el rendimiento declarado aunque `$ingredientes` esté vacío. Por eso `rendimiento_tanda` y `rendimiento_total`
  valen 40 para una receta vacía.
- `api/tests/Feature/Recetas/RendimientoDeRecetaTest.php:111-143`: la prueba espera 0.0 y conserva un comentario
  «DECISION DE NEGOCIO PENDIENTE» que ya no aplica.

## Datos de cliente: no
Código genérico de la app de panadería de Hefesto, con pruebas sobre datos sintéticos. No hay datos de clientes ni de la municipalidad.

## Patrones de diseño (Refactoring Guru)
**No**: es una cláusula de guarda en un método existente; ningún patrón aporta nada aquí.

## Reglas del constructor
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- `verificacion.txt` es de solo anexar. Prohibido: Docker, push, `gh`, red, `composer install/update`, `carga-segura`,
  `CARGA_MAX*`, `SKIP_PREPUSH*`, `--no-verify`, `core.hooksPath`, editar la skill o el arnés, leer `.env`.
- Commits: `git -c core.fsmonitor=false commit --only -m '<mensaje en español con el porqué>' -- <rutas>`, con los hooks
  activos y sin Co-Authored-By ni atribución a una IA.
- La suite (PHPUnit con PostgreSQL) corre en el CI de GitHub del PR, que lanza el arquitecto. En local se verifica solo
  con los comandos de abajo: NO se ejecuta PHPUnit (lo dirá el reporte).
- `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`.

## Tarea 1: la calculadora devuelve 0 si la receta no tiene ingredientes
Cambios exactos:
1. En `CalculadoraDeRendimiento::paraTandas`, reemplaza la línea 68 por:
   ```php
   // Una receta sin ingredientes no produce nada: el rendimiento declarado
   // sería pan hecho con nada. RegistradorDeTanda ya bloquea registrar la
   // tanda; la calculadora muestra lo mismo (decisión de negocio, 6-dic-2026).
   $rendimientoTanda = $ingredientes->isEmpty() ? 0.0 : (float) $receta->rendimiento_cantidad;
   ```
   Con eso, `rendimiento_total` (`$rendimientoTanda * $numeroTandas`) también vale 0. No cambies nada más del método.
2. En `RendimientoDeRecetaTest::test_una_receta_sin_ingredientes_no_produce_nada`, cambia el bloque de 6 líneas
   «DECISION DE NEGOCIO PENDIENTE…» por este comentario, y después de la aserción existente
   `assertSame(0.0, $calculo['rendimiento_tanda'])` agrega `$this->assertSame(0.0, $calculo['rendimiento_total']);`:
   ```php
   // Decisión de negocio (6-dic-2026): una receta sin ingredientes rinde 0
   // en la calculadora, igual que RegistradorDeTanda, que no deja registrar
   // la tanda.
   ```
   No cambies el resto de la prueba.

Verificación roja (antes de los cambios):
`bash $S/verificar.sh receta-vacia-rinde-cero 1 --rojo 'php -l api/app/Services/Produccion/CalculadoraDeRendimiento.php && php -l api/tests/Feature/Recetas/RendimientoDeRecetaTest.php && grep -q "ingredientes->isEmpty() ? 0.0" api/app/Services/Produccion/CalculadoraDeRendimiento.php && ! grep -q "DECISION DE NEGOCIO PENDIENTE" api/tests/Feature/Recetas/RendimientoDeRecetaTest.php && grep -q "assertSame(0.0, .calculo\[.rendimiento_total.\])" api/tests/Feature/Recetas/RendimientoDeRecetaTest.php'`

Verificación verde (después): el mismo comando, sin `--rojo`.

Commit: `fix(recetas): una receta sin ingredientes rinde 0 en la calculadora`, con las dos rutas.

## Final
`bash $S/verificar.sh receta-vacia-rinde-cero final 'red-team-fuzzer .'` y
`bash $S/verificar.sh receta-vacia-rinde-cero final 'universal-pattern-detector --with-semgrep .'`.
Escribe `.superpowers/minimax/receta-vacia-rinde-cero/reporte.md` con lo que hiciste, el commit y el resultado de cada verificación,
y deja escrito que PHPUnit contra PostgreSQL **no se ejecutó localmente**: queda para el CI del PR.

## Fuera de alcance
Otros tests, el frontend, la documentación, `RegistradorDeTanda`, las migraciones, push y PR (los hace el arquitecto).

## Sellado sin crítica (6-dic)
Zona no sensible. Re-sellado con `ARQ_CRITICOS=copilot,deepseek`: Copilot en enfriamiento, DeepSeek HTTP 402 (rc=6). Gemini no se usa desde el arnés (orden del 6-dic). Se sella con `ARQ_CRITICA_PLAN=0`; la revisión de MiniMax meticuloso y el CI del PR son la red.

PLAN_LISTO
