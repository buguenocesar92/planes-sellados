La crítica está terminada. Hay una objeción que bloquea el plan y tres menores.

1. **Bloqueante: el test nuevo rompe la suite completa porque declara una función que ya existe.** El plan declara `function datosDeRegistro(): array` en el archivo nuevo (plan.md:111). Esa función ya está declarada como global en `tests/Feature/Auth/RegistroTest.php:22`, con la firma `datosDeRegistro(array $cambios = []): array`. Pest carga todos los archivos en un mismo proceso, así que el CI del PR caería con `Cannot redeclare function datosDeRegistro()`. `tests/Pest.php:59-60` y `:172-173` advierten justamente de esto.
   - El carril local no lo detecta: cada test corre en su propia invocación de un solo archivo, de modo que el rojo, el verde y las regresiones pasan igual.
   - **Corrección:** en el test de aceptación, cambiar el nombre a `datosDelRegistroCerradoPorConfiguracion()` en la declaración y en sus tres usos (plan.md:146, :160 y :172). Otra opción es poner el arreglo en una variable local de cada `it`.
   - **Añadir a la verificación:** una línea que confirme que no hay globales duplicadas, por ejemplo `! grep -rhoE '^function [A-Za-z_]+' tests | sort | uniq -d | grep .` → 0.

2. **Menor: `(bool) env(...)` abre el registro con valores que parecen de cierre.** Laravel solo traduce los literales `true`/`false`/`(true)`/`(false)`. Con `PORTAL_REGISTRO_ABIERTO=no`, `off` o `0 ` (con espacio al final), `(bool)` da `true` y el registro queda abierto. Este repo ya tropezó con algo parecido en `phpunit.xml:32-35`.
   - **Corrección:** en `config/legal.php`, usar `'registro_abierto' => filter_var(env('PORTAL_REGISTRO_ABIERTO', false), FILTER_VALIDATE_BOOL),`.
   - **Añadir al test nuevo:** un caso que ponga `putenv('PORTAL_REGISTRO_ABIERTO=no')` con el mismo patrón de guardar y restaurar del primer test. Al hacer `require` de la config, debe dar `toBeFalse()`.

3. **Menor: la línea nueva de `phpunit.xml` debería llevar `verbatim="true"`.** Sin ese atributo, PHPUnit convierte `"true"` en booleano y lo pasa a `putenv` como `"1"`. Hoy funciona por casualidad, pero se aparta de la convención documentada en `phpunit.xml:32-35` y `:41`.
   - **Corrección:** `<env name="PORTAL_REGISTRO_ABIERTO" value="true" force="true" verbatim="true"/>`, junto a `TURNSTILE_ENABLED` (`:41`), con un comentario de una línea: «la suite prueba el registro abierto; los tests del cierre lo cierran con config()->set()».

4. **Menor: la ubicación en `.env.example` es ambigua.** El plan dice «junto al bloque de alertas operativas (`:284`)», pero las variables `ALERTAS_*` están en `.env.example:288-289` y en `:282` está `ESTUDIO_AVISO_CORREO`.
   - **Corrección:** «inmediatamente después de la línea `ALERTAS_*` final (`:289`), separada por una línea en blanco».

Revisé estos puntos y no encontré problemas:
- **Rutas y payload:** las rutas `cuenta.registro`, `cuenta.registrar`, `cuenta.revisa-correo`, `app.estudio.nuevo` y `sitio.portada` existen. El payload coincide con `RegistroRequest`, y Turnstile está apagado por `phpunit.xml:41`.
- **Helpers y tipos:** `aprobarTextosLegales` y `documentoLegal` están en `tests/Pest.php`. `LegalDocument::TIPOS` son los tres tipos que usa el test.
- **Textos:** el layout no contiene «revisión legal», así que `assertDontSee` es válido.
- **Estudio:** el 503 de `app.estudio.nuevo` ya se prueba igual en `tests/Feature/Legal/TextosLegalesTest.php:43`.
- **E2E:** en CI, `cp .env.example .env` deja el registro cerrado, pero los textos sembrados no están aprobados, así que ya respondía 503.

CRITICA: OBJECIONES
