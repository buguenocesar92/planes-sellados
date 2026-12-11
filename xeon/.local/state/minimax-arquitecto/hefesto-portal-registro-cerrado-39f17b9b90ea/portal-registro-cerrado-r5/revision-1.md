La revisión se aprueba: lo construido coincide con el plan y la evidencia de `verificacion.txt` concuerda con el diff y los tests.

**Lo que comprobé**
- **Alcance:** el commit `dadb0c1` toca exactamente las 7 rutas que pide el plan (19 líneas añadidas y 16 quitadas), con el mensaje del plan y sin atribución a IA. El árbol queda limpio (`status.txt`: 0 archivos sin rastrear) y no hay cambios fuera de alcance.
- **Corrección:**
  - La clave `registro_abierto` pasa de `config/legal.php` a `config/portal.php:93`, leída con `filter_var(..., FILTER_VALIDATE_BOOL)` y `false` por omisión.
  - `config/legal.php` ya no contiene `env(`, así que se cumple la guarda de `tests/Feature/App/AltaTest.php:254-259`.
  - El middleware (`app/Http/Middleware/RegistroPublicoHabilitado.php:34`) mantiene el orden: primero los textos legales, que cierran por datos, y después la configuración, que solo cierra. La variable no puede abrir el registro si los textos no están aprobados.
  - `.env.example` ahora apunta a `config/portal.php`. El E2E local (`e2e/bin/levantar-e2e`) y la CI (`ci.yml`) abren el registro solo en sus entornos efímeros.
- **Tests:** `RegistroCerradoPorConfiguracionTest` sigue probando el comportamiento real:
  - por omisión queda cerrado, y «no» no lo abre;
  - cerrado con textos aprobados da 503 y no se crea cuenta;
  - abierto con textos aprobados permite registrarse;
  - sin textos aprobados la variable no abre nada;
  - `.env.example` deja la variable en `false`.

  Solo cambió el nombre de la clave; la lógica del test es la misma.
- **Verificaciones:** todas salieron con código 0. Los conteos cuadran con lo que pide el plan: 6, 24, 17, 16 y 4 en verde, 1 en la guarda de AltaTest, y en AltaTest completo 4 fallos y 18 en verde. Los 4 fallos son del registro Postgres, que no existe en el carril local, y fallaban igual antes del cambio. Los greps, `chk.sh` y Pint pasan, y ambos escáneres dan 0 hallazgos. El árbol queda limpio.
- **Seguridad:** no hay secretos en el código (el HMAC de `levantar-e2e` es el valor de prueba que ya existía), ni inyección, IDOR o SSRF nuevos.

**Una diferencia menor, que no bloquea:** en la verificación completa de AltaTest, MiniMax añadió `| tail -8` a la salida que se imprime. Por eso la evidencia no muestra qué 4 tests fallaron. Las condiciones de aceptación siguen corriendo sobre la salida completa (`4 failed.*18 passed`, al menos 3 mensajes «No pudimos leer los planes» y `alta.planes.0.codigo`), así que la comprobación es la misma. Si se quiere la evidencia completa, la próxima vez hay que correr el comando literal del plan.

Antes de cualquier merge que despliegue, siguen pendientes los pasos que el plan deja al arquitecto: registrar con `ci-github.sh` la CI del PR #62 (PHPStan, suite completa y E2E) y contar cuántas cuentas de cliente hay en producción para la decisión de César sobre el alta y `maquetas.cotizar`.

VEREDICTO: APROBADO
