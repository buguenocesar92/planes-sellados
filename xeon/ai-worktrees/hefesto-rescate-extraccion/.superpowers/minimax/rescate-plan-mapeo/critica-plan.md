La crítica está hecha. Contrasté el plan con `Despachador`, `MaquinaRescate`, `DefinicionDeLaMaquina`, la migración de `rescates`, `Custodia`, `RegistroDeEventos`, `ErrorDeComando`, `Respuestas`, `AccionesDeCesar`, `tests/Pest.php`, `SalidaUnicaRescateTest` y `composer.json`. Las citas al código actual son correctas en lo que revisé. Hay cuatro tests que fallan aunque el código esté bien, una tarea que choca con una frontera que el plan prohíbe tocar, y varios huecos más.

## Objeciones

**1. Tarea 10: el adaptador HTTP rompe `SalidaUnicaRescateTest`.**
- El plan dice que `SalidaUnicaRescateTest` "escanea solo `src/`". Solo es cierto para el tercer test.
- El primero es un `arch` que revisa todo el espacio de nombres `Hefesto\Rescate` (`tests/Feature/Red/SalidaUnicaRescateTest.php:7-20`). Prohíbe `Illuminate\Support\Facades\Http` e `Illuminate\Http\Client`, y la única excepción es `RedServiceProvider`.
- `Hefesto\Rescate\Host\ExtractorDeIrHttp` cae dentro de ese espacio de nombres en cuanto entra a `autoload-dev`. Entonces la verificación verde de la Tarea 10, que incluye ese test, falla. El plan prohíbe editarlo, así que el constructor queda bloqueado.
- **Corrección:** usar un espacio de nombres fuera de `Hefesto\Rescate`, por ejemplo `"Hefesto\\RescateHost\\": "host/src/"`. Ajustar la línea de `composer.json`, la clase del provider, los `use` del test y el `arch` final a `->expect('Hefesto\Rescate')->not->toUse('Hefesto\RescateHost')`.

**2. `DatosDeMapeo::redFalsa` choca probablemente con el `arch` `toOnlyBeUsedIn`.**
- `tests/Soporte` está en `autoload-dev` (`composer.json:37`) dentro de `Hefesto\Rescate\Tests\…`. Una clase ahí que haga `new ClienteHttpSeguro` choca con `toOnlyBeUsedIn([ClienteDeOrigen, RedServiceProvider])` (`SalidaUnicaRescateTest.php:22-25`).
- Los tests actuales evitan el problema porque arman el doble dentro del archivo de test, que no es una clase (`PuertaDeRedSeguraTest.php:24-29`).
- **Corrección:** sacar `redFalsa` de `DatosDeMapeo` y declararlo como closure en el `beforeEach` de `FronteraSsrfTest.php`.

**3. Tarea 7, test «sin nada personal no hay purga y reanudar vuelve al estado previo»: falla por construcción.**
- `insumos_completos` nace en `false` (migración `:25`).
- `MaquinaRescate::aplicar` toma la primera variante cuya guarda pasa (`MaquinaRescate.php:65-71`). La primera es `reanudar__sin_insumos` (`DefinicionDeLaMaquina.php:139`), así que el rescate irá a `esperando_credencial` y no a `esperando_dns`.
- **Corrección:** `rescate('esperando_dns', ['estado_desde' => now()->subDays(8), 'insumos_completos' => true])`.

**4. Tarea 5, test «reintenta con espera y a los 3 intentos»: pasa la hora real.**
- Usa `new DateTimeImmutable`, que ignora `Carbon::setTestNow`. Avanzar `setTestNow` un día no cambia el `$ahora` que llega a `ejecutar`, el plazo de espera nunca vence y `peticiones` queda en 1.
- **Corrección:** usar `CarbonImmutable::now()` en todos los `ejecutar(...)` de `PuenteExtractIrTest`, `MapearRescateTest` y `FronteraSsrfTest`.

**5. Tarea 6, regla 2 de `handle()`: error de tipo.**
- `PuenteExtractIr::ejecutar($r, now())` falla con `TypeError`: `now()` devuelve un `Carbon` mutable y la firma exige `\DateTimeImmutable`.
- **Corrección:** `ejecutar($r, now()->toImmutable())`.

**6. `AlmacenDeArtefactos::borrar` no existe en el contrato [4A] que el plan cita.**
- El contrato de la línea 125 solo trae `desdeConfig`, `guardar`, `leer` y `purgarPii`, pero la regla de `purgar` (Tarea 7) llama a `almacen->borrar($r, $artefacto)`.
- **Corrección, una de dos:**
  - quitar esa llamada y fijar que todo insumo con `conDatosPersonales` se guarda con `pii = true`, de modo que `purgarPii` ya lo borra (agregarlo como ajuste 5 a 4A);
  - o añadir `borrar(Rescate, string): bool` a los ajustes que se le exigen a 4A.

**7. El reloj de T2 contradice el `suspende_en` que se le muestra al cliente, y puede suspender una pregunta que debía resolverse sola.**
- `SuspenderPorInactividad` no lee `suspende_en`; usa `estado_desde` y los comandos.
- Si `plazo_inconsistentes_dias` es mayor que `suspension_dias` (el plan lo declara configurable), el rescate se suspende antes de que la inconsistencia venza. Eso dispara la purga de datos personales y el borrado de la clave aunque la spec diga que esa pregunta pasa sola a `pedir_revision_hefesto`.
- **Corrección:**
  - en `sigueVigente` de `esperando_respuesta`, no suspender si todas las preguntas abiertas que bloquean son `datos_inconsistentes` con `suspende_en > ahora`;
  - test con `plazo_inconsistentes_dias = 10`: al día 8 no suspende;
  - documentar que `suspende_en` es un plazo mínimo, no la fecha exacta, o recalcularlo cuando el cliente manda un comando.

**8. `Url::limpiar` no dice si el filtro de parámetros compara por subcadena o por segmento.**
- El caso `Session_Id` del test obliga a comparar por subcadena. Con subcadena, `author` calza con `auth`: `/?author=2` (archivo de autor de WordPress) se reduce a `/`, choca con el `recurso_id` de la portada y desaparece del plan sin aviso. Lo mismo pasa con `hotel` (`tel`) o `filename` (`name`).
- **Corrección:** fijar la regla en una expresión anclada por segmentos, `preg_match('/(^|[_-])(key|token|secret|pass\w*|consumer|e?mail|correo|auth|session|sid|rut|run|dni|phone|tel|fono|name|nombre|user|usuario)([_-]|$)/i', $clave)`, más el prefijo `utm_` y `gclid`/`fbclid` exactos. Agregar al dataset `['https://ejemplo.cl/?author=2', 'https://ejemplo.cl/?author=2', 'ejemplo.cl/?author=2', '/?author=2']`.

**9. Tarea 1: falta la clave `mapeo` en la lista de archivos.**
- La lista dice «config/rescate.php (las claves `plazos`, `plan` y `extract_ir`)», pero Convenciones también exige `mapeo.plazo_inconsistentes_dias`. Un constructor literal la omite.
- **Corrección:** «las claves `plazos`, `mapeo`, `plan` y `extract_ir`».

**10. `Preguntas::crear` con `insertOrIgnore` es ambiguo.**
- Un `insertOrIgnore` en lote no dice qué filas se insertaron. Además se salta los casts, así que hay que serializar los `json` y generar el ULID a mano. En MariaDB, `INSERT IGNORE` también traga errores de FK y trunca datos.
- **Corrección:** una fila a la vez: `insertOrIgnore` con columnas ya serializadas y la resultante incluida solo si devuelve `1`; después releer los modelos por `(rescate_id, codigo, clave)`. Añadir un test con dos `PreguntaNueva` donde una ya existe, que devuelva solo la otra.

**11. Tarea 8: el dataset de `BorradoDeClaves` no tiene caso negativo.**
- Los dos casos son `pideInsumos = true`, así que `toBe(! $pideInsumos)` y el `if` nunca prueban la rama «otro tipo mantiene `insumos_completos`».
- **Corrección:** agregar un tipo de credencial real fuera de `{woo_rest, odoo_api_key}` con `false`, tomado de `CredencialDeOrigen`, o justificar en el plan por qué no existe.

**12. Dependencias de 4A y del carril 3 que se usan sin citar, y un `PLAN_LISTO` que contradice el estado del plan.**
- Se usan sin citarlas `config('rescate.extraccion.disco')` (Tarea 5), la tabla `rescate_bitacora_datos` con sus columnas, `ContextoDeExtraccion(Rescate, string, string, ?string)`, `ExtractorRastreo::ejecutar`, `Unidades::omitir` sobre `motivo_fallo` y el trait `Colas\TrabajoDeRescate` (`src/Colas/TrabajoDeRescate.php`).
- Hoy no existen en el worktree ni `src/Diagnostico` ni `src/Extraccion`.
- El archivo termina en `PLAN_LISTO` aunque el encabezado dice «BORRADOR» y la «Crítica del plan» sigue «Pendiente».
- **Corrección:** agregar esas firmas a las listas [4A]/[c3] con su línea, y quitar `PLAN_LISTO` hasta que se cumplan los cuatro prerrequisitos del encabezado.

**13. Seguridad y Ley 21.719: `texto_corto` acepta texto libre que ninguna purga toca.**
- `responder` acepta hasta 200 caracteres de texto libre del cliente y lo guarda en `rescate_preguntas.valor`. La purga y la cancelación no tocan esa tabla, y el catálogo no tiene ninguna pregunta de ese tipo.
- **Corrección:** quitar `texto_corto` de `responder` (también del dataset de tipos) mientras ninguna pregunta del catálogo lo use, o incluir en `PurgaDeDatosPersonales` poner `valor = null` en las respuestas de `texto_corto`, con su test.

CRITICA: OBJECIONES
