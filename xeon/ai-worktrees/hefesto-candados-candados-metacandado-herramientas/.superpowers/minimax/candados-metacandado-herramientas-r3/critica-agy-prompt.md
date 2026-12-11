Actúa como crítico de un plan de trabajo (arquitectura de software). El plan a revisar está en
`.superpowers/minimax/candados-metacandado-herramientas-r3/plan.md`, dentro de este repositorio (un paquete de
tests en PHP: candados de seguridad que se heredan a otros sistemas; entidad Hefesto, sin datos de clientes).

Contexto para que noixes el plan por cosas que son correctas: las tareas de este plan **ya están construidas y
fusionadas** (PR #18, v0.3.0). Este slug no escribe código: verifica el HEAD contra las reglas del plan y registra
la evidencia de cada verificación con `verificar.sh`. El rojo de cada tarea se reproduce de forma reversible
(dejando el archivo de la tarea en su versión anterior) y después se restaura.

Revisa y objeta, en este orden:
1. Si cada tarea tiene criterios de aceptación completos y verificables con el comando que el plan indica.
2. Si los comandos de verificación están bien escritos para el formato del constructor
   (`bash $S/verificar.sh <slug> <tarea|final> '<comando>'`), son reproducibles y no contradicen lo que el plan
   dice en otras partes.
3. Si hay contradicciones internas, pasos imposibles o requisitos que no se pueden cumplir en el estado actual del
   repositorio. Ojo con estos tres hechos del estado actual, que son correctos y no hay que objetar:
   - el PR #18 está fusionado y su rama avanzó después (trajo `develop`), así que el head del PR (`ce47d11`) es
     descendiente del HEAD del carril (`731fead`) y no son el mismo SHA;
   - el repo no versiona `composer.lock`, así que el CI resuelve dependencias fresco en cada corrida;
   - los escáneres `red-team-fuzzer` y `universal-pattern-detector` calculan su diff por defecto contra
     `merge-base HEAD origin/develop`, que con el carril ya fusionado es el propio HEAD, por eso el plan les pasa
     `--base 5adde84`.
4. Si algo del plan queda fuera de alcance o sin comprobar, o si el plan exige algo que la evidencia no puede
   acreditar.

No modifiques ningún archivo. Devuelve una lista numerada de objeciones concretas (sección del plan, qué está mal y
la corrección exacta que esperas) y termina con una línea exacta: `SIN_OBJECIONES` si el plan está listo para
ejecutarse, o `OBJECIONES` si hay algo que corregir antes.
