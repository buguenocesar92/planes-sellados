cuenta=cbuguenom3lla (Copilot cuenta 3, gh-copilot3) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T17:50:45-03:00 contexto: git archive HEAD 3f9835da + .superpowers/minimax/dte-redactor-datos-personales/plan.md
---
- **FONDO — Las pruebas no aseguran el cableado en `spike.php`.** El bloque propuesto prueba `datosDeLasFases()` y `Redactor` por separado, pero no comprueba que `DteSpike::run()` pase esos datos tanto al constructor como a `buscarRemanentes()` (`spike.php:53,72`). La afirmación de que la firma obliga a incluir la fase B no se sostiene: el parámetro del constructor es opcional y nada obliga al flujo a llamar al método auxiliar. Una omisión en cualquiera de esos puntos podría dejar datos sin redactar sin que las pruebas verdes lo detecten.

- **FONDO — El umbral de tres caracteres deja valores del emisor fuera del control.** El contrato y el test propuesto descartan, por ejemplo, `"ab"`; por tanto, un valor personal breve podría quedar en la fixture y también pasar el detector de remanentes. Esto contradice la intención amplia de que los valores de texto del emisor no se publiquen. Si el umbral se mantiene, el alcance excluido debe quedar aceptado explícitamente como riesgo de privacidad, no presentado como cobertura completa.

- **FONDO — El detector continúa si no puede leer un archivo.** `Redactor.php:164-168` hace `continue` cuando `file_get_contents()` falla; por tanto, puede terminar devolviendo `null` sin inspeccionar todo el directorio. El plan añade más patrones de búsqueda, pero no cierra este caso, aunque describe la barrera como «falla cerrada». Falta definir y probar que un error de lectura impide publicar.

- **FONDO — No se cubren todas las representaciones XML válidas.** El plan genera la variante de `htmlspecialchars()`, pero no referencias numéricas XML como `&#xE9;` / `&#233;`. Si una respuesta incluye el dato del emisor en esa forma, la sustitución y la búsqueda literal de remanentes no lo reconocerían. No hay prueba para esa representación; queda un posible escape de datos en el artefacto.

CRITICA: OBJECIONES
--- rc=0
stderr: Warning: Skipped workspace MCP servers (.mcp.json) because the folder "/tmp/cp2.OzY6ec" is not trusted. To load them without approving all tools, add the folder to "trustedFolders" in /home/cesar/.copilot/config.json. COPILOT_ALLOW_ALL=true also trusts it, but approves all tools.
