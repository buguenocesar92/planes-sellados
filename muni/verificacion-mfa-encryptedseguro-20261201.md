# Verificación de seguridad — laravel-muni-mfa y EncryptedSeguro (2026-12-01)

Carril municipal de **verificación**: no se corrige nada, no se commitea ni se pushea. Los tests de reproducción viven
solo en el worktree desechable `/home/cesar/ai-worktrees/verif-laravel-muni-mfa/laravel-muni-mfa/tests/Feature/Verificacion/`
(copiados íntegros al final de este informe).

| Repo | Ref | SHA |
|---|---|---|
| laravel-muni-mfa | origin/develop (no existe `main`; tags v1.26.2 y v1.26.3 idénticos a develop en los archivos auditados) | `4bc09b0a947876e0972018672b6cb83e9d83c825` |
| laravel-muni-shared | origin/develop (`main` = `02be35e`, mismo `EncryptedSeguro.php`) | `63616f1dc669c64a8f272df3779d6d226ebf3bd4` |
| laravel-muni-ui (dependencia de test) | origin/develop | `5e4b711fa56dfb82eeadb3f05efb87b879ed5909` |

## Resumen

| # | Hallazgo | Veredicto | Severidad real hoy |
|---|---|---|---|
| 1 | Códigos de recuperación con ~41 bits | **Confirmado** (40,92 bits Shannon, 39,6 bits min-entropía; NIST 800-63B-4 §4.2.1.1 pide ≥ 64) | Baja: online inviable con los topes; offline caro (bcrypt). Incumplimiento normativo, no hueco explotable. |
| 2 | Passkeys y códigos de recuperación sin tipo de dueño | **Parcial**: el defecto existe y se reproduce con dos modelos autenticables; **no es explotable en ningún sistema municipal hoy** (los 8 tienen un único modelo autenticable, `App\Models\User`) | Latente (alta si algún sistema agrega un segundo modelo autenticable con MFA). |
| 3 | `EncryptedSeguro` devuelve el valor crudo ante `DecryptException` | **Parcial**: la inyección de texto plano con escritura en BD es real pero **también la permite `CifradoCast`** y no da nada a quien ya escribe en la BD; lo que sí se confirma es la **pérdida de detección** (clave rotada/errónea, MAC manipulado) y un **doble cifrado silencioso** al re-guardar | Media en operación (integridad/disponibilidad de datos sensibles tras un error de APP_KEY), baja como vector de ataque. |

---

## Hallazgo 1 — Entropía de los códigos de recuperación

### Evidencia (laravel-muni-mfa @ 4bc09b0)

- `src/Support/CodigosDeRecuperacion.php:19` — `$codigo = Str::upper(Str::random(4).'-'.Str::random(4));`
- `src/Support/CodigosDeRecuperacion.php:23` — se guarda `Hash::make($codigo)` (bcrypt, salado: cumple el almacenamiento).
- `src/Metodos/Recuperacion.php:126-135` — normalización: mayúsculas, sin espacios, guion opcional.
- `vendor/laravel/framework/src/Illuminate/Support/Str.php` (`Str::random`) — `random_bytes()` → base64 → descarta `/ + =`:
  cada carácter es **uniforme sobre 62** símbolos `[A-Za-z0-9]`, fuente CSPRNG del kernel (`getrandom`).

### Cálculo

`Str::upper` pliega `a-z` sobre `A-Z`: quedan 36 símbolos **no uniformes** (cada letra 2/62, cada dígito 1/62).

- Shannon por carácter: `26·(2/62)·log2(31) + 10·(1/62)·log2(62)` = **5,1155 bits** → por código (8 caracteres) = **40,92 bits**.
- Min-entropía (adivinar solo letras): `8·log2(31)` = **39,63 bits**.
- Techo si fuera uniforme sobre 36: `8·log2(36)` = 41,36 bits.
- Mayúsculas antes del plegado habrían dado `8·log2(62)` = 47,6 bits: el `Str::upper` cuesta ~6,7 bits.

NIST SP 800-63B-4 §4.2.1.1 (*Saved Recovery Codes*): «The recovery code SHALL include at least 64 bits from an approved
random bit generator», además de hash con función aprobada, throttling e invalidación tras uso (estos tres sí se cumplen).
Si se considera el código como *look-up secret* de autenticación (§3.1.2.1) el mínimo es mucho menor (6 dígitos), pero el
propio paquete lo define como «respaldo de la cuenta cuando se perdió la passkey o el autenticador» (`Recuperacion.php:20`),
o sea recuperación: aplica §4.2.1.1.

### Explotabilidad

- **Online:** topes por cuenta (`config/muni-mfa.php:285` 5/min, `:296` 30/día, aplicados a todos los métodos) → con 8
  códigos vivos, ≈ 30·8/2^40,9 ≈ 1·10⁻¹⁰ por día. Inviable.
- **Offline (fuga de la BD):** 8 hashes bcrypt por cuenta; ≈ 2^37,9 intentos de bcrypt para acertar uno. Con coste 12 son
  años-GPU por cuenta. Caro pero no imposible para un objetivo concreto, y quien tiene la BD normalmente ya tiene otros
  caminos. Riesgo bajo; el problema es de **cumplimiento**.

### Salida del test

```
[entropía] por carácter=5.1155 bits | por código=40.92 bits | min-entropía=39.63 bits | techo uniforme 36^8=41.36 bits
[empírico] 160000 caracteres | símbolos distintos=36 | fracción dígitos=0.1623 (teórico 10/62=0.1613; uniforme 10/36=0.2778) | H empírica por código=40.93 bits

   FAIL  Tests\Feature\Verificacion\EntropiaDeRecuperacionTest
  ✓ it la fuente es un CSPRNG: Str::random usa random_bytes y descarta / + =
  ✓ it el formato es XXXX-XXXX sobre [A-Z0-9]: 8 símbolos de un alfabeto de 36
  ✓ it la entropía analítica del generador es ~40,9 bits (< 64)
  ✓ it la medición empírica confirma el plegado no uniforme (dígitos ≈ 10/62, no 10/36)
  ⨯ it ACEPTACIÓN DEL ARREGLO (rojo hoy): un código de recuperación tiene >= 64 bits
  Failed asserting that 41.3594000115385 is equal to 64.0 or is greater than 64.0.
```

La medición empírica (160 000 caracteres) coincide con el cálculo analítico: 40,93 contra 40,92 bits.

### Propuesta de arreglo

1. `CodigosDeRecuperacion::generar()`: 13 símbolos de **Crockford base32** (sin I, L, O, U; 5 bits cada uno = **65 bits**)
   generados con `random_int(0, 31)` por símbolo, presentados en grupos `XXXXX-XXXX-XXXX` para lectura. Alternativa: 16 hex
   (64 bits justos) — peor legibilidad.
2. `Recuperacion::normalizar()`: mayúsculas, quitar espacios y **todos** los guiones, mapear `O→0`, `I/L→1` (Crockford), y
   comparar sin guiones. Para **compatibilidad hacia atrás** los códigos viejos (8 alfanuméricos) siguen validando: el hash
   viejo se calculó sobre `XXXX-XXXX`, así que la normalización debe probar ambas formas (con y sin guion reinsertado en la
   posición 4 si la entrada tiene 8 símbolos). No se migran datos: no se puede (solo hay hashes).
3. Opcional: forzar regeneración ofreciendo un aviso a quienes tengan códigos de la tanda vieja (columna
   `formato`/`version` en `mfa_recovery_codes`, default `1`; los nuevos `2`).
4. Orden: release menor del paquete (1.27.0) → actualizar los 8 sistemas por Dependabot/PR normal. Sin migración obligatoria.
5. Test de aceptación: el último caso de `EntropiaDeRecuperacionTest` (rojo hoy) pasa a verde.

---

## Hallazgo 2 — Dueño de passkeys y códigos de recuperación solo por id

### Evidencia (laravel-muni-mfa @ 4bc09b0)

- `database/migrations/crear_passkeys.php.stub:13` — `foreignId('authenticatable_id')->constrained('users')` (sin `authenticatable_type`).
- `database/migrations/crear_codigos_mfa_recuperacion.php.stub:13` — `foreignId('user_id')->constrained('users')`.
- `src/Support/CodigosDeRecuperacion.php:22,37,68` y `src/Metodos/Recuperacion.php:71,117` — filtran solo por `user_id = $usuario->getKey()`.
- `src/Metodos/Passkey.php:115-120` — el único control de dueño es `(string) authenticatable_id === (string) getAuthIdentifier()`.
- `src/MuniMfaServiceProvider.php:168` — `passkeys.models.authenticatable` = `auth.providers.users.model` (un único modelo).
- El mismo patrón (solo id) está en `TrustedDevice` (`src/Support/TrustedDevice.php:151,180,322,357…`), en
  `mfa_canales_confirmados` (`src/Canales/WhatsApp.php:306,332`) y en `MarcaDeVerificacion` (guarda `Auth::id()`): no
  reproducidos aquí, misma raíz.

### Reproducción

Dos modelos autenticables en Testbench: `Usuario` (tabla `users`) y `VerifVecino` (tabla `verif_vecinos`, implementa
`HasPasskeys`), ambos con id 1. Los tests afirman el comportamiento **seguro** y hoy fallan:

```
[recuperación] fila guardada: user_id=1 (sin tipo de modelo)
[passkey] passkeys del funcionario vía relación: 1 | Passkey::registrado(funcionario)=true

   FAIL  Tests\Feature\Verificacion\DuenoSinTipoTest
  ⨯ it códigos emitidos para el vecino N NO valen como segundo factor del funcionario N   -> Failed asserting that true is false.
  ⨯ it los códigos del vecino N no hacen que el funcionario N figure con recuperación registrada -> Failed asserting that true is false.
  ⨯ it el vecino N no puede invalidar los códigos del funcionario N                        -> Failed asserting that 0 is identical to 8.
  ⨯ it una passkey del vecino N no figura como passkey del funcionario N                   -> Failed asserting that true is false.
  ⨯ it una aserción válida de la passkey del vecino N NO pasa el segundo factor del funcionario N -> Failed asserting that true is false.
  ✓ it característica actual (verde): si users.id = N no existe, la FK a users rechaza la fila del otro modelo
```

Nota del caso 5: la validación criptográfica WebAuthn se simula con un mock de `FindPasskeyToAuthenticateAction`, igual
que `tests/Feature/MfaPasskeyDuenoTest.php`; representa que el atacante firma con **su propia** passkey (la del vecino).
Spatie 1.8.2 define `passkeys()` como `hasMany(…, 'authenticatable_id')` (`InteractsWithPasskeys.php:10-14`), sin tipo.

Lectura: los códigos que emite el vecino 1 pasan el segundo factor del funcionario 1, lo dejan «con recuperación
registrada», el vecino puede invalidar los códigos del funcionario, y una aserción válida de la passkey del vecino pasa el
segundo factor del funcionario. La única barrera es accidental: la FK a `users` hace que el modelo B solo pueda escribir
filas cuando existe `users.id` con el mismo número (último test, verde).

### Sistemas con laravel-muni-mfa y modelos autenticables (origin/develop)

| Sistema | SHA develop | mfa (lock) | config/auth.php | Modelos autenticables | ¿Explotable? |
|---|---|---|---|---|---|
| control-acceso-graneros | 1df6e93 | v1.26.2 | no existe (default: guard `web` → `users`) | solo `App\Models\User` (SSO Keycloak loguea un `User`, `SsoController.php:82`) | No |
| discapacidad-graneros | fb57327 | v1.26.2 | guard `web`/provider `users` → `User` | solo `User` | No |
| dispositivos-graneros | 5f5f798 | v1.26.2 | solo `timebox_duration` (resto default) | solo `User` | No |
| inventario-graneros | 1c9b446 | v1.26.3 | no existe | solo `User` | No |
| paginaweb-graneros | c40e152 | v1.26.2 | no existe | solo `User` | No |
| rrhh-graneros | 2630ca9 | v1.26.2 | solo `timebox_duration` | solo `User` (`Funcionario` no es autenticable) | No |
| scaffold-laravel-filament-pwa | d6e1507 | v1.26.3 | no existe | solo `User` | No (pero propaga el esquema a todo sistema nuevo) |
| seguridad-graneros | 5b9a819a | v1.26.3 | no existe; guards efectivos `web` (sesión) y `sanctum` (tokens) | solo `User` (único con `HasApiTokens`; app de terreno = `User` con token; vecinos entran por enlace mágico, sin modelo autenticable) | No |

`main` de los mismos repos: igual (mismo modelo único). Los demás repos municipales (atencionvecino, credenciales, feria,
ferias-api, licencias, plataforma, SIGDOM, venta-puestos) no usan laravel-muni-mfa.

**Conclusión:** el hueco es real en el paquete pero **ningún sistema municipal lo expone hoy**. Pasa a explotable en
cuanto un sistema agregue un segundo modelo autenticable con MFA (p. ej. una cuenta de vecino autoregistrable en
seguridad o atencionvecino): entonces un atacante que tenga la contraseña de un funcionario N y pueda crear la cuenta de
vecino N salta el segundo factor del funcionario.

### Propuesta de arreglo

Opción recomendada — **morph explícito** (`*_type` + `*_id`):

1. Migración publicable nueva (stub) por tabla (`passkeys`, `mfa_recovery_codes`, `mfa_dispositivos_confiables`,
   `mfa_canales_confirmados`):
   - agregar `authenticatable_type`/`user_type` `string(255)` **nullable**;
   - backfill: `UPDATE … SET *_type = '<morph class de auth.providers.users.model>'` (con `Relation::morphMap` si el sistema
     lo usa; si no, el FQCN `App\Models\User`). Es un UPDATE por tabla; filas actuales: decenas por sistema.
   - `NOT NULL`, índice compuesto `(*_type, *_id)` (y en `mfa_recovery_codes` `(user_type, user_id, used_at)`), y
     **quitar la FK a `users`** (un morph no admite FK; la limpieza en cascada pasa a un observer `deleting` en el trait).
2. Código: todos los `where('user_id', …)`/`authenticatable_id` pasan a `where(type, $usuario->getMorphClass())->where(id, …)`.
   `Passkey::verificar()` compara también el tipo. Para las passkeys de Spatie: modelo `PasskeyModel` propio con relación
   `morphTo` y trait propio que sobrescriba `passkeys()` con `morphMany` (Spatie 1.x usa `hasMany(…, 'authenticatable_id')`).
3. Compatibilidad hacia atrás: durante una versión, si la columna `*_type` no existe (sistema que aún no publicó la
   migración) se mantiene el filtro por id y se registra un aviso; con la columna presente se exige el tipo. Así el paquete
   se puede subir antes de migrar.
4. Orden de despliegue: (a) release del paquete con lectura tolerante; (b) en cada sistema, publicar migración + backfill
   en el mismo despliegue (prerrequisito: respaldo de BD; `APLICAR_MIGRACIONES=true` donde corresponda); (c) release
   siguiente que quite la rama tolerante. Empezar por el scaffold para que los sistemas nuevos nazcan con morph.
5. Alternativa mínima si no se quiere morph: **negarse a operar** cuando el modelo del usuario no es
   `auth.providers.users.model` (guard en `registrado/verificar/generar/quitar` y en `ExigirSegundoFactor`), documentado
   como «un solo modelo autenticable por sistema». Cierra el hueco sin migración, pero bloquea un futuro segundo modelo.
6. Tests de aceptación: los 5 casos rojos de `DuenoSinTipoTest` pasan a verde (el último se reescribe: sin FK, la fila
   del modelo B se acepta con su propio tipo).

---

## Hallazgo 3 — `EncryptedSeguro::get()` devuelve el crudo ante `DecryptException`

### Evidencia (laravel-muni-shared @ 63616f1; último cambio del archivo `e4c1f71`, 2026-09-05)

- `src/Casts/EncryptedSeguro.php:47-51` — `try { return Crypt::decryptString($value); } catch (DecryptException) { return $value; }`.
- `src/Casts/EncryptedSeguro.php:63` — `set()` cifra siempre, también un valor que ya es un payload cifrado.
- `src/Privacidad/CifradoCast.php:99-108,117-133` — solo tolera lo que **no tiene forma** de payload (`iv`/`value`/`mac`);
  un payload que no valida lanza `DecryptException`. **Pero también devuelve el texto plano tal cual.**
- Usa `Crypt` (encrypter global) y no `Model::currentEncrypter()`: ignora `Model::encryptUsing()`.

### Evaluación del riesgo

- **¿Un atacante con escritura en BD inyecta texto plano que se muestra como válido?** Sí (RIESGO A), **pero igual con
  `CifradoCast`**: ninguno de los dos exige que el valor venga cifrado. Además quien escribe en la BD puede cambiar hashes
  de contraseña, roles o intercambiar ciphertexts entre filas (no hay AAD que ate el payload a fila/columna). El delta de
  riesgo que aporta `EncryptedSeguro` en este vector es casi nulo.
- **¿Se pierde detección de corrupción/clave rotada?** **Sí, confirmado** (RIESGO B y C): con una APP_KEY equivocada o
  rotada sin `APP_PREVIOUS_KEYS`, o con el MAC manipulado, la vista muestra `eyJpdiI6…` sin excepción ni log. Nadie se
  entera hasta que un usuario lo ve.
- **Doble cifrado silencioso** (RIESGO D, el más serio en operación): con la clave equivocada, un formulario Filament que
  re-guarda el registro recifra el payload crudo; al restaurar la clave correcta el campo ya no muestra el dato (muestra
  otro payload). Es recuperable a mano (descifrar dos veces con dos claves), pero solo si alguien guardó la clave errónea,
  y nada lo avisa. Sobre RUT, datos de salud y denuncias esto es pérdida de integridad/disponibilidad bajo Ley 21.719.
- Tampoco hay forma de saber si quedan filas en texto plano heredadas (el cast las lee igual): no se puede afirmar
  «cifrado en reposo al 100 %».

### Salida del test

Tests de caracterización: verde = el riesgo existe tal como se describe.

```
[EncryptedSeguro] valor mostrado con clave equivocada: eyJpdiI6Ims3Q1lvQ1JzR0pvUm1iWmNxTEUwK1E9…
[EncryptedSeguro] tras doble cifrado, con la clave buena se lee: eyJpdiI6IkF0b2VYQjBvYmRNS3pRZEE1V2RMSVE9…

   PASS  Tests\Feature\Verificacion\EncryptedSeguroRiesgoTest
  ✓ it escribe cifrado en reposo y lee en claro (camino feliz)
  ✓ it RIESGO A: texto plano escrito directo en la base se muestra como dato válido (ambos casts)
  ✓ it RIESGO B: un payload cifrado con OTRA clave (rotación sin APP_PREVIOUS_KEYS) se devuelve crudo, sin excepción ni log
  ✓ it RIESGO C: un ciphertext manipulado (MAC inválido) se devuelve crudo en vez de detectarse
  ✓ it RIESGO D: guardar el modelo con la clave equivocada recifra el payload (doble cifrado): al volver la clave buena ya no se lee el RUT
  ✓ it CONTRASTE: CifradoCast truena con otra clave y con MAC manipulado
```

Total de la corrida (`vendor/bin/pest tests/Feature/Verificacion`, laravel-muni-mfa @ 4bc09b0 con shared @ 63616f1 por
path repo, Laravel 13, Spatie passkeys 1.8.2): **6 failed (los rojos esperados), 11 passed, 43 assertions.**

### Dónde se usa sobre datos sensibles (origin/develop; `main` igual)

| Repo | Modelo:línea | Columnas | Dato |
|---|---|---|---|
| seguridad-graneros `5b9a819a` | `app/Models/Incidente.php:186-194` | `reportado_por`, `reportante_telefono`, `reportante_correo`, `reportante_rut_norm` | identidad, contacto y **RUT** del denunciante |
| seguridad-graneros | `app/Models/Persona.php:75-77` | `nombres`, `apellidos`, `telefono` | identidad de personas |
| seguridad-graneros | `app/Models/Transcripcion.php:74` | `texto` | transcripción de audio de terreno (puede contener datos de terceros) |
| seguridad-graneros | `app/Models/NotaDeNovedades.php:44` | `contenido` | novedades del turno |
| seguridad-graneros | `app/Models/RespuestaDelVecino.php:53` | `comentario` | texto libre del vecino |
| seguridad-graneros | `app/Models/SuscripcionPush.php:42-44` | `endpoint`, `clave_p256dh`, `clave_auth` | secretos de Web Push (un crudo aquí rompe el envío, sin aviso) |
| discapacidad-graneros `fb57327` | `app/Models/PersonaDiscapacidad.php:175` | `descripcion` | **dato de salud / discapacidad** (sensible) |
| feria-graneros `2ccae26` | `app/Models/Persona.php:248-250` | `telefono`, `email`, `direccion` | contacto de comerciantes |
| rrhh-graneros `2630ca9` | `app/Casts/FechaEncriptada.php` (mismo patrón tolerante) usado en `app/Models/Funcionario.php:69` | `fecha_nacimiento` | dato personal de funcionarios |
| plataforma-graneros `33eb9f8` | copia local `firma-graneros/app/Casts/EncryptedSeguro.php` → `firma-graneros/app/Models/Firma.php:77-79` | `referencia`, `firmante_identificador`, `firmante_nombre` | identidad del firmante (posible RUT) |
| plataforma-graneros | copia local `registro-accesos-graneros/app/Casts/EncryptedSeguro.php` → `app/Models/Acceso.php:46-47` | `recurso_ref`, `actor_ref` | trazabilidad de accesos |

(`tools/usar-paquete-compartido.php` en dispositivos, ferias-api, inventario, paginaweb, rrhh y scaffold solo mapea la
clase vieja `App\Casts\EncryptedSeguro`; no es uso.) En discapacidad, el RUT y los datos de `Persona` no usan este cast.

### Propuesta de arreglo

1. En `EncryptedSeguro::get()` adoptar la **tolerancia angosta** de `CifradoCast`: si el valor **no tiene forma de payload**
   → devolverlo (filas heredadas, compatibilidad intacta); si **tiene forma de payload y no descifra** → `report()` +
   lanzar `DecryptException` (o, si se prioriza no romper vistas, `report()` y devolver `null`, nunca el payload). Esto no
   cambia nada para datos válidos ni para texto plano heredado: solo para lo que hoy ya se ve como basura.
2. En `set()`: si el valor entrante ya tiene forma de payload y no descifra con la clave actual, **no recifrarlo**
   (lanzar): corta el doble cifrado.
3. Usar `Model::currentEncrypter()` en vez de `Crypt` (coherente con `CifradoCast` y con `encryptUsing`).
4. Detección de texto plano: comando `privacidad:auditar-cifrado {modelo?}` que cuente por columna filas sin forma de
   payload y filas que no descifran; luego cifrar las heredadas (patrón `privacidad:cifrar-texto-libre`). Cuando el conteo
   llegue a 0, opción de configuración `muni-shared.cifrado.tolerar_texto_plano=false` por sistema para que el cast exija
   payload (eso sí cierra el RIESGO A).
5. Mitigación inmediata sin código: verificar que todos los sistemas tengan `APP_PREVIOUS_KEYS` en el runbook de rotación
   y una alerta si una vista muestra `eyJpdiI6`.
6. Orden: release menor de laravel-muni-shared con 1–3 (sin migración de esquema) → actualizar seguridad, discapacidad,
   feria y rrhh (y `FechaEncriptada` de rrhh con la misma regla) → correr el comando de auditoría en cada uno → migrar las
   copias locales de plataforma-graneros al cast del paquete. Para la evidencia ARCOP ya se usa `CifradoCast`: se mantiene.

---

## Comandos de verificación

```
cd /home/cesar/ai-worktrees/verif-laravel-muni-mfa/laravel-muni-mfa
carga-segura verif-mfa-pest -- env XDEBUG_MODE=off vendor/bin/pest tests/Feature/Verificacion
```

## Tests de reproducción (completos)


### tests/Feature/Verificacion/EntropiaDeRecuperacionTest.php

```php
<?php

declare(strict_types=1);

/*
 * Verificación 2026-12-01 — hallazgo 1: entropía de los códigos de recuperación.
 *
 * El generador es `CodigosDeRecuperacion::generar()`:
 *     Str::upper(Str::random(4).'-'.Str::random(4))
 * `Str::random` toma `random_bytes` (CSPRNG), lo pasa a base64 y descarta
 * '/', '+' y '='  => cada carácter es uniforme sobre 62 símbolos [A-Za-z0-9].
 * `Str::upper` pliega a-z sobre A-Z: 36 símbolos, NO uniformes
 * (cada letra 2/62, cada dígito 1/62).
 *
 * NIST SP 800-63B-4 (códigos de recuperación guardados): >= 64 bits.
 */

use Illuminate\Support\Facades\DB;
use Illuminate\Support\Str;
use Muni\Mfa\Support\CodigosDeRecuperacion;
use Muni\Mfa\Tests\Fixtures\Usuario;

/** @param  array<int|string, float>  $probabilidades */
function verifEntropiaShannon(array $probabilidades): float
{
    $h = 0.0;
    foreach ($probabilidades as $p) {
        if ($p > 0) {
            $h -= $p * log($p, 2);
        }
    }

    return $h;
}

it('la fuente es un CSPRNG: Str::random usa random_bytes y descarta / + =', function (): void {
    $metodo = new ReflectionMethod(Str::class, 'random');
    $lineas = file((string) $metodo->getFileName());
    $cuerpo = implode('', array_slice($lineas, $metodo->getStartLine() - 1, $metodo->getEndLine() - $metodo->getStartLine() + 1));

    expect($cuerpo)->toContain('random_bytes(')
        ->and($cuerpo)->toContain("str_replace(['/', '+', '='], ''");
});

it('el formato es XXXX-XXXX sobre [A-Z0-9]: 8 símbolos de un alfabeto de 36', function (): void {
    $usuario = Usuario::factory()->create();
    $codigos = app(CodigosDeRecuperacion::class)->generar($usuario, 8);

    expect($codigos)->toHaveCount(8);
    foreach ($codigos as $c) {
        expect($c)->toMatch('/^[A-Z0-9]{4}-[A-Z0-9]{4}$/');
    }
    expect(DB::table('mfa_recovery_codes')->where('user_id', $usuario->getKey())->count())->toBe(8);
});

it('la entropía analítica del generador es ~40,9 bits (< 64)', function (): void {
    $p = array_merge(array_fill(0, 26, 2 / 62), array_fill(0, 10, 1 / 62));
    $porCaracter = verifEntropiaShannon($p);
    $porCodigo = 8 * $porCaracter;
    $minEntropia = 8 * -log(2 / 62, 2);
    $techo = 8 * log(36, 2);

    fwrite(STDERR, sprintf(
        "\n[entropía] por carácter=%.4f bits | por código=%.2f bits | min-entropía=%.2f bits | techo uniforme 36^8=%.2f bits\n",
        $porCaracter, $porCodigo, $minEntropia, $techo,
    ));

    expect(round($porCodigo, 2))->toBe(40.92)
        ->and($minEntropia)->toBeLessThan(40.0)
        ->and($techo)->toBeLessThan(64.0);
});

it('la medición empírica confirma el plegado no uniforme (dígitos ≈ 10/62, no 10/36)', function (): void {
    $muestras = 20000;
    $frec = [];
    $total = 0;
    for ($i = 0; $i < $muestras; $i++) {
        // El mismo cálculo que generar(), sin bcrypt.
        $codigo = Str::upper(Str::random(4).'-'.Str::random(4));
        foreach (str_split(str_replace('-', '', $codigo)) as $ch) {
            $frec[$ch] = ($frec[$ch] ?? 0) + 1;
            $total++;
        }
    }

    $digitos = 0;
    foreach ($frec as $ch => $n) {
        if (ctype_digit((string) $ch)) {
            $digitos += $n;
        }
    }
    $fraccionDigitos = $digitos / $total;
    $hEmpirica = 8 * verifEntropiaShannon(array_map(fn (int $n): float => $n / $total, $frec));

    fwrite(STDERR, sprintf(
        "\n[empírico] %d caracteres | símbolos distintos=%d | fracción dígitos=%.4f (teórico 10/62=%.4f; uniforme 10/36=%.4f) | H empírica por código=%.2f bits\n",
        $total, count($frec), $fraccionDigitos, 10 / 62, 10 / 36, $hEmpirica,
    ));

    expect(count($frec))->toBe(36)
        ->and(abs($fraccionDigitos - 10 / 62))->toBeLessThan(0.01)
        ->and($hEmpirica)->toBeGreaterThan(40.5)
        ->and($hEmpirica)->toBeLessThan(41.2);
});

it('ACEPTACIÓN DEL ARREGLO (rojo hoy): un código de recuperación tiene >= 64 bits', function (): void {
    $usuario = Usuario::factory()->create();
    $codigo = app(CodigosDeRecuperacion::class)->generar($usuario, 1)[0];
    $simbolos = strlen((string) preg_replace('/[^A-Za-z0-9]/', '', $codigo));

    // Cota superior generosa (alfabeto alfanumérico de 36, uniforme). El
    // arreglo propuesto (13 símbolos Crockford base32 = 65 bits) la pasa.
    $alfabeto = preg_match('/[^0-9A-HJKMNP-TV-Z]/', str_replace('-', '', $codigo)) ? 36 : 32;
    $bits = $simbolos * log($alfabeto, 2);

    expect($bits)->toBeGreaterThanOrEqual(64.0);
});
```

### tests/Feature/Verificacion/DuenoSinTipoTest.php

```php
<?php

declare(strict_types=1);

/*
 * Verificación 2026-12-01 — hallazgo 2: `passkeys.authenticatable_id` y
 * `mfa_recovery_codes.user_id` guardan el dueño SOLO por id (sin morph).
 *
 * Escenario: un sistema con DOS modelos autenticables. `Usuario` (tabla
 * users, el funcionario) y `VerifVecino` (tabla verif_vecinos, una cuenta
 * que un tercero puede crear). Ambos con id 1. Las FK de las migraciones del
 * paquete apuntan a `users`, así que la fila del vecino 1 se inserta sin
 * error porque existe users.id = 1.
 *
 * Todas las pruebas afirman el comportamiento SEGURO: hoy fallan (rojo), lo
 * que reproduce el hallazgo; con el arreglo pasan.
 */

use Illuminate\Database\Schema\Blueprint;
use Illuminate\Foundation\Auth\User as AuthUser;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;
use Muni\Mfa\Metodos\Passkey;
use Muni\Mfa\Metodos\Recuperacion;
use Muni\Mfa\Support\CodigosDeRecuperacion;
use Muni\Mfa\Tests\Fixtures\Usuario;
use Spatie\LaravelPasskeys\Actions\FindPasskeyToAuthenticateAction;
use Spatie\LaravelPasskeys\Models\Concerns\HasPasskeys;
use Spatie\LaravelPasskeys\Models\Concerns\InteractsWithPasskeys;
use Spatie\LaravelPasskeys\Models\Passkey as PasskeyModel;

class VerifVecino extends AuthUser implements HasPasskeys
{
    use InteractsWithPasskeys;

    protected $table = 'verif_vecinos';

    protected $guarded = [];
}

beforeEach(function (): void {
    Schema::create('verif_vecinos', function (Blueprint $t): void {
        $t->id();
        $t->string('name');
        $t->string('email')->unique();
        $t->string('password');
        $t->rememberToken();
        $t->timestamps();
    });

    $this->funcionario = Usuario::factory()->create();
    $this->vecino = VerifVecino::create([
        'id' => $this->funcionario->getKey(),
        'name' => 'Vecino atacante',
        'email' => 'vecino@example.test',
        'password' => bcrypt('x'),
    ]);

    expect($this->vecino->getKey())->toBe($this->funcionario->getKey());
});

it('códigos emitidos para el vecino N NO valen como segundo factor del funcionario N', function (): void {
    $codigos = app(CodigosDeRecuperacion::class)->generar($this->vecino, 8);

    $fila = DB::table('mfa_recovery_codes')->first();
    fwrite(STDERR, "\n[recuperación] fila guardada: user_id={$fila->user_id} (sin tipo de modelo)\n");

    expect(app(Recuperacion::class)->verificar($this->funcionario, $codigos[0]))->toBeFalse();
});

it('los códigos del vecino N no hacen que el funcionario N figure con recuperación registrada', function (): void {
    app(CodigosDeRecuperacion::class)->generar($this->vecino, 8);

    expect(app(Recuperacion::class)->registrado($this->funcionario))->toBeFalse();
});

it('el vecino N no puede invalidar los códigos del funcionario N', function (): void {
    app(CodigosDeRecuperacion::class)->generar($this->funcionario, 8);

    app(Recuperacion::class)->quitar($this->vecino);

    expect(DB::table('mfa_recovery_codes')->whereNull('used_at')->count())->toBe(8);
});

/** La fila que deja la ceremonia de registro de Spatie para el vecino. */
function verifPasskeyDelVecino(VerifVecino $vecino): int
{
    return (int) DB::table('passkeys')->insertGetId([
        'authenticatable_id' => $vecino->getKey(),
        'name' => 'Llave del vecino',
        'credential_id' => 'cred-vecino',
        'data' => '{}',
        'created_at' => now(),
        'updated_at' => now(),
    ]);
}

it('una passkey del vecino N no figura como passkey del funcionario N', function (): void {
    verifPasskeyDelVecino($this->vecino);

    fwrite(STDERR, sprintf(
        "\n[passkey] passkeys del funcionario vía relación: %d | Passkey::registrado(funcionario)=%s\n",
        $this->funcionario->passkeys()->count(),
        var_export(app(Passkey::class)->registrado($this->funcionario), true),
    ));

    expect(app(Passkey::class)->registrado($this->funcionario))->toBeFalse();
});

it('una aserción válida de la passkey del vecino N NO pasa el segundo factor del funcionario N', function (): void {
    $idPasskey = verifPasskeyDelVecino($this->vecino);

    // La librería WebAuthn validó la firma de la credencial del vecino (que
    // el atacante sí posee): se simula su resultado, como en MfaPasskeyDuenoTest.
    $finder = Mockery::mock(FindPasskeyToAuthenticateAction::class);
    $finder->shouldReceive('execute')->andReturn(PasskeyModel::query()->find($idPasskey));
    app()->instance(FindPasskeyToAuthenticateAction::class, $finder);

    $this->actingAs($this->funcionario);
    session()->put('passkey-authentication-options', '{"challenge":"x"}');

    expect(app(Passkey::class)->verificar($this->funcionario, '{"id":"cred-vecino"}'))->toBeFalse();
});

it('característica actual (verde): si users.id = N no existe, la FK a users rechaza la fila del otro modelo', function (): void {
    $otro = VerifVecino::create([
        'id' => 999,
        'name' => 'Otro',
        'email' => 'otro@example.test',
        'password' => bcrypt('x'),
    ]);

    // users.id = 999 no existe: la FK a `users` rechaza la fila del vecino.
    expect(fn () => app(CodigosDeRecuperacion::class)->generar($otro, 1))
        ->toThrow(Illuminate\Database\QueryException::class);
});
```

### tests/Feature/Verificacion/EncryptedSeguroRiesgoTest.php

```php
<?php

declare(strict_types=1);

/*
 * Verificación 2026-12-01 — hallazgo 3: Muni\Shared\Casts\EncryptedSeguro
 * devuelve el valor crudo ante DecryptException.
 *
 * Pruebas de CARACTERIZACIÓN (verdes = el riesgo existe tal como se describe)
 * y de CONTRASTE con Privacidad\CifradoCast.
 */

use Illuminate\Contracts\Encryption\DecryptException;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Encryption\Encrypter;
use Illuminate\Support\Facades\Crypt;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;
use Muni\Shared\Casts\EncryptedSeguro;
use Muni\Shared\Privacidad\CifradoCast;

class VerifFicha extends Model
{
    protected $table = 'verif_fichas';

    protected $guarded = [];

    protected $casts = ['rut' => EncryptedSeguro::class, 'rut_estricto' => CifradoCast::class];
}

function verifUsarClave(string $clave): void
{
    $e = new Encrypter($clave, 'AES-256-CBC');
    app()->instance('encrypter', $e);
    Crypt::clearResolvedInstance('encrypter');
    Model::encryptUsing($e);
}

beforeEach(function (): void {
    Schema::create('verif_fichas', function (Blueprint $t): void {
        $t->id();
        $t->text('rut')->nullable();
        $t->text('rut_estricto')->nullable();
        $t->timestamps();
    });
    $this->claveA = random_bytes(32);
    $this->claveB = random_bytes(32);
    verifUsarClave($this->claveA);
});

afterEach(fn () => Model::encryptUsing(null));

it('escribe cifrado en reposo y lee en claro (camino feliz)', function (): void {
    $f = VerifFicha::create(['rut' => '12.345.678-5']);
    $crudo = DB::table('verif_fichas')->where('id', $f->id)->value('rut');

    expect($crudo)->not->toBe('12.345.678-5')
        ->and(VerifFicha::find($f->id)->rut)->toBe('12.345.678-5');
});

it('RIESGO A: texto plano escrito directo en la base se muestra como dato válido (ambos casts)', function (): void {
    $f = VerifFicha::create(['rut' => '12.345.678-5', 'rut_estricto' => '12.345.678-5']);
    DB::table('verif_fichas')->where('id', $f->id)->update(['rut' => '9.999.999-9', 'rut_estricto' => '9.999.999-9']);

    $leida = VerifFicha::find($f->id);
    expect($leida->rut)->toBe('9.999.999-9')
        // CifradoCast tampoco lo impide: también tolera texto plano.
        ->and($leida->rut_estricto)->toBe('9.999.999-9');
});

it('RIESGO B: un payload cifrado con OTRA clave (rotación sin APP_PREVIOUS_KEYS) se devuelve crudo, sin excepción ni log', function (): void {
    $otro = new Encrypter($this->claveB, 'AES-256-CBC');
    $f = VerifFicha::create([]);
    DB::table('verif_fichas')->where('id', $f->id)->update(['rut' => $otro->encryptString('12.345.678-5')]);

    $valor = VerifFicha::find($f->id)->rut;
    fwrite(STDERR, "\n[EncryptedSeguro] valor mostrado con clave equivocada: ".substr((string) $valor, 0, 40)."…\n");

    expect($valor)->toStartWith('eyJpdiI6')
        ->and(CifradoCast::estaCifrado($valor))->toBeTrue();
});

it('RIESGO C: un ciphertext manipulado (MAC inválido) se devuelve crudo en vez de detectarse', function (): void {
    $f = VerifFicha::create(['rut' => '12.345.678-5']);
    $crudo = (string) DB::table('verif_fichas')->where('id', $f->id)->value('rut');
    $payload = json_decode(base64_decode($crudo), true);
    $payload['mac'] = str_repeat('0', 64);
    DB::table('verif_fichas')->where('id', $f->id)->update(['rut' => base64_encode((string) json_encode($payload))]);

    expect(fn () => Crypt::decryptString(DB::table('verif_fichas')->where('id', $f->id)->value('rut')))
        ->toThrow(DecryptException::class)
        ->and(VerifFicha::find($f->id)->rut)->toStartWith('eyJpdiI6');
});

it('RIESGO D: guardar el modelo con la clave equivocada recifra el payload (doble cifrado): al volver la clave buena ya no se lee el RUT', function (): void {
    $f = VerifFicha::create(['rut' => '12.345.678-5']);

    // Despliegue con la APP_KEY equivocada: el formulario carga el payload
    // crudo y al guardar (Filament reescribe todos los campos) lo recifra.
    verifUsarClave($this->claveB);
    $editada = VerifFicha::find($f->id);
    $editada->rut = $editada->rut;
    $editada->updated_at = now()->addMinute();
    $editada->save();

    verifUsarClave($this->claveA);
    $valor = VerifFicha::find($f->id)->rut;
    fwrite(STDERR, "\n[EncryptedSeguro] tras doble cifrado, con la clave buena se lee: ".substr((string) $valor, 0, 40)."…\n");

    expect($valor)->not->toBe('12.345.678-5');
});

it('CONTRASTE: CifradoCast truena con otra clave y con MAC manipulado', function (): void {
    $otro = new Encrypter($this->claveB, 'AES-256-CBC');
    $f = VerifFicha::create([]);
    DB::table('verif_fichas')->where('id', $f->id)->update(['rut_estricto' => $otro->encrypt('12.345.678-5', false)]);

    expect(fn () => VerifFicha::find($f->id)->rut_estricto)->toThrow(DecryptException::class);
});
```
