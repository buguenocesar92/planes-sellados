Espero a que terminen los dos agentes (el resumen de `verificacion.txt` y la comparación de los tests con el plan) para cerrar la revisión.

La comparación de tests ya terminó: tres desviaciones, todas justificadas y sin aserciones debilitadas. Falta el resumen de `verificacion.txt`.

# Revisión ronda 2 de `modulo-mantenciones`: hay que corregir una regla del plan

Los dos ítems de la revisión 1 quedaron resueltos. Pero hay una regla explícita del plan que no se cumple y que ningún test cubre.

## Los ítems de la revisión 1 están resueltos
- **`red-team-fuzzer`:** corrió con salida 0 (`verificacion.txt:2373-2380`): 61 archivos, 0 ALTO y 0 MEDIO.
- **`universal-pattern-detector --with-semgrep`:** corrió con salida 0 (`:2381-2558`). Encontró 0 ALTO, 0 MEDIO y 19 BAJO. Son de diseño (`match` en los `desdeMvp`, DTO con muchos parámetros, clases largas), y el plan ya decidió que no ameritan un patrón.

## Lo que comprobé contra el plan
- **Rojo y verde de cada tarea:** las seis tareas tienen el rojo y el verde registrados. Los conteos coinciden con lo esperado: 7, 29, 16, 5, 55 y 10.
  - Hay verdes previos fallidos (`exit=1/2` en `:757`, `:1883` y `:2229`); los posteriores salen con 0.
  - Pest muestra «N warnings» en vez de «N passed». La advertencia es un `file_get_contents(/home/…)` del arranque, que también sale en `MigracionesEstaticasTest`, el cual no toca el módulo. Por las notas de sesiones anteriores, encaja con el `.env` que falta en el worktree (no lo verifiqué). El CI corre la suite completa y quedó en verde, así que no lo cuento como falla.
- **CI del PR:** el comando final verifica que el `headRefOid` del PR sea el HEAD local y sale con 0 (`:2325-2372`). Todos los checks dan `pass`, salvo dos `skipping`: Cosign y attestation SBOM.
- **Tests contra el plan:** seis archivos son idénticos al plan. Los cambios en los otros no debilitan nada:
  - `Arranque::registrarAutoload` ahora usa `dirname(__DIR__, 4)` y dos tests lo llaman al cargar el archivo, porque Pest arma los datasets antes de `beforeEach`. Es legítimo.
  - El caso `'id duplicado'` de `LectorYValidadorDeRespaldoTest.php:141` exige además `assets[2].customerId:referencia`. Ahí el plan estaba mal: al renombrar `c2` a `c1`, el equipo `a3` queda apuntando a un cliente que ya no existe. El test sigue usando `toBe` estricto, así que se acepta.
- **Seguridad:**
  - El lector abre el archivo con un solo `fopen`, compara `lstat` contra `fstat` y lee como máximo el tope más un byte.
  - Ningún código de error lleva valores del archivo.
  - El tamaño de cada foto se comprueba antes de decodificarla, y la foto pasa por `DecodificadorAcotado`.
  - Ningún archivo usa `exec`, `unserialize` ni SQL crudo, y no hay secretos.
- **Alcance:** los commits del constructor solo tocan `presets/modulos/mantenciones/**`, `tests/Generador/Modulos/Mantenciones/**` y `CHANGELOG.md`. Filament, composer y `public/` entraron por los merges de develop y de #178, no por MiniMax.

## CAMBIOS

1. **`presets/modulos/mantenciones/src/Importacion/PlanDeImportacion.php:414-425` (`fechaIso`).** El plan dice: «Las fechas ISO vacías o inválidas quedan en null». Hoy no pasa:
   - La expresión regular solo revisa la forma, y `CarbonImmutable::parse` no falla con fechas imposibles: las corre al día siguiente. Por ejemplo, `"2026-02-31T10:00:00Z"` termina como 2026-03-03.
   - `ValidadorDeEstado` no revisa `startedAt`, `finishedAt`, `created`, `closedAt`, `history[].date` ni `audit[].date`. Por eso una fecha imposible llega al plan como una fecha real distinta, sin aviso.
   - La fracción acepta `\.\d+` sin límite; el lector acepta solo de 1 a 3 dígitos.

   **Corrección:** validar igual que `LectorDeRespaldo::esFechaIsoEstricta` (`LectorDeRespaldo.php:127-136`):
   - patrón `/\A(\d{4})-(\d{2})-(\d{2})T(\d{2}):(\d{2}):(\d{2})(?:\.\d{1,3})?(?:Z|[+-]\d{2}:\d{2})\z/`;
   - `checkdate($mes, $dia, $anio)`;
   - hora ≤ 23, minuto ≤ 59 y segundo ≤ 59;
   - si algo falla, devolver `null` antes de llamar a `parse`.

   Conviene extraer esa función a un solo lugar (por ejemplo `Dominio/Calendario::esInstanteIso(mixed): bool`) y usarla desde ambas clases.

   **Test nuevo** en `PlanDeImportacionTest.php`: con `visits.0.finishedAt = '2026-02-31T13:20:00.000Z'` y `incidents.1.closedAt = '2026-10-02T24:00:00.000Z'`, el plan debe dar `finalizadaEn === null` y `cerradoEn === null`. Registrar el rojo y el verde con `verificar.sh modulo-mantenciones 6`.

2. **`presets/modulos/mantenciones/src/Dominio/Normalizar.php:42` y `Calendario.php:32`.** En PHP, `$` también acepta un salto de línea al final. Por eso `Normalizar::entero("90\n")` devuelve 90, cuando el plan pide un «string de solo dígitos». `Calendario::sumarDias("2026-12-01\n", 1)` pasa la expresión regular y falla después, en `createFromFormat`, por otra vía.

   **Corrección:** cambiar `$` por `\z` en ambos patrones (`/\A\d+\z/` y `/\A(\d{4})-(\d{2})-(\d{2})\z/`). Agregar `"12\n"` al dataset de `rechaza enteros fuera de rango o que no son enteros` y `"2026-12-01\n"` al de `rechaza fechas imposibles o mal escritas`.

3. **`tests/Generador/Modulos/Mantenciones/Arranque.php:37-39` (menor).** El docblock `/** @var ClassLoader $loader */` quedó sobre `$raiz = …` y no sobre la asignación de `$loader`.

   **Corrección:** moverlo a la línea inmediatamente anterior a `$loader = require $raiz.'/vendor/autoload.php';`.

VEREDICTO: CAMBIOS
