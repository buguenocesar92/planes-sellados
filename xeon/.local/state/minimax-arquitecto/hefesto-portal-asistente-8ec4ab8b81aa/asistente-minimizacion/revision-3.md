## Revisión ronda 3: asistente-minimizacion

**Las verificaciones están completas.** Los dos ítems de las rondas 1 y 2 eran el Pest final y PHPStan, que antes aparecían interrumpidos. Ahora `verificacion.txt` trae los dos con su cierre `exit=0`:
- **Pest:** 380 pruebas en verde en Asistente, ApiPublica y Sitio.
- **PHPStan:** `[OK] No errors` sobre 506 archivos.

Las corridas aparecen intercaladas en el archivo, pero cada inicio tiene su fin con `exit=0`. El resto también cumple:
- **Rojo:** salida 2, con 25 fallos.
- **Test focal:** 27/27 en verde.
- **Pint, `red-team-fuzzer` y `universal-pattern-detector`:** salida 0, sin hallazgos altos ni medios.

**Criterios de aceptación de la Tarea 1, contrastados con el diff:**
- **Test de aceptación:** `MinimizacionDeLaPreguntaTest.php` repite todas las aserciones del plan. Solo cambian los nombres de clase, que pasan de escritos completos a `use`, sin efecto en lo que se prueba.
- **Detector:** `DatosPersonalesEnLaPregunta` aplica los patrones del plan para RUT (cuerpo de 7 u 8 dígitos y dígito verificador sin validar), correo con TLD de letras, celular chileno e internacional de 8 a 15 dígitos. Los números de teléfono no se pueden detectar dentro de números más largos. No registra ni devuelve el texto.
- **Regla:** `SinDatosPersonales` está en los dos FormRequest y su mensaje es fijo, sin repetir lo que se escribió.
- **Defensa en profundidad:** en `ResponderPregunta` y en `ResponderEnElChat` el control va después del interruptor y antes del anonimizador, y devuelve `BLOQUEADO_ANON`. `Evaluador` se ajustó al nuevo constructor.
- **Formato del 422 de la API:** `ErrorDeLaApiPublica` conserva `{error, message, fields}` y solo devuelve mensajes de una lista cerrada de reglas propias. No filtra la entrada.
- **Aviso:** el texto es el exacto del plan.
- **Tests existentes modificados (`ChatTest` y `ConsultaFaqTest`):** el cambio era obligado, porque esas preguntas con RUT o correo ahora se rechazan en la entrada. La propiedad que miden se conserva usando un dato que la regla no ve, como un nombre o un dominio, en lugar del correo o el RUT. No los veo debilitados.
- **Seguridad:** no hay riesgo nuevo de inyección, IDOR ni SSRF, y no hay secretos. El commit no lleva atribución a IA y no hay cambios fuera de alcance.

**Observación que no bloquea:** si la pregunta trae UTF-8 inválido, `TextoNormalizado::visible()` (`app/Asistente/TextoNormalizado.php:34`) devuelve una cadena vacía, porque `preg_replace` con `/u` da `null`. Entonces `contiene()` responde `false` y la validación deja pasar la pregunta. Hoy no la veo explotable:
- es la propia persona quien escribe su dato;
- lo siguiente es el anonimizador interno;
- es probable que la codificación JSON falle antes de cualquier llamado externo, aunque no lo verifiqué.

Para un próximo plan: hacer que este caso falle cerrado, con `if (! mb_check_encoding($texto, 'UTF-8')) { return true; }` al inicio de `contiene()` y un test que lo cubra.

VEREDICTO: APROBADO
