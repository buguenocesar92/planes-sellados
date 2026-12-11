# import-cli-e2e — revisión Codex (otra casa), 2026-12-04 11:10

codex
La mayor parte del plan está implementada, pero quedan tres defectos medios vigentes en HEAD:

1. `data-py/src/hefesto_data/importer/overlay.py:116-146` — `--llm` envía también valores de enums, FKs y metadatos, aunque la ayuda promete enviar solo nombres y tipos. Un enum como diagnósticos, estados sensibles o categorías personales llega a Anthropic. El test `test_importer_overlay.py:215-223` incluso fija que los enums se envían. **Media.** Reducir `llm_view()` a una allowlist estricta de nombres y tipos y probar que valores sensibles no salen.

2. `generador/Consola/ComandoModule.php:294-318` — `module add` no es transaccional. Si falla una escritura posterior, un parche de ancla o `Meta::agregarModulo`, ya dejó archivos copiados; además `ParchearPorAncla::aplicar()` no comprueba el resultado de `file_put_contents()` (`generador/Operaciones/ParchearPorAncla.php:44`). Por ejemplo, con `bootstrap/app.php` no escribible, el comando puede fallar después de copiar el módulo y dejar una instalación parcial. Las pruebas de `ModuleAddTest.php:127-167` solo cubren fallos previos a escribir. **Media.** Preparar cambios en staging y hacer rollback completo ante cualquier error; comprobar todas las escrituras.

3. `generador/Importador/VerificadorDeModulo.php:162-164` y `generador/Importador/Compilador.php:181-203` — `module verify` solo comprueba que `arcop` sea superficialmente un objeto y excluye `manifest.json` de la comparación determinista. Se puede cambiar el ARCOP del manifiesto, incluso a `[]`, sin modificar hashes ni archivos emitidos, y el módulo sigue verificando. Esto permite falsear metadatos ARCOP relevantes para Ley 21.719. **Media.** Validar completamente el esquema anidado y comparar `arcop`/`requires_presets` con el manifiesto derivado del IR; agregar prueba de manipulación del manifiesto.

Los defectos siguen presentes en HEAD; los commits posteriores revisados no los corrigieron.

REVISION: CAMBIOS
