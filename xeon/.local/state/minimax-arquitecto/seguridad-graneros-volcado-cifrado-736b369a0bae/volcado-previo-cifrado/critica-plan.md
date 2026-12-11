**Crítica del plan `volcado-previo-cifrado` (r3)**

Lo revisé contra `imagen.yml:416-842`, `WorkflowDeDespliegueTest.php`, `DespliegueVuelveAtrasTest.php`, `tests/Pest.php`, `docs/DESPLIEGUE.md:262-276`, `docs/RESPALDOS.md:214-215`, `CHANGELOG.md` y, en plataforma-graneros, `lib-respaldo.sh` y `restaurar-graneros.sh`. No pude correr comandos (Bash está desactivado en esta sesión), así que todo lo que sigue sale de leer el código, no de ejecutarlo.

**Lo que se sostiene:**
- Las rutas y líneas citadas coinciden con el código.
- La clave pública es la de `lib-respaldo.sh:7`.
- El paso tiene `set -euo pipefail` (`imagen.yml:425`), así que el subshell suelto corta el despliegue.
- `restaurar-graneros.sh:141-146,231-232` confirma que hacen falta `--databases … --add-drop-database` y la marca de cierre.
- `tests/Pest.php:46-48` aplica `TestCase` solo a `Feature`, así que la copia temporal en `tests/Unit` funciona sin arrancar la aplicación.
- Repasé cada modo de los dobles (`falla`, `cortado`, `vacio`, `minimo`, `age falla/ausente`, retención, sin base): cada uno llega al resultado que el test exige y por la razón que el test dice.

**Objeciones:**

1. **La verificación local de `DespliegueVuelveAtrasTest` puede pasar sin probar nada.** El comando de la Tarea 1 corre `./vendor/bin/pest tests/Unit/DvatLocalTmpTest.php` sin `--fail-on-skipped`, y casi todos sus casos llevan `->skip(fn () => sinBashParaElDespliegue(), …)`. Si se corre en un entorno sin bash, todo se omite y el resultado es «0 fallidos».
   **Corrección:** usar `./vendor/bin/pest --fail-on-skipped tests/Unit/DvatLocalTmpTest.php`, con criterio «0 failed, 0 skipped».

2. **El plan dice que el caso `'respaldo'` ahora prueba el fallo del volcado, pero nada lo comprueba.** El dataset de `DespliegueVuelveAtrasTest.php:359-375` solo exige código ≠ 0, «sigue sirviendo» y la marca vieja. Si el doble de `age` faltara o fallara, el caso pasaría igual (que es justamente el defecto que se quiere corregir).
   **Corrección:** en el cambio (D), agregar un test propio:
   ```php
   it('si falla el volcado corta por el volcado, no por falta de age, antes de bajar la imagen', function () {
       $r = desplegarConDoblesDeDocker(fallaSi: 'mariadb-dump', baseCorriendo: true, redisVivo: 'vigente');
       expect($r['codigo'])->not->toBe(0)
           ->and($r['salida'])->toContain('Falló el respaldo cifrado previo a migrar')
           ->and($r['salida'])->not->toContain('Falta age')
           ->and($r['bitacora'])->toMatch('/^age -r age1\S+ -o /m')
           ->and($r['bitacora'])->not->toContain('pull app');
   })->skip(fn () => sinBashParaElDespliegue(), 'sin bash');
   ```

3. **El test nuevo del camino sano (cambio D) no comprueba que el respaldo vaya antes de bajar la imagen.** Solo mira que existan `exec -i …mariadb` y la línea de `age`.
   **Corrección:** agregar
   `->and(strpos($r['bitacora'], 'age -r'))->toBeLessThan(strpos($r['bitacora'], 'pull app worker reverb'))`.

4. **Nada cubre `trap 'exit 143' INT TERM`.** Si se borra, ningún test cambia de color (ni el de comportamiento ni el estático).
   **Corrección:** en el test `(b)`, agregar `->and($bloque)->toContain("trap 'exit 143' INT TERM")->and($bloque)->toContain('trap \'rm -f "$PARCIAL"\' EXIT')`.

5. **El volcado no sigue del todo el criterio del nocturno, que el plan dice copiar.** El nocturno lee `MARIADB_ROOT_PASSWORD_FILE` si existe y agrega `--events` (`lib-respaldo.sh:126-130`). El bloque usa solo `$MARIADB_ROOT_PASSWORD` y no lleva `--events`. Hoy funciona porque el volcado actual usa esa misma variable, pero si el contenedor pasa a secretos con `_FILE`, el respaldo previo se cae.
   **Corrección:** usar en el `sh -c` la misma resolución de contraseña:
   `if [ -n "${MARIADB_ROOT_PASSWORD_FILE:-}" ]; then MYSQL_PWD="$(cat "$MARIADB_ROOT_PASSWORD_FILE")"; else MYSQL_PWD="${MARIADB_ROOT_PASSWORD:-}"; fi; export MYSQL_PWD; mariadb-dump -uroot --single-transaction --routines --events --databases "$MARIADB_DATABASE" --add-drop-database`.
   Hay que ajustar con eso el `toContain` de `(b)` y la regex de la bitácora en `(d)`. Si se prefiere no tocarlo, el plan tiene que decirlo en «Fuera de alcance».

6. **La Verificación final no repite la corrida local de `DespliegueVuelveAtrasTest`.** Ese archivo cambia en esta tarea. Si queda solo en la Tarea 1, una corrección posterior del constructor queda sin evidencia final.
   **Corrección:** copiar el mismo comando (con `--fail-on-skipped`, ver 1) como cuarta línea de «Verificación final».

7. **Contradicción interna sobre Pint (menor).** El punto 10 de «Objeciones atendidas, ronda 1» dice «`pint --test` en la verificación final», pero la Verificación final usa `pint <archivos> && git diff --exit-code`, y la guía del repo pide no correr `pint --test`.
   **Corrección:** reescribir ese punto 10 para que diga «`pint <archivos> && git diff --exit-code`».

CRITICA: OBJECIONES
