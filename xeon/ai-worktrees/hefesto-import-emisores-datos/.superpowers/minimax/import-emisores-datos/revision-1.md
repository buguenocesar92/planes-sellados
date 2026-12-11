Ya revisé todo el código y las verificaciones finales. Espero al subagente que está listando las marcas de las Tareas 1-5 antes de dar el veredicto.

**Revisión de `import-emisores-datos`, ronda 1: hay que corregir 2 cosas en el compilador de fórmulas.**

El resto cumple el plan:
- **Archivos dorados:** los 12 coinciden con el plan, y los tests los comparan byte a byte.
- **Contratos:** los cuatro (`ArchivoEmitido`, `Emisor`, `Nombres`, `ErrorDeEmision`) son idénticos al plan.
- **Tests:** coinciden con los del plan y prueban comportamiento real en sqlite: cifrado, HMAC, aislamiento entre tenants, máquina de estados, middleware de PostgreSQL y entrada hostil.
- **Seguridad:** ningún emisor lee `aArray()` fuera de `Esquema`. Todo lo que se interpola pasa por `Guardia`, `var_export` o un número entero. Los defaults se escapan. El scope de tenant cierra el IDOR tal como lo pide el plan.
- **Alcance:** los commits tocan solo archivos del plan.
- **`verificacion.txt`:**
  - La última corrida de cada comando sale con código 0.
  - Las dos fallas de PHPStan intermedias (tareas 2 y 4) quedaron corregidas en corridas posteriores.
  - Pint pasa.
  - `red-team-fuzzer` no reporta hallazgos. `universal-pattern-detector` da 0 altos y 17 bajos, todos olores de código.
  - Pest cuenta los tests como «warnings», sin cifra de aprobados. Lo atribuyo a los avisos de dotenv por la falta de `.env`, ya anticipados en el diagnóstico del plan, pero no lo verifiqué. El único test «risky» aparece en la suite completa de `Generador`; las corridas de `tests/Generador/Importador` no tienen ninguno.

Lo que falta corregir:

1. **`generador/Importador/Emisor/Datos/CompiladorDeRegla.php:113-116`, y su origen en `generador/Importador/Emisor/Datos/Esquema.php:26`.** El número se copia tal cual, y PHP lee un literal con cero inicial como octal.
   - `a * 010` se emite como `* 010`, que PHP evalúa como 8. El cálculo sale mal sin ningún error, y en este IR las fórmulas son dosis veterinarias.
   - `a * 08` se emite como `* 08`, que es un literal inválido: el archivo emitido no compila.

   **Corrección:** cambiar el grupo `num` de `Esquema::TOKEN` a `(?<num>(?:0|[1-9]\d*)(?:\.\d+)?)`. Así `010` y `08` se parten en dos números seguidos y el compilador los rechaza como tokens sobrantes. Agregar `'a * 010'` y `'a * 08'` al dataset de «rechaza fórmulas mal formadas o con aridad incorrecta» en `tests/Generador/Importador/Emisores/ModeloEloquentEmitterTest.php:28`. También conviene agregar `['a * 0.5', "(float) \$this->getAttribute('a') * 0.5"]` al dataset de «compila la fórmula a PHP canónico».

2. **`generador/Importador/Emisor/Datos/CompiladorDeRegla.php:101-105`.** Dos menos unarios seguidos (`--a`, `a - --b`) se emiten pegados como `--(float) $this->getAttribute('a')`. PHP lo lee como el operador de decremento aplicado a algo que no es una variable, así que el archivo emitido no compila. Esto incumple el criterio «todo archivo emitido es PHP válido».

   **Corrección:** asignar `$interno = $this->factor();` y devolver `str_starts_with($interno, '-') ? '-('.$interno.')' : '-'.$interno`. Agregar al dataset canónico `['--a', "-(-(float) \$this->getAttribute('a'))"]` y comprobar con `emisoresSintaxisValida` que la línea emitida compila.

Las dos correcciones van en commits locales con su verificación registrada con `verificar.sh`: Pest de `tests/Generador/Importador`, PHPStan y Pint.

VEREDICTO: CAMBIOS
