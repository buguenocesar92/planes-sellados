## Revisión ronda 2: traductor-e1-integracion

Esta ronda no trae cambios de código: `diff-incremental.patch` está vacío y HEAD sigue en `0c663611`. Lo único nuevo son líneas agregadas a `verificacion.txt`.

**Corregido de la ronda anterior**
- **Ítem 2 (verificación del arreglo `0c663611`)** está resuelto.
  - Se registraron `check-arreglo-ok` y `pint-arreglo-ok`, las dos en verde.
  - Se repitió en serie el bloque de la Tarea 1 sin las dos líneas que miran el índice, con `e1i-1-tr` incluido (exit 0).
  - La línea extra `fusion-ok-head1` no la pide el plan, pero no hace daño.
- El CI de `0c663611` muestra 19 de 19 checks en verde.

**CAMBIOS**

1. **[REPETIDO] `verificacion.txt`: la línea `e1i-1-stanpre` sigue en rojo (exit=1) y `e1i-f-phpstan` sigue sin ningún resultado.**
   - En esta ronda se volvió a correr la variante no autorizada `e1i-1-stanpre-c -c .superpowers/minimax/traductor-e1-integracion/phpstan-carril.neon`, y en la Tarea final otra vez `e1i-f-phpstan-c`.
   - Ninguna de las dos aparece en el plan (`plan.md:199` y `plan.md:257`), y `plan.md:266-268` prohíbe alternativas en tiempo de ejecución.
   - `.superpowers/minimax/traductor-e1-integracion/bloqueo.md` todavía no existe.
   - Corrección esperada:
     - Crear `bloqueo.md` con la salida literal de `e1i-1-stanpre`. Es el error «Ignored error pattern … `presets/inertia-react/archivos/app/*` was not matched in reported errors».
     - Agregar el diagnóstico: el error viene de `phpstan.neon`, porque el patrón ignorado no casa cuando el análisis se limita a `generador/Traductor`. No es un error del código de la rama ni de develop.
     - Parar ahí. Tiene que haber un re-plan del arquitecto que autorice `-c …/phpstan-carril.neon` (con su contenido) para `e1i-1-stanpre` y `e1i-f-phpstan`. La otra salida es que esas dos líneas, tal como están en el plan, terminen en verde.
     - El constructor no puede seguir reemplazándolas por variantes `-c`.

2. **[REPETIDO] Sigue faltando por qué falló el CI de `2c524de6` («Pint + Pest», job `149487525306`) y por qué `e1i-1-tr` pasaba en local con el mismo `PuertosTest.php`.**
   - El mensaje de `0c663611` (log.txt:5) tiene solo el asunto, sin cuerpo.
   - No hay ninguna anotación en `bloqueo.md` ni en otro archivo del slug.
   - Si en local el test pasaba antes del arreglo, hay que dejar constancia de si `PuertosTest.php:117-119` antes probaba algo, y de si el arreglo es mínimo según `plan.md:79` («explicándolo en el mensaje»).
   - Corrección esperada: anotar en `bloqueo.md` (o en el informe de la ronda) dos cosas:
     - la línea literal del test que falló en el job `149487525306`;
     - la causa de la diferencia entre local y CI.

   No se pide reescribir el commit: basta con la anotación, porque el plan prohíbe `rebase` y `reset --hard`.

Seguridad: el código no cambió en esta ronda y no hay vectores nuevos. El paso `Pest` de `ci.yml` sigue sin `COMPOSER_GH_TOKEN` (`pest-sin-token` en verde).

VEREDICTO: CAMBIOS
