# Crítica de otra casa — feria-sesion-fiscalizador (ronda 4)

- Cuenta: agy cuenta 1 (~/.gemini de César), invocación directa, repo en solo lectura (bwrap)
- Casa: Google Antigravity / Gemini (agy por defecto (agy1.sh)), ARQ_GEMINI_MUNI=1 — no Claude
- Fecha: 2026-12-06 20:22 -0300
- Plan criticado: sha256 50fd385a5af3bb21

revisor=agy cuenta 1 (directo, bwrap solo lectura) casa=Google/Gemini
fecha: 2026-12-06T20:16:30-03:00 contexto: git archive HEAD d2f175f + .superpowers/minimax/feria-sesion-fiscalizador/plan.md
---
1. **[FONDO] La rama de rojo descartable del paso 5.3 A falla 18/20 por `Class "App\Support\VigenciaDeSesion" not found`, no 14/20 por comportamiento (`plan.md:1372-1374`, `plan.md:2171-2190`).**
   - En [plan.md](file:///home/cesar/.cache/agy1.k0NO9D/.superpowers/minimax/feria-sesion-fiscalizador/plan.md#L2175-L2177), el comando crea la rama de rojo sobre `d2f175f` y hace `checkout` únicamente de `tests/Feature/SesionDeJornadaDelFiscalizadorTest.php` y `tests/Feature/CierreRemotoDeSesionesTest.php`.
   - Sin embargo, `SesionDeJornadaDelFiscalizadorTest.php` importa `App\Support\VigenciaDeSesion` (`plan.md:1018`) y referencia `VigenciaDeSesion::ZONA` dentro de `jornadaHora()` (`plan.md:1076`) y `VigenciaDeSesion::CLAVE_ACTIVIDAD` (`plan.md:1089`, `plan.md:1148`). Esa clase no existe en `d2f175f`.
   - Al ejecutarlo en CI tal como está escrito, 18 de los 20 casos fallan con `Error: Class "App\Support\VigenciaDeSesion" not found` —incluidos 4 de los 6 que el plan espera en verde (`23:59:59`, `119 minutos` PWA, `119 minutos` panel y `actingAs`)— y solo pasan 2 (los de `/login`). Esto incumple la compuerta de `plan.md:2190` («Cualquier otra cifra, o un caso que falle por otra razón… invalida el rojo»).
   - **Corrección exacta:** en `plan.md:2176-2177`, incluir `app/Support/VigenciaDeSesion.php` en el `git checkout` y `git commit` de la rama descartable (es una clase pura sin cablear en middleware ni `config/session.php`, por lo que no altera el comportamiento de `d2f175f` y permite medir los fallos reales de comportamiento).

2. **[FONDO] Cifra de rojo esperada en CI incorrecta en 3.2 y 5.3 A: el caso de `/salir` con SSO ya pasa en la base `d2f175f` (son 13 fallos y 7 pasan, no 14 y 6).**
   - En [routes/web.php](file:///home/cesar/.cache/agy1.k0NO9D/routes/web.php#L233-L246), `POST /salir` ya lee `muni_sso` y `muni_sso_idt`, ejecuta `Auth::logout()`, invalida la sesión, olvida ambas cookies y redirige a `KeycloakSsoController::urlLogout($vinoDeSso, $idToken, $base)`.
   - Por ello, una vez presente `VigenciaDeSesion.php` en la rama de rojo (objeción 1), el caso `con SSO, /salir con la sesión ya vencida sigue haciendo el logout de Keycloak` (`plan.md:1304-1313`) **pasa** sobre `d2f175f` (actúa como test de no-regresión para comprobar que `VencerSesion` no rompa el single logout de `/salir`).
   - El total real del rojo en CI será **20 fallos nuevos** (**13 fallan y 7 pasan** en `SesionDeJornadaDelFiscalizadorTest` + **7 fallan** en `CierreRemotoDeSesionesTest`), no 21 (14/6 + 7). Con la regla estricta de `plan.md:2190`, el coordinador rechazaría un rojo correcto.
   - **Corrección exacta:** cambiar en `plan.md:1373` y `plan.md:2181-2184` la expectativa a **20 casos nuevos fallan** (`SesionDeJornadaDelFiscalizadorTest`: **13 fallan y 7 pasan**), agregando «con SSO, `/salir` con la sesión ya vencida…» a la lista de casos que pasan en la base.

3. **[FORMA] El invariante declarado de `MINUTOS_DE_UN_DIA = 1440` no cubre el sábado de cambio de horario de abril (25 horas) (`plan.md:159-162`, `plan.md:507-511`).**
   - El plan afirma que `1440` minutos garantizan que un ingreso a las `00:00:00` llegue vivo a las `23:59:59` sin peticiones intermedias. En `America/Santiago`, el día del retraso de reloj en abril (`2026-04-04`) dura **25 horas (1500 minutos)**, por lo que una sesión sin actividad desde las `00:00:00` caducaría en Redis/cookie a las `23:00:00` (segunda pasada), una hora antes de medianoche.
   - **Corrección exacta:** documentar esta excepción de 1 hora en la sección `Riesgos` (o bien elevar `MINUTOS_DE_UN_DIA` a `1500` y actualizar las aserciones de `1440` en `ConfigEnvVaciaTest` y `VencerSesionRegistradaTest` si se desea cumplir el invariante también esa noche).

4. **[FORMA] Dos citas de línea ligeramente desplazadas en el Diagnóstico (`plan.md:24-25`, `plan.md:36`).**
   - `plan.md:24-25` cita `routes/web.php:96-130` y `$request->session()->regenerate()` en `:118`; en [routes/web.php](file:///home/cesar/.cache/agy1.k0NO9D/routes/web.php#L96-L138), `POST /login` va hasta la línea `138` y `$request->session()->regenerate()` está en `:120` (`:118` es `if (Auth::attempt($cred))`).
   - `plan.md:36` cita `app/Support/RescateDelSegundoFactor.php:57`; en [RescateDelSegundoFactor.php](file:///home/cesar/.cache/agy1.k0NO9D/app/Support/RescateDelSegundoFactor.php#L58), `CLAVE_INGRESO` está en la línea `58`.
   - **Corrección exacta:** actualizar las citas a `routes/web.php:96-138` (`:120`) y `app/Support/RescateDelSegundoFactor.php:58`.

CRITICA: OBJECIONES
--- rc=0
