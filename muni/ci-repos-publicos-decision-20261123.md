# CI de los 5 paquetes públicos: decisión pendiente de César (23-nov)

## Qué pasa
- demo-engine, laravel-arcop-panel, laravel-muni-candados, laravel-muni-shared y laravel-muni-ui son **públicos**.
- Sus workflows tienen `runs-on: ubuntu-latest` y están **deshabilitados a mano** (por eso no te llegan notificaciones de ellos).
- El despachador del Xeon **ignora los repos públicos por diseño** (`~/Dev/scripts/ci-xeon/config.sh:98-102`, `despachador.sh:220-229`): no se ejecuta código de un repo público en el Xeon (un PR de un tercero podría correr en una VM municipal). Cambiarles el `runs-on` a la expresión del Xeon dejaría sus jobs en cola para siempre.
- Error mío del 22-nov 17:07: habilité CI y Secretos de laravel-muni-shared para publicar 1.24.1 y corrieron 8 jobs en runners de GitHub (todos verdes). Volví a deshabilitarlos a las 01:0x del 23-nov.
- Paré los 5 carriles «ci-xeon» de esos repos sin publicar nada. El de licencias-graneros (privado) sí sigue.

## Opciones
1. **Dejarlos públicos con CI en GitHub** (excepción a «todo al Xeon»): habilitar sus workflows. Los repos públicos no consumen minutos de pago en GitHub Actions estándar; pero el `config.sh` dice que «SÍ dependen del spending limit»: verificar en la facturación antes.
2. **Hacerlos privados** (recomendado si no hay motivo para que sean públicos: son paquetes municipales internos). Entonces el despachador los sirve solo y basta cambiar el `runs-on` (las ramas `bugfix/claude-ci-xeon-20261123` ya lo traen hecho y verificado con actionlint en muni-ui; en los otros 4 quedaron a medio construir).
3. Dejar todo como está (sin CI): hoy publicar una versión exige disparar el CI a mano.

Ojo con la opción 2: si algún sistema instala estos paquetes por composer desde GitHub sin token, al volverlos privados necesita `COMPOSER_AUTH` (los sistemas ya lo usan para laravel-muni-mfa/acceso, que son privados).
