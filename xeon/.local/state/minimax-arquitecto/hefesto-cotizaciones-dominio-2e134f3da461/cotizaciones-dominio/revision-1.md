1. `presets/modulos/cotizaciones/src/Importacion/EstadoMvp.php:189` — solo valida que `validUntil` sea una fecha real; `date` puede faltar o ser `2026-02-30` y aun así se traduce. El plan exige validar ambas. Agregar `self::fechaReal($cotizacion['date'] ?? null)` y casos de prueba para fecha inexistente y ausente con mensaje `Fecha inválida`.

2. `presets/modulos/cotizaciones/src/Importacion/EstadoMvp.php:395` — `texto()` mide siempre `mb_strlen(trim($valor))`. Esto permite que `terms`, referencias, motivos, descripciones y demás campos superen sus topes mediante espacios que luego se conservan en la traducción. Medir el valor sin `trim` para la regla genérica y aplicar `trim` únicamente al validar `title`, como especifica el plan. Añadir un test con contenido cuyo largo bruto exceda el límite solo por espacios.

3. `.superpowers/minimax/cotizaciones-dominio/verificacion.txt:4414` — la evidencia termina tras `universal-pattern-detector`; falta la verificación exigida por el plan de `git status --short` limpio. Registrar esa ejecución mediante `verificar.sh` y comprobar que no produzca ninguna ruta.

VEREDICTO: CAMBIOS
1. `presets/modulos/cotizaciones/src/Importacion/EstadoMvp.php:189` — solo valida que `validUntil` sea una fecha real; `date` puede faltar o ser `2026-02-30` y aun así se traduce. El plan exige validar ambas. Agregar `self::fechaReal($cotizacion['date'] ?? null)` y casos de prueba para fecha inexistente y ausente con mensaje `Fecha inválida`.

2. `presets/modulos/cotizaciones/src/Importacion/EstadoMvp.php:395` — `texto()` mide siempre `mb_strlen(trim($valor))`. Esto permite que `terms`, referencias, motivos, descripciones y demás campos superen sus topes mediante espacios que luego se conservan en la traducción. Medir el valor sin `trim` para la regla genérica y aplicar `trim` únicamente al validar `title`, como especifica el plan. Añadir un test con contenido cuyo largo bruto exceda el límite solo por espacios.

3. `.superpowers/minimax/cotizaciones-dominio/verificacion.txt:4414` — la evidencia termina tras `universal-pattern-detector`; falta la verificación exigida por el plan de `git status --short` limpio. Registrar esa ejecución mediante `verificar.sh` y comprobar que no produzca ninguna ruta.

VEREDICTO: CAMBIOS
