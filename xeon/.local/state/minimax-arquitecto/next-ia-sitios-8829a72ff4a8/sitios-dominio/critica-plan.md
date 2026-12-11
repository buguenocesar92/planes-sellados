# Crítica del plan `sitios-dominio` (ronda 5)

Todavía no existe nada de lo que el plan usa: `filament-admin/app/Sitios/` no está, `astro-sitios/src/lib/` está vacío y `routes/api.php` solo tiene waitlist y FAQ (`filament-admin/routes/api.php:17-25`). Por eso contrasté las APIs heredadas contra los planes de los que depende. Todas coinciden: `TurnstileVerifier::verificar` (contacto-seguro, línea 172), `IpCliente::real/clave` (líneas 271-280), `OrigenSitios` (390), `formularioDisponible`, `MENSAJES`, `idError` y `atributosError` (825-838), y en el cotizador `Resultado<T>`, `OpcionCotizable`, `opcionesDe` e `interpretarRespuesta` (1317-1342) y `WidgetTurnstile` con `reinicio` (1358-1366). Además, el catálogo trae `tld` con `.cl/.com/.net/.org` (`catalogo.json:560-567`), `phpunit.xml:26` usa `CACHE_STORE=array` y el script `stan` existe (`composer.json:68`). Los conteos de casos (17, 15, 22, 17 y 7+1) cuadran.

Quedan estas objeciones:

1. **El test de caché de la Tarea 4 falla al azar** («guarda en caché 10 minutos…», plan:733-748). `ArrayStore` guarda el vencimiento como entero (`availableAt()` redondea hacia abajo), así que lo guardado dura entre 599 y 600 s según la fracción de segundo del reloj. La primera petición corre con el reloj real, y `travel(599)` parte de un instante un poco posterior. Si la petición tarda más que lo que le falta al segundo en curso, la entrada ya venció, `llamadas` vale 2 y el test falla. Pasa en un pequeño porcentaje de las corridas.
   **Corrección:** primera línea del `it`: `$this->freezeTime();`.

2. **La isla no dice que normalice antes de validar y enviar** (plan:870 y 876). `prepararNombre` existe y tiene test, pero el flujo de `ConsultaDominio.tsx` no la usa. Un constructor literal llamaría `nombreValido(valorCrudo)` y rechazaría «MiPyme» o « mipyme », que el servidor sí acepta.
   **Corrección:** escribir textual `const nombre = prepararNombre(valorDelInput); if (!nombreValido(nombre)) { …invalido… } else { consultarDominio(nombre, tld, token, apiUrl) }`.

3. **El corte por plazo total de `SocketWhois` es impreciso y el test `goteo` queda justo** (plan:229-231 y 368-375). Con `stream_set_timeout` fijo en `$segundos`, una lectura puede bloquearse hasta 0,5 s después de que venció el plazo de 1,0 s. Con el servidor de prueba (un byte cada 0,3 s) el peor caso ronda 1,3 s frente al tope de `< 1.5`, y bajo `carga-segura` con carga puede fallar.
   **Corrección:** antes de cada `fread`, calcular `$restante = $limite - microtime(true)`. Si `$restante <= 0` → `null`. Si no, `stream_set_timeout($s, (int) $restante, (int) (($restante - (int) $restante) * 1e6))`. Así el tiempo total queda en 2 × `$segundos` más un margen mínimo.

4. **El test del contrato puede leer la sección equivocada** (plan:774-785). `strpos($todo, 'POST /api/sitios/dominios/consulta')` toma la primera aparición. Si el índice o el resumen en «Prerrequisitos de despliegue» nombra la ruta antes, recorta otra sección. Además, la línea resumida en esa sección general es obligatoria (plan:619) y ningún test la comprueba.
   **Corrección:** ubicar el encabezado con `preg_match('/^## .*POST \/api\/sitios\/dominios\/consulta.*$/m', $todo, $m, PREG_OFFSET_CAPTURE)` y exigir que haya coincidencia. Ese formato sigue `docs/CONTRATO-WAITLIST.md:21` (`## N. \`POST …\``). Agregar también una aserción de que la sección que empieza en `## Prerrequisitos de despliegue` contiene `whois.nic.cl`.

5. **`dominio.dist.ts` pasa aunque falte el ancla de cierre** (plan:976). Si `id="incluye"` no existe, `indexOf` devuelve -1, `slice` llega casi hasta el final del documento y las aserciones del hueco miran la página entera.
   **Corrección:** antes del `slice`, `const ini = h.indexOf('id="consulta-dominio"'); const fin = h.indexOf('id="incluye"'); expect(ini).toBeGreaterThan(-1); expect(fin).toBeGreaterThan(ini);`, y luego `h.slice(ini, fin)`.

6. **No queda claro que el limitador se registre** (plan:591). «En `boot()`, método privado `limitarDominiosSitios()`» puede leerse como «declarar el método» sin llamarlo.
   **Corrección:** decir textual que `boot()` agrega `$this->limitarDominiosSitios();` después de las llamadas existentes (hoy `filament-admin/app/Providers/AppServiceProvider.php:25`) y que se importan `App\Sitios\Contacto\IpCliente`, `Illuminate\Cache\RateLimiting\Limit` e `Illuminate\Http\Request`.

7. **Pint solo se revisa al final, cuando todo ya está commiteado** (plan:1029). Si `pint --test` falla, hace falta un commit de corrección que el plan no prevé.
   **Corrección:** en cada tarea PHP (1 a 4), antes del commit, `~/bin/carga-segura pint -- bash -c "cd filament-admin && vendor/bin/pint <rutas de la tarea>"`. El `--test` final queda como comprobación.

8. **El contrato de `ConsultorDeDominio` contradice un test** (plan:221 contra plan:721-726). La interfaz dice «nunca lanza». Si el constructor cumple eso envolviendo `preguntar()` en un `try` dentro de `WhoisNicCl`, el log sale con `motivo => 'sin_respuesta'` o sin log, y el test que exige `['consultor' => 'nic', 'motivo' => 'RuntimeException']` falla.
   **Corrección:** reescribir el contrato así: «devuelve `Desconocido` ante respuestas nulas o ilegibles; las excepciones de `ConexionWhois` no se capturan aquí: las captura `ConsultaDeDominio`». Agregar en `WhoisNicCl` la frase «sin `try`/`catch` alrededor de `preguntar()`».

CRITICA: OBJECIONES
