# Anexo del arquitecto: fallo del CI tras la ronda 3 (PR #183, run del HEAD d82ba280)

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

Los ítems de revision-3.md YA están resueltos en 318ac2ae, 0e08d320, f1193d8d y 82614c42: no los rehagas.
Este anexo trata SOLO el fallo del CI «Pint + Pest». Dos tests nuevos de la ronda 3 fallan:

```
Tests\Feature\Shipping\ShippingServiceTest > it corta la lectura de una etiqueta enorme en cuanto pasa el máximo
Tests\Feature\Shipping\ShippingServiceTest > it descarta sin leer una etiqueta cuyo Content-Length declarado pasa el máximo
Error: Call to undefined method GuzzleHttp\Psr7\Response::then()
  vendor/laravel/framework/src/Illuminate/Http/Client/PendingRequest.php:1798
  app/Shipping/Jobs/DownloadShipmentLabel.php:88
  tests/Feature/Shipping/ShippingServiceTest.php:327
```

## Causa
`Http::fake([... => new PsrResponse(...)])` (tests/Feature/Shipping/ShippingServiceTest.php, en los dos `it` de las
líneas 312 y 334) entrega una respuesta PSR-7 cruda. El cliente HTTP de Laravel espera una promesa: `Http::response()`
devuelve `GuzzleHttp\Promise\Create::promiseFor(new Psr7Response(...))`.

## Corrección (solo en el test; el código de app/ no cambia)
- En esos dos `it`, envolver la respuesta: `Create::promiseFor(new PsrResponse(...))`, con
  `use GuzzleHttp\Promise\Create;` al inicio del archivo. Se conservan el stream generador, los contadores `$leidos`
  y TODAS las expectativas tal cual (mismo máximo, mismo `toBeLessThanOrEqual(16)`, mismo `toBe(0)`).
- Revisa si algún otro `Http::fake` del mismo archivo o de `tests/Feature/Shipping` entrega un `PsrResponse` crudo;
  si hay alguno, aplica la misma corrección.
- Prohibido debilitar el test: no se cambian las expectativas, no se usa `skip`, no se quita `'stream' => true` de
  `DownloadShipmentLabel`.

## Verificación
- El constructor corre `php -l tests/Feature/Shipping/ShippingServiceTest.php` (registrado con verificar.sh tarea 1) y
  `./vendor/bin/pint --test tests/Feature/Shipping/ShippingServiceTest.php` (tarea final), más los dos escáneres de
  la tarea final.
- Los tests con base de datos los verifica el CI del PR #183 (los corre el ARQUITECTO, no el constructor).
- Commit: `git -c core.fsmonitor=false commit --only -m '<mensaje en español>' -- tests/Feature/Shipping/ShippingServiceTest.php`.

## Prohibiciones (dev-8a), obligatorias
- Prohibido docker o cualquier cosa que lo use (incluido `pest.sh`), inspeccionar contenedores o procesos ajenos, leer
  el entorno o credenciales de otros.
- Prohibido editar verificacion.txt, el plan, revision-*.md, `~/.local/state/` o `~/.claude/skills/`.
- Prohibido subir `CARGA_MAX_*`, usar nice/ionice o saltarse carga-segura.
- No tocar `routes/api.php` (mfa se queda en el webhook), `ApiExigeSegundoFactorTest` ni `PoliciesCubrenTodoTest`.
- Sin push, sin PR, sin cambiar de rama, sin git stash.
