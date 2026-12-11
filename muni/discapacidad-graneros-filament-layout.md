# discapacidad-graneros — filament-layout (re-sincronización del layout de Filament)

Fecha: 2026-11-29. Rama `bugfix/claude-laravel-13441-20261128`, commit local `0189ab8` sobre `6bb1cab`.
**Sin push ni PR** (los publica el arquitecto). Revisión del arquitecto: APROBADO (ronda 5).

## Qué se hizo

El override del layout de Filament estaba copiado de la versión 5.10.2 del paquete; al subir a
`filament/filament` v5.12.1 el candado `OverrideDeLayoutDeFilamentTest` fallaba. Se volvió a copiar el
layout del paquete tal cual (`isDarkModeForced` y los nombres de tres variables CSS) y se actualizó la
huella del candado.

Además, una prueba nueva (`LayoutDelPanelRenderizadoTest`) mira el **ingreso renderizado** del panel, no el
fuente: cada guion en línea lleva el nonce de su propia respuesta, las variables CSS se declaran con los
nombres de 5.12.1 y el modo oscuro forzado se respeta. Se corrigió además la ruta del override citada en los
comentarios de `PoliticaDeContenido`.

## Verificación

| Qué | Resultado |
|---|---|
| Rojo antes de copiar (TDD) | `2 failed, 7 passed` — las dos pruebas esperadas |
| Mutación (quitar el nonce de un `<script>`) | `4 failed, 5 passed` — la detectan las dos pruebas nuevas y dos candados previos |
| Los dos archivos de prueba | `9 passed` |
| Carpeta `Seguridad` completa (185) | `185 passed` |
| `$P85` literal sobre los 18 archivos sin BD | `99 passed` |
| PHPStan nivel 8 / pint / escáneres | 0 errores / `passed` / 0 ALTO 0 MEDIO |
| Árbol | limpio; HEAD `0189ab8`; un solo commit, sin atribución a IA |

## Desviaciones que conviene conocer

- **El código de pruebas del plan no podía pasar**: en Pest 4, `toContain` recibe una lista de agujas y no
  un mensaje de fallo, así que el mensaje se_ASSERTIONaba como contenido. Tres aserciones se reescribieron
  (`str_contains(...)->toBeTrue(...)`) conservando el mensaje y el sentido.
- **El entorno de pruebas de este worktree no tiene archivo de entorno**, y la política de la sesión no
  permite crearlo: sin `APP_KEY` morían 95 pruebas, y Dotenv dejaba un aviso que PHPUnit contaba como
  «warning» en vez de «passed». Se resolvió con `php artisan config:cache` (sin tocar el código); el aviso
  completo y su origen están en el informe.
- **Final 1 no puede correrse con `$P85` sobre toda la carpeta**: esa imagen no trae `bash` y el wrapper no
  monta base de datos. Queda registrado como imposibilidad por entorno (con el error exacto) y se corrió con
  la imagen de la app (PHP 8.5.12, con `bash`), sin red y con una MariaDB 11 desechable por socket unix.

## Lo que no se verificó

Verificación visual en navegador (ancho de la barra colapsada, fuentes mono y serif, violaciones CSP en
consola): eso lo dice `e2e/tests/csp-sin-violaciones.spec.ts`, que no se corre acá. La suite completa de Pest
fuera de `tests/Feature/Seguridad/`.

Informe completo: `.superpowers/minimax/filament-layout/reporte.md`. Evidencia: `verificacion.txt`.
