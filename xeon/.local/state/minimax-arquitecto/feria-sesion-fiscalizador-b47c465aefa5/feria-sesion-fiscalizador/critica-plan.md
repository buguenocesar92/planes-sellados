Terminé de contrastar el plan con el código. El plan está bien armado en lo puntual (las anclas de reemplazo existen y se repiten una sola vez, los conteos de tests coinciden y las APIs citadas están en `vendor/`), pero tiene un hueco de seguridad que anula el cierre remoto para las cuentas que entran por el SSO municipal (Keycloak), además de otras objeciones menores.

## Objeciones

1. **El auto-login silencioso del SSO deshace el cierre remoto (y el corte de jornada) en segundos.**
   - `resources/views/auth/sso-boton.blade.php:38-62`: la pantalla `/login` (que incluye ese parcial en `ingresar.blade.php:27`) lanza `sso.redirect?silent=1` a los 700 ms.
   - `KeycloakSsoController.php:261-266` hace `Auth::login()` y además marca el segundo factor local como cumplido. El propio paquete lo advierte en `:268-270`: «si no el auto-login volvería a entrar de inmediato».
   - Escenario concreto: roban el teléfono, el gestor pulsa «Cerrar sesiones», y `VencerSesion` invalida la sesión y manda a `/ingresar`, que redirige a `/login`. Si la sesión de Keycloak del teléfono sigue viva, el SSO silencioso vuelve a entrar sin contraseña ni código. Como el nuevo ingreso es posterior a `sesiones_cerradas_en`, el ladrón queda dentro.
   - El Aviso del plan («corta la sesión de este sistema, no la de Keycloak») se queda corto: no dice que el cierre se rodea automáticamente.
   - **Corrección:** cuando `VencerSesion` corta una navegación HTML y la petición trae `muni_sso=1`, debe hacer lo mismo que `/salir` (`routes/web.php:236-245`):
     - olvidar `muni_sso` y `muni_sso_idt`;
     - redirigir a `KeycloakSsoController::urlLogout(true, $idToken, publicBaseFrom($request))` en vez de lanzar la excepción.
   - Para el 401 JSON hay que olvidar las mismas cookies, guardar en la sesión nueva una marca que obligue a pasar por el logout de Keycloak en la siguiente navegación, y agregar un test que lo cubra.
   - Si eso queda fuera de alcance, el Aviso debe decir textualmente: «para cuentas SSO el cierre remoto NO es efectivo mientras viva la sesión de Keycloak; hay que cerrarla también en la consola de Keycloak». En ese caso la decisión la toma César antes de construir, no el constructor.

2. **`/salir` deja de hacer el logout del SSO cuando la sesión ya venció.** `VencerSesion` va en «web» y lanza la excepción antes de que corra la ruta de `routes/web.php:233-246`. Un fiscalizador SSO que pulsa «Salir» después de medianoche no pasa por Keycloak, no se borran sus cookies del SSO y el auto-login lo vuelve a meter.
   - **Corrección:** se resuelve junto con el punto 1, más un caso en `SesionDeJornadaDelFiscalizadorTest`: POST `/salir` con la sesión vencida y la cookie `muni_sso=1` responde con el logout del SSO y borra esas cookies.

3. **Falta revisar la suite existente, que ahora pasa por `VencerSesion`.** El barrido del Diagnóstico 15 solo buscó `lifetime` y `getMiddlewareGroups`. Cualquier test que cumpla una de estas condiciones cambia de resultado:
   - escribe la llave del guard en la sesión sin `auth.ingreso_en`;
   - hace `Auth::login()` o `post('/login')` y después avanza el reloj más de 120 minutos (`travel` o `setTestNow`);
   - prueba `/salir`.

   Esos tests solo corren en CI (sin MariaDB local), así que el plan descubriría la rotura en 5.3 B sin ninguna tarea que la arregle. Por ejemplo, `MfaCodigoDeRescateTest.php:72-75` usa `Auth::login()` real seguido de peticiones.
   - **Corrección:** agregar un paso 3.0 de compuerta: `grep -rlnE "getName\(\)|login_web_|Auth::login\(|->travel|setTestNow|post\('/login'|/salir" tests/Feature`, con la lista esperada ya medida y, para cada archivo, el resultado esperado tras el cambio o el ajuste necesario.

4. **La compuerta 2.0 no detecta nada si grep falla.** `! grep -nE … docker-compose.yml …` también da verdadero cuando grep termina con código 2 (archivo inexistente o error). Además omite `docker/docker-entrypoint.prod.sh`, que es el entrypoint real de producción (lo cubre el primer grep solo de casualidad, por `--include=*.sh`).
   - **Corrección:** `test "$(cat docker-compose.yml docker-compose.prod.yml Dockerfile docker-entrypoint.sh docker/docker-entrypoint.prod.sh | grep -cE 'SESSION_LIFETIME|lifetime')" = 0`.

5. **El Diagnóstico 15 afirma de más («Nadie más lee el valor»).** El barrido excluyó `vendor/`. Laravel usa `session.lifetime` también para la cookie `XSRF-TOKEN`, que ahora pasará de 2 a 24 horas. No es grave, pero el plan presenta como medido algo que no midió.
   - **Corrección:** cambiar la frase a «en `app/`, `config/`, …» y agregar a Riesgos que la cookie `XSRF-TOKEN` sigue el mismo tiempo de vida de 24 horas.

6. **El panel deja de mandar a su propio login.** La `AuthenticationException` que lanza `VencerSesion` desde la pila del panel usa `redirectGuestsTo('/ingresar')` (`bootstrap/app.php:131`), no `/feria/login`. No es un fallo de seguridad, pero cambia lo que ve el usuario del panel sin que el plan lo diga.
   - **Corrección:** pasar el tercer argumento `redirectTo` de `AuthenticationException` con `Filament::getLoginUrl()` cuando la ruta sea del panel, o declararlo explícitamente en Fuera de alcance.

7. **El alcance de la policy por feria no tiene test.** Un gestor de la feria A puede cerrar sesiones de fiscalizadores de la feria B: la policy no acota por feria y la tabla no filtra. El plan lo acepta como «peor abuso», pero ningún test fija esa decisión.
   - **Corrección:** agregar a Riesgos o Fuera de alcance, de forma explícita: «la policy no acota por feria (igual que `update`)». Así el revisor no lo marca como un IDOR nuevo.

CRITICA: OBJECIONES
