**Revisión 2: `import-ir-contrato`**

La revisión 1 marcó un solo punto: la Tarea 5 no tenía verificación en verde. Eso ya quedó resuelto. `verificacion.txt` registra `red-team-fuzzer` y `universal-pattern-detector` con 0 hallazgos altos y 0 medios, tanto en `final` como en `tarea=5`, ambos con exit 0.

**Lo que contrasté contra el plan:**
- **Commits:** los cuatro tocan solo los archivos que lista el plan. No hay cambios fuera de alcance ni dependencias nuevas.
- **Esquemas:** los tres coinciden con las secciones 3 y 4 del diseño (propiedades, enums, patrones y las cinco reglas condicionales).
- **Tests de aceptación:** son los del plan, al pie de la letra. La única diferencia es que `ValidadorIrTest` usa `dirname(__DIR__, 3)` en los datasets, y el propio archivo explica por qué.
- **Fixtures:** los 31 inválidos traen un solo defecto cada uno y producen el código que pide `esperados.json`. Los tres válidos cumplen lo especificado.
- **Verificaciones:** hubo un rojo previo real en la Tarea 4 ("module" is not defined). Después, la carpeta `Importador`, la suite `Generador` (exit 0, 1 risky), PHPStan completo `[OK]`, Pint `passed` y `tsp compile` quedaron en verde.
- **PHPStan acotado de la Tarea 3:** se retiró con motivo (`reportUnmatchedIgnoredErrors` ajeno al cambio) y lo reemplaza el análisis completo, que lo incluye. Lo acepto.
- **Seguridad:** el slug se valida contra un patrón que impide `..`, `/` y rutas absolutas. Los enlaces simbólicos no se siguen y se reportan. Las rutas de `archivos` se validan antes de leer cualquier archivo. No hay SSRF ni secretos en el código.

**CAMBIOS**

1. `generador/Importador/Ir/ValidadorIr.php:550`: el tokenizador corta el bucle con `trim(substr($expresion, $posicion)) === ''`. `trim()` también elimina `\0`, y `\s` de PCRE no lo consume. Por eso `"peso_kg\u0000"` se acepta sin error, y eso contradice el plan («cualquier resto no consumido ⇒ error»). Importa porque la expresión es una gramática cerrada que los emisores del carril 2 van a convertir en código. **Corrección:** cambiar esa condición por `if (preg_match('/\s*\z/A', $expresion, $resto, 0, $posicion) === 1) { break; }`. Agregar al corpus `invalidos/regla_expresion_nul.json` (veterinaria con `"expression": "round(peso_kg * dosis_mg_por_kg, 2)\u0000"`) y en `esperados.json` → `"regla_expresion"`.

2. `generador/Importador/DirectorioDeModulos.php:13` y `generador/Importador/VerificadorDeModulo.php:30,32,141,156`: estos patrones usan `$` sin el modificador `D`, así que aceptan un salto de línea al final. Hoy `verify $'veterinaria\n'` pasa la validación del slug, y una clave `"x.php\n"` en `archivos` pasa la de rutas. No permite salir del directorio, pero es inconsistente con `ValidadorIr::calza()`, que agregó `D` justo para esto. **Corrección:** agregar `D` a los delimitadores: `'/^[a-z][a-z0-9_]{1,39}$/D'`, `'/^(?!\/)(?!.*\.\.)[A-Za-z0-9_.\/-]+$/D'`, `'/^[0-9a-f]{64}$/D'`, y lo mismo en los patrones de `slug`, `version` y `requires_presets` de `validarManifiesto`. Agregar a `ComandoModuleTest` el caso `[['verify', "veterinaria\n", '--json']]` en el dataset de stderr con salida 1.

**Observaciones (no bloquean)**
- **Rama sin cubrir en `regla_expresion_funcion`:** el fixture usa `exec(peso_kg)`, como pide el plan, pero termina en la rama de «identificador no está en inputs» (línea 568). Las ramas de las líneas 564 (`round` sin `(`) y 571 (`peso_kg(2)`) quedan sin test. Conviene un fixture para cada una.
- **Paridad con el carril 3:** como el IR se decodifica con `assoc=true`, PHP no distingue `{}` de `[]`. Un `relations: {}` o `business_rules: {}` pasa en PHP y `jsonschema` lo rechaza. Además, Python `re` deja pasar `\n` al final con `$`, y `\d` acepta dígitos Unicode. Hay que anotarlo en el plan del validador Python, o en `desdeArchivo`, para que el corpus de paridad lo cubra.

VEREDICTO: CAMBIOS
