# Changelog

Todas las versiones de `hefesto/laravel-ui`. Formato basado en Keep a Changelog; versionado
semántico (mientras la versión sea 0.x, un cambio que rompe sube el menor).

## [Sin publicar]

## [0.2.1] - 2026-11-30

### Seguridad
- Piso de Filament subido a `^5.12.2` y `conflict` a `"<5.12.2"`: un sistema que adopta el
  paquete ya no puede resolver una versión menor de `filament/filament`, que tiene avisos
  publicados de bypass de autorización en acciones montadas, XSS en RichEditor,
  enumeración de correos en el login y fallas de tenancy. La exclusión puntual de 5.10.2
  desaparece porque queda bajo el piso. La suite, incluido `PanelArcopTest`, pasa con
  5.12.2 sin cambios de código.

### Cambiado

- El CI corre en el runner propio del Xeon (variable de repo `RUNNER_CI=xeon`); un PR desde un fork sigue en el
  runner de GitHub.

## [0.2.0] - 2026-10-29

### Seguridad
- `filament/filament` 5.10.2 rompe el panel ARCOP: al collecting las notificaciones entrega cadenas donde el panel espera arreglos (`TypeError: {closure:avisos()}: Argument #1 ($aviso) must be of type array, string given`), y tumban cuatro pruebas de `PanelArcopTest`. Como el `composer.lock` de este paquete no se versiona (esta en `.gitignore`), la CI resolvia siempre la ultima version y el fallo aparecia solo en CI. Se amplia el conflicto ya existente a `"<5.10.1 || 5.10.2"`, de modo que composer resuelva 5.10.1, que es la version con la que el resto del ecosistema esta en verde.

- `composer.json` declara `"conflict": {"filament/filament": "<5.10.1"}`: Filament
  está en `require-dev` y en `suggest`, así que el piso de `require-dev` no viaja al
  adoptante. Sin el conflicto, un sistema que usa el plugin `HefestoPanel` podía
  quedarse con una versión afectada por los avisos del 2026-10-08.
- Piso de Filament subido a `^5.10.1`: las versiones `>=5.0.0 <5.10.0` están
  afectadas por cuatro avisos publicados el 2026-10-08 (GHSA-6p72-cx74-63f5,
  GHSA-jpwg-8rw9-v3jj, GHSA-q2ph-j76w-c7qx, GHSA-9g92-9qj5-cqjc). Notas de
  actualización de 5.10: `FileUpload` guarda con un nombre generado por hash,
  el estado de autenticación (MFA por correo) queda acotado por guard y modelo,
  y las peticiones iniciales de widgets y relation managers pasan por la
  autorización. La suite pasa sin cambios de código.

### Cambiado

- `hefesto/laravel-shared` pasa a `^0.2`: la v0.2 del módulo es la que declara
  `BuscaTitulares::comoSeBusca()`, el método que el formulario de solicitudes de
  privacidad de ARCOP usa como ayuda del selector. Con la v0.1, ese formulario
  reventaba en runtime con «Call to undefined method».
- Se borra `phpstan-baseline.neon`. Su única entrada tapaba justamente esa
  llamada a un método que el contrato no declaraba: el hallazgo era real y
  estaba en el código, no en el análisis. Ahora el paquete se analiza sin
  baseline, y `tests/SinBaselineTest.php` impide que uno vuelva a colarse.
- PHP 8.4+, Laravel 13, Pest 4 (única major, con su plugin de Livewire) y
  Testbench 11: la matriz de versiones que el paquete tenía que probar se
  reduce a la que se usa.
- La CI instala `hefesto/laravel-shared` con `COMPOSER_AUTH` y el secreto
  `HEFESTO_READ_TOKEN`, como el resto del ecosistema, en vez de `COMPOSER_GH_TOKEN`
  y de reescribir el repositorio con `composer config`.
- La CI declara `permissions: contents: read` para el `GITHUB_TOKEN`: sin ese bloque
  el token hereda los permisos por omisión del repositorio, y ningún paso escribe en él.

### Añadido

- `tests/PlantillasCompilanTest.php`: las 90 plantillas del paquete se compilan
  y se analizan sintácticamente. El análisis estático solo miraba `src/`, que
  son nueve archivos de PHP: la lógica real del paquete está en las plantillas.
- `tests/ConflictoDeFilamentTest.php`: comprueba, con semántica de versión, que
  el conflicto de Filament no excluye la versión instalada.
- `tests/SinSaltasSinMotivoTest.php`: toda prueba saltada dice por qué se salta.

## [0.1.0] — 2026-10-04

Importación inicial desde la base propia.

- 90 componentes Blade anónimos bajo `<x-hefesto::*>`, tokens `--hf-*` con temas claro y oscuro,
  tema Filament «Forja» y plugin `HefestoPanel`.
- Componentes de marca configurables (`brand-bar`, `brand-footer`, `brand-logo`, `brand-stripe`)
  sobre `config/hefesto-ui.php` y los tokens `--hf-brand-*`.
- Panel ARCOP (Ley 21.719) sobre `hefesto/laravel-shared` ^0.1.
- Tags de publicación: `hefesto-ui-config`, `hefesto-ui-css`, `hefesto-ui-filament`.
