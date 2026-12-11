# Auditoría hefesto-laravel-shared (1-dic-2026)
Rama y commit auditados: origin/develop @ 9681df1 (worktree `~/ai-worktrees/auditoria-20261201/hefesto-laravel-shared`) · Stack: paquete Laravel 11–13, PHP 8.4, spatie/activitylog, Filament 5 opcional · Qué hace: base compartida de los sistemas Hefesto (módulo de privacidad Ley 21.719, casts de cifrado, bitácora inmutable, RUT, SSO Keycloak, correo Graph, candados de seguridad) · Toca: auth sí (helpers SSO/MFA y políticas) / cobro no / datos personales sí

Alcance leído: `src/Casts/EncryptedSeguro.php`, `src/Privacidad/CifradoCast.php`, `RutHelper.php`, `RutValido.php`, `Sso/SsoClaims.php`, `Privacidad/Bitacora.php` (desvincular, registrarConstancia), `BitacoraEnBaseDeDatos.php`, `Modelos/EntradaBitacora.php`, `InmutabilidadEnBaseDeDatos.php` (alcance y columnas), migración de `privacidad_bitacora`, todas las llamadas a `RegistroDeEvidencia::registrar()` (payloads de `datos`), `Consentimientos.php`/`Informaciones.php` (ip_hash), `ResultadoDePropagacion::paraEvidencia`, `Http/Middleware/AccionIdempotente.php`, `Auditoria/*Policy.php`, `ListActivitiesBase.php`, `Errores/ReporteDeErrores.php`, `Seguridad/SegundoFactorEnProduccion.php`, `MfaCodeNotification.php`, `Correo/TransporteGraph.php` (hosts), `Imagen/DecodificadorAcotado.php`, `docs/privacidad/modulo.md` (rotación). Barrido `git grep` de secretos sin resultados.
No se leyó: `ConfiguracionDeCorreo`, comandos de consola (`ConfigurarCorreo`, `ProbarCorreo`, `LimpiarDatosOperativos`, `Diagnostico`, `ExportarRat`), `Supresiones`/`Rectificaciones`/`AplicarRetencion` más allá de los registros de evidencia, `Textos`, `Onboarding/*`, `Seguridad/CredencialesDePlantilla`, `PermisosBajoOctane`, `Health/SaludEcosistema`, tests y stubs. El paquete **no registra rutas** (el service provider no carga ninguna): la superficie HTTP es solo el middleware `AccionIdempotente`, que el adoptante monta. Sin interfaz propia: accesibilidad no aplica.

## Hallazgos

### [MEDIA] H1 `RutHelper` acepta ceros a la izquierda: el mismo RUT tiene varias formas «canónicas»
- Categoría: seguridad (integridad de identidad)
- Dónde: `src/RutHelper.php:15-18` (`clean` no quita ceros iniciales), `:21-30` (`normalize` los conserva), `:48-64` (`validate` los acepta: el 0 no altera el módulo 11, `:67-84`). Consumidores: `src/RutValido.php:18`, `src/Sso/SsoClaims.php:214-215`. Contraste: `format()` (`:44`) sí los pierde por el `(int)`, así que `normalize` y `format` del mismo valor no coinciden.
- Vector: un usuario (formulario con `RutValido`, o un claim `rut` de Keycloak) envía `01234567-4` en vez de `1234567-4`. Ambos validan y `normalize` devuelve cadenas distintas → un índice único sobre el RUT normalizado no detecta el duplicado, el resolver por RUT (`BuscaTitulares`, maestro de personas) no encuentra a la persona existente y se crea un segundo titular; peor: una solicitud ARCOP o una supresión sobre «uno» deja vivo al otro. También valida `000000-0` (cuerpo cero).
- Test que lo reproduce:
  ```php
  it('normaliza un RUT con ceros a la izquierda a la misma forma canónica', function () {
      expect(RutHelper::validate('01234567-4'))->toBeTrue()            // hoy: true
          ->and(RutHelper::normalize('01234567-4'))->toBe('1234567-4'); // hoy: '01234567-4' → falla
  });
  it('rechaza un RUT con cuerpo cero', function () {
      expect(RutHelper::validate('000000-0'))->toBeFalse(); // hoy: true → falla
  });
  ```
- Arreglo sugerido: en `clean()` hacer `ltrim` de ceros del cuerpo antes del DV (y rechazar cuerpo `0`/vacío en `validate`); añadir un test de idempotencia `normalize(normalize(x)) === normalize(ltrim0(x))`.

### [MEDIA] H2 `RutValido` valida una cadena con basura arbitraria si el RUT va dentro
- Categoría: seguridad (validación de entrada / inyección almacenada)
- Dónde: `src/RutValido.php:18` → `src/RutHelper.php:17` (`preg_replace('/[^0-9kK]/', '', …)` descarta todo lo demás antes de validar).
- Vector: cualquier usuario de un formulario con la regla `new RutValido` envía `"<img src=x onerror=alert``>12.345.678-5"` (sin dígitos ni `k` en la carga). `clean()` deja `123456785`, la regla pasa, y si el adoptante guarda `$request->rut` tal cual (no `RutHelper::normalize`) persiste la carga. Blade escapa por omisión, pero la carga llega a exportaciones CSV/Excel (inyección de fórmulas con `=`, `+`, `@`, que tampoco contienen dígitos), PDFs, columnas `->html()` de Filament o integraciones con el maestro de personas.
- Test que lo reproduce:
  ```php
  it('rechaza un RUT con caracteres ajenos al formato', function () {
      $falla = false;
      (new RutValido)->validate('rut', '=HYPERLINK("http://x")12.345.678-5', function () use (&$falla) { $falla = true; });
      expect($falla)->toBeTrue(); // hoy: false → falla
  });
  ```
- Arreglo sugerido: validar primero contra `^\d{1,2}(\.?\d{3}){2}-?[\dkK]$` (o `^[0-9.\-\s kK]+$`) y solo entonces limpiar; documentar que se persiste `RutHelper::normalize()`.

### [MEDIA] H3 `SsoClaims::rutDeClaims` toma el RUT de `preferred_username` (u otro atributo editable)
- Categoría: seguridad (autenticación / suplantación)
- Dónde: `src/Sso/SsoClaims.php:205-220` — recorre `rut`, `RUT`, `run`, `preferred_username` y devuelve el primero que pase el módulo 11.
- Vector: en un realm de Keycloak con autorregistro, «editar username» habilitado o el atributo `rut` editable por el usuario en el perfil de cuenta (el *user profile* de Keycloak deja los atributos editables por el usuario salvo que se restrinja), una persona se registra con username `12.345.678-5` (RUT ajeno, el DV es público y calculable). Si el controlador del adoptante vincula la cuenta local por RUT, inicia sesión como el titular/funcionario dueño de ese RUT. El helper no tiene forma de saber si el claim fue verificado; tampoco lo advierte.
- Test que lo reproduce:
  ```php
  it('no toma el RUT de preferred_username', function () {
      expect(SsoClaims::rutDeClaims(['preferred_username' => '12.345.678-5']))->toBeNull(); // hoy: '12345678-5'
  });
  ```
- Arreglo sugerido: aceptar solo un claim dedicado (`rut`) que el realm marque como de solo administrador / emitido por ClaveÚnica, quitar `preferred_username` (o exigir un parámetro explícito `confiarEnUsername: true`) y documentar en el docblock que el atributo debe ser no editable por el usuario.

### [MEDIA] H4 Bitácora: `titular_type` (y `created_at`) quedan reescribibles bajo el trigger de inmutabilidad
- Categoría: seguridad (integridad de la evidencia)
- Dónde: `src/Privacidad/InmutabilidadEnBaseDeDatos.php` — `COLUMNAS['privacidad_bitacora'] = ['sistema','evento','datos','ocurrido_en']`, `COLUMNAS_SOLO_HACIA_NULL = ['user_id','titular_id']`, `COLUMNAS_UNA_SOLA_VEZ = ['titular_ref']`; el docblock (≈línea 72) deja `titular_type` libre a propósito.
- Vector: quien tenga UPDATE sobre la tabla (el usuario de la aplicación lo tiene: el barrido lo necesita) — p. ej. vía una inyección SQL en el adoptante, tinker o un operador — ejecuta `UPDATE privacidad_bitacora SET titular_type = 'usuario' WHERE id = …`. Con `titular_id` intacto, la entrada «consentimiento.revocado» o «supresion.aplicada» pasa a colgar de otro sujeto (otro morph con el mismo id). El trigger se concibió justamente para impedir «volver a colgar de un titular cualquiera» una fila (docblock de `COLUMNAS_SOLO_HACIA_NULL`), y esta columna lo permite. Es además el hueco que queda **después** de aplicar los GRANT sin DELETE que el módulo recomienda. `created_at` libre permite mover una fila a uno u otro lado de la `$ventana` de `desvincular()` (`Bitacora.php` ≈línea 268) y asignarle o quitarle el `titular_ref`.
- Test que lo reproduce (MariaDB/Pg, mismo patrón que `InmutabilidadEnBaseDeDatosTest`):
  ```php
  it('rechaza reasignar el tipo de titular de una entrada de bitácora', function () {
      $id = DB::table('privacidad_bitacora')->insertGetId([
          'sistema' => 's', 'evento' => 'consentimiento.revocado', 'titular_type' => 'persona',
          'titular_id' => 1, 'datos' => '{}', 'ocurrido_en' => now(), 'created_at' => now(), 'updated_at' => now(),
      ]);
      expect(fn () => DB::table('privacidad_bitacora')->where('id', $id)->update(['titular_type' => 'usuario']))
          ->toThrow(QueryException::class); // hoy pasa sin error → falla
  });
  ```
- Arreglo sugerido: añadir `titular_type` a `COLUMNAS_SOLO_HACIA_NULL` (o congelarla en `COLUMNAS`, ya que `desvincular()` no la toca) y `created_at` a `COLUMNAS`, con una migración nueva que reinstale el trigger.

### [MEDIA] H5 `ip_hash` es SHA-256 sin sal de la IP: la IP en claro con otra ropa, en filas vivas
- Categoría: seguridad (datos personales, Ley 21.719 — minimización/pseudonimización)
- Dónde: `src/Privacidad/Consentimientos.php:113`, `src/Privacidad/Informaciones.php:69` (`hash('sha256', $ip)`); columnas `ip_hash` en las migraciones `2026_08_13_000003` y `2026_08_14_000112`. El propio módulo lo reconoce (`Bitacora.php:55-56`: «un sha256 sobre 2^32 direcciones … se revierten por fuerza bruta») pero solo lo suprime al anonimizar; mientras el titular vive, la IP es recuperable.
- Vector: cualquiera con lectura de la base (respaldo filtrado, réplica, un funcionario con acceso SQL) revierte todas las IPv4 en minutos con una tabla de 2^32 hashes; con la IP + `otorgado_en` correlaciona con logs de acceso. Se declara pseudonimizado algo que no lo es.
- Test que lo reproduce:
  ```php
  it('no guarda la IP revertible por fuerza bruta', function () {
      $c = app(Consentimientos::class)->otorgar($titular, $finalidad, $medio, ['ip' => '200.1.2.3']);
      expect($c->ip_hash)->not->toBe(hash('sha256', '200.1.2.3')); // hoy son iguales → falla
  });
  ```
- Arreglo sugerido: `hash_hmac('sha256', $ip_truncada, config('privacidad.clave_ip'))` con una clave dedicada fuera de la base (y truncar a /24 o /48 si basta para la evidencia).

### [BAJA] H6 `EncryptedSeguro` acepta texto plano y payloads manipulados como válidos
- Categoría: seguridad (integridad del cifrado)
- Dónde: `src/Casts/EncryptedSeguro.php:47-51` — ante cualquier `DecryptException` devuelve el valor crudo.
- Vector: quien escriba en la base sin pasar por el modelo (inyección SQL en otro punto, script de importación) planta un valor en claro en una columna «cifrada» y la app lo muestra como dato legítimo: la MAC de Laravel deja de proteger la integridad. Y si se rota/pierde la `APP_KEY`, el sistema muestra el ciphertext base64 en pantalla en vez de fallar, ocultando la incidencia. `CifradoCast` ya resuelve esto distinguiendo por forma del payload (`CifradoCast.php:115-134`), pero `EncryptedSeguro` se sigue usando en columnas operativas.
- Test que lo reproduce:
  ```php
  it('no lee como válido un payload cifrado que no valida su MAC', function () {
      $mal = base64_encode(json_encode(['iv' => 'a', 'value' => 'b', 'mac' => 'c', 'tag' => '']));
      expect(fn () => (new EncryptedSeguro)->get(new class extends Model {}, 'rut', $mal, []))
          ->toThrow(DecryptException::class); // hoy devuelve $mal → falla
  });
  ```
- Arreglo sugerido: reutilizar `CifradoCast::estaCifrado()` en `EncryptedSeguro::get` (tolerar solo lo que no tiene forma de payload) y registrar un warning cuando se lea texto plano, para saber cuándo terminó la migración.

### [BAJA] H7 Rotación de clave sin recifrado: `APP_PREVIOUS_KEYS` queda para siempre
- Categoría: seguridad (gestión de claves)
- Dónde: `docs/privacidad/modulo.md:86-87` (rotar con `APP_PREVIOUS_KEYS`); `src/Privacidad/Console/CifrarTextoLibreCommand.php:62` salta todo valor que ya «está cifrado», sin importar con qué clave; no hay comando de recifrado para `CifradoCast` ni `EncryptedSeguro`.
- Vector: tras una filtración de la `APP_KEY`, se rota, pero toda la evidencia ARCOP y las columnas `EncryptedSeguro` siguen cifradas con la clave comprometida, que debe quedar en `APP_PREVIOUS_KEYS` indefinidamente; un respaldo viejo más la clave filtrada sigue siendo legible y no hay forma de retirar esa clave.
- Test que lo reproduce:
  ```php
  it('recifra con la clave vigente lo escrito con una anterior', function () {
      // escribir con clave A, configurar clave B + previous_keys=[A], correr el comando
      $this->artisan('privacidad:cifrar-texto-libre --recifrar')->assertSuccessful(); // hoy la opción no existe
      config(['app.previous_keys' => []]);
      expect(Solicitud::first()->detalle)->toBe('texto'); // hoy: DecryptException
  });
  ```
- Arreglo sugerido: opción `--recifrar` que descifre y vuelva a cifrar por lotes con la clave actual (en ambos casts) y documentar el procedimiento de rotación completo.

### [BAJA] H8 `ReporteDeErrores` es lista negra por sufijo: el punto final del FQDN la salta
- Categoría: seguridad (transferencia internacional, Ley 21.719)
- Dónde: `src/Errores/ReporteDeErrores.php:61-82` — compara `$host === 'sentry.io' || str_ends_with($host, '.sentry.io')`.
- Vector: un DSN `https://clave@o123.ingest.sentry.io./456` (FQDN con punto final, resuelve igual) o cualquier SaaS compatible con el protocolo alojado fuera de Chile (p. ej. el GlitchTip hospedado) pasa el candado y las trazas con datos personales salen del país. Requiere quien edite el `.env`, pero el candado existe justamente para ese error.
- Test que lo reproduce:
  ```php
  it('no engancha un DSN de sentry.io con punto final', function () {
      config(['sentry.dsn' => 'https://k@o1.ingest.sentry.io./1']);
      expect(ReporteDeErrores::vaADestinoPropio())->toBeFalse(); // hoy true → falla
  });
  ```
- Arreglo sugerido: `rtrim($host, '.')` y, mejor, lista blanca de hosts propios (`config('privacidad.hosts_errores')` con dominio Hefesto por omisión).

### [BAJA] H9 `AccionIdempotente` guarda en caché, en claro y 24 h, el cuerpo completo de la respuesta
- Categoría: seguridad (datos personales en almacenamiento secundario)
- Dónde: `src/Http/Middleware/AccionIdempotente.php:138-143`, TTL `config/idempotencia.php:17`.
- Vector: un POST cuya respuesta JSON trae datos del titular (la ficha creada, un RUT) queda copiado en Redis sin cifrar y fuera de las rutinas de supresión/retención del módulo de privacidad; una supresión ARCOP no lo alcanza durante 24 h y un volcado de Redis lo expone.
- Test que lo reproduce:
  ```php
  it('no deja el cuerpo de la respuesta legible en la caché', function () {
      // ruta POST con el middleware que responde ['rut' => '12345678-5'], usuario autenticado, Idempotency-Key fija
      $clave = AccionIdempotente::claveDeCache($usuario, 'POST ruta', $uuid);
      expect(json_encode(Cache::get($clave)))->not->toContain('12345678-5'); // hoy lo contiene
  });
  ```
- Arreglo sugerido: cifrar el cuerpo con `Crypt::encryptString` al guardarlo (o guardar solo status + id del recurso) y bajar el TTL por omisión.

## Por confirmar
- **Blind index de RUT:** el paquete no ofrece índice ciego; `BuscaTitulares` (`src/Privacidad/Contratos/BuscaTitulares.php`) documenta que el adoptante busca por RUT contra `nro_documento_norm` en claro. Si algún adoptante cifra el RUT con `EncryptedSeguro` y necesita búsqueda, conviene un `hash_hmac` con clave dedicada en el paquete antes de que cada sistema invente un `sha256($rut)` sin sal (que sería reversible: el espacio de RUT es < 10^8). Revisar en los adoptantes.
- **`ResultadoDePropagacion::noCorrespondia($motivo)`** (`src/Privacidad/ResultadoDePropagacion.php:75-85,128-131`): el motivo es texto libre del adoptante y va a `privacidad_bitacora.datos`, que no está cifrada. El docblock lo prohíbe, pero nada lo impide por código. Revisar los adoptantes que lo llaman.
- **GRANT sin DELETE** sobre `privacidad_bitacora`/`privacidad_textos`: la inmutabilidad frente a borrado y `REPLACE INTO` depende de un paso de adopción (lo dice `InmutabilidadEnBaseDeDatos`). No se verificó en ningún despliegue; `privacidad:diagnostico` podría comprobarlo con `SHOW GRANTS`.
- **`emails.auth.mfa`**: con `MAIL_MAILER=log` el código MFA queda en el log (`src/MfaCodeNotification.php:10-12`, declarado). `SegundoFactorEnProduccion` no revisa el mailer; comprobar que ningún adoptante en producción use `log`.

## Lo que está bien (breve)
- Cifrado: se usa el `Encrypter` de Laravel (IV aleatorio por valor, MAC HMAC-SHA256, cifrado autenticado), sin cripto propia; `CifradoCast` distingue texto plano de payload por forma y truena ante MAC inválida; respeta `APP_PREVIOUS_KEYS`.
- Bitácora: `datos` solo lleva ids y nombres de campo (verificadas las 20 llamadas a `registrar()`), nunca el mensaje de la excepción; motivos y fundamentos cifrados en sus columnas; trigger de motor contra UPDATE con direccionalidad en `user_id`/`titular_id`/`titular_ref`; `titular_ref` con `Str::random(32)` y no ULID; IP no se guarda en la bitácora.
- Middleware de idempotencia aislado por clase+id de usuario+método+ruta (sin IDOR), con lock y sin replicar cabeceras.
- `TransporteGraph` usa hosts fijos (sin SSRF); `DecodificadorAcotado` verifica tipo real con fileinfo, acota bytes y píxeles y re-codifica sin EXIF; políticas de auditoría delegan en permisos Shield; candado de MFA en producción y de destino de errores existen y están probados.
- Sin secretos en el árbol (`git grep` de patrones de clave/credencial sin resultados).
