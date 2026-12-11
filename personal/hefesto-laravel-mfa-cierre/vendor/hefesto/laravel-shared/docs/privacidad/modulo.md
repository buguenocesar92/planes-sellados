# Módulo Privacidad (Ley 21.719)

Manual del módulo `Hefesto\Shared\Privacidad`: registro de actividades de
tratamiento, consentimiento por finalidad, derechos ARCOP con control de plazo,
retención con supresión efectiva y registro de brechas.

Vuelta al [README](../../README.md).

Cubre el registro de actividades de tratamiento, el consentimiento por
finalidad, los derechos ARCOP con control de plazo, la retención con supresión
efectiva y el registro de brechas.

## El núcleo del ciclo ARCOP (`Hefesto\Shared\Privacidad\Ciclo`)

Las reglas del ciclo ARCOP que ANTES vivían dentro del panel de Filament
(`SolicitudResource`, en `hefesto/laravel-ui`). Están acá porque tienen consecuencia
legal y hay más de un panel: el de Filament y el de Blade
(`hefesto/laravel-arcop-panel`). Dos implementaciones de la misma regla divergen, y
divergir acá es certificarle por escrito a un titular algo que no ocurrió.

Ninguna devuelve presentación: entregan un enum o un objeto de hechos, y cada
panel elige el color y la redacción.

| Clase | Qué decide |
|---|---|
| `PlazoLegal` / `EstadoDePlazo` | El semáforo de plazo. `PlazoLegal::DIAS_POR_VENCER` es el umbral único, y `Solicitud::scopePorVencer()` lo toma de ahí. Una solicitud resuelta no tiene plazo. |
| `SeparacionDeFunciones` | Si quien va a resolver es quien recibió. Es aviso, no prohibición. Quién resuelve llega por parámetro, no de `auth()`. |
| `ResultadosDisponibles` | Con qué resultados se puede cerrar a mano cada tipo. Una rectificación y una supresión solo se pueden **rechazar** a mano: acogerlas es ejecutar la acción que escribe y propaga. |
| `EtiquetaDeTitular` | Cómo se nombra al titular, distinguiendo caso anonimizado, titular huérfano y titular vivo. |
| `AlcanceDelCese` | Qué deja de hacer el sistema con un bloqueo vigente, y qué le pasa al bloqueo según cómo se resolvió (acoger una **oposición** lo vuelve definitivo, no lo levanta). Sin declarar, dice que no se declaró. |
| `PreviaDeSupresion` | Hasta dónde llega el derecho **antes** de tocar nada. No escribe. |
| `ResumenDeSupresion` | Los hechos de una supresión: total o parcial, archivos borrados, rutas sin archivo, y si el registro externo aceptó la baja. Suprimir local ≠ salir de todos los registros. |

El contrato `BuscaTitulares` también vive acá
(`Hefesto\Shared\Privacidad\Contratos\BuscaTitulares`): se movió desde
`Hefesto\Ui\Filament\Privacidad\Contratos`, donde un panel sin Filament no lo
podía implementar. En `hefesto/laravel-ui` queda un alias deprecado que lo extiende, así que
un adoptante que ya lo implementaba no se rompe.

Quien implemente el buscador tiene dos obligaciones que el módulo no puede
imponer por código: **mínimo de caracteres y resultados acotados**. Ese buscador
es la superficie por donde se puede enumerar la base de clientes completa.

## Titulares con clave no numérica

`titular_id` es **texto** (64) en las tablas del módulo, no un entero. Nació
entero porque los primeros sistemas identifican a la persona por un id
autoincremental; otros usan el RUT como clave primaria y MariaDB
truncaba «11111111-1» a 11111111 al escribirlo: la solicitud quedaba apuntando a
un titular que no era el que vino al mesón.

Un número sigue cabiendo, así que **ningún sistema que ya guarde ids numéricos
cambia de comportamiento**. Lo único que cambia es el tipo que devuelve PHP:

```php
$solicitud->titular_id === $persona->id   // antes true, ahora FALSE ('1' !== 1)
$solicitud->titular_id == $persona->id    // true
```

Si un sistema compara con `===` contra un id numérico, hay que castear. En el
propio módulo no queda ninguna comparación así.

La migración repone los guardias de inmutabilidad después de cambiar el tipo:
en SQLite un `change()` reconstruye la tabla y **se lleva los triggers**, o sea
que dejaría la evidencia legal sin protección en silencio. MariaDB no tiene ese
problema.

## Texto libre cifrado en reposo

Las columnas de prosa del módulo van **cifradas con la APP_KEY del sistema**
(`CifradoCast`, el `encrypted` de Laravel con tolerancia a las filas viejas):

| Tabla | Columnas |
|---|---|
| `privacidad_solicitudes` | `detalle`, `fundamento_resolucion`, `verificacion_identidad` |
| `privacidad_bloqueos` | `motivo`, `levantado_motivo` |

Son lo que dicta el titular («mi RUT es…, vivo en…», a veces un
diagnóstico), el RUN con que acreditó su identidad, la respuesta escrita y los
motivos que dicta un operador nombrando a la persona o a un familiar.

Qué cambia para un adoptante:

- **La APP_KEY pasa a ser parte de la evidencia.** Rotarla sin recifrar deja
  ilegible el expediente ARCOP: `Solicitud->detalle` lanza `DecryptException`.
  Respaldar la clave junto con la base (en el gestor de secretos), y si hay que rotarla,
  hacerlo con `APP_PREVIOUS_KEYS` de Laravel, que el cast respeta.
- **Las filas escritas antes de cifrar se siguen leyendo en claro**, sin
  fallar: el cast reconoce un valor cifrado por la forma de su payload y lo
  que no la tiene lo devuelve tal cual. Un payload cifrado que no valida su
  MAC (otra clave, fila manipulada) sí truena, como debe. Para cifrar lo que
  ya está escrito:

  ```bash
  php artisan privacidad:cifrar-texto-libre            # simulación: cuántas filas
  php artisan privacidad:cifrar-texto-libre --ejecutar
  ```

  Es idempotente: lo ya cifrado no se toca. Correrlo una vez después de
  migrar; no está agendado ni es automático a propósito, porque reescribe
  filas con la clave del sistema.
- **La migración cambia `verificacion_identidad` de JSON a LONGTEXT.** MariaDB
  ≥ 10.4.3 le agrega solo `CHECK (json_valid())` a las columnas JSON, y un
  valor cifrado no es JSON: la primera escritura fallaría en producción con la
  suite en verde (SQLite no tipa). La migración comprueba que la restricción no
  haya sobrevivido y falla con un mensaje claro si sobrevivió.
- **Los `update()` masivos no pasan por los casts.** `Bloqueo::query()
  ->update(['motivo' => …])` escribe en claro con el cast declarado y sin que
  nada avise. Dentro del paquete se cifra con `CifradoCast::cifrar()`; un
  adoptante que escriba esas columnas por builder tiene que hacer lo mismo, y
  el que las lea por `DB::table()` tiene que descifrar con
  `CifradoCast::descifrar()`. Buscar con `LIKE` sobre esas columnas ya no
  funciona: es el precio del cifrado.
- **Tope útil:** las columnas TEXT admiten 65.535 bytes y el cifrado agrega
  ~40 % más ~200 bytes, así que el texto más largo que cabe ronda los 46 KB.

## Instalar en un sistema

```bash
composer update hefesto/laravel-shared
php artisan migrate
php artisan vendor:publish --tag=privacidad-config
php artisan vendor:publish --tag=privacidad-stubs
```

En el `.env`:

```
PRIVACIDAD_SISTEMA=clientes
PRIVACIDAD_PLAZO_RESPUESTA_DIAS=30
PRIVACIDAD_PLAZO_NOTIFICACION_BRECHA_DIAS=3
PRIVACIDAD_DISCO_EVIDENCIA=local
PRIVACIDAD_RESPONSABLE="Empresa Ejemplo SpA"
PRIVACIDAD_CONTACTO=privacidad@example.com
PRIVACIDAD_DELEGADO=
PRIVACIDAD_RETENCION_HORA=03:30
```

`PRIVACIDAD_RETENCION_HORA` es **paso obligatorio de adopción**, sin default.
Con ella, el paquete agenda `privacidad:aplicar-retencion --ejecutar` a esa hora
todos los días, con `withoutOverlapping()` y `onOneServer()`. Sin ella no se
agenda nada, y eso también es a propósito: instalar un paquete no puede poner a
correr un destructivo en todos los sistemas que lo instalan. Lo que se midió en la adopción real es
el otro lado del mismo problema: el módulo quedó instalado, migrado, sembrado y
con los contratos enlazados, y `schedule:list` no listaba ninguno de sus
comandos — la obligación legal de suprimir dependía de que alguien se acordara
de tipear el comando. Comprobar con `php artisan schedule:list` después de
adoptar.

`PRIVACIDAD_DISCO_EVIDENCIA` es **paso obligatorio de adopción**, sin default:
tiene que nombrar el disco donde ESTE sistema guarda los documentos cuyas
rutas le pasa al módulo (`Solicitudes::acoger($respuestaPath)` y
`Consentimientos::otorgar(['evidencia_path' => …])`). El módulo nunca los
escribió —solo los borra al anonimizar—. Dejarla en blanco o apuntada a un
disco que no existe **hace fallar la anonimización** apenas encuentra un
documento que borrar (`DiscoEvidenciaNoConfigurado`): es a propósito: cuando la clave
tenía un default ('local'), una declaración vacía o ausente caía ahí en
silencio. Lo que SIGUE sin poder detectar el módulo por su cuenta es un
nombre de disco que resuelve pero no es donde viven los documentos: ese caso
no truena, y se ve mirando la constancia `retencion.constancia` de la
corrida: `archivos_no_encontrados` alto con `archivos_suprimidos` en cero.

## Lo que cada sistema debe aportar

| Contrato | Obligatorio | Qué resuelve |
|---|---|---|
| `TitularDeDatos` | Sí | Cómo se exporta, purga y anonimiza a una persona, qué campos (`camposRectificables()`) puede corregir mediante el derecho de rectificación —no es un cheque en blanco sobre todo el registro— y su fecha de nacimiento (`fechaNacimientoTitular()`), de la que depende el régimen reforzado de NNA |
| `ResuelveTitularesVencidos` | Sí | Desde cuándo se trata a un titular bajo cada finalidad. Decía «solo si hay retención» y ya no alcanza: `Supresiones` lo consulta para saber si el plazo de una finalidad por función legal todavía corre para el titular que pide la supresión. Con el enlace por defecto (`NingunTitularVencido`) nadie está vencido nunca, así que un sistema sin resolvedor **no puede acoger ninguna supresión a petición** sobre finalidades por función legal |
| `VerificadorIdentidad` | Por convención | Cómo se acredita que el solicitante es el titular. El paquete **no lo resuelve del contenedor**: `Solicitudes::registrar()` recibe un `ResultadoVerificacion` ya construido. Es el código que llama —la acción del panel, el canal de atención— el que debe verificar con él antes de registrar; implementarlo y no usarlo no protege nada |
| `PropagaSupresion` | **Sí** (una de las dos formas) | Qué debe pasar en el registro externo (CRM, maestro de clientes) cuando este sistema suprime a un titular. Sin enlace, `AplicarRetencion` y `Supresiones` **se niegan a ejecutar** —la misma exigencia, en una sola clase (`PropagacionDeSupresion`), para que las dos no puedan divergir—. Un sistema que no replica a ningún registro externo lo declara enlazando `SupresionSoloLocal`. Mismos requisitos que `PropagaRectificacion`: síncrono, `rechazada()` o lanzar significan «no se propagó», y entonces no se destruye nada local |
| `PropagaRectificacion` | Solo si replica a un registro externo | Que la rectificación no la pise la próxima sincronización. **Debe ser síncrono**: tiene que conocer la respuesta del registro externo antes de devolver. Despachar un job en cola y devolver `aceptada()` no es una implementación válida —informa éxito antes de que el registro externo haya visto nada—. `rechazada()` o lanzar significan lo mismo: no se propagó |

Los dos contratos de propagación devuelven un `ResultadoDePropagacion`, no un
`bool`. Ver [más abajo](#propagar-a-otro-registro-tiene-tres-respuestas-no-dos) por
qué, y qué respuesta corresponde en cada caso.
| `RegistroDeEvidencia` | No | Sustituir la bitácora propia por la del sistema |

Además, cada sistema siembra sus finalidades: es donde declara qué trata, con
qué base y por cuánto tiempo.

## Acreditar QUÉ texto leyó el titular

El módulo no muestra nada: cada sistema pinta el texto en su formulario. Lo que
el módulo guarda es a qué **fila exacta** de `privacidad_textos` se consintió,
en `privacidad_consentimientos.texto_id`. Hay que pasársela:

```php
// Al pintar el formulario:
$texto = app(Textos::class)->vigente('consentimiento_difusion');

// Al guardarlo — con la MISMA fila que se pintó (o su id, que es lo que
// vuelve del request):
app(Consentimientos::class)->otorgar($persona, $finalidad, MedioDeConsentimiento::Web, [
    'texto' => $texto,                       // o 'texto' => $request->integer('texto_id')
    'evidencia_path' => $rutaDelPdfFirmado,  // opcional
    'ip' => $request->ip(),
]);
```

**Si no se pasa `texto`, la fila queda con `texto_id` en null**: el
consentimiento existe y es válido, pero no puede acreditar qué versión leyó la
persona. Es el estado de los consentimientos en papel anteriores a esta tabla, y
el módulo no lo inventa por nadie. Un sistema que nunca pase la opción tendrá
todos sus consentimientos así, que es exactamente lo que una fiscalización
pregunta.

Por qué la **fila** y no el código del texto: entre que el formulario se
renderiza y que el funcionario lo guarda, otro funcionario puede publicar una
versión nueva. Resolver el código al escribir dejaba el consentimiento apuntando
a un texto que el titular nunca vio —prueba falsa, peor que no tener ninguna—.
Por eso `otorgar()` **rechaza** con `OpcionInvalida` las opciones viejas
`codigo_texto` y `version_texto` en vez de ignorarlas, y rechaza con
`TextoNoPublicado` un `texto` que no existe o que es de otro sistema, en vez de
guardar null en silencio. Un texto con la vigencia ya cerrada **sí** se acepta:
es justamente el caso de arriba.

`version_texto` queda como columna muerta: sigue en la tabla por las filas
anteriores a `texto_id`, el módulo ya no la escribe y no la acepta. Dos registros
del mismo hecho, uno de ellos sin nada que lo respalde, terminan en que se
consulta el equivocado.

`Informaciones::registrar()` admite la misma opción, por la misma ventana:

```php
app(Informaciones::class)->registrar($persona, 'aviso_recoleccion', MedioDeConsentimiento::Web, [
    'texto' => $texto,
]);
```

Sin la opción, resuelve el vigente al escribir (cómodo cuando mostrar y sellar
ocurren en la misma petición; con la ventana abierta si no).

## Quien actúa por otro tiene que acreditarlo

Cuando `otorgado_por` (consentimiento) o el `Solicitante` (solicitud ARCOP) no es
el propio titular, hay que acompañar el documento que acredita la representación
—certificado de nacimiento, sentencia de cuidado personal, mandato—:

```php
app(Consentimientos::class)->otorgar($nna, $finalidad, MedioDeConsentimiento::FirmaPapel, [
    'otorgado_por' => Solicitante::RepresentanteLegal,
    'acreditacion_path' => 'acreditaciones/certificado-nacimiento-11111111.pdf',
]);

app(Solicitudes::class)->registrar(
    $nna, TipoDeSolicitud::Acceso, $detalle, $verificacion,
    Solicitante::RepresentanteLegal,
    'acreditaciones/certificado-nacimiento-11111111.pdf',
);
```

Sin esa ruta se rechaza con `RepresentacionNoAcreditada`. Antes bastaba con
elegir la opción en un desplegable, y la fila afirmaba una representación que
nadie podía mostrar.

Alcance exacto de la exigencia: el módulo comprueba que **haya una ruta no
vacía**. No comprueba que el archivo exista, ni que el documento diga lo que dice
ser, ni quién es el representante. La identidad del representante **no se
guarda** en estas tablas a propósito: las columnas que el barrido de
anonimización conserva se conservan por ser categóricas, y un nombre ahí rompe
ese argumento. Vive en el documento, que se borra del disco al anonimizar como
el resto (`acreditacion_path` está en el barrido).

## Régimen reforzado de niños, niñas y adolescentes

Rige igual en los dos caminos, y esa simetría es el punto: durante un ciclo el
consentimiento tuvo régimen de edad y los derechos ARCOP no, con lo que el mismo
niño de 10 años no podía consentir que le publicaran una foto y sí podía
llevarse la copia íntegra de su registro —con datos de salud—, que le
acogieran una supresión que lo saca de un servicio del que su familia puede
depender, o presentar una rectificación que se propaga a otro registro.

- `Consentimientos::otorgar()` no acepta el consentimiento de un menor de edad.
- `Solicitudes::registrar()` no acepta **ninguno de los cinco derechos** ejercido
  por un menor de edad por sí mismo.

En ambos lo ejerce su representante legal (`Solicitante::RepresentanteLegal`),
acreditado con el documento (ver la sección anterior). Ni el propio titular ni un
apoderado —un menor no puede otorgar mandato—. La negativa es
`RepresentacionRequerida`.

**Ningún derecho ARCOP está exceptuado**, y es una decisión deliberada, no un
olvido: la frontera fina —qué puede ejercer personalmente un adolescente, sobre
qué tipo de dato— exige una lectura de la ley y su reglamento que el paquete no
puede zanjar por todos los sistemas que lo adoptan, y el lado elegido es el que no
entrega datos de salud de un menor a quien se presenta solo. La consecuencia —un
adolescente de 17 no puede pedir su propia copia sin su representante— queda
como decisión pendiente del responsable.

**Una fecha de nacimiento `null` no significa adulto**, significa que la edad no
está acreditada, y las dos entradas la rechazan con `EdadNoAcreditada`. Es el
mismo criterio de `Brecha::riesgo_alto`, donde `null` es «todavía sin evaluar».
Un sistema que devuelva siempre `null` en `fechaNacimientoTitular()` **no podrá
otorgar ningún consentimiento ni registrar ninguna solicitud ARCOP**: eso es
intencional, y se resuelve acreditando la fecha, no relajando la comprobación.
Ojo con lo segundo al planificar la adopción —registrar la solicitud es lo que
hace correr el plazo legal de respuesta, así que la negativa no puede quedar en
que el canal de atención despache a la persona: hay que acreditar la fecha y registrarla.

`EdadNoAcreditada` y `RepresentacionRequerida` son excepciones distintas porque
piden acciones distintas del funcionario: la primera, pedir el documento con la
fecha de nacimiento; la segunda, que venga el representante legal. Atraparlas
juntas devuelve al operador el consejo equivocado.

La comprobación solo corre para titulares que implementan `TitularDeDatos`, que
es a quienes se les puede preguntar la fecha. Y solo cubre los caminos de
`Consentimientos::otorgar()` y `Solicitudes::registrar()`: un adoptante que cree
filas de esas tablas a mano se la salta.

La mayoría de edad se calcula comparando **fechas de calendario** en
`config('app.timezone')` —la del responsable—, no instantes: quien devuelva la
fecha desde otro registro como `DateTimeImmutable` en UTC obtiene el mismo
resultado que quien la devuelve casteada por Eloquent. Lo que el módulo no puede
detectar es una fecha de nacimiento guardada con hora en otra zona: devolverla
como fecha (cast `date`) es lo que la mantiene bien.

La finalidad puede además cerrarse a los NNA con `admite_nna = false` en el RAT,
y entonces se rechaza con `FinalidadInvalida` aunque firme el representante
legal. El default es `true`, para no apagar retroactivamente finalidades que ya
vienen tratando menores.

## Atender un acceso o una portabilidad

```php
$datos = app(ExportacionDeDatos::class)->paraSolicitud($solicitud);
```

`paraSolicitud()` es la entrada a usar desde el panel: toma el titular de la
solicitud —que ya pasó por la verificación de identidad al registrarse—, rechaza
los tipos que no dan derecho a la copia y deja la entrega en `privacidad_bitacora`.
`paraTitular()` no verifica nada ni registra nada: cablearla a una acción que
recibe un id del request es un IDOR sin rastro.

## Atender una supresión: `Supresiones`, y por qué no es incondicional

```php
$resultado = app(Supresiones::class)->aplicar($solicitud, $fundamento, $respuestaPath);
```

Acoger una solicitud de supresión con `Solicitudes::acoger()` a secas sella la
fila como resuelta y **no suprime nada**. Eso no es un cabo suelto: es el peor
estado posible: la solicitud queda cerrada, el plazo legal deja de correr y el
responsable tiene constancia escrita de haber cumplido un derecho que no cumplió.
La entrada correcta es `Supresiones::aplicar()`.

Lo que ese servicio hace, y no es «borrar todo»: la supresión por retención es
unilateral —venció el plazo que el propio responsable declaró—, pero la supresión
a petición **es legítimamente rechazable**. Si el dato se trata por función
legal u obligación legal con norma habilitante y su plazo de conservación sigue
corriendo, el derecho no procede sobre esa finalidad. De ahí los tres
desenlaces:

| Situación | Qué hace | Estado de la solicitud |
|---|---|---|
| Ninguna finalidad obliga a conservar | Purga los sensibles, anonimiza, corta el vínculo con las cinco tablas del módulo y borra los documentos del disco | Acogida |
| Alguna obliga y alguna no | **No destruye nada**; deja un bloqueo definitivo por cada finalidad en que sí procede | Acogida parcial |
| Todas obligan a conservar | Lanza `SupresionNoProcede`, con la norma y el plazo en el mensaje | Queda **en trámite** |

**Con un RAT realista, la respuesta habitual es la del medio.** No es el caso de
borde: basta UNA finalidad fundada en el consentimiento, o una por función legal
sin `plazo_retencion_meses` declarado, o una cuyo plazo ya venció para este
titular, para que algo cese y la evaluación caiga en parcial. Montar el caso «no
procede» en los tests del módulo exigió desactivar finalidades del RAT sembrado.
O sea: lo que el canal de atención va a tener que saber explicar la mayoría de las veces
**no** es «sus datos fueron borrados» ni «no procede», sino «dejamos de
tratarlos para esto y esto, y estos otros se conservan por esta norma hasta esta
fecha». Un panel que solo contemple los dos extremos va a estar mal la mayor
parte del tiempo.

La tercera fila tampoco es un rechazo: `SupresionNoProcede` deja la solicitud
**en trámite** a propósito. Rechazar es una resolución fundada que le responde a
un titular y que firma una persona; escribirla desde el módulo sería inventar
su fundamento.

Tres cosas que hay que saber antes de cablearlo a un panel:

- **La acogida parcial es un cese, no un borrado parcial.** El módulo no sabe
  —no puede saber— qué columna del sistema adoptante pertenece a qué finalidad,
  así que borrar «lo de la finalidad que cesa» sería adivinar sobre datos que la
  norma manda conservar. Lo que deja son `privacidad_bloqueos` vigentes; que el
  tratamiento cese de verdad **depende de que el sistema los consulte**
  (`Bloqueos::vigente($titular, $finalidad)`), igual que cualquier otro bloqueo.
- **El módulo no rechaza por su cuenta.** Cuando no procede, truena y deja la
  solicitud en trámite: rechazar es una resolución fundada que le responde a un
  titular y que firma una persona. `Supresiones::evaluar($titular)` calcula lo
  mismo sin efectos, para que el panel pueda mostrarlo antes y el funcionario
  cite la norma en vez de inventarla.
- **El documento de respuesta se borra en la misma operación** cuando la
  supresión es total. Lleva los datos de quien pidió que los borraran;
  entregárselo al titular es del procedimiento, conservarlo contradiría la
  supresión.

Qué cuenta como «obliga a conservar»: finalidad activa + base de licitud que
exige norma habilitante + plazo declarado + ese plazo todavía corriendo para
**ese** titular, según el `ResuelveTitularesVencidos` del sistema. Con el enlace
por defecto (`NingunTitularVencido`) nadie está vencido nunca, así que un
sistema que no implementó el resolvedor no va a poder suprimir a nadie a
petición. Una finalidad por función legal **sin plazo declarado no impide**: en
el RAT ese null es ambiguo y `AplicarRetencion` ya lo lee como «no conserva a
nadie».

## Un bloqueo no detiene nada: el candado lo escribe el sistema adoptante

Es lo primero que hay que entender antes de cablear el módulo a un panel, y por
eso está acá y no en una nota al pie. `Bloqueos::vigente()` e
`impideCorregir()` son **consultas**. No hay scope global, no hay interceptor de
consultas, no hay nada que se meta entre el sistema adoptante y sus propias
tablas. El módulo escribe en `privacidad_bloqueos` que el tratamiento de una
persona está suspendido; **quien tiene que preguntarlo antes de usar el dato es
el adoptante**, en cada lugar donde lo usa.

Dicho sin suavizarlo: el estado por defecto de cualquier sistema que instale
este paquete es que **su panel acoja una oposición, la selle como resuelta,
escriba el bloqueo, y el sistema siga tratando el dato exactamente igual que
antes**. La solicitud queda cerrada, el plazo legal deja de correr, y el
responsable tiene constancia escrita de un cese que no ocurrió.

No es hipotético: el primer adoptante real estuvo exactamente así hasta que
construyó su propio candado (una clase `CeseDeTratamiento` con seis puntos de
guarda en su código). Todo sistema nuevo empieza en ese mismo punto.

**Paso obligatorio de adopción: el mapeo tratamiento → finalidad.** El módulo
no lo puede hacer por nadie —no sabe qué pantalla, qué exportación a CSV, qué
job por cron, qué endpoint ni qué notificación de otro repo pertenece a qué
finalidad del RAT—. Hay que escribirlo a mano, sistema por sistema:

1. Listar cada punto donde el sistema **usa** los datos del titular: pantallas
   que los exhiben, listados y buscadores, exportaciones, informes, cruces con
   otras bases, envíos de correo o SMS, jobs y comandos por cron, endpoints de
   API, decisiones automatizadas.
2. Para cada uno, decir a qué **finalidad declarada en el RAT** corresponde.
   Si no corresponde a ninguna, el hallazgo no es del bloqueo: es que el sistema
   está tratando datos para algo que nunca declaró.
3. Poner en cada uno la guarda: `Bloqueos::vigente($titular, $finalidad)` antes
   de usar el dato, e `impideCorregir($titular, $finalidad)` antes de
   escribirlo. Las dos devuelven `true` cuando hay bloqueo, o sea cuando **no**
   se puede.
4. Probarlo con un titular bloqueado de verdad, en el navegador, no en un test
   unitario del mapeo.

Las dos preguntas no son la misma, y confundirlas tiene una consecuencia
concreta:

| Método | Devuelve `true` cuando | Preguntarlo antes de |
|---|---|---|
| `vigente($titular, $finalidad)` | hay una suspensión que alcanza a esa finalidad | **usar** el dato: exhibirlo, exportarlo, cruzarlo, notificar, decidir |
| `impideCorregir($titular, $finalidad)` | lo mismo, salvo el bloqueo preventivo de una rectificación en trámite | **corregir** el dato: escribir la rectificación que el titular pidió |

Las dos devuelven `true` cuando **no** se puede: son «¿está bloqueado?», no
«¿puedo?».

Registrar una rectificación pone un bloqueo preventivo **sin finalidad**, o sea
sobre todas. Un adoptante que consultara `vigente()` antes de aplicar la
corrección se frenaría a sí mismo el cumplimiento del derecho que está
tramitando. `impideCorregir()` exceptúa exactamente ese caso —el bloqueo
preventivo de una rectificación en trámite— y nada más: no exceptúa la
oposición en trámite, ni los bloqueos definitivos, ni los puestos a mano, ni el
de una rectificación ya resuelta.

**Un bloqueo alcanza al sistema donde se presentó, no a todos.**
`privacidad_bloqueos` puede ser una tabla compartida por varios sistemas y
`vigente()` filtra por `privacidad.sistema`. Se eligió así porque cesar de más
le corta a un titular un servicio que el contrato o la ley obliga a dar, sobre
finalidades que nunca discutió y sin dejar rastro de haberse decidido; y porque
qué finalidad de un sistema corresponde a cuál de otro no hay dato en la
tabla del que deducirlo. Lo que el módulo sí ofrece es que no quede invisible:
`sistemasConBloqueoVigente($titular)` dice en qué otras ventanillas hay una
suspensión vigente sobre la misma persona, para que alguien decida qué
corresponde acá. Que el derecho ejercido ante el responsable opere en todas sus
ventanillas es **procedimiento del responsable**: hoy la vía es registrar la solicitud
en cada sistema donde el titular quiera que opere.

**Un bloqueo se levanta con `levantar($bloqueo, $motivo)`**, incluso si no nació
de una solicitud (uno puesto a mano, o el que crea `volverDefinitivos()` con la
bandera apagada). Exige decir por qué —reanudar es una decisión sobre alguien
que había obtenido el cese— y un sistema no puede levantar el bloqueo de otro.

## Resolver una oposición: acogerla NO levanta el bloqueo

Registrar una rectificación o una oposición pone un bloqueo preventivo mientras
se resuelve (`PRIVACIDAD_BLOQUEAR_DURANTE_SOLICITUD`). Qué pasa con ese bloqueo
al resolver depende de si el titular obtuvo el cese, y no es uniforme:

| Resolución | El bloqueo |
|---|---|
| Rechazada (cualquier tipo) | Se levanta: el tratamiento sigue, con fundamento |
| Rectificación acogida | Se levanta: corregido el dato, se reanuda |
| Oposición acogida o acogida parcial | **Se vuelve definitivo**: el tratamiento cesa |
| Supresión acogida parcialmente | Se mantienen los que puso `Supresiones` |

Acoger una oposición además **crea** el bloqueo si no había ninguno (bandera
apagada): sin eso, acogerla no tendría ningún efecto sobre el tratamiento. El
cese queda con el evento `bloqueo.definitivo` en la bitácora.

## Retención: se suprime a quien vencieron TODAS sus finalidades

`privacidad:aplicar-retencion` no anonimiza a quien venció en una finalidad:
anonimiza a quien venció en **todas** las finalidades activas con plazo del
sistema. Está dicho acá porque la versión anterior hacía lo otro y el efecto era
silencioso: recorría finalidad por finalidad y anonimizaba de inmediato, así que
el plazo más corto del RAT se llevaba puestos a los demás. En una corrida real,
`agenda_citas` (24 meses) anonimizó a **miles de personas** que `registro_base`
(120 meses) tenía que conservar; los plazos de 60 y 120 declarados a la autoridad
no operaban.

Lo que eso le exige al `ResuelveTitularesVencidos` de cada sistema: `vencidos()`
tiene que devolver, para cada finalidad, **a quien esa finalidad ya no
necesita** — tanto al que cumplió el plazo como al que esa finalidad nunca
alcanzó. Un resolvedor que devuelva solo a los que tienen historia bajo esa
finalidad (p. ej. solo quienes tuvieron citas, para `agenda_citas`) deja a los
demás fuera de la intersección y **no se los anonimiza nunca**. Falla del lado
seguro —conserva de más— pero es conservación indebida, y hay que revisarlo al
escribir el resolvedor.

La pantalla de confirmación (la simulación) muestra ahora tres números, porque
la tabla por finalidad sola era engañosa: sumaba más «titulares» que personas
sin decir que los conjuntos se superponen.

```
Los conjuntos por finalidad se superponen: la suma de la tabla NO es un total de personas.
Personas distintas alcanzadas: 20027
Se suprimirían: 2483 — solo quienes vencieron en TODAS las finalidades con plazo.
```

La evidencia de cada supresión (`retencion.aplicada`) y la constancia de la
corrida (`retencion.constancia`) llevan **todas** las finalidades consideradas
con su plazo, no la que venció primero.

La constancia se escribe **por lote** (`PRIVACIDAD_RETENCION_LOTE`, 100 por
defecto) y es **acumulada**: cada una lleva el total de la corrida hasta ese
punto, todas comparten un token `corrida`, y la última dice `completa: true`.
Se lee tomando la última de cada `corrida`; sumarlas cuenta dos veces a las
mismas personas. Existe así porque el `finally` que la escribía al cierre
protege contra excepciones pero no contra que maten el proceso: la corrida real
murió por timeout a los 10 minutos con miles de personas anonimizadas y **cero
constancias**. Si ninguna constancia de un `corrida` dice `completa`, esa corrida
no terminó.

## Supresión y sistemas que replican datos a otro registro (paso obligatorio de adopción)

Si el sistema adoptante replica a sus titulares hacia otro registro —un CRM
central, un maestro de clientes, un ERP— la anonimización local puede
**darle de alta** a la persona en ese otro registro: `purgarDatosSensibles()` y
`anonimizar()` terminan en `->save()`, y un observador `saved` que empuja el
registro hacia afuera envía primero a la persona **todavía íntegra** y después
una persona nueva `ANON-{id}`. La identidad real queda viva en el otro registro.

El paquete cierra lo que puede cerrar solo: `AplicarRetencion` y `Supresiones`
corren la purga y la anonimización dentro de `SupresionEnCurso`, una marca de
proceso que cualquier observador o job puede consultar.

Lo que **cada sistema** tiene que hacer, y sin esto la adopción no está completa:

1. **Guardar el observador.** La replicación no debe despacharse durante una
   supresión, ni para un registro ya anonimizado:

   ```php
   Cliente::saved(function (Cliente $c): void {
       if (SupresionEnCurso::activa() || str_starts_with((string) $c->documento, 'ANON-')) {
           return; // la supresión no replica: se propaga aparte
       }

       ReplicarCliente::dispatch($c->id);
   });
   ```

   Si el job se construye dentro de la supresión y se ejecuta después, la marca
   tiene que viajar con el job (leerla al construirlo, no en `handle()`).

2. **Enlazar `PropagaSupresion`.** Es lo que decide qué le llega al otro
   registro cuando alguien ejerce su derecho de supresión. Las dos respuestas
   obvias son incorrectas: no mandar nada deja la identidad viva allá (y al
   responsable certificando una supresión que no ocurrió), y mandar la persona
   anonimizada crea un `ANON-{id}` nuevo sin tocar la real. La del contrato es
   propagar la **supresión del registro que ya existe**, identificado por el
   documento que el titular tenía ANTES de anonimizar. La exigencia vive en una
   sola clase, `PropagacionDeSupresion`, que usan `AplicarRetencion` y
   `Supresiones`.

   ```php
   // AppServiceProvider::register()
   $this->app->bind(PropagaSupresion::class, SuprimirEnElCrm::class);
   // o, si el sistema no replica a ningún otro registro:
   $this->app->bind(PropagaSupresion::class, SupresionSoloLocal::class);
   ```

## Propagar a otro registro tiene tres respuestas, no dos

`PropagaSupresion::propagar()` y `PropagaRectificacion::propagar()` devuelven un
`ResultadoDePropagacion`, que se construye con uno de tres constructores:

| Respuesta | Qué significa | Qué hace el módulo |
|---|---|---|
| `ResultadoDePropagacion::aceptada()` | El registro externo recibió el cambio y lo aceptó | Sigue: destruye lo local, o acoge la rectificación |
| `ResultadoDePropagacion::rechazada()` | El registro externo contestó que no | Aborta. No se destruye nada y la solicitud queda en trámite. Lanzar hace lo mismo |
| `ResultadoDePropagacion::noCorrespondia($motivo)` | **No se habló con el registro externo, y estuvo bien no hablarle** | Sigue, pero deja escrito que nadie habló con él |

Antes eran dos —`bool`— y esa era la mentira: un sistema que en tiempo de
ejecución decide no contactar al registro externo (el ambiente no lo tiene
configurado, este titular nunca estuvo allá) no tenía forma de decirlo sin
devolver `true`. Y ya se estaba diciendo: en una adopción real, la
implementación devolvía `true` sin contactar a nadie cuando el driver de la API
no era `http`, así que el módulo destruía el dato local creyendo que el
registro externo había aceptado la supresión.

Tres cosas que hay que saber para usar el tercer estado:

- **El motivo es obligatorio y no puede ir en blanco** (`PropagacionInvalida` si
  lo va). Sin él, «no correspondía» sería el mismo cheque en blanco con otro
  nombre y la evidencia no podría responder por qué no se propagó.
- **El motivo es una afirmación sobre el SISTEMA, nunca sobre el titular.**
  Viaja a `privacidad_bitacora.datos`, que no está cifrada, y ahí rige la misma
  invariante que en el resto del módulo. «El registro externo no está configurado en este
  ambiente» sí; el nombre o el RUT de una persona, no. El módulo no lo puede
  comprobar: el texto lo escribe el adoptante.
- **No se puede confundir con el éxito en ningún lado**, y eso es a propósito:
  `retencion.aplicada`, `supresion.aplicada` y `rectificacion.aplicada` escriben
  el estado y el motivo en `datos.propagacion`;
  `ResultadoDeSupresion::$propagacion` se lo entrega al panel que redacta la
  respuesta al titular (y va en `null` en la acogida parcial, porque ahí no se
  destruyó nada y no había nada que propagar); y la corrida de retención agrega
  `sin_propagar_al_maestro` en su constancia, que el comando imprime. La
  pregunta «¿este sistema propaga sus supresiones?» se contesta mirando la
  evidencia, no averiguando qué tenía enlazado ese día.

`SupresionSoloLocal` —la declaración de entrada del sistema que no replica a
ningún registro externo— también responde `noCorrespondia()`, y no `aceptada()`:
ahí tampoco hay nadie que haya aceptado nada. (Los métodos de
`ResultadoDePropagacion` conservan el nombre `…ElMaestro`: «el maestro» es el
registro externo, sea cual sea.)

## Límites declarados (leer antes de adoptar)

Lo que el módulo **no** hace, dicho acá y no en un scratch que se borra.

- **No hace cesar ningún tratamiento.** Escribe bloqueos y los sabe consultar;
  el candado que hace que el dato deje de usarse lo escribe cada sistema
  adoptante, con su propio mapeo tratamiento → finalidad. Sin ese candado, el
  panel promete por escrito un cese que no ocurre. Es el límite más caro de
  todos y tiene su [propia sección](#un-bloqueo-no-detiene-nada-el-candado-lo-escribe-el-sistema-adoptante).
- **No comprueba que se haya hablado con el registro externo.** La
  propagación puede contestar `noCorrespondia()` y la supresión local sigue
  adelante: quien sabe si hay a quién hablarle es el sistema, no el paquete. Lo
  que el módulo garantiza es que la diferencia quede escrita y llegue a quien
  redacta la respuesta al titular, no que el registro externo se haya enterado.
- **No comprueba el motivo de un `noCorrespondia()`.** Es texto del adoptante y
  termina en la bitácora sin cifrar; que no lleve datos del titular es
  responsabilidad de quien lo escribe.
- **Los códigos de texto nombran finalidades, no grupos de personas.**
  `texto_id` sobrevive a la anonimización —el texto no identifica a nadie— pero
  eso vale mientras `codigo` sea `aviso_recoleccion` o
  `consentimiento_difusion`. Un código por sucursal, por campaña o por segmento
  (`consentimiento_promo_sucursal_norte`) **particiona las filas
  huérfanas**: en un grupo chico, el solo puntero al texto vuelve a distinguir a
  la persona dentro del conjunto anonimizado. Si hace falta esa granularidad, va
  como columna del sistema adoptante, no como código de texto.
- **Los regímenes de edad y de representación cubren los métodos del módulo**,
  no la tabla: un `INSERT` a mano en `privacidad_consentimientos` o
  `privacidad_solicitudes` se los salta.
- **La acreditación de representación es una ruta, no una verificación**: el
  módulo no abre el documento ni comprueba que exista en el disco.
- **Un sistema sin fechas de nacimiento queda bloqueado** para consentir y para
  registrar solicitudes ARCOP (ver arriba: es intencional, y tiene consecuencia
  operativa sobre el plazo legal).
- **Quien nació un 29 de febrero** cumple los 18 el 1 de marzo según este módulo.
  Es el lado conservador —lo trata como NNA un día más— y no una certeza
  jurídica: el art. 48 del Código Civil admite leerse como el 28.
- **La marca de supresión no impide ningún envío por sí sola**: impide los de
  quien la consulta. Un sistema que empuje datos a otro registro por un camino
  que no la consulta —un servicio propio, un `DB::table()` contra otra base—
  vuelve a tener el defecto completo, y el módulo no puede detectarlo.
- **Que la supresión llegue al registro externo depende del `PropagaSupresion`
  de cada sistema**, y de lo que ese registro haga con la baja: si la resuelve
  con un borrado lógico reversible, la identidad sigue allá. Sirve para dejar de
  tratar el dato acá; no alcanza para certificarle una supresión a la Agencia.
  Vale igual para la supresión a petición (`Supresiones`), que usa el mismo
  contrato.
- **La acogida parcial de una supresión no borra nada**: deja bloqueos. Si el
  sistema adoptante no consulta `Bloqueos::vigente()` antes de tratar el dato, el
  cese existe solo en la tabla. Es el mismo límite que ya tenía cualquier
  bloqueo, pero acá pesa distinto: es la respuesta que se le dio por escrito a
  un titular que pidió que borraran sus datos.
- **La inmutabilidad de la evidencia depende también de los permisos del motor**:
  quien tiene `DELETE` sobre `privacidad_textos` puede reescribir un texto
  publicado en su lugar y hacer que un consentimiento acredite algo que la
  persona no leyó. El usuario de la aplicación no debe tener `DELETE` ni `DROP`
  sobre las tablas `privacidad_*` de evidencia.

## Comandos

```bash
php artisan privacidad:rat                        # el RAT en tabla
php artisan privacidad:rat --json                 # el RAT para adjuntar
php artisan privacidad:aplicar-retencion          # simulación
php artisan privacidad:aplicar-retencion --ejecutar
php artisan privacidad:cifrar-texto-libre         # simulación
php artisan privacidad:cifrar-texto-libre --ejecutar
```

`--ejecutar` toma un candado (`Cache::lock`) y falla con código distinto de cero
si ya hay otra corrida en curso. La simulación no lo toma: siempre se puede
mirar. El candado está en el comando y no solo en el `withoutOverlapping()` del
schedule porque el solape que se midió no fue entre dos corridas del cron, sino
entre un `docker compose exec` cuyo timeout venció —el proceso siguió vivo
dentro del contenedor— y la corrida que alguien lanzó encima: MariaDB abortó una
de las dos con `SQLSTATE 1020`, que en SQLite y con un solo proceso la suite no
puede ver. Requiere un store de caché con soporte de candados (`redis`,
`database`, `memcached`, `file`, `array`); con uno que no lo soporte, el comando
corre sin candado.
