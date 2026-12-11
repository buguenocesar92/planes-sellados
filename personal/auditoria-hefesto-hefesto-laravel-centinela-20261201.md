# Auditoría hefesto-laravel-centinela (1-dic-2026)

Rama y commit auditados: `origin/main` @ `245b380` (merge PR #6, 2026-10-29), worktree `~/ai-worktrees/auditoria-20261201/hefesto-laravel-centinela`
· Stack: paquete Laravel 12/13, PHP ^8.3, Livewire ^4.4.8 y Filament ^5.10.1 opcionales (require-dev/suggest)
· Qué hace: capta fricción (403, 419, validación fallida, lentitud) en `centinela_senales`, agrupa por reglas en `centinela_avisos` y manda un «timbre» por correo
· Toca: auth no (solo lee el usuario autenticado) / cobro no / datos personales sí (usuario_id, rol, nombres de campo, ruta)

Alcance leído: todo `src/` (19 archivos), `config/centinela.php`, las dos migraciones, la vista `resources/views/correos/aviso.blade.php`, README (instalación y enganche), `.github/workflows/ci.yml` (cabecera).
No se leyó: `tests/` (salvo nombres), `tools/`, el resto del workflow de CI. No se ejecutó nada (ni Pest ni PHPStan): todo es por lectura.
Consumidores: ningún repo de `~/Dev/personal` además del propio requiere el paquete (grep de `composer.json`). Existe un paquete gemelo en otra entidad que **no** se auditó aquí (no se mezclan entidades); conviene auditarlo aparte con estos mismos puntos.

Resumen: el paquete está muy endurecido en minimización (no guarda valores de campos, ni IP, ni texto libre, ni path real; la huella cae a HMAC; el correo solo lleva id/nivel/veces/antigüedad y la vista escapa). No hay XSS ni inyección de cabeceras en el correo. Los hallazgos son de **disponibilidad, costo por petición y retención**, no de fuga directa.

| Id | Sev | Título |
|---|---|---|
| C-1 | MEDIA | Una falla al escribir la señal convierte la respuesta (403/419/422/lenta) en 500 |
| C-2 | MEDIA | El captador Livewire se registra global: cualquier formulario Livewire público escribe a BD sin throttle |
| C-3 | MEDIA | `centinela_avisos` guarda `usuario_id` dentro de la huella y el título, sin retención ni purga |
| C-4 | BAJA | Costo por fricción: escritura síncrona + consulta de roles + doble construcción del formulario Filament |
| C-5 | BAJA | `veces` cuenta evaluaciones por minuto, no ocurrencias; sin `onOneServer()` |
| C-6 | BAJA | Throttle de avisos solo por huella: un usuario con cuenta fabrica un correo por ruta denegada |
| C-7 | BAJA | Purga en un único DELETE sin lotes |

## Hallazgos

### [MEDIA] C-1 Una falla al escribir la señal convierte la respuesta en 500
- Categoría: seguridad (disponibilidad) / robustez
- Dónde: `src/Http/Middleware/CaptarFriccion.php:137-151` (`anotar()` sin try/catch, llamado después de `$siguiente()` en `:47`), `src/Livewire/CaptarValidacionLivewire.php:47-79` (listener sin try/catch), `src/Centinela.php:156-175` (`Senal::create`), `database/migrations/2026_08_27_000001_crear_centinela_senales.php:19-20` (`rol` string(60), `ruta` string(191)).
- Vector: el monitor está en el camino crítico de la respuesta. Cualquier excepción de `Senal::create` (tabla no migrada tras instalar, BD caída o con bloqueo, deadlock, o un valor que excede la columna) reemplaza la respuesta ya calculada por un 500. Disparadores concretos por lectura: (a) `rol` se guarda sin recortar (`IdentidadDeQuienPeticiona::rol()` `:43-60`) en una columna de 60; un rol de Spatie de más de 60 caracteres (la columna de Spatie es 255) hace que en Postgres —motor por omisión de Hefesto— y en MySQL estricto (`strict => true` por omisión en Laravel) TODO 403/419/validación de ese usuario salga como 500; (b) `ruta` es la plantilla de ruta enmascarada sin recortar (`Centinela.php:512-517`) en columna de 191: el comentario de `Centinela.php:167` dice «antes de recortar a 191», pero no hay recorte en el código. Además, en Livewire el error de validación que el usuario debía ver se transforma en un error de servidor. El monitor de fricción produce la fricción y además la oculta (el 500 no llega a ser señal).
- Test que lo reproduce (Pest, testbench sobre SQLite no aplica el largo; usar Postgres/MySQL o forzar la excepción):
```php
it('no convierte un 403 en 500 si la señal no se puede escribir', function () {
    Route::middleware(\Hefesto\Centinela\Http\Middleware\CaptarFriccion::class)
        ->get('/prohibido', fn () => abort(403));
    Schema::drop('centinela_senales'); // simula BD sin migrar / caída

    $this->get('/prohibido')->assertStatus(403); // hoy: 500
});

it('recorta el rol a la columna', function () {
    $usuario = new class extends \Illuminate\Foundation\Auth\User {
        protected $table = 'users';
        public function getRoleNames() { return collect([str_repeat('r', 80)]); }
    };
    $usuario->id = 1;
    Route::middleware(\Hefesto\Centinela\Http\Middleware\CaptarFriccion::class)
        ->get('/prohibido', fn () => abort(403));

    $this->actingAs($usuario)->get('/prohibido')->assertStatus(403); // hoy en pgsql: 500 (value too long)
})->group('pgsql');
```
- Arreglo sugerido: envolver `anotar()` y el cuerpo del listener en `try { … } catch (Throwable $e) { report($e); }` (o mejor: diferir con `dispatch(...)->afterResponse()`, ver C-4) y recortar `rol` a 60 y `ruta` a 191 con `mb_substr` después de enmascarar.

### [MEDIA] C-2 Captador Livewire global, sin acotar al panel ni throttle
- Categoría: seguridad (abuso / DoS de almacenamiento) + rendimiento
- Dónde: `src/CentinelaServiceProvider.php:36-38` (registro automático si existe Livewire), `src/Livewire/CaptarValidacionLivewire.php:47-79`; contraste con README `:148-150` («el middleware no se registra solo a propósito… colgarlo en el sitio equivocado llena la tabla de ruido»).
- Vector: el middleware es opt-in por panel, pero el listener `Livewire::listen('exception')` se activa en **todos** los componentes Livewire de la aplicación, incluidos formularios públicos sin login (contacto, reclamos, postulaciones). Un visitante anónimo envía en bucle el formulario con un campo inválido; cada `/livewire/update` inserta una fila en `centinela_senales` de forma síncrona. No hay throttle ni muestreo, y la retención es de 90 días: decenas de millones de filas posibles, crecimiento de disco, índices `(huella, created_at)` y `(tipo, created_at)` degradando la regla y la purga. Lo mismo vale para el 419 anónimo si el consumidor cuelga `CaptarFriccion` en un grupo con rutas públicas (POST sin token CSRF = una fila por petición). Con `usuario_id` nulo esas filas no generan avisos, así que el llenado es silencioso.
- Test que lo reproduce:
```php
it('no anota validaciones de componentes fuera del panel', function () {
    Livewire::component('publico', new class extends \Livewire\Component {
        public string $asunto = '';
        public function enviar() { $this->validate(['asunto' => 'required']); }
        public function render() { return '<div></div>'; }
    });

    foreach (range(1, 100) as $i) {
        Livewire::test('publico')->call('enviar'); // anónimo, sin CaptarFriccion
    }

    expect(\Hefesto\Centinela\Modelos\Senal::count())->toBe(0); // hoy: 100
});
```
- Arreglo sugerido: que el listener solo anote si la petición pasó por `CaptarFriccion` (p. ej. el middleware fija un atributo `centinela.activo` y el listener lo exige), o una opción `centinela.livewire_global` en `false` por omisión; y un tope por usuario/IP-hash con `RateLimiter` (p. ej. 30 señales/min) antes de escribir.

### [MEDIA] C-3 `usuario_id` incrustado en avisos que no caducan
- Categoría: seguridad (Ley 21.719: minimización y plazo de conservación)
- Dónde: `src/Reglas/PermisoQueFalta.php:34-35` (huella `permiso-que-falta|<huella>|<usuario_id>` y título), `src/Silenciador.php:72-79` (crea el aviso), `src/Comandos/PurgarSenales.php:11-14,25` (solo purga señales), `config/centinela.php:14-16` («Los avisos ya agrupados no caducan»), `src/Modelos/Aviso.php:12-14`.
- Vector: la purga de 90 días se presenta como «la retención de la Ley 21.719», pero el vínculo persona → pantalla a la que intentó entrar sin permiso queda copiado en `centinela_avisos.huella` (y la huella de la ruta en `titulo`) **para siempre**, porque los avisos no se purgan ni siquiera una vez resueltos. `usuario_id` es un identificador seudónimo: con la tabla `users` del mismo sistema identifica directamente a la persona. Cualquiera con acceso de lectura a la BD (o al recurso Filament del consumidor que liste avisos) ve, años después, qué funcionario chocó con qué permiso. El dato no se necesita para avisar (el correo ni lo lleva).
- Test que lo reproduce:
```php
it('no conserva identificadores de usuario más allá de la retención', function () {
    config(['centinela.retencion_dias' => 90]);
    \Hefesto\Centinela\Modelos\Senal::insert(array_fill(0, 3, [
        'tipo' => 'permiso-denegado', 'nivel' => 'medio', 'huella' => 'permiso-denegado|admin.x',
        'usuario_id' => 42, 'created_at' => now(),
    ]));
    $this->artisan('centinela:evaluar');
    $this->travel(400)->days();
    $this->artisan('centinela:purgar');

    expect(\Hefesto\Centinela\Modelos\Aviso::where('huella', 'like', '%|42')->exists())->toBeFalse(); // hoy: true
});
```
- Arreglo sugerido: agrupar por `huella` y contar usuarios distintos (`COUNT(DISTINCT usuario_id)`) sin poner el id en la huella; o reemplazarlo por un HMAC con `app.key` + rotación, y que `centinela:purgar` borre también avisos resueltos (o sin actividad) más viejos que `retencion_dias`.

### [BAJA] C-4 Costo por fricción en la petición
- Categoría: rendimiento
- Dónde: `src/Http/Middleware/CaptarFriccion.php:137-151` (INSERT síncrono en la petición; el docblock `:18-21` promete «nada de consultas extra»), `src/Senales/IdentidadDeQuienPeticiona.php:43-49` (`getRoleNames()` carga la relación `roles` de Spatie si no está cargada: una consulta más), `src/Livewire/CaptarValidacionLivewire.php:131-154` (por cada validación fallida instancia el componente de nuevo y construye el esquema `form` dos veces + `getFlatFields`; los `options()`/`relationship()` no perezosos de Filament ejecutan consultas).
- Vector: no es cada petición (solo las que tienen fricción), así que el impacto es acotado; pero en ráfagas (C-2) cada fila cuesta INSERT + SELECT de roles + 2 construcciones de formulario dentro del tiempo de respuesta.
- Test que lo reproduce:
```php
it('una validación fallida no agrega más de una consulta', function () {
    DB::enableQueryLog();
    Livewire::test(FormularioConRoles::class)->call('guardar'); // usuario con HasRoles sin roles cargados
    expect(count(DB::getQueryLog()))->toBeLessThanOrEqual(1 + $consultasPropiasDelComponente);
});
```
- Arreglo sugerido: capturar en la petición solo los datos escalares (tipo, huella, usuario_id, campos) y escribir con `dispatch(fn () => Centinela::registrar(...))->afterResponse()` o un job en cola; leer el rol solo si `relationLoaded('roles')`; cachear por clase el esquema de la instancia limpia.

### [BAJA] C-5 `veces` cuenta evaluaciones, no ocurrencias; sin `onOneServer()`
- Categoría: rendimiento / corrección de avisos
- Dónde: `src/Reglas/PermisoQueFalta.php:20-30` (ventana de 10 min re-evaluada cada minuto), `src/Silenciador.php:32` (`increment('veces')` por hallazgo), `src/CentinelaServiceProvider.php:63-65` (`everyMinute()->withoutOverlapping()` sin `onOneServer()`).
- Vector: tres 403 de una persona producen el mismo hallazgo durante ~10 evaluaciones; `veces` sube ~10 y el escalamiento «50 repeticiones» se alcanza con ~5 ráfagas, no con 50 incidentes. Con varios servidores/contenedores corriendo `schedule:run` (sin `onOneServer`), cada uno evalúa y suma: el conteo se duplica.
- Test: insertar 3 señales, correr `centinela:evaluar` 10 veces avanzando 1 min; hoy `Aviso::first()->veces === 10`, se espera 1 (o 3).
- Arreglo sugerido: que la regla solo cuente señales posteriores a la última evaluación (marca de agua) y añadir `->onOneServer()`.

### [BAJA] C-6 Throttle de avisos solo por huella
- Categoría: seguridad (abuso de correo)
- Dónde: `src/Silenciador.php:85-102`, `src/Reglas/PermisoQueFalta.php:34`, `src/Comandos/EvaluarReglas.php:32-41` (sin tope global).
- Vector: un usuario con cuenta (rol mínimo) recorre las rutas del panel a las que no tiene permiso, 3 veces cada una; cada (ruta, usuario) es una huella distinta → un correo por ruta cada 6 h. Con varias cuentas, se multiplica. No hay tope de correos por corrida ni por hora. El correo no lleva datos, así que el daño es ruido y cuota de envío.
- Test: crear señales para 40 rutas distintas del mismo usuario, `centinela:evaluar` → hoy `Mail::assertQueued(AvisoDeCentinela::class, 40)`; se espera un tope o un resumen.
- Arreglo sugerido: tope de avisos por corrida/hora (`RateLimiter` sobre `centinela:avisos`) y, pasado el tope, un único correo de resumen.

### [BAJA] C-7 Purga en un único DELETE
- Categoría: rendimiento
- Dónde: `src/Comandos/PurgarSenales.php:25`.
- Vector: tras una ráfaga (C-2), un DELETE de millones de filas bloquea y llena el log de transacciones a las 03:30.
- Arreglo sugerido: borrar en lotes (`->limit(5000)` en bucle o `chunkById` + delete) hasta que no queden.

## Por confirmar
- Comportamiento de `new ($componente::class)` en componentes Filament con constructor o `boot` con efectos laterales (`CaptarValidacionLivewire.php:132`): por lectura es una instancia sin `mount()`, pero si algún consumidor hace trabajo en el constructor, se ejecuta en cada validación fallida. Revisar en los consumidores.
- Si algún consumidor cuelga `CaptarFriccion` fuera del panel (grupo `web` global): el 419 anónimo del C-2 se vuelve explotable directamente. Depende del consumidor, no del paquete.

## Lo que está bien (breve)
- El correo es un timbre: `Timbre` solo usa id, nivel, veces, antigüedad y config; la vista usa `{{ }}` (escapado) dentro de `<pre>`; asunto desde config → sin XSS ni inyección de cabeceras. Destinatario y enlace los decide el servidor, nunca la petición.
- `Mail::queue()` siempre; sin destinatario queda `Log::warning` con id y nivel, nunca título ni huella.
- Minimización real: no se guardan valores de campos, IP, path real ni texto libre; claves y nombres de campo por lista blanca (`NombreDeCampo`, tope 50), profundidad máx. 5, números ≥7 cifras enmascarados, huella no identificadora → HMAC con `app.key`.
- `Silenciador` con `lockForUpdate` + `increment` atómico + manejo del choque por índice único.
- Configuración por omisión conservadora (umbral 3 s, retención 90 días, silencio 6 h, `campos_permitidos` vacío). CI con permisos `contents: read` y `composer audit`.
