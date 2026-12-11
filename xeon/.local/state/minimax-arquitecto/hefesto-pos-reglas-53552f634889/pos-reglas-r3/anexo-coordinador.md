# Anexo del coordinador para la ronda 2 (2-dic) — pendiente

La corrección de `Pagos.php` ya está en `aa739224`. Falta solo esto, pedido por el coordinador:

1. Agregar un test NUEVO (sin tocar los tests literales del plan) en `tests/Generador/Modulos/Pos/ReferenciaDePagoTest.php`
   que use `require_once __DIR__.'/Arranque.php';` como los demás y pruebe:
   - `Pagos::validar('tarjeta_externa', 1590, null, [['medio' => 'tarjeta_externa', 'monto' => 1590, 'referencia' => "AUT123\n"]])`
     lanza `ReglaDePosIncumplida` con el mensaje `Referencia inválida`;
   - lo mismo con un número de tarjeta de prueba que pasa Luhn seguido de `"\n"` (no debe aceptarse ni guardarse);
   - `'AUT-12 3'` sigue siendo válida y se guarda como `AUT123`.
2. Verde: `bash $S/verificar.sh pos-reglas-r3 2 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura pos-reglas-r3 -- ./vendor/bin/pest tests/Generador/Modulos/Pos/ReferenciaDePagoTest.php'`
   y repetir la verificación final 1 y 2 del plan (pest de la carpeta Pos y pint). Commit con `git commit --only`.
3. NO registres el rojo: lo reconstruye el arquitecto en un worktree del commit previo al arreglo.
