**Revisión del arnés que veta gemini como crítico (ronda 1)**

La implementación cumple el plan. No encontré cambios que hacer.

**Lo que hace el código**
- `gemini_critico_vetado` y `_gemini_veto_registrar` están en `criticos.sh`, igual que en el diseño.
- La lista `CRITICO_GEMINI_CREDENCIALES` va después de `CRITICO_GEMINI_ARCHIVOS` y solo compara los archivos de credenciales.
- En `_validar_entorno` (`claude-arquitecto.sh:71`) la guarda corta `criticar`, y también `sellar` cuando la crítica no está apagada. Usa `if`, no `&&`, como pedía el plan.
- `criticar_plan` tiene la segunda defensa justo después de `mkdir -p "$STATE" "$WORK"`: avisa por stderr, lo anota en el log de consultas, escribe `ninguno` y devuelve 1.
- Los comentarios de `criticos.sh` (líneas 2, 37 y la de `criticar_plan`), de `claude-arquitecto.sh` (líneas 10 y 40) y de `criticos.bats:2` están al día.
- `SKILL.md` solo cambia en las líneas 60 y 300. Incluye el resultado `vetado` después de `sesion-minimax` y la mención a `vetos-gemini.log`.

**Tests**
- El mock de `getent` está en el `setup` de los dos archivos y apunta a un home inexistente. Así ningún test lee el `~/.gemini` de quien los corre.
- gv1 a gv5 tienen los nombres literales del plan, van en orden y tienen las aserciones pedidas.
- gv3 cubre todos los casos del plan: lista sin gemini, nombre parecido pero distinto, `settings.json` idéntico que no veta, copia idéntica de la credencial que sí veta, enlace simbólico sin y con credenciales, y `getent` que falla (veta).
- `csg3` cambió de nombre sin tocar su cuerpo.
- Cada test comprueba el comportamiento: código de salida, mensaje con el prefijo de `die`, que no se creó estado, que `agy` no se llamó y el log de vetos. No se limita a buscar textos.

**Verificaciones (contrastadas con el diff)**
- **Fase roja:** los 5 tests fallan. En gv3 falla con 127 porque la función todavía no existe, que es un rojo válido. El commit de tests (6d8a857) solo toca tests.
- **Verde:** pasan gv1 a gv5, los 60 tests de los tres archivos del plan y `shellcheck`. Después de cada commit el árbol de trabajo queda limpio.
- **Final:** la suite completa da 479 ok con `carga-segura`. `red-team-fuzzer` y `universal-pattern-detector` dan 0 hallazgos.
- `universal-pattern-detector` analizó 0 archivos: sus reglas no cubren `.sh` ni `.bats`. Salió 0 y no lo cuento como falla de MiniMax, pero ese escáner no dice nada de este cambio.

**Alcance y seguridad**
- El commit 5a0a904 toca solo `SKILL.md`, `claude-arquitecto.sh` y `criticos.sh`, los tres archivos permitidos.
- `cmp -s` compara sin imprimir contenido. El log de vetos guarda solo la fecha y el nombre de la carpeta del repo.
- No hay secretos en el diff ni nada fuera de alcance.
- El mensaje de depuración que se agregó en gv2 (`|| { echo "$output"; return 1; }`) es inofensivo.

**Pendiente según el propio plan:** la guarda no protege a ninguna sesión hasta que el cambio se mergee a `main` y se instale en `~/.claude/skills`.

VEREDICTO: APROBADO
