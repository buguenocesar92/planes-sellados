La revisión pide **un cambio**. Todo lo demás del plan está cumplido y la evidencia de `verificacion.txt` coincide con el diff.

**Lo que está bien:**
- **Ronda 1:** el ítem de la revisión anterior está corregido. La corrida en verde con `--display-incomplete` aparece ahora con `exit=0` (verificacion.txt:1057-1065).
- **Bloqueo de fila (`BloqueoAprobarTest.php`):**
  - El rojo es real (`rojo=1 exit=1`, verificacion.txt:570-603). Sin `lockForUpdate()`, falla por `consultas_previas_al_bloqueo` con las tres lecturas previas a `req_requerimientos`, `req_clarificaciones` y `req_trazas`. Después, `git diff --quiet HEAD -- presets/` da exit 0.
  - La limpieza cumple el plan: `$u`, `$r` y `$rolNuevo` nacen antes del `try`, `Role::findOrCreate` va dentro, y se borra el rol y se vacía la caché de permisos. La comprobación de que el rol no queda da `roles solicitante: 0` y exit 0 en la segunda corrida (la primera dio 1, por lo que había quedado de antes).
- **Gatekeeper (`GatekeeperHttpTest.php:125-157`):** usa la URL exacta, llama a `Http::preventStrayRequests()` y, en el caso 302, `assertSent` exige esa URL. Junto con `assertSentCount(1)`, prueba que no siguió la redirección a 169.254.169.254.
- **Contrato (`ContratoOpenApiTest.php`):** la comparación es recursiva y resuelve `$ref`. Entra a `comprobante` (vía `$ref` a `Comprobante`), a `trazas[0]` y a `clarificaciones[0]`, con todos los arreglos no vacíos. También comprueba los `required` no nulos. No se tocó ni el contrato ni `src/`.
- **Cableado del PDF:** la vista se captura con `View::composer` y `freezeTime()`. Los diez campos capturados coinciden con la respuesta JSON del comprobante.
- **Resto de verificaciones:** verde de los 4 archivos y del módulo entero, `php -l`, Pint, los dos escáneres y árbol limpio, todos con exit 0. Hay un solo commit, sin atribución a IA, y no hay cambios fuera de alcance ni problemas de seguridad.

**El cambio:**

1. `tests/Generador/Modulos/Requerimientos/Portal/PortalTransicionesTest.php:152`: la afirmación `->toContain('f')` no prueba nada.
   - **Por qué:** el plan pedía `f` porque la vista se renderizaba con `'firma' => 'f'`. MiniMax pasó a renderizarla con la firma real (`$json->json('firma')`, un HMAC hexadecimal), y la letra «f» aparece igual en el HTML aunque la vista no imprima la firma (por ejemplo en `font-family`). Si se borra `{{ $firma }}` de `comprobante-pdf.blade.php:42`, el test sigue en verde.
   - **Corrección exacta:** reemplazar `->toContain('k1')->toContain('f')` por `->toContain($json->json('kid'))->toContain($json->json('firma'))`. Después, volver a correr con `verificar.sh` el verde de los 4 archivos y el del módulo, y rehacer el commit único con el mismo mensaje.

VEREDICTO: CAMBIOS
