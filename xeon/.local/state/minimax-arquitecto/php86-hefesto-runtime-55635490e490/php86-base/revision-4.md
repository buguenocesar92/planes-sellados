Revisé el diff completo desde `7ce2117` contra el plan sellado. No tengo correcciones que pedir.

**Lo que pide el plan, punto por punto:**
- **Archivos tocados:** solo los tres del plan (`Dockerfile`, `smoke.sh`, `ImagenesBaseTest.php`). Hay un commit y ninguno lleva atribución a la IA.
- **Imágenes:** las dos `FROM` usan exactamente los digests del plan (`6a4ec189…` para la de compilación y `0b1a04c3…` para la final).
- **Versión del binario:** `CustomVersion` dice `FrankenPHP v1.14.0`. El parche de go-jose v3 sigue intacto (`Dockerfile:27`).
- **Extensiones:** `install-php-extensions` ahora instala `mbstring` y ya no instala `redis` ni `pcov`. Esas dos se compilan en un solo `RUN` (`Dockerfile:60-70`): phpredis `6.4.0RC1` y pcov desde master, con un grupo `.build-deps` que se borra al final. Lleva el comentario de "quitar cuando haya releases estables". Se conservan `pcov.enabled=0`, `USER www-data` al final y el instalador `mlocati 2.13.2` por digest.
- **`smoke.sh`:** exige `8.6` con su mensaje, `mbstring` en la lista y `FrankenPHP v1.14.0` en la condición y en el mensaje. Se conservan el piso 8.5.13 (CVE-2026-126714), la comprobación de go-jose y la de que no hay compiladores en la imagen.
- **Tests:** cambian los patrones del test de recompilación de FrankenPHP. El test de extensiones también cambió, aunque el plan decía "no tocar los otros tests". Es una desviación inevitable: al sacar `redis` y `pcov` del instalador, ese test fallaba sí o sí. No se perdió cobertura, porque ahora exige que ambas aparezcan en `docker-php-ext-enable`. Además se agregaron dos tests nuevos que sí prueban comportamiento: que se compile la RC y se borren las dependencias de compilación, y que `smoke.sh` exija 8.6 y `mbstring`.

**Lo que dice `verificacion.txt` (escrito por MiniMax), contrastado con el diff:**
- **Fase roja:** hay un bloque rojo válido, con 5 fallos contra el Dockerfile viejo. El primer bloque rojo usaba un patrón intermedio y quedó retirado correctamente.
- **Fase verde:** 262 aserciones y salida 0. El número cuadra con los tests agregados.
- **Prueba de humo:** `SMOKE_OK php-runtime` sobre `php86-eval/hefesto-runtime:local`. Es la que comprueba, ya construida la imagen, que no quedan `gcc` ni `make`.
- **Escáneres:** `red-team-fuzzer` sin hallazgos. `universal-pattern-detector` analizó 0 archivos: no mira `Dockerfile` ni `.sh`, así que no aporta nada aquí, pero tampoco oculta nada.

**Seguridad:** no hay secretos, ni instaladores tipo `curl | sh`, ni permisos abiertos. La imagen termina con un usuario que no es root.

**Notas que no bloquean:**
- **pcov sin fijar:** se clona desde la rama master sin fijar un commit, así que dos builds pueden salir distintos. Lo decidió el plan, pero conviene fijar el commit `3795c08` antes de publicar la imagen.
- **`USER root` sobra:** la imagen ya corre como root hasta el `USER www-data` final, así que no cambia nada.
- **Título de un test:** se le cambió el título a un test sin tocar su contenido. Es fuera de alcance, pero no tiene impacto.

VEREDICTO: APROBADO
