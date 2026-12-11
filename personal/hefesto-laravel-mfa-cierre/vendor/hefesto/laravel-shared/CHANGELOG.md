# Changelog

Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/);
versionado [SemVer](https://semver.org/lang/es/).

## [Sin publicar]

## [0.2.0] - 2026-10-29

### Añadido

- `BuscaTitulares` declara `comoSeBusca(): string`: el texto de ayuda del
  selector de titulares. `hefesto/laravel-ui` lo invocaba en el formulario de
  solicitudes de privacidad de ARCOP y el contrato no lo declaraba, así que
  renderizar ese formulario reventaba en runtime con «Call to undefined
  method»; el único baseline de PHPStan del paquete `ui` tapaba el hallazgo.
  **Es un cambio que rompe a quien implemente el contrato**: los
  implementadores tienen que agregar el método (el texto es la ayuda que su
  sistema muestra al funcionario). La ayuda va en el contrato, y no en el panel,
  porque es la misma instrucción para todos los sistemas: el criterio de
  búsqueda lo conoce quien implementa el buscador.

### Cambiado

- PHP 8.4+ y Pest 4 (una sola major) en lugar de PHP 8.3 y `^3.0|^4.0`: la
  matriz de versiones que el paquete tenía que probar se reduce a la que se
  usa.
- PHPStan sube de nivel 5 a nivel 8, sin baseline. Los hallazgos se arreglan en
  el código; la única excepción, acotada a un archivo y con su causa raíz
  escrita, es el SQL del guardia de inmutabilidad, que se arma con el nombre de
  la tabla y por eso no puede ser un `literal-string`.
- `testbench.yaml`: el esqueleto de pruebas queda declarado en el repo, con el
  provider del paquete y la base en memoria.
- La CI declara `permissions: contents: read` para el `GITHUB_TOKEN`: sin ese bloque
  el token hereda los permisos por omisión del repositorio, y ningún paso escribe en él.

### Seguridad

- La trazabilidad de accesos deja de ser opcional: `spatie/laravel-activitylog`
  pasa de `suggest` a dependencia dura. Con la dependencia en `suggest`, el
  sistema que instalaba este paquete sin ella no audtaba nada y no se enteraba:
  el paquete arrancaba igual, en silencio. Un sistema que cree que audita y no
  audita es peor que uno que no audita, porque el primero no va a buscar la
  traza. Ahora, además, si la instalación está incompleta, el arranque falla con
  un mensaje que dice exactamente qué instalar.
- `SegundoFactorEnProduccion` también lee `MFA_SHOW_CODE` como booleano: un «1»,
  «true» u «on» en texto (sin castear en el `config/` del sistema) pasaba la
  comparación estricta con `true` y el código del segundo factor se pintaba en
  pantalla en producción sin que el arranque objetara nada.
- `Assets::versionado()` vacía la caché de `stat` del archivo antes de leer su
  `mtime`: PHP la guarda por proceso y bajo Octane un worker vive horas, así que un
  archivo reemplazado seguía saliendo con la versión vieja en la URL (en PHP 8.3 ni
  siquiera `touch()` la invalida).
- `SegundoFactorEnProduccion` ya no deja pasar un interruptor de MFA presente pero
  vacío (`MFA_ENABLED=` llega como cadena vacía): cualquier valor que no sea
  verdadero, salvo la clave ausente, cuenta como MFA apagada en producción.
- Piso de Filament subido a `^5.10.1`: las versiones `>=5.0.0 <5.10.0` están
  afectadas por cuatro avisos publicados el 2026-10-08 (GHSA-6p72-cx74-63f5,
  GHSA-jpwg-8rw9-v3jj, GHSA-q2ph-j76w-c7qx, GHSA-9g92-9qj5-cqjc). Notas de
  actualización de 5.10: `FileUpload` guarda con un nombre generado por hash,
  el estado de autenticación (MFA por correo) queda acotado por guard y modelo,
  y las peticiones iniciales de widgets y relation managers pasan por la
  autorización. La suite pasa sin cambios de código.
- `composer.json` declara `"conflict": {"filament/filament": "<5.10.1"}`: Filament
  sigue siendo opcional (`suggest`/`require-dev`), pero un sistema que lo instale
  junto a este paquete ya no puede resolver una versión afectada por los avisos.

## [0.1.0] — 2026-10-05

### Agregado

- Primera versión de `hefesto/laravel-shared`, importada desde una base propia:
  módulo de privacidad (Ley 21.719), correo por Microsoft Graph, cifrado en
  reposo, candados de seguridad, piezas de panel Filament, utilidades de RUT,
  idempotencia de peticiones y decodificación acotada de imágenes.
- Soporte de PostgreSQL: el guardia de inmutabilidad instala una función
  plpgsql y su trigger en `privacidad_textos` y `privacidad_bitacora`
  (idempotente, misma semántica que MariaDB), el `down()` de la migración de
  texto libre usa `USING ::json`, `Textos::publicar()` ya no combina `FOR UPDATE`
  con un agregado, y la suite corre contra PostgreSQL (`composer test:pgsql`).
- `Privacidad\PropagacionDeSupresion`: la exigencia única de declarar y propagar
  la supresión antes de destruir el dato local.
