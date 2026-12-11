Revisé la ronda 3 de `import-ir-contrato`. Las dos correcciones de la revisión 2 están bien hechas en el código, pero `verificacion.txt` no tiene ninguna corrida posterior a esos commits. Por eso el veredicto es CAMBIOS: falta la evidencia, no hay que arreglar código.

**Ítems de la revisión 2:**
- **Ítem 1, NUL al final de la expresión: corregido.** En `generador/Importador/Ir/ValidadorIr.php:550` se usa exactamente la condición pedida, `preg_match('/\s*\z/A', …)`. `\s` de PCRE no consume `\0`, así que ese byte cae en `TOKEN`, que falla, y la regla devuelve error. El fixture `invalidos/regla_expresion_nul.json` tiene un solo defecto: es `veterinaria` con la expresión terminada en `\u0000`. Su entrada en `esperados.json` es `regla_expresion`.
- **Ítem 2, `$` sin el modificador `D`: corregido.**
  - En `DirectorioDeModulos.php:13`, `SLUG` ya lleva `/D`.
  - En `VerificadorDeModulo.php:30,32` lo llevan `RUTA_ARCHIVO` y `SHA256`.
  - En las líneas 141 y 156 lo llevan los patrones de `slug`, `version` y `requires_presets`.
  - El caso `[['verify', "veterinaria\n", '--json']]` quedó agregado en `ComandoModuleTest.php:89`.
- **Alcance:** los dos commits tocan solo esos archivos. No hay dependencias nuevas, secretos ni rutas nuevas de entrada.
- **Conteo de fixtures:** el fixture nuevo no rompe `EsquemasIrTest.php:38-39`. Esa prueba compara las claves con `glob` y exige como mínimo 23 inválidos.

**CAMBIOS**

1. **Falta verificar los commits de esta ronda (`d607b18` y `59f657f`).** `.superpowers/minimax/import-ir-contrato/verificacion.txt` no registra ninguna corrida hecha después de ellos. Lo muestran dos cosas:
   - Los bloques de Pest de `tests/Generador/Importador` (líneas 290–362) y de `--testsuite=Generador` (363–2372) listan cuatro casos `regla_exp…` en el dataset de `ValidadorIrTest`. Faltan el quinto, `regla_expresion_nul.json`, y el caso nuevo de `ComandoModuleTest`.
   - El resumen de Importador sigue en `59 warnings (171 assertions)`, igual que en la ronda anterior.

   Sin esa corrida no hay prueba de que el fixture nuevo produzca `regla_expresion` ni de que `verify "veterinaria\n"` salga con código 1. **Corrección:** correr en serie y registrar con exit 0:
   - `bash $S/verificar.sh import-ir-contrato 3 'php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador'`
   - `bash $S/verificar.sh import-ir-contrato 4 'php -d memory_limit=1G vendor/bin/pest --testsuite=Generador'`
   - `bash $S/verificar.sh import-ir-contrato 4 './vendor/bin/phpstan analyse --memory-limit=2G'`
   - `bash $S/verificar.sh import-ir-contrato 4 './vendor/bin/pint --test generador tests/Generador/Importador'`
   - `bash $S/verificar.sh import-ir-contrato final 'red-team-fuzzer .'`
   - `bash $S/verificar.sh import-ir-contrato final 'universal-pattern-detector --with-semgrep .'`

   El bloque de Importador debe mostrar 61 tests. Lo ideal además es dejar un `--rojo` para cada caso nuevo, revirtiendo un momento el fix en el working tree. Así queda demostrado que el test detecta el bug.

**Observaciones (no bloquean; vienen de la revisión 2 y siguen abiertas)**
- `regla_expresion_funcion` sigue sin fixture para las ramas de `ValidadorIr.php:564` (una función sin `(`) y `:571` (`peso_kg(…)`).
- La paridad con el validador Python sigue pendiente de anotar: `{}` frente a `[]` con `assoc=true`, `$` sin anclaje estricto y `\d` Unicode en Python `re`.

VEREDICTO: CAMBIOS
