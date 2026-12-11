# Plan: que el test de integración de queue-prefork diga por qué cae a stock y no filtre el jitconfig

## Diagnóstico
- En el CI del Xeon (job 140950124602, PR #374, HEAD b0495460) el paso «Pest (integración de queue-prefork, sin paralelo)» falla en `tests/Feature/QueuePrefork/HorizonPreforkProcesaJobsTest.php:234`: el worker no desciende de `[hp-template:`; Horizon corrió en modo clásico. En local (harness ZTS 8.5.12 y PHP 8.4 NTS) el mismo test pasa con `--environment=prefork-prueba`.
- El motivo se pierde: queue-prefork lo escribe en stderr de Horizon («[queue-prefork] the Horizon master runs as before: …», `vendor/tevkert/queue-prefork/src/Server/Template.php:248-260`; «queue-prefork: stock mode (…)», `vendor/tevkert/queue-prefork/src/Master.php:136`) y el mensaje de la aserción de la línea ~235 no imprime `$horizon->getOutput()`/`getErrorOutput()`.
- Riesgo de seguridad: ese mismo mensaje vuelca `implode(' <- ', $resultado['ancestros'])` completo, y la cadena llega hasta el proceso del runner con su `--jitconfig` (credencial del runner en base64) al log del job.
- La comprobación del template (línea ~204) es débil: pasa con que un hijo haya tenido un rato el título `hp-template`, aunque después caiga a stock.

## Patrones de diseño (Refactoring Guru)
No amerita patrón: son mensajes y una aserción en un test.

## Tarea 1 — mensaje con el motivo y sin la cadena completa
En el mensaje de la aserción de la línea ~234-236, reemplazar `implode(' <- ', $resultado['ancestros'])` por `implode(' <- ', array_slice($resultado['ancestros'], 0, 4))` y concatenar `"\nSTDOUT de Horizon:\n".$horizon->getOutput()."\nSTDERR de Horizon:\n".$horizon->getErrorOutput()`.
Buscar en el archivo cualquier otro mensaje que imprima `ancestros` completo y recortarlo igual.
Verificación: `~/bin/carga-segura seg-r9-motivo -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seguridad-graneros-queue-prefork tests/Feature/QueuePrefork` → verde.

## Tarea 2 — fallar en cuanto queue-prefork caiga a stock, con el motivo
Justo después de encontrar el template (antes de despachar los jobs, línea ~185), agregar:
```php
    $salida = $horizon->getErrorOutput().$horizon->getOutput();
    expect($salida)->not->toContain('runs as before', "queue-prefork cayó a stock:\n".$salida)
        ->and($salida)->not->toContain('stock mode', "queue-prefork cayó a stock:\n".$salida);
```
Agregar un test unitario `tests/Unit/QueuePreforkMensajeSinJitconfigTest.php` que lea el archivo del test de integración como texto y fije: (a) no existe `implode(' <- ', $resultado['ancestros'])` sin `array_slice`; (b) el archivo contiene `getErrorOutput()` dentro del mensaje de la aserción de ancestros; (c) contiene las dos cadenas `runs as before` y `stock mode`.
Verificación: la de la Tarea 1 más `tests/Unit/QueuePreforkMensajeSinJitconfigTest.php`.

Commits por tarea con `git commit --only -- <rutas>`, mensajes en español con prefijo `test:`. Al final `./vendor/bin/pint` sobre los PHP tocados. Sin push.

## Fuera de alcance
vendor, config, ci.yml, cualquier otro archivo.

PLAN_LISTO
