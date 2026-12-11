# Contagio del RUN en los sistemas municipales — barrido del 5 de diciembre de 2026

**Alcance:** los 14 repos municipales en `/home/cesar/Dev/muni/`.
**Modo:** solo lectura. No se cambió nada en ningún repo.
**Fecha:** 2026-12-05.

---

## 1. Veredicto

**Ningún sistema municipal tiene hoy el defecto buscado abierto.** Las cuatro apariciones
que existieron se corrigieron entre el 30 de noviembre y el 5 de diciembre, y las cuatro
correcciones están en `main`, es decir, en el código que se despliega.

Lo que sí queda abierto no es el defecto repetido, sino **dos huecos de cobertura**:

1. `atencionvecino` corrigió la fuga pero **no tiene el comando que mide el residuo
   histórico** que dejó: hoy nadie puede saber cuántos RUN quedaron en su bitácora.
2. **Once de los catorce repos todavía no instalan `laravel-muni-shared` 1.27.3**, que es
   el paquete que trae el guardián que rechaza un RUN al escribir en la bitácora. Esos
   sistemas no tienen hoy una fuga, pero **no tienen el candado** que la impediría mañana.

Y una pregunta de fondo que la auditoría deja planteada, no resuelta:
**¿deberían `personas.nro_documento` y `persons.rut` ir cifradas en reposo?** La respuesta
corta es que no, y el §7 explica por qué — pero con dos matices que sí hay que mirar.

---

## 2. El defecto y dónde vive

El defecto no estaba en los sistemas: estaba en **cómo un dato terminaba en
`privacidad_bitacora`** y en **`privacidad_solicitudes.verificacion_identidad`**.

Las dos tablas son del paquete compartido `muni-graneros/laravel-muni-shared`
(`laravel-muni-shared/src/Privacidad/`):

| Tabla | Columna | Cifrada en reposo | Corregible después |
|---|---|---|---|
| `privacidad_bitacora` | `datos` (JSON) | **NO** — cast `'datos' => 'array'` en `Modelos/EntradaBitacora.php` | **NO** — trigger de `InmutabilidadEnBaseDeDatos` congela `sistema`, `evento`, `datos`, `ocurrido_en`; el modelo además lanza `BitacoraInmutable` en `updating`/`deleting` |
| `privacidad_solicitudes` | `verificacion_identidad` (JSON) | **SÍ** — cast `'verificacion_identidad' => CifradoCast::class.':array'` en `Modelos/Solicitud.php` | Sí (no está bajo trigger) |

La asimetría es la clave del análisis:

- Un **RUN en claro** en `privacidad_bitacora.datos` es **(a) fuga**: dato personal
  identificable, guardado sin cifrar, en una tabla que por diseño no se puede corregir.
  El `docblock` de `EntradaBitacora` lo dice: *"quien tiene DELETE sobre esta tabla no
  solo puede borrar evidencia, puede REESCRIBIRLA en su lugar con un `REPLACE INTO` de la
  misma `id`"*. Es decir: la inmutabilidad la sostienen el trigger **más los permisos del
  motor**, no el trigger solo.
- Un **sha256 sin sal del RUN** en `privacidad_solicitudes.verificacion_identidad` es
  **(c) hash reversible**: la columna está cifrada, pero con ~30 millones de RUN posibles
  el hash se revierte por fuerza bruta en minutos. Cifrado y reversible a la vez: era el
  RUN con otro nombre.

### El guardián que corta el problema de raíz

`laravel-muni-shared` **1.27.3** (2026-12-04) agrega el candado:

- `src/Privacidad/DetectorDeRun.php` — detecta un RUN en `array` (patrón de valor
  `/(?<![\d.])(\d{1,2}\.\d{3}\.\d{3}-[\dkK]|\d{7,8}-[\dkK])(?!\d)/` y claves `run`, `rut`,
  `run_hash`, `numero_documento`, `cedula`) y lo enmascara como `[RUN]`.
- `src/Privacidad/RunEnLaBitacora.php` — la excepción.
- `src/Privacidad/BitacoraEnBaseDeDatos::registrar()` — **el único punto de escritura** de
  la bitácora; ahora lanza `RunEnLaBitacora` **antes de crear la fila**.

Verificado: `BitacoraEnBaseDeDatos` es la **única** implementación de
`Muni\Shared\Privacidad\Contratos\RegistroDeEvidencia` en todo el paquete
(`grep "implements RegistroDeEvidencia"` → 1 resultado), y es la que el
`MuniSharedServiceProvider` enlaza. No hay una segunda puerta.

---

## 3. Tarea 4: ¿el paquete compartido escribe algún número de documento en la bitácora?

**Veredicto: el CHANGELOG se sostiene. Verificado punto por punto.**

Se revisaron todos los `->registrar(...)` del paquete en el commit `e497074`
(1.27.3 + el parche del 5-dic). Los 16 puntos de escritura y lo que llevan:

| Archivo:línea | Evento | Contenido de `datos` | ¿RUN? |
|---|---|---|---|
| `Solicitudes.php:115` | `solicitud.registrada` | `solicitud_id`, `tipo` | no |
| `Solicitudes.php:182` | `solicitud.{estado}` | `solicitud_id`, `tipo` | no |
| `Bloqueos.php:106` | `bloqueo.aplicado` | `finalidad` (código), `solicitud_id` | no |
| `Bloqueos.php:204` | `bloqueo.levantado` | `bloqueo_id`, `solicitud_id`, `bloqueos` | no |
| `Bloqueos.php:235` | `bloqueo.levantado` | `solicitud_id`, `bloqueos` | no |
| `Bloqueos.php:299` | `bloqueo.definitivo` | `solicitud_id`, `bloqueos` | no |
| `Consentimientos.php:115` | `consentimiento.otorgado` | `finalidad` (código), `medio` | no |
| `Consentimientos.php:138` | `consentimiento.revocado` | `finalidad` (código) | no |
| `Informaciones.php:74` | `informacion.entregada` | `codigo`, `version` | no |
| `ExportacionDeDatos.php:60` | `datos.exportados` | `solicitud_id`, `tipo`, `campos` (`array_keys`, **nombres de campo**) | no |
| `Rectificaciones.php:119` | `rectificacion.aplicada` | `solicitud_id`, `campos` (`array_keys`), `propagacion` | no¹ |
| `Rectificaciones.php:152` | `rectificacion.fallida` | `solicitud_id`, `campos`, `causa` (`$e::class`), `rechazada_por_maestro` | no |
| `AplicarRetencion.php:262` | `retencion.constancia` | `corrida`, conteos, `finalidades` (códigos), `completa` | no |
| `AplicarRetencion.php:383` | `retencion.aplicada` | `finalidades`, `propagacion` | no¹ |
| `Brechas.php:50` | `brecha.registrada` | `brecha_id` | no |
| `Brechas.php:98` | `brecha.notificada_agencia` | `brecha_id` | no |
| `RepararAnonimizacionesCommand.php:399` | `privacidad.anonimizaciones_reparadas` | `filas_desagrupadas`, `marcas_truncadas` | no |
| `Bitacora.php:469` | `bitacora.desvinculada` | `[]` | no |

¹ El `propagacion` lleva `['estado' => …, 'motivo' => …]`. El motivo lo redacta el adoptante
y **el texto crudo podría traer un RUN** ("RUT 12.345.678-5 no existe"). Ese fue un vector
real, y está cerrado: commit `901a4d7` (1.27.3) aplica `DetectorDeRun::enmascarar($motivo)`
en `ResultadoDePropagacion::paraEvidencia()` antes de que llegue a la bitácora.

**Lo que el paquete NO hace** (y por tanto depende del adoptante):

- `Solicitudes::registrar()` escribe `verificacion_identidad.evidencia` **verbatim**, con
  lo que el adoptante le pasó en `ResultadoVerificacion`. El paquete no lo filtra.
- `Solicitudes::registrar()` escribe `detalle` (prosa dictada por el ciudadano, que puede
  traer un RUN) → `privacidad_solicitudes.detalle`, **cifrado con `CifradoCast`** y en tabla
  correctable. Correcto por definición.

---

## 4. Cuadro por sistema

Leyenda:
**A** = ¿tiene el módulo de privacidad del paquete (bitácora / solicitudes)?
**B** = ¿persiste un número de documento en una tabla **no corregible**?
**C** = ¿genera un sha256 **sin sal** de un RUN?
**D** = ¿el RUN de la persona va cifrado en reposo?

| # | Sistema | A | B | C | D | Veredicto |
|---|---|---|---|---|---|---|
| 1 | **seguridad-graneros** (= `seguridad-graneros-mfa`, mismo repo) | Sí | **Hubo** (corregido) | **Hubo** (corregido) | `personas.nro_documento` en claro (documentado y necesario) | **Corregido, en producción** |
| 2 | **discapacidad-graneros** | Sí | No | **Hubo** (corregido 5-dic) | `personas.nro_documento` en claro | **Corregido, en producción** |
| 3 | **atencionvecino** | Sí | **Hubo** (corregido 4-dic) | No (nunca lo tuvo) | `vecinos.rut` en claro (PK) | **Corregido, en producción** |
| 4 | **inventario-graneros** | Sí | No | No | `personas.nro_documento` en claro | **Siempre correcto** |
| 5 | **licencias-graneros** | Módulo **propio**, sin bitácora compartida | No | No | `users.rut` en claro | **Correcto** |
| 6 | **laravel-muni-ui** (paquete) | Panel, no escribe | No | No (su fixture de test usa `padron_hash`, pero es un fixture) | n/a | **Correcto** |
| 7 | **laravel-arcop-panel** (paquete) | Panel, no escribe | No | No | n/a | **Correcto** |
| 8 | **ferias-api-graneros** | No | No | No (el `rut_hash` es **HMAC** con `APP_KEY`) | `personas.nro_documento` en claro | **Correcto** |
| 9 | **paginaweb-graneros** (= `web-graneros`, mismo repo) | No | No | No | `personas.nro_documento` en claro | **Correcto** |
| 10 | **dispositivos-graneros** | No | No | No | `personas.nro_documento` en claro | **Correcto** |
| 11 | **control-acceso-graneros** | No (config propia, sin bitácora) | No | No | `persons.rut` y `device_users.rut` **en claro** | **Correcto con matices (§7)** |
| 12 | **rrhh-graneros** | No | No | No | `personas.nro_documento` en claro | **Correcto** |
| 13 | **plataforma-graneros** | No | No | No | n/a | **Correcto** |
| 14 | **secretos-graneros** | No | No | No | n/a | **Correcto** |

### Qué sostiene el veredicto, sistema por sistema

**1–4. Los que tienen el módulo de privacidad.** Solo cuatro sistemas usan
`VerificadorIdentidad` (grep sobre `origin/develop` de los 44 repos de `~/Dev/muni`):
`seguridad-graneros`, `discapacidad-graneros`, `atencionvecino`, `inventario-graneros`.
Solo tres escriben en la bitácora directamente (`app(RegistroDeEvidencia::class)->registrar(...)`):
`seguridad-graneros` (`AcreditarEdadArcop.php`), `atencionvecino` (`AcreditarEdadController.php`)
y —solo con conteos— el `MinimizadorDeEvidenciaDeCedula` de `seguridad-graneros` y
`discapacidad-graneros`. Ningún adoptante llama a `Bitacora::registrarConstancia()` ni usa
la clase `Bitacora` del paquete: **la superficie de escritura en la bitácora del ecosistema
es de tres llamadas, y las tres están revisadas**.

**5–7. `licencias-graneros` y los dos paquetes.** `licencias-graneros` tiene un módulo de
privacidad **propio** (`app/Privacidad/`) que duplica `ResultadoDePropagacion` en vez de
adoptar el del paquete. **No** escribe en `privacidad_bitacora` ni tiene
`privacidad_solicitudes`. Su motivo de supresión vive en `users.supresion_maestro_motivo`
(columna `string(500)` **sin cifrar**, migración
`2026_08_18_120000_add_supresion_maestro_to_users_table.php`): el contenido es siempre de
sistema ("El maestro de personas no está configurado en este ambiente"), la tabla **no** es
append-only y el flujo de `anonimizar()` la puede limpiar. Correcto, aunque con la nota de
que la columna está en claro y el motivo llega al log.

`laravel-arcop-panel` (`RecepcionController.php:161`) y `laravel-muni-ui`
(`SolicitudResource/Pages/CreateSolicitud.php:73`) **no persisten la credencial**: la pasan
al verificador del adoptante y no la guardan en ningún lado. El `detalle` del ciudadano va a
`privacidad_solicitudes.detalle` (cifrado).

**8. `ferias-api-graneros`.** El `rut_hash` que aparece en el `activity_log`
(`ContactoPorRutController.php:128`) **no es un sha256 sin sal**: es
`substr(hash_hmac('sha256', $rutId, config('app.key')), 0, 16)` — `IndiceRut::clave()`
(`app/Ferias/IndiceRut.php`), con HMAC y llave de aplicación, y con una guarda explícita
que **lanza** si falta la llave ("falta la llave de la aplicación para el índice de RUT").
Sin la llave no se puede revertir. Es el patrón correcto.

**9–14.** Los seis sistemas sin módulo de privacidad **no tienen** `privacidad_bitacora` ni
`privacidad_solicitudes` (verificado por grep sobre `config/`, `app/` y `database/` de cada
repo). Su RUN vive solo en el registro de personas (`personas.nro_documento`,
`persons.rut`, `vecinos.rut`, `users.rut`), tablas que **no** son append-only y que tienen
flujo de anonimización (`'nro_documento' => null` o el centinela `'ANON-{id}'`).
`control-acceso-graneros` y `licencias-graneros` son los dos con configuración de
privacidad propia, y ninguno de los dos toca la bitácora compartida.

Los sha256 que sí existen en el ecosistema son de token aleatorio, de binario (foto,
certificado APK, huella de audio), de IP, de huella de búsqueda o de clave de firma
(`ClaveDeAsignacion`, `ClaveDeVenta`) — **ninguno es el RUN de una persona**.

---

## 5. Las cuatro fugas: vector exacto y estado

### (a) Fuga 1 — `seguridad-graneros`: RUN en claro en la bitácora

- **Quién escribe:** el funcionario de mesón, vía
  `app/Filament/Pages/AcreditarEdadArcop.php:162` (versión previa al arreglo):
  ```php
  app(RegistroDeEvidencia::class)->registrar('persona.edad_acreditada', [
      'documento' => $datos['documento_acreditacion'],
      'corrige_una_acreditada' => $corrige,
  ], $persona);
  ```
- **Qué se guarda:** el **número** de cédula tecleado por el funcionario. El campo del
  formulario decía literalmente *"Cédula de identidad N.º …"* (placeholder), o sea que
  invitaba al número.
- **Dónde queda:** `privacidad_bitacora`, columna `datos`, clave `documento`, evento
  `persona.edad_acreditada`. **JSON sin cifrar.**
- **Por qué no se puede corregir después:** la tabla es append-only. El trigger de
  `InmutabilidadEnBaseDeDatos` congela `sistema`, `evento`, `datos` y `ocurrido_en` (un
  `UPDATE` cambia el valor y el motor lo rechaza); `EntradaBitacora` además lanza
  `BitacoraInmutable` en `updating` y `deleting`. No hay comando en el paquete que la
  limpie: `Bitacora::desvincular()` solo corta el vínculo con el titular, no toca `datos`.
- **Corrección:** commit `1ae173f9` (2026-12-04) *"Acreditación de edad: registra el tipo
  de documento, nunca su número"* + `e7a947de` (validación por enum
  `TipoDeDocumentoDeAcreditacion`). Ahora la bitácora guarda `tipo_documento`.
- **Dónde está:** en `develop` **y** en `main` (`f88b40ba`). **Desplegado**: workflow
  "Imagen y despliegue" `success` el 2026-12-05T09:05:43Z sobre `f88b40ba`.
- **Residuo:** las filas históricas siguen ahí. El runbook
  `docs/DESPLIEGUE.md` (§ *"Paso puntual: reparación de anonimizaciones y residuo
  histórico (1.27.1 → 1.27.3)"*, paso 2) dice exactamente qué hacer:
  ```bash
  php artisan privacidad:comprobar-evidencia-cedula historicas
  ```
  Imprime **un solo número** (cuántas entradas de `persona.edad_acreditada` conservan un
  número de documento) y ese número va al acta. El runbook dice, con todas las letras:
  *"Eso ya está ahí **no se puede borrar**"*. **Hay que correrlo en producción y anotar el
  número en el acta.**

### (a) Fuga 2 — `atencionvecino`: RUN en claro en la bitácora

- **Quién escribe:** el funcionario de mesón, vía
  `app/Http/Controllers/Privacidad/AcreditarEdadController.php:63` (versión previa):
  ```php
  $evidencia->registrar('vecino.edad_acreditada', [
      'documento' => $datos['documento'],
  ], $vecino);
  ```
- **Qué se guarda:** el número de documento con que se acreditó la edad. El campo era
  `'documento' => ['required', 'string', 'min:4', 'max:255']` — texto libre, sin tipo.
- **Dónde queda:** `privacidad_bitacora.datos.documento`, evento `vecino.edad_acreditada`,
  **sin cifrar**, append-only → **no corregible**.
- **Corrección:** commit `4e67314` (2026-12-04) — *"registra el tipo de documento, nunca su
  número"*, el mismo arreglo que `seguridad-graneros` #396; más `94c2337` (5-dic), que
  **fija en la suite** que la acreditación tiene que pasar el guardián del paquete y que el
  guardián tiene que estar activo.
- **Dónde está:** en `develop` y en `main` (`e2462ec8`). **Desplegado**: "Imagen y
  despliegue" `success` el 2026-12-04T15:51:07Z sobre `b7f5b74d`.
- **⚠ Residuo sin medir:** `atencionvecino` **no tiene** el comando
  `privacidad:comprobar-evidencia-cedula` (grep: no existe en `app/`), y **el paquete
  tampoco** (sus comandos son `AplicarRetencion`, `CifrarTextoLibre`, `Diagnostico`,
  `ExportarRat`, `RepararAnonimizaciones`). Solo `seguridad-graneros` y
  `discapacidad-graneros` lo tienen. **O sea: el residuo histórico de `atencionvecino`
  existe, es incorrigible y hoy no hay forma de contarlo.** Es el punto abierto más
  concreto de este informe.

### (c) Fuga 3 — `seguridad-graneros`: sha256 sin sal del RUN

- **Quién escribe:** `app/Privacidad/VerificacionPresencialCedula.php:49` (versión previa):
  ```php
  return new ResultadoVerificacion(true, 'cedula_presencial', [
      'run_hash' => hash('sha256', RutHelper::normalize($run)),
  ]);
  ```
- **Qué se guarda:** el sha256 **sin sal** del RUN normalizado (`RutHelper::normalize()`
  deja `12345678-5`).
- **Dónde queda:** el `ResultadoVerificacion` lo entrega el verificador y
  `Solicitudes::registrar()` lo copia tal cual a
  `privacidad_solicitudes.verificacion_identidad.evidencia` (columna **cifrada** con
  `CifradoCast`, tabla correctable).
- **Por qué es (c) y no (b):** con ~30 millones de RUN posibles, el sha256 plano se revierte
  por fuerza bruta en minutos. Es el RUN con otro nombre. Que la columna esté cifrada no
  cambia nada: el hash es reversible por quien tenga la base.
- **Corrección:** commit `45cd3e82` (2026-11-30) — ahora guarda
  `coincide_con_documento_registrado` y `funcionario_id`, nada más.
- **Dónde está:** `develop` y `main`. **En producción** (mismo despliegue del 5-dic).

### (c) Fuga 4 — `discapacidad-graneros`: sha256 sin sal del RUN

- **Quién escribe:** `app/Privacidad/VerificacionPresencialCedula.php:54` (versión previa):
  mismo `hash('sha256', RutHelper::normalize($run))` → `run_hash`.
- **Corrección:** commit `3476d17` (2026-12-05, PR #153) — *"la acreditación presencial
  deja de guardar un hash reversible del RUN"*. Además trae la **migración**
  `2026_12_05_090000_minimizar_evidencia_de_cedula_presencial`, que limpia las solicitudes
  ya registradas (datos puros, atómica, falla cerrada si alguna fila no descifra,
  `down()` no-op a propósito, y **solo toca las filas de este sistema** porque la tabla es
  compartida).
- **Dónde está:** `develop` **y** `main` (`f620588a`). **Desplegado**: "CI/CD Pipeline"
  `success` el 2026-12-05T10:03:56Z sobre `f620588a`.

---

## 6. Estado de `laravel-muni-shared` 1.27.3 (el guardián)

Verificado contra `composer.lock` en `origin/develop` y `origin/main`, y contra los PR
abiertos en la organización.

| Sistema | Versión en `main` | ¿1.27.3? | Guardián instalado |
|---|---|---|---|
| atencionvecino | **1.27.3** | Sí | Sí |
| inventario-graneros | **1.27.3** | Sí | Sí |
| licencias-graneros | **1.27.3** | Sí | Sí |
| seguridad-graneros (= mfa) | **1.27.3** | Sí | Sí |
| **discapacidad-graneros** | 1.24.0 | **No** | **No** — PR #152 abierto |
| **dispositivos-graneros** | 1.24.0 | **No** | **No** — PR #150 abierto |
| **ferias-api-graneros** | 1.24.0 | **No** | **No** — PR #138 abierto |
| **paginaweb-graneros** (= web-graneros) | 1.27.1 | **No** | **No** — PR #204 abierto (web-graneros es el mismo repo) |
| **rrhh-graneros** | 1.27.1 (develop) / 1.27.1 (main) | **No** | **No** — PR #147 abierto |
| **control-acceso-graneros** | 1.26.0 | **No** | **No** — PR #195 abierto |
| credenciales-graneros | 1.26.0 | No | No (no usa el módulo de privacidad) |
| feria-graneros | 1.26.0 | No | No (no usa el módulo de privacidad) |
| laravel-muni-ui | (paquete) | `^1.27` → admite 1.27.3 | n/a |
| laravel-arcop-panel | (paquete) | `^1.16` → **no llega a 1.27.3** | n/a (no escribe) |
| laravel-muni-shared | — | es el paquete | — |
| secretos-graneros | — | no usa el paquete | n/a |

**El único sistema con el módulo de privacidad y sin el guardián es
`discapacidad-graneros`** (y solo por el PR #152 sin fusionar). Los demás sistemas sin
1.27.3 no escriben en la bitácora, así que el guardián no les falta *hoy* — pero tampoco
lo tienen si mañana adoptan el módulo o si alguien re-introduce la pantalla de
acreditación.

`laravel-arcop-panel` merece una nota aparte: es el paquete que **entrega la credencial**
(`$datos['credencial']`) al verificador del adoptante. Con `^1.16` no puede recibir el
paquete con el guardián. No es un problema hoy (el panel no escribe), pero conviene que
el panel exija, al instalar, una versión del paquete compartido que traiga el guardián.

---

## 7. Los dos puntos que quedan abiertos

### 7.1 Los cuatro sistemas con `VerificadorIdentidad`

Los cuatro están revisados y **ninguno guarda hoy el RUN ni un hash suyo**:

| Sistema | Verificador | Qué guarda en `evidencia` |
|---|---|---|
| seguridad-graneros | `app/Privacidad/VerificacionPresencialCedula.php` | `coincide_con_documento_registrado` + `funcionario_id` |
| discapacidad-graneros | `app/Privacidad/VerificacionPresencialCedula.php` | ídem (corregido el 5-dic) |
| atencionvecino | `app/Privacidad/VerificadorDeMeson.php` | `funcionario_id` + `verificado_en` (nunca tuvo el RUN) |
| inventario-graneros | `app/Privacidad/VerificacionPresencialCedula.php` | `coincide_con_documento_registrado` + `funcionario_id` |

**Lo que queda abierto es que nada impide que un quinto adoptante repita el error.** El
contrato `ResultadoVerificacion` acepta un `array` libre como evidencia y
`Solicitudes::registrar()` lo copia **verbatim** a `privacidad_solicitudes`.
El guardián 1.27.3 protege **la bitácora**, no `verificacion_identidad`. Es decir: si
alguien vuelve a escribir `'run_hash' => hash('sha256', $run)` —o el RUN en claro— en la
evidencia, **no salta ninguna excepción**; el RUN queda en la tabla cifrada, y si además
alguien lo copia a la bitácora, ahí sí salta.

Dos arreglos posibles, ninguno difícil:

1. **En el paquete:** aplicar `DetectorDeRun::contiene()` a
   `ResultadoVerificacion::evidencia` en `Solicitudes::registrar()` y enmascarar o
   rechazar, como ya se hace con el motivo de propagación (`DetectorDeRun::enmascarar`).
   Sería el mismo candado, un punto más abajo.
2. **En cada adoptante:** extender `ContieneDatoDeCedula` (hoy solo existe en
   `seguridad-graneros` y `discapacidad-graneros`) y el comando
   `privacidad:comprobar-evidencia-cedula` a los otros dos que tienen el módulo, para que
   la medición cubra a `atencionvecino` e `inventario-graneros`.

**Y el arreglo pendiente de `atencionvecino`: necesita su comando de medición**, aunque hoy
no tenga nada que medir, para que la próxima vez que secriba un RUN ahí, alguien lo sepa y
lo pueda contar. Sin eso, el residuo histórico de la fuga (a) de `atencionvecino` **no se
puede medir nunca**.

### 7.2 ¿Deberían `personas.nro_documento` y `persons.rut` ir cifradas en reposo?

**Respuesta: no, y no es el defecto que se está buscando.** El razonamiento:

**Por qué no cifrarlas:**

1. **El RUN es la clave operativa, no un dato accesorio.** En `seguridad-graneros` el
   `docblock` de `Persona` lo dice sin rodeos: *"Nombres, apellidos y teléfono van cifrados
   en reposo; `nro_documento` va en claro porque el UNIQUE, la búsqueda por RUT y el
   maestro lo necesitan comparable"*. Cifrarlo rompe el `UNIQUE`, rompe la columna
   GENERADA `nro_documento_norm` (que es la que hace la búsqueda indexada sin full scan) y
   rompe el *write-through* al maestro federado de personas, que exige el RUN en claro.
2. **La tabla no es append-only.** `Persona::anonimizar()` pone `nro_documento` a `null`
   o al centinela `'ANON-{id}'`. O sea: **el dato personal sí se puede corregir después**,
   que es exactamente lo que distingue esta columna de `privacidad_bitacora.datos`.
   `discapacidad-graneros` tiene además `AnonimizarDenunciantes` para los `reportante_rut_norm`
   de los incidentes.
3. **El riesgo real es otro.** El escenario de amenaza de un `nro_documento` en claro es el
   **acceso a la base o a un respaldo**, no una bitácora inmutable. Un RUN en claro en
   `personas` es defendible; un RUN en claro en una tabla que nadie puede borrar, no.

**Matices que sí quedan (y que conviene mirar):**

- **`control-acceso-graneros` es el caso más flaco de los catorce.** `persons.rut` y
  `device_users.rut` (el RUT del padrón que trae el terminal Dahua, campo `CitizenIDNo`)
  están en claro, y `device_users.raw` guarda el **volcado crudo del equipo**, que incluye
  el rostro en base64. `control-acceso-graneros` sí tiene un mecanismo de retención
  (`privacidad:purgar`, `comandos_terminados_dias` 30, `volcado_crudo_dias` 30,
  `marcaciones_dias` 730), pero **no es el mismo sistema que el resto**: es el único donde
  el RUN viene de un **dispositivo externo** y donde además hay una persona física
  (rostro). El `control-acceso-graneros` es, además, el único de los catorce cuyo
  despliegue falló ("Imagen y despliegue" `failure` sobre `87c7354a` el 2026-12-04), lo
  que lo hace doblemente MANUAL: lo que hay en base puede no ser lo que hay en la app.
  **Acción: verificar que el RUT del padrón y el rostro tienen su propia ventana de
  purga, y que el respaldo está cifrado en reposo.**
- **Los respaldos.** Un `nro_documento` en claro es un riesgo real cuando el respaldo no
  está cifrado. Eso no se puede responder mirando código de aplicación.
- **Los logs.** La buena noticia ya está: el `rut_hash` de `ferias-api` es HMAC con
  `APP_KEY`, no sha256 plano, y el `ip_hash` de varios sistemas lleva `config('app.key')`
  como sal. Ese patrón es el correcto y conviene extenderlo a cualquier hash de RUN que
  aparezca.
- **Lo que sí hay que confirmar:** que `nro_documento` **no** entre en `activity_log`
  como propiedad. En `ferias-api` no entra (solo el `rut_hash` HMAC). En el resto, el
  `activity_log` guarda ids y nombres de campo.

**Conclusión de 7.2:** cifrar `nro_documento` en reposo traería más daño que beneficio
(rompe el índice único, la búsqueda y el maestro) y **no** cerraría el defecto real. Lo
que corresponde es: (i) purga efectiva donde el RUN viene de un dispositivo
(`control-acceso`), (ii) respaldos cifrados, (iii) ningún RUN en logs ni en `activity_log`.
El RUN **sí** tiene que estar fuera de la bitácora y fuera de un hash sin sal: eso ya
está.

---

## 8. Lo que queda NO VERIFICADO

Marcado explícitamente para que nadie lo dé por comprobado:

1. **El barrido de los ocho sistemas sin módulo de privacidad** (ferias-api, paginaweb,
   dispositivos, control-acceso, licencias, rrhh, plataforma, secretos) lo hice yo con
   greps sobre `origin/develop` y con lectura de los modelos y migraciones citados. El
   subagente que lo estaba haciendo en paralelo **agotó su límite de 40 turnos** y su cuadro
   final no llegó; no hay un segundo barrido independiente que respalde el veredicto de
   esos ocho.
2. **`licencias-graneros`**: `users.rut` está en claro (el `casts()` del modelo `User` no
   incluye `rut`), pero **no se revisó** si algún flujo escribe el RUN en un log o en
   `activity_log`.
3. **`control-acceso-graneros`**: **no se revisó** el modelo `DeviceUser` (cast de
   `device_users.rut`), **ni** si el RUT del padrón entra en `device_users.raw`, **ni** si
   `persons.rut` / `device_users.rut` tienen su propia ventana de purga (la de
   `privacidad:purgar` está documentada para comandos y volcados crudos, no se verificó
   para esas dos columnas).
4. **`dispositivos-graneros`**: **no se revisó** el contenido de `access_events.raw` ni de
   `device_users.raw` (rostro / RUT).
5. **`plataforma-graneros`**: sus dos subsistemas (`registro-accesos`, `escaneo-archivos`,
   vía `RUTA_DESPLIEGUE_ACCESOS` y `RUTA_DESPLIEGUE_ESCANEO`) viven en la imagen, no
   necesariamente en este repo; **no se auditó su código**.
6. **El número real de filas afectadas en producción** no se puede obtener desde el
   código: sale de `privacidad:comprobar-evidencia-cedula historicas`, que hay que correr
   **en cada sistema con el módulo**. Hoy ese comando existe solo en `seguridad-graneros` y
   `discapacidad-graneros`. En `atencionvecino` no existe → su residuo **no es medible
   hoy**.
7. **El estado de la base de producción** (si las filas históricas ya se limpiaron con la
   migración de discapacidad, si el comando ya se corrió en seguridad-graneros) **no se
   verificó**: eso requiere consultar la base, no el repo.
8. **`secretos-graneros` y `plataforma-graneros`**: se verificó que no mencionan el patrón
   buscado, pero no se leyeron sus tablas una por una.

---

## 9. Recomendaciones, en orden

| # | Qué | Dónde | Por qué |
|---|---|---|---|
| 1 | **Correr `privacidad:comprobar-evidencia-cedula historicas` en `seguridad-graneros` y anotar el número en el acta** | producción | El residuo de la fuga (a) es incorrigible; el número es la evidencia de que se mide. El runbook ya lo pide. |
| 2 | **Dar el comando de medición a `atencionvecino`** (portar `ContieneDatoDeCedula` + `ComprobarEvidenciaDeCedula`) | `atencionvecino` | Sin él, su residuo histórico no se puede contar **nunca**. Es el punto abierto más concreto. |
| 3 | **Fusionar los siete PR de 1.27.3 abiertos** (#152, #150, #138, #204, #147, #195, #220) | varios | Pone el guardián donde falta. Prioridad: **#152 (discapacidad)**, que es el único sistema con el módulo de privacidad y sin candado. |
| 4 | **Extender el candado del paquete a `verificacion_identidad`** (rechazar o enmascarar un RUN en `ResultadoVerificacion::evidencia`) | `laravel-muni-shared` | Hoy el guardián protege la bitácora pero no la evidencia de las solicitudes, que es de donde salió la fuga (c). |
| 5 | **Exigir en `laravel-arcop-panel` una versión del paquete compartido con guardián** (`^1.27.3`), y lo mismo en `laravel-muni-ui` | los dos paquetes | El panel es quien entrega la credencial al adoptante. |
| 6 | **Revisar purga y respaldo de `control-acceso-graneros`** (RUN del padrón y rostro en `device_users.raw`) | `control-acceso-graneros` | Único sistema con dato biométrico y RUT de origen externo. Además su despliegue falló: verificar base vs. app. |
| 7 | **Cerrar el despliegue fallido de `control-acceso-graneros`** | `control-acceso-graneros` | "Imagen y despliegue" `failure` el 2026-12-04 sobre `87c7354a` (=`main`). Sin despliegue, no hay a qué aplicar el resto. |

---

## Anexo — Evidencia de producción

| Sistema | Workflow de despliegue | Último `success` | SHA |
|---|---|---|---|
| seguridad-graneros | Imagen y despliegue | 2026-12-05T09:05:43Z | `f88b40ba` (= `main`) |
| discapacidad-graneros | CI/CD Pipeline | 2026-12-05T10:03:56Z | `f620588a` (= `main`) |
| atencionvecino | Imagen y despliegue | 2026-12-04T15:51:07Z | `b7f5b74d` |
| licencias-graneros | CD | 2026-12-04T16:25:46Z | `c4169d7a` (= `main`) |
| rrhh-graneros | CD | 2026-12-04T15:05:59Z | `b81afa44` (= `main`) |
| paginaweb-graneros | Despliegue | 2026-12-04T16:38:48Z | `8a23631e` (= `main`) |
| ferias-api-graneros | Despliegue | 2026-12-04T13:19:27Z | `32ffc344` (= `main`) |
| dispositivos-graneros | Despliegue | 2026-12-01T19:43:25Z | `88dce827` (= `main`) |
| **control-acceso-graneros** | Imagen y despliegue | **2026-12-04T10:16:32Z `failure`** | `87c7354a` (= `main`) |
| plataforma-graneros | (despliega los subsistemas) | — | — |
| secretos-graneros | — (herramienta) | — | — |
| laravel-muni-ui / laravel-arcop-panel / laravel-muni-shared | — (paquetes) | — | — |

Variables de GitHub (`gh variable list`, cuenta `muni-graneros`):

| Sistema | `RUTA_DESPLIEGUE` | Otras de despliegue |
|---|---|---|
| seguridad-graneros | `/srv/app-seguridad/repo` | `APLICAR_MIGRACIONES`, `CATALOGO_TERRENO`, `RUNNER_ANDROID`, `URL_SALUD` |
| discapacidad-graneros | `/srv/app-inclusion/repo` | `APLICAR_MIGRACIONES`, `URL_SALUD` |
| atencionvecino | `/srv/app-atencion/repo` | `APLICAR_MIGRACIONES`, `URL_SALUD` |
| rrhh-graneros | `/srv/app-rrhh/repo` | `APLICAR_MIGRACIONES`, `RUTA_SECRETOS`, `SISTEMA_EN_SECRETOS`, `URL_SALUD` |
| paginaweb-graneros | `/srv/app-web/repo` | `APLICAR_MIGRACIONES`, `RUTA_SECRETOS`, `URL_SALUD` |
| dispositivos-graneros | `/srv/app-dispositivos/repo` | `APLICAR_MIGRACIONES`, `RUTA_SECRETOS`, `URL_SALUD` |
| ferias-api-graneros | `/srv/app-ferias/app` | `APLICAR_MIGRACIONES`, `URL_SALUD` |
| control-acceso-graneros | — (environment `produccion`) | — |
| licencias-graneros | — (pero despliega) | — |
| plataforma-graneros | — | `RUTA_DESPLIEGUE_ACCESOS=/srv/app-accesos/repo`, `RUTA_DESPLIEGUE_ESCANEO=/srv/app-escaneo/repo` |
| secretos-graneros / los tres paquetes | — | — |

**Nota de identidad:** `seguridad-graneros-mfa` y `web-graneros` **no son repos
distintos**: son clones locales de `seguridad-graneros` y `paginaweb-graneros`
respectivamente (mismo remoto `git@github-graneros:Graneros-Municipalidad/…`). El barrido
los contó una sola vez cada uno.
