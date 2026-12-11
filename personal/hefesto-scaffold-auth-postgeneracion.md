# hefesto-scaffold auth-postgeneracion

Rama `fix/auth-postgeneracion`, 1 commit (`582a05e`). Plan sellado:
`.superpowers/minimax/auth-postgeneracion/plan.md` (1 tarea + cierre). Veredicto del
arquitecto (Codex): APROBADO en la ronda 1, zona no sensible, sin pendientes. Sin push,
PR ni merge: el plan los deja fuera de alcance.

## Qué entró

- `generador/Generacion/PostGeneracion.php`: el generador ya no levanta Docker sin una
  auth de Composer utilizable. Sin binario de `docker` sigue el error de siempre
  (`--no-up`); con el binario pero sin `auth.json` utilizable **no** se ejecuta ningún
  proceso docker: se imprimen los tres pasos que dejan el proyecto listo (crear el
  `auth.json` en JSON, exportar `COMPOSER_AUTH_FILE`, `make init`) y la generación
  termina sin excepción. Con un `auth.json` utilizable, el `compose up -d --build` recibe
  `COMPOSER_AUTH_FILE` apuntando a ese archivo — Compose interpola la variable desde el
  entorno de su propio proceso y, sin ella, monta el placeholder vacío aunque el archivo
  esté en el proyecto. El ejecutor de procesos acepta ahora un arreglo de entorno
  opcional; el resto del entorno se hereda como antes.
- `tests/Generador/Nucleo/PostGeneracionTest.php`: los cuatro casos de aceptación del plan
  (sin `auth.json`, `auth.json` sin `github-oauth.github.com`, `auth.json` utilizable,
  y el caso sin docker), con un `docker` falso que anota su argv y el `COMPOSER_AUTH_FILE`
  que recibió. Los tests que ya existían no se tocaron.

## Verificación

- Tarea 1: test rojo primero (4 fallos, exit 1) y luego en verde (exit 0) sobre
  `tests/Generador/Nucleo/PostGeneracionTest.php`.
- Final: suite `Generador` completa en verde (472 tests, 3931 aserciones, 421 s),
  PHPStan nivel 8 sin errores, Pint en verde sobre los dos archivos, `red-team-fuzzer` y
  `universal-pattern-detector --with-semgrep` sin hallazgos.
- Evidencia: `.superpowers/minimax/auth-postgeneracion/verificacion.txt`.

## Decisiones que conviene que queden escritas

- **El contenido del `auth.json` nunca se imprime, se registra ni se copia.** El método
  `authUtilizable()` sólo mira si el archivo existe, si es legible y si trae un token de
  GitHub no vacío en `github-oauth.github.com`. El test lo fija: el valor de prueba no
  aparece en la salida.
- **El one-liner «Siguiente paso: cd … && make up» se conserva** (con la aclaración de que
  va después de crear la auth) y el bloque de pasos va antes. Dos tests que ya existían lo
  fijan —uno en `PostGeneracionTest` y otro en `ComandoNewTest`— y el plan pedía no tocar
  los existentes. El orden importa: `make up` sin la auth deja el arranque roto, que es
  justo lo que este cambio evita.

## Límites que quedan escritos

- La comprobación es local al proyecto generado: mira el `auth.json` de la raíz. No
  verifica que el token sirva para los repositorios privados `hefesto/*` ni que el build
  termine bien — eso lo dice Docker, no el generador.
- El `COMPOSER_AUTH_FILE` que se pasa al build es una ruta absoluta al `auth.json` del
  proyecto; el `export COMPOSER_AUTH_FILE=./auth.json` que se imprime es relativo, y
  depende de estar en la raíz del proyecto (el paso anterior es el `cd`).
- El token crudo en texto plano no cuenta como auth utilizable: el `auth.json` de la raíz
  lo lee Composer en runtime y ahí sólo acepta JSON.
