**Revisión ronda 1 — seg-consulta-codigo-r3**

La Tarea 2 rompe el comprobante del camino sin JavaScript: el vecino recibe el texto cifrado en vez de su código. Las Tareas 1 y 3 cumplen el plan.

1. **`resources/views/denuncia/sin-javascript.blade.php:58-60` (con `app/Http/Controllers/DenunciaCiudadanaController.php:123-128` y `:162`) — regresión funcional.**
   - **Qué está mal:** el controlador guarda `codigo` cifrado con `Crypt::encryptString`, pero la vista Blade sigue leyendo `session('codigo')` directo. Lo imprime y se lo pasa a `<x-denuncia.codigo>`, así que el texto visible, el enlace `#c=` y el QR salen con el cifrado. El vecino se queda sin credencial utilizable.
   - **Alcance:** afecta al POST sin `X-Inertia` (destino `denuncia.sin-js`) y a `/denuncia` con `denuncia-en-react` apagado, que es su valor de nacimiento (`:82-97`).
   - **Corrección:** `formularioSinJavascript()` debe pasar a la vista `'recibida' => DenunciaRecibidaData::desdeLaSesion(request())` (o al menos el código ya descifrado). La vista debe usar `$recibida?->codigo` en las líneas 58-60 y no leer más `session('codigo')`. Un cifrado ilegible debe caer en la rama `@else` (comprobante sin código), nunca mostrarse.

2. **`tests/Feature/Publico/ComprobanteConCodigoTest.php:94-109` — el control no prueba el comprobante real.**
   - **Qué está mal:** el plan pide «el comprobante sigue mostrando el código (control)». El test solo llama a `DenunciaRecibidaData::desdeLaSesion()` a mano; por eso el ítem 1 pasó en verde.
   - **Corrección:** agregar un test HTTP que haga `POST /denuncia` sin `X-Inertia`, siga la redirección a `/denuncia/sin-javascript` y afirme tres cosas:
     - el HTML contiene un código con forma `[A-HJKMNP-Z2-9]{4}-…` y `BuscadorDeAviso::buscarPorCodigo()` devuelve ese aviso;
     - el HTML contiene el enlace `EnlaceDeConsulta::para($codigo)`;
     - el HTML no contiene el valor crudo de `session('codigo')`.
   - Repetir el caso con `GET /denuncia` y `denuncia-en-react` apagado. Registrar rojo y verde con `verificar.sh … 2`.

3. **`.superpowers/minimax/seg-consulta-codigo-r3/reporte.md` — no existe.**
   - **Qué está mal:** el plan (Tarea 1.1) exige anotar en `reporte.md` y en el CHANGELOG que el canje sin valor pasa de abierto a cerrado. El CHANGELOG está; el reporte no.
   - **Corrección:** crearlo con ese cambio de valor por omisión y con el comportamiento del flash del código (se borra tras la petición del comprobante; recargar lo muestra sin código). Anotar también que `activo()` ahora es `false` antes de la fecha de corte.

**Observaciones que no bloquean**

- `app/Http/Controllers/EmergenciaCiudadanaController.php:103` sigue guardando `codigo` en claro en la sesión, y `denuncia/emergencia.blade.php` lo lee directo. Es el mismo defecto del diagnóstico 2, pero el plan no lo nombra: queda para un plan aparte, no para esta ronda.
- `verificacion.txt` tiene tres bloques sin `--rojo` con salida distinta de 0 (tarea 1, 2 y 3). Los tres eran tests del canje que aún no fijaban el corte, y la corrida siguiente idéntica quedó en verde. El plan pedía registrar los rojos solo con `--rojo`.
- La aserción sobre `getHandler()->read()` en `ComprobanteConCodigoTest.php:103` solo mide algo real si el driver de sesión del test es `database`; el plan lo admite así.

**Lo que sí cumple**

- **Tarea 1:** `CanjeDeCodigo::activo()` y `admite()` cierran ante `false`, `true`, `null`, `''`, `'basura'` y `123`. El dataset lo cubre con GET 200 y POST sin código, hay control con fecha válida, y la documentación y `.env.example` están alineados.
- **Tarea 3:** las tres aserciones prueban lo que declaran. El limitador se mide con `RateLimiter::attempts()` sobre la llave real por HMAC, que coincide con `AppServiceProvider.php:679-693`.
- **Verificación final:** Pest con salida 0, PHPStan sin errores, y los dos escáneres con 0 ALTO y 0 MEDIO.
- **Alcance:** los cambios en `GVariantesUnicodeTest` y `CodigoDeConsultaTest` son consecuencia necesaria del nuevo valor por omisión. No hay secretos en el diff.

La búsqueda de otros lectores de `session('codigo')` no cubrió todo `resources/js` ni `routes/`; cubrió los controladores públicos, los dos middleware de Inertia y las vistas de `denuncia/`.

VEREDICTO: CAMBIOS
