**Revisión ronda 1 — `filament-5-12-2-seguridad`**

Hay un cambio pendiente: la subida deja en rojo tres tests de seguridad del segundo factor, y nadie lo vio porque la suite no corrió en local.

Lo que sí cumple el plan, contrastado contra el diff de `composer.json`/`composer.lock`:

- **Alcance:** `composer.json` solo cambia `filament/filament` a `^5.12.2`; el commit toca además el lock y 25 assets de `public/{css,js}/filament/**` que regenera `filament:upgrade`.
- **Versiones:** todos los `filament/*` quedan en v5.12.2 y ningún `symfony/*` queda en 8.2. No hay versiones mayores; Livewire queda en 4.4.10.
- **Avisos:** mailer y routing quedan en 8.1.12, http-kernel y html-sanitizer en 8.1.13 y `league/csv` en 9.30.0. Coincide con el `composer audit` final en 0 de `verificacion.txt`.
- **Lista de paquetes de `reporte.md`:** coincide con el diff del lock.
- **Resto de verificaciones:** el rojo inicial, `composer validate`, PHPStan, Pint, `sin-symfony-8.2`, los escáneres, `sin-atribucion` y `git status` están con salida 0.
- **Commit:** el mensaje es el que pide el plan, sin atribución.
- **Suite:** la sustitución por `arranca` está autorizada por el plan y el bloque rojo figura como retirado por el arquitecto.

No pude filtrar el diff de los assets minificados (no cabe en lectura y no tengo grep); me apoyo en el `--stat` de `log.txt` para esa parte.

## Cambios

1. **`tests/Feature/MfaProtegeAccionesTest.php:137-141`** — el helper `actualizacionLivewireDesde()` reetiqueta `memo.path` pero deja el `memo.route` del snapshot original.
   - **Qué falla:** Livewire 4.4.10 aborta con 404 cuando `memo.route` no es idéntico al contexto de la ruta que resuelve `memo.path` (`vendor/livewire/livewire/src/Mechanisms/PersistentMiddleware/PersistentMiddleware.php:195`). El snapshot viene de `livewire(VerificarMfa::class)`, así que su `memo.route` no es el de `/admin/usuarios` ni el de `/verificar-mfa`.
   - **Consecuencia:** los tests de las líneas 180, 189 y 201 recibirán 404 en vez de la redirección a `mfa.verify` o el 200. Lo deduzco del código; no se ejecutó. `reporte.md` lo deja como «deuda», pero es el candado que prueba que el segundo factor cubre las acciones del panel, y el plan ya autoriza este arreglo.
   - **Corrección exacta:** guardar la ruta que ya se resuelve en la línea 128 y fijar el contexto antes de firmar:
     ```php
     $ruta = app('router')->getRoutes()->match(Request::create($path, 'GET'));
     ```
     dentro del `try`, y después de `$snapshot['memo']['method'] = 'GET';`:
     ```php
     $snapshot['memo']['route'] = ['uri' => $ruta->uri(), 'domain' => $ruta->getDomain()];
     ```
     Las claves van en ese orden (`uri`, luego `domain`) porque la comparación es estricta. No se toca nada más del archivo ni ninguna aserción.
   - **Verificación y cierre:**
     - Repetir Pint y PHPStan con los mismos comandos de la tarea 1.
     - Registrar con tarea 2 `~/bin/carga-segura cal-f5122-pest -- tools/dev/test-aislado.sh f5122 tests/Feature/MfaProtegeAccionesTest.php` si el stack está levantado. Si no lo está, no levantarlo y anotarlo en `reporte.md` como pendiente del CI.
     - Commit con `git commit --only -- tests/Feature/MfaProtegeAccionesTest.php`, mensaje en español y sin atribución.
     - Enumerar el arreglo en `reporte.md` y quitarlo de «Deuda».

2. **`.superpowers/minimax/filament-5-12-2-seguridad/reporte.md:98-99`** — dice que `universal-pattern-detector` «solo marca hallazgos BAJO».
   - **Qué falla:** `verificacion.txt:763` registra «0 ALTO, 22 MEDIO, 34 BAJO» (los MEDIO son `js-innerhtml-variable` de semgrep) y 6 archivos sin analizar por timeout o parseo parcial.
   - **Corrección:** poner las cifras reales, indicar que los MEDIO están en JS minificado de Filament publicado por `filament:upgrade` (código de terceros, no editable) y mencionar los 6 archivos no analizados. La salida 0 del comando es válida; lo incorrecto es el resumen.

VEREDICTO: CAMBIOS
