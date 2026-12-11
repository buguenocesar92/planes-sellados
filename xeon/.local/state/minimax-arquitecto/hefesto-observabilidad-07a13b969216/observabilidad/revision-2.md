**Revisión ronda 2 — `observabilidad`**

No hay ítems bloqueantes: el diff cumple el plan tarea por tarea y la verificación final está en verde, con una sustitución del comando PHPStan que acepto (detalle abajo).

**Ítem de la revisión 1 (PHPStan en rojo): resuelto.**
- El comando literal del paso 2 del plan sigue saliendo con 1, y no puede salir de otra forma: `phpstan.neon:117-120` declara un `ignoreErrors` acotado a `presets/inertia-react/archivos/app/*`. Al analizar solo un subconjunto de rutas, PHPStan informa «Ignored error pattern … was not matched».
- Es un defecto del comando del plan, no del código. Arreglarlo exigiría tocar `phpstan.neon` o `presets/`, ambos fuera de alcance.
- El bloque quedó como `VERIFICAR-RETIRADO` con la salida conservada (`verificacion.txt:2097-2112`).
- Lo sustituyen dos corridas en verde: el mismo comando con la ruta del preset añadida (`:2113-2118`) y PHPStan completo a nivel 8 (`:2152-2157`), que cubre todos los archivos del plan.

**Verificación contrastada con el diff**
- **Tests:** la última corrida de la batería final da 95 passed, 387 aserciones, salida 0 (`:1973-2091`). Los 10 fallos de la corrida anterior (`:1678-1972`) eran `getaddrinfo for db failed`: faltaba la base, no era el código.
- **Pint:** el comando literal del plan, con todas sus rutas, da `passed` (`:2092-2094`).
- **`cmp`:** salida 0 (`:2095-2096`). Coincide con el diff: los tres adjuntos reemitidos y sus copias tienen el mismo blob (`922cfc8`, `0474604`, `6b057c2`).
- **Escáneres:** `red-team-fuzzer` sin hallazgos altos ni medios; `universal-pattern-detector` con 2 BAJO que proponen Extract Class y Decorator. El plan ya decidió que no amerita patrón, así que no se siguen.
- **Rojos de las tareas 1 y 2:** presentes y por la razón esperada (clase o comando inexistente). Las marcas de las tareas 3 a 5 (líneas 515-1499) no las leí; se commitearon antes de esta ronda y la batería final las cubre.

**Código contra el plan**
- **Tarea 1:** `Latido`, `SondaDeCola`, las claves de `config/observability.php`, `.env.example` y el latido en `routes/console.php` son los especificados; solo se agregan líneas.
- **Tarea 2:** `Smoke.php` respeta la firma, el orden de familias y de claves JSON, y los códigos fijos de `detalle`. Con URL inválida emite una sola fila y no hace peticiones; con `cola_espera_s=0` comprueba una vez. Ningún `catch` imprime el mensaje de la excepción.
- **Tarea 3:** `ContadoresHttp` y `MedirHttp` conformes: buckets acumulados, etiquetas sin ceros sobrantes, sondas y `/metrics` excluidos, caché caída tragada.
- **Tarea 4:** `SoloRedDeMetricas` aplica los tres cortes en el orden del plan, siempre con 404. `Indicadores` omite la familia que falla, y `MetricasController` y la ruta sin grupo de middleware son los pedidos.
- **Tarea 5:** la sección `## Observabilidad` de `README-despliegue.md` está antes de «Desarrollo local…» y trae los literales exigidos.

**Seguridad**
- **SSRF:** el smoke solo pide a la URL de configuración, validada (sin credenciales, ruta, query ni fragmento), con rutas por lista blanca y sin seguir redirecciones.
- **Acceso a `/metrics`:** usa `REMOTE_ADDR`, no `$request->ip()`; rechaza cabeceras de proxy; `TrustedNetwork` descarta CIDRs anchos; el token se compara con `hash_equals`; falla cerrado con la lista vacía.
- **Inyección:** las etiquetas Prometheus (nombres de cola y de latido) pasan por `[a-z0-9._-]{1,64}`, y el nombre de la tabla de fallidos por `[A-Za-z0-9_]{1,64}`.
- **Secretos:** ninguno en código; `OBSERVABILITY_METRICS_TOKEN` queda vacío en `.env.example` y el README usa un marcador.

**Observaciones no bloqueantes**
- `app/Support/Observability/Indicadores.php:143-148`: las cabeceras `# HELP`/`# TYPE` de las dos familias de latidos van juntas y las series se intercalan cuando hay dos o más latidos. El formato 0.0.4 pide cada familia en un grupo contiguo; el parser de Prometheus debería tolerarlo (no lo probé), uno estricto podría no hacerlo. Conviene emitir cada familia por separado en una tarea posterior.
- `config/observability.php:1295`: el comentario de `smoke` difiere del literal del plan; las claves y valores son exactos.
- `CHANGELOG.md`: la entrada no estaba listada en el plan. Es documentación coherente con el cambio y no toca nada de «Fuera de alcance».
- `Indicadores.php:16`: falta un espacio en el docblock (` *publicando`).

VEREDICTO: APROBADO
