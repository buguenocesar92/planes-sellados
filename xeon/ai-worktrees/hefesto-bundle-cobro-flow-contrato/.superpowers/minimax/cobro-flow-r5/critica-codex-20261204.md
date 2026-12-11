# Crítica Codex (codex exec -s read-only), 4-dic — veredicto literal

No ejecuté tests ni accedí a red. Objeciones:

1. **Los comandos usan `$S` sin definirlo.** El plan exige definirlo en el mismo shell (`plan.md:36`), pero las verificaciones lo invocan directamente (`plan.md:40-42,46,58`). Tal como están, pueden expandir a una ruta inválida.  
   Corrección: anteponer `S=/home/.../scripts; bash "$S/verificar.sh" ...` en cada comando.

2. **Las verificaciones de herramientas opcionales fallan si no están instaladas.** `test -x ... && carga-segura ...` (`plan.md:49-50`) exige código 0, pero no hay instalación, versión ni precondición verificable.  
   Corrección: fijar instalación/versiones y comprobarlas antes, o registrar ausencia como bloqueo, nunca como verificación verde.

3. **El secreto queda expuesto a código controlado por el PR.** El workflow corre en `pull_request` (`.github/workflows/ci.yml:3-7`) y después ejecuta `tests/n8n/fixture_registro.sh` del checkout del PR con credenciales (`:76-88`). Un PR puede modificar ese script y exfiltrar el token. El riesgo se declara aceptado, pero no cubierto (`plan.md:64-65`).  
   Corrección: mover la comparación a `workflow_run`/flujo confiable, ejecutar el script desde el commit base y usar una credencial limitada mediante una integración confiable.

4. **El instalador de gitleaks no está verificado por checksum.** Descarga y ejecuta un tarball remoto (`.github/workflows/ci.yml:31-37`), mientras el test solo fija SHAs de Actions (`tests/estaticos/ci-n8n.bats:61-69`).  
   Corrección: verificar checksum o firma del binario y añadir una aserción de integridad.

5. **`flowOrder` inválido sigue dejando una ruta de bloqueo.** La guardia solo exige que exista (`01-flow-procesar.json:91`); luego se castea a `bigint` en la clave canónica (`:140-142`) y en el pago (`:209-211`). El propio plan lo excluye (`r3/plan.md:674-676`), sin test de rechazo.  
   Corrección: validar que sea un entero exacto antes de esas consultas, cerrar el evento como rechazado y añadir casos decimal, texto y nulo.

6. **Estado ausente o nulo no está cubierto.** La guardia no exige `status` (`01-flow-procesar.json:91`), y la clave canónica concatena un valor nulo (`:140-142`), pudiendo producir `external_event_id` nulo y evitar la deduplicación. Los tests solo cubren `5`, `"2.5"` y `2.4` (`tests/n8n/95_contrato_flow.bats:132-147`).  
   Corrección: rechazar antes de «Clave canónica» los estados ausentes/nulos y probarlos explícitamente.

7. **Hay una espera fija que no demuestra el comportamiento final.** La prueba duerme tres segundos después de detectar la alerta (`tests/n8n/95_contrato_flow.bats:79-89`); una provisión tardía puede hacer pasar una aserción prematuramente o introducir flakiness.  
   Corrección: esperar una señal terminal de la ejecución o sondear hasta un estado estable con timeout.

8. **La prueba del arnés solo busca texto y no demuestra el orden real.** `fixture-registro.bats:31-35` comprueba que existan las cadenas de checksum y de fixture, pero pasaría si el checksum estuviera después de migrar o en una rama inalcanzable.  
   Corrección: verificar el orden de las instrucciones o ejecutar un arnés falso que registre que la comprobación ocurre antes de `migrar`.

9. **La comparación de fixture no verifica permisos del origen.** `fixture_registro.sh:34-46` compara hashes de contenido, pero no el modo ejecutable de `bin/migrar`; la prueba solo comprueba el modo local (`fixture-registro.bats:25-29`).  
   Corrección: comparar también los modos de archivo mediante `git ls-tree` y añadir un caso de cambio de permisos.

10. **El gate de CI puede aceptar TAP incompleto.** Solo cuenta 18 líneas `ok` y cero `not ok` (`.github/workflows/ci.yml:116-121`), sin exigir `1..18` ni el conjunto exacto de nombres. Un `correr.sh` alterado podría imprimir 18 líneas válidas sin ejecutar la suite.  
    Corrección: exigir el plan TAP `1..18` y comparar los 18 nombres esperados, además del código de salida de Bats.

CRITICA: OBJECIONES
