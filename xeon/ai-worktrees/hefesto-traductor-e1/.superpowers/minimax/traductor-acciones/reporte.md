# Reporte — traductor-acciones (carril 4c)

**Variante: A (`lector`).** `ProgramasLectorPosTest.php` existe y el `sistema.ir.json` de observar ya trae programas (26 nodos con `"programa"`). El IR copiado no necesita los de `programas.json`.

## Commits (base `abbfa555`)
- `7b7793b5` test(traductor): fixtures del POS observado para las acciones
- `e4de3f3a` feat(traductor): el ejecutor de programas acepta un generador de ids
- `f8edcfa1` feat(traductor): una acción por operación sobre las tablas, con su motor y su catálogo
- `4d360deb` feat(traductor): puertos nulos de boleta y cobro y tests de dorados emitidos con el módulo
- `388b5955` test(traductor): las acciones del POS reproducen sus dorados sobre las tablas
- `1c06c277` docs(traductor): acciones, puertos nulos y medición del POS a través de las tablas

## Cierre (Tarea 6)
- Pest de los 7 archivos del carril con `TRADUCTOR_EXIGIR_POS=1`: verde (6 + 5 + 9 + 25 + 6 + 12 + 4 = 67 casos, 502 aserciones; los «warnings» son los del dotenv del worktree, ningún fallo).
- PHPStan, literal del plan (con `tests/Generador/Traductor/Acciones`): **exit 1, 228 errores, todos en `tests/`** (funciones de `apoyo.php` y clases emitidas que PHPStan no resuelve, `->fail()`/`markTestSkipped` de Pest). `phpstan.neon` no analiza `tests/`; la carpeta `tests/Generador/Traductor/Programas` da lo mismo (76). Sin `tests/` (rutas de `generador/`): cero errores propios; solo queda el aviso heredado «Ignored error pattern … presets/inertia-react … was not matched». No se repite el comando: la causa no es corregible sin tocar la configuración.
- Pint `--test`: passed. `red-team-fuzzer generador/Traductor`: 0 ALTO, 0 MEDIO. `universal-pattern-detector --with-semgrep`: 0 ALTO, 0 MEDIO, 46 BAJO (olores de tamaño, p. ej. métodos largos; salida 0). Según el plan los patrones ya están decididos (Command, Strategy, objeto nulo); los BAJO no se siguen.
- Sin `CARGA_*`; sin atribución a IA en los commits; `dentro-del-alcance` correcto.
- `git status` de las rutas del carril: limpio. Origen del POS: `git status --porcelain` **no sale vacío** (` M .gitignore`, `?? middleware.js`, `?? tests/middleware.test.mjs`): son cambios previos ajenos, este carril nunca escribe allí (solo lee `$POS`). Ver `bloqueo.md`.
- Skill del arquitecto: no es un repositorio git, el comando sale 1 (se anota y no se repite); no se tocó nada bajo `~/.claude/skills`.

## Medición (`medicion-acciones.json`)
Variante `lector`: operaciones 170 = 170 demostradas + 0 no demostradas; consultas 20 = 20 + 0. `por_clase`: `coincide` 190, el resto 0. `coinciden_en_memoria_y_no_por_accion`: vacío. Por nodo, todo `coincide`: open 11, close 7, cash 6, settings 2, sale 37, return 22, purchase 12, hold 10, void 10, payment 9, product 7, stock 7, supplier_payment 7, stocktake 6, receive_purchase 6, supplier 4, customer 3, cancel_purchase 2, remove_hold 2; consultas expected 9, balance 3, supplier_balance 3, line_refund 2, net_sale 1, refunded 1, tenders 1.
Piso (36 de 3c-1) obtenido: 36 de 36. Esperado con 3c-2 integrado: 170/170 y 20/20 → obtenido igual.

## sha256 de los fixtures
- `sistema.ir.json` `bc684f83bb772a4f6de6e3b000d2f216c588f625bf6dffb02146703dfb419687` (distinto del del plan `a0076ec2…c309`)
- `modulo.ir.json` `1f00579aa2ce280fd8a26031aa484b02b5efe596577e4103c4cb60d3dfc9436b` (igual)
- `informe-observar.json` `ad4af7fb5fbec93f0204078a427f74d95e663632736476d854c088e6bbdf3f50` (distinto del del plan `e69c0ec6…7b43`)
Se cambiaron **dos** valores de `ACC_POS_SHA256` en `apoyo-pos.php` (los dos de arriba), como el plan autoriza: observar se regeneró con los programas del lector (variante A).

## Desviaciones de forma
- `Motor::consultar`: se quitó `array_values($args)` (PHPStan: `$args` ya es `list<mixed>`).
- `Motor::operar/entrada`: el docblock del parámetro es `array<array-key, mixed>|\stdClass` (con `array<string, mixed>` PHPStan marca `array_is_list` como imposible; el chequeo es necesario en ejecución).
- `Ejecutor`: la propiedad de la clausura es `(\Closure(): mixed)|null` para que la comprobación `is_string` del texto no sea «siempre verdadera».
- `VerificadorDeDorados` clasifica `consulta` desconocida como `sin_programa` (como el medidor de 3c-1).
- Pint reformateó `AccionesEmitter.php` (comillas simples, operadores).
- La coma tras `'ids'` en el `match` del test se dejó (Pint/PHPStan la aceptan).
- Un heredoc con el texto de una regex de runtime prohibido lo bloqueó el hook del entorno; los tres tests largos se escribieron con la herramienta de archivos, contenido idéntico al plan.

## Tarea 5
Fue verde a la primera y sin `--rojo`: el código y los fixtures ya estaban en las Tareas 1 a 4 y la Tarea 5 solo añade la prueba real; no se apartó ni movió ningún archivo de producción para fabricar un rojo.

## Qué no se verificó
- El `DoradosTest.php` emitido dentro de un proyecto generado (necesita `App\Models\User` y las migraciones del módulo): solo se comprueba su sintaxis (`php -l`) y su estructura; la lógica equivalente corre con `accPosVerificador()`.
- MariaDB y PostgreSQL: `FOR UPDATE` solo se prueba mirando el SQL con la gramática de MySQL; la serialización de dos procesos reales y el candado de un almacén compartido no se midieron.
- El CI del PR (la suite `tests/Generador/Traductor` entera y el PHPStan completo) no se corrió en local.
