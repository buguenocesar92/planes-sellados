## Revisión 2: traductor-programa-r5

**Ítems de la revisión 1 (los dos están corregidos):**
- El escáner `red-team-fuzzer .` está registrado con salida 0 (`verificacion.txt:7874-7881`, 0 ALTO y 0 MEDIO).
- El escáner `universal-pattern-detector --with-semgrep .` está registrado con salida 0 (`verificacion.txt:7882-8339`, 0 ALTO, 0 MEDIO y 186 BAJO). Los BAJO son de archivos preexistentes, como `agent-harness`, `importer` y `lector`, o sugerencias de patrón. El plan ya decidió que no hace falta patrón, así que no se siguen.

**Evidencia contrastada con el plan:**
- Base fija `a8af8753` (`base-fija`, exit 0). Rojos de T2 reales: 16 fallos y el `ModuleNotFoundError` de `programa.py`. Los verdes correspondientes salen bien:
  - ContratoTest: 24 aserciones.
  - pytest: 149 passed.
  - Suite Traductor completa de T5: 3430 aserciones, exit 0.
- Cierre de T6 completo, uno a uno y con exit 0: pint, ruff check, ruff format, bandit, ninguna variable `CARGA_*`, `sin-atribucion`, `dentro-del-alcance` y `git status` vacío.
- El `final` del CI del PR #182 lo registra el arquitecto, como dice el plan. No es tarea del constructor.

**Código frente a las decisiones cerradas:**
- `Ejecutor.php`:
  - Clona el estado, la entrada y los argumentos de consulta.
  - Si rechaza, devuelve `json($estado)` del original.
  - Los ámbitos usan una pila con un bloque por vuelta de `para`.
  - El destino se valida con `stdClass` intermedio.
  - Los errores de tipo, consulta, ids y programa se propagan.
  - El tope de 32 consultas anidadas se corta en `>= 32` antes de entrar.
  - `nuevo_id` nunca inventa un id.
  - `json` y `canon` hacen lo especificado, incluidos `-0.0` y el límite 2^53−1.
- `AnalizadorDePrograma.php`: es un porte línea por línea de `programa.py`, con el mismo orden de reglas, las mismas rutas y los mismos mensajes, que son constantes.
- `ProgramasEmitter.php`: todos los textos del IR salen con `var_export`. Los programas con errores se emiten como `null`. Ningún runtime copiado menciona `Generador\`.
- `CompiladorPhp.php:105`: interpola `$locales['<nombre>']` sin escapar, pero no hay riesgo de inyección. El nombre solo puede venir de un token identificador del léxico (`[A-Za-z_][A-Za-z0-9_]*`).
- `Medidor.php`: el orden de clasificación coincide con la decisión 4.
- `ProgramaPosTest.php`: la prueba real está copiada tal cual y exige `coincide` en los 36 dorados.

**Seguridad:** no hay `eval` ni `exec`. No encontré inyección en el código generado, SSRF, IDOR ni secretos. Tampoco hay cambios fuera de alcance: el filtro de alcance de T6 pasó.

**Nota menor, no bloquea:** a `reporte.md` le faltan dos cosas que pide el plan:
- Copiar `por_operacion` y `por_consulta` de la prueba real: `cash` 6, `close` 7, `open` 11, `settings` 2, `expected` 9 y `tenders` 1.
- El resultado de los dos escáneres que se añadieron después.

Puede completarse en el informe de cierre.

VEREDICTO: APROBADO
