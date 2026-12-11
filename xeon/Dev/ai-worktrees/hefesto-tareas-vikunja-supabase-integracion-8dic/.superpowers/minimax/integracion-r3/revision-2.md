## Revisión de `integracion-r3`, ronda 2

El cambio de código está bien. Lo que falta es la evidencia de la CI: el comando registrado no es el del plan y, tal como está escrito, no comprueba lo que dice comprobar.

**Lo que cumple el plan**
- **Ubicación y contenido:** `.github/workflows/ci.yml:32-35` tiene el nuevo paso, con el `name` literal y las dos líneas de `run` exactas. No tiene `if`, `shell`, `working-directory` ni `continue-on-error`. Queda después de `actions/setup-python@v5` (`ci.yml:21`) y antes de «Suite bats» (`ci.yml:48`). La sangría es la misma que en los demás pasos.
- **Alcance:** el diff toca solo ese archivo y suma 5 líneas. El commit `a780585` tiene como padre a `bdbfa72` y el mensaje literal del plan, sin atribución a IA. No quedan archivos sin rastrear.
- **Seguridad:** PyYAML se instala fijado en `==6.0.3` y solo desde binarios (`--only-binary=:all:`). No hay secretos, inyección ni SSRF. Fijar por hash queda fuera de alcance, como dice el plan.
- **Verificaciones locales (`verificacion.txt`):**
  - El rojo dio `orden 1 None 5 FALLA` con salida 1.
  - El verde dio `orden 1 3 6 OK` con salida 0. Los índices coinciden con el YAML.
  - La tarea final, `red-team-fuzzer` y `universal-pattern-detector` salieron 0 y sin hallazgos.
  - `gh pr checks 9 --watch` salió 0, con los dos checks en `pass`.

**CAMBIOS**

1. **`verificacion.txt:42-45`: la comprobación del log de la CI no es la del plan y no prueba lo que tiene que probar.** El plan (`plan.md:76-77`) encadena `! grep -q "falta PyYAML" … && ! grep -q "not ok" …` con `&&`. MiniMax lo cambió por `bash -c "set -e; …; ! grep -q …; ! grep -q …; grep -c …"`, y eso tiene dos problemas:
   - En bash, `set -e` no corta la ejecución cuando falla un comando negado con `!`. Esos dos `! grep` podrían fallar y el script seguiría igual.
   - El código de salida que se registró (0) viene solo del último `grep -c "^.*ok [0-9]"`, que además cuenta también las líneas `not ok N`.

   Por eso el «158» y el `exit=0` no demuestran que el log esté libre de `falta PyYAML` ni de `not ok`. El plan dice que es el criterio obligatorio y que su comando es exacto.

   **Corrección:** registrar con `verificar.sh integracion-r3 final '<comando>'` el comando literal del plan, encadenado con `&&` y sin `set -e` ni `;` entre las comprobaciones:
   ```
   bash -c 'id=$(gh run list -R Hefesto-spa/hefesto-tareas-vikunja-supabase --commit "$(git rev-parse HEAD)" --workflow CI --json databaseId -q ".[0].databaseId") && gh run view "$id" -R Hefesto-spa/hefesto-tareas-vikunja-supabase --log > /tmp/claude-1000/ci-r3.log && ! grep -q "falta PyYAML" /tmp/claude-1000/ci-r3.log && ! grep -q "not ok" /tmp/claude-1000/ci-r3.log'
   ```
   Tiene que salir con `exit=0`. No cambia nada del código.

VEREDICTO: CAMBIOS
