# Contrato de `hefesto/laravel-shared`: área A, núcleo (sala limpia)

Fuente: solo los consumidores, leídos con `git show`/`git grep` sobre la ref indicada (nunca el working tree):
calify-fit-api `origin/develop` (ef8de5f), hefesto-scaffold `origin/develop`, hefesto-cotizador `origin/develop`,
cas-graneros `origin/develop`, hefesto-laravel-mfa `origin/develop`, hefesto-laravel-ui `origin/main`,
hefesto-laravel-arcop-panel `origin/develop`. Como apoyo leí también `hefesto-laravel-candados` `origin/develop`
(es otro consumidor: sus candados ejercitan dos clases de esta área) y los vectores y comentarios del núcleo Rust del
scaffold, que declaran paridad con `RutHelper`.

**No leí** el paquete, ningún `vendor/`, nada de `~/Dev/muni` ni las cachés de composer. Tampoco leí las copias locales que
todavía tiene el scaffold (`app/Helpers/RutHelper.php`, `app/Rules/RutValido.php`, `app/Support/Coordenadas.php`),
porque son la versión previa a la migración del mismo código y podrían arrastrar la implementación de origen ajeno. De
esas tres clases solo usé sus tests y sus puntos de uso.

Convenciones del documento:
- **Las cuatro apps** son calify-fit-api, hefesto-scaffold, hefesto-cotizador y cas-graneros. Comparé sus archivos por
  hash y, salvo donde lo indico, son idénticos (en el scaffold, antes de normalizar el namespace).
- En el scaffold, `App\Helpers\RutHelper`, `App\Rules\RutValido` y `App\Support\Coordenadas` se reescriben como
  `Hefesto\Shared\…` al generar un proyecto (`hefesto-scaffold:tools/usar-paquete-compartido.php:181-194,236-245`). Por eso
  cuento sus usos como usos del paquete.
- [INFERIDO]: deducido sin una aserción que lo fije. [DUDA]: ambiguo, lo tiene que decidir quien reescriba.

---

## 0. Requisitos de empaquetado (los exigen los consumidores)

| Requisito | Evidencia |
|---|---|
| Nombre Composer `hefesto/laravel-shared` y namespace PSR-4 `Hefesto\Shared\` | todos los `composer.json`; `hefesto-laravel-candados:src/Candados/GuardaDeCredencialesDePlantilla.php` (`PAQUETE`, `PROVEEDOR`) |
| Repositorio VCS `https://github.com/buguenocesar92/hefesto-laravel-shared.git` | `hefesto-scaffold:tools/usar-paquete-compartido.php:189`; `hefesto-laravel-mfa:tests/Feature/DocumentacionTest.php:37-51` asserta esa URL |
| Versiones que se piden: `^0.1` (las 4 apps, mfa, arcop-panel); `^0.2` (ui). Los lock de las 4 apps fijan **v0.1.0** | `composer.json` de cada repo; `hefesto-laravel-ui:CHANGELOG.md:27` (0.2 agrega `BuscaTitulares::comoSeBusca()`, que es del área de privacidad) |
| Proveedor `Hefesto\Shared\HefestoSharedServiceProvider` **auto-descubrible** (`extra.laravel.providers`) | candado `GuardaDeCredencialesDePlantilla`: falla si el sistema lo excluye con `dont-discover` |
| Versión instalada ≥ 0.1.0 visible en `vendor/composer/installed.json` | mismo candado, `laGuardaEstaInstalada()` |

[DUDA] Versionado: `^0.1` y `^0.2` no se solapan en Composer para versiones 0.x. Hoy funciona porque las apps usan ui
v0.1.0, que pide shared `^0.1`. La reescritura tiene que decidir qué número publica. Además, varios comentarios
mencionan «^1.19» y «^1.20» (`HigieneDeDespliegueTest.php:122`, `CandadosDelEcosistemaTest.php:13`), una numeración
heredada que no corresponde a ningún tag Hefesto.

---

## 1. `Hefesto\Shared\RutHelper`

### 1.1 Ubicaciones de uso
- `{calify-fit-api,hefesto-cotizador,cas-graneros}:app/DTOs/PersonaDTO.php:5,34`; `hefesto-scaffold:app/DTOs/PersonaDTO.php:5,34` (como `App\Helpers\RutHelper`).
- `{4 apps}:tests/Unit/RutHelperTest.php:6-38`.
- `{4 apps}:tests/Feature/PerformanceBenchmarkTest.php:40-42` (en el scaffold el import está en la línea 3 y en las otras en la 4).
- Referencias de documentación o paridad, sin código PHP que llame: `hefesto-scaffold:core-rs/crates/hefesto-chile/src/rut.rs:3-5,12,69-72`, `core-rs/crates/hefesto-chile/tests/rut_long_body.rs:25,41`, `packages/hefesto-php/README.md:104-108`, `docs/superpowers/arquitectura/nucleo-v6.md:489`.

### 1.2 Superficie usada (toda estática)
| Método | Firma inferida | Uso del retorno |
|---|---|---|
| `clean` | `clean(string $rut): string` | tests y benchmark |
| `normalize` | `normalize(string $rut): string` | `PersonaDTO::fromArray`: `RutHelper::normalize($data['nro_documento'] ?? '')`, que se guarda en `nroDocumento` (string readonly) |
| `format` | `format(string $rut): string` | solo tests |
| `validate` | `validate(string $rut): bool` | tests y benchmark |
| `calcularDv` | `calcularDv(string $cuerpo): string` [INFERIDO] | **Ningún PHP la llama.** Solo la nombran los comentarios del crate Rust |

### 1.3 Comportamiento esperado
- **clean**: quita todo lo que no sea dígito o `K` y pasa la `k` a mayúscula. También quita puntos, guion y espacios.
- **normalize**: devuelve `cuerpo-DV` a partir de cualquier formato, con el DV en mayúscula. Si lo limpio mide menos de 2
  caracteres, devuelve lo limpio sin guion (`'1'` da `'1'`). [INFERIDO] `normalize('')` devuelve `''`: `PersonaDTO` le
  pasa `''` por omisión y espera un string.
- **format**: devuelve `12.345.678-5`, con puntos de miles en el cuerpo y guion antes del DV. Es idempotente. Con menos
  de 2 caracteres devuelve lo limpio (`'5'` da `'5'`). [DUDA] Con una K en medio del cuerpo, o con un cuerpo más largo
  que un entero, `packages/hefesto-php/README.md:106-107` dice que el `RutHelper` actual **diverge** del crate Rust. El
  crate devuelve lo limpio sin formatear. La reescritura debe elegir y documentar el criterio; recomiendo el del crate.
- **validate**: dígito verificador módulo 11, con `K` cuando el resultado es 10, sin distinguir mayúsculas. Rechaza el
  string vacío, la basura, un cuerpo no numérico (`12K4567-8`), un largo bajo el mínimo (`1-9` es falso aunque 9 sea el
  DV correcto de 1) y un largo sobre el máximo (`123456789012-3`). Según `rut.rs:97-100`, que declara paridad con el
  PHP, **lo limpio debe medir entre 7 y 9 caracteres**.
- **calcularDv**: calcula el DV módulo 11 de un cuerpo numérico. Según `rut.rs:69-72` y `rut_long_body.rs:25`, el PHP
  actual «sí responde» con cuerpos de más de 10 dígitos, mientras que el crate devuelve `None`. [DUDA] Hay que decidir si
  se conserva como método público. Nadie lo usa, así que puede volverse privado o alinearse con el crate (vacío, no
  numérico o más de 10 dígitos dan null o excepción).
- **Rendimiento**: `validate` + `normalize` + `clean` sobre un mismo RUT deben promediar **menos de 0,05 ms** por
  iteración en 5000 iteraciones (`PerformanceBenchmarkTest.php`). Sin E/S y sin regex catastróficas.
- **Paridad**: el RUT normalizado alimenta el índice ciego (`rut.rs:3-5`). Si dos implementaciones normalizan distinto,
  la misma persona termina con dos índices. `normalize` tiene que coincidir byte a byte con la del núcleo.

### 1.4 Casos de aceptación propuestos
| Entrada | Llamada | Resultado |
|---|---|---|
| `'12.345.678-5'` / `'12345678-5'` | clean | `'123456785'` |
| `'  12.345.670-k '` | clean | `'12345670K'` |
| `'abc-12'` | clean | `'12'` [INFERIDO] |
| `'12.345.678-5'` / `'123456785'` | normalize | `'12345678-5'` |
| `'12345670-k'` | normalize | `'12345670-K'` |
| `'1'` / `''` | normalize | `'1'` / `''` |
| `'123456785'`, `'12345678-5'`, `'12.345.678-5'` | format | `'12.345.678-5'` |
| `'5'` | format | `'5'` |
| `'12.345.678-5'`, `'12345670-k'`, `'12.345.670-K'` | validate | `true` |
| `'12.345.678-9'`, `''`, `'hola123'`, `'1-9'`, `'123456789012-3'`, `'12K4567-8'` | validate | `false` |
| `'66.666.666-6'` (RUT genérico con DV correcto) | validate | `true` (`rut.rs:131-133`: el validador no decide qué es «genérico») |
| bucle de 5000 × (validate + normalize + clean) | — | promedio < 0,05 ms |
| **Vectores**: `hefesto-scaffold:core-rs/vectores/v1/rut.json`, 73 casos por función de `clean`, `normalize` y `validate` | — | deben pasar todos. El README del paquete PHP del núcleo afirma que en esas tres funciones el `RutHelper` actual coincide con el crate. En `format` y `compute_dv` los vectores sirven solo como referencia, por la [DUDA] anterior. `parse` y `validate_strict` no forman parte del contrato de `RutHelper` |

---

## 2. `Hefesto\Shared\RutValido`

### 2.1 Ubicaciones de uso
- `{calify-fit-api,hefesto-cotizador,cas-graneros}:tests/Unit/RutValidoTest.php:3,8,40-42`; `hefesto-scaffold:tests/Unit/RutValidoTest.php` (como `App\Rules\RutValido`).
- `hefesto-laravel-ui:resources/views/components/rut-input.blade.php:40`: solo un comentario («`RutValido` en el FormRequest; si divergen, gana PHP»).
- **Ningún FormRequest, Livewire ni Filament de los consumidores lo usa hoy**: solo los tests.

### 2.2 Superficie usada
- Instancia sin argumentos: `new RutValido`.
- `->validate(string $attribute, mixed $value, Closure $fail): void`, la firma de `Illuminate\Contracts\Validation\ValidationRule`.
  El test considera que el valor falla si se invoca `$fail`.
- Estático `RutValido::formatear(string $rut): string`.

### 2.3 Comportamiento esperado
- Implementa `ValidationRule`. Llama a `$fail` exactamente cuando el valor no es un RUT válido según el mismo criterio de
  `RutHelper::validate`, después de quitar espacios exteriores (`'  12345678-5  '` pasa).
- Acepta formatos con puntos, con guion y sin guion (`'123456785'`). Acepta `K`/`k`.
- El vacío `''` falla cuando se invoca directamente. [INFERIDO] En Laravel, una regla no implícita no corre sobre un
  campo vacío. Este contrato fija el comportamiento al invocarla directo.
- `formatear` equivale a `RutHelper::format` y es idempotente.
- [DUDA] El mensaje de error: ningún test lo asserta. Recomiendo un texto en castellano con `:attribute`, por ejemplo
  «El :attribute no es un RUT válido.», traducible.
- [DUDA] Un valor que no es string (int, null, array): ningún consumidor lo prueba. Recomiendo que falle sin lanzar
  excepción, y que un int se acepte convirtiéndolo a string.

### 2.4 Casos de aceptación propuestos
| Valor | ¿`$fail` invocado? |
|---|---|
| `'12.345.678-5'`, `'12345678-5'`, `'123456785'`, `'  12345678-5  '` | no |
| `'12.345.670-K'`, `'12345670-k'` | no |
| `'12.345.678-9'`, `'12.345.678-K'` | sí |
| `''`, `'hola123'`, `'1-9'`, `'123456789012-3'` | sí |
| `null`, `['x']` | sí, sin excepción [DUDA, propuesta] |
| `formatear('123456785')` / `('12345678-5')` / `('12.345.678-5')` | `'12.345.678-5'` |

---

## 3. `Hefesto\Shared\Coordenadas`

### 3.1 Ubicaciones de uso
- `{4 apps}:tests/Unit/CoordenadasTest.php:13-79` (`covers(Coordenadas::class)` y `Coordenadas::parse`).
- Ningún código de app lo llama en las refs revisadas: busqué `Coordenadas::` y `new Coordenadas` fuera de los tests y
  no hubo resultados. [DUDA] Puede que alguna rama no revisada lo use desde un formulario de dirección.

### 3.2 Superficie usada
- Estático `parse(?string $entrada): ?array`. El retorno es `array{lat: float, lng: float}` o `null`, y los tests lo
  comparan con `toBe`, es decir con identidad estricta: claves en ese orden y valores `float`, nunca `int`.

### 3.3 Comportamiento esperado
Interpreta lo que una persona pega desde Google Maps:
- texto `lat, lng`, con o sin espacio después de la coma y con espacios alrededor;
- URL con `@lat,lng[,zoom]`, que tiene prioridad sobre cualquier otro número de la URL;
- parámetros `q=`, `query=`, `ll=` y `destination=`;
- el formato de lugar `!3d<lat>!4d<lng>`;
- el signo menos tipográfico U+2212, que se trata como `-`;
- enteros (`'0, 0'` da `0.0, 0.0` como float).
Devuelve `null` con null, vacío, solo espacios, texto sin coordenadas, un solo número, letras en lugar de números, una
coma sola o media coordenada (`'-33.4372,'`). También devuelve `null` cuando el par está fuera de rango: lat ∉ [-90, 90]
o lng ∉ [-180, 180]. Los bordes son inclusivos. Nunca lanza excepción.
- [DUDA] Texto mixto, como `'Villa X -33.1, -70.2'`: los tests no lo fijan. Recomiendo aceptarlo solo si el par aparece
  como token completo.
- [DUDA] Orden de prioridad entre patrones cuando una URL trae a la vez `@` y `!3d!4d` con valores distintos. Solo está
  fijado que `@` gana sobre el zoom y sobre los identificadores de `data=`.
- [INFERIDO] La precisión se conserva tal como se escribió (`-33.4372` sigue siendo `-33.4372`): sin redondeo.

### 3.4 Casos de aceptación propuestos
| Entrada | Salida |
|---|---|
| `null`, `''`, `'   '`, `'Villa Ejemplo'`, `'-33.4372'`, `'@abc,def'`, `','`, `'-33.4372,'` | `null` |
| `'-33.4372, -70.6506'`, `'-33.4372,-70.6506'`, `'  -33.4372 , -70.6506  '` | `['lat'=>-33.4372,'lng'=>-70.6506]` |
| `'https://www.google.com/maps/@-33.4372,-70.6506,17z'` | ídem |
| `…/?q=…`, `…/?query=…`, `…/?ll=…`, `…/dir/?destination=…` con `-33.4372,-70.6506` | ídem |
| `'https://www.google.com/maps/place/x/data=!3d-33.4372!4d-70.6506'` | ídem |
| `'https://www.google.com/maps/@-33.4372,-70.6506,17z/data=!3m1!1e3'` | ídem (gana `@`) |
| `"\u{2212}33.4372, \u{2212}70.6506"` | ídem |
| `'48.8584, 2.2945'` | `['lat'=>48.8584,'lng'=>2.2945]` |
| `'0, 0'` | `['lat'=>0.0,'lng'=>0.0]` (float) |
| `'91, 0'`, `'-91, 0'`, `'0, 181'`, `'0, -181'` | `null` |
| `'90, 0'`, `'-90, 0'`, `'0, 180'`, `'0, -180'` | par aceptado, en float |

---

## 4. `Hefesto\Shared\Casts\EncryptedSeguro`

### 4.1 Ubicaciones de uso
- `{4 apps}:tests/Feature/EncryptedSeguroTest.php:3,18,27-125`. El scaffold no tiene copia local
  (`app/Casts/EncryptedSeguro.php` no existe en `origin/develop`) y también lo importa del paquete.
- Menciones en prosa: `hefesto-laravel-ui:resources/views/components/asistente.blade.php:87`, `formulario-tramite.blade.php:96`; README de las apps.
- **Ningún modelo lo declara en `$casts`/`casts()`** en las refs revisadas. El propio test lo dice: «Todavía ningún modelo del scaffold lo usa».
- [DUDA] Contradicción de documentación: `docs/PAQUETE-COMPARTIDO.md:46` (las 4 apps) dice que `EncryptedSeguro` «se
  queda en `app/`» y que «`hefesto/laravel-shared` no lo trae», pero el código lo importa de `Hefesto\Shared\Casts`.
  La reescritura **sí** debe traerlo. La documentación de los consumidores está desactualizada.

### 4.2 Superficie usada
- Instancia sin argumentos: `new EncryptedSeguro`.
- `set(Model $model, string $key, mixed $value, array $attributes): mixed` y `get(Model $model, string $key, mixed $value, array $attributes): mixed`,
  la firma de `Illuminate\Contracts\Database\Eloquent\CastsAttributes`. El `Model` puede ser una clase anónima y el cast
  no lo usa.
- [INFERIDO] Uso futuro como `protected $casts = ['campo' => EncryptedSeguro::class]`.

### 4.3 Comportamiento esperado
- `set`: con `null` o `''` devuelve el mismo valor sin cifrar. Con cualquier otro string devuelve un texto cifrado
  **descifrable con `Crypt::decryptString`**, es decir, con la clave y el cifrador de la app (`APP_KEY`). No es
  determinista: dos `set` del mismo valor dan textos distintos.
- `get`: con `null` o `''` devuelve el mismo valor. Si el valor se puede descifrar, devuelve el texto plano. **Si no se
  puede descifrar (una fila antigua en texto plano), devuelve el valor tal cual, sin lanzar excepción.** Esta es la razón
  de existir del cast frente al `encrypted` de Laravel.
- Conserva UTF-8 (tildes, ñ, emoji), saltos de línea, comillas y textos largos (unos 5,8 KB) sin recortar.
- Cifrar dos veces no se detecta: `get(set(set(x)))` devuelve `set(x)`, el texto cifrado interior. Es intencional y no
  se debe «arreglar» detectando si el valor parece cifrado.
- [DUDA] Valores que no son string (int, float, bool, array): ningún test los cubre. Recomiendo convertir a string los
  escalares y rechazar los arrays con `InvalidArgumentException`, o documentarlos.
- [DUDA] Si `get` falla al descifrar, ¿lo reporta (`report()`/log) o guarda silencio? No está fijado. Si lo reporta,
  el aviso no debe incluir el valor, porque es PII (Ley 21.719).
- [DUDA] Rotación de clave: con `APP_PREVIOUS_KEYS`, `Crypt` de Laravel ya intenta las claves anteriores. Un texto
  cifrado con una clave perdida volvería «tal cual», y el texto cifrado se vería en pantalla. Hay que decidir si eso es
  aceptable.
- [INFERIDO] Seguridad: el cast no debe registrar en logs ni el valor plano ni el cifrado.

### 4.4 Casos de aceptación propuestos
| Acción | Resultado |
|---|---|
| `set(m,'dato','Diagnóstico: hipertensión arterial',[])` | ≠ original; no contiene `'hipertensión'` ni `'Diagnóstico'` |
| `get(set(x))` con `'Calle Larga 123'`, `'Añoranza, Peñaflor, José Muñoz'`, `'RUT 11.111.111-1 · tel +56 9 1234 5678'`, `"a\nb"`, comillas, emoji, `str_repeat('Observación clínica extensa. ',200)` | `=== x` |
| `set(null)`, `set('')`, `get(null)`, `get('')` | el mismo valor |
| `set('Mismo dato')` dos veces | resultados distintos; ambos `get` dan `'Mismo dato'` |
| `get(m,'dato','dato viejo sin cifrar',[])` | `'dato viejo sin cifrar'`, sin excepción |
| `get(set(set('Dato sensible')))` | `=== set('Dato sensible')` interior, `!== 'Dato sensible'` |
| `Crypt::decryptString(set('Comprobación'))` | `'Comprobación'` |

---

## 5. `Hefesto\Shared\Correo\ConfiguracionDeCorreo`

### 5.1 Ubicaciones de uso
- `{4 apps}:app/Filament/Pages/SaludDelSistema.php:9,76,84,92,346,356-357`.
- Ningún test del consumidor lo ejercita directamente. `tests/Feature/SaludDelSistemaTest.php` abre la página con
  `mfa.enabled=false` y no entra en las ramas de correo.

### 5.2 Superficie usada (toda estática)
| Método | Firma inferida | Qué hace el consumidor con el retorno |
|---|---|---|
| `modoActual()` | `(): string` | si `!== 'graph'`, informa «No aplica: el correo no se manda por Microsoft Graph» |
| `diasHastaElVencimiento()` | `(): ?int` | `null`: «atención», no está anotada la fecha o no se entiende, con referencia a `MICROSOFT_GRAPH_SECRET_VENCE` en formato `AAAA-MM-DD`; `< 0`: «mal», venció hace `abs($dias)` días; `<= 30`: «atención»; en otro caso «bien» |
| `modoDeEnvio(string $canal, ?string $usuarioSmtp)` | `(string, ?string): <modo>` | el resultado se pasa tal cual a `problemas()` |
| `problemas(<modo>, string $remitente)` | `(<modo>, string): list<string>` | si no está vacío, muestra `$problemas[0]` + «Revisar con: php artisan correo:probar» |

Argumentos reales: `$canal = (string) config('mail.default')`, que nunca vale `'log'` ni `'array'` al llegar ahí;
`$usuarioSmtp = config('mail.mailers.smtp.username')` si es string, o `null`; `$remitente = (string) config('mail.from.address')`.

La página protege la llamada con `class_exists(ConfiguracionDeCorreo::class)`, así que la clase es opcional para el
consumidor: si falta, la revisión dice «No aplica».

### 5.3 Comportamiento esperado
- `modoActual()`: indica cómo sale el correo hoy. Devuelve `'graph'` cuando el envío va por Microsoft Graph.
  [INFERIDO] Lo deriva de `config('mail.default')` y del mailer `graph` que el paquete fusiona.
- `diasHastaElVencimiento()`: días enteros, respecto de hoy, hasta la fecha de vencimiento del secreto de la aplicación
  de Graph, leída de `MICROSOFT_GRAPH_SECRET_VENCE` (`AAAA-MM-DD`) a través de config [INFERIDO: la clave de config
  exacta no aparece]. Devuelve `null` si falta o no se puede interpretar. Es negativo si ya venció y `0` el mismo día.
  [DUDA] La zona horaria (recomiendo `config('app.timezone')`) y si un formato distinto de `AAAA-MM-DD` cuenta como «no
  se entiende».
- `modoDeEnvio(canal, usuario)`: clasifica el envío (por ejemplo Graph, relay SMTP autenticado o relay anónimo).
  [DUDA] El tipo de retorno (enum, string o constante) y sus valores no se ven desde el consumidor. Recomiendo un enum
  backed.
- `problemas(modo, remitente)`: lista, en castellano y lista para mostrar, de lo que impide que el correo **llegue**. El
  comentario del consumidor dice que el envío depende de que «el remitente y el destinatario sean del dominio que el
  relay acepta». [INFERIDO] Valida que el remitente sea una dirección válida y del dominio permitido para ese modo.
  Lista vacía significa sin objeciones. Ningún mensaje puede contener secretos (la página tiene un test que lo exige).
- [INFERIDO] Comando `correo:probar`: lo citan los mensajes de las 4 apps y `hefesto-laravel-mfa`
  (`src/Console/CodigoDeRescate.php:87`, `tests/Feature/RescateDelPanelTest.php:111`), pero **ningún consumidor lo
  define**. Si el paquete lo aportaba, la reescritura debe registrarlo: manda un correo de prueba y explica el fallo. Si
  no existía, los mensajes remiten a un comando inexistente. [DUDA]
- [INFERIDO] Configuración aportada: `config/mail.php:61-64` de las 4 apps dice que «el bloque 'graph' lo aporta
  hefesto-laravel-shared, que lo fusiona en `mail.mailers.graph`». La reescritura debe fusionar
  `mail.mailers.graph` (`mergeConfigFrom` o similar) y registrar el transporte `graph` (`Mail::extend`) [INFERIDO].
  [DUDA] Las variables de entorno de Graph (tenant, client id, secreto, remitente) no aparecen en ningún `.env.example`
  de consumidor. Hoy **ningún consumidor usa `MAIL_MAILER=graph`** (todos usan `log` o `smtp`).

### 5.4 Casos de aceptación propuestos
| Escenario | Resultado |
|---|---|
| `mail.default='smtp'` | `modoActual() !== 'graph'` |
| mailer graph activo | `modoActual() === 'graph'` |
| `MICROSOFT_GRAPH_SECRET_VENCE` ausente / `'mañana'` / `'2026-13-40'` | `diasHastaElVencimiento() === null` |
| vence = hoy + 45 / hoy / hoy − 3 | `45` / `0` / `-3` |
| `problemas(modoDeEnvio('smtp','usuario@dominio.cl'), 'no-reply@dominio.cl')` | `[]` [INFERIDO] |
| `problemas(…, '')` o un remitente de otro dominio | lista no vacía; `[0]` es una frase en castellano sin contraseñas ni tokens |
| `artisan correo:probar` [si se conserva] | código 0 si envía; distinto de 0 y mensaje claro si falla |

---

## 6. `Hefesto\Shared\Errores\ReporteDeErrores`

### 6.1 Ubicaciones de uso
- `hefesto-scaffold:bootstrap/app.php:14,160`; `hefesto-cotizador:bootstrap/app.php:14,160`; `calify-fit-api:bootstrap/app.php:19,185`; `cas-graneros:bootstrap/app.php:11,143`.
  El patrón es `if (ReporteDeErrores::vaADestinoPropio()) { Integration::handles($exceptions); }` dentro de `->withExceptions(...)`.
- `{4 apps}:tests/Feature/CandadosDelEcosistemaTest.php:4,25`: `Candados::erroresNoSalenDelPais(clase: ReporteDeErrores::class)`.
- `hefesto-laravel-candados:src/Candados/ErroresNoSalenDelPais.php`: busca `App\Support\ReporteDeErrores` y, si no la
  encuentra, `Hefesto\Shared\Errores\ReporteDeErrores`. Ejecuta el método `vaADestinoPropio` y exige que el bootstrap
  contenga literalmente `ReporteDeErrores::vaADestinoPropio()`.

### 6.2 Superficie usada
- Estático `vaADestinoPropio(): bool`, sin argumentos. Debe devolver un **bool** estricto, porque el candado hace `assertIsBool`.
- El nombre corto de la clase tiene que seguir siendo `ReporteDeErrores` y el método `vaADestinoPropio`: el candado
  busca esa cadena exacta en `bootstrap/app.php`.

### 6.3 Comportamiento esperado
Decide si las trazas pueden enviarse al DSN configurado en `config('sentry.dsn')`. Solo responde `true` cuando el
destino es propio, como un GlitchTip autoalojado. Las trazas pueden contener datos personales y mandarlas al extranjero
es una transferencia internacional (Ley 21.719). Ante la duda devuelve `false`.
- `null` o DSN sin configurar → `false`.
- Host `sentry.io` o **cualquier subdominio** de `sentry.io` (`o123456.ingest.sentry.io`, `o123456.ingest.us.sentry.io`,
  `errores.sentry.io`) → `false`. Hay que comparar el host, no buscar una subcadena.
- DSN que no se puede interpretar (`'esto-no-es-una-url'`, `'   '`, `'https://'`) → `false`.
- Host propio (`errores.example.com`, `127.0.0.1:8400`, `glitchtip-web:8000`) → `true`.
- [DUDA] ¿Lista de dominios prohibidos o lista de permitidos? Con los casos actuales basta prohibir `sentry.io`, pero
  otros SaaS extranjeros (`app.glitchtip.com`, `*.bugsnag.com`, `*.ingest.de.sentry.io`) quedarían «propios». Recomiendo
  prohibir al menos `sentry.io` y `glitchtip.com` con sus subdominios, o aceptar una lista blanca configurable. Definirlo
  explícitamente.
- [INFERIDO] Los esquemas válidos son `http` y `https` y el host no puede estar vacío. `sentry.io.ejemplo.cl` es propio
  (no termina en `.sentry.io`) y `notsentry.io` también.

### 6.4 Casos de aceptación propuestos
| `config('sentry.dsn')` | `vaADestinoPropio()` |
|---|---|
| `null`, `''` | `false` |
| `https://clave@o123456.ingest.sentry.io/4501`, `https://clave@o123456.ingest.us.sentry.io/4501`, `https://clave@sentry.io/4501`, `https://clave@errores.sentry.io/4501` | `false` |
| `esto-no-es-una-url`, `'   '`, `https://` | `false` |
| `https://clave@errores.example.com/1`, `https://clave@127.0.0.1:8400/1`, `https://clave@glitchtip-web:8000/1` | `true` |
| `https://clave@SENTRY.IO/1` (mayúsculas) | `false` [INFERIDO] |
| `https://clave@sentry.io.ejemplo.cl/1` | `true` [INFERIDO] |
| cualquier caso | el resultado es `bool` y nunca lanza excepción |

---

## 7. `Hefesto\Shared\Seguridad\CredencialesDePlantilla`

### 7.1 Ubicaciones de uso
- `{4 apps}:tests/Feature/CandadoDeCredencialesDePlantillaTest.php:3,22,31,40`.
- `hefesto-scaffold:tests/Feature/HigieneDeDespliegueTest.php:3,106,116,142,150,188`; lo mismo en cotizador y cas;
  calify con un desfase de +4 líneas (110, 120, 146, 154, 192).
- Comentarios que fijan el enganche: `{apps}:app/Providers/AppServiceProvider.php` (scaffold 128-132, calify 163-167,
  cotizador 155-159, cas 129-133); `app/Support/Seguridad/ArranqueDeProduccion.php:14` («mismo criterio que
  CredencialesDePlantilla»).
- `hefesto-laravel-candados:src/Candados/GuardaDeCredencialesDePlantilla.php`: vigila que el paquete esté requerido e
  instalado (≥ 0.1.0) y que el proveedor no esté excluido del auto-descubrimiento.

### 7.2 Superficie usada
- Estático `comprobar(): void`. Devuelve sin hacer nada o lanza `RuntimeException`.

### 7.3 Comportamiento esperado
Impide arrancar en producción con las contraseñas publicadas en el `.env.example` del scaffold.
- Solo actúa si `app()->environment('production')`. Los tests fijan el entorno de dos maneras, con `app()['env'] = …` y
  con `detectEnvironment(fn () => …)`, y las dos tienen que funcionar.
- **No actúa si `config('app.key')` está vacío**: es el arranque de `composer install`/`package:discover` o del build,
  sin `.env`, cuando `APP_ENV` cae por defecto en `production`.
- En producción y con clave, lanza `RuntimeException` si:
  - `config('database.connections.'.config('database.default').'.password') === 'sistema_pass'`. El mensaje contiene
    **«sigue siendo la del ejemplo»** y dice qué variable cambiar (`DB_PASSWORD`) [INFERIDO];
  - `config('backup.backup.password') === 'cambiame-por-algo-seguro-en-produccion'`. Basta que lance
    `RuntimeException`; recomiendo el mismo estilo de mensaje con `BACKUP_ARCHIVE_PASSWORD`.
- Con contraseñas vacías, en producción y con clave, **no lanza** («el candado no tumba el build»).
- Fuera de producción (`local`, `testing`) no lanza nunca.
- **Se ejecuta sola** desde `HefestoSharedServiceProvider::boot()`. Ninguna app la llama en su `AppServiceProvider`.
- [DUDA] La variante con tilde (`…-en-producción`) aparece en un comentario del test, pero el valor asertado va sin tilde.
  Recomiendo rechazar ambas.
- [DUDA] ¿Compara solo con la conexión `default` o con todas? Los tests solo fijan la conexión por defecto.
- [INFERIDO] La comparación es exacta, no por subcadena: una contraseña que *contiene* `sistema_pass` no se rechaza.

### 7.4 Casos de aceptación propuestos
| env | app.key | db password | backup password | Resultado |
|---|---|---|---|---|
| production | `''` | `sistema_pass` | — | no lanza |
| production | `base64:…` | `sistema_pass` | — | `RuntimeException` con «sigue siendo la del ejemplo» |
| local | `base64:…` | `sistema_pass` | — | no lanza |
| production | `base64:…` | otra | `cambiame-por-algo-seguro-en-produccion` | `RuntimeException` |
| local | `base64:…` | — | `cambiame-por-algo-seguro-en-produccion` | no lanza |
| production | `base64:…` | `''` | `''` | no lanza |
| production (`database.default=mariadb`) | `base64:…` | `mariadb.password=sistema_pass` | — | lanza |
| arranque del proveedor en production con `sistema_pass` | `base64:…` | — | — | la app no arranca (boot lanza) |

---

## 8. `Hefesto\Shared\Seguridad\SegundoFactorEnProduccion`

### 8.1 Ubicaciones de uso
- `{4 apps}:app/Support/Seguridad/ArranqueDeProduccion.php:7,50` (calify en la `:53`): `...SegundoFactorEnProduccion::problemas(true)`.
- `hefesto-laravel-mfa:tests/Feature/SegundoFactorEnProduccionTest.php:5,23-24,37`.
- `hefesto-laravel-mfa:config/hefesto-mfa.php:14`, `README.md:16-17,146-148` y `tests/Feature/DocumentacionTest.php:33`.
- Tests indirectos: `hefesto-scaffold:tests/Feature/ArranqueDeProduccionTest.php:21-65`.

### 8.2 Superficie usada
- Estático `problemas(bool $enProduccion): array`, que devuelve `list<string>`. El parámetro **se llama `enProduccion`**,
  porque los tests lo pasan con nombre.

### 8.3 Comportamiento esperado
- `problemas(false)` devuelve `[]` siempre, sea cual sea la configuración.
- `problemas(true)` devuelve un mensaje por cada problema encontrado:
  - interruptor de MFA **exactamente `false`** → **un** mensaje que nombra la clave de config (`mfa.enabled` o
    `hefesto-mfa.enabled`);
  - `show_code === true` → un mensaje que nombra `mfa.show_code` o `hefesto-mfa.show_code`.
- **No objeta** el interruptor vacío, nulo o `'0'` (no booleano). El consumidor lo cubre por su cuenta y su test exige
  que una MFA en `false` se informe **una sola vez** en total (`ArranqueDeProduccionTest.php:52-56`). Si la reescritura
  también objetara esos casos, el consumidor duplicaría el mensaje en `''`/`null`/`'0'` pero no rompería ningún test.
  [DUDA] Hay que decidir si conviene endurecerlo; ver la nota de seguridad del final.
- **Espacio de nombres de config, la [DUDA] principal.** En las 4 apps la configuración está en `config/mfa.php` (`mfa.enabled`,
  `mfa.show_code`) y los mensajes deben contener `mfa.enabled`/`mfa.show_code`. En `hefesto-laravel-mfa` está en
  `config/hefesto-mfa.php` y los mensajes deben contener `hefesto-mfa.enabled`/`hefesto-mfa.show_code`. El test de mfa
  dice que el candado «tiene que seguir mordiendo cuando la configuración se muda de `mfa.*` a `hefesto-mfa.*`». Hay que
  vigilar **ambos** prefijos, cada uno solo si su clave existe, y nombrar en el mensaje la clave que falló. Falta definir
  qué pasa si existen los dos. Recomiendo evaluar ambos, sin informar dos veces el mismo problema.
- Con los valores por omisión de `hefesto-mfa` (enabled=true, show_code=false) → `[]`.

### 8.4 Casos de aceptación propuestos
| Config | `problemas(true)` | `problemas(false)` |
|---|---|---|
| `mfa.enabled=true`, `mfa.show_code=false` | `[]` | `[]` |
| `mfa.enabled=false` | 1 mensaje que contiene `mfa.enabled` | `[]` |
| `mfa.show_code=true` | contiene un mensaje con `mfa.show_code` | `[]` |
| `mfa.enabled=''` | no contiene objeción de `mfa.enabled` [comportamiento actual] | `[]` |
| `hefesto-mfa.enabled=false` (sin `mfa.*`) | exactamente 1 mensaje, que contiene `hefesto-mfa.enabled` | `[]` |
| `hefesto-mfa.show_code=true` | contiene `hefesto-mfa.show_code` | `[]` |
| `hefesto-mfa.enabled=false`, `hefesto-mfa.show_code=true` | 2 mensajes | `[]` |

---

## 9. `Hefesto\Shared\Testing\AssertSegundoFactorNoSeRegala` (trait)

### 9.1 Ubicaciones de uso
- `{4 apps}:tests/Feature/CandadosDeMuniSharedTest.php:10,12,31`.
- `hefesto-laravel-mfa:tests/Feature/SegundoFactorEnProduccionTest.php:6,14,17,30`.

### 9.2 Superficie usada
- Trait de **PHPUnit puro, que no depende de Pest**, según el comentario `CandadosDeMuniSharedTest.php:5-7`. Se aplica
  con `uses(...)` de Pest.
- Método **estático** `assertSegundoFactorNoSeRegala(bool $enProduccion): void`, llamado como `static::…(enProduccion: true)`.

### 9.3 Comportamiento esperado
- Hace fallar la prueba con `PHPUnit\Framework\AssertionFailedError` cuando `SegundoFactorEnProduccion::problemas($enProduccion)`
  no está vacío. El mensaje incluye los problemas (por ejemplo contiene `hefesto-mfa.show_code`).
- **No escribe configuración**: lee la vigente (comentario `CandadosDeMuniSharedTest.php:22-29`).
- Con `enProduccion: false` [INFERIDO] nunca falla.
- [INFERIDO] Cuenta como aserción (`addToAssertionCount`/`assertSame`) para que Pest no la marque como «risky».

### 9.4 Casos de aceptación propuestos
| Config | `assertSegundoFactorNoSeRegala(enProduccion: true)` |
|---|---|
| valores por omisión sanos | pasa |
| `mfa.show_code=false` explícito en app con `mfa.*` | pasa |
| `hefesto-mfa.show_code=true` | `AssertionFailedError` con mensaje que contiene `hefesto-mfa.show_code` |
| `mfa.enabled=false` | `AssertionFailedError` con `mfa.enabled` |
| cualquier config, `enProduccion: false` | pasa |

---

## 10. `Hefesto\Shared\Testing\AssertPermisosNoSeQuedanPegados` (trait)

### 10.1 Ubicaciones de uso
- `{4 apps}:tests/Feature/CandadosDeMuniSharedTest.php:9,12,18`.

### 10.2 Superficie usada
- Trait de PHPUnit puro. Método **estático** `assertPermisosNoSeQuedanPegados(): void`, sin argumentos.

### 10.3 Comportamiento esperado
- [INFERIDO] Según el comentario `CandadosDeMuniSharedTest.php:15-17`, exige que `spatie/laravel-permission` limpie su
  caché de permisos entre peticiones de Octane: `config('permission.register_octane_reset_listener') === true`. Las 4
  apps lo tienen en `config/permission.php:31`.
- Falla con `AssertionFailedError` y un mensaje accionable si la opción falta o está en false.
- [DUDA] ¿Verifica solo la config o también que el listener esté registrado (por ejemplo, en los listeners de
  `Laravel\Octane\Events\RequestTerminated`)? ¿Qué hace si la app no tiene `spatie/laravel-permission` ni Octane: pasa,
  falla o se salta? Recomiendo fallar con un mensaje claro solo cuando existe `config('permission')`.

### 10.4 Casos de aceptación propuestos
| Config | Resultado |
|---|---|
| `permission.register_octane_reset_listener=true` | pasa |
| `=false` | `AssertionFailedError` que menciona `register_octane_reset_listener` |
| clave ausente | `AssertionFailedError` [INFERIDO] |

---

## 11. `Hefesto\Shared\HefestoSharedServiceProvider`

### 11.1 Ubicaciones de uso
- Registro explícito en Testbench: `hefesto-laravel-mfa:tests/TestCase.php:22,67`, `hefesto-laravel-ui:tests/TestCase.php:16,65`, `hefesto-laravel-arcop-panel:tests/TestCase.php:10,25`.
- En las apps entra por auto-descubrimiento; el candado `GuardaDeCredencialesDePlantilla` exige que no esté excluido.
- Comentarios: `{apps}:app/Providers/AppServiceProvider.php` y `tests/Feature/HigieneDeDespliegueTest.php:122-127` (lo
  engancha `boot()`).

### 11.2 Lo que debe hacer (según lo que esperan los consumidores)
1. **`boot()` llama a `CredencialesDePlantilla::comprobar()`** (§7).
2. **Fusiona `mail.mailers.graph`** en la config de correo, y [INFERIDO] registra el transporte `graph` (§5).
3. [INFERIDO] Registra el comando `correo:probar` (§5, [DUDA]).
4. Área de privacidad (visto de paso, §13): fusiona la config `privacidad.*` con sus claves presentes aunque valgan null
   (`hefesto-laravel-ui:tests/PanelArcopTest.php:355-357`) y carga las migraciones `privacidad_*` (`hefesto-laravel-arcop-panel:README.md:47`:
   «las tablas las trae laravel-shared»).
5. Debe arrancar en Testbench **sin Filament ni Livewire registrados**: el TestCase de arcop-panel registra solo
   `[HefestoSharedServiceProvider, ArcopPanelServiceProvider]`. También debe arrancar con `APP_ENV=testing`, SQLite en
   memoria, `mail.default=array`, sin `.env` y sin `permission`/`backup`/`sentry` configurados, sin lanzar excepción.
6. Debe convivir en cualquier orden con Filament, Livewire, activitylog, `HefestoUiServiceProvider` y
   `HefestoMfaServiceProvider` (orden de mfa y ui: Shared → Ui → Mfa).
7. Las migraciones que cargue deben correr en SQLite (los Testbench de ui y arcop usan SQLite en memoria con
   `RefreshDatabase`) y en MariaDB (las apps).

### 11.3 Casos de aceptación propuestos
- Testbench con solo este proveedor: la app arranca, `config('mail.mailers.graph')` es un array y `config('privacidad.sistema')`
  existe como clave.
- `APP_ENV=production`, `APP_KEY` presente y `DB_PASSWORD=sistema_pass`: el arranque lanza `RuntimeException`.
- `APP_ENV=production` sin `APP_KEY` (`package:discover`): el arranque no lanza.
- `composer.json` del paquete: `extra.laravel.providers` contiene `Hefesto\Shared\HefestoSharedServiceProvider`.
- `php artisan migrate` sobre SQLite en memoria: termina sin error.

---

## 12. Funciones globales, config, env, comandos, vistas, rutas y traducciones

| Tipo | Elemento | Quién lo espera | Estado |
|---|---|---|---|
| función global | — | — | **Ningún consumidor llama a funciones globales del paquete.** `composer.json` no tiene `autoload.files` en ningún consumidor |
| función global | `asset_versionado($path)` | `hefesto-laravel-ui:src/Filament/HefestoPanel.php:135`, protegida con `function_exists` | Ningún consumidor la define y el comentario dice «helper de assets versionados **del proyecto**». [DUDA] No consta que la aporte shared; no la incluiría |
| config fusionada | `mail.mailers.graph` | `{apps}:config/mail.php:61-64` | debe aportarla (§5) |
| config leída | `sentry.dsn` | ReporteDeErrores (§6) | la define `sentry/sentry-laravel`, no el paquete |
| config leída | `mfa.enabled`, `mfa.show_code`, `hefesto-mfa.enabled`, `hefesto-mfa.show_code` | §8 | las definen la app o el paquete mfa |
| config leída | `app.key`, `database.default`, `database.connections.*.password`, `backup.backup.password` | §7 | de la app |
| config leída | `permission.register_octane_reset_listener` | §10 [INFERIDO] | de la app |
| config leída | `mail.default`, `mail.mailers.smtp.username`, `mail.from.address` | §5 | de la app |
| env | `MICROSOFT_GRAPH_SECRET_VENCE` (`AAAA-MM-DD`) | `{apps}:SaludDelSistema.php:100` | la debe leer `ConfiguracionDeCorreo` (§5) |
| comando | `correo:probar` | mensajes de las 4 apps y de mfa | [INFERIDO/DUDA] (§5) |
| comando | `panel:codigo-de-rescate` | — | **No es del paquete**: lo definen `app/Console/Commands/CodigoDeRescate.php` en las apps y `hefesto-laravel-mfa:src/Console/CodigoDeRescate.php` |
| config | `seguridad.*` | apps | **No es del paquete**: cada app tiene su `config/seguridad.php` |
| vistas | — | — | Ningún consumidor usa un namespace de vistas del paquete (`'…::'`); `onboarding.scripts` es una vista propia de cada app |
| rutas | — | — | Ningún consumidor espera rutas del paquete en el área núcleo |
| traducciones | — | — | Ningún `__('…')` apunta a un namespace del paquete |
| tag de publicación | — | — | Ningún consumidor ejecuta `vendor:publish` con un tag de shared |
| migraciones | núcleo: ninguna | — | (las de privacidad, §13) |

---

## 13. Visto de paso (fuera del área núcleo; para las otras áreas)

**Privacidad (`Hefesto\Shared\Privacidad\*`)**, con muchos usos en calify, ui y arcop-panel:
- Config: `privacidad.sistema`, `privacidad.disco_evidencia` (env `PRIVACIDAD_DISCO_EVIDENCIA`), `privacidad.plazo_respuesta_dias`.
  calify tiene su propio `config/privacidad.php`.
- Tablas que deben aportar las migraciones del paquete: `privacidad_bitacora`, `privacidad_consentimientos`,
  `privacidad_finalidades`, `privacidad_textos` y `privacidad_solicitudes`. arcop-panel agrega una columna a
  `privacidad_bitacora` en `database/migrations/2026_09_03_000000_add_solicitud_ref_a_privacidad_bitacora.php`.
- Contratos que el adoptante enlaza: `BuscaTitulares` (con `comoSeBusca()` desde 0.2), `VerificadorIdentidad`,
  `PropagaSupresion` (`SupresionSoloLocal`), `TitularDeDatos` y `RegistroDeEvidencia`.
- Modelos: `Solicitud`, `Consentimiento`, `Finalidad`, `TextoInformativo` y `EntradaBitacora`. Servicios: `Textos`,
  `Solicitudes`, `Supresiones`, `Rectificaciones`, `Consentimientos`, `ExportacionDeDatos`, `Bitacora` y `Ciclo\*`.
  Enums y excepciones: `TipoDeSolicitud`, `EstadoDeSolicitud`, `BaseLicitud`, `CategoriaDato`, `DiscoEvidenciaNoConfigurado`
  (su mensaje nombra `PRIVACIDAD_DISCO_EVIDENCIA`) y otros.
- Comando propio de calify que usa `Textos`: `calify:publicar-consentimiento` (`app/Console/Commands/PublishHealthConsentText.php`).

**Auditoría y Onboarding.** No figuran en mi lista de área, pero los consumidores los usan:
`Hefesto\Shared\Auditoria\{RolePolicy, ActivityPolicy, Pages\ListActivitiesBase}` y
`Hefesto\Shared\Onboarding\{OnboardingTourPolicy, Pages\{List,Create,Edit}OnboardingTourBase}`, en las 4 apps
(`app/Policies/RolePolicy.php`, `app/Providers/AppServiceProvider.php:25-26,280`,
`app/Filament/Resources/{ActivityResource,OnboardingTourResource}/Pages/*`, `tests/Feature/PoliciesCubrenTodoTest.php:95`).
**Hay que asignarlos a un área**: si nadie los toma, la reescritura romperá las 4 apps.

---

## 14. Resumen de lo que ningún consumidor usa realmente
- `RutHelper::calcularDv`: solo lo citan comentarios del crate Rust.
- `RutValido` en producción: solo lo usan los tests. Ningún FormRequest ni formulario lo aplica.
- `Coordenadas::parse` en producción: solo lo usan los tests.
- `EncryptedSeguro` en modelos: ningún `casts()` lo declara; solo lo usa su test.
- El transporte de correo `graph`: ningún consumidor usa `MAIL_MAILER=graph`. `ConfiguracionDeCorreo` solo alimenta la
  página de salud, que además lo trata como opcional (`class_exists`).
- `correo:probar`: se cita y nadie lo invoca.

## 15. Nota de seguridad para la reescritura
- `SegundoFactorEnProduccion` deja pasar `MFA_ENABLED=` vacío. Las apps lo tapan con su `ArranqueDeProduccion`, pero
  `hefesto-laravel-mfa` resuelve el interruptor con `VariableDeEntorno::interruptor`, así que el riesgo depende del
  consumidor. Si se endurece en el paquete, hay que coordinarlo para que el mensaje no aparezca dos veces.
- `ReporteDeErrores`: con una lista negra solo de `sentry.io`, cualquier otro SaaS extranjero queda «propio». Es un riesgo
  de cumplimiento (Ley 21.719, transferencia internacional). Recomiendo una lista blanca o, como mínimo, ampliar la negra.
- `EncryptedSeguro::get` devuelve tal cual lo que no puede descifrar. Si alguna vez se agrega un log de ese fallo, nunca
  debe incluir el valor.
