cuenta=cbuguenom3lla (Copilot cuenta 2, gh-student2) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T18:14:52-03:00 contexto: git archive HEAD 6ea5f7e + .superpowers/minimax/foto-ia-api/plan.md
---
1. [FONDO] `.superpowers/minimax/foto-ia-api/plan.md:403,985` reconoce que una evicción o `cache:clear` reinicia el contador mensual, pero aun así elige esa caché para un presupuesto que debe cortar el gasto hasta el mes siguiente (`docs/superpowers/specs/2026-12-06-calorias-por-foto-ia-design.md:61`). Un reinicio permite volver a enviar fotos y superar el límite. **Corrección:** contar en almacenamiento durable con reserva atómica, o garantizar y verificar que el contador no pueda borrarse ni evictarse; probar el reinicio/evicción.

2. [FONDO] `.superpowers/minimax/foto-ia-api/plan.md:17,980` deja fuera el límite previo al gateway, aunque `app/Http/Middleware/ExigirPuertaDelGateway.php:102,111` lee el cuerpo antes de middleware de ruta y `docker/php-seguridad.ini:20` permite hasta 24 MB. Por tanto, el límite de 1,5 MB y la compuerta de plan no evitan que una cuenta sin plan haga bufferizar un cuerpo grande; además contradice el requisito de validar el tamaño antes de leerlo (`docs/superpowers/specs/2026-12-06-calorias-por-foto-ia-design.md:57,62`). **Corrección:** aplicar el tope de 1,5 MB antes de que el gateway lea o reenvíe el cuerpo, conservando la verificación de bytes en el controlador.

3. [FONDO] `.superpowers/minimax/foto-ia-api/plan.md:402` activa con solo encontrar tres subcadenas; no exige que el consentimiento diga que Calify no guarda la foto, requisito de `docs/superpowers/specs/2026-12-06-calorias-por-foto-ia-design.md:44`. Además, texto que niegue el envío aún podría contener proveedor, país y «retención cero» y pasar `mb_stripos`. Los negativos de `plan.md:307-310` solo prueban que falten esos términos. **Corrección:** verificar también la declaración de no almacenamiento y agregar casos negativos con declaraciones explícitamente contradictorias.

4. [FONDO] `.superpowers/minimax/foto-ia-api/plan.md:831-853` comprueba discos, temporales y logs, pero no persistencia en base de datos o caché. Una implementación que guarde la foto allí superaría la prueba y violaría «la foto no se guarda». **Corrección:** comprobar que la petición no persiste los bytes ni una representación de la foto en la base de datos o caché.

5. [FONDO] `.superpowers/minimax/foto-ia-api/plan.md:646-656` no incluye un caso con `proteinG > 500`, aunque el contrato lo limita en `plan.md:928`. Una validación que omita ese tope pasaría las pruebas. **Corrección:** añadir un caso con `proteinG` por encima de 500 que espere `502 meal_ai_unavailable`.

CRITICA: OBJECIONES
--- rc=0
stderr: Warning: Skipped workspace MCP servers (.mcp.json) because the folder "/tmp/cp2.FuLh3L" is not trusted. To load them without approving all tools, add the folder to "trustedFolders" in /home/cesar/.copilot/config.json. COPILOT_ALLOW_ALL=true also trusts it, but approves all tools.
