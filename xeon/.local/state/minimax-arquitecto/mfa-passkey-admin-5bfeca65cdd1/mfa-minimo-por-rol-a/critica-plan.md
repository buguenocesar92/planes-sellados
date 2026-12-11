Contrasté el plan con el código real. Casi todo lo que afirma se sostiene:

- **Referencias correctas:** las líneas citadas de `VerificarMfa.php` (175, 678-688, 796, 892-894), `ExigirSegundoFactor.php` (59-61, 82-92, 104-128), `AjustesMfa.php` (214-218, 356) y `routes/web.php` (67-82). `$deRescate` está definida en `:796`, así que existe en la rama de éxito.
- **Firmas que existen:** `obtener()` y `registrados()` del registro de canales; `PoliticaMfa::permitidosDelSistema()` es pública y estática.
- **Recuperación como canal:** `AdaptadorDeUltimoRecurso` implementa `MetodoMfaDeUltimoRecurso`.
- **Constantes públicas:** `MarcaDeVerificacion::CLAVE` y `CerrarSesionesRevocadas::CLAVE_INGRESO`.
- **Alias y Livewire:** el alias `mfa` y el middleware persistente en Livewire están en `MuniMfaServiceProvider.php:254,263`.
- **El reenvío no anula el rescate:** `reenviar()` no pisa un rescate vigente (`VerificarMfa.php:625-631`).
- **La regex del rescate no confunde la contraseña:** la temporal es alfanumérica (`Str::password(24, symbols: false)`, `RescateDeCuenta.php:61`), así que `\b\d{6}\b` no la toma por el código.
- **Tests de las listas verdes:** todos los archivos existen.

Quedan tres objeciones.

1. **El comentario de configuración promete un rescate que el propio plan prohíbe.** Pasa en la Tarea 1, paso 1, segundo punto. El comentario dice que un id desconocido (`'pasky'`), `'recuperacion'`, un método fuera de `metodos_permitidos` o un canal apagado "no lo cumple nadie. Esas cuentas solo entran con un código de rescate". Es falso:
   - `admiteRescatePorCorreo` exige `registrable($exigido)` (condición 5).
   - `registrable()` devuelve `false` justo en esos cuatro casos.
   - El test de la Tarea 3 «si el método exigido no se puede registrar, el rescate no entra» lo fija.

   El resultado real es que una errata en `minimo_por_rol` deja a todas las cuentas de ese rol fuera del panel, sin rescate posible, hasta que se corrija la configuración y se despliegue. Un operador que lea el comentario creerá que tiene una salida que no existe.

   **Corrección:**
   - Reescribir ese punto así: «Un id desconocido, un método de último recurso, un método fuera de `metodos_permitidos` o un canal apagado no lo cumple nadie, y **tampoco sirve el código de rescate**: las cuentas de ese rol no entran al panel hasta corregir la configuración.»
   - En el tercer punto, después de «solo entra con un código de rescate», agregar «si el método exigido se puede registrar en este sistema».
   - Agregar lo mismo, con esas palabras, a la subsección «Mínimo por rol» del README y a `### Actualizar` del CHANGELOG.
   - Agregar al test de `DocumentacionTest` la aserción `->toContain('tampoco sirve el código de rescate')` sobre el README y sobre `config/muni-mfa.php`.

2. **El objetivo queda incompleto en `/mfa/ajustes`, la pantalla más administrativa del paquete.** La ruta (`routes/web.php:39-46`) lleva `ExigirAccesoAjustesMfa`, `mfa.verificado` y `ReforzarSesionParaAjustes`, pero no `mfa`. Por eso no pasa por la exigencia nueva de `ExigirSegundoFactor`.

   Además, `muni-mfa.ajustes.rol` es `super_admin` por omisión (`AjustesMfa.php:314`). Entonces un `super_admin` sin passkey, con el mínimo `['super_admin' => 'passkey']` configurado, entra a `/mfa/ajustes` con TOTP. Desde ahí cambia canales y step-up del sistema. La Tarea 2 solo le impide apagar la passkey.

   César aprobó exigir passkeys en los accesos administrativos, y el plan lo deja en «Fuera de alcance» como riesgo a decidir.

   **Corrección:** moverlo a la Tarea 3.
   - En `ReforzarSesionParaAjustes::handle()`, antes de su lógica actual, poner `if (($u = Auth::user()) !== null && MinimoPorRol::pendiente($u) !== null) { return redirect()->route('mfa.metodos'); }`.
   - Como ese middleware no es persistente en Livewire, en `Livewire/AjustesMfa::guardar()` poner al inicio `if (($u = auth()->user()) !== null && MinimoPorRol::pendiente($u) !== null) { abort(403); }`.
   - Agregar dos tests a `ExigenciaDelMinimoPorRolTest.php`:
     - Un `super_admin` sin passkey, verificado con TOTP y con `muni-mfa.ajustes.autorizar` habilitándolo: `$this->get(route('mfa.ajustes'))->assertRedirect(route('mfa.metodos'))`.
     - Ese mismo administrador, con `livewire(AjustesMfa::class)->set('valores.totp', false)->set('motivo', 'x')->call('guardar')->assertForbidden()`, y `DB::table('mfa_settings')->count()` en `0`.
   - Agregar los dos archivos a la lista de la Tarea 3 y a su commit.

3. **El test nuevo de documentación nunca se ve en rojo.** El comando rojo de la Tarea 3 solo corre `ExigenciaDelMinimoPorRolTest.php`. El caso agregado a `tests/Feature/DocumentacionTest.php` solo aparece en verde, así que si quedara mal escrito y pasara siempre, nadie lo notaría.

   **Corrección:** agregar antes de editar el CHANGELOG y el README: `bash $S/verificar.sh mfa-minimo-por-rol-a 3 --rojo 'XDEBUG_MODE=off vendor/bin/pest tests/Feature/DocumentacionTest.php --filter="mínimo por rol sin gracia"'`.

**Por confirmar:** la búsqueda de archivos no encontró `vendor/autoload.php` ni `../laravel-muni-ui/composer.json` en el worktree. Puede ser que la herramienta omita lo ignorado por git, así que no lo doy por seguro. Si de verdad faltan, el Paso 0 detendrá al constructor antes de la Tarea 1, como el plan ya prevé.

CRITICA: OBJECIONES
