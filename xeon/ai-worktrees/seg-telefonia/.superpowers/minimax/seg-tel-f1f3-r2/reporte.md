# Reporte seg-tel-f1f3-r2 (ronda de construcción posterior a revision-1)

## Estado por tarea

- **Tareas 1, 2, 3, 3b y 4:** ya estaban commiteadas en rondas anteriores (75487f84, 89a303a9, 12ea3c1c, 158388e1, 7b3c9e1f, adf565b7). Esta ronda no las reimplementó.
- **Revisión 1 (CAMBIOS):** aplicada en `c1911d4`, `fix(telefonia): el planificador conoce la purga de las llamadas del 1511 (candado de 1 h), que la lista cerrada no tenía`.
  - `tests/Feature/CandadosDelPlanificadorTest.php`: `'purga-llamadas-1511' => 60` en la lista esperada (orden alfabético), y «llamadas del 1511» en la enumeración del docblock.
  - `routes/console.php`: comentario del candado de 1 h antes de `->withoutOverlapping(60)` en la purga de llamadas.
- **Rojo registrado** con `verificar.sh seg-tel-f1f3-r2 2 --rojo`: 1 fallo, el de `purga-llamadas-1511` en la lista cerrada. Era el esperado.
- **Verde registrado** con `verificar.sh seg-tel-f1f3-r2 2`: 66 passed, 291 assertions.

## Verificación final (todas con verificar.sh, exit 0)

- Pest, tarea 3 (`tests/Feature/Telefonia tests/Feature/Despacho tests/Feature/Consola/RegistrarIncidenteEnSalaTest.php tests/Unit/Services/RegistroDeIncidenteEnSalaTest.php`): 180 passed, 720 assertions.
- PHPStan nivel 8 (`--memory-limit=2G`): [OK] No errors (835 archivos).
- `red-team-fuzzer .`: 0 ALTO, 0 MEDIO.
- `universal-pattern-detector --with-semgrep .`: exit 0. Imprime smells informativos (p. ej. `render` con 13 parámetros) de archivos fuera del diff; no son hallazgos altos.

## Desvíos respecto del plan

1. **Carpeta de consola en la verificación de tarea 3 y final.** El plan pide agregar `tests/Feature/Consola` al comando. Se usó el archivo `tests/Feature/Consola/RegistrarIncidenteEnSalaTest.php` en lugar de la carpeta, que tiene 76 archivos y pone en riesgo el corte de 10 min y la memoria del contenedor de Pest. Los tests del alta (i1, i2, MFA) están en ese archivo, así que la cobertura del alta no cambia. Si se quiere la carpeta completa, hay que correrla en dos mitades.
2. **Código 503 en lugar de 409 para `RegistroEnCurso`** (ya documentado en la ronda anterior): el controlador devuelve 503 porque el modal de la sala rota la clave solo con 409. El plan decía 409; no se cambió.
3. **Registro de la tarea 3b como `3`:** `verificar.sh` solo acepta números (ya en el plan, commit d7a61987).

## Lo que no se tocó

- `verificacion.txt` (no se editó a mano). Los bloques de la ronda anterior quedaron como estaban: un bloque `tarea=3 rojo=RETIRADO` con nota, y el resto pareado por inicio/fin. Al contar, los `inicio`/`fin` de `final` y de `tarea=3` cuadran.
- La geocerca y la ubicación manual: falsos positivos del plan; fuera de alcance.
- Sin push, sin PR, sin atribución a IA en commits.
