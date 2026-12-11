**Revisión ronda 1 — seg-consulta-codigo**

Las seis tareas cumplen el plan y la verificación registrada coincide con el diff: 30 bloques, todos con su `fin`, y el último bloque de cada comando sale en 0. Pido cambios por tres puntos que esa verificación no cubre: dos candados del repo que el cambio rompe y un 500 en la consulta pública.

No encontré problemas de seguridad en el diff:
- **Código ajeno:** la denuncia siempre crea un aviso nuevo, así que emitir el código en el comprobante no abre uno ajeno.
- **Limitador:** `consulta-codigo` usa la red /64 y el HMAC del código, nunca el código en claro.
- **Correo:** el enlace se emite al construir el correo y queda en una propiedad privada. `Mailable::buildViewData()` incluye `additionalMessageData()` tanto en `send()` como en `render()` (lo confirmé en el vendor), así que el envío real también lo lleva.
- **Fuera de alcance:** el diff no toca `routes/vecino`, `Controllers/Vecino` ni `resources/js/vecino`.

Cambios pedidos:

1. **`config/consulta.php:17`** — `'dias' => (int) env('CONSULTA_CANJE_DIAS', 90)` rompe el candado `tests/Unit/ConfigEnvVaciaTest.php:347` («ningún archivo de config/ convierte env() con (int) ni (float)»). Además, con `CONSULTA_CANJE_DIAS=` vacía da 0 y el canje dura un día.
   - Corrección: `use App\Support\VariableDeEntorno;` y `'dias' => VariableDeEntorno::entero(env('CONSULTA_CANJE_DIAS'), 90),` como en `config/avisos.php:25`.
   - Registrar: `verificar.sh seg-consulta-codigo final` con el molde de Pest sobre `tests/Unit/ConfigEnvVaciaTest.php`, en verde.

2. **`.env.example`** — el diff no lo toca y `config/consulta.php` lee dos variables nuevas. Falla `tests/Feature/DocumentacionAlDiaTest.php:176` («el .env.example nombra todas las variables que el sistema lee»).
   - Corrección: agregar un bloque comentado, sin declararlas vacías: `# CONSULTA_CANJE_CORTE=2026-12-01` y `# CONSULTA_CANJE_DIAS=90`, con una línea que diga que sin corte el canje queda abierto y sin vencimiento.
   - Registrar: el mismo molde sobre `tests/Feature/DocumentacionAlDiaTest.php`, en verde. Ese archivo también compara el número de pruebas del README con la suite; si el margen se pasó, ajustar el README.

3. **`app/Support/Publico/CanjeDeCodigo.php:47`** — `CarbonImmutable::parse($crudo)` lanza con un valor mal escrito en `CONSULTA_CANJE_CORTE` (por ejemplo `30/11/2026x`). Como `ConsultaDeFolioController::formulario()` llama a `activo()`, ese error deja `GET /consultar` en 500 para todos.
   - Corrección: en `corte()`, aceptar solo `AAAA-MM-DD` (`createFromFormat('!Y-m-d', …)` y comprobar que el resultado formatea igual). Un valor presente pero inválido deja el canje cerrado (`activo()` y `admite()` en false), sin excepción; vacío o ausente sigue siendo abierto, como dice el plan.
   - Test en `tests/Feature/Publico/CanjeDeCodigoTest.php`: con `config()->set('consulta.canje.corte', 'no-es-fecha')`, `GET /consultar` responde 200 sin el enlace a `/consultar/recuperar`, y GET y POST de `/consultar/recuperar` responden 404 sin emitir filas.

VEREDICTO: CAMBIOS
