# Huella nativa en la app de terreno (APK 1.3.9): ingreso con BiometricPrompt + Keystore

Base: `origin/develop` dfb7be74 (#331 y #340 ya integrados por merge).

**Registro:** todo está construido en `ee887f65` (aprobado por Antigravity y Claude en `apk-huella-v3`); el único cambio desde ahí es el merge de develop con #340 (`composer.lock`, league/csv 9.29.1). No hay nada que construir. Un slug anterior (`apk-huella-final`) fue rechazado por la compuerta mecánica porque un anexo del arquitecto pedía PHPStan sobre `tests/`; ese slug no llegó a tener revisión de modelo. Los rojos TDD de las tareas 1 a 6 están en el registro de `apk-huella` y el de la 7 en el de `apk-huella-final`; acá se registra el verde completo sobre el merge, más `composer audit` (lo que frenó el CI) y las pruebas JVM forzadas.

**Por qué existe este plan:** las tareas 1 a 6 ya están construidas y Claude las aprobó (plan `apk-huella`, ronda 1). El coordinador pidió una segunda casa sobre el diff completo contra develop actual y quitar `DELETE` de CORS. Único cambio de contrato: quitar la huella pasa de `DELETE /` a `POST quitar` (tarea 7). La revisión cubre TODO el diff.
 Entidad: Municipalidad de Graneros. Zona sensible (auth, migraciones, routes).
Crítica DeepSeek: sin saldo; se sella con `ARQ_CRITICA_PLAN=0` (instrucción del coordinador).

## Diagnóstico

- `app/Http/Controllers/Api/TokenTerrenoController.php` (`respuestaConToken`): emite el token `terreno`, lo liga a `dispositivos_de_terreno` y sólo escribe `segundo_factor_en` si lo recibe. Hoy sólo se lo pasa `SegundoFactorDeTerrenoController::resolver()`.
- `app/Http/Middleware/ExigirSegundoFactorDeTerreno.php` + `app/Support/Terreno/SegundoFactorDeTerreno.php`: con el interruptor encendido, cada petición exige esa marca (#308). NO se tocan.
- `app/Support/Terreno/TelefonosDeTerreno.php`: revocar un teléfono borra los tokens ligados; `motivoDeBloqueo()`/`quedoRevocado()`.
- `app/Models/User.php` (`booted`, cambio de contraseña), `app/Support/CorteDeAccesoPorCambioDeRoles.php` (`revocarTokensDeTerreno` sale temprano con 0 tokens), `app/Support/Acceso/DesvinculacionDeFuncionario.php`, `app/Console/Commands/RevocarTokensDeTerreno.php` (sale temprano con 0 tokens): son los puntos que hoy cierran acceso y que tienen que cerrar también la llave.
- `android/app/src/main/java/.../MainActivity.java` registra plugins propios; las reglas puras van en clases `ReglasDe*` probadas en la JVM.
- `resources/app-terreno/turno.ts` `entrar`/`trasIngresar`/`completarIngreso`; `api.js` `pedirSinToken`/`guardarSesion`/`identidadParaIngresar`.
- #331 toca `ExigirMetodoFuerte` y `AppServiceProvider` (4 rutas): no editar `ExigirMetodoFuerte`; en `AppServiceProvider` sólo agregar dos RateLimiter junto a `terreno-segundo-factor`. #315 toca `api.js` desde `fijarTransporteDelRastro` hacia abajo, `turno.ts` (import ~110, `cargarTurno`/~3018), `Terreno.tsx` (primera línea de import y ~309): insertar lejos de esas zonas y no reformatear.

### Amenazas y decisiones

1. **No elevar la sesión.** Inscribir exige un token `terreno` con `segundo_factor_en` de los últimos 10 minutos, SIEMPRE (aunque el interruptor del 2FA esté apagado), y que el token NO haya salido de una huella (`credencial_de_huella_id` null). Así una huella no inscribe a otra ni un token de contraseña sola consigue la marca. Los tokens existentes nunca se marcan: la huella emite uno nuevo.
2. **2FA:** posesión (clave no exportable en TEE/StrongBox) + inherencia (biometría clase 3 por cada uso), inscrita tras contraseña+2FA. Por eso el token sale con `segundo_factor_en = now()`. La credencial vence a los 90 días: después hay que volver a contraseña + 2FA.
3. **Atestación verificada en el servidor**, no declarada por el cliente: cadena hasta una raíz de Google fijada por clave pública.
4. **Retos de un solo uso** (atómico), 180 s, ligados a credencial y a instalación.
5. **Sin oráculo:** pedir reto siempre responde lo mismo, exista o no la credencial; todo rechazo del ingreso previo a una firma válida responde 422 `huella_no_valida`.
6. **Revocación:** por teléfono (panel), por la propia persona, por contraseña, por roles, por desvinculación y por `terreno:revocar-tokens`. Además, al ingresar se revalida todo (defensa en profundidad).
7. **Respaldo:** contraseña + 2FA sigue intacto y siempre visible.
8. **Interruptor `ingreso-con-huella`, nace APAGADO.** Guarda de encendido: versión publicada >= 1.3.9 (10309).
9. `invalidatedByBiometricEnrollment` no viaja en la atestación: lo impone el Keystore (la clave queda ligada al SID biométrico). Se dice así, sin afirmar que el servidor lo verifica.
10. Se guarda lo mínimo (Ley 21.719): ninguna biometría sale del teléfono; sólo una clave pública.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: hay un solo formato de atestación y un solo método nuevo de ingreso; introducir Strategy sobre los métodos sería anticipación sin tres casos.

## Reglas para el constructor

- Comandos SIEMPRE así: PHP `.superpowers/minimax/apk-huella-v4/pest.sh <archivos>`; Gradle `.superpowers/minimax/apk-huella-v4/gradle.sh <tareas>`; PHPStan `.superpowers/minimax/apk-huella-v4/pesado.sh ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` (sin rutas: la configuración del repo, nivel 8, `paths: app`; `tests/` no se analiza); JS `.superpowers/minimax/apk-huella-v4/pesado.sh npx vitest run <archivos>` y `npx tsc --noEmit`. Pint: `vendor/bin/pint <archivos tocados>` (nunca --dirty). Sin --parallel, sin suite completa, sin emulador, sin composer/npm install.
- Registrar con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh apk-huella-v4 <N> [--rojo] '<comando>'`: un rojo y un verde por tarea con SU número.
- Commits en español, `git commit --only -- <rutas>`, SIN atribución a IA. Sin push. No tocar composer.json/lock, workflows, `.env*`, versión publicada ni `package.json`.
- Docblocks en español explicando el porqué, como los hermanos. `declare(strict_types=1)`, clases `final`.

## Tarea 1: Atestación de clave de Android

Archivos: `app/Support/Terreno/Huella/{VerificadorDeAtestacion,ClaveAtestada,AtestacionInvalida}.php`, `app/Support/Terreno/Huella/raices-de-google.pem` (copiar EXACTO `.superpowers/minimax/apk-huella-v4/raices-de-google.pem`: dos raíces oficiales de https://android.googleapis.com/attestation/root, RSA f92009e853b6b045 y EC «Key Attestation CA1»), `tests/Support/CadenaDeAtestacion.php` (generador de cadenas de prueba), `tests/Feature/Huella/VerificadorDeAtestacionTest.php`.

```php
final class VerificadorDeAtestacion {
    /** @param list<string>|null $raices PEM; null = las de Google. Sólo los tests inyectan otras, por el constructor: no hay variable de entorno que las cambie. */
    public function __construct(private readonly ?array $raices = null) {}
    /** @param list<string> $cadenaDer hoja primero. @throws AtestacionInvalida */
    public function verificar(array $cadenaDer, string $retoBinario): ClaveAtestada;
}
final readonly class ClaveAtestada { public function __construct(public string $clavePublicaPem, public string $nivel /* 'tee'|'strongbox' */) {} }
```

Reglas (cualquier fallo, incluida una excepción del parser o un DER con basura al final => `AtestacionInvalida`; el motivo es una constante corta, sin volcar datos):
- 2 a 6 certificados, cada uno <= 8 KiB; X.509 legible por openssl.
- Cada cert firmado por el siguiente (`openssl_x509_verify` === 1) y emisor/sujeto encadenados. La clave pública (SPKI) del último es igual a la de una raíz confiable Y el último verifica con esa clave. Se fija la CLAVE y no el certificado porque Google reemite la misma raíz con otras fechas. NO se miran fechas de los certificados: las cadenas de fábrica llevan raíces e intermedios vencidos y hojas con validez simbólica; la frescura la da el reto.
- Toda no-hoja tiene basicConstraints CA:TRUE y NINGUNA no-hoja trae la extensión `1.3.6.1.4.1.11129.2.1.17` (si no, una clave atestada podría firmar una hoja falsa). La hoja la trae exactamente una vez y no es CA.
- KeyDescription: `attestationSecurityLevel` y `keymasterSecurityLevel` en {1 TEE, 2 StrongBox} e iguales o más fuertes que TEE; `attestationChallenge` === reto binario (`hash_equals`).
- `teeEnforced`: purpose [1] == {2 SIGN} exacto; algorithm [2] == 3 EC; ecCurve [10] == 1 P-256 (o ausente con keySize [3] == 256); noAuthRequired [503] AUSENTE en teeEnforced y en softwareEnforced; userAuthType [504] == 2 exacto (biometría, sin PIN ni contraseña); authTimeout [505] AUSENTE en ambas (autenticación por cada uso); origin [702] == 0 GENERATED; rootOfTrust [704] con deviceLocked TRUE y verifiedBootState == 0.
- `attestationApplicationId` [709] (softwareEnforced): exactamente el paquete `cl.graneros.seguridad.terreno` y conjunto de firmas EXACTAMENTE {`edd3b0d8f896790eb1ab8c86fb1f3f79c1c457fea4f6d040bb88f4eab546252d`} (constantes de clase; es el certificado con que se firma la release, dato público). Un APK de depuración, por diseño, no puede inscribir huella en ningún servidor.
- La clave pública de la hoja es EC `prime256v1` (openssl).
- Parser: `SpomkyLabs\Pki\ASN1` (ya instalado, transitivo de laravel-muni-mfa → webauthn). Un test candado exige `class_exists(\SpomkyLabs\Pki\ASN1\Element::class)`. No escribir un parser DER propio. Cuidado: los tags altos ([503], [702]...) llegan como Tagged; extraer por número de tag con verificación de tipo y sin aceptar tags duplicados.

Generador de prueba `Tests\Support\CadenaDeAtestacion`: raíz EC → intermedio CA → hoja con openssl (archivo .cnf temporal con `1.3.6.1.4.1.11129.2.1.17=DER:…` y basicConstraints), armando la KeyDescription con la misma librería ASN1, con opciones para alterar cada campo. Claves efímeras en cada corrida. Debe exponer además la clave privada de la hoja para firmar.

Tests (todos obligatorios): acepta TEE y StrongBox; y RECHAZA: reto distinto; nivel software (0) en cualquiera de los dos niveles; noAuthRequired en tee y en software; userAuthType 1 y 3; authTimeout presente; purpose con VERIFY además de SIGN; origin importado; bootloader desbloqueado; verifiedBootState 2; rootOfTrust ausente; paquete distinto; firma de APK distinta; dos firmas; RSA; curva P-384; raíz no confiable; intermedio no CA; hoja atestada que firma otra hoja (extensión en no-hoja); firma rota; cadena de 1 y de 7; certificado gigante; basura; KeyDescription truncada. Más: las dos raíces del PEM se leen y su SHA-256 de la SPKI en PEM (`openssl_pkey_get_details()['key']`) coincide con `0777a1b9be127529c4ade89e2c25058f5c7d17791432eb342387cb08c88736ab` y `022ae1af59a26316ac434f60d7f5a350ec41e0461dda705f2e56f42be55f3590`.

Verificación: `.superpowers/minimax/apk-huella-v4/pest.sh tests/Feature/Huella/VerificadorDeAtestacionTest.php` → todo verde; PHPStan de los archivos → No errors.

## Tarea 2: Modelo, migración y servicio de credenciales; revocación en todos los caminos

Migración `2026_11_25_100000_crear_credenciales_de_huella.php` + `docs/migraciones/2026-11-25-credenciales-de-huella.sql.txt` (mismo formato que `2026-11-23-segundo-factor-en-tokens.sql.txt`, contrastada con `migrate --pretend` en la base del carril):
- `credenciales_de_huella`: id; `identificador` uuid único; `user_id` FK cascade; `dispositivo_de_terreno_id` FK cascade, ÚNICO (una por teléfono y cuenta); `clave_publica` text; `nivel` string(10); `huella_de_clave` char(64) (HMAC de la contraseña vigente); `inscrita_en` timestamp(6)->nullable; `ultimo_uso_en` timestamp nullable; `vence_en` timestamp nullable; timestamps.
- `personal_access_tokens.credencial_de_huella_id` unsignedBigInteger nullable, indexada, SIN FK: al quitar la propia huella el token vivo sigue marcado como «salió de una huella» (con nullOnDelete quedaría habilitado para inscribir otra: elevación).

`App\Models\CredencialDeHuella` (hidden `clave_publica`,`huella_de_clave`; casts; factory) y `App\Support\Terreno\Huella\CredencialesDeHuella`:
```php
public const INTERRUPTOR = 'ingreso-con-huella';
public const VIGENCIA_DIAS = 90;
public const MINUTOS_DEL_SEGUNDO_FACTOR = 10;
public function revocarDeCuenta(User $u): int;            // borra credenciales y tokens con esa credencial
/** @param list<int> $ids */ public function revocarDeTelefonos(array $ids): int;
public function revocarTodas(): int;
public function quitarConservandoLaSesion(DispositivoDeTerreno $t): int; // sólo la credencial
public static function huellaDeClave(User $u): string;    // hash_hmac sha256, dominio 'credencial-de-huella:', app.key
/** null = sirve; si no, motivo interno (nunca sale en la respuesta) */ public function motivoDeRechazo(CredencialDeHuella $c, User $u): ?string;
```
`motivoDeRechazo`: vencida; `huella_de_clave` no coincide; cuenta no vigente o sin rol patrullero; `sesiones_validas_desde` no nulo y >= `inscrita_en` (mirar cómo lo compara `CerrarSesionesRevocadas`, microsegundos); teléfono con `user_id` distinto, sin identificar o revocado.

ORDEN OBLIGATORIO al revocar: PRIMERO borrar credenciales (serializa con el `lockForUpdate` del ingreso), DESPUÉS tokens, para que un token emitido en la carrera también caiga. En `TelefonosDeTerreno::revocarConDetalle` la revocación de credenciales va ANTES del update de `dispositivos_de_terreno` (mismo orden de candados que el ingreso, sin interbloqueo); respeta las filas protegidas (`$ids`). Rehabilitar NO devuelve credenciales.

Conectar: `TelefonosDeTerreno::revocarConDetalle`; `User::booted` cambio de password (antes de borrar tokens; corre aunque no haya tokens; el conteo `credenciales_revocadas` va en la traza sólo si > 0, y la traza existe si se revocó cualquiera de los dos); `CorteDeAccesoPorCambioDeRoles` al perder el rol (ANTES del retorno temprano por 0 tokens); `DesvinculacionDeFuncionario` (desvincular y reincorporar); `RevocarTokensDeTerreno`: sin alcance => todas; `--patrullero` => las de la cuenta; `--dispositivo` => las de los teléfonos ligados a los tokens barridos; `--seco` no borra; si no hay tokens pero sí credenciales en el alcance, las revoca y es SUCCESS (antes de los retornos tempranos, pero respetando las mismas validaciones y confirmaciones que borran tokens). Mensaje y log suman el conteo sólo si > 0, para no romper los textos que otros tests esperan. `revocarSinSegundoFactor` NO toca credenciales (ya nacieron con 2FA). `PurgarTelefonosDeTerreno`: sin cambios (la FK cascade limpia).
En `UserResource::detalleDelTelefono` agregar «Entra con huella» si el teléfono tiene credencial (precargada, sin N+1) — la relación `credencialDeHuella()` hasOne en `DispositivoDeTerreno`.

Interruptor: `config/features.php` (false, con comentario), `InterruptoresAdministrables` (nombre «Ingreso con huella en la app de terreno», consecuencias honestas: apagar impide ingresos e inscripciones nuevas, no cierra sesiones abiertas; sin datos biométricos en el servidor), `CapacidadDeLaApp::IngresoConHuella` = 10309 / '1.3.9' / «permite ingresar con la huella», `GuardasDeEncendido`. Ajustar sólo los tests de listas cerradas que lo exijan.

Tests `tests/Feature/Huella/RevocacionDeCredencialesTest.php`: cada camino borra credencial Y su token (contraseña, rol, rol con 0 tokens, desvinculación, revocar teléfono, comando sin alcance / con patrullero / con dispositivo / seco no borra / sólo credenciales), credencial de otra cuenta intacta, fila protegida intacta, rehabilitar no la devuelve, cada `motivoDeRechazo`, interruptor nace apagado, guarda de encendido con 10308 rechaza y con 10309 acepta.

Verificación: pest del archivo + `tests/Feature/TelefonoVinculado tests/Feature/RevocarTokensDeTerrenoTest.php tests/Feature/CambiadorDeInterruptoresTest.php tests/Feature/InterruptoresDeFeaturesTest.php tests/Feature/Interruptores tests/Feature/RotarLaContrasenaCierraLasSesionesTest.php tests/Feature/Trazabilidad/PurgaDeTelefonosDeTerrenoTest.php` verde.

## Tarea 3: Endpoints

Controladores `App\Http\Controllers\Api\Huella{Inscripcion,Ingreso}Controller` y `App\Support\Terreno\Huella\RetoDeHuella`.

`RetoDeHuella`: 32 bytes aleatorios en hex; en caché sólo bajo su SHA-256; `emitir(string $proposito, array $ligadura, int $segundos): string` y `consumir(string $proposito, string $reto): ?array`. Consumo ATÓMICO: `Cache::add('terreno:huella:usado:'.$hash, 1, ttl)` debe devolver true y después se lee y se olvida; formato `^[0-9a-f]{64}$/D`. Propósitos separados: un reto de inscripción no sirve para ingresar.

Mensajes firmados (bytes ASCII, separados por dominio; ECDSA P-256 SHA-256, firma DER en base64 estricto):
- inscripción: `cl.graneros.seguridad.terreno/huella/inscripcion/v1\n{reto}\n{credencial}`
- ingreso: `cl.graneros.seguridad.terreno/huella/ingreso/v1\n{reto}\n{credencial}\n{instalacion}`

Rutas (routes/api.php, prefijo `terreno/huella`, nombres `api.terreno.huella.*`):
- Autenticadas, pila `[ExigirVersionMinimaDeTerreno, 'auth:sanctum', 'throttle:terreno-huella-inscripcion', ExigirSegundoFactorDeTerreno, SoloHabilidadDeTerreno, 'sin-cache']` (ForzarRespuestaJson si los hermanos sin turno lo necesitan):
  - `POST inscripcion/reto` → 200 `{reto, credencial (uuid v4), vence_en_s: 300}`. Ligado al id del token, al teléfono y al uuid.
  - `POST inscripcion` `{reto, cadena: array 2..6 de base64 <= 12000, firma}` → 201 `{credencial, vence_en}`. Consume el reto; verifica que sea del MISMO token; atestación con `hex2bin(reto)`; firma del mensaje con la clave atestada; transacción: borra las credenciales anteriores del MISMO APARATO (toda fila con ese `identificador_hash`, de cualquier cuenta: una por aparato; la de otra cuenta con sus tokens de huella) y crea la nueva. Rechazo 422 `atestacion_no_valida` (texto: «Este teléfono no puede usar la huella de forma segura. Sigue entrando con tu contraseña y el código.»). Auditoría `activity('seguridad')` performedOn cuenta: «Huella inscrita en la app de terreno» con `nivel`, ip_hash. Nada del certificado ni de la clave al log.
  - `POST quitar` (nombre `api.terreno.huella.quitar`) → 204: quita la credencial del teléfono del token, conservando la sesión. Funciona con el interruptor apagado. Auditada.
  - Condiciones de inscripción (reto y alta): interruptor encendido (si no, 409 `huella_apagada`); rol patrullero (403); token ligado a teléfono identificado y no revocado (409 `telefono_sin_identificar` / TelefonosDeTerreno::rechazar); `credencial_de_huella_id` null y `segundo_factor_en` >= now()-10 min (si no, 403 `segundo_factor_reciente`: «Para activar la huella, vuelve a entrar con tu contraseña y el código.»). El token de demo espejo queda fuera por no tener teléfono.
- Públicas, pila `[ExigirVersionMinimaDeTerreno, 'throttle:terreno-huella-ingreso', 'sin-cache']`:
  - `POST reto` `{credencial uuid, instalacion}` → SIEMPRE 200 `{reto, vence_en_s: 180}` con interruptor encendido; 409 `huella_apagada` apagado. No consulta la base.
  - `POST ingresar` `{credencial, reto, firma, dispositivo max:60, instalacion, modelo?}`:
    1. interruptor; 2. consumir reto y comparar credencial+instalacion con `hash_equals`; 3. `DB::transaction(..., 3)`: credencial con `lockForUpdate` (primera consulta de la transacción), cuenta `vigentes()`, teléfono cuya `identificador_hash` === `TelefonosDeTerreno::huella($instalacion)`, firma válida (`openssl_verify === 1`); si algo de eso falla → 422 `huella_no_valida` uniforme; 4. `motivoDeRechazo` no nulo → se borra la credencial (con sus tokens) salvo teléfono revocado, y 422 uniforme; teléfono revocado → `TelefonosDeTerreno::rechazar` (recién con firma válida); 5. `TokenTerrenoController::respuestaConToken(..., now(), credencial)` y la respuesta suma `correo` (la propia cuenta: lo necesita la custodia de audio del teléfono); `ultimo_uso_en`; `Auditoria::registrar('mfa.verificado', $u, ['metodo'=>'huella','via'=>'terreno'])`. Fallo con credencial existente: `mfa.fallido` metodo huella, sin gastar los topes de la cuenta (una firma no se adivina y sería DoS).
    Ojo: un rechazo que borra la credencial debe CONFIRMAR la transacción (devolver, no lanzar).
- `respuestaConToken` gana `?CredencialDeHuella $credencial = null` al final: escribe `credencial_de_huella_id`, y agrega `huella_disponible: true` a la respuesta SÓLO si interruptor encendido, `$segundoFactorEn !== null`, `$credencial === null` y teléfono identificado (apagado: respuesta idéntica a hoy). El token de huella reemplaza al del mismo teléfono como siempre. Actualizar el docblock de `segundo_factor_en` en ese método y en `SegundoFactorDeTerreno` (comentario solamente): ahora lo pasan dos emisores.
- RateLimiter: `terreno-huella-ingreso` 60/min por IP y 10/min por hash de credencial (string o ''); `terreno-huella-inscripcion` 6/min por usuario.

Tests `tests/Feature/Huella/{InscripcionDeHuellaTest,IngresoConHuellaTest}.php`, con `VerificadorDeAtestacion` enlazado a la raíz de prueba por `$this->app->instance()`:
Inscripción: feliz (fila, 201, auditoría); token sin marca 403 con interruptor 2FA encendido Y apagado (encendido da 401 mfa_requerido del middleware); marca de hace 11 min 403; token salido de huella 403 (también tras quitar la huella); sin teléfono 409; apagado 409; reto reutilizado, vencido, de otro token, de ingreso → rechazo; atestación de otro reto; firma de otra clave; re-inscribir reemplaza; otra cuenta en el mismo aparato desplaza a la anterior y sus tokens; token comodín `['*']` y sesión web rechazados; throttle.
Ingreso: feliz → token que pasa `GET /api/patrullero/turno` con `segundo-factor-de-terreno` encendido y turno abierto, con marca y credencial ligada; NO cambia otros tokens de la cuenta en otros teléfonos; reto de un solo uso (segunda vez 422); reto vencido (`travel`); reto de otra credencial / otra instalación; firma de inscripción reutilizada como ingreso; firma alterada; credencial inexistente da el mismo status y cuerpo que firma mala, y el reto mismo cuerpo/forma; vencida a 90 días; contraseña cambiada por consulta directa (sin evento) → 422 y credencial borrada; sin rol; desvinculada; `sesiones_validas_desde` posterior; teléfono revocado → 403 telefono_revocado sin token; carrera: revocar el teléfono en `PersonalAccessToken::created` no deja token vivo (patrón de RevocadoEntreRevisionYEmisionTest); apagado 409; versión mínima 426; respuesta `no-store`; contraseña + 2FA sigue funcionando con la credencial inscrita; la respuesta del ingreso normal con interruptor apagado no trae `huella_disponible`; el token de huella no puede pedir `inscripcion/reto`.

Verificación: `pest.sh tests/Feature/Huella tests/Feature/SegundoFactorDeTerreno tests/Feature/TelefonoVinculado tests/Feature/TokenAppTerrenoTest.php tests/Feature/VersionMinimaDeTerrenoTest.php tests/Feature/CuposDeTerrenoSeparadosTest.php tests/Feature/ApiExigeSegundoFactorTest.php` verde; PHPStan de todo lo tocado sin errores.

## Tarea 4: Plugin Android

`android/variables.gradle`: `androidxBiometricVersion = '1.1.0'`; `android/app/build.gradle`: `implementation "androidx.biometric:biometric:$androidxBiometricVersion"`. Permiso `USE_BIOMETRIC` lo aporta la librería.
`ReglasDeHuella.java` (pura JVM, package-private): `mensajeDeInscripcion(reto, credencial)`, `mensajeDeIngreso(reto, credencial, instalacion)`, `formaDeReto`, `formaDeUuid`, `retoABytes(hex)`, `disponibilidad(int canAuthenticate)` → 'disponible'|'sin-huellas'|'sin-sensor'|'no-disponible', `codigoDeError(int errorDelPrompt)` → 'cancelada'|'bloqueada'|'fallo', `soportada(int sdk)` (sdk >= 28: a partir de ahí hay StrongBox/`setUnlockedDeviceRequired`; por debajo se sigue con contraseña).
`ClaveDeHuella.java`: alias `terreno.huella`, EC secp256r1, PURPOSE_SIGN, DIGEST_SHA256, `setUserAuthenticationRequired(true)`, `setInvalidatedByBiometricEnrollment(true)`, API>=30 `setUserAuthenticationParameters(0, KeyProperties.AUTH_BIOMETRIC_STRONG)`, menor: `setUserAuthenticationValidityDurationSeconds(-1)`; `setUnlockedDeviceRequired(true)`; `setAttestationChallenge(reto)`; StrongBox si `FEATURE_STRONGBOX_KEYSTORE`, con reintento sin StrongBox ante `StrongBoxUnavailableException`. `generar`, `cadena()` (List<byte[]>), `firmador()` (Signature initSign; `KeyPermanentlyInvalidatedException`/`UnrecoverableKeyException`/clave ausente → borrar y lanzar `HuellaInvalidada`), `borrar`.
`HuellaPlugin.java` (`@CapacitorPlugin(name="Huella")`, registrado en MainActivity): `disponible()`; `inscribir({reto, credencial})` → genera, pide `BiometricPrompt` con `CryptoObject(Signature)` y `setAllowedAuthenticators(BIOMETRIC_STRONG)` (NUNCA DEVICE_CREDENTIAL; botón negativo «Usar contraseña» / «Ahora no»), firma el mensaje ARMADO EN NATIVO (el JS no entrega bytes a firmar) → `{cadena: string[], firma}`; si se cancela o falla, borra la clave; `firmar({reto, credencial})` → `{firma}` (la instalación la lee nativo con `IdentificadorDeInstalacion`); `borrar()`. Rechazos con código estable: `huella_cambiada`, `cancelada`, `bloqueada`, `no_disponible`, `fallo`. Un solo prompt a la vez; prompt en el hilo de UI; generación de clave fuera del hilo principal. `onAuthenticationFailed` no cierra nada (el sistema reintenta).
Ningún `Log` con reto, firma ni clave.

Tests JVM `ReglasDeHuellaTest.java` (mensajes byte a byte iguales a los del servidor, formas, mapeos) + un test vitest candado `resources/app-terreno/huella-nativa-candado.test.ts` que lee los Java y exige: `setUserAuthenticationRequired(true)`, `setInvalidatedByBiometricEnrollment(true)`, `AUTH_BIOMETRIC_STRONG`, `BIOMETRIC_STRONG`, `CryptoObject`, `setAttestationChallenge`, ausencia de `DEVICE_CREDENTIAL` y `BIOMETRIC_WEAK`, y plugin registrado en MainActivity.

Verificación: `.superpowers/minimax/apk-huella-v4/gradle.sh testDebugUnitTest assembleDebug -PterrenoMinificar` → BUILD SUCCESSFUL (R8 incluido; correr antes `npm run -s app:sync`, cuyos productos están ignorados por git; si aparece algo versionado cambiado por sync que no sea de este plan, revertirlo).

## Tarea 5: App (TypeScript/React)

`resources/app-terreno/huella.ts`: envuelve el plugin (degrada solo fuera del APK), guarda en Preferences `terreno.huella` SÓLO `{credencial}` (ni nombre ni correo). Sobrevive a `salir()` (es lo que permite volver a entrar) y se documenta junto al test de borrado al salir. `api.js` (junto a `reenviarCodigoDeIngreso`) + `api.d.ts`: `pedirRetoDeHuella`, `ingresarConHuella`, usando `pedirSinToken`, identidad e `guardarSesion`; inscribir/quitar van con Bearer pero sin `pedir()` de patrullero: mirar cómo se llama la ruta autenticada del catálogo/audio y reutilizar; el 401 ahí debe pasar por el mismo tratamiento de `errorSiPideSegundoFactor`.
`turno.ts`: `entrarConHuella()` (reto → firmar → ingresar → `trasIngresar(cuerpo.correo, cuerpo)`), `activarHuella()`, `quitarHuella()`; estado `huellaInscrita: boolean`, `ofrecerHuella: boolean` (true sólo tras `completarIngreso` con `huella_disponible`, biometría disponible y sin credencial local; se apaga a los 10 minutos, al activar, al descartar y en `salir()`). `huella_no_valida` o `huella_cambiada` → borrar credencial y clave locales y avisar: «La huella de este teléfono ya no sirve. Entra con tu contraseña y el código, y vuelve a activarla.» Cancelar no borra nada ni muestra error. Sin red: aviso, no borra. `huella_apagada`: aviso, no borra. Al entrar con contraseña otra cuenta o la misma con credencial local previa no se toca. El interruptor de reingreso congelado funciona igual por `trasIngresar`.
UI: `ui/IngresoConHuella.tsx` (botón «Entrar con huella» sobre el formulario, sólo si `huellaInscrita`; el formulario de contraseña SIEMPRE visible) y `ui/ActivarHuella.tsx` (tarjeta en sin-turno y en turno mientras `ofrecerHuella`: texto «Actívala sólo si todas las huellas guardadas en este teléfono son tuyas: cualquiera de ellas podrá entrar con tu cuenta.», botones «Activar huella» y «Ahora no»), y «Quitar la huella de este teléfono» en `PantallaSinTurno` si `huellaInscrita`. Reusar `Boton`, clases existentes, `role`/labels, 44 px, sin color como único portador, sin voseo (hay candado). `Terreno.tsx`: sólo inserciones.

Tests vitest: `huella.test.ts`, `turno-huella.test.ts`, `ui/IngresoConHuella.test.tsx`, `ui/ActivarHuella.test.tsx`: cada rama anterior, formulario siempre presente, Preferences sólo con `{credencial}`, `salir()` no borra la credencial y sí `ofrecerHuella`, el JS nunca pasa bytes a firmar.

Verificación: `npx vitest run resources/app-terreno` verde, `npx tsc --noEmit` sin errores, `npm run -s app:build`.

## Tarea 6: Documentación y cierre

`docs/DESPLIEGUE.md`: sección corta (migración antes del código, interruptor apagado, orden: publicar 1.3.9 → encender; teléfono perdido; rotación de APP_KEY obliga a reinscribir; límite: el servidor no consulta la lista de revocación de atestaciones de Google). `CHANGELOG.md` si los hermanos lo usan. `docs/PENDIENTE.md`: prueba en teléfono real (StrongBox, cambio de huella, cancelación) y lista de revocación. `docs/privacidad/decisiones-del-municipio.md`: una línea, no se tratan datos biométricos en el servidor.
Correr `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` (con flock; registrar con `verificar.sh apk-huella-v4 final`; salida 1 = corregir si es del diff, si es preexistente dejar la comparación escrita), Pint, PHPStan de todo lo tocado, todos los tests de Huella.

Verificación (tarea 6): `.superpowers/minimax/apk-huella-v4/pest.sh tests/Feature/Huella`.

## Tarea 7: Quitar `DELETE` de CORS y candados que faltaron

`config/cors.php` aplica sus métodos a todo `api/*` y `broadcasting/auth`: no admite métodos por ruta, así que un DELETE para una sola acción abre de más. `config/cors.php` vuelve a ser IDÉNTICO a develop y la ruta pasa a `POST terreno/huella/quitar` con la misma pila; `api.js` la llama con POST; documentación y tests que hablaban de DELETE se ajustan (se borra el test que exigía DELETE).
Test nuevo en `tests/Feature/Huella/InscripcionDeHuellaTest.php`: (a) `config('cors.allowed_methods')` es exactamente GET, POST, OPTIONS; (b) preflight OPTIONS a `/api/terreno/huella/quitar` con Origin `https://localhost` y método POST lo permite, con un Origin ajeno no devuelve ese origen en `Access-Control-Allow-Origin`, y DELETE no figura en `Access-Control-Allow-Methods`; (c) DELETE a `/api/terreno/huella` da 404 o 405.
Ya hecho: `d40a6a54` (el E2E lista el plugin Huella).

Verificación (tarea 7): `.superpowers/minimax/apk-huella-v4/pest.sh tests/Feature/Huella && node --test tests/js/*.test.js && npx vitest run resources/app-terreno && npx tsc --noEmit`.

## Fuera de alcance

Publicar APK, subir versión, workflows, emulador, WebAuthn en WebView, lista de revocación de Google, recordar varias cuentas por teléfono, composer/npm, `ExigirMetodoFuerte`, `ExigirSegundoFactorDeTerreno`, push y PR.

PLAN_LISTO
