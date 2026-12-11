No encontré problemas. Revisé el diff completo (`5adde84..e31c430`) contra el plan sellado `candados-cabeceras-csp-r3`.

**Corrección y criterios de aceptación**
- **Contrato:** `src/Candados/CabecerasDeSeguridad.php` tiene el constructor, los tres métodos públicos y los tres `it()` de `registrar()` tal como los pide el plan, cada uno conectado a su método.
- **Reglas 1 a 5:** el código las cumple.
  - Rutas por omisión: la portada más el acceso de cada panel con `hasLogin()`. Además descarta una URL de acceso vacía, lo que no contradice el plan.
  - El enmarcado se lee solo de la CSP de bloqueo, con `X-Frame-Options` como alternativa.
  - HSTS pide la ruta con `url()` cambiando `http://` por `https://`, lee `max-age` sin distinguir mayúsculas y acepta comillas. Lo corto falla con una línea `max-age={valor}`.
  - CSP: una CSP solo en Report-Only se acepta únicamente con motivo y da la línea exacta pedida. Si una directiva se repite, vale la primera. Se evalúan `script-src-elem` y `script-src-attr`. El nonce y el hash se validan con las mismas expresiones regulares del plan. `'strict-dynamic'` solo vale junto a un nonce o hash, y `'unsafe-eval'` falla siempre.
  - Una excepción sin motivo da la línea exacta pedida. `object-src` hereda de `default-src`. `base-uri` tiene que ser `'self'` o `'none'`.
- **Mensajes:** cada mensaje es un encabezado seguido de `"\n".implode("\n", $fallos)`. Los encabezados no nombran cabeceras ni directivas, así que un test no puede pasar por el texto fijo.
- **Docblock:** cubre los vectores (MIME sniffing, fuga del Referer, clickjacking, downgrade a HTTP, XSS), menciona `SinCdnDeFuentesNiIconos` y aclara que los motivos son decisiones escritas y confiadas, no verificadas.
- **Fixtures:** los dos middlewares ponen exactamente las cabeceras indicadas. HSTS solo se pone cuando `isSecure()`.
- **Fachada, README y CHANGELOG:** la fachada tiene la firma y el orden de argumentos del plan, queda fuera de `todos()` y trae el párrafo obligatorio. El README cuenta 12 candados y es correcto (hay 12 clases en `src/Candados/`). La viñeta del CHANGELOG está bajo `## [Sin publicar]` → `### Seguridad`.

**Tests**
- `tests/Candados/CabecerasDeSeguridadTest.php` y `tests/Adopcion/CabecerasDeSeguridadTest.php` coinciden literalmente con el plan.
- El caso que falla es real: la app de prueba es un Laravel recién instalado, sin fixture inventada.

**Verificación (`verificacion.txt`, escrita por MiniMax)**
- **Tarea 1:** 17 passed, exit 0, que es lo que pide el plan.
- **Tarea 2:** `tests/Adopcion` pasa con 37 tests, exit 0, incluidos los 3 nuevos.
- **Final:** el comando del CI del PR #19 sale con exit 0, con los dos jobs «Pest + PHPStan + Pint + audit» (8.4 y 8.5) en pass y la comprobación de `headRefOid` contra `HEAD`. `pint --test`, `composer audit`, `red-team-fuzzer` y `universal-pattern-detector` salen con exit 0. El último solo da hallazgos BAJO (olores de tamaño).
- **Rojo:** según el plan está registrado en el slug `-r2`, así que no hace falta en este.
- Las corridas de los escáneres aparecen dos veces con otro nombre de `carga-segura`. Es inofensivo.

**Seguridad y alcance**
- No hay inyección, IDOR, SSRF ni secretos: el candado solo hace peticiones internas de la suite a rutas fijadas por el código del sistema.
- El diff toca solo los archivos que nombra el plan. No se tocó `TestCase.php`, `Pest.php`, `SinCdnDeFuentesNiIconos` ni su test. No hay `@phpstan-ignore` nuevos y todo archivo nuevo trae `declare(strict_types=1)`.

VEREDICTO: APROBADO
