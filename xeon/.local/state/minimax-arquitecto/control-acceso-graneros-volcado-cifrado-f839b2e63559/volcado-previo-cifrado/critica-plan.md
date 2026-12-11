Revisé el plan contra el código real. El diseño se sostiene: la clave pública coincide con `plataforma-graneros/deploy/respaldos/lib-respaldo.sh:7`, los flags `--archivo/--contenedor/--motor/--detener` existen en `restaurar-graneros.sh:68-80` y los nombres de contenedor coinciden con `docker-compose.yml:3,70,123`. Las líneas citadas de `imagen.yml` (`:494`, `:517`, `:522`, `:524-534`, `:537`, `:550`, `:561`), de `docs/WIKI.md:701-702` y de `CHANGELOG.md:3` son correctas. `.gitignore` no ignora `respaldos/`. Ningún test existente se rompe: `MigracionesNoAutomaticasEnProduccionTest.php:88-115` filtra las líneas `echo`, así que el aviso nuevo no cuenta como `artisan migrate`. PHPStan solo analiza `app` (`phpstan.neon:6-7`).

Simulé cada caso del test con los dobles y el bloque exigido, y el resultado coincide con lo que el plan espera, incluidos el rojo de 16 y el verde de 16. Quedan tres huecos.

1. **Faltan los escáneres que exige el flujo.** El paso 4 del flujo global pide `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` con `verificar.sh`, y la «Verificación final» del plan no los trae. El revisor lee la cola de `verificacion.txt` y comprueba las marcas: sin esas entradas, el plan pierde una ronda aunque el código esté bien.
   **Corrección:** agregar al final de «Verificación final», después de los cuatro comandos actuales y en este orden:
   ```bash
   bash $S/verificar.sh volcado-previo-cifrado final 'red-team-fuzzer .'
   bash $S/verificar.sh volcado-previo-cifrado final 'universal-pattern-detector --with-semgrep .'
   ```
   Agregar también una nota: «salida 1 = hallazgo alto: se corrige, no se ignora».

2. **Sin `umask 077` los tests pasan igual.** El objetivo (línea 31) exige `umask 077` en el subshell, pero ningún test lo comprueba. El `chmod 640` final y el `chmod 700` de las carpetas tapan su ausencia: sin el umask, el `.parcial` queda en 644 mientras se escribe y el test (d) sano sigue verde.
   **Corrección:** en el test `(b)`, agregar a la cadena de `expect($bloque)`:
   ```php
   ->and($bloque)->toMatch('/^\s*umask 077\s*$/m')
   ```

3. **Las trampas del subshell no tienen test estático.** Los casos de fallo prueban el `trap … EXIT`, pero solo de forma indirecta. Nada prueba `trap 'exit 143' INT TERM`: si se omite, una cancelación del job por `TERM` puede dejar el `.parcial` sin borrar (lo poda la corrida siguiente a los 60 minutos), y el test sigue verde.
   **Corrección:** en el test `(b)`, agregar:
   ```php
   ->and($bloque)->toContain("trap 'rm -f \"\$PARCIAL\"' EXIT")
   ->and($bloque)->toContain("trap 'exit 143' INT TERM")
   ```
   El conteo de tests no cambia (sigue en 16 fallos en rojo y 16 passed en verde), porque son aserciones nuevas dentro de un test que ya existe.

No encontré inyección, IDOR, SSRF ni secretos expuestos. La contraseña pasa por `MYSQL_PWD` dentro de `sh -c` con comillas simples, la clave es pública, y el cliente no decide ninguna ruta ni host. En el aviso, `$(id -un)` se ejecuta al imprimirlo: es lo que se quiere, y el pendiente 1 ya cubre el caso en que no coincida con la isla.

CRITICA: OBJECIONES
