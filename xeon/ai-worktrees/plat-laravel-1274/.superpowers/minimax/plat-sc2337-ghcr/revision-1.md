Revisé el plan sellado, `diff.patch`, `log.txt` y `verificacion.txt`. No hay cambios que pedir.

**Tarea 1: grep sin tubería (SC2337)**
- Los 16 reemplazos del diff coinciden uno a uno con la tabla «Cambio» del plan. Conservan la sangría y dejan intactas las continuaciones `\` / `|| aviso` / `&& echo`.
- El sitio 14 (`deploy/vault/poner-credenciales.sh:90`) usa `< <(printf '%s' "$SECRETO")` y no `<<<`, como exige el plan. Así el secreto no se escribe a un archivo temporal.
- Los 4 tests de `deploy/tests/grep-sin-tuberia.bats` siguen el texto del plan:
  - el awk ignora los comentarios;
  - los 16 pares se leen con `<<'PARES'` y se separan por el primer `|`;
  - el candado de pipefail usa `seq 1 500000`;
  - el ayudante `mismo_resultado` está literal, con 10 filas, y cada una tiene su caso que coincide (0) y el que no (1).
- La evidencia sigue el orden del plan:
  - los candados 3 y 4 pasan sobre la base (salida 0);
  - el rojo falla los tests 1 y 2 y pasa el 3 y el 4, y lo que listan coincide con la línea actual de cada sitio de la tabla del diagnóstico;
  - el conteo del rojo da 4;
  - la verificación sale 0: `solo-16-lineas.sh` informa «16 líneas cambiadas, sangría intacta», con 48 ok + 84 ok y shellcheck 0.12.0 sin avisos.

**Tarea 2: IMAGEN en minúsculas**
- Se quitó `IMAGEN:` de los dos bloques `env:` (el del workflow y el del job `desplegar`) en ambos workflows. El fijador quedó como primer paso de `construir` y en `desplegar` entre «Aislar la sesión de Docker» y «Entrar al registro de GitHub», con el `name`, el `shell` y el `run` exactos.
- Los 5 tests de `deploy/tests/imagen-en-minusculas.bats` comprueban lo que el plan pide:
  - ningún `github.repository_owner` ni `IMAGEN:`;
  - el fijador aparece exactamente 2 veces, precedido por `name` y `shell`, antes de todo uso de `env.IMAGEN` o `${IMAGEN}`, y ausente en `vigencia`;
  - el orden de los pasos;
  - la ejecución real del `run:` extraído, que tiene que producir `ghcr.io/graneros-municipalidad/<paquete>`;
  - el candado de la versión con mayúsculas.
- La evidencia es consistente: el rojo falla los tests 1 a 4 y pasa el 5, el conteo da 5 y la verificación sale 0 con 53 ok y actionlint limpio.

**Verificación final, alcance y seguridad**
- La verificación final sale 0. `red-team-fuzzer` y `universal-pattern-detector` no reportan hallazgos.
- Los dos commits están en español y sin atribución a IA. Solo tocan los archivos nombrados en el plan. No se tocaron `imagen-monitoreo.yml` ni `limpieza-ghcr.yml`, que el plan deja fuera de alcance.
- No hay secretos en el diff. El cambio del sitio 14 mejora el manejo del secreto: no lo deja en disco ni en `argv`.

Queda una tarea tuya antes del merge a `main`, fuera del alcance de MiniMax: comprobar en el VPS (`app-accesos`) si la vuelta atrás puede bajar la imagen del SHA anterior con el nombre nuevo en minúsculas.

VEREDICTO: APROBADO
