# Crítica Codex (codex exec -s read-only) del plan r5 reescrito, 4-dic — veredicto literal (pasada 2)

1. Las tareas 4–7 no tienen comando concreto para verificar el alcance post-commit; solo dicen “alcance exacto” (`plan.md:196,216,236,274`). Corrección: añadir comandos `S=...; bash "$S/verificar.sh"...` con `git diff --name-only` y salida esperada exacta.

2. El verificador TAP no valida la numeración de casos (`plan.md:140-143`). Un TAP con todos los nombres correctos pero índices repetidos o desordenados pasaría. Corrección: exigir índices exactamente `1..N` y agregar ese caso al test (`tests/estaticos/verificar-tap.bats` nuevo).

3. La prueba de la espera sin `sleep` solo busca texto y permite una función vacía o que ignore errores (`plan.md:204-216`). Además, consultar globalmente todas las ejecuciones puede bloquearse por otro workflow. Corrección: probar `esperar_n8n_quieto` con un `docker/psql` falso que devuelva `2 → 0`, error y timeout; preferiblemente limitar la consulta a la ejecución del escenario (`tests/n8n/contrato_flow.bash`, relacionado con `tests/n8n/helpers.bash:27-41`).

4. La prueba de checksum de gitleaks no ata el archivo descargado al archivo verificado y descomprimido (`plan.md:224-233`; actual `.github/workflows/ci.yml:31-38`). Una implementación podría verificar un archivo y extraer otro. Corrección: comprobar que URL, ruta de `sha256sum -c` y entrada de `tar` usan exactamente el mismo artefacto; añadir un caso mutado que lo detecte.

5. El test de modos de archivo puede ser no portable: el plan menciona `core.fileMode=true` solo al hacer commit, pero el test vecino hace `git add -A` sin esa configuración (`tests/estaticos/fixture-registro.bats:43-50`, `plan.md:183-186`). Con `core.fileMode=false`, `chmod` puede no quedar indexado. Corrección: configurar `git -C "$o" config core.fileMode true` antes de cada `git add`.

6. La revisión de workflows solo recorre `*.yml` (`plan.md:247-249,273`), aunque GitHub también carga `.yaml`. Un constructor podría añadir un workflow `.yaml` con `pull_request` y secreto sin que el test lo detecte. Corrección: recorrer `*.yml` y `*.yaml`, y pasar ambas extensiones a `actionlint`.

7. `environment: e2e-n8n` no demuestra que existan políticas de rama, revisores o protección efectiva (`plan.md:251-270`; actual `.github/workflows/ci.yml:68-88`). La frase “verificado con gh api” no tiene comando ni aserción en la verificación final. Corrección: añadir una comprobación `gh api` que falle si el environment no restringe `develop`/`main` y no exige la protección prevista.

8. El alcance real del token de lectura queda explícitamente fuera de alcance (`plan.md:308` y sección “Fuera de alcance”). Eso deja abierta la posibilidad de que `REGISTRO_READ_TOKEN` sea un token con lectura de toda la organización. Corrección: exigir un token fine-grained restringido únicamente a `hefesto-registro` con `contents: read`, y documentar/verificar esa provisión sin imprimir el valor.

9. La especificación exige `permissions` tanto a nivel de workflow como de job (`plan.md:252-255`), pero la implementación solo prescribe permisos de workflow (`plan.md:266-270`). Corrección: declarar y probar ambos niveles explícitamente en `.github/workflows/fixture-registro.yml`.

10. Los comandos rojos contienen literalmente `<R(...)>` (`plan.md:101,138,189,209,229,263`); no son ejecutables tal cual. Aunque se dice que deben expandirse, la evidencia queda incompleta y depende de edición manual. Corrección: incluir los nombres TAP exactos o proporcionar un helper ejecutable que genere `R(F,L)`.

11. La prueba mutacional restaura con `git checkout -- tests/n8n/harness.sh` (`plan.md:171`), lo que puede borrar cambios preexistentes del usuario. Corrección: ejecutar la mutación en un worktree temporal o guardar/restaurar exactamente el contenido y modo iniciales.

CRITICA: OBJECIONES
