# Reporte: receta-vacia-rinde-cero

**Repo:** hefesto-app-panaderia · **Rama:** `bugfix/claude-receta-vacia-rinde-cero` (base `origin/develop`, c0534e3)
**Fecha:** 2026-12-06 · **Alcance:** 1 tarea

## Qué se hizo

**Tarea 1 — la calculadora devuelve 0 si la receta no tiene ingredientes.**

1. `api/app/Services/Produccion/CalculadoraDeRendimiento.php:69` — en `paraTandas()`, la línea que informaba el
   rendimiento declarado pasó a ser condicional:

   ```php
   $rendimientoTanda = $ingredientes->isEmpty() ? 0.0 : (float) $receta->rendimiento_cantidad;
   ```

   Con eso `rendimiento_tanda` vale 0 para una receta vacía y `rendimiento_total` (el producto por el número de
   tandas) también. No se cambió nada más del método.

2. `api/tests/Feature/Recetas/RendimientoDeRecetaTest.php:123` — en `test_una_receta_sin_ingredientes_no_produce_nada`
   se reemplazó el bloque «DECISION DE NEGOCIO PENDIENTE…» (que quedó obsoleto: la decisión está tomada) por el
   comentario de la decisión de negocio del 6-dic-2026, y se agregó la aserción que faltaba:

   ```php
   $this->assertSame(0.0, $calculo['rendimiento_tanda']);
   $this->assertSame(0.0, $calculo['rendimiento_total']);
   ```

   El resto de la prueba (incluido el corte de `RegistradorDeTanda`) quedó intacto.

La decisión de negocio es coherente con `RegistradorDeTanda`, que ya bloquea registrar una tanda de una receta sin
ingredientes (`recetaSinIngredientes`): la calculadora ya no muestra un rendimiento que el sistema no permite usar.

## Commit

`672eb7b` — `fix(recetas): una receta sin ingredientes rinde 0 en la calculadora`

Rutas: `api/app/Services/Produccion/CalculadoraDeRendimiento.php`,
`api/tests/Feature/Recetas/RendimientoDeRecetaTest.php` (2 archivos, +8 −7). Sin atribución a IA.

## Resultado de cada verificación

| # | Verificación | Rojo | Exit | Resultado |
|---|---|---|---|---|
| 1 | `php -l` de los dos archivos + guarda de la guarda en el código + `grep` del comentario obsoleto + `grep` de la aserción nueva | sí | 1 | **Verde**: el comando falló como debía antes del código (rojo TDD). |
| 1 | el mismo comando, sin `--rojo` | no | 0 | **Verde** tras los cambios. |
| final | `red-team-fuzzer .` | no | 0 | **Verde**: 0 hallazgos ALTO, 0 MEDIO (6 archivos analizados en el diff contra c0534e3). |
| final | `universal-pattern-detector --with-semgrep .` | no | 0 | **Verde**: 0 ALTO, 0 MEDIO, 1 BAJO. |

El único hallazgo es de nivel BAJO: `CalculadoraDeRendimiento::paraTandas` tiene 72 líneas (umbral 50) — «Long Method».
Es un olor **preexistente** (el método ya tenía 69 líneas antes de este cambio) y el plan dice explícitamente «no
cambies nada más del método»; extraer un método o aplicar un patrón de diseño quedó fuera de alcance. Se deja anotado
por transparencia, no requiere acción.

## PHPUnit NO se ejecutó localmente

**PHPUnit contra PostgreSQL no se ejecutó localmente**, según las reglas del plan: la suite necesita PostgreSQL y
corre en el CI de GitHub del PR, que lanza el arquitecto. Localmente solo se verificó con los comandos de arriba
(`php -l` de sintaxis y las guardas de contenido del código y de la prueba). La evidencia de que la prueba
`RendimientoDeRecetaTest::test_una_receta_sin_ingredientes_no_produce_nada` queda en verde es la del CI del PR.

## Fuera de alcance

No se tocaron otros tests, el frontend, la documentación, `RegistradorDeTanda`, las migraciones, ni se hizo push ni PR
(los hace el arquitecto).
