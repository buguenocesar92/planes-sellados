**Crítica del plan `aserciones-vendor-r3`**

Revisé las referencias contra el código. Todas están bien:
- `SKILL.md:232`
- `scripts/verificar.sh:182` y `:246-249`
- `tests/verificar-aserciones-vendor.bats:17,23`
- `comprobar-entrega.sh:38` y `:180-186` de la rama
- `:179` de la copia instalada

`_menciona_escaner` (copia instalada, `comprobar-entrega.sh:49-53`) también acepta `universal-pattern-detector --with-semgrep --todo .` como escáner corrido. El test `sa-doc` falla hoy y pasa tras el paso 3, porque la línea 232 ya contiene `SIN EVIDENCIA).`. Aun así, quedan estas objeciones:

1. **La «regla de evidencia» no se puede comprobar después y llega tarde.** La prueba `awk | grep -nE "$P"` corre *después* de que el `verificar.sh` instalado ya anotó el bloque con `exit=0`, y no deja rastro. Si encuentra una coincidencia, el bloque contaminado ya está en `verificacion.txt`, que es de solo anexar (`SKILL.md:230`). Habría que pasar a un slug r4, que es el mismo defecto que objetó `revision-1.md`. Además, el revisor no tiene cómo saber que esa prueba se hizo.
   **Corrección:** registrar todas las verificaciones con el `verificar.sh` **de la rama**, que ya trae la regla:
   `env -C /home/cesar/ai-worktrees/config-claude-aserciones bash skills/minimax-con-arquitecto-claude/scripts/verificar.sh aserciones-vendor-r3 …`
   Su espejo usa la misma ruta de estado (`scripts/verificar.sh:128-129`, «la misma que calcula comun.sh:iniciar»). Así, un caso sin evidencia queda anotado solo como `exit=66`, con el código que se revisa. Con eso la «regla de evidencia» manual sobra o queda como respaldo. En «Reglas para el constructor», cambiar `$S/verificar.sh` por esa ruta en todos los comandos de verificación (rojo, verde, Tareas 2 y 3, pasos 1 a 4 de la Tarea final).

2. **El texto nuevo de SKILL.md describe un estado que deja de existir apenas se instale la rama.** El paso 3 de la Tarea 1 agrega: «Si la compuerta instalada aún no trae esa exención, pide `universal-pattern-detector --with-semgrep --todo .`». Ese SKILL.md se instala junto con `comprobar-entrega.sh:180-186`, que ya trae la exención. Una vez instalado, esa frase no puede cumplirse nunca. Además deja escrito, en la documentación oficial de la skill, cómo satisfacer una compuerta con un escaneo que no cubre el diff.
   **Corrección:** quitar la oración condicional y dejar solo la exención: «Excepción para universal-pattern-detector cuando el diff no trae archivos que lea: el plan declara `## Sin universal-pattern-detector: <motivo>` (regla 5 de `comprobar-entrega.sh`); correrlo con `--todo .` no es evidencia sobre el diff.» Ajustar `sa-doc` a esa línea: mantener los `grep` de `Sin universal-pattern-detector:`, `no es evidencia sobre el diff` y `SIN EVIDENCIA)`, y buscar `--todo .` en vez del comando completo. El uso de `--todo .` en *este* slug queda justificado solo en este plan (Diagnóstico y `## Fuera de alcance`), que ya lo hace.

3. **El paso 2 de la Tarea final exige una cabecera literal que puede detener la entrega por formato.** El plan pide `Alcance:  diff contra b58f9d5d8c01 · N archivos analizados`, con dos espacios y un hash de 12 caracteres, y la regla «si sale distinto de lo esperado… PARA». Una diferencia de espacios o de largo del hash obliga al constructor a escribir `bloqueo.md` aunque la evidencia sea válida.
   **Corrección:** el criterio queda en «una línea `Alcance:` con `N archivos analizados` y N > 0, `Hallazgos: 0 ALTO`, `exit=0`». La base `b58f9d5` queda como dato informativo, no como condición para parar.

4. **Las instrucciones del paso 3 de la Tarea 1 son redundantes y pueden confundir a un ejecutor literal.** Después del bloque hay dos paréntesis seguidos: uno que repite los textos que busca `sa-doc` y otro que dice que va «pegado al final de la línea». Un implementador sin criterio podría copiar también los paréntesis.
   **Corrección:** dejar una sola instrucción antes del bloque: «Anexar al final de la línea 232, tras un espacio y sin salto de línea, exactamente el contenido del bloque (sin las vallas)», y quitar los dos paréntesis de después.

5. **La Tarea 3 no verifica nada que pueda fallar con esta entrega.** Repite `grep` de textos que la Tarea 1 no toca y `documentacion-patrones.bats`, que la Tarea 2 ya corre completo. Es un bloque verde más sin valor, y además suma una `## Tarea 3` que la regla 4 obliga a registrar.
   **Corrección:** quitarla, o integrar esos `grep -qF` como asserts dentro de `sa-doc`, para que queden en un test versionado y no en un comando suelto.

CRITICA: OBJECIONES
