He contrastado el plan con el código. Lo que el plan afirma de la base es correcto: `HealthConsent`, `TextosLegales::vigenteAprobada` (el empate de `published_at` lo resuelve `id desc`), `Billing::access`, `$fillable` de `BillingSubscription`, las listas de `HealthConsentGateTest` y `VaultCoexistenceTest`, la migración de finalidad, `SecretosDeArchivo` y `TextoInformativo::$contenido`. Las objeciones son las siguientes:

1. **La «lectura acotada» del paso 3 puede escribir la foto en disco.** En el rol `api`, `ExigirPuertaDelGateway.php:102,111` ya hizo `$request->getContent()`, así que el contenido es un string. Con un string, `getContent(true)` lo copia entero a `php://temp`, y por encima de 2 MB ese flujo se vuelca a un archivo temporal. En pruebas pasa lo mismo, porque el contenido llega como string. Eso rompe C4 y contradice la spec §5.1 («se lee con `$request->getContent()`, que queda en memoria»). La prueba «ni en el directorio temporal» no lo detecta: el archivo de `php://temp` se crea ya desligado del directorio y los cuerpos de prueba pesan menos de 2 MB.
   **Corrección:** paso 3 = `$bytes = $request->getContent(); if (strlen($bytes) > max_bytes) → 413`. Nunca `getContent(true)` ni `stream_get_contents`.

2. **La llamada al proveedor queda dentro de una transacción de base de datos.** La ruta va en el grupo de `routes/api.php:141`, que lleva `calify.titular`. `FijarTitularEnLaBase.php:35` ejecuta toda la petición dentro de `ContextoDelTitular::conTitular` (una transacción propia). Con el adaptador real, eso son hasta 20 s con una conexión abierta e inactiva dentro de la transacción. Si el almacén de caché es `database`, el `Cache::increment` de la clave mensual toma un bloqueo de fila hasta el final de la petición, y todas las estimaciones del sistema quedan en serie. Además, un rollback deshace las reservas.
   **Corrección:** declarar la ruta en un grupo propio sin `calify.titular`, como el de cobros (`routes/api.php:254`): `['auth:sanctum', 'throttle:60,1,calify-api', 'calify.gateway-session', 'calify.consent', 'calify.consent.meal-ai', 'calify.meal-ai.enabled', 'calify.paid-plan', 'throttle:6,1,calify-meal-ai']`. Ninguna de esas compuertas lee tablas con RLS. A la prueba de orden se le agrega `->and($middleware)->not->toContain('calify.titular')`.

3. **El presupuesto «con corte, sin excepción» depende de una caché volátil y el plan no dice qué pasa si falla.** Con evicción o `cache:clear`, el contador vuelve a 0 y se gasta de más. Tampoco se especifica qué ocurre si `Cache::increment` devuelve `false`.
   **Corrección mínima:** `reservar()` y `CupoDiario::reservar()` devuelven `false` (falla cerrado) si `increment` no devuelve un `int`. Probarlo con un `Cache::shouldReceive('increment')->andReturn(false)` que responda 503 sin llamar al proveedor. Documentar en el docblock que el almacén tiene que ser persistente (Redis sin evicción). Si se quiere robustez real: una tabla `calify_meal_ai_usage (month unique, photos int)` con `UPDATE … SET photos = photos + 1 WHERE month = ? AND photos < ?` atómico.

4. **`imagedestroy` está deprecada en PHP 8.5 (la versión de este repo).** Si queda dentro de la ventana de `set_error_handler`, el `E_DEPRECATED` lanza `FotoRechazada::tipo()` y **toda** foto válida responde 415. Fuera de esa ventana, ensucia el log de deprecaciones.
   **Corrección:** eliminar `imagedestroy` y soltar con `unset($img)`. El manejador de errores debe filtrar solo `E_WARNING|E_NOTICE` (`set_error_handler(..., E_WARNING | E_NOTICE)`).

5. **El aviso de `legal:verificar` es invisible en producción.** El comando es un chequeo diario y su salida no la lee nadie. El aviso existente también se registra con `Log::warning` en producción (`VerificarTextosLegales.php:34-36`), y el plan solo pide `$this->warn`.
   **Corrección:** agregar `if (app()->isProduction()) Log::warning('IA de comidas activada sin proveedor declarado.', ['motivos' => $incoherencias]);` y una prueba con el entorno en `production` y `Log::spy()` que compruebe el `warning` con esos motivos.

6. **La dependencia `sentry-sin-cuerpos` está mal ordenada.** Hoy `config/sentry.php` no existe en el worktree. El plan dice «rebasar con merge normal» sin decir quién lo hace ni cuándo, y la comprobación recién aparece al empezar la Tarea 3, con las Tareas 1 y 2 ya hechas.
   **Corrección:** un «Paso 0» antes de la Tarea 1: `git fetch origin && git merge --no-edit origin/develop` y luego `test -f config/sentry.php`. Si falla, `bloqueo.md` y no se sigue.
   Además, la spec §5.3 pide una prueba con transporte falso que demuestre que el evento de un error del proveedor en esta ruta no lleva cuerpo. La prueba del plan solo lee dos valores de configuración. Hay que citar la prueba de `sentry-sin-cuerpos` que lo cubre para `calify.meals.photo-estimate`, o agregarla aquí.

7. **Falta la prueba de CSRF que pide la spec §10.** La protección existe (`VerifyPwaCsrfToken`, activada por `statefulApi()`), pero ninguna prueba la fija para esta ruta.
   **Corrección:** un POST con los encabezados `pwa()` sin `X-XSRF-TOKEN` (o con un token erróneo) a `/api/v1/meals/photo-estimate` debe responder 419 con `$this->falso->llamadas === 0`. Seguir el patrón de la prueba de CSRF que ya existe en `tests/Feature/Calify`.

8. **El redimensionado solo se prueba con una foto horizontal.** Una implementación con `imagescale($img, max_side)` fijo (el ancho a 1024) pasa la prueba aunque deje una foto vertical de 2400 de alto en 1024×2048, o agrande una foto chica.
   **Corrección:** agregar `jpegConExif(1200, 2400)` → 512×1024 y `jpegConExif(64, 48)` → 64×48 (sin agrandar).

9. **Ambigüedades que el implementador va a resolver a su manera:**
   - **(a)** El paso 4/5 escribe `CupoDiario::agotado($userId)` como llamada estática, pero define métodos de instancia. Especificar `app(CupoDiario::class)`.
   - **(b)** La prueba del cupo crea `new class extends RecodificadorDeFoto` sin argumentos. Especificar que `RecodificadorDeFoto` **no tiene constructor con dependencias** (lee `config()` dentro de `recodificar`).
   - **(c)** El paso 1 exige un tipo y el de bytes mágicos acepta cualquiera de los dos formatos, así que unos bytes WebP con `Content-Type: image/jpeg` pasan. Decidir si el `Content-Type` tiene que coincidir con los bytes mágicos (y probarlo) o decir que se ignora.

CRITICA: OBJECIONES
