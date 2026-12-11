# Auditoría hefesto-laravel-arcop-panel (1-dic-2026)
Rama y commit auditados: `origin/develop` @ `4e0a7ce58986d08d917cdc40fae5998e0972bd15` (worktree `~/ai-worktrees/auditoria-20261201/hefesto-laravel-arcop-panel`, HEAD separado) · Stack: paquete Laravel 12/13 (PHP ^8.3), panel Blade sin JS, sin Filament/Livewire; depende de `hefesto/laravel-shared` ^0.1 (núcleo de privacidad) · Qué hace: panel interno de funcionarios para recibir y resolver solicitudes ARCOP de la Ley 21.719 (bandeja, recepción en mesón, resolver, rectificar, suprimir, descargar expediente) · Toca: auth sí (se cuelga del `auth` del adoptante y de 3 Gates) / cobro no / datos personales sí (padrón de titulares, documentos de representación, expediente completo).

Alcance leído: `routes/arcop.php`, `config/arcop-panel.php`, todo `src/` (proveedor, 4 controladores, `TitularesBuscados`, `LineaDeTiempo`, `Permisos`), vistas `layouts/app`, `partes/*`, `solicitudes/index|recibir|show` (resto por grep), `resources/css/arcop-panel.css` (por grep), `README.md` (sección de contratos), fixtures/tests como referencia, historial git completo (grep de secretos). Del núcleo `hefesto-laravel-shared` (worktree de auditoría @ `9681df1`) solo lo necesario para confirmar cadenas: `Solicitudes.php` (registrar/tomar/resolver/exigirPendiente), `Rectificaciones.php` (lista blanca), `Ciclo/SeparacionDeFunciones.php`, `Ciclo/ResultadosDisponibles.php`, `Ciclo/EntregaDeCopia.php`, jerarquía de excepciones.
No se leyó: `Supresiones.php`, `ExportacionDeDatos.php`, `Bloqueos`, `PlazoLegal` y modelos del núcleo (se auditan con `hefesto-laravel-shared`); vistas `buscar`, `resolver`, `rectificar`, `suprimir` completas (solo grep); migración publicable en detalle. Nada se ejecutó (ni tests ni navegador).

Nota de superficie: **no hay formularios públicos**. Todas las rutas van bajo `['web','auth']` (config) y un Gate por ruta; el «solicitante» nunca interactúa con el panel: lo atiende un funcionario en el mesón. No hay tokens de verificación, rutas firmadas ni enlaces de descarga para el titular, así que los puntos del foco sobre token de un solo uso/expiración/comparación constante **no aplican a este paquete**: la identidad la decide el `VerificadorIdentidad` que enchufa el adoptante.

## Hallazgos

### [MEDIA] ARCOP-01 Un solo funcionario puede fabricar una solicitud de acceso o supresión para cualquier vecino y ejecutarla (copia completa o borrado) sin segunda persona ni resolución previa
- Categoría: seguridad (abuso interno / Ley 21.719, deber de seguridad y trazabilidad)
- Dónde:
  - `src/Http/Controllers/RecepcionController.php:159-163`: la «verificación» recibe solo `credencial` (texto tipeado por el mismo funcionario) + titular + `funcionario_id`. El patrón recomendado en `README.md:108-109` y en `tests/Fixtures/VerificadorDeMeson.php:24` es «la credencial calza con el documento del titular», dato que el funcionario puede conocer (lo usa para buscarlo).
  - `routes/arcop.php:59-64` + `src/Http/Controllers/ExpedienteController.php:33-37`: la descarga solo exige `RESOLVER` y `EntregaDeCopia::porQueNo()` (shared `src/Privacidad/Ciclo/EntregaDeCopia.php`), que **solo bloquea tipo ≠ acceso/portabilidad o estado `Rechazada`**: se entrega con la solicitud en `Recibida` o `EnTramite`, sin resolución, y cuantas veces se quiera.
  - `src/Http/Controllers/AccionesController.php:55` / shared `Ciclo/SeparacionDeFunciones.php:21-34`: que quien recibió sea quien resuelve es **solo un aviso**; nada lo impide ni hay opción para impedirlo.
- Vector: funcionario con `arcop.recibir` + `arcop.resolver` (combinación normal en organizaciones chicas) busca a cualquier titular del padrón, registra una solicitud de «Acceso» tipeando su RUT como credencial y, en la petición siguiente, descarga el expediente JSON completo; o registra una «Supresión» y la ejecuta. Queda en bitácora (mitiga, no previene): obtiene todos los datos personales de un tercero o los borra sin que nadie más intervenga.
- Test que lo reproduce (Pest, mismo `beforeEach` que `tests/CicloArcopTest.php`):
  ```php
  it('no entrega el expediente de una solicitud de acceso sin resolver', function () {
      $this->actingAs($this->funcionario);
      recibirSolicitud(['tipo' => TipoDeSolicitud::Acceso->value])->assertRedirect();
      $solicitud = Solicitud::sole();
      expect($solicitud->estado)->toBe(EstadoDeSolicitud::Recibida);

      // Hoy: 200 con el JSON completo del vecino. Esperado: 403.
      $this->get(route('arcop.solicitudes.expediente', $solicitud))->assertForbidden();
  });

  it('con separación exigida, quien recibió no puede descargar ni suprimir', function () {
      config(['arcop-panel.exigir_separacion' => true]); // opción a crear
      $this->actingAs($this->funcionario);
      recibirSolicitud(['tipo' => TipoDeSolicitud::Supresion->value]);
      $solicitud = Solicitud::sole();

      $this->post(route('arcop.solicitudes.suprimir.aplicar', $solicitud), ['fundamento' => 'pedido del titular'])
          ->assertForbidden(); // hoy: redirige y suprime
  });
  ```
- Arreglo sugerido: en `EntregaDeCopia` (shared) exigir estado `Acogida|AcogidaParcial`; en el panel, opción `arcop-panel.exigir_separacion` que niegue `expediente`/`suprimir`/`resolver` cuando `user_registro_id === Auth::id()`, y documentar en el README que el verificador no debe aceptar un dato que el funcionario ya ve en pantalla.

### [BAJA] ARCOP-02 Negativas del núcleo no capturadas: doble envío o rectificación fuera de lista blanca terminan en 500
- Categoría: seguridad (manejo de errores) / robustez
- Dónde: `src/Http/Controllers/AccionesController.php:148-154` captura solo `SolicitudRechazada`; pero `Solicitudes::exigirPendiente()` (shared `src/Privacidad/Solicitudes.php:288-295`) lanza `ResolucionInvalida`, y `Rectificaciones::aplicar()` (shared `Rectificaciones.php:42-80`) lanza `ResolucionInvalida`/`RectificacionNoPropagada`; ninguna implementa `SolicitudRechazada` (shared `ResolucionInvalida.php:14`, `RectificacionNoPropagada.php:7`). Los POST `resolver`/`tomar` no llaman a `exigirPendiente()` del panel (solo el GET `formulario`, línea 48).
- Vector: funcionario con `RESOLVER` reenvía el formulario (botón atrás, doble clic) o dos funcionarios resuelven el mismo caso; o se envía `valores[campo_no_permitido]`. Obtiene un 500 con la traza en el log en vez del mensaje del módulo. Sin fuga de datos (con `APP_DEBUG=false`), pero el funcionario pierde el motivo y el error ensucia monitoreo.
- Test que lo reproduce:
  ```php
  it('resolver dos veces devuelve el mensaje del módulo y no un 500', function () {
      $this->actingAs($this->funcionario);
      recibirSolicitud(['tipo' => TipoDeSolicitud::Acceso->value]);
      $solicitud = Solicitud::sole();
      $datos = ['resultado' => 'rechazada', 'fundamento' => 'no corresponde'];

      $this->post(route('arcop.solicitudes.resolver.aplicar', $solicitud), $datos)->assertRedirect();
      $this->post(route('arcop.solicitudes.resolver.aplicar', $solicitud), $datos)
          ->assertSessionHasErrors('modulo'); // hoy: 500 por ResolucionInvalida
  });
  ```
- Arreglo sugerido: capturar también `ResolucionInvalida` y `RectificacionNoPropagada` en `conElModulo()` (o que el núcleo las marque con `SolicitudRechazada`), y llamar a `exigirPendiente()` en los POST.

### [BAJA] ARCOP-03 La clave del titular (puede ser el RUT) viaja en la URL del enlace de ayuda del adoptante
- Categoría: seguridad (minimización, Ley 21.719)
- Dónde: `resources/views/solicitudes/recibir.blade.php:17` → `route(config('arcop-panel.ayuda_del_adoptante.ruta'), $titular->getKey())`; contrato documentado en `config/arcop-panel.php:76`.
- Vector: todo el paso 1→2 se diseñó con referencias opacas para que el RUT no quede en access log ni historial (`src/Recepcion/TitularesBuscados.php:11-18`), pero si el adoptante configura este enlace y su clave primaria es el RUT, el enlace lo pone en el HTML, en el historial del navegador compartido del mesón y en el access log al seguirlo.
- Test que lo reproduce:
  ```php
  it('el enlace de ayuda del adoptante no expone la clave del titular', function () {
      Route::get('ayuda/{clave}', fn () => 'ok')->name('ayuda.prueba');
      config(['arcop-panel.ayuda_del_adoptante' => ['texto' => 'Completar ficha', 'ruta' => 'ayuda.prueba']]);
      $this->actingAs($this->funcionario);
      buscarTitulares('Rocío');

      $this->get(route('arcop.solicitudes.formulario', referenciaDe($this->vecino)))
          ->assertDontSee('/ayuda/'.$this->vecino->getKey(), false); // hoy aparece
  });
  ```
- Arreglo sugerido: pasar la referencia opaca de sesión (y exponer `TitularesBuscados::claveDe()` al adoptante) o una URL firmada de corta vida, no la clave.

### [BAJA] ARCOP-04 Datos personales en la sesión en claro (claves de titulares, credencial y detalle reflasheados)
- Categoría: seguridad (datos personales)
- Dónde: `src/Recepcion/TitularesBuscados.php:63-64` guarda hasta 100 claves reales de titulares (posible RUT) y el término buscado en sesión; `resources/views/solicitudes/recibir.blade.php:68,96` usa `old('credencial')`/`old('detalle')`, o sea que ante un error de validación Laravel flashea la credencial (número de cédula) y el detalle a la sesión. Laravel no cifra la sesión salvo `SESSION_ENCRYPT=true`.
- Vector: quien lea el almacén de sesiones (Redis/archivos/BD del adoptante, respaldo) obtiene RUTs y lo que dictó el vecino, fuera de la bitácora y sin retención.
- Test que lo reproduce:
  ```php
  it('la credencial no queda flasheada en la sesión tras un error', function () {
      $this->actingAs($this->funcionario);
      recibirSolicitud(['credencial' => '11.111.111-1', 'detalle' => ''])->assertSessionHasErrors('detalle');
      expect(session()->getOldInput('credencial'))->toBeNull(); // hoy: '11.111.111-1'
  });
  ```
- Arreglo sugerido: excluir `credencial` del flash (no repoblarlo) y documentar `SESSION_ENCRYPT=true` como requisito del adoptante; guardar en sesión un hash/índice en vez de la clave si el contrato lo permite.

### [BAJA] ARCOP-05 Documento de representación huérfano si el registro falla por algo que no es `SolicitudRechazada`
- Categoría: seguridad (datos personales sin dueño)
- Dónde: `src/Http/Controllers/RecepcionController.php:165` guarda el archivo antes de `registrar()`; el `catch` de las líneas 176-186 solo cubre `SolicitudRechazada`. Una excepción de BD dentro de la transacción del núcleo (`Solicitudes.php:93`), un fallo de la bitácora o una `ResolucionInvalida` deja el archivo en `acreditaciones/` sin fila que lo referencie, y la supresión del titular nunca lo encontrará.
- Vector: no es explotable a voluntad; es un fallo operacional que deja copias de cédulas/poderes de terceros fuera de la retención.
- Test que lo reproduce:
  ```php
  it('borra el documento si el registro falla por un error inesperado', function () {
      Storage::fake('evidencia');
      config(['privacidad.disco_evidencia' => 'evidencia']);
      $this->mock(Solicitudes::class)->shouldReceive('registrar')->andThrow(new RuntimeException('BD caída'));
      $this->actingAs($this->funcionario);

      try { recibirSolicitud(['solicitante' => 'representante',
          'acreditacion' => UploadedFile::fake()->create('poder.pdf', 10, 'application/pdf')]); } catch (Throwable) {}

      expect(Storage::disk('evidencia')->allFiles('acreditaciones'))->toBe([]); // hoy queda el archivo
  });
  ```
- Arreglo sugerido: `catch (Throwable $e) { $this->descartarAcreditacion($acreditacion); throw $e; }` además del caso `SolicitudRechazada`.

### [BAJA] ARCOP-06 POST de recepción, acciones y descarga sin throttle; `detalle` y `fundamento` sin largo máximo
- Categoría: seguridad (endurecimiento)
- Dónde: `routes/arcop.php:51-53` (`store`), `59-79` (expediente, tomar, resolver/rectificar/suprimir) sin `throttle`; `RecepcionController.php:130` y `AccionesController.php:79,105,129` validan `min:5` sin `max`.
- Vector: un funcionario o una sesión robada puede automatizar descargas masivas de expedientes o registrar solicitudes en lote (ARCOP-01 a escala) sin freno; textos de varios MB en `detalle`/`fundamento` quedan para siempre en una tabla y una bitácora inmutables.
- Test que lo reproduce:
  ```php
  it('limita las descargas de expediente por minuto', function () {
      $this->actingAs($this->funcionario);
      recibirSolicitud(['tipo' => TipoDeSolicitud::Acceso->value]);
      $s = Solicitud::sole();
      foreach (range(1, 30) as $i) { $r = $this->get(route('arcop.solicitudes.expediente', $s)); }
      $r->assertStatus(429); // hoy: 200 las 30 veces
  });
  ```
- Arreglo sugerido: `throttle` configurable en `store`, acciones y expediente; `max:5000` (o configurable) en `detalle`/`fundamento`.

### [BAJA] ARCOP-07 La rectificación lee atributos arbitrarios del titular con claves que manda el cliente
- Categoría: seguridad (endurecimiento)
- Dónde: `src/Http/Controllers/AccionesController.php:186-190`: `foreach ($valores as $campo => ...) $titular->getAttribute((string) $campo)` antes de que el núcleo aplique la lista blanca (shared `Rectificaciones.php:77`).
- Vector: funcionario con `RESOLVER` manda `valores[nombre_de_relacion]=x`: `getAttribute` dispara la carga de esa relación o un accessor del modelo del adoptante (con `preventLazyLoading` → 500; con accessors costosos → consultas extra). No escribe nada (la lista blanca del núcleo frena después), pero ejecuta código del modelo con entrada del cliente.
- Test que lo reproduce:
  ```php
  it('ignora campos fuera de la lista blanca sin tocar el modelo', function () {
      Model::preventLazyLoading();
      // ...solicitud de rectificación recibida...
      $this->post(route('arcop.solicitudes.rectificar.aplicar', $s),
          ['valores' => ['solicitudes' => 'x'], 'fundamento' => 'corrige'])
          ->assertSessionHasErrors(); // hoy: 500 (LazyLoadingViolation o RectificacionNoPropagada)
  });
  ```
- Arreglo sugerido: intersectar `$valores` con `camposRectificables()` solo para decidir qué leer (la validación sigue en el núcleo), y rechazar con error de formulario el resto.

### [BAJA] ARCOP-08 `Schema::hasColumn()` en cada apertura de expediente
- Categoría: rendimiento
- Dónde: `src/Bitacora/LineaDeTiempo.php:33`.
- Vector: cada `show` hace una consulta a `information_schema` además de la de la bitácora. Impacto pequeño, pero evitable.
- Test que lo reproduce:
  ```php
  it('abrir un expediente no consulta el esquema', function () {
      DB::enableQueryLog();
      $this->get(route('arcop.solicitudes.show', $s))->assertOk();
      expect(collect(DB::getQueryLog())->pluck('query')->filter(fn ($q) => str_contains($q, 'information_schema')))->toBeEmpty();
  });
  ```
- Arreglo sugerido: memorizar el resultado (`Cache::rememberForever` o propiedad estática con reset en Octane) o una opción de config.

## Por confirmar
- **Carrera en resolución**: `Solicitudes::resolver()`/`tomar()` (shared `Solicitudes.php:132-180`) comprueban `estaResuelta()` y luego hacen `update` sin `lockForUpdate`; dos resoluciones simultáneas podrían pasar ambas y dejar dos entradas de bitácora con resultados distintos. No se leyó si `Supresiones` tiene candado (`SupresionEnCurso` sugiere que sí). Corresponde auditarlo en `hefesto-laravel-shared`.
- **Plazos legales**: `vence_en = now() + privacidad.plazo_respuesta_dias` (shared `Solicitudes.php:100`), días corridos y sin prórroga modelada. Confirmar contra el texto vigente de la Ley 21.719 (plazo y prórroga) y si el panel debe mostrar/registrar la prórroga; no se verificó la norma.
- **`tomar` no asigna responsable**: el aviso dice «queda en trámite a tu nombre» (`AccionesController.php:69`), pero el núcleo solo cambia el estado (`Solicitudes.php:132-137`), no guarda quién lo tomó. Puede ser deliberado; si no, el mensaje promete un registro que no existe.
- **Validación de MIME de la acreditación**: `mimes:pdf,jpg,jpeg,png` usa el contenido (finfo), correcto; no se revisó si el disco de evidencia del adoptante es privado ni si algo sirve esos archivos (fuera del paquete).
- **Accesibilidad**: revisada solo por lectura; no se verificó contraste real, foco ni teclado en navegador.

## Lo que está bien (breve)
- IDOR entre sistemas cerrado en el binding global `solicitudArcop` filtrado por `sistema` (`ArcopPanelServiceProvider.php:108-113`); la bandeja y la bitácora filtran igual. Nombre de parámetro que no choca con rutas del adoptante.
- Permisos que **deniegan por defecto** si el adoptante no los mapea (`ArcopPanelServiceProvider.php:79-88`); todas las rutas con `can:` y bajo `web,auth`; ningún GET cambia estado; CSRF por `web` y `@csrf` en formularios.
- Buscador contra enumeración: POST/PRG (el RUT no va a la URL), mínimo de caracteres, tope de resultados, `throttle` en búsqueda y paso 2, referencias opacas `random_bytes(16)` por sesión y bitácora de quién buscó (largo del término, no el término).
- Subida de acreditación: archivo y no ruta (cierra el borrado de documentos ajenos), `mimes` + `max:5120`, nombre generado, disco de evidencia obligatorio; se borra si el módulo rechaza.
- Expediente por stream, `Cache-Control: no-store`, `JSON_THROW_ON_ERROR` antes de asentar la descarga en bitácora, guardia de tipo/estado en servidor además de la vista.
- Lista blanca de rectificación y resultados disponibles por tipo aplicados en el núcleo, no en la vista.
- Vistas: sin `{!! !!}`; `lang="es"`, enlace «Saltar al contenido», `:focus-visible` con contorno de 3 px, `prefers-reduced-motion`, `aria-invalid` + `aria-describedby` por campo, resumen de errores con `role="alert"`, color de semáforo acompañado de texto, controles con `min-height: 2.75rem`, `caption` y `scope` en la tabla, modo oscuro por `prefers-color-scheme`.
- Historial git sin secretos: solo contraseñas de bases efímeras de CI (`pruebas_ci`, `raiz_ci` en `.github/workflows/ci.yml`) y referencia a `secrets.HEFESTO_READ_TOKEN` (no es valor).
