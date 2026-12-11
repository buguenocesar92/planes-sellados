## Crítica de `sitios-contacto-seguro/plan.md`

Contrasté el plan con el código real y con los planes de los que depende (`sitios-astro-scaffold`, `sitios-catalogo-y-paginas`). En `filament-admin` hay mucho que sí cuadra con el plan:
- las referencias de línea de `routes/api.php`, `AppServiceProvider.php:41-48`, `bootstrap/app.php` y `routes/console.php`;
- las claves de `config/sitios.php` del scaffold, todas cadenas con valor por omisión, así que `config()->string()` no lanza;
- `Limit::$decaySeconds`;
- el número de tests declarado en cada tarea.

`astro-sitios/` aún no existe, como el plan ya advierte. Quedan estas objeciones:

1. **El formulario manda datos personales en la URL antes de hidratarse.** Usa `client:visible` y Astro lo pre-renderiza como un `<form>` sin `method` ni `action`. Si alguien pulsa Enviar antes de la hidratación, o con JS bloqueado, el navegador hace un GET a la misma página con `nombre`, `email`, `telefono` y `mensaje` en el query string. Esos datos quedan en los logs del CDN, en el historial y en el `Referer`. Eso choca con la Ley 21.719 (minimización) y con la regla de mejora progresiva de `CLAUDE.md` §2.
   **Corrección:**
   - En la Tarea 6, `<form method="post" noValidate onSubmit={…}>`.
   - El botón de envío se renderiza con `disabled` hasta un `useEffect(() => setHidratado(true))`.
   - Un `<noscript>` con `MENSAJES.noDisponible`.
   - En `publicadoContacto.dist.ts`:
     - `expect(c).toMatch(/<form[^>]*method="post"/)`;
     - que el `<button type="submit"` del HTML publicado lleve `disabled`.

2. **Los errores de campos que no están en `CAMPOS` se pierden en silencio.** `tipo`, `service_code` y `sitio_web` pueden volver con 422 (por ejemplo, `sitio_web` con más de 500 caracteres), pero `primerCampoConError` devuelve `null` y no hay ningún `<p>` para ellos. Además, `cf-turnstile-response` está en `CAMPOS`, pero el plan solo da `id` a «cada control», y el contenedor de Turnstile no es un control.
   **Corrección:**
   - Agregar `MENSAJES.validacionGeneral` («Revisa el formulario e inténtalo otra vez.»), que se muestra en `role="alert"` cuando `errores` trae claves fuera de `CAMPOS`.
   - Especificar `<div id="campo-cf-turnstile-response" tabIndex={-1}>` con `<p id="error-cf-turnstile-response">`.
   - Un test en `libContacto.test.ts`: `primerCampoConError({ tipo: ["x"] })` → `null`, y una nueva `hayErroresFueraDeCampos({ tipo: ["x"] })` → `true`.

3. **El asistente rompe la decisión sobre la demo.** En la Tarea 6, «Cotizar» → `/cotizar/?servicio=<slug>` también para `slug === "demo"`. Pero el propio plan, en la respuesta a la obj. 6 de la ronda 1, y `paginas.dist.ts` del plan de catálogo (línea 790) fijan que la demo va a `/#contacto` hasta que exista `sitios-cotizador`.
   **Corrección:**
   - Una función pura `enlaceCotizar(slug?: string)` en `asistente.ts`: `"demo"` → `/#contacto`; sin slug → `/cotizar/`; otro → `/cotizar/?servicio=<slug>`.
   - Tres aserciones en `libContacto.test.ts`.

4. **Falta un prerrequisito de despliegue: el worker de la cola.** `filament-admin/.env.example:43` trae `QUEUE_CONNECTION=database`. `AvisarNuevoLead` es `ShouldQueue`, así que sin `php artisan queue:work` no sale ningún aviso a Telegram, y nada lo advierte. Ni `CONTRATO-SITIOS.md` ni la nota de la Tarea 4 mencionan el worker; solo `schedule:work`.
   **Corrección:**
   - Agregar «worker de cola (`queue:work` o Horizon) obligatorio» a «Prerrequisitos de despliegue» en `docs/CONTRATO-SITIOS.md` y a la nota de la Tarea 4.
   - En el test «documenta el contrato», `->toContain('queue:work')`.

5. **La verificación final con Pint puede fallar por archivos de otro plan.** Corre `pint --test … tests/Feature/Sitios`, y ese directorio incluye `CatalogoTest.php` de `sitios-catalogo-y-paginas`. Ese archivo trae closures de una línea (`function (array &$d): void { $d[...] = ...; }`, catálogo plan:234-290) que el preset de Laravel probablemente reformatea. Si es así, `--test` fallaría por código ajeno, y el constructor tendría que tocar fuera de su alcance o quedar bloqueado.
   **Corrección:** listar solo los tests de este plan: `tests/Feature/Sitios/TurnstileTest.php`, `IpClienteTest.php`, `ContactoTest.php`, `AvisoYPurgaTest.php` y `ConfiguracionTest.php` (lo edita la Tarea 2), más `tests/Fakes`.

6. **Riesgo de redeclarar funciones globales en Pest.** `peticionSitios()`, `datosContactoSitios()` y `enviarContactoSitios()` se declaran en el espacio de nombres global. `sitios-catalogo-y-paginas` ya puso un `namespace` en `CatalogoTest.php` justo para evitar este choque (catálogo plan:165-171). `sitios-cotizador` y `sitios-pago-flow` agregan tests al mismo directorio; si alguno repite un nombre, la suite completa muere con un fatal.
   **Corrección:** `namespace Tests\Feature\Sitios\IpClienteTest;` y `namespace Tests\Feature\Sitios\ContactoTest;` en esos dos archivos, como en el precedente.

7. **El test de preflight CORS pasa aunque CORS esté abierto.** Laravel no publica `config/cors.php` y su valor por omisión es `allowed_origins => ['*']`. Así, `assertHeader('Access-Control-Allow-Origin')` pasa siempre, y la rama «si falla, crear `cors.php`» nunca se ejecuta. El test no comprueba nada de lo que dice.
   **Corrección:** elegir una de dos.
   - (a) Asumir `*`: renombrar el test a «el preflight no bloquea a la landing (CORS abierto; el control real es `OrigenSitios`)» y documentarlo en `CONTRATO-SITIOS.md`.
   - (b) Exigir el origen exacto: `->assertHeader('Access-Control-Allow-Origin', 'https://sitios.next-ia.cl')` más un preflight desde `https://malicioso.test` con `->assertHeaderMissing('Access-Control-Allow-Origin')`. Eso obliga a crear `config/cors.php` con la unión de los orígenes de Next-IA y de Sitios.

   No dejarlo condicional.

8. **El criterio «foco al primer campo con error» no se puede verificar en vivo.** Sin backend, la API no responde, el resultado es `red` y nunca hay un 422; además, `formularioDisponible` exige `https`. El paso «con errores de validación, el foco va al primer campo» de la verificación en vivo es imposible tal como está escrito.
   **Corrección:** en el recorrido con Playwright, interceptar `page.route('https://api.sitios.next-ia.cl/api/sitios/contacto', r => r.fulfill({ status: 422, contentType: 'application/json', body: '{"errors":{"email":["Ese correo no parece válido: revisa que tenga @ y un dominio."]}}' }))`. Luego comprobar que `document.activeElement.id === 'campo-email'` y que se ve el texto. Si no hay navegador, `bloqueo.md`, como ya dice el plan.

9. **`IpCliente::clave` no valida antes de `inet_pton`.** Con `REMOTE_ADDR` vacío o inválido (CLI, Octane o un proxy mal configurado), `inet_pton` devuelve `false` y puede emitir un warning, que en tests Laravel convierte en excepción. El paso «si es IPv6 (`inet_pton` de 16 bytes)» no define qué pasa con `false`.
   **Corrección:**
   - Si `filter_var($ip, FILTER_VALIDATE_IP) === false`, devolver `'desconocida'`; recién después llamar a `inet_pton`.
   - Agregar al `it('agrupa las IPv6…')`: `->and(IpCliente::clave(peticionSitios('')))->toBe('desconocida')`.

10. **El índice ciego no tiene test de normalización.** El plan dice que `Huellas::correo` aplica `mb_strtolower(trim())`, pero ContactoTest solo envía un correo ya en minúsculas: una implementación sin normalizar pasaría igual.
    **Corrección:** en `it('recibe un contacto válido…')`, o en un `it` nuevo, enviar `'email' => '  Ana.Demo@Example.TEST '` (la regla `email:rfc` acepta el valor recortado por el middleware `TrimStrings`). Esperar `email_index === hash_hmac('sha256', 'ana.demo@example.test', 'clave-indice-prueba')`.

11. **`service_code` no lleva `bail`.** Con `service_code` como arreglo, la regla `string` falla, pero el cierre se ejecuta igual: Laravel evalúa todas las reglas sin `bail`. El cierre llama a `Catalogo::servicio(string $code)` con un arreglo, lo que da un `TypeError` y un 500 en vez de un 422.
    **Corrección:**
    - Reglas `['bail', 'nullable', 'string', 'max:40', <cierre>]`, y en el cierre `if (! is_string($valor) || app(Catalogo::class)->servicio($valor) === null) $fail(...)`.
    - Agregar al `it('rechaza un servicio que no está en el catálogo')`: `enviarContactoSitios(datosContactoSitios(['service_code' => ['x']]))->assertStatus(422)`.

12. **`csp.mjs` importa una dependencia que no está declarada.** `import { loadEnv } from "vite"` funciona solo si npm deja `vite` en la raíz de `astro-sitios/node_modules`. Vite es dependencia transitiva de Astro y no está en `package.json`, y el plan prohíbe agregar paquetes.
    **Corrección:** importar `loadEnv` desde Astro si lo reexporta en la versión instalada (`astro/config`; comprobarlo en `node_modules/astro/package.json` `exports`). Si no lo reexporta, leer `.env` y `.env.production` con un parser mínimo propio en `csp.mjs` (líneas `PUBLIC_[A-Z_]+=`) y dejar un test en `cspScript.test.ts` con un `.env` temporal que traiga `PUBLIC_SITIOS_API_URL=https://api.test`.

13. **El comentario de la purga habla de MariaDB, pero la producción declarada es PostgreSQL** (`filament-admin/.env.example:24-28`). No afecta al código, porque `whereDate` es portable, pero induce a error a quien lea.
    **Corrección:** cambiar el texto a «SQLite y PostgreSQL».

CRITICA: OBJECIONES
