## Crítica del plan `respaldo-cifrado-obligatorio-a`

Contrasté el plan con el código real. Casi todo está bien:

- **Líneas citadas:** coinciden. La lectura de `RESPALDO_CLAVE` está en `ci-cd.yml:751-766` y la línea en blanco en `:767`. `DESTINO=""` está en `:776`. El bloque viejo va de `:805` a `:871`. La rama en claro está en `:859-863`. `set -euo pipefail` está en `:660` y `umask 077` en `:668`. El `set +e` está en `:898`, después del bloque.
- **Clave pública:** el literal `age1ur5…qljzhrn` es exactamente el valor por defecto de `plataforma-graneros/deploy/respaldos/lib-respaldo.sh:7`.
- **Carga sin nombrar la base:** se confirma en `restaurar-graneros.sh:231` (`mariadb -uroot`). Por eso `--add-drop-database --databases` es correcto.
- **`DESTINO`:** el rollback (`:1032`) y el resumen (`:1063`) están en el mismo script. Si el respaldo falla, el script termina antes de llegar a ellos, así que asignar `DESTINO` antes del subshell no cambia lo que muestran.
- **PHPStan:** `phpstan.neon` solo analiza `app/`. El test nuevo no queda bajo nivel 8.
- **`toContain` de Pest:** recibe varios patrones, no un mensaje (lo advierte `tests/Unit/RedisReinicioEnCiTest.php:15-17`). El test nuevo siempre le pasa un solo argumento y los mensajes van en `toBe`/`toMatch`, que sí los aceptan.
- **Otros `openssl` del workflow:** el único que queda es `openssl rand` en `:181`. No choca con `not->toContain('openssl enc')` ni con el grep final.
- **Conteos esperados:** son coherentes. Rojo: 17 tests (9 sueltos, 6 del dataset y 2 más), 16 fallidos y 1 aprobado. Verde: 15 tests de `DespliegueConRespaldoTest` con aviso más 27 aprobados, lo que da 42.

Queda una objección de fondo.

1. **El test de aceptación pasa aunque el bloque deje una copia del volcado en claro fuera de `respaldos/`. Además, el chequeo del dato personal no distingue entre cifrado y simple compresión.**

   **Cómo pasa hoy.** Supongamos este mutante en `ci-cd.yml`:
   ```
   docker compose exec … | tee "respaldos/../copia" | gzip -6 | age -r "$CLAVE_AGE" -o "$PARCIAL"
   ```
   O, con el mismo efecto, `tee /tmp/volcado`. Todos los tests siguen verdes:
   - El test (a) solo busca `>`, y `tee` escribe sin `>`.
   - Los tests (b) siguen encontrando `| gzip` y `| age -r "$CLAVE_AGE" -o "$PARCIAL"`.
   - `respaldoCifradoSinNadaEnClaro()` solo mira `$r['respaldos']`, y `respaldoCifradoArchivos()` cuenta solo esa carpeta.
   - El archivo `copia` queda en `$trabajo/`, con el centinela legible.

   Lo mismo vale para `cp`, `dd of=` o `install`. Por otro lado, la aserción de que el centinela no aparece en la carpeta no prueba el cifrado: `gzip` ya oculta la cadena, aunque `age` no hubiera cifrado nada. Así, el objetivo del plan (que este paso nunca deje un volcado nuevo en claro) queda sin probar.

   **Corrección exacta** (solo en `tests/Unit/RespaldoPrevioCifradoTest.php`; no cambia el conteo del rojo, sigue siendo 16 fallidos y 1 aprobado):

   a) Cambiar la firma de `respaldoCifradoSinNadaEnClaro(string $dir)` por `respaldoCifradoSinNadaEnClaro(array $r)`. La función recorre de forma recursiva todo `$r['dir']` (con `RecursiveDirectoryIterator`) y excluye solo `bin/`, `sistema/`, `respaldo.sh`, `bitacora` y `clave-recibida`. Para cada archivo que encuentre:
      - aplica la regex de nombre actual;
      - comprueba que el contenido crudo no contiene `RESPALDO_CIFRADO_CENTINELA`;
      - comprueba que `@gzdecode()` del contenido, si no devuelve `false`, tampoco lo contiene.
      
      La única excepción es el `siredic-*.sql.gz.age` final del caso sano, porque su cuerpo es gzip a propósito: el `age` falso no cifra. Actualizar las dos llamadas a `respaldoCifradoSinNadaEnClaro($r)`.

   b) En «(d) un respaldo sano…», agregar:
      ```php
      ->and(array_values(array_diff(scandir(dirname($r['respaldos'])) ?: [], ['.', '..'])))->toBe(['respaldos'])
      ```

   c) En «(a) ningún volcado se escribe…», agregar:
      ```php
      expect(preg_match_all('/(^|[\s|;&(])(tee|cp|dd|install)\s/m', respaldoCifradoBloqueSinComentarios()))->toBe(0)
          ->and(substr_count(respaldoCifradoBloqueSinComentarios(), 'mv '))->toBe(1);
      ```
      En las «Reglas del bloque» del plan, agregar la frase: «tampoco `tee`, `cp`, `dd` ni `install`; el único `mv` es `mv "$PARCIAL" "$DESTINO"`».

   d) En el párrafo de mutantes de la sección «Verde», el arquitecto debe agregar el mutante `| tee "respaldos/../copia" |` y anotar que sale rojo.

No encontré riesgos de inyección, IDOR, SSRF ni exposición de secretos. La clave del plan es pública y ninguna verificación toca `.env` ni la llave privada.

CRITICA: OBJECIONES
