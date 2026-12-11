# Contrato D — Derechos ARCOP del titular (`Hefesto\Shared\Privacidad`)

Fase de sala limpia. Todo lo que sigue sale de los consumidores, no del paquete:

| Alias | Repo y ref |
|---|---|
| **UI** | `hefesto-laravel-ui` @ `origin/main` (panel Filament: `src/Filament/Privacidad/**`) |
| **AP** | `hefesto-laravel-arcop-panel` @ `origin/develop` (panel Blade sin JS) |
| **CF** | `calify-fit-api` @ `origin/develop` |
| **SC** | `hefesto-scaffold` @ `origin/develop` |

Convenciones: `[INFERIDO]` = deducido del uso, no se ve escrito; `[DUDA]` = el consumidor no alcanza a decidirlo.
Las rutas `UI:SolicitudResource.php` abrevian `src/Filament/Privacidad/SolicitudResource.php`;
`UI:CreateSolicitud.php` abrevia `src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php`.

Fuera de esta área, aunque aparecen como dependencias (otro contrato): `Contratos\TitularDeDatos`,
`Contratos\BuscaTitulares`, `Contratos\RegistroDeEvidencia`, `Modelos\EntradaBitacora`, `Bitacora`,
`Modelos\Finalidad`, `BaseLicitud`, `Consentimientos`, `Textos`. Solo se nombran donde la semántica ARCOP los toca.

---

## 0. Panorama: máquina de estados deducida

```
                 registrar()
   (nada) ──────────────────────► Recibida ──tomar()──► EnTramite
                                     │                     │
                                     ├──acoger()───────────┤──► Acogida          (resuelta)
                                     ├──acogerParcialmente()┤──► AcogidaParcial  (resuelta)
                                     ├──rechazar()─────────┤──► Rechazada        (resuelta)
                                     ├──Rectificaciones::aplicar()──► Acogida
                                     └──Supresiones::aplicar()──► Acogida (total) | AcogidaParcial (parcial)
                                                                  | excepción SupresionNoProcede (sigue sin resolver)
```

- Desde **Recibida** se puede resolver directamente, sin pasar por `tomar()`: AP `CicloArcopTest` rechaza,
  rectifica y suprime una solicitud recién recibida sin tomarla.
- `tomar()` solo se ofrece en `Recibida` (UI:SolicitudResource.php:419-420, AP show.blade.php:74). Lo que hace
  en otro estado: [INFERIDO] lanza `ResolucionInvalida`; UI:SolicitudResource.php:424 la captura.
- Los estados resueltos (`Acogida`, `AcogidaParcial`, `Rechazada`) son terminales: `estaResuelta()` oculta todas
  las acciones (UI 457-458, 560-563, 640-643; AP `exigirPendiente` da 404). AP show.blade.php:42 dice: «Una
  solicitud resuelta no se retoca». [INFERIDO] Resolver una ya resuelta lanza `ResolucionInvalida`.
- `ResultadosDisponibles` saca opciones de la resolución manual según el tipo:
  - Rectificación: solo `rechazada`. Se acoge únicamente por `Rectificaciones::aplicar()`.
  - Supresión: solo `rechazada`. Se acoge únicamente por `Supresiones::aplicar()`.
  - Los demás tipos: las tres.
- Plazo legal: `vence_en = recibida_en + privacidad.plazo_respuesta_dias` en días corridos (AP CicloArcopTest:
  `now()->addDays(30)`). Una solicitud resuelta tiene plazo `Resuelta`, sin semáforo.
- Bloqueo del tratamiento (oposición, supresión): sale de los eventos `bloqueo.aplicado`, `bloqueo.levantado` y
  `bloqueo.definitivo` (AP `src/Vista/EtiquetaDeEvento.php`) y del comentario UI:SolicitudResource.php:503-509.
  Una oposición **acogida** vuelve el bloqueo **definitivo**, no lo levanta. [INFERIDO] Una rechazada lo levanta.

---

## 1. `Solicitudes` (servicio)

### 1.1 Ubicaciones
- UI:CreateSolicitud.php:78-85 (`registrar`), UI:SolicitudResource.php:423 (`tomar`), 472-480 (`acoger`,
  `acogerParcialmente`, `rechazar`).
- AP `src/Http/Controllers/RecepcionController.php:165-172` (`registrar`), `AccionesController.php:68`
  (`tomar`), 90-94 (`acoger`, `acogerParcialmente`, `rechazar`).
- Tests: UI `tests/PanelArcopTest.php:62-70` (`solicitudDePrueba`); AP `tests/BandejaTest.php:34-39`,
  `tests/AislamientoDeRutasTest.php:42-47,61-66`, `tests/IndiceLineaDeTiempoTest.php:51-56,77-82,108-113`.

### 1.2 Superficie
Instancia resuelta del contenedor, `app(Solicitudes::class)`, sin argumentos de constructor.

| Método | Argumentos (tipos inferidos) | Retorno usado |
|---|---|---|
| `registrar` | `(Model&TitularDeDatos $titular, TipoDeSolicitud $tipo, string $detalle, ResultadoVerificacion $verificacion, Solicitante $solicitante = Solicitante::Titular, ?string $acreditacionPath = null)` | `Solicitud`. UI lo devuelve desde `handleRecordCreation(): Model` y AP redirige a `show` con él. Los tests leen `->getKey()` y `->titular`. |
| `tomar` | `(Solicitud $s)` | ignorado (`void` [INFERIDO]) |
| `acoger` | `(Solicitud $s, string $fundamento)` | ignorado |
| `acogerParcialmente` | `(Solicitud $s, string $fundamento)` | ignorado |
| `rechazar` | `(Solicitud $s, string $fundamento)` | ignorado |

- Con 4 argumentos posicionales también funciona (tests de UI y AP): en ese caso `solicitante` vale `Titular` y
  `acreditacionPath` vale `null`.
- Los comentarios mencionan `resolver()` (UI 61, 436, 508) como el punto común de las tres resoluciones. Ningún
  consumidor lo llama: puede ser privado.

Excepciones que capturan los consumidores:
- `registrar`: UI captura por separado `IdentidadNoVerificada`, `EdadNoAcreditada`, `RepresentacionRequerida` y
  `RepresentacionNoAcreditada` (UI:CreateSolicitud.php:86-99). AP captura la base `SolicitudRechazada`
  (RecepcionController.php:173) y muestra `getMessage()` tal cual como error de formulario `modulo`.
- `tomar`, `acoger`, `acogerParcialmente`, `rechazar`: UI captura `ResolucionInvalida` y AP captura
  `SolicitudRechazada` (AccionesController.php:151).

### 1.3 Comportamiento esperado
`registrar`:
1. **Valida todo antes de escribir.** UI:CreateSolicitud.php:141-145 dice: «`Solicitudes::registrar()` lanza sus
   cuatro negativas ANTES de abrir su propia transacción». Si falla, no queda fila ni entrada de bitácora (los
   tests cuentan `Solicitud::count() === 0`).
2. Si `$verificacion->verificada` es falso, lanza `IdentidadNoVerificada`, con un mensaje que contiene el motivo
   que dio el verificador (UI PanelArcopTest: `avisos()` contiene «el padrón presentado no corresponde al titular»).
3. **Régimen de edad (NNA)** sobre `TitularDeDatos::fechaNacimientoTitular(): ?DateTimeInterface`:
   - fecha `null` → `EdadNoAcreditada`. Todos los fixtures crean titulares con fecha. AP README:131-141 lo describe:
     «falta la fecha de nacimiento del titular, y sin ella no se puede saber si es menor de edad».
   - titular menor de edad y `solicitante === Titular` → `RepresentacionRequerida` («tiene que ejercer su
     representante legal», UI:CreateSolicitud.php:91).
   - Umbral de edad: [DUDA] ¿18 años? ¿Distingue 14-18 (adolescentes)? Ningún consumidor lo fija.
4. **Representación**: si `$solicitante->exigeAcreditarRepresentacion()` y `$acreditacionPath === null`, lanza
   `RepresentacionNoAcreditada` (AP AcreditacionTest: «sin el documento, un apoderado no puede presentar la
   solicitud, y lo dice el módulo»).
5. La verificación de identidad se exige también cuando presenta un apoderado: en AP AcreditacionTest, un
   apoderado con documento pero con credencial que no calza se rechaza. [INFERIDO] El orden de los chequeos no es
   observable más allá de esto.
6. Persiste la fila en `privacidad_solicitudes` con:
   - `sistema = config('privacidad.sistema')`
   - `estado = Recibida`, `recibida_en = now()`, `vence_en = now() + plazo_respuesta_dias`
   - `user_registro_id = auth()->id()`, nullable: los tests de UI registran sin sesión.
   - `titular_type`/`titular_id` del morph, `tipo`, `detalle`, `solicitante`, `acreditacion_path`
   - `verificacion_identidad = ['metodo' => ..., 'evidencia' => [...]]`
7. Escribe **una** entrada de bitácora `evento = 'solicitud.registrada'` con `datos.solicitud_id = id`. AP
   `LineaDeTiempo` filtra por `datos->solicitud_id` y en IndiceLineaDeTiempoTest espera exactamente 1 entrada tras
   registrar.
8. [INFERIDO] Para `Oposicion` (y quizá para `Supresion`/`Rectificacion`) aplica un bloqueo provisional del
   tratamiento (`bloqueo.aplicado`). [DUDA] Para qué tipos exactamente.

`tomar`: pasa de `Recibida` a `EnTramite` (UI PanelArcopTest «tomar y resolver pasan por el módulo»). [DUDA] Si
escribe bitácora: no hay etiqueta para un evento `solicitud.en_tramite` ni `solicitud.tomada` en
`EtiquetaDeEvento`, y AP muestra el mensaje «queda en trámite a tu nombre», lo que sugiere que guarda quién la
tomó [DUDA: columna].

`acoger`, `acogerParcialmente`, `rechazar`:
- `trim($fundamento) === ''` → `ResolucionInvalida`. El mensaje contiene «Toda resolución debe ir fundada» (UI
  PanelArcopTest, con fundamento `'   '`). El estado no cambia.
- Guarda `estado`, `fundamento_resolucion = $fundamento`, `resuelta_en = now()` (AP show.blade.php:41 lo lee como
  fecha nullable).
- Bitácora `'solicitud.'.$estado->value`, es decir `solicitud.acogida`, `solicitud.acogida_parcial` o
  `solicitud.rechazada` (UI PanelArcopTest:265 y AP EtiquetaDeEvento).
- Efecto sobre el bloqueo según tipo y resultado (ver `AlcanceDelCese`): oposición acogida → `bloqueo.definitivo`;
  [INFERIDO] rechazo → `bloqueo.levantado`.
- [INFERIDO] Lanza `ResolucionInvalida` si la solicitud ya está resuelta, o si el resultado no es legal para el
  tipo (p. ej. `acoger()` directo sobre una rectificación o una supresión). [DUDA] El servicio podría no protegerse
  y dejar ese filtro solo a `ResultadosDisponibles` en los paneles. El comentario de UI 540-545 sugiere que el
  servicio no lo impide hoy («acoger a secas sellaría la solicitud como corregida»).

### 1.4 Casos de aceptación
1. Titular adulto, verificación OK, tipo Acceso → `Solicitud` con estado Recibida, `sistema` igual a la config,
   `vence_en` igual a hoy + `plazo_respuesta_dias` (30), `user_registro_id` igual al usuario autenticado y 1
   entrada `solicitud.registrada` con `datos.solicitud_id`.
2. Verificación fallida con motivo «X» → `IdentidadNoVerificada`, cuyo `getMessage()` contiene «X». No quedan filas
   en `privacidad_solicitudes` ni en la bitácora.
3. Titular con `fechaNacimientoTitular() === null` → `EdadNoAcreditada` y 0 filas.
4. Titular menor de edad y solicitante Titular → `RepresentacionRequerida` y 0 filas.
5. Solicitante Apoderado sin ruta de acreditación → `RepresentacionNoAcreditada` y 0 filas. Con ruta → la fila
   guarda `acreditacion_path` igual a esa ruta.
6. Las cuatro excepciones anteriores son `instanceof SolicitudRechazada`.
7. `tomar()` sobre Recibida → EnTramite. Sobre EnTramite o resuelta → `ResolucionInvalida` y el estado no cambia.
8. `acoger($s, '   ')` → `ResolucionInvalida` con «Toda resolución debe ir fundada». El estado sigue igual.
9. `acoger($s, 'texto')` desde Recibida → Acogida, `fundamento_resolucion = 'texto'`, `resuelta_en` con valor y 1
   entrada `solicitud.acogida`.
10. `rechazar` sobre una ya resuelta → `ResolucionInvalida`.
11. Oposición acogida → existe la entrada `bloqueo.definitivo` del titular.

---

## 2. `Modelos\Solicitud` (Eloquent)

### 2.1 Ubicaciones
- UI:SolicitudResource.php:77 (`$model`), 100-102 (query), 380-386 (scopes), y todas las closures `fn (Solicitud $record)`.
- AP `SolicitudesController.php:23-56`, `ArcopPanelServiceProvider.php:110-112` (`Route::bind`),
  `ExpedienteController.php`, `AccionesController.php:205-214` (`relationLoaded`/`load`/`getRelation('titular')`),
  `LineaDeTiempo.php`, vistas `index`/`show`.
- CF y SC: `app/Policies/SolicitudPolicy.php` (solo tipos en las firmas `view(AuthUser, Solicitud)` y demás).
- Tests: UI PanelArcopTest:162-171, 297-309; AP CicloArcopTest (`Solicitud::sole()`, `->fresh()`, `forceFill`),
  AccionesRutaNulaTest (`new Solicitud`), AcreditacionTest (`->acreditacion_path`), RecepcionSinEnumeracionTest
  (`->titular_id`).

### 2.2 Superficie
- Tabla `privacidad_solicitudes`, **compartida por todo el ecosistema** y aislada por `sistema` (UI 69, README UI).
- Clave entera autoincremental: AP AislamientoDeRutasTest espera que la primera solicitud ARCOP y la primera
  `SolicitudAjena` tengan el mismo id. [INFERIDO]
- Constructor sin argumentos (`new Solicitud`).
- Columnas, atributos y casts que leen o escriben los consumidores:

| Columna | Tipo PHP visto | Evidencia |
|---|---|---|
| `id` | int | `getKey()` |
| `sistema` | string | filtros `where('sistema', …)`, `forceFill(['sistema' => …])` |
| `titular_type`, `titular_id` | morph; `titular_id` **nullable** (la anonimización por retención lo anula) | UI 1078-1098, PanelArcopTest:162-163 |
| `tipo` | cast a `TipoDeSolicitud` | `$solicitud->tipo === TipoDeSolicitud::…` |
| `estado` | cast a `EstadoDeSolicitud`. En BD guarda el `->value` string | `where('estado', $string)` en AP SolicitudesController:30 |
| `recibida_en` | Carbon | `->format('d-m-Y H:i')`, `dateTime()` |
| `vence_en` | Carbon | `->format`, `->toDateString()`, `orderBy('vence_en')`, `defaultSort('vence_en')` |
| `resuelta_en` | ?Carbon | AP show.blade.php:41 |
| `detalle` | string | vistas |
| `fundamento_resolucion` | ?string | UI test, AP show |
| `verificacion_identidad` | cast array `{metodo: string, evidencia: array}` | UI PanelArcopTest:168-169 |
| `solicitante` | cast a `Solicitante` (en `create()` acepta el string `'titular'`) | AP show.blade.php:15, UI PanelArcopTest:308 |
| `acreditacion_path` | ?string | AP AcreditacionTest |
| `user_registro_id` | ?int, se lee con `getAttribute()` | UI PanelArcopTest:170, AP CicloArcopTest |

- Asignación masiva: UI PanelArcopTest:297-308 usa `Solicitud::create([...])` con `sistema`, `titular_type`,
  `titular_id`, `tipo` (enum), `estado` (enum), `recibida_en`, `vence_en`, `detalle`, `verificacion_identidad` y
  `solicitante`. Todos tienen que ser asignables (fillable o sin guard). [INFERIDO]
- Relación `titular()`: `morphTo`. Se usa con `with('titular')`, `loadMissing('titular')`,
  `relationLoaded('titular')`, `getRelation('titular')` y la propiedad `->titular`. Debe devolver
  `(Model&TitularDeDatos)|null`.
- Scopes, en estilo clásico `scopeX(Builder $q)`, públicos y llamables de dos formas:
  - mágica: `$query->vencidas()`, `->porVencer()`, `->pendientes()` (UI 382-386);
  - directa: `$consulta->getModel()->scopeVencidas($consulta)`, `scopePorVencer` y `scopePendientes` (AP
    SolicitudesController:46-52). **Tienen que existir con esos nombres literales como métodos públicos.** Un
    `#[Scope]` de Laravel 12 sin el prefijo `scope` rompería AP. El retorno se ignora.
- Los dos paneles autorizan con permisos de Gate propios, no con una policy.

### 2.3 Comportamiento esperado
- `pendientes`: estado no resuelto (Recibida o EnTramite).
- `vencidas`: pendientes con `vence_en` < ahora.
- `porVencer`: pendientes con `vence_en` dentro de los próximos 5 días. La etiqueta del filtro de UI dice «Por
  vencer (5 días)». [INFERIDO] Umbral exacto y si el límite es inclusivo: [DUDA].
- Los tres scopes deben coincidir con `PlazoLegal::de()`: UI:SolicitudResource.php:366-371 exige que el filtro, el
  semáforo y el widget no digan «tres cosas distintas sobre la misma solicitud».
- El modelo **no** filtra por `sistema` con un global scope: los consumidores filtran a mano, y UI PanelArcopTest
  crea a mano una fila de otro sistema que luego no debe verse en el listado del panel. [INFERIDO] Un global scope
  no rompería a nadie, pero cambiaría `Solicitud::count()` en AP AislamientoDeRutasTest, que espera 1 cuando la
  única fila es de «otro-organismo». **Entonces no debe haber global scope por sistema.**

### 2.4 Casos de aceptación
1. `Solicitud::create([...campos de 2.2...])` persiste y vuelve con `tipo`, `estado` y `solicitante` como enums.
2. `Solicitud::query()->where('estado', 'recibida')` encuentra la recién registrada.
3. Fila con `vence_en = ayer` y estado Recibida → aparece en `vencidas()` y en `pendientes()`, no en `porVencer()`.
4. Fila con `vence_en = +3 días` y estado EnTramite → aparece en `porVencer()`. Con estado Acogida no aparece en
   ninguno de los tres.
5. `(new Solicitud)->scopePendientes($builder)` es invocable y no lanza error.
6. `titular_id = null` → `$s->titular === null` sin excepción.
7. La relación `titular` resuelve el modelo del adoptante declarado en `titular_type`.

---

## 3. `TipoDeSolicitud` (enum respaldado por string)

### 3.1 Ubicaciones
UI:SolicitudResource.php:226-227, 320-325, 363-364, 561, 641; UI:CreateSolicitud.php:80. AP
RecepcionController:131,141,166; AccionesController:220-221; SolicitudesController:57; vistas show/index/recibir;
tests de UI y AP.

### 3.2 Superficie
- Casos: `Acceso`, `Rectificacion`, `Supresion`, `Oposicion`, `Portabilidad`. Son **exactamente cinco**: el
  `match` de UI 321-325 no tiene `default`, así que un sexto caso daría `UnhandledMatchError`.
- Valores string: [INFERIDO] `'acceso'`, `'rectificacion'`, `'supresion'`, `'oposicion'`, `'portabilidad'`. Los
  consumidores solo usan `->value` y `::from()`. AP valida con `Rule::enum`. [DUDA] Valores literales.
- `cases()`, `from(string)`, `->value`, `->etiqueta(): string`.

### 3.3 Casos
- `TipoDeSolicitud::from('inventado')` → `ValueError`. Con `Rule::enum` en AP da error de validación.
- `cases()` tiene 5 elementos y cada uno tiene `etiqueta()` no vacía.

---

## 4. `EstadoDeSolicitud` (enum respaldado por string)

### 4.1 Ubicaciones
UI:SolicitudResource.php:329-335, 358-359, 420, 458, 474-480, 511, 1053-1056. AP Semaforo.php:28-35,
AccionesController:86-94, show.blade.php, SolicitudesController:56. Tests de los dos paneles.

### 4.2 Superficie
- Casos: `Recibida`, `EnTramite`, `Acogida`, `AcogidaParcial`, `Rechazada`. Son exactamente cinco: hay dos
  `match` exhaustivos sin `default` (UI 330-335, AP Semaforo).
- Valores: `Acogida->value === 'acogida'`, `AcogidaParcial->value === 'acogida_parcial'` y `Rechazada->value ===
  'rechazada'` se ven en los eventos `solicitud.acogida`, `solicitud.acogida_parcial` y `solicitud.rechazada` de AP
  EtiquetaDeEvento. `'rechazada'` también se envía literal en AislamientoDeRutasTest. [INFERIDO] `'recibida'` y
  `'en_tramite'`.
- `from()`, `cases()`, `->value`, `->etiqueta(): string` (AP usa `mb_strtolower($resultado->etiqueta())`; la
  etiqueta de Acogida debe leerse bien en «Solicitud acogida»).
- `->estaResuelta(): bool`: true para Acogida, AcogidaParcial y Rechazada.
- `->esAcogida(): bool`: true para Acogida (supresión total y rectificación en AP CicloArcopTest). [DUDA] ¿También
  para AcogidaParcial? Ningún test lo fija.

### 4.3 Casos
- `Recibida->estaResuelta() === false`, `EnTramite->estaResuelta() === false` y los otros tres dan `true`.
- `Acogida->esAcogida() === true`, `Rechazada->esAcogida() === false`.
- `'solicitud.'.EstadoDeSolicitud::Acogida->value === 'solicitud.acogida'`.

---

## 5. `Solicitante` (enum respaldado por string)

### 5.1 Ubicaciones
UI:SolicitudResource.php:193-196, 306-309; UI:CreateSolicitud.php:64; AP RecepcionController:132,142,153,
recibir.blade.php:51-53, show.blade.php:15; tests (`'solicitante' => 'titular' | 'apoderado' | 'marciano'`).

### 5.2 Superficie
- Casos vistos: `Titular` (`'titular'`) y un caso con valor `'apoderado'`. [INFERIDO] Su nombre es `Apoderado`.
- `RepresentacionRequerida` («tiene que ejercer su representante legal») implica otro caso para el representante
  legal de un NNA. [DUDA] Nombre y valor (¿`RepresentanteLegal`/`'representante_legal'`?).
- `cases()`, `from()`, `tryFrom()`, `->value`, `->etiqueta(): string`, `->exigeAcreditarRepresentacion(): bool`.
  UI llama `tryFrom((string) $x)?->exigeAcreditarRepresentacion() ?? false`.

### 5.3 Comportamiento y casos
- `Titular->exigeAcreditarRepresentacion() === false`; `Apoderado->exigeAcreditarRepresentacion() === true` (y
  también el caso de representante legal [INFERIDO]).
- `Solicitante::tryFrom('marciano') === null`.

---

## 6. `Contratos\VerificadorIdentidad` y `ResultadoVerificacion`

### 6.1 Ubicaciones
- Llamada: UI:CreateSolicitud.php:71-75; AP RecepcionController:159-163.
- Implementaciones del consumidor: UI `tests/Fixtures/VerificadorDePadron.php`, AP
  `tests/Fixtures/VerificadorDeMeson.php`.
- Binding: UI `tests/TestCase.php:97`; AP `tests/TestCase.php` y `ArcopPanelServiceProvider.php:33-35` (si no
  está enlazado, AP lo enlaza a una closure que lanza `AdoptanteIncompleto::faltaElVerificador()`).
- `new ResultadoVerificacion(...)` directo: UI PanelArcopTest:68; AP BandejaTest, AislamientoDeRutasTest,
  IndiceLineaDeTiempoTest.

### 6.2 Superficie
Interfaz, con la firma tal como la implementa el consumidor:
```php
interface VerificadorIdentidad {
    /** @param array<string, mixed> $contexto */
    public function verificar(array $contexto): ResultadoVerificacion;
}
```
Claves del contexto que pasan los paneles: `titular` (Model&TitularDeDatos), `credencial` (string) y
`funcionario_id` (int|string|null).

`ResultadoVerificacion`:
- `new ResultadoVerificacion(bool $verificada, string $metodo, array $evidencia = [])`. Con 2 argumentos funciona
  (UI PanelArcopTest:68).
- `ResultadoVerificacion::fallida(string $metodo, string $motivo): self` (estático).
- Lo que consume `Solicitudes::registrar`:
  - `verificacion_identidad['metodo'] === $metodo`;
  - `verificacion_identidad['evidencia']` es el array de evidencia (UI test: tiene `padron_hash`).

### 6.3 Comportamiento
- [INFERIDO] El paquete no enlaza `VerificadorIdentidad` por defecto: AP solo enlaza su closure de error «si no
  está bound», y las dos suites lo enlazan a mano. [DUDA] CF y SC montan el panel Filament sin enlazar ningún
  verificador. Una de dos: el paquete trae un default, o la recepción de CF/SC falla hoy. Hay que decidirlo.
- `fallida()` produce `verificada === false` y lleva un motivo que `registrar` incluye en el mensaje de
  `IdentidadNoVerificada`.
- [DUDA] Nombres públicos de las propiedades (`verificada`, `metodo`, `evidencia`, `motivo`): ningún consumidor
  lee propiedades de `ResultadoVerificacion`, solo la columna resultante.

### 6.4 Casos
1. `new ResultadoVerificacion(true, 'm')` registrado → columna `{metodo: 'm', evidencia: []}`.
2. `ResultadoVerificacion::fallida('m', 'motivo Z')` registrado → `IdentidadNoVerificada` cuyo mensaje contiene
   «motivo Z».
3. `new ResultadoVerificacion(true, 'm', ['k' => 'v'])` → `evidencia.k === 'v'`.

---

## 7. Excepciones de recepción y resolución

| Clase | Lanzada por | Capturada en | Mensaje relevante |
|---|---|---|---|
| `SolicitudRechazada` | base [INFERIDO] | AP AccionesController:151, RecepcionController:173 | `getMessage()` va TAL CUAL a la pantalla |
| `IdentidadNoVerificada` | `registrar` | UI CreateSolicitud:86 | incluye el motivo del verificador |
| `EdadNoAcreditada` | `registrar` | UI CreateSolicitud:88 | «acreditar la fecha de nacimiento» |
| `RepresentacionRequerida` | `registrar` | UI CreateSolicitud:90 | titular menor de edad |
| `RepresentacionNoAcreditada` | `registrar` | UI CreateSolicitud:92 | falta el documento |
| `ResolucionInvalida` | `tomar`/`acoger`/`acogerParcialmente`/`rechazar`, `Rectificaciones::aplicar`, `Supresiones::aplicar`, `ExportacionDeDatos::paraSolicitud` | UI 424, 489, 572, 664, 876 | «Toda resolución debe ir fundada» (fundamento en blanco) |
| `SupresionNoProcede` | `Supresiones::aplicar` | UI 656 | cita la norma y el plazo que obligan a conservar |
| `SupresionNoPropagada` | `Supresiones::aplicar` | UI 666 | — |
| `RectificacionNoPropagada` | `Rectificaciones::aplicar` | UI 574 | — |

Jerarquía exigida por AP: **todas** las excepciones de negocio que pueden salir de `registrar`, `tomar`, las tres
resoluciones, `Rectificaciones::aplicar` y `Supresiones::aplicar` tienen que ser subclases de
`SolicitudRechazada`. Si una no lo es, AP responde 500 en vez de un error de formulario. [INFERIDO] Esto incluye
`ResolucionInvalida`, `SupresionNoProcede`, `SupresionNoPropagada` y `RectificacionNoPropagada`. UI captura las
subclases antes que `RequestException` y `Throwable`, así que el orden de jerarquía no le afecta, siempre que
**no** sean `RequestException`.

- Todas son `Throwable` con mensaje legible para un funcionario y redactado en castellano.
- Construcción por los consumidores: ninguno las instancia, salvo `DiscoEvidenciaNoConfigurado` (ver 12).

Casos:
- `new ReflectionClass(X)->isSubclassOf(SolicitudRechazada::class)` para cada X de la tabla (salvo la base).
- Ninguna es subclase de `Illuminate\Http\Client\RequestException`.

---

## 8. `Rectificaciones` y `RectificacionNoPropagada`

### 8.1 Ubicaciones
UI:SolicitudResource.php:565-600 (`aplicar` con su cadena de `catch`); AP AccionesController:98-118.
Test: AP CicloArcopTest «rectifica solo lo que cambió y acoge», «una rectificación no se puede acoger a mano»,
«rechaza una rectificación que no cambia nada».

### 8.2 Superficie
`app(Rectificaciones::class)->aplicar(Solicitud $s, array<string, mixed> $cambios, string $fundamento)`. El retorno
se ignora.

- Los paneles calculan `$cambios` como «lo que difiere del valor actual». El string vacío llega como `null`.
- Los paneles **no** filtran contra `camposRectificables()`: la lista blanca la aplica el módulo (UI 960-965, AP
  171-176).
- Errores posibles: `ResolucionInvalida`, `RectificacionNoPropagada`,
  `Illuminate\Http\Client\RequestException` (transporte al maestro de personas, con `$resp->throw()`) y cualquier
  `Throwable`.

### 8.3 Comportamiento esperado
- Requisitos: `tipo === Rectificacion`, estado no resuelto y titular presente.
- `$cambios === []` → `ResolucionInvalida` («acoger una lista vacía certifica una corrección que no se hizo, y por
  eso el módulo la rechaza», UI 961-963). AP lo atrapa antes con su propia validación.
- Un campo fuera de `TitularDeDatos::camposRectificables()` → `ResolucionInvalida`. [INFERIDO]
- Fundamento en blanco → `ResolucionInvalida` («El módulo no acoge una rectificación sin él», UI 954).
- Si hay maestro de personas, primero propaga el cambio. Si el maestro rechaza o no se alcanza, el registro local
  queda **como estaba** y la solicitud sigue sin resolver (UI 576-597).
- Aplica los cambios sobre el modelo titular (AP: `correo` actualizado), pasa la solicitud a `Acogida`
  (`esAcogida()`), guarda el fundamento y escribe la bitácora `rectificacion.aplicada`. Si falla, escribe
  `rectificacion.fallida` [INFERIDO por las etiquetas de AP].
- Todo en una transacción propia: si falla, no queda nada escrito localmente (UI 1041-1047).
- [DUDA] Qué contrato propaga la rectificación al maestro y si hay un default no-op. En AP no se enlaza nada para
  rectificación y la operación funciona.

### 8.4 Casos
1. Rectificación Recibida, titular con `correo = a`; `aplicar($s, ['correo' => 'b'], 'fundamento')` → titular con
   `correo = b`, estado Acogida y 1 entrada `rectificacion.aplicada`.
2. `aplicar($s, [], 'f')` → `ResolucionInvalida` y nada cambia.
3. `aplicar($s, ['documento' => 'x'], 'f')`, con `documento` no rectificable → `ResolucionInvalida`.
4. `aplicar($s, ['correo' => 'b'], '  ')` → `ResolucionInvalida`.
5. Sobre una solicitud de Acceso → `ResolucionInvalida`.
6. Propagador al maestro que lanza → excepción propagada, titular intacto y estado intacto.

---

## 9. `Supresiones`, `ResultadoDeSupresion`, `SupresionSoloLocal`, `SupresionNoProcede`, `SupresionNoPropagada`, `Contratos\PropagaSupresion`

### 9.1 Ubicaciones
- UI:SolicitudResource.php:653-692 (`aplicar` y `catch`), 743-835 (lectura de `ResultadoDeSupresion`).
- AP AccionesController:121-133 (`aplicar` → `ResumenDeSupresion::de`).
- AP `tests/TestCase.php`: `$app->bind(PropagaSupresion::class, SupresionSoloLocal::class)`.
- Test: AP CicloArcopTest «suprime de verdad por POST».

### 9.2 Superficie
- `app(Supresiones::class)->aplicar(Solicitud $s, string $fundamento): ResultadoDeSupresion`.
- `Supresiones::evaluar(Solicitud)` se cita (UI 700-705: «no escribe nada») pero solo lo usa `PreviaDeSupresion`;
  no hay llamada directa del consumidor.
- `ResultadoDeSupresion`, propiedades públicas de solo lectura:
  - `bool $total`;
  - `$barrido`: objeto nullable con `int $archivosSuprimidos` e `int $archivosNoEncontrados`. Solo viene en la
    total; se lee con `??`.
  - `$propagacion`: objeto nullable con `loAceptoElMaestro(): bool` y la propiedad `?string $motivo`. Es `null` en
    la parcial «por diseño del módulo» (UI 785-787).
  - `$evaluacion`: objeto con `normasQueImpiden(): array<string $codigoFinalidad, string $norma>` y
    `codigosQueCesan(): array<int, string>`.
- `Contratos\PropagaSupresion`: interfaz que el adoptante enlaza. Ningún consumidor la implementa en estas refs.
  Según UI 813-823, el resultado de la propagación expone `motivo` y existe un constructor `noCorrespondia(motivo)`
  con motivo obligatorio. [DUDA] Nombre y firma del método de la interfaz.
- `SupresionSoloLocal`: implementación de `PropagaSupresion` que trae el paquete, enlazable por nombre de clase y
  sin argumentos de constructor.

### 9.3 Comportamiento esperado
Tres desenlaces (UI 609-626):
1. **Total**: ninguna finalidad del RAT obliga a conservar.
   1. Propaga primero la baja al maestro, ANTES de destruir nada (UI 676-679).
   2. Llama `TitularDeDatos::anonimizar()` y `purgarDatosSensibles()` (AP: `nombre` queda `'Anonimizado'`, por el
      fixture).
   3. Borra del disco `privacidad.disco_evidencia` los documentos del titular, incluidas las `acreditacion_path`
      (AP README, AcreditacionTest), y lo cuenta en el barrido.
   4. Pasa la solicitud a **Acogida**, con bitácora `supresion.aplicada`.
   5. Con `SupresionSoloLocal`, `propagacion->loAceptoElMaestro() === false` y trae un `motivo` no vacío. El panel
      avisa entonces «Supresión aplicada solo en este sistema».
2. **Parcial**: alguna finalidad obliga a conservar y otras no.
   1. No borra ningún dato.
   2. Cesa el tratamiento de `codigosQueCesan()` con un **bloqueo definitivo**.
   3. Pasa a **AcogidaParcial**, con bitácora `supresion.parcial`. `propagacion === null` y `total === false`.
3. **No procede**: todas las finalidades obligan a conservar.
   1. Lanza `SupresionNoProcede`, con un mensaje que cita la norma y el plazo.
   2. La solicitud queda **sin resolver**. UI dice «EN TRÁMITE», así que [DUDA] `aplicar` podría pasar
      Recibida→EnTramite aun cuando falla. El panel no la convierte en rechazo.

Otras reglas:
- Fundamento en blanco → `ResolucionInvalida` («El módulo no suprime sin él»).
- Tipo distinto de Supresion, estado resuelto o titular ausente → [INFERIDO] `ResolucionInvalida`.
- Maestro que rechaza → `SupresionNoPropagada` o `RequestException`, sin tocar nada local.
- Cualquier otra falla después de la baja: la transacción revierte la BD, pero ni la baja en el maestro ni el
  borrado de archivos se deshacen (UI 681-690). Bitácora `supresion.fallida` [INFERIDO].

### 9.4 Casos
1. Titular sin finalidades que obliguen a conservar y `PropagaSupresion` enlazado a `SupresionSoloLocal`:
   `aplicar($s, 'f')` → `total === true`, titular anonimizado, estado Acogida, 1 entrada `supresion.aplicada`,
   `propagacion->loAceptoElMaestro() === false` y `propagacion->motivo` no vacío.
2. Con una `acreditacion_path` existente en el disco de evidencia → tras la total, el archivo ya no existe y
   `barrido->archivosSuprimidos >= 1`. Con una ruta inexistente → `archivosNoEncontrados >= 1`.
3. Finalidad A con retención legal vigente y finalidad B sin ella → `total === false`, `propagacion === null`,
   `evaluacion->codigosQueCesan() === ['B']`, `normasQueImpiden()` con la clave `'A'`, estado AcogidaParcial y
   ningún dato del titular modificado.
4. Todas las finalidades con retención → `SupresionNoProcede` cuyo mensaje contiene la norma. El estado no es
   resuelto y los datos quedan intactos.
5. `aplicar($s, '')` → `ResolucionInvalida`.
6. Propagador que rechaza → `SupresionNoPropagada`, titular intacto y archivos intactos.

---

## 10. `ExportacionDeDatos`

### 10.1 Ubicaciones
UI:SolicitudResource.php:872-893; AP ExpedienteController.php:43-46. Test: AP CicloArcopTest (descarga,
`$this->mock(ExportacionDeDatos::class)`).

### 10.2 Superficie
- `app(ExportacionDeDatos::class)->paraSolicitud(Solicitud $s): array`. El resultado se pasa a
  `json_encode(..., JSON_THROW_ON_ERROR)`, así que tiene que ser JSON-serializable.
- Hay otra entrada, `paraTitular(...)`, citada en UI 841-845 («no por `paraTitular()`… sería un IDOR sin
  rastro»). No se usa.
- **La clase no puede ser `final`**: AP la mockea con Mockery (`shouldReceive('paraSolicitud')->andReturn([...])`).
- Excepciones: UI captura `ResolucionInvalida`.

### 10.3 Comportamiento
- Exige una solicitud con identidad verificada. [INFERIDO] Exige también que proceda la copia (ver
  `EntregaDeCopia`); si no, lanza `ResolucionInvalida`.
- Devuelve el expediente del titular. Contiene al menos `TitularDeDatos::exportarDatosPersonales()` [INFERIDO];
  la estructura exacta es [DUDA].
- Escribe la bitácora `datos.exportados` (UI 843-844).
- **No** sella la solicitud: el estado no cambia (UI 846-847).
- Funciona sobre una solicitud Recibida, sin `tomar()` (AP descarga justo después de recibir).

### 10.4 Casos
1. Acceso Recibida y verificada → array no vacío, 1 entrada `datos.exportados` y estado intacto.
2. Solicitud Rechazada → `ResolucionInvalida`.
3. Solicitud de Supresión → `ResolucionInvalida`.

---

## 11. `Privacidad\Ciclo\*` (reglas compartidas entre paneles)

Todas son clases sin estado, con métodos **estáticos**, salvo `AlcanceDelCese` (instancia) y los enums.

### 11.1 `SeparacionDeFunciones`
- Uso: UI:SolicitudResource.php:1022; AP AccionesController:55.
- `SeparacionDeFunciones::advertencia(Solicitud $s, int|string|null $usuarioId): ?string`.
- Devuelve texto cuando `$s->user_registro_id == $usuarioId` (quien resuelve fue quien recibió) y `null` en otro
  caso. Es un aviso, **no una prohibición** (UI 1010-1018). El texto contiene «Esta solicitud la recibiste tú» (AP
  CicloArcopTest:132).
- [INFERIDO] Con `$usuarioId === null` o `user_registro_id === null` devuelve `null`.
- Casos: el mismo usuario → string que contiene «Esta solicitud la recibiste tú»; otro usuario → `null`.

### 11.2 `ResultadosDisponibles`
- Uso: UI 910-918; AP AccionesController:56-57, 76-78.
- `para(TipoDeSolicitud $t): array<string, string>`: las claves son `EstadoDeSolicitud->value` (AP valida
  `in:` con las claves y hace `EstadoDeSolicitud::from`) y los valores son etiquetas.
- `nota(TipoDeSolicitud $t): ?string`: explica por qué faltan opciones.
- Reglas:
  - `para(Rectificacion)` y `para(Supresion)` → solo `['rechazada' => …]`.
  - Acceso, Oposición y Portabilidad → `acogida`, `acogida_parcial` y `rechazada`. [INFERIDO]
  - Nunca incluye `recibida` ni `en_tramite`.
  - `nota()` no es `null` para Rectificación y Supresión [INFERIDO] (remite a la acción propia).
- Casos: `array_keys(para(Rectificacion)) === ['rechazada']`; `'acogida' ∉ para(Supresion)`;
  `array_keys(para(Acceso))` contiene `'acogida'`.

### 11.3 `PreviaDeSupresion`
- Uso: UI 706-715; AP AccionesController:58 (solo cuando la acción es `suprimir`).
- `de(Solicitud $s): ?string`: explicación de solo lectura de hasta dónde llega el derecho. Usa
  `Supresiones::evaluar()`, cita normas y plazos y **no escribe nada**. AP CicloArcopTest: tras ver la página, el
  estado sigue Recibida y el titular sigue existiendo.
- `antesDeSuprimir(Solicitud $s, int|string|null $usuarioId): string` = la previa más la advertencia de separación
  de funciones si corresponde. Nunca devuelve `null`.
- [INFERIDO] `de()` devuelve `null` cuando la solicitud no es de supresión o no hay titular.
- Casos: llamar `de()` no crea filas en la bitácora ni cambia el estado; para una supresión con titular devuelve
  string no vacío; `antesDeSuprimir` con el mismo usuario que registró contiene la advertencia.

### 11.4 `PlazoLegal` y `EstadoDePlazo`
- Uso: UI 1062-1076; AP SolicitudesController:83, index.blade.php:77, show.blade.php:22, Semaforo.php.
- `PlazoLegal::de(Solicitud $s): EstadoDePlazo`.
- `EstadoDePlazo`: enum con **exactamente** `Resuelta`, `Vencida`, `PorVencer` y `EnPlazo` (dos `match`
  exhaustivos), con `->etiqueta(): string`.
- Reglas:
  - estado resuelto → `Resuelta`, sin importar la fecha;
  - pendiente y `vence_en` pasado → `Vencida`;
  - pendiente y `vence_en` dentro de 5 días → `PorVencer` [INFERIDO];
  - en otro caso → `EnPlazo`.
  - Coherente con los scopes de 2.3.
- Casos:
  - Recibida con vence ayer → `Vencida`.
  - Recibida con vence en 2 días → `PorVencer`.
  - Recibida con vence en 20 días → `EnPlazo`.
  - Acogida con vence ayer → `Resuelta`.
  - Cada caso tiene `etiqueta()` no vacía y distinta.

### 11.5 `EtiquetaDeTitular`
- Uso: UI 302, 1086, 1097; AP RecepcionController:125, index/show.blade.php; AP `tests/Fixtures/BuscadorDeVecinos.php`.
- `de(?TitularDeDatos $t): ?string` = `"{titularNombre()} ({titularDocumento()})"`. UI PanelArcopTest:139 espera
  `'Ana Reyes Soto (Padrón 12345)'` con `titularDocumento() === 'Padrón 12345'`. El documento va tal cual, sin
  formato de RUT (UI 291-298). `null` → `null`.
- `deLaSolicitud(Solicitud $s): string`: igual que `de($s->titular)` cuando hay titular. Cuando está huérfano
  (anonimizado, `titular_id` null) devuelve un texto fijo que lo dice. [DUDA] Literal; nunca string vacío.
- `estaAnonimizada(Solicitud $s): bool`: `titular_id` null (UI 1078-1087).
- Casos: titular «Ana», documento «X» → `de === 'Ana (X)'`; `de(null) === null`; solicitud con
  `titular_id = null` → `estaAnonimizada === true` y `deLaSolicitud` no vacío.

### 11.6 `EntregaDeCopia`
- Uso: UI 862; AP ExpedienteController:32-36, show.blade.php:61-68.
- `procede(Solicitud $s): bool`; `porQueNo(Solicitud $s): ?string`, que es `null` si y solo si procede.
- Procede cuando se cumplen las tres condiciones de UI 853-858:
  1. `tipo ∈ {Acceso, Portabilidad}`;
  2. `estado !== Rechazada`;
  3. titular vigente (no anonimizado).
- El motivo para un tipo sin derecho contiene «solo el acceso y la portabilidad» (AP CicloArcopTest:200).
- AP usa `porQueNo` como texto del 403.
- Casos: Acceso Recibida → `procede === true` y `porQueNo === null`; Supresión → `false` y el motivo contiene «solo
  el acceso y la portabilidad»; Acceso Rechazada → `false` con motivo; Acceso con titular anonimizado → `false`.
  [DUDA] ¿Acogida o AcogidaParcial siguen permitiendo descargar? Según la regla deducida, sí.

### 11.7 `AlcanceDelCese`
- Uso: UI `PanelArcopPlugin.php:219-227`, UI:SolicitudResource.php:513, 531-533; AP AccionesController:96, 159-162.
- `new AlcanceDelCese(?string $texto)`: AP le pasa `config('arcop-panel.alcance_del_cese')`, que puede ser `null` o
  string. UI le pasa `?string`.
- `texto(): string`: el texto declarado, o un aviso por defecto que contiene «no declaró» (UI PanelArcopTest:280).
  El aviso por defecto vive en el paquete para que los dos paneles digan lo mismo (UI 211-218).
- `efectoSobreElBloqueo(TipoDeSolicitud $tipo, EstadoDeSolicitud $resultado): string`: qué pasó con el bloqueo
  según el tipo y el resultado.
  - Oposición acogida → el bloqueo queda definitivo y el texto incluye `texto()`. UI PanelArcopTest:283-298: con
    texto declarado, el aviso contiene ese texto; sin declarar, contiene «no declaró» y no contiene la frase de cese.
  - Tipos sin bloqueo → [INFERIDO] frase neutra o vacía. [DUDA] ¿Puede devolver `''`? AP lo concatena tras «. ».
- [DUDA] ¿String en blanco (`''`, `'  '`) cuenta como no declarado? Conviene que sí (`env()` vacío da `''`).
- Casos: `(new AlcanceDelCese(null))->texto()` contiene «no declaró»; `new AlcanceDelCese('Deja de emitir X')`
  con `efectoSobreElBloqueo(Oposicion, Acogida)` contiene «Deja de emitir X»; `new AlcanceDelCese(null)` con
  `efectoSobreElBloqueo(Oposicion, Acogida)` contiene «no declaró».

### 11.8 `ResumenDeSupresion`
- Uso: AP AccionesController:127-129. UI explica por qué **no** lo usa (UI 731-742).
- `ResumenDeSupresion::de(ResultadoDeSupresion $r)`: objeto con `titulo(): string` y `cuerpo(): string`.
- Hoy distingue dos desenlaces, total y parcial. UI pide como evolución que distinga tres: el maestro aceptó, el
  maestro rechazó, y nadie habló con el maestro (con el motivo). [DUDA] Si la reescritura debe incorporarlo ya.
- Casos: un resultado total → título que dice «suprimida/aplicada» [INFERIDO]; un resultado parcial → título
  distinto, que no afirma que se borró nada.

---

## 12. `DiscoEvidenciaNoConfigurado`

- Uso: UI:SolicitudResource.php:254-267 (el consumidor la **instancia**: `new DiscoEvidenciaNoConfigurado(string
  $mensaje)`); UI PanelArcopTest:353-366 (`toThrow(DiscoEvidenciaNoConfigurado::class, 'PRIVACIDAD_DISCO_EVIDENCIA')`).
- La lanza también `Bitacora::resolverDisco()` del paquete en el extremo de la supresión (UI 249-251).
- Superficie: clase concreta, no abstracta, con un constructor compatible con `(string $message)`. [INFERIDO]
  Extiende `RuntimeException`.
- Regla: un `privacidad.disco_evidencia` null o en blanco (tras `trim`) **no** cae a un disco por defecto.
- Casos: `new DiscoEvidenciaNoConfigurado('m')` → `getMessage() === 'm'`; suprimir con
  `privacidad.disco_evidencia = null` → `DiscoEvidenciaNoConfigurado` (vía `Bitacora::resolverDisco`) [INFERIDO].

---

## 13. Config, tablas, eventos y provider que asumen los consumidores

### Config `privacidad.*`
La fusiona el paquete con `mergeConfigFrom`. CF `config/privacidad.php` solo sobreescribe `sistema`.

| Clave | Env | Default esperado | Uso |
|---|---|---|---|
| `privacidad.sistema` | `PRIVACIDAD_SISTEMA` | [DUDA] `null` o `''` | Aísla filas de solicitudes y bitácora. Sin valor, la bandeja sale vacía (AP README:78) |
| `privacidad.plazo_respuesta_dias` | [DUDA] | 30 [INFERIDO: UI no la fija y su test usa 30 días] | `vence_en` |
| `privacidad.disco_evidencia` | `PRIVACIDAD_DISCO_EVIDENCIA` | `null`, sin default (UI 245-247) | Documentos de acreditación y su borrado |

### Tablas
- `privacidad_solicitudes`: ver 2.2.
- `privacidad_bitacora` (dueño: otro contrato). Columnas que usa ARCOP:
  - `id`, `sistema`, `evento`;
  - `datos` JSON con `solicitud_id` (AP filtra `datos->solicitud_id`; su migración opcional genera
    `solicitud_ref` desde `$.solicitud_id`);
  - `ocurrido_en`;
  - `titular_type` y `titular_id` (morph que la anonimización suelta).
- Las migraciones de estas tablas tienen que cargarse con el `HefestoSharedServiceProvider` (`loadMigrationsFrom`):
  las suites de AP y UI solo cargan sus fixtures y aun así usan las dos tablas. [INFERIDO]

### Eventos de bitácora del ciclo ARCOP
Los literales salen de AP `EtiquetaDeEvento` y de los tests:
- `solicitud.registrada`, `solicitud.acogida`, `solicitud.acogida_parcial`, `solicitud.rechazada`;
- `bloqueo.aplicado`, `bloqueo.levantado`, `bloqueo.definitivo`;
- `datos.exportados`, `informacion.entregada` [DUDA: quién lo emite];
- `rectificacion.aplicada`, `rectificacion.fallida`;
- `supresion.aplicada`, `supresion.parcial`, `supresion.fallida`;
- `retencion.aplicada` (barrido de retención, que anula `titular_id`).

Toda entrada ligada a una solicitud lleva `datos.solicitud_id`. Los eventos `arcop.*` los escribe el panel AP, no
el paquete.

### Provider
- `Hefesto\Shared\HefestoSharedServiceProvider` (AP `tests/TestCase.php`) registra la config y las migraciones y
  resuelve `Solicitudes`, `Rectificaciones`, `Supresiones` y `ExportacionDeDatos` por el contenedor.
- [INFERIDO] **No** enlaza `VerificadorIdentidad` ni `BuscaTitulares`: AP enlaza fallbacks que lanzan error solo si
  no están enlazados.
- [DUDA] Si enlaza `PropagaSupresion` por defecto. AP lo enlaza explícitamente a `SupresionSoloLocal`, CF y SC no
  enlazan nada.

### Permisos
Los nombres de permiso son del panel, no del paquete (`view_any_solicitud`, `create_solicitud`,
`resolver_solicitud_arcop`). El paquete no impone Gate ni policy sobre `Solicitud`. CF y SC tienen un
`App\Policies\SolicitudPolicy` que solo necesita que exista la clase `Hefesto\Shared\Privacidad\Modelos\Solicitud`
(UI 105-124 explica que no se autodescubre).

---

## 14. Dudas abiertas, en orden de impacto

1. **Defaults del contenedor.** CF y SC montan el panel sin enlazar `VerificadorIdentidad` ni `PropagaSupresion`.
   ¿El paquete trae defaults? Si no, ¿la recepción y la supresión de CF/SC fallan hoy?
2. **Jerarquía de excepciones.** Que todas extiendan `SolicitudRechazada` es inferido de AP. Es crítico: si no, AP
   responde 500.
3. **Régimen NNA.** Umbral de edad, si distingue tramos, y el caso de `Solicitante` para representante legal (nombre
   y valor).
4. **Valores string** de `TipoDeSolicitud`, `Recibida` y `EnTramite`. En BD quedan filas compartidas por todo el
   ecosistema, así que cambiar un valor rompe datos existentes. Hay que fijarlos contra los datos de producción, no
   contra la implementación vieja.
5. ¿`tomar()` escribe bitácora y/o quién tomó el caso? AP dice «a tu nombre».
6. ¿El servicio impide `acoger()` directo sobre rectificación o supresión, o solo lo filtra
   `ResultadosDisponibles`?
7. `SupresionNoProcede`: ¿deja la solicitud en Recibida o la pasa a EnTramite?
8. Umbral de `PorVencer` (5 días) y si es inclusivo; días corridos vs hábiles (los tests usan días corridos).
9. `esAcogida()` sobre `AcogidaParcial`.
10. Firma de `PropagaSupresion` y estructura del objeto `propagacion` (`noCorrespondia`, `motivo`, la aceptación).
11. `ResumenDeSupresion` con tres desenlaces (lo pide UI) o con los dos actuales.
12. `AlcanceDelCese` con un string en blanco: ¿cuenta como no declarado?
13. Estructura del array que devuelve `ExportacionDeDatos::paraSolicitud`.
