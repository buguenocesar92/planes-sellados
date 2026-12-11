**Revisión ronda 2: astro-bloqueos-pr31-r2. Apruebo; no pido cambios.**

Leí el diff completo (25 archivos) contra el plan sellado, la evidencia de `verificacion.txt` y la revisión anterior. La revisión 1 aprobó sin ítems pendientes, así que no hay nada [REPETIDO].

**Cumplimiento por tarea**
- **Tarea 1 (orígenes):**
  - `OrigenesDelSitio` sigue el plan punto por punto. Enmascara las entradas con `@` antes de llamar a `parse_url`, con la regex codiciosa que pide el plan. Exige host de dominio real, deja `http` solo para los tres hosts locales, normaliza el puerto y quita repetidos.
  - `cors.php`, `api-publica.php`, `antibots.php` y `area-cliente.php` leen la misma clase. `OrigenesPermitidos::lista()` vuelve a validar la lista en cada llamada.
  - `ArranqueDeProduccion::problemasDeOrigenes` arma los mensajes con el texto exacto del plan y solo con las entradas descartadas ya enmascaradas.
  - En `phpunit.xml` las dos variables quedan vacías con `force="true"`. La documentación (`.env.example`, `docs/API-PUBLICA.md`, `docs/API-CLIENTE.md`) está actualizada.
- **Tarea 2 (Turnstile):** `HttpTurnstileVerifier` sigue rechazando si falta `APP_URL` o si el token llega sin hostname. Un host del sitio solo vale si la acción no es nula y es `contacto` o `chat`. La comprobación final de la acción se conserva. El log no incluye ni el token ni el hostname recibido.
- **Tarea 3 (textos en la API):**
  - `PAGINAS` incluye `contacto`.
  - El seeder copia las 23 claves de la API, `formulario_contacto_api` y los 4 encabezados de las FAQ.
  - Las posiciones nuevas parten de `max('position')`, y el contador solo avanza cuando la fila se crea.
  - Los textos en es y en coinciden con el plan. Los dos ajustes a `ContenidoTest` son exactamente los pedidos.
- **Tarea 4 (regla del corte):** `CLAUDE.md` y `.ai/rules/sitio-publico.md` traen el texto literal del plan, y la frase vieja ya no aparece.

**Tests:** los cuatro archivos nuevos son idénticos a los del plan, sin aserciones cambiadas y sin funciones globales. Prueban comportamiento real:
- el preflight CORS de extremo a extremo con barra final;
- CORS con credenciales en el área de cliente;
- que los mensajes de arranque no filtren la clave enmascarada;
- un hostname parecido al del sitio, o vacío, se rechaza;
- las posiciones del seeder al volver a sembrar.

**Evidencia:** `verificacion.txt` trae exactamente lo que exige la sección r2.
- **Tests por tarea:** Tareas 1 a 4 dan 0 (53, 25, 11 y 2 tests en verde).
- **Final, Pint:** `pint --test` da 0.
- **Final, CI:** el `<CI>` literal corrió en la Tarea 3 y en la final, y dio 0 las dos veces, con la comprobación de que el `headRefOid` del PR es el HEAD local.
- **PHPStan:** no aparece aparte, pero lo cubre el CI. Lo comprobé en `.github/workflows/ci.yml:161-162`: el job «Pint + Pest» corre PHPStan nivel 8 sin baseline, y ese job salió en pass.
- **Escáneres:** red-team-fuzzer sin hallazgos. universal-pattern-detector da solo 4 hallazgos BAJO (métodos y archivos largos); ninguno es alto, así que no exigen corrección.

**Seguridad**
- **CORS:** sin comodines y sin reflejar el `Origin` del cliente.
- **Área de cliente:** un `http` público queda fuera de la lista con credenciales.
- **Credenciales:** las que se peguen por error en la variable nunca llegan a los mensajes.
- **Sin vectores:** no hay SSRF, IDOR ni inyección.
- **Secretos:** no hay ninguno en el código. La contraseña de Postgres en `ci.yml` ya existía, no es de este diff y pertenece a un contenedor desechable.

**Alcance:** solo cambia, además del código de las tareas, `.superpowers/minimax/astro-bloqueos-pr31/plan.md`. Es la enmienda del coordinador al régimen del 2-dic, documental. No se tocó `frontend-astro/` ni ninguna dependencia.

VEREDICTO: APROBADO
