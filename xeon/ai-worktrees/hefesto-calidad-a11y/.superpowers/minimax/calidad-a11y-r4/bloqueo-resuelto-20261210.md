# Bloqueo calidad-a11y-r4, Tarea 2 (10-dic)

## Qué falla

La última verificación de la Tarea 2 (y la comprobación previa a PHPStan del paso 4) no se puede ejecutar:

```
$ git grep -qxF "use App\Support\EtiquetaDelDisparadorDeFiltros;" -- app/Providers/AppServiceProvider.php
error: switch desconocido `x'
uso: git grep [<opciones>] [-e] <patrón> [<rev>...] [[--] <ruta>...]
exit=129
```

`git grep` (git 2.53.0) no tiene la opción `-x`. El comando sale 129 sea cual sea el contenido del archivo.
No lo registré con `verificar.sh`: dejaría la compuerta en rojo sin forma de volverla a verde.

## Comprobado aparte (sin registrar)

- `grep -nxF 'use App\Support\EtiquetaDelDisparadorDeFiltros;' app/Providers/AppServiceProvider.php` → `22:use App\Support\EtiquetaDelDisparadorDeFiltros;`, exit 0.
- Ojo: `git grep -F` tampoco sirve como reemplazo. `git grep -nF 'use App\Support\EtiquetaDelDisparadorDeFiltros;'` sale 1
  aunque la línea existe: git no trata como fijo un patrón con `\` y lo compila como regex (`\S`, `\E`).
- Reemplazo propuesto: `grep -qxF "use App\Support\EtiquetaDelDisparadorDeFiltros;" app/Providers/AppServiceProvider.php`.

## Estado

- Tarea 1: hecha. Merge `8b1d0201` (padres `632f99bd` y `4939fe2a`), `composer install` en verde y las 11 verificaciones registradas en verde.
- Tarea 2: código escrito, sin commit. El rojo y 10 de las 11 verificaciones del plan están registrados en verde (Pest 21/21,
  regresión 50/50, Pint, PHPStan `[OK] No errors` y los greps). Falta la undécima (la de arriba) y el commit.
  Pint no cambió el test literal.
- Archivos pendientes de commit: `app/Support/EtiquetaDelDisparadorDeFiltros.php` (nuevo), `tests/Unit/EtiquetaDelDisparadorDeFiltrosTest.php` (nuevo),
  `app/Providers/AppServiceProvider.php` (modificado).
- Tarea final: sin empezar.

## Resolución del arquitecto (10-dic)

Error del plan, no del código: `git grep` (git 2.53.0) no admite `-x` y sale 129 siempre. Medido por el arquitecto:
`git grep -qxF x` → rc=129; `grep -qxF "use App\Support\EtiquetaDelDisparadorDeFiltros;" app/Providers/AppServiceProvider.php` → rc=0.
Decisión: la verificación de la Tarea 2 `git grep -qxF "use App\Support\EtiquetaDelDisparadorDeFiltros;" -- app/Providers/AppServiceProvider.php`
se sustituye, con el mismo propósito (la línea `use` exacta existe en el archivo), por
`grep -qxF "use App\Support\EtiquetaDelDisparadorDeFiltros;" app/Providers/AppServiceProvider.php`, registrada con
`verificar.sh calidad-a11y-r4 2`. Es la única sustitución autorizada; el resto del plan sigue literal.
