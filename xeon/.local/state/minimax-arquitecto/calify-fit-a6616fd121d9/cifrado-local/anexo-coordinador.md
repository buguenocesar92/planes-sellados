# Anexo del coordinador (ronda 2: solo compuertas mecánicas)
Las tareas 1-3 están commiteadas (22fc432). La revisión 1 rechazó solo por evidencia:
1. Registra la verificación de la Tarea 3 con `verificar.sh cifrado-local 3 '<cmd>'` (tarea=3, no final): astro check + tsc, vitest y el script de navegador.
2. El script de navegador vive en /tmp: muévelo al repo como `scripts/verificar-navegador-cifrado.mjs` (commitéalo) y vuelve a correr EL MISMO comando que quedó en rojo contra el puerto 4399, esta vez con un preview levantado en 4399 (`npx -y node@24 ./node_modules/.bin/astro preview --port 4399`); antes detén el preview viejo del puerto 4321 si sigue vivo (pid 3181916, verifica que sea `astro preview` de este repo antes de matarlo). Registra con verificar.sh tarea=final y también tarea=3. NUNCA edites ni borres entradas previas de verificacion.txt.
3. `.gitignore` (línea `.playwright-mcp/`): commitéalo aparte (`chore: ignora artefactos de Playwright MCP`).
4. `docs/HANDOFF-MAESTRO-ECOSISTEMA.md` trae cambios de otra sesión del 29-oct (placeholders de secretos + sección 8): NO los edites; commitéalos tal cual en un commit propio `docs(handoff): incorpora cambios pendientes del handoff maestro (sesión anterior)`.
Commits con `git commit --only -- <rutas>`, sin Co-Authored-By.
