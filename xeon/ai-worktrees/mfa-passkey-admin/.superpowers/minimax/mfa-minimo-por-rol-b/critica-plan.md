# Crítica del plan B (`mfa-minimo-por-rol-b`)

Hay dos objeciones que bloquean la construcción: la 1 rompe la Tarea 4 y la 2 deja avisos que se contradicen en pantalla. El resto son correcciones menores.

1. **La Tarea 4 no puede pasar a verde porque rompe un test de A.**
   - El test que A agrega a `tests/Feature/DocumentacionTest.php` (plan A, l.1058-1089) exige que no haya nada entre `## [Sin publicar]` y `## [1.27.0]`: `trim(substr(... $sinPublicar ... $nueva))->toBe('')`.
   - B pone `## [1.28.0]` justo en ese hueco. El comando verde de la Tarea 4 corre ese mismo archivo, así que falla.
   - El plan prohíbe editar tests existentes (l.819 y l.865). El constructor se detendría sin salida.
   - **Corrección:** autorizar en la Tarea 4, por escrito, que se modifique ese único `it('el CHANGELOG de 1.27.0 …')`. Su comprobación de «primera versión tras Sin publicar» se cambia por el patrón de `DocumentacionTest.php:351-359`: buscar el primer `^## \[` después de `Sin publicar` y exigir que quede vacío solo ese tramo. Con eso solo exige 1.27.0 < 1.26.3. Agregar esa excepción en «Reglas para el constructor».

2. **`/verificar-mfa` sigue mostrando el formulario del código y la ayuda que promete el rescate.**
   - Con `$avisoSinMetodo`, `$metodo` sigue en `'email'`. Por eso siguen a la vista dos cosas:
     - el `<form wire:submit="verificar">` con las seis casillas y «Verificar e ingresar» (`verificar-mfa.blade.php:177-312`);
     - la ayuda de `:338-340`: «¿No te llega el correo? … pide un código de rescate al administrador».
   - Con `AVISO_SIN_METODO_DEL_SISTEMA`, ese texto contradice el aviso, que dice que el rescate no sirve. Y la pantalla pide un código que no existe.
   - **Corrección:** en el paso 4 de la Tarea 2, envolver también el `@else` del formulario (`:177-312`) y el bloque `@if ($metodo === 'email')` de la ayuda (`:338-…`) con `@unless ($avisoSinMetodo) … @endunless`.
   - Agregar al primer test de avisos `->assertDontSee('Verificar e ingresar')->assertDontSee('¿No te llega el correo?')`.

3. **El aviso de `/mfa/ajustes` avisa en falso y no coincide con `MinimoPorRol::registrable`.**
   - `registrable` (plan A, l.115-117) acepta cualquier canal permitido y encendido con fuerza mayor o igual a la exigida. `avisoDelMinimoPorRol` solo mira el canal nombrado en el mapa.
   - Ejemplo: con el mapa `'totp'`, TOTP apagado y la passkey encendida y permitida, la pantalla dice «no pueden cumplirlo». Es falso: `cumple()` acepta la passkey.
   - El segundo test de la Tarea 3 (`metodos_permitidos = ['passkey','email','recuperacion']` con `jefe => totp`) fija justamente ese aviso falso.
   - **Corrección:** el método solo arma un texto cuando `! MinimoPorRol::registrable($metodo)`, y después clasifica el problema como ya indica el plan.
   - En ese test, cambiar `metodos_permitidos` a `['email', 'recuperacion']` para que TOTP siga sin poder cumplirse.
   - Agregar un caso que exija `null` con el mapa `['jefe' => 'totp']`, `canales.totp.enabled=false` y la passkey encendida y permitida.

4. **`recuperacion` recibe el texto «no existe en este sistema», que es falso.**
   - El canal existe; es de último recurso. El README y el `### Actualizar` del propio plan lo llaman «método de último recurso».
   - **Corrección:** cuando el canal es `MetodoMfaDeUltimoRecurso`, usar el problema `'es de último recurso y no cuenta para el mínimo'`.
   - Agregar `'jefe' => 'recuperacion'` con `toContain('exige «recuperacion», pero ese método es de último recurso')` al test de la Tarea 3.

5. **La gracia agrega consultas en cada llamada a la política.**
   - El paso 3 de la Tarea 1 usa `MinimoPorRol::cumple($usuario, $delRol)`, que no guarda el resultado. Termina en `disponiblePara` y en la consulta a `passkeys`.
   - `SelectorDeMetodos::disponibles()` y `seguiriaCumpliendoSin()` llaman a `metodoMinimo()` en cada uso (`SelectorDeMetodos.php:51` y `:117`), y `primero`/`elegir` lo repiten. En gracia, cada petición hace N consultas.
   - **Corrección:** usar `MinimoPorRol::enGracia() && MinimoPorRol::pendiente($usuario) !== null`. Es la misma semántica (`$delRol === para()`), pero reutiliza el memo de la petición.
   - Agregar al test «el aviso no agrega consultas» una variante en gracia que llame dos veces a `app(PoliticaDeMfa::class)->metodoMinimo($admin)` y exija una sola consulta a `passkeys`.

6. **Falta fijar con un test la guarda de `updatedMetodo`.**
   - El plan dice que «la defensa es la guarda del servidor» y solo prueba `reenviar()`.
   - Desde el navegador se puede hacer `$set('metodo','email')` (la propiedad no es `#[Locked]`, `VerificarMfa.php:71`). Eso llega a `updatedMetodo` (`:211-266`), que hoy corta gracias a `elegir()` (`:252-256`), pero no hay test que lo asegure.
   - **Corrección:** en el primer test de avisos, agregar `->set('metodo', 'email')` antes de `->call('reenviar')`, y mantener `Notification::assertNotSentTo($admin, CodigoDeAcceso::class)`.

7. **Este worktree no puede ejecutar el plan.**
   - `/home/cesar/ai-worktrees/mfa-passkey-admin` está en `4bc09b0`, sin A: no existen `src/Support/MinimoPorRol.php` ni `tests/Fixtures/UsuarioConRoles.php`.
   - Tampoco tiene `vendor/` ni `composer.lock`. Si se lanza `minimax-construye.sh` desde aquí, el Paso 0 se detiene.
   - No es un error de redacción. **Corrección:** decir en la sección «Dependencia» que el sellado y la construcción se hacen en un worktree nuevo, creado desde `develop` después de mergear A. Indicar la ruta o el comando que lo crea, para que nadie lance el constructor aquí.

8. **El paso 2 de la Tarea 1 incluye una comprobación que no sirve (menor).**
   - Si `CarbonImmutable::createFromFormat` crea la instancia nueva a partir de la fecha parseada, `DateTimeImmutable::getLastErrors()` puede haberse limpiado al llamarse. Lo único que garantiza el rechazo es la comparación que vuelve a escribir la fecha (`format(...) !== $valor`).
   - **Corrección:** quitar la rama de `getLastErrors()` y el import de `DateTimeImmutable`, o dejar un comentario que diga que la garantía es la nueva escritura. Los casos `2026-02-30` y `24:00` del test ya lo cubren.
   - No pude comprobarlo en el código: este worktree no tiene `vendor/nesbot/carbon`.

9. **Faltan los imports de `Support\AjustesMfa::avisoDelMinimoPorRol` en la Tarea 3 (menor).**
   - Usa `MfaChannelRegistry`, `MinimoPorRol` y `PoliticaMfa`, que están en el mismo namespace, más `InvalidArgumentException` y `Muni\Mfa\Contratos\MetodoMfaDeUltimoRecurso`. El plan no lista los dos últimos.
   - **Corrección:** agregar «imports nuevos: `InvalidArgumentException`, `Muni\Mfa\Contratos\MetodoMfaDeUltimoRecurso`» y comprobar que `exigirClaveValida` no lanza nada, porque el `in_array(..., $this->claves())` va primero en el `||`.

Verificado contra el código:
- Existen todos los archivos de test de los comandos de verificación.
- `mfa.metodo_registrado` existe (`MetodosDeVerificacion.php:332`, `PasskeyMfaController.php:94`).
- `MarcaDeVerificacion::estaVerificada()` no caduca por tiempo, así que el `travelTo` del test de la gracia vencida es válido.
- `Auditoria::registrar` agrega `ip_hash`, `dispositivo` y `cuando` (`Auditoria.php:60-64`).
- `/admin` pasa por `ExigirSegundoFactor` (`PanelDePruebaProvider.php:57-60`).
- `iniciarTotp` y `cancelarTotp` existen y no tocan `$aviso`.

CRITICA: OBJECIONES
