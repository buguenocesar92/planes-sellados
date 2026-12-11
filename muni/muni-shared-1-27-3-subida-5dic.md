# Subida de `laravel-muni-shared` a 1.27.3 en los sistemas municipales

**Fecha:** 2026-12-05 · **Paquete:** `muni-graneros/laravel-muni-shared` v1.27.3 (tag `v1.27.3`, commit `74015fca`)
**Alcance:** auditoría y plan. **No se cambió ninguna versión, no se hizo push, no se publicaron etiquetas.**

> Nota de método: las versiones de este informe se leyeron de **`origin/develop` y `origin/main`** de cada repo
> (con `git fetch` previo), NO de los archivos locales: los checkouts de `~/Dev/muni/*` están atrasados y
> muestran versiones viejas (p. ej. `discapacidad-graneros` local dice `^1.23`/v1.23.0, y el remoto dice
> `^1.24`/v1.24.0). Cualquiera que lea `composer.json` en disco se va a encontrar con otro número.

---

## 1. Qué cambia al subir a 1.27.3

El paquete no trae migraciones nuevas ni cambios de `composer.json`. Verificado:

- `git diff v1.24.0 v1.27.3 -- composer.json` → **vacío** (mismos requirements, mismo `conflict`).
- `diff -r` de `database/` entre `v1.24.0` y `v1.27.3` → **vacío** (la última migración del paquete es de 2026-09-02).
- `config/` cambió en **dos líneas** de `config/privacidad.php`: `VariableDeEntorno::entero()` → `enteroPositivo()`
  para `retencion.lote` y `retencion.candado_segundos`. **Solo afecta a quien publicó la config** (tag
  `privacidad-config`); en los sistemas revisados la config local es una *extensión* (claves propias) y la del
  paquete llega fusionada por `mergeConfigFrom`, así que no hay copia local que pueda quedar desactualizada.

### 1.24 / 1.26 / 1.27.1 → 1.27.3, por tramos

| Versión | Qué trae | Qué obliga a quien instala |
|---|---|---|
| **1.27.0** (2026-11-30) | Interfaz **opcional** `Muni\Shared\Privacidad\Contratos\DescribeComoSeBusca` (`comoSeBusca(): string`). | Si tu buscador ya define `comoSeBusca()`, agregale `implements DescribeComoSeBusca`. **No rompe nada** si no lo hacés: `BuscaTitulares` no exige el método. |
| **1.27.1** (2026-12-04) | `Bitacora::desvincular($titular, desde:)`; `AplicarRetencion` y `Supresiones` fijan el instante al inicio de la transacción; las marcas finas (`updated_at`, `resuelta_en`, `revocado_en`, `levantado_en`, `entregado_en`) de lo agrupado se truncan **al día**; comando nuevo **`privacidad:reparar-anonimizaciones`**. | Correr `privacidad:reparar-anonimizaciones` (simulación primero, `--ejecutar` solo si cuenta algo). Si `Anonimizaciones registradas > 0`, **el sistema tiene que truncar al día el `updated_at` de sus personas anonimizadas**: el paquete no conoce ese esquema y no lo toca. |
| **1.27.2** (2026-12-04) | Las marcas de anonimización tienen **piso en `created_at`**; la frontera de `desvincular()` normaliza zona horaria; `revocado_en`/`levantado_en`/`entregado_en` quedan al día con techo en `ahora`. | Volver a correr `privacidad:reparar-anonimizaciones` en simulación (ahora respeta el piso) y con `--ejecutar` si cuenta algo. |
| **1.27.3** (2026-12-04) | **Guardián `RunEnLaBitacora`**: `BitacoraEnBaseDeDatos::registrar()` lanza `DomainException` si los datos traen un RUN. `DetectorDeRun` marca si hay clave `run`/`rut`/`run_hash`/`numero_documento`/`cedula` con valor, o si algún valor string matchea `/(?<![\d.])(\d{1,2}\.\d{3}\.\d{3}-[\dkK]|\d{7,8}-[\dkK])(?!\d)/`. Además el motivo del maestro se enmascara. | **Subir DESPUÉS de corregir cualquier flujo que escriba un número de documento en la bitácora.** Con el formulario viejo, acreditar con un número de cédula lanza la excepción y rompe la pantalla. |

**Lo que NO cambia:** `BuscaTitulares` sigue sin declarar `comoSeBusca()` (1.27.0 lo dejó aparte a propósito);
`solicitud.registrada` y `solicitud.{estado}` siguen escribiendo en la bitácora solo `solicitud_id` + `tipo`;
`created_at` y `ocurrido_en` nunca se truncan.

---

## 2. Estado real por repo (a 2026-12-05)

### 2.1 Ya están en 1.27.3 — no hay nada que hacer

| repo | `composer.json` | `composer.lock` | último commit en `main` |
|---|---|---|---|
| `atencionvecino` | `^1.27.3` | v1.27.3 (`74015fca`) | 2026-12-04 |
| `seguridad-graneros` | `^1.27.3` | v1.27.3 (`74015fca`) | 2026-12-05 |
| `seguridad-graneros-mfa` | `^1.27.3` | v1.27.3 (`74015fca`) | 2026-12-05 (mismo commit que `seguridad-graneros`) |
| `licencias-graneros` | `^1.27.3` | v1.27.3 (`74015fca`) | 2026-12-04 |
| `inventario-graneros` | `^1.27.3` | v1.27.3 (`74015fca`) | 2026-12-04 |

> **Corrección al encargo:** el encargo daba por pendientes `seguridad-graneros-mfa` y `licencias-graneros`. Ya
> están en 1.27.3 en `main`. Lo mismo con `inventario-graneros`, que no estaba en la lista.

### 2.2 Tabla pedida: repo | versión actual | ¿puede subir ya? | qué falta | qué hacer después | ¿migraciones?

| repo | `composer.json` | lock `develop` / `main` | ¿puede subir ya? | Qué falta antes | Qué hacer DESPUÉS de subir | ¿Trae migraciones? |
|---|---|---|---|---|---|---|
| `discapacidad-graneros` | `^1.24` | v1.24.0 / v1.24.0 | **SÍ** | Nada que bloquee. (PR #152 abierta, hay que rebasarla — ver §4) | 1) `privacidad:reparar-anonimizaciones` en simulación y `--ejecutar` si cuenta algo. 2) Si `Anonimizaciones registradas > 0`: truncar al día `personas.updated_at` (SQL a mano, ver §4). 3) Agregar `implements DescribeComoSeBusca` al `BuscadorDePersonas` (deuda de contrato, no bloquea). | **No.** El paquete no trae migraciones nuevas. El repo SÍ tiene una migración propia (PR #153, `2026_12_05_090000_minimizar_evidencia_de_cedula_presencial`), que es del repo, no del paquete. |
| `control-acceso-graneros` | `^1.24` | v1.26.0 / v1.26.0 | **SÍ** | Nada. No usa el módulo de privacidad del paquete (0 imports de `Muni\Shared\Privacidad`). | `privacidad:reparar-anonimizaciones` (si el módulo está instalado y hay tabla `privacidad_bitacora`): en simulación y `--ejecutar` si cuenta algo. | **No.** |
| `rrhh-graneros` | `^1.24` | **v1.27.1** / v1.24.0 | **SÍ** | Nada que bloquee. Ojo: `develop` (v1.27.1) ≠ `main` (v1.24.0) — el trabajo va en `develop` y llega a `main` por el release. | `privacidad:reparar-anonimizaciones` en simulación y `--ejecutar` si cuenta algo. | **No.** |
| `ferias-api-graneros` | `^1.24` | v1.24.0 / v1.24.0 | **SÍ**, pero con un arreglo previo | **El `BuscadorDePersonas` NO define `comoSeBusca()`** y el repo usa `muni-ui` **v0.19.0**, que llama `->comoSeBusca()` a ciegas (`SolicitudResource.php:172`) → 500 al abrir el alta ARCOP. Ver §3.2. | 1) `privacidad:reparar-anonimizaciones` en simulación y `--ejecutar` si cuenta algo. 2) Como tiene `Persona::anonimizar()`, si `Anonimizaciones registradas > 0` truncar `personas.updated_at` al día. | **No.** |
| `dispositivos-graneros` | `^1.24` | v1.24.0 / v1.24.0 | **SÍ**, pero con un arreglo previo | **Mismo caso que `ferias-api-graneros`**: `BuscadorDePersonas` sin `comoSeBusca()` + `muni-ui` v0.19.0 que lo llama a ciegas. | 1) `privacidad:reparar-anonimizaciones` en simulación y `--ejecutar` si cuenta algo. 2) Truncar `personas.updated_at` al día si `Anonimizaciones registradas > 0`. | **No.** |
| `paginaweb-graneros` | `^1.24` | v1.27.1 / v1.27.1 | **SÍ** | Nada. Solo falta el parche 1.27.2 + 1.27.3. | `privacidad:reparar-anonimizaciones` en simulación y `--ejecutar` si cuenta algo. | **No.** |
| `web-graneros` | `^1.24` | v1.27.1 / v1.27.1 | **SÍ** | Nada. Solo falta el parche 1.27.2 + 1.27.3. | `privacidad:reparar-anonimizaciones` en simulación y `--ejecutar` si cuenta algo. | **No.** |
| `credenciales-graneros` | `^1.24` | v1.26.0 / v1.26.0 | **SÍ** | Nada. No usa `RegistroDeEvidencia` ni tiene `Persona::anonimizar()`. | `privacidad:reparar-anonimizaciones` en simulación y `--ejecutar` si cuenta algo. | **No.** |
| `feria-graneros` | `^1.24` | v1.26.0 / v1.26.0 | **SÍ** | Nada. Su `Persona::anonimizar()` deja el centinela `ANON-{id}`; no escribe RUN en la bitácora (`retencion.aplicada`/`supresion.aplicada` llevan `propagacion` = `['estado','motivo']` ya enmascarado). | 1) `privacidad:reparar-anonimizaciones` en simulación y `--ejecutar` si cuenta algo. 2) Truncar `personas.updated_at` al día si `Anonimizaciones registradas > 0`. | **No.** |
| `laravel-arcop-panel` | `^1.16` | **sin `composer.lock`** | **SÍ** | Nada. Es una librería, no una app: no tiene `personas`, no corre el comando. Sus 3 llamadas a `->registrar()` pasan solo ids y conteos. La `^1.16` ya admite 1.27.3. | Opcional: subir el piso a `^1.27.3` para no quedar por debajo. Publicar tag nuevo si se cambia `composer.json`. | **No.** (Su única migración propia, `2026_09_03_000000_add_solicitud_ref_a_privacidad_bitacora.php`, ya existe.) |

**Otros consumidores (fuera de la lista del encargo), verificados igual:**

| repo | `composer.json` | lock | Nota |
|---|---|---|---|
| `scaffold-laravel-filament-pwa` (plantilla) | `^1.27` | v1.27.0 | Plantilla del scaffold: conviene subir el lock a 1.27.3 para que los sistemas nuevos nazcan con el guardián. |
| `laravel-muni-ui` (paquete) | `^1.27` | sin lock | Su `^1.27` ya admite 1.27.3. |
| `laravel-muni-mfa` (paquete) | `^1.23` | sin lock | No depende de la bitácora; no necesita nada. |

> **Nota sobre "los once sistemas":** el CHANGELOG del paquete dice "los 11 sistemas municipales". Hoy hay **14 apps**
> que lo instalan como dependencia (las de la tabla 2.2 + las 5 de 2.1) **+ `laravel-arcop-panel`** (librería) **+
> `scaffold-laravel-filament-pwa`** (plantilla) = 16 consumidores en `~/Dev/muni`. El número del CHANGELOG quedó viejo.

---

## 3. El requisito de orden: ¿alguien escribe un RUN en la bitácora?

### 3.1 El veredicto

**El requisito de orden ya está cumplido en TODOS los repos pendientes.** Los dos sistemas que tenían el flujo
peligroso —`seguridad-graneros` (PR #396) y `atencionvecino` (PR #198)— ya lo corrigieron **y** ya subieron a 1.27.3.
Ningún repo pendiente escribe hoy un RUN en la bitácora.

Cómo se verificó (sobre `origin/develop` de cada repo, no sobre el disco):

1. **Ninguna implementación local de `RegistroDeEvidencia`.** `grep -rn "implements RegistroDeEvidencia"` sobre los
   10 repos pendientes: **0 resultados**. Todos resuelven al binding del paquete
   (`MuniSharedServiceProvider` → `BitacoraEnBaseDeDatos`), o sea que el guardián **sí** los alcanzaría si escribieran
   un RUN.
2. **Todas las llamadas a `->registrar()` que llegan a la bitácora del paquete** (en todo `app/`, `src/`, `routes/`,
   `database/`):

| repo | archivo:línea | `$datos` que pasa | ¿RUN? |
|---|---|---|---|
| `discapacidad-graneros` | `app/Privacidad/MinimizadorDeEvidenciaDeCedula.php:66` | `['solicitudes' => int, 'motivo' => texto, 'autorizado_por' => texto]` | **No** |
| `laravel-arcop-panel` | `src/Http/Controllers/ExpedienteController.php:49` | `['solicitud_id' => id]` | **No** |
| `laravel-arcop-panel` | `src/Http/Controllers/RecepcionController.php:86` | `['termino_largo' => int, 'resultados' => int]` | **No** (por diseño: al bitácora va el LARGO del término, nunca el término) |
| `laravel-arcop-panel` | `src/Http/Controllers/RecepcionController.php:111` | `[]` (el titular va en el morph) | **No** |

   Indirectas, dentro del paquete, con payload que el repo controla: `solicitud.registrada` y `solicitud.{estado}`
   (`['solicitud_id','tipo']`), `datos.exportados` (`['solicitud_id','tipo','campos'=>NOMBRES de campo]`),
   `rectificacion.aplicada` (nombres de campo, y el documento no es rectificable),
   `retencion.aplicada`/`supresion.aplicada` (`propagacion` = `['estado','motivo']`, motivo ya enmascarado).
   **En ninguno hay un RUN.**
3. **El flujo de acreditación con el número de documento**: `grep -rn "edad_acreditada|AcreditarEdad|acreditar_edad"`
   sobre los 10 repos pendientes → **0 resultados**. Solo existe en `seguridad-graneros`
   (`app/Filament/Pages/AcreditarEdadArcop.php`, que tras el arreglo registra `tipo_documento` y `corrige_una_acreditada`)
   y en `atencionvecino` (`AcreditarEdadController.php`, que registra `tipo_documento`).
4. **La evidencia con `run_hash` no llega a la bitácora**: `Solicitudes::registrar()` (paquete,
   `src/Privacidad/Solicitudes.php:104-118`) escribe la evidencia del verificador en
   `privacidad_solicitudes.verificacion_identidad` (columna **cifrada** con `CifradoCast`), y a la bitácora solo
   `['solicitud_id','tipo']`. Por eso el arreglo de PR #153 en discapacidad (que saca `run_hash` de esa evidencia)
   y el de PR #396 en seguridad son la precondición, aunque no toquen la bitácora: dejan la evidencia sin clave de
   cédula.

**Conclusión operativa: no hay ningún repo pendiente bloqueado por el requisito de orden.**

### 3.2 Hallazgo lateral que sí hay que arreglar (no bloquea la subida)

`ferias-api-graneros` y `dispositivos-graneros` tienen `app/Privacidad/BuscadorDePersonas.php` que implementa
`Muni\Shared\Privacidad\Contratos\BuscaTitulares` **sin método `comoSeBusca()`**, y ambos usan
`laravel-muni-ui` **v0.19.0**, cuyo `SolicitudResource::form()` hace
`->helperText(self::plugin()->buscador()->comoSeBusca())` **sin `instanceof`** (`src/Filament/Privacidad/SolicitudResource.php:172`).
Con `muni-ui` 0.19.0/0.22.x eso es una **llamada a un método inexistente → 500 al abrir el alta ARCOP**.
Es un defecto **preexistente**, no lo causa la subida del paquete, pero la subida es la buena oportunidad para
cerrarlo: `muni-ui` **≥ 0.23.1** hace el método opcional (`instanceof DescribeComoSeBusca` y, si no, un texto por
defecto) y **≥ 0.24.0** avisa que la transición por reflexión se retira en 0.25.0.

Alternativa mínima sin tocar `muni-ui`: agregar `public function comoSeBusca(): string` a los dos buscadores.

### 3.3 El `BuscadorDePersonas` y `DescribeComoSeBusca` (1.27.0)

| repo | buscador | `comoSeBusca()` | `implements DescribeComoSeBusca` |
|---|---|---|---|
| `discapacidad-graneros` | `app/Privacidad/BuscadorDePersonas.php:20` implementa el **alias deprecado** `Muni\Ui\Filament\Privacidad\Contratos\BuscaTitulares` | **Sí** (línea 61) | **No** → deuda de contrato |
| `ferias-api-graneros` | `app/Privacidad/BuscadorDePersonas.php:25` (contrato del paquete) | **No** | No |
| `dispositivos-graneros` | `app/Privacidad/BuscadorDePersonas.php:25` (contrato del paquete) | **No** | No |
| `control-acceso`, `rrhh`, `paginaweb`, `credenciales`, `feria`, `web` | sin `BuscadorDePersonas` | — | — |
| `laravel-arcop-panel` | sin buscador (el adoptante lo pone); el fixture de test tampoco lo tiene | — | — |

**Impacto de no tocarlo hoy: ninguno.** `muni-ui` 0.22.2 lo llama sin `instanceof` (funciona), y 0.23.1+/0.24.0 caen
al fallback por reflexión (`method_exists` + `ReflectionMethod::isPublic()`) y usan el texto igual. Pero el CHANGELOG
de 1.27.0 lo pide como primer adoptante, y `muni-ui` 0.25.0 va a retirar la transición.

---

## 4. Plan de `discapacidad-graneros`

### 4.1 Estado

- `origin/develop` = `0e96a72` (merge PR #153, 2026-12-05) — **ya incluye el arreglo de la cédula**.
- `origin/main` = `f620588` (merge PR #154, 2026-12-05) — incluye `0e96a72`.
- Rama `bugfix/claude-shared-1273-20261204` = `678088b` sobre `7879ca2` sobre **`1d5b5db`** ← **anterior al arreglo**.
- PR **#152** ("Subir laravel-muni-shared a 1.27.3"), `OPEN`, base `develop`, `MERGEABLE`, creada 2026-12-04.

Commits de la rama (2): `7879ca2` (composer.json + composer.lock) y `678088b` (CLAUDE.md).

**El rebase no va a tener conflictos.** Verificado: `develop` entre el merge-base (`1d5b5db`) y `0e96a72` solo trae
`3476d17` (PR #153), que toca `CHANGELOG.md`, `app/Privacidad/*`, `app/Console/Commands/*`,
`database/migrations/*` y `tests/*` — **cero solapamiento** con `CLAUDE.md`, `composer.json`, `composer.lock`.
Además `3476d17` **no toca** `composer.json` ni `composer.lock`, así que el `content-hash` del lock de la rama
sigue siendo válido.

### 4.2 Comandos literales

```bash
# 0. Entrar al repo y ver el estado antes de tocar nada
cd ~/Dev/muni/discapacidad-graneros
git fetch origin
git status -sb
git log --oneline -3 origin/develop
git log --oneline -3 origin/bugfix/claude-shared-1273-20261204

# 1. Publicar la rama si no está local (el checkout local está atrasado)
git checkout -b bugfix/claude-shared-1273-20261204 origin/bugfix/claude-shared-1273-20261204

# 2. Rebasar sobre el develop que ya trae el arreglo (PR #153 / 0e96a72)
git rebase origin/develop

# 2-bis. Si por lo que sea hubiera conflicto en composer.lock, se resuelve así
#        (el lock correcto es el de la rama: shared v1.27.3 + content-hash nuevo):
#   git checkout --theirs composer.lock
#   git add composer.lock
#   git rebase --continue

# 3. Verificar que el rebase quedó bien y que NO se perdió el arreglo
git log --oneline -5
git show origin/develop:app/Privacidad/VerificacionPresencialCedula.php | grep -n "coincide_con_documento_registrado"
#   tiene que aparecer: NO puede quedar 'run_hash'
git diff origin/develop...HEAD --stat
#   tiene que dar SOLO: CLAUDE.md, composer.json, composer.lock

# 4. Verificar la versión effective antes de commitear/pushear
git show HEAD:composer.json | grep laravel-muni-shared
#   -> "muni-graneros/laravel-muni-shared": "^1.27.3"
git show HEAD:composer.lock | grep -A2 '"name": "muni-graneros/laravel-muni-shared"' | head -3
#   -> "version": "v1.27.3"  /  "reference": "74015fca8046e44b7b98382aa74bef1d9560f146"

# 5. Verificación local (suite y estáticos) antes de publicar
composer validate --strict
composer install --no-interaction
php artisan about
./vendor/bin/pest --filter="Privacidad"     # o la suite completa
./vendor/bin/phpstan analyse --memory-limit=1G

# 6. Publicar la rama (rebase ≠ push: la PR #152 tiene que ver el commit nuevo)
git push --force-with-lease origin bugfix/claude-shared-1273-20261204
```

> `git push --force-with-lease`, nunca `git push --force` a secas: la rama es de la PR #152 y hay otra sesión
> (§ `~/Dev/CLAUDE.md`, mecanismo `sesion`).

### 4.3 Qué revisar después de la subida

**a) El `BuscadorDePersonas` y `DescribeComoSeBusca` (deuda de 1.27.0).**
`app/Privacidad/BuscadorDePersonas.php:20` declara `class BuscadorDePersonas implements BuscaTitulares` con el
**alias deprecado** `Muni\Ui\Filament\Privacidad\Contratos\BuscaTitulares`, y define `comoSeBusca()` (línea 61) pero
**no** implementa `Muni\Shared\Privacidad\Contratos\DescribeComoSeBusca`. Lo que hay que hacer:

```php
use Muni\Shared\Privacidad\Contratos\DescribeComoSeBusca;
// ...
class BuscadorDePersonas implements BuscaTitulares, DescribeComoSeBusca
```

y, de paso, migrar del alias deprecado al contrato del paquete
(`Muni\Shared\Privacidad\Contratos\BuscaTitulares`), que es el que extiende el alias.
**No bloquea la subida**: con `muni-ui` 0.22.2 (el que tiene hoy) el texto se usa igual, y con 0.23.1+/0.24.0 cae al
fallback por reflexión. Pero el `muni-ui` 0.25.0 va a retirar la transición, así que conviene cerrarlo antes.

**b) El paso obligatorio `privacidad:reparar-anonimizaciones` (1.27.1/1.27.2).**
Con la app nueva arriba, **primero en simulación**:

```bash
php artisan privacidad:reparar-anonimizaciones
```

Salida esperada (solo conteos, sin ids ni valores):

```
Evidencias con referencia filtrada: N
Filas que salen de su grupo: N
Marcas de tiempo a truncar al día: N
Anonimizaciones registradas: N
```

- Si los tres primeros son **0**: no hay nada que reparar.
- Si alguno es **> 0**: correr con `--ejecutar` (toma un candado `privacidad:reparar-anonimizaciones`, es idempotente,
  y **no** correr en paralelo con otra cosa que quite el trigger de inmutabilidad):

```bash
php artisan privacidad:reparar-anonimizaciones --ejecutar
```

- Si `Anonimizaciones registradas > 0`: **el paquete no toca `personas.updated_at`** (vive en el esquema del
  consumidor). Hay que truncarlo al día a mano, con el piso del mismo `Bitacora::alDiaConPiso`:

```sql
UPDATE personas
   SET updated_at = GREATEST(TIMESTAMP(DATE(updated_at)), COALESCE(created_at, TIMESTAMP(DATE(updated_at))))
 WHERE nro_documento LIKE 'ANON-%'
   AND updated_at IS NOT NULL;
```

El criterio `ANON-%` es el centinela que escribe `Persona::anonimizar()`
(`app/Models/Persona.php:537-569`), no un ejemplo. Es idempotente. **Hacer un `mysqldump` de `personas` antes**: el
respaldo de `imagen.yml` es del despliegue, y este `UPDATE` es posterior. Anotar en el acta cuántas filas cambió,
**sin ids**.

> En `discapacidad-graneros` **hoy no existe** ningún código que trunque `personas.updated_at` al día (grep
> `startOfDay|trunc|alDia` en `app/` y `database/`: nada). O sea, ese paso está pendiente de hacer.

**c) La premisa de la PR #152 quedó desactualizada.** El cuerpo dice *"este repo no usa la bitácora de shared (sin
llamadas en app/ ni src/), así que no cambia ningún payload"*. Eso era cierto el 2026-12-04, pero la PR #153
(mergeada el 2026-12-05) **añadió** `app/Privacidad/MinimizadorDeEvidenciaDeCedula.php`, que es la única llamada a
`RegistroDeEvidencia::registrar()` del repo. **La conclusión sigue valiendo** (el payload es
`['solicitudes' => int, 'motivo' => ..., 'autorizado_por' => ...]`, sin RUN), pero hay que reescribir la justificación
y **agregar el paso de `privacidad:reparar-anonimizaciones`** y el truncado de `personas.updated_at`, que el cuerpo
de la PR no menciona y el CHANGELOG del repo sí exige.

**d) Lo que hay que verificar en la suite.** Los tests de privacidad de discapacidad ya cubren el `run_hash`
(`VerificacionPresencialCedulaTest`, `ComprobacionDeEvidenciaDeCedulaTest`, `MinimizarEvidenciaDeCedulaTest`). Con
1.27.3 conviene añadir, siguiendo el patrón de `atencionvecino` (PR #201, commit `94c2337`), **dos tests**:
- que lo que la acreditación registra **pasa el guardián** (`DetectorDeRun::contiene($datos) === false`), y
- que **el guardián está activo** (`class_exists(RunEnLaBitacora::class)` + esperar la excepción al registrar un
  `'documento' => '12.345.678-5'`).
  En discapacidad el flujo equivalente es `VerificacionPresencialCedula` → `Solicitudes::registrar()` → evidencia en
  `privacidad_solicitudes.verificacion_identidad`.

**e) `composer audit` y el `conflict` de Filament.** El paquete declara
`"conflict": {"filament/filament": ">=5.0 <5.10.1"}`. `discapacidad-graneros` tiene `filament/filament v5.12.3`
(lock): **no bloquea**. Todos los repos revisados tienen Filament ≥ 5.12.1. Laravel 13.44/13.45 en todos: el paquete
1.27.3 admite `^11.0|^12.0|^13.0`. `php: ^8.3`: sin problema.

---

## 5. Impacto de la subida en los once (y ahora dieciséis) consumidores

### 5.1 ¿Alguien depende del comportamiento viejo?

**a) La hora exacta de `resuelta_en` / `updated_at` / `levantado_en` / `revocado_en` / `entregado_en`: NO.**
Auditoría sobre los 10 repos pendientes (grep de las cinco columnas en `app/`, `src/`, `database/`, `tests/`):
- `laravel-arcop-panel/resources/views/solicitudes/show.blade.php:41-42` → `resuelta_en->format('d-m-Y')`:
  **día**, no hora. Truncar al día no cambia nada.
- `discapacidad-graneros/app/Privacidad/CeseDeTratamiento.php:183` y `app/Models/Persona.php:289` →
  `whereNull('levantado_en')`: solo nulo/no nulo.
- `recibida_en` y `ocurrido_en` **no** están en `MARCAS_FINAS` (`created_at` y `ocurrido_en` nunca se truncan:
  `ocurrido_en` la protege el trigger) → intactos. `LineaDeTiempo` del arcop-panel ordena por `ocurrido_en` + `id`:
  sin efecto.
- Tests que comparan `resuelta_en` (`discapacidad-graneros/tests/.../SolicitudResolucionTest.php:161,171,174`):
  comparan el sello **antes y después** de la misma operación, sobre filas que no pasan por anonimización.
  Truncar ambos valores al mismo día los haría idénticos, nunca distintos → **el test sigue verde**.
- No hay ningún `where('resuelta_en', ...)`, `orderBy('resuelta_en', ...)` ni `between` sobre esas cinco columnas en
  ningún repo pendiente.

**b) La única dependencia real: `personas.updated_at` y el write-through al maestro.** — **CUIDADO, este es el
impacto de verdad.**

El write-through compara minuto a minuto:

```php
// src/Persona/WriteThrough/VerificarSincronizacion.php:95-96  y  Resincronizar.php:55-56
$q->whereNull('sincronizado_maestro_at')
  ->orWhereColumn('updated_at', '>', 'sincronizado_maestro_at');
```

`Persona::anonimizar()` hace `->save()`, así que `personas.updated_at` queda con la **hora exacta** de la
anonimización. El paquete 1.27.1 pide truncarla al día (deja el día, que es el hecho auditable, y saca la hora, que
es lo que correlaciona con la persona). **Consecuencia**: con `updated_at` a medianoche, `updated_at >
sincronizado_maestro_at` da **falso** el mismo día de la sincronización → la persona anonimizada **deja de aparecer
como "cambió localmente después de la última sync"**.

Es un cambio de comportamiento deliberado y correcto para una persona anonimizada (ya no hay nada que sincronizar
contra el maestro), pero **no es neutro** para el comando `personas:verificar-sincronizacion` ni para
`personas:resincronizar`, que se disparan desde
`app/Console/Commands/VerificarSincronizacionPersonas.php` (margen `--minutos=15`) y
`app/Console/Commands/ResincronizarPersonas.php`. Hay que decirlo en el runbook de cada sistema que anonimice
personas, no aplicarlo a ciegas.

**Sistemas con `Persona::anonimizar()`** (o sea, los que necesitan el truncado manual de `personas.updated_at`):
`discapacidad-graneros` (`ANON-{id}`), `feria-graneros`, `dispositivos-graneros`, `ferias-api-graneros`.
Los demás (`control-acceso`, `rrhh`, `paginaweb`, `credenciales`, `web`, `arcop-panel`) **no anonimizan personas**:
no tienen `anonimizar()` ni columna `ANON-`, y por lo tanto no tienen nada que truncar.

**c) Lo que NO cambia** (para que nadie lo busque): `BuscaTitulares` sigue sin exigir `comoSeBusca()`; el payload de
`solicitud.registrada` / `solicitud.{estado}` / `datos.exportados` / `rectificacion.aplicada` /
`retencion.aplicada` / `supresion.aplicada` no cambia; `created_at` y `ocurrido_en` no se truncan; la plantilla de
correo institucional (1.24.0) no se toca; el `conflict` de Filament no se toca (todos están ≥ 5.12.1).

**d) `privacidad:reparar-anonimizaciones` es un comando NUEVO** en estos sistemas (aparece en 1.27.1; verificado en
los tags: 1.24.0 NO, 1.26.0 NO, 1.27.0 NO, 1.27.1 SÍ). Hasta ahora no existía, así que no hay ningún parser que
dependa de su salida. Los sistemas que ya lo tienen (los de la tabla 2.1) son la referencia del formato de salida.

### 5.2 Impacto por repo, resumido

| repo | ¿guardián `RunEnLaBitacora` lo alcanza? | ¿Truncar `personas.updated_at`? | ¿Toca la hora exacta de algo? | Otros efectos de 1.27.x |
|---|---|---|---|---|
| `discapacidad-graneros` | Sí, pero la única llamada (`MinimizadorDeEvidenciaDeCedula`) no lleva RUN | **Sí** (tiene `anonimizar()`) | No | `BuscadorDePersonas` sin `implements DescribeComoSeBusca`; PR #152 a rebasar |
| `control-acceso-graneros` | No lo usa | No | No | — |
| `rrhh-graneros` | No lo usa | No | No | `develop` (1.27.1) ≠ `main` (1.24.0) |
| `ferias-api-graneros` | Sí, pero no hay `->registrar()` con RUN | **Sí** | No | `BuscadorDePersonas` **sin `comoSeBusca()`** + `muni-ui` 0.19.0 → 500 preexistente en el alta ARCOP |
| `dispositivos-graneros` | Ídem | **Sí** | No | Ídem |
| `paginaweb-graneros` | No lo usa | No | No | — |
| `web-graneros` | No lo usa | No | No | — |
| `credenciales-graneros` | No lo usa | No | No | Publica `config/privacidad.php` propia (extensión con `App\Support\VariableDeEntorno`) → no queda stale |
| `feria-graneros` | Sí (supresión/retención), sin RUN | **Sí** | No | — |
| `laravel-arcop-panel` | Sí, 3 llamadas sin RUN | No (no tiene `personas`) | No (`resuelta_en` se formatea por día) | Sin `composer.lock` |
| `scaffold-laravel-filament-pwa` | — | — | — | Plantilla: subir el lock a 1.27.3 para que los sistemas nuevos nazcan con el guardián |

---

## 6. Orden de ejecución sugerido

1. **`discapacidad-graneros`** — rebasar `bugfix/claude-shared-1273-20261204`, actualizar el cuerpo de la PR #152,
   agregar el test del guardián. Es el que ya tiene PR abierta y el que tiene el arreglo de la cédula.
2. **`ferias-api-graneros` y `dispositivos-graneros`** — agregar `comoSeBusca()` al `BuscadorDePersonas` (o subir
   `muni-ui` a ≥ 0.23.1) **antes** de subir el paquete; después subir a 1.27.3 y truncar `personas.updated_at` si
   cuenta algo.
3. **`paginaweb-graneros` y `web-graneros`** — parche 1.27.1 → 1.27.3, de una.
4. **`rrhh-graneros`** — parche sobre `develop` (ya está en 1.27.1), sin tocar `main` hasta el release.
5. **`control-acceso-graneros`, `credenciales-graneros`, `feria-graneros`** — tramo 1.26.0 → 1.27.3.
6. **`ferias-api-graneros`, `dispositivos-graneros`** — tramo 1.24.0 → 1.27.3 (con el paso 2 antes).
7. **`laravel-arcop-panel`** — subir el piso a `^1.27.3` y publicar el tag.
8. **`scaffold-laravel-filament-pwa`** — lock a 1.27.3.
9. **En todos los que anonimizan personas**, después de subir y de correr `privacidad:reparar-anonimizaciones`:
   truncar `personas.updated_at` al día, con respaldo previo y anotando el número de filas en el acta.

---

## 7. Lo que NO verificado

- **No se ejecutó `composer update` en ningún repo**: las versiones de `composer.lock` son las que están hoy en los
  remotos. Los `content-hash` de los locks resultantes no están calculados.
- **No se corrió la suite de ningún repo** contra 1.27.3. La declaración "el rebase no tiene conflictos" es
  geométrica (archivos tocados por cada lado, verificados con `git diff --name-only`), no el resultado de un rebase
  ejecutado.
- **No se probó en producción** el `privacidad:reparar-anonimizaciones` ni el `UPDATE` de `personas.updated_at`: los
  conteos reales (`Anonimizaciones registradas`, filas, marcas) **no son conocidos**; hay que sacarlos en cada sistema
  con la app nueva arriba.
- **Los checkouts locales de `~/Dev/muni/*` están atrasados** y varios tienen cambios sin commitear
  (`laravel-muni-shared` además tiene `.githooks/strix-guard.sha256` modificado y `develop` 70 commits atrás). Todo
  lo de este informe se leyó de los remotos.
- **NO VERIFICADO**: si `seguridad-graneros-mfa` y `licencias-graneros` (ya en 1.27.3) corrieron o no el
  `privacidad:reparar-anonimizaciones` y el truncado de `personas.updated_at` en su producción. `seguridad-graneros`
  sí tiene el paso en `docs/DESPLIEGUE.md` (bloque "Paso puntual: reparación de anonimizaciones y residuo histórico
  (1.27.1 → 1.27.3)"), pero `seguridad-graneros-mfa` comparte ese `main`… **eso no está verificado**.
- **NO VERIFICADO**: el estado de despliegue real (producción) de cada repo. El informe usa las ramas
  `origin/develop` / `origin/main`, que no son lo mismo que "está desplegado".
- **NO VERIFICADO**: si `dispositivos-graneros` y `ferias-api-graneros` tienen de verdad el 500 en el alta ARCOP. El
  análisis es estático (muni-ui 0.19.0 llama `->comoSeBusca()` sin `instanceof` y el buscador no lo define); no se
  abrió la pantalla.
