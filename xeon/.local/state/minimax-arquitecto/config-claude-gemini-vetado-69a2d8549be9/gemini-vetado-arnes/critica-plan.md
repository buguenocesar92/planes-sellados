## Crítica del plan `gemini-vetado-arnes`

Contrasté el plan con el código del worktree. Casi todas las referencias son correctas:

- **`criticos.sh`:** `:2`, `:37-38`, `:47-55`, `:687-690`, `:692-694` (el texto «se sella igual con AVISO» existe) y `:695-735`, con `mkdir` en `:704` y `CRITICO_NOMBRE` en `:705`.
- **`claude-arquitecto.sh`:** `:10`, `:40`, `:62-90`, `:70`, `:610`, `:1341`, `:1354-1357`, `:1364` y `:1373`.
- **`comun.sh`:** `die` está en `:9` y antepone `claude-arquitecto: `.
- **Tests:** `criticos.bats:79/103/634` y `critico-gemini-copia.bats:17/64`, que define `T` antes de `:64`. `SKILL.md:60` contiene `sesion-minimax` y «gemini solo pidiéndolo»; `:300` repite esa frase.
- **Entorno:** `aislar_entorno` borra `ARQ_GLOBAL` y `XDG_STATE_HOME`, así que la ruta `$XDG_STATE_HOME/minimax-arquitecto/vetos-gemini.log` de gv1 es exacta. `.superpowers/` está en `.gitignore`, de modo que el `git status` limpio es verificable. `~/bin/carga-segura` existe. `planificar` (`:1299-1333`) no llama a `criticar_plan`.

Recorrí a mano los cinco tests. Los cinco quedan en rojo antes de la guarda:

- **gv1 y gv2:** sin el marcador de datos de cliente, los críticos se omiten y salen con 6, no con 1.
- **gv3:** la función no existe y la llamada sale con 127.
- **gv4:** sale con 6 y en `consultas.log` queda `datos-cliente`, no `vetado`.
- **gv5:** los textos viejos siguen y `agy-token-vuelta` aparece una sola vez en `criticos.sh`.

Con la guarda pasan, y por la razón correcta. El prefijo `claude-arquitecto: ` distingue el corte de `_validar_entorno` del de `criticar_plan`. El caso del symlink a un `.gemini` sin credenciales solo lo puede vetar `realpath`. Los tests que ya usan gemini (t1-t3, csg3, `critico-gemini-copia.bats`) siguen pasando gracias al mock de `getent` con un home inexistente.

Sobre seguridad: `cmp -s` lee el archivo de credenciales real, pero no imprime nada ni lo copia. El log de vetos guarda solo la fecha y el nombre del repo. La salida explícita `ARQ_CRITICA_PLAN=0` sigue funcionando. `gemini_critico_vetado` siempre se llama dentro de un `if`, así que si `getent` falla con `set -euo pipefail` el script no muere: veta, que es fallar cerrado.

Hay tres detalles que no bloquean y que el implementador puede ejecutar tal como están:

1. **Línea de `accion`.** El Diseño dice que `accion` es «la global de `:58`», pero se asigna en `claude-arquitecto.sh:57`; la `:58` es su validación. Corrección: citar `:57`. No cambia lo que hay que hacer.
2. **Mensaje engañoso si salta la defensa en `sellar`.** Si salta la defensa de `criticar_plan` durante un `sellar` (solo pasa si alguien se salta `_validar_entorno`), `claude-arquitecto.sh:1350` imprime «PLAN SIN CRÍTICA: ningún crítico respondió (rc=1)», que no es exacto. Antes ya se imprime «crítica: gemini por el arnés deshabilitado», así que el usuario recibe la causa. Se puede dejar así.
3. **Dos «Por último» en gv2.** gv2 tiene dos pasos que empiezan con «Por último» (el de `repo2` y el de `confirmar`). El orden da igual: `confirmar` muere en `:1373` en los dos repos, y en ambos después de pasar por `_validar_entorno`.

No encontré rutas ni APIs inexistentes, ni tests que pasen con el código mal. Los criterios de aceptación se pueden verificar, y lo que falta respecto del objetivo ya está declarado en «Fuera de alcance».

CRITICA: SIN_OBJECIONES
