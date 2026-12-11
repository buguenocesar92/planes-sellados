# cas-graneros: marca municipal (ítem 11A, 23-nov)

**PR #6** a develop: https://github.com/muni-graneros/cas-graneros/pull/6. Rama `feature/claude-marca-muni-20261123`, commits 09c15de y a3bac47.

## Qué quedó
- Primario del panel: `Color::generateV3Palette('#355a63')` con `conColores(false)`, el mismo patrón de seguridad y rrhh. El `#44566c` de Hefesto salió del provider.
- `composer.json` se llama `muni-graneros/cas-graneros`. En el lock solo cambió el `content-hash`.
- Test nuevo `tests/Feature/PaletaMunicipalDelPanelTest.php`, que cubre paleta, contraste AA del botón primario en claro y oscuro, ausencia de `#44566c` y nombre del paquete.
- Contraste medido con `Color::calculateContrastRatio` de Filament: el botón primario usa fondo #305159 con texto 50, **8,76:1** en claro y en oscuro.

## Cómo se llegó
- **Ronda 1 (`marca-muni`):** quitó el primario y `conColores(false)` para que el color lo pusiera `MuniPanel`. La revisión mecánica rechazó dos comandos del plan que estaban mal escritos: `git diff develop` comparaba contra una rama local con commits ajenos, y un test necesitaba MariaDB.
- **Ronda 2 (`marca-muni-r2`):** se corrigieron esos dos comandos y Claude la aprobó.
- **Hallazgo propio después de aprobar:** al medir, `MuniPanel` usa `Color::hex('#355a63')`, que genera una paleta cian (400 #00c6ea, 600 #0095be). Con ella el botón en oscuro quedaba en **3,42:1**, bajo AA. El enfoque del plan estaba mal.
- **Ronda 3 (`marca-muni-r3`):** se volvió al primario propio con la paleta V3 y `conColores(false)`. Claude la aprobó. El constructor fue Sonnet headless, porque MiniMax no tenía saldo (rc=6).

## Pendiente
- **laravel-muni-ui:** `MuniPanel::conColores()`, que es el valor por defecto, aplica `Color::hex('#355a63')`. La paleta resultante no es el petróleo y su botón oscuro queda en 3,42:1. Afecta a todo sistema que no pase `conColores(false)`. Hay que cambiarlo a `generateV3Palette` en un carril del paquete. No lo toqué porque está fuera de este alcance.
- **cas-graneros:** quedan respaldos `#44566c` en `public/css/panel.css`, `public/css/onboarding.css`, `resources/css/sitio.css` y `tools/paletas-de-entidad.php` (sitio público y generador de paletas). Van como ítem aparte.
- **Para César:** mover el checkout `~/Dev/personal/cas-graneros` (con remoto muni) a `~/Dev/muni/`.
- **Captura visual:** no la tomé, porque levantar el panel exige base y entorno de producción. El contraste está medido con la función de Filament y lo cubre el test.
