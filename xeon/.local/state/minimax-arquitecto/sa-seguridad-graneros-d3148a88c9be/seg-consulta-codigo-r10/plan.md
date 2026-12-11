# seg-consulta-codigo-r10 — #403 vuelve a verde tras traer develop

Worktree `/home/cesar/ai-worktrees/seg-consulta-codigo`, rama `feature/consulta-por-codigo` (PR #403), base = HEAD actual (172011e6, con develop ya mergeado). Sin push: lo hace el arquitecto.

## Diagnóstico

El CI de #403 (run 46566064245, «Pint + Pest») falla en dos grupos de tests. Ambos vienen de reglas que entraron a develop después de que se escribió este PR.

1. **`tests/Unit/MigracionesAditivasTest.php:114`** marca a `database/migrations/2026_11_30_120000_codigos_de_consulta_hash_unico_y_canal.php` por `dropIndex`.
   - Develop exige migraciones aditivas, porque la versión anterior del código sigue sirviendo durante el despliegue y es a la que se vuelve si el despliegue falla.
   - Borrar el índice viejo de `hash` (línea 25) rompe esa regla.

2. **Unos 70 tests de ajustes del panel afirman que la tabla `ajustes` está vacía** y fallan con «Failed asserting that 1 is identical to 0». Algunos ejemplos:
   - `tests/Feature/AjustesDeTerrenoTest.php:85`: `DB::table('ajustes')->count())->toBe(0)`;
   - `AjusteDelCorreoDeTerrenoEnElPanelTest`, `Avisos/AjusteDePlazosPorPrioridadTest`, `PlazosPorPrioridadEnElPanelTest`;
   - `Reportes/DestinatariosDelReporteDiarioTest`, `Reportes/DestinatariosDelReporteDiarioEnElPanelTest`, `Reportes/DestinatariosEnviablesTest`.

   La causa es `database/migrations/2026_11_30_130000_fijar_corte_del_canje.php`: inserta la fila `consulta.canje.corte` en `ajustes` en cada base migrada, incluida `sistema_test`.

   **Decisión del arquitecto:** el corte fijado por migración se queda. Es el diseño aprobado: el día siguiente al despliegue, y después lo ajusta un administrador. Se corrigen los tests: lo que prueban es que **su** acción no guardó nada, no que la tabla esté vacía en términos absolutos.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No. Se corrige una migración y se ajusta una aserción repetida mediante un helper de test compartido (Extract Function).

## Tarea 1 — La migración del hash queda aditiva

1. En `2026_11_30_120000_codigos_de_consulta_hash_unico_y_canal.php`:
   - **quitar** `$table->dropIndex(['hash']);` del `up()`;
   - el `up()` agrega `canal` y `unique('hash')`, y el índice viejo convive con el único;
   - agregar un comentario: «el índice simple viejo se borra en una entrega posterior (regla de migraciones aditivas)»;
   - el `down()` queda con `dropUnique(['hash'])` y `dropColumn('canal')`, **sin** recrear `index('hash')`, porque ya no se borra.
2. **No** agregar la migración a ninguna lista de excepciones de `MigracionesAditivasTest`. La lista anterior al candado está congelada y su test lo comprueba.
3. Comprobar que el nombre del índice único no choque con el simple. Laravel los llama `codigos_de_consulta_hash_unique` y `codigos_de_consulta_hash_index`, que son distintos.

**Verificación (exacta):**

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo-r10 1 '~/bin/carga-segura seg-consulta-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consulta-codigo tests/Unit/MigracionesAditivasTest.php tests/Feature/Consulta'
```

Si `tests/Feature/Consulta` no existe, usar la carpeta real de los tests de este PR. Búscala con `git diff --name-only origin/develop...HEAD -- tests`.

Commit: `fix(consulta): la migración del hash único queda aditiva; el índice viejo se borra en otra entrega`.

## Tarea 2 — Los tests de ajustes miden lo que guarda su acción

1. Listar los afectados:
   - `grep -rn "DB::table('ajustes')->count()" tests`
   - `grep -rn "table('ajustes')" tests | grep -i count`
2. Crear el helper **`ajustesGuardadosSinElCorte(): int`** en `tests/Pest.php`, o en el archivo de helpers de tests que ya use el repo si existe. Cuenta las filas de `ajustes` con `clave <> 'consulta.canje.corte'`. Docblock en español: la fila del corte la siembra una migración en toda base migrada, ver `2026_11_30_130000_fijar_corte_del_canje.php`.
3. Reemplazar en cada test afectado `DB::table('ajustes')->count()` por `ajustesGuardadosSinElCorte()`.
   - **No** tocar ninguna otra aserción.
   - **No** borrar la fila del corte en un `beforeEach`.
   - **No** cambiar la migración del corte.
4. Si algún test compara contra un número mayor que 0 (por ejemplo `toBe(1)` tras guardar), también va por el helper, de modo que el número esperado no cambie.
5. `trazasDeAjustes()` no se toca: la migración inserta con `DB::table`, sin traza. Si algún test de trazas falla, reportarlo en `reporte.md` sin parcharlo.

**Verificación (exacta):**

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-consulta-codigo-r10 2 '~/bin/carga-segura seg-consulta-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consulta-codigo tests/Feature/AjustesDeTerrenoTest.php tests/Feature/AjusteDelCorreoDeTerrenoEnElPanelTest.php tests/Feature/Avisos tests/Feature/PlazosPorPrioridadEnElPanelTest.php tests/Feature/Reportes'
```

Si el grep del punto 1 encuentra archivos fuera de esas rutas, agregarlos **al final** del mismo comando.

Commit: `test(ajustes): los tests del panel cuentan lo que guarda su acción, sin la fila del corte sembrada por migración`.

## Verificación final

- `verificar.sh seg-consulta-codigo-r10 final '~/bin/carga-segura seg-consulta-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-consulta-codigo tests/Unit tests/Feature/AjustesDeTerrenoTest.php tests/Feature/AjusteDelCorreoDeTerrenoEnElPanelTest.php tests/Feature/Avisos tests/Feature/PlazosPorPrioridadEnElPanelTest.php tests/Feature/Reportes tests/Feature/DocumentacionAlDiaTest.php'`
- `verificar.sh seg-consulta-codigo-r10 final '~/bin/carga-segura seg-consulta-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-consulta-codigo-r10 final 'red-team-fuzzer .'`
- `verificar.sh seg-consulta-codigo-r10 final 'universal-pattern-detector --with-semgrep .'`

**Reglas de ejecución:**
- Comandos en primer plano.
- Repetir un comando fallido **idéntico**.
- **Nunca** editar `verificacion.txt` a mano.
- No cambiar `CARGA_MAX_TRABAJOS`.
- No dejar nada sin commitear fuera de `.superpowers/`.

Si `DocumentacionAlDiaTest` falla por la cantidad de pruebas del README:
1. Actualizar el número de `README.md`, en la línea `make test  # suite Pest (N+ pruebas)`.
2. Usar el conteo que da `find tests/Feature tests/Unit -name '*.php' -print0 | xargs -0 grep -cE '^\s*(it|test)\(' | awk -F: '{s+=$2} END{print s}'`.
3. Commitearlo con su propio mensaje.

## Fuera de alcance

Código de la app; la migración del corte; otros tests; push, PR y merge.

## Crítica del plan

Corrección de compatibilidad con reglas nuevas de develop. Se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
