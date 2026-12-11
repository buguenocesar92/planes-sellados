# Reporte — traductor-expr-php (carril 4a, expr-ir-v1 en PHP)

Base: `d8a1cedd` (`base-carril.txt`). Commits locales, sin push:

| Tarea | Commit | Mensaje |
|---|---|---|
| 1 | `eca11147` | feat(traductor): analizador de expr-ir-v1 con forma canónica y errores con código |
| 2 | `5aabbdc9` | feat(traductor): compilador de expr-ir-v1 a PHP y runtime con la semántica de JavaScript |
| 3 | `abe970b6` | feat(traductor): lista cerrada del código compilado, runtime autocontenido y documentación de expr-ir-v1 en PHP |

## Archivos

- `generador/Traductor/Expresiones/`: `Analizador.php`, `Nodo.php`, `Impresor.php`, `ErrorDeExpresion.php`,
  `CompiladorPhp.php`.
- `generador/Traductor/Expresiones/Runtime/`: `Js.php`, `Indefinido.php`, `ErrorDeTipoJs.php` (sin `use`).
- `tests/Generador/Traductor/Expresiones/`: `apoyo.php`, `AnalizadorTest.php`, `SemanticaTest.php`,
  `SeguridadTest.php` (copiados tal cual del plan).
- `tests/Generador/fixtures/traductor/expresiones/`: las dos fixtures (sha256 comprobados).
- `docs/traductor/expresiones.md`: frase de las líneas 6-7 y sección final «Evaluación en PHP».

## Salidas (todas en `verificacion.txt`)

- Tarea 1: rojo 288 fallos → verde 289 tests (exit 0).
- Tarea 2: rojo 270 fallos (con el compilador y el runtime apartados fuera del árbol) → verde 270; directorio
  completo 559 (exit 0).
- Tarea 3: rojo **sin fallos** (259 pasan, exit 0 → `verificar.sh --rojo` sale 1): el compilador de la tarea 2 ya
  cumplía la lista cerrada y el runtime ya era autocontenido. El plan lo prevé y pide anotarlo.
- Directorio completo 818 tests, suite `Generador` 2082 (1 risky ajeno), PHPStan `[OK] No errors`,
  `pint --test` pasa, `universal-pattern-detector` 0 ALTO / 0 MEDIO, sin `CARGA_*`, sin atribución, dentro del
  alcance.
- **`red-team-fuzzer .` exit 1**: ver `bloqueo.md` (línea `exec` del test copiado tal cual).

Los «warnings» de Pest en todas las corridas son de `vlucas/phpdotenv`: el worktree no tiene `.env` y no lo creé.

## Desviaciones y notas

- Tras el verde registrado de la tarea 1, el hook pre-commit (PHPStan) rechazó un acceso `self::NIVELES[$nivel]`;
  lo cambié por `?? null` antes del commit. El cambio queda cubierto por las corridas del directorio completo de las
  tareas 2 y 3 (incluyen `AnalizadorTest`), no por una nueva corrida con número de tarea 1.
- `Nodo::$posicion` está en bytes; `ErrorDeExpresion::$posicion` se convierte a caracteres.
- Decisiones donde el plan no decía nada: `contar_distintos(Indefinido)` da 0 (como `new Set(undefined)`);
  `elemento` sobre `null`/`Indefinido` lanza `ErrorDeTipoJs` (JavaScript lanza); `-0` se conserva como `-0.0`.
- `universal-pattern-detector` sobre los archivos del carril: solo BAJOS por `match` largos y tamaño de clase
  (`Analizador` 460 líneas, `Js` 693); el plan ya descartó Visitor. No se siguieron.
- Deuda de documentación: la sección «Semántica» anterior de `docs/traductor/expresiones.md` (no tocada por mandato
  del plan) aún dice que `x.y` sobre `null` da `null` y que `null` cubre `undefined`; la sección nueva lo precisa
  (`Indefinido`). Conviene alinearlas en un carril que pueda tocar esa sección.

## Ronda 2

Commit `bcc776e4` — `test(traductor): el chequeo de sintaxis del runtime corre sin shell` (solo
`SeguridadTest.php` y `docs/traductor/expresiones.md`).

- `SeguridadTest.php`: el cuerpo de «cada archivo del runtime pasa php -l» usa ahora
  `Symfony\Component\Process\Process([PHP_BINARY, '-l', $ruta])` (ya estaba en `vendor/`, no se instaló nada),
  con el bloque literal del plan y `use Symfony\Component\Process\Process;`. Ninguna otra aserción cambió.
- `docs/traductor/expresiones.md`, sección «Semántica» antigua: «`null` cubre también `undefined`» lleva ahora la
  salvedad de la evaluación en PHP (valores distintos que `==` compara iguales), y «`x.y` sobre `null` da `null`»
  pasa a «da indefinido, que se compara igual a `null`». Nada más de esa sección se tocó.
- Repetido con tarea 1, letra por letra: `AnalizadorTest.php` → 289 tests, exit 0 (cubre el `?? null` de
  `Analizador::binario()`).
- Con tarea 3 (todos exit 0): directorio `Expresiones` 818 tests; suite `Generador` 2082 (1 risky ajeno, el mismo
  de la ronda 1); PHPStan `[OK] No errors`; `pint --test` passed; **`red-team-fuzzer .` 0 ALTO / 0 MEDIO**;
  `universal-pattern-detector --with-semgrep .` sin ALTO ni MEDIO; sin `CARGA_*`; sin atribución; dentro del
  alcance (los dos últimos corridos tras el commit para que vean el historial completo).
- No hubo rojo con `--rojo` en esta ronda: el plan no lo pide; el rojo era la salida 1 de `red-team-fuzzer`
  ya registrada en la ronda 1.
