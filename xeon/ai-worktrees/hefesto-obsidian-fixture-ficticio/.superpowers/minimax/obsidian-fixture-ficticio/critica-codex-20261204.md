# Crítica Codex (codex exec -s read-only), 4-dic — veredicto literal

1. El guardián solo recorre raíces parciales (`plan.md:112-120`), dejando fuera `bin/`, `config/`, `tools/`, `resources/` y `packages/*/resources`. Esto no coincide con el diagnóstico global del plan.  
   Corrección: escanear todos los archivos versionados, excluyendo únicamente dependencias/generated y las excepciones explícitas.

2. La lista blanca ignora archivos completos (`plan.md:101-109,151-179`). Un cambio posterior podría añadir cualquier contenido prohibido dentro de esos archivos y el test seguiría verde.  
   Corrección: permitir excepciones por `archivo:línea` y validar el literal esperado o un hash del fragmento autorizado.

3. El propio guardián demuestra un bypass: construye la palabra prohibida por concatenación (`plan.md:90-93`) y solo busca coincidencias contiguas (`plan.md:154-160`). Un constructor podría aplicar el mismo truco a un fixture y pasar también `git grep` (`plan.md:268`).  
   Corrección: prohibir explícitamente fragmentos/concatenaciones de la palabra o validar que los fixtures no la produzcan ni siquiera al evaluarse.

4. `AegisFactoryTest` no verifica el campo `nombre` (`tests/Generador/AegisFactoryTest.php:8-15`); el test pasa aunque se cambie o elimine el nombre ficticio.  
   Corrección: afirmar `manifiesto.nombre` contra el nombre ficticio, o retirar ese dato del caso si no forma parte del contrato probado.

5. La salida esperada “sin saltados” contradice tests existentes con `markTestSkipped` (`tests/Generador/ObsidianSyncEscritorTest.php:295-298,310-313,327-330,347-350`; también los tests de Avisos/Restos). Al ejecutar como root, el comando de `plan.md:266-267` fallará por `--fail-on-skipped`.  
   Corrección: hacer explícita la precondición de ejecución no-root o rediseñar esos casos para no depender de skips.

6. El control de alcance (`plan.md:271`) compara únicamente los commits `c4830398` y `HEAD`; no detecta cambios no committeados ni archivos no rastreados.  
   Corrección: comparar también el árbol de trabajo y el índice, y verificar `git status --short --untracked-files=all` con una allowlist de rutas.

7. La dependencia entre tareas no está verificada: Tarea 2 puede ejecutar el guardián desde un archivo no committeado y pasar, aunque la aceptación de Tarea 1 exige su commit (`plan.md:215-219,265-271`).  
   Corrección: comprobar que `tests/Generador/SinNombresDeOtraEntidadTest.php` existe en `HEAD` mediante `git show HEAD:<ruta>` antes de validar Tarea 2.

8. Las verificaciones usan `$S` sin definir (`plan.md:67,208-211,265-271`); solo se inicializa en el bloque final (`plan.md:285`). En una shell limpia, `bash $S/verificar.sh` falla.  
   Corrección: definir `S` antes de todas las tareas o usar la ruta absoluta.

9. La verificación final de secretos omite `--redact` (`plan.md:286`), mientras CI sí lo usa. Un hallazgo podría imprimir el valor detectado.  
   Corrección: añadir `--redact --config .gitleaks.toml`.

CRITICA: OBJECIONES
