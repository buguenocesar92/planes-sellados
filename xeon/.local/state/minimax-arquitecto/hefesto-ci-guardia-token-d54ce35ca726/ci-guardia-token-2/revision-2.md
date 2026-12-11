La ronda 2 queda aprobada. La revisión anterior no tenía nada pendiente, así que no hay ítems repetidos.

**Tarea 1 (`tools/ci/probar-guardia-token.sh`):**
- **Workflows recorridos:** la prueba revisa `ci.yml`, `generador.yml` e `integracion-nucleo.yml`.
- **Conteo:** exige 2, 1 y 1 apariciones (total 4). Si no cuadra, imprime el conteo por archivo y sale con 2.
- **Bloques:** `awk` extrae cada bloque `if … fi`, cerrándolo en el `fi` que tiene la misma indentación que el `if`. Además comprueba que salgan tantos bloques como dice el conteo, así que una guardia mal extraída no queda sin probar.
- **Escenarios:** a cada bloque le corre los tres casos del plan:
  - sin token en vendor, sale 0;
  - con token vacío, sale 0;
  - con token en vendor, sale 1 y la salida no muestra el token.
- **Requisitos que se mantienen:** sigue con `set -uo pipefail` y con `mktemp -d` más `trap`. Nunca imprime el token falso.
- **Shellcheck:** el único aviso que apaga es SC2016, y está justificado porque la guardia se copia como texto literal.
- **Rojo:** quedó registrado antes de la Tarea 2, como pedía el plan: el script salió con 2 porque `generador.yml` e `integracion-nucleo.yml` tenían 0 guardias.

**Tarea 2:** el bloque es idéntico al de `ci.yml`: el comentario de tres líneas más el `if … fi`.
- **Ubicación:** quedó después de `composer install` en el paso «Instalar dependencias (push/manual confiable)», en `generador.yml:137-143` e `integracion-nucleo.yml:86-92`.
- **Indentación:** es la misma del `run:` de cada paso.
- **Token:** `COMPOSER_GH_TOKEN` está en el `env` de ambos pasos.
- **Fuera de alcance:** no se tocó `generador.yml:210-220`, ni `desplegar.yml`, ni ningún otro paso.

**Verificaciones:** contrasté `verificacion.txt` con el diff y coincide. La Tarea 2 y la final salieron con 0 en `actionlint`, `probar-guardia-token.sh` y `shellcheck`, y `red-team-fuzzer` reportó 0 hallazgos.
- **`universal-pattern-detector` no revisó nada:** se corrió sobre el repo y sobre cada archivo, pero todas las corridas dicen «0 archivos analizados». Como esa herramienta solo lee código y no shell ni YAML, este cambio no tiene cobertura de ese escáner. No lo cuento como fallo porque el plan solo pedía registrarlo.
- **Dos bloques retirados:** uno era un comando mal formado y el otro una tubería sin `pipefail`. Ambos se volvieron a correr bien, uno por archivo y el otro con `pipefail`.

**Commits:** los dos están en español y sin atribución a IA. No hay push.

**Seguridad:** el token no aparece en el código ni en los logs. `-q` evita que se imprima la coincidencia y `-F` evita que el token se interprete como regex. Las PR siguen sin recibir el secreto.

VEREDICTO: APROBADO
