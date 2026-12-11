# Plan: la pantalla del segundo factor vuelve a enlazar el manifiesto de la sala (slug mfa-manifiesto)

Rama `bugfix/minimax-cve-2026-10-27` (PR #254), worktree `/home/cesar/Dev/muni/seguridad-graneros-mfa`, HEAD 0b6e25ab.

## Diagnóstico

Al adoptar `laravel-muni-mfa`, la pantalla del segundo factor dejó el layout del panel y pasó al envoltorio del
paquete (`vendor/muni-graneros/laravel-muni-mfa/resources/views/layout.blade.php`), que no trae el manifiesto de la
PWA de la sala. Ese manifiesto tiene scope «/» a propósito (ver `App\Http\Controllers\Consola\PwaDeLaSalaController`):
sin él, cuando vence la sesión de un operador que usa la sala instalada, el navegador saca la barra de direcciones y
la pantalla del segundo factor queda fuera de la app. Es una regresión de producto.

El commit 5305ddeb publicó el layout del paquete con el manifiesto, y el plan `mfa-pr254-ci` lo sacó por estar fuera
de su alcance (0b6e25ab). Desde entonces `tests/Feature/Consola/ManifiestoDeLaSalaEnlazadoTest.php` («el segundo
factor también lo enlaza») queda en rojo, y lo dice la propia revisión aprobada (`mfa-pr254-ci/revision-3.md`). Este
plan es el lugar que le corresponde a ese cambio.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es publicar una vista del paquete, que es el punto de extensión que él mismo ofrece (`vendor:publish --tag=muni-mfa-views`).

## Tarea 1: volver a publicar el layout del paquete con el manifiesto

Archivo: `resources/views/vendor/muni-mfa/layout.blade.php`, el único.
Contrato:
- Restaurar el contenido de 5305ddeb con `git revert 0b6e25ab` o con `git show 5305ddeb:resources/views/vendor/muni-mfa/layout.blade.php`.
- Después compararlo con `vendor/muni-graneros/laravel-muni-mfa/resources/views/layout.blade.php` instalado: la copia
  publicada difiere del paquete **solo** en la cabeza (manifiesto, ícono de iOS, `theme-color` y el comentario de
  cabecera que explica por qué). Si el paquete cambió en la versión instalada, rehacer la copia sobre la versión
  instalada.
- No publicar ni tocar `verificar-mfa.blade.php`.
- El nonce de CSP del `<head>` se conserva tal como en el paquete.

Test de aceptación, que ya existe y hoy está en rojo: `tests/Feature/Consola/ManifiestoDeLaSalaEnlazadoTest.php`. Más
uno nuevo en el mismo archivo, «el layout publicado sólo agrega la cabeza»: normaliza espacios en ambos archivos,
quita del publicado el bloque de comentario inicial y las líneas del manifiesto, el ícono y el `theme-color`, y
exige que el resto sea idéntico al layout del paquete instalado. Así, si el paquete se actualiza, el test avisa que la
copia quedó atrás.
Verificación:
```bash
bash $S/verificar.sh mfa-manifiesto 1 --rojo './vendor/bin/pest tests/Feature/Consola/ManifiestoDeLaSalaEnlazadoTest.php'
bash $S/verificar.sh mfa-manifiesto 1 './vendor/bin/pest tests/Feature/Consola/ManifiestoDeLaSalaEnlazadoTest.php'
```

## Tarea final

```bash
bash $S/verificar.sh mfa-manifiesto final 'php -d memory_limit=1G ./vendor/bin/pest --parallel --processes=8'
bash $S/verificar.sh mfa-manifiesto final './vendor/bin/pint --test'
bash $S/verificar.sh mfa-manifiesto final './vendor/bin/phpstan analyse --memory-limit=2G'
bash $S/verificar.sh mfa-manifiesto final 'red-team-fuzzer .'
bash $S/verificar.sh mfa-manifiesto final 'universal-pattern-detector --with-semgrep .'
```
Todos con salida 0. Commit en español con tipo `fix(mfa):`, usando `git commit --only -- <rutas>`, sin atribución a IA.
No reescribir commits ya publicados en `origin`. Sin push.

## Fuera de alcance

- Cambiar el paquete `laravel-muni-mfa` para que su layout traiga el manifiesto: es otro repo y otro PR.
- Cualquier otro archivo.

PLAN_LISTO
