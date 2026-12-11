**Revisión ronda 1 — `traductor-expr-php`: sin ítems de CAMBIOS.**

No tengo herramienta de búsqueda y `verificacion.txt` pesa 1,8 MB (19 226 líneas), así que lo leí por tramos. Vi directamente la preparación de la tarea 1 y toda la tanda final desde la línea 15302. No vi las marcas rojo/verde de la tarea 2 ni el rojo de la tarea 3 de la primera pasada: para esas me apoyo en `reporte.md` y en la compuerta de `revisar`.

**Contraste con el plan**

- **Tests y fixtures:** `apoyo.php`, `AnalizadorTest.php` y `SemanticaTest.php` son idénticos al plan. `SeguridadTest.php` solo difiere en el cuerpo de «cada archivo del runtime pasa php -l» y el `use` de `Process`, que es lo que autoriza la ampliación. Los dos sha256 de las fixtures coinciden con los del plan.
- **Analizador:** los 16 códigos de error están, y el orden léxico → sintaxis → función → lambdas → aridad → parámetro → raíz → `no_canonica` se cumple en `Analizador.php:66-84`. La posición se convierte de bytes a caracteres.
- **Compilador:** cadenas y nombres de campo salen siempre por `cadena()` (`CompiladorPhp.php:90-93`), entre comillas simples y escapando solo `\` y `'`. Identificadores, ids de consulta y números vienen acotados por regex del léxico, así que no encontré vía de inyección al PHP emitido. `&&`, `||` y `??` son perezosos con `static fn () =>`, y el ternario usa el de PHP.
- **Runtime:** sin `use`, solo núcleo y `mbstring`. Revisé contra la decisión 7 verdad, igualdad, aritmética, comparación UTF-16, `Number`/`String`, `Math.round`, `slice`, `trim`, SameValueZero y los `ErrorDeTipoJs`; no hallé divergencias.
- **Documentación:** la sección «Evaluación en PHP» trae API, tabla de códigos, lista cerrada, reglas y las cuatro pérdidas conocidas. Fuera de ella solo cambiaron las frases autorizadas (líneas 6-7 y las dos de «Semántica»).
- **Alcance y commits:** un commit por tarea más el de la ampliación, mensajes en español y sin atribución. `302a8a74` solo toca `plan.md` (lo permite el filtro de alcance). No hay secretos, `eval` ni shell.

**Verificaciones de la tanda final (todas con salida 0)**

| Comando | Resultado |
|---|---|
| `AnalizadorTest.php` (tarea 1, repetido) | 289 tests, 374 aserciones |
| directorio `Expresiones` | 818 tests, 931 aserciones |
| `pest --testsuite=Generador` | 2082 tests, 1 risky, 9355 aserciones |
| PHPStan | `[OK] No errors` |
| `pint --test` | `passed` |
| `red-team-fuzzer .` | 0 ALTO, 0 MEDIO |
| `universal-pattern-detector --with-semgrep .` | 0 ALTO, 0 MEDIO, 153 BAJO |
| grep de `CARGA_`, atribución, alcance | limpio, `sin-atribucion`, `dentro-del-alcance` |

Los conteos cuadran con los datasets del plan (289 + 270 + 259 = 818).

**Observaciones no bloqueantes**

1. `Analizador.php:300-301` y `:341-342`: listas y argumentos llaman a `entrar()` y luego a `expresion()`, que vuelve a entrar, así que cada llamada o lista anidada cuenta dos niveles. `profundidad` salta a las 33 llamadas anidadas, no a las 65. La pila queda protegida y el plan no define «nivel»; si el carril 4c necesitara el tope literal de 64, basta quitar esos dos `entrar()`.
2. Pest marca todos los tests como «warnings» y ninguno como «passed»: es el `file_get_contents` de dotenv porque el worktree no tiene `.env`. No hay fallos, pero ese ruido taparía un warning real del código nuevo.
3. No pude comprobar que el test «risky» de la suite `Generador` sea ajeno, como dice el reporte; el directorio `Expresiones` por sí solo no trae ninguno.
4. `archivos.txt` lista el repo entero (1882 rutas), no los archivos cambiados; usé `log.txt` y `diff.patch` para el alcance.

VEREDICTO: APROBADO
