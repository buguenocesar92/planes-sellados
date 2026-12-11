cuenta=cbuguenom3lla (Copilot cuenta 2, gh-student2) modelo=auto casa=GPT/Copilot
fecha: 2026-12-06T17:59:59-03:00 contexto: git archive HEAD 0b4644e4 + .superpowers/minimax/i141-fix-credenciales-r2/plan.md
---
## DE FONDO

- **El plan no garantiza que las contraseñas se hasheen y no se cifren de forma reversible.** Solo usa `hashed` para campos concretos en tablas `users`/`usuarios`; el resto cae en `encrypted`. Por ejemplo, `accounts.password` o `usuarios.clave_secreta` queda cifrado con `APP_KEY`, posibilidad que el mismo plan reconoce como fuera de alcance. Esto deja abierto el riesgo que la pregunta pide evitar. **plan.md:1695-1698, 1719-1720, 1998-2000.**

- **Un IR que marque `password` como `public` esquiva el etiquetador y conserva la fuga original.** La validación y los emisores confían en la clasificación: sin detección por nombre en PHP, ese campo puede publicarse en FastAPI/Filament y quedar sin cifrar en Eloquent. El plan excluye expresamente este caso; debe limitar el alcance con claridad o cerrar la vía. **plan.md:1989-1992; `ValidadorIr.php:454-489`, `ReglasUi.php:62`, `FastApiModuleEmitter.php:257-263`, `ModeloEloquentEmitter.php:98,285`.**

- **La forma estricta de `credential` no exige `arcop_erasable: purge`, aunque el plan afirma que el validador exige toda esa forma.** Las reglas propuestas fijan almacenamiento, hash, exportación, nulabilidad, `default` y `length`, pero no la retención; se aceptan `retain_legal` o `anonymize`. No hay prueba negativa que detecte esa relajación. **plan.md:208, 405-415, 465-489; tests en `plan.md:334-367`.**

## DE FORMA

- **La aceptación atribuye casos Python a `CredencialesIrTest`, que es una prueba PHP;** las comprobaciones Python se ejecutan en otros tests. **plan.md:620-622.**
- **El test de migración se describe como si verificara cifrado, pero solo comprueba la columna `text nullable` y que no exista `_hash`;** el cifrado sí se verifica después, en la prueba de Eloquent. **plan.md:1318-1323, 1737-1746.**

El diagnóstico y las referencias principales son correctos. Los comandos del plan parecen literales y coherentes; los wrappers y escáneres externos dependen del entorno indicado, así que no los puedo confirmar desde el repo.

CRITICA: OBJECIONES
--- rc=0
stderr: Warning: Skipped workspace MCP servers (.mcp.json) because the folder "/tmp/cp2.HFDIdo" is not trusted. To load them without approving all tools, add the folder to "trustedFolders" in /home/cesar/.copilot/config.json. COPILOT_ALLOW_ALL=true also trusts it, but approves all tools.
