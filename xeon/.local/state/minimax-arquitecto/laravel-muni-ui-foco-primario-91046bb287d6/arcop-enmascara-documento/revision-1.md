**Revisión ronda 1 — `arcop-enmascara-documento`, Tareas 3 y 4 sobre `596c412`**

Sin ítems de CAMBIOS: la implementación cumple el plan sellado y la evidencia de `verificacion.txt` está completa y coincide con el diff. No ejecuté nada, y no pude abrir `aplicar-ronda2.py` ni los archivos de `aceptacion/` (el hook bloqueó el listado), así que los sha256 los tomo de la evidencia de MiniMax, contrastada con el contenido del diff.

**Contraste con el plan**
- **Alcance:** los archivos tocados desde `f9a15c7` son exactamente los del plan. `BuscadorDeVecinos`, `titularDocumento()`, `expediente()` y shared no se tocan. `PanelArcopTest.php` cambia solo en las líneas 143 y 156.
- **Commits:** `a2ae108` y `56dfce2` llevan los mensajes del plan, sin atribución a IA.
- **Evidencia:** están todos los comandos de las Tareas 3 y 4 y de la verificación final, cada uno con su `fin` y `exit=0`.
  - Rojo `28 failed, 24 passed`, por las causas previstas (clase y constantes inexistentes, documento completo en las opciones, 0 entradas en bitácora).
  - Verde `83 passed`; PHPStan `[OK] No errors`; Pint `passed`.
  - Suite completa `1662 passed (7925 assertions)`, sin fallos ni *skipped*; los dos escáneres salen 0.
- **Saneador** (`SolicitudResource.php:343-354`, `EtiquetaSaneada.php`): `buscarTitulares()` sanea cada opción con `encontrar($clave)`; las dos etiquetas pasan el nombre por `texto()`; `avisarNegativa()` y `rechazar()` sanean el cuerpo. Recorrí la regex a mano contra el dataset (RUN con y sin puntos o guion, teléfono de diez dígitos) y da lo esperado.
- **Tope** (`CreateSolicitud.php:85-107`): `tooManyAttempts` va antes del verificador, `hit` solo en el fallo, `clear` en el acierto, dos llaves con el sistema como prefijo y aviso fijo. La bitácora guarda `['metodo' => …]` o `[]`, nunca lo tipeado.
- **Tests:** prueban comportamiento real. Usan la misma llamada del navegador (`getSearchResultsForJs`) con el fixture descuidado sin tocar, y cubren tope por titular y por funcionaria, aviso idéntico, ventana, limpieza por acierto y que el intento bloqueado no llega al verificador.
- **Seguridad:** sin inyección, SSRF, IDOR nuevo ni secretos. Las llaves del limitador se arman con el id autenticado y la clave del modelo, no con entrada libre.

**Observaciones no bloqueantes (vienen de los artefactos sellados del arquitecto, no de MiniMax; van para un plan posterior)**
1. `CreateSolicitud.php:148-162`: el docblock de `rechazar()` quedó huérfano encima del de `llavesDeIntentos()`, porque `aplicar-ronda2.py` insertó los métodos entre el docblock y su función. Además dice que el cuerpo va «TAL CUAL», y ahora se sanea. Corrección: moverlo sobre `rechazar()` (línea 214) y actualizar esa frase.
2. `EtiquetaSaneada.php:35`: el lookbehind `(?<![\p{N}.])` deja pasar entero un RUN pegado a un punto (`C.I.12.345.678-5`, `RUT.12345678-5`). Tampoco reconoce separadores de miles con espacio (`12 345 678-5`). La pasada 1 lo cubre solo si la etiqueta escribe el documento igual que `titularDocumento()`. El CHANGELOG declara como límite solo el documento extranjero; conviene ampliar la regex o el límite declarado, con un caso en el dataset.
3. `SolicitudResource.php:1109`: el saneo de `avisarNegativa()` no tiene test, aunque el criterio de aceptación nombra los avisos de acción. Falta un caso con un mensaje que traiga un RUN.
4. `CreateSolicitud.php:91` y `:211` con `:231`: si un adoptante activa `databaseTransactions()`, el `rollBackDatabaseTransaction()` de `rechazar()` podría deshacer las entradas `verificacion_bloqueada` y `verificacion_fallida` recién escritas. El contador vive en caché y no se afecta. Hoy no aplica, pero conviene un test o una nota.
5. Riesgos de diseño aceptados por el plan, para que la otra casa los vea al confirmar (zona sensible):
   - el chequeo y el `hit` no son atómicos, así que peticiones paralelas pueden pasar el tope por poco;
   - un acierto con cualquier titular limpia la llave del funcionario, y entonces solo queda el tope por titular;
   - cualquier funcionario puede bloquear a un titular durante 15 minutos.

VEREDICTO: APROBADO
