Revisé el plan contra el código: `ci-github.sh`, `copilot2.sh`, `ESTADO.md`, `sin-xeon/verificacion.txt`, la crítica r2 anterior y el reflog del worktree. Lo técnico está bien: el bloque `ci-listo` lleva `permissions: {}`, el CI no usa secretos y no hay riesgo nuevo de inyección, IDOR, SSRF ni secretos. El `ci-sin-xeon.bats` del plan coincide en números de línea con la evidencia del rojo (líneas 19, 32, 44, 65 y 70 de `sin-xeon/verificacion.txt`). Ahora el worktree está detached en `bec4ed05`, como el plan prevé. Las objeciones están en la ejecución de r2:

1. **Cita una sección «Retomar» que no existe.** `plan.md:449`, `:455` y `:456` dicen que los timeouts y el `verificacion.txt` viejo quedaron «incorporados en Retomar», pero el plan no tiene esa sección. El timeout de las finales locales no aparece en ninguna parte (ver objeción 4).
   **Corrección:** cambiar «Retomar» por «MODO r2» en esas tres líneas y agregar de verdad en MODO r2 lo que se da por incorporado.

2. **Se contradice sobre quién construye.** `plan.md:3-4` («Por eso construye MiniMax») y `plan.md:102` («Constructor: **MiniMax** (`minimax-construye.sh`)») chocan con `plan.md:13` («nadie implementa… No se usa… `minimax-construye.sh`»). Quien siga el plan al pie de la letra puede lanzar `minimax-construye.sh`.
   **Corrección:** en `:3-4` y `:102` poner «r2: nadie construye; el autor del diff fue sonnet (ronda `sin-xeon`); el ARQUITECTO solo registra evidencia; prohibido `minimax-construye.sh`». Las restricciones de `:104-118` quedan como límites del ARQUITECTO en r2.

3. **La revisión con Copilot cuenta 2 no tiene comando ni criterio.** `copilot2.sh` pide `<worktree> <archivo-prompt> <salida> [rutas-extra…]` (`copilot2.sh:2,10`). Revisa `git archive HEAD` (`:14`), así que solo sirve después del paso 0. Además, `<salida>` tiene que quedar en el directorio de estado del slug como `revision-N.md` (`:7`). El plan no dice qué prompt usar, qué rutas extra pasar, dónde escribir la salida, qué línea de veredicto se espera (el script busca `REVISION: …`, `:27`) ni qué pasa si rechaza. Como no se usa `revisar`, tampoco dice cómo se cierra.
   **Corrección:** agregar al final de MODO r2 un paso literal:
   `bash ~/Dev/reports/personal/herramientas/copilot2.sh /home/cesar/ai-worktrees/infra-contabo-sin-xeon <prompt> /home/cesar/.local/state/minimax-arquitecto/infra-contabo-sin-xeon-7ba075b6c510/sin-xeon-r2/revision-1.md .superpowers/minimax/sin-xeon-r2/plan.md`
   - Que se corra con HEAD = `1a7e9b34…`.
   - El prompt pide revisar `git diff bec4ed05..HEAD` contra el plan y terminar en `REVISION: APROBADO` o `REVISION: CAMBIOS`.
   - Si sale `CAMBIOS`, se escribe `bloqueo.md` y se para.
   - Si sale `APROBADO`, se hace el cierre: informe en `~/Dev/reports/personal/infra-contabo-sin-xeon-r2.md` y `avisar-telegram`.

4. **Las finales locales lentas no traen instrucción de timeout.** Los pasos 3 a 5 de «Verificación final» (`plan.md:392-394`) pasan por `carga-segura`, cuya cola puede pasar de la hora. Si cortan `verificar.sh`, queda otro bloque abierto, que es justo lo que obligó a hacer este r2 (`ESTADO.md:3`).
   **Corrección:** en `plan.md:388` agregar: «cada final local con `carga-segura` se lanza en segundo plano con timeout de 7 200 000 ms y de a una; nunca dos `verificar.sh` en paralelo».

5. **Presenta como evidencia una herramienta que no analiza nada.** `universal-pattern-detector` en este repo da «0 archivos analizados»: solo mira `.php`, `.ts`, `.js` y `.py`, y excluye `tests/`. El «0 hallazgos» que cita el Ensayo (`plan.md:418`) no prueba nada sobre `ci.yml` ni los `.bats`.
   **Corrección:** en `:394` y `:418` anotar que ese paso cumple el trámite pero no cubre YAML ni bats, y que la cobertura real de este diff la dan `actionlint` (con shellcheck sobre los `run:`) y `yamllint`.

6. **Hay texto de otro repo.** `plan.md:464` dice «el nombre real del check del job (`Pint + PHPStan + Pest`, en arcop)». Ese check no existe en infra-contabo y el plan no lo usa en ningún lado. Confunde a quien lo ejecuta literal.
   **Corrección:** borrar esa frase.

7. **El empuje no está acotado.** `plan.md:437-438` dice «se empuja sin forzar» y no especifica nada más. Los pre-push del repo pueden correr la suite bats (~35 min), y `--no-verify` está prohibido (`:105`).
   **Corrección:** escribir el comando exacto: `git -C /home/cesar/ai-worktrees/infra-contabo-sin-xeon push origin bugfix/ci-sin-xeon`, en segundo plano con timeout de 7 200 000 ms, sin `--force` ni `--no-verify`. Después hay que esperar a que la cabeza del PR sea igual a HEAD antes del remoto.

8. **El paso 0 no comprueba que funcionó.** Si `git switch bugfix/ci-sin-xeon` falla (`plan.md:428`), el paso 1 lo detecta, pero `ci-github.sh` toma el SHA de `git rev-parse HEAD` (`ci-github.sh:58-63`) y no tiene salvaguarda propia.
   **Corrección:** en la línea remota de `:400` agregar `--sha 1a7e9b34bd4cacf93f1f758c9bf4c70612bf5fd4`, para que la línea remota no dependa del estado del worktree.

CRITICA: OBJECIONES
