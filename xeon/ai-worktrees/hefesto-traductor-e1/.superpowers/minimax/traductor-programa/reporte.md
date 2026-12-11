# Informe — carril 3c-1: programas de efectos y su ejecutor

Plan: `.superpowers/minimax/traductor-programa/plan.md` (sellado). Worktree
`/home/cesar/ai-worktrees/hefesto-traductor-e1`, rama `feature/traductor-e1`, base `a8af8753`.
Sin push, sin PR, sin merge (fuera de alcance).

## Qué quedó

Las seis tareas del plan, con su commit:

| Tarea | Qué dejó | Commit |
|---|---|---|
| 1 | Expresiones en modo programa: literales de objeto, `...`, `nuevo_id()`, locales como identificadores libres, `clave_repetida`; `Js::objeto` en el runtime | `98b570fe` |
| 2 | Contrato: `operacion.programa` y `consulta.programa` en el esquema, espejo TypeSpec, validador S8 en PHP (`AnalizadorDePrograma`) y en Python (`programa.py`), corpus de 12 inválidos | `9cf2abe2` |
| 3 | Ejecutor de programas (`Ejecutor`) y emisor (`ProgramasEmitter`), con el módulo `Programas.php` generado | `1bb8cbc2` |
| 4 | Medidor de programas contra dorados (`Medidor::medir`) | `85290cc4` |
| 5 | Prueba real del POS: fixtures del lector, `programas.json` escrito a mano y `ProgramaPosTest` | `488b9688` |
| 6 | Cierre: verificación completa, escáneres y este informe | (este commit) |

Commit de corrección, en el cierre:

- `65f502aa` — `fix(traductor): una consulta clona los argumentos que recibe` (ver «Desviaciones»).

El plan del carril siguiente (`a858ebed`) ya estaba en la rama; no lo toqué.

## Verificación por tarea

Cada comando del plan se corrió con `verificar.sh`; el código de salida real está en
`verificacion.txt`. Cada tarea tuvo su rojo (`--rojo`, exit 2 = el test falló como debía) y su verde
(exit 0).

| Tarea | Comandos | Resultado |
|---|---|---|
| 1 | suite `Expresiones` (rojo y verde), suite `Operaciones` | 0 / 0 / 0 |
| 2 | `ContratoTest` (rojo y verde), pytest (rojo y verde), suite `Traductor`, JSON del corpus | 0 en todos |
| 3 | `EjecutorTest` (rojo y verde) | 0 |
| 4 | `MedidorTest` (rojo y verde), suite `Programas` | 0 |
| 5 | `ProgramaPosTest` (rojo y verde), suite `Traductor` | 0 |
| 6 | suite `Generador`, PHPStan, Pint, pytest, mypy, ruff, bandit, los dos escáneres y las cuatro comprobaciones de cierre | ver «Cierre» |

## Segunda corrida (2 de diciembre de 2026): el cierre de la verificación

La sesión anterior murió con el proceso a mitad del cierre: en `verificacion.txt` quedaban **dos
bloques interrumpidos** de `ruff format --check` (el `inicio` escrito y el `fin` nunca, porque el
proceso murió con la sesión). Con esos dos bloques, la compuerta de entrega marca «verificación
interrumpida» y el trabajo no avanzaba.

Qué se hizo, con la convención que el propio archivo ya usaba dos veces (líneas 8025 y 8028):

- Se retiraron los dos bloques con `### VERIFICAR-RETIRADO` más su `### VERIFICAR fin … exit=143`,
  **sin borrar ninguna línea de salida**. El 143 es el código de un proceso terminado por SIGTERM,
  que es lo que ocurrió (el `verificar.sh` no llegó a escribir el `fin` porque murió con la sesión);
  la corrida nueva es la evidencia que manda.
- Se repitió el comando con `verificar.sh`: `ruff format --check` → «45 files already formatted»,
  exit 0.

Con las reglas nuevas de carga (en el Xeon no se corren suites completas ni builds pesados), la
verificación se hizo **punctual**, sobre el código final:

| Comando | Resultado |
|---|---|
| `pest tests/Generador/Traductor/Programas/ProgramaPosTest.php` | 7 pruebas, 17 aserciones, exit 0 |
| `pest tests/Generador/Traductor` | 1679 avisos, 3430 aserciones, exit 0 |
| `pytest tests/traductor/test_traductor_programa.py test_traductor_contracts.py` | 149 pasaron, exit 0 |
| `ruff format --check src/hefesto_data/traductor tests/traductor` | 45 archivos ya formateados, exit 0 |
| `bandit -q -r src` | exit 0 (los avisos de `nosec` son de `oraculo/sandbox.py`, fuera de alcance) |
| `red-team-fuzzer .` | 0 ALTO, 0 MEDIO, exit 0 |
| `universal-pattern-detector --with-semgrep .` | 0 ALTO, 0 MEDIO, 186 BAJO, exit 0 |
| las cuatro comprobaciones de cierre | exit 0 en las cuatro |
| `comprobar-entrega.sh` (compuerta) | exit 0, sin motivos |

La **suite completa** del generador (`pest --testsuite=Generador`: 2700 avisos, 11 225 aserciones,
303,91 s) ya está registrada en verde en `verificacion.txt` y corrió **después** del último cambio de
código (`65f502aa`, 19:39:47), o sea que cubre el código que queda. No se repitió en el Xeon; la
suite completa corresponde a GitHub Actions.

Sobre el CI: los catorce workflows del repo tienen el selector `vars.RUNNER_CI == 'xeon'` (si está
puesto, el job corre en el runner propio del Xeon; si no, en `ubuntu-24.04` de GitHub). **La variable
no está definida en el repo**, así que hoy ningún workflow carga el Xeon. Ningún job necesita KVM ni
una caché local: usan servicios de MariaDB y Postgres y las cachés de Composer, cargo y
wasm-bindgen-cli, que existen en los runners de GitHub. El job pesado es `integracion-nucleo.yml`
(genera un proyecto con los tres flags y lo prueba de punta a punta): funciona en GitHub, pero
consume minutos de la cuenta personal.

## Prueba real del POS

`tests/Generador/fixtures/traductor/programa/pos/` versiona el IR y el módulo del lector (sha256
verificados byte a byte), los 36 dorados y `programas.json`. `ProgramaPosTest` los reproduce todos:

- Operaciones: `cash` 6/6, `close` 7/7, `open` 11/11, `settings` 2/2 — **26 de 26**.
- Consultas: `expected` 9/9, `tenders` 1/1 — **10 de 10**.

## Correcciones a `programas.json`

**Ninguna.** El archivo es byte a byte el que trae el plan: la transcripción de `lib/pos.ts` y
`lib/advanced.ts` reproduce los 36 dorados sin tocar una línea.

## Desviaciones y límites

1. **Corrección en el cierre (no estaba en el plan).** El plan dice que `Ejecutor::consulta()`
   «clona estado y argumentos», pero el código solo clonaba el estado: un programa de consulta que
   escribiera en un parámetro mutaba los objetos del dorado que el medidor dice no tocar. Se corrigió
   (`65f502aa`) con su test («una consulta no modifica los argumentos que recibe»), que se ve rojo sin
   la corrección. No cambia ningún resultado: los 36 dorados del POS siguen coincidiendo.
2. **Carrera de `/tmp` entre sesiones (preexistente, fuera de alcance).** La primera corrida de la
   suite `Generador` en el cierre falló en `UsarPaqueteCompartidoOrdenaImportsTest`, con
   «The path /tmp/scaffold-imports-…/PerformanceBenchmarkTest.php is not readable». La causa es el
   `afterEach` de ese test: borra **todos** los `/tmp/scaffold-imports-*`, así que otra sesión del
   mismo repo corriendo la misma suite (el host tenía 8 trabajos en paralelo) le borró el temporal
   a esta corrida. El test pasa aislado y el carril no toca `tools/`, ese test ni
   `tests/Feature/PerformanceBenchmarkTest.php` (`git log base..HEAD` sobre esas rutas sale vacío).
   No se corrigió porque está fuera del alcance del plan; se reporta.
3. **Bloques interrumpidos en la evidencia (corrigido en la segunda corrida).** El cierre quedó a
   medias: dos bloques de `ruff format --check` con `inicio` y sin `fin`. Se retiraron con la marca
   `VERIFICAR-RETIRADO` que el propio archivo ya usaba, sin borrar salidas, y el comando se repitió
   en verde. Ningún otro bloque se tocó y la salida anterior se conserva íntegra.
4. **Límites heredados del plan**, ya escritos en `docs/traductor/programa.md`: `para` recorre una
   copia; un local que guarda una lista es una copia; todo corre en memoria y no sobre las tablas; la
   comparación es por JSON canónico con las listas en orden; esparcir o fundir una lista o un texto,
   `para` sobre un texto y asignar una propiedad a una lista dan `ErrorDeTipoJs` donde JavaScript no
   fallaría; `const` y `let` no se distinguen; `null` e indefinido se comparan iguales; en una consulta
   `entrada` y `actor` son indefinidos; la recursión de consultas se corta a 32 niveles; el validador
   Python solo revisa el léxico de las expresiones; la idempotencia y el `upgrade` del POS están
   escritos en cada programa y el lector aún no los emite (carril 3c-2).
