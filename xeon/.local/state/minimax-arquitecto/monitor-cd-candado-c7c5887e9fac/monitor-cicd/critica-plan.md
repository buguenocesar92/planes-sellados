**Objeciones bloqueantes**

1. **Sección: Tarea 1 `.github/workflows/ci.yml`, Tarea 2 `tests/test_cicd.py`, README y macro `PYTEST`**  
   **Qué está mal:** el plan contiene entidades HTML en lugar de operadores/redirecciones reales: `&amp;&amp;` en la expresión de `runs-on`, en el README y en el comando `PYTEST`; `&gt;&gt;` en los stubs de `git`, `docker`, `curl` y `avisar`; y `&lt;filtro&gt;` como filtro de `gh api`. Si el implementador copia literal, el workflow no funcionará (`&amp;&amp;` no es el operador de GitHub Actions), los stubs generarán scripts bash inválidos (`&gt;&gt;` no es `>>`) y los comandos de verificación fallarán. Además, `test_workflow_ci` solo hace comprobaciones de subcadenas, por lo que podría pasar con un YAML malformado que contenga `&amp;&amp;`.  
   **Corrección exacta:** sustituir todas las entidades por los caracteres reales: `&&`, `>>`, y en `scripts/cd-desplegar.sh` usar el filtro jq real especificado (`.check_runs | map(.conclusion) | if length == 0 then "pendiente" elif any(. == null or . == "cancelled") then "pendiente" elif all(. == "success" or . == "skipped") then "verde" else "rojo" end`). Añadir a `test_workflow_ci` una validación real del YAML, por ejemplo `yaml.safe_load`, y una aserción de que la expresión contiene `&&` literal, no entidades.

2. **Sección: Tarea 2, fixture `cd` de `tests/test_cicd.py`**  
   **Qué está mal:** la fixture siempre fija `"CD_REPO": str(RAIZ)` en el entorno. Por tanto, ningún test ejercita el valor por defecto de `CD_REPO` (directorio padre de `scripts/`), que es exactamente el que usará la unidad systemd, ya que `xeon-monitor-cd.service` no define `CD_REPO`. Un script con el default roto pasaría toda la suite.  
   **Corrección exacta:** eliminar `CD_REPO` del entorno por defecto de la fixture, o añadir un test específico con `CD_REPO` sin definir, y verificar que el script usa `RAIZ` (el directorio raíz del repo) para `fetch`, `merge` y `docker compose`. Ajustar las aserciones existentes si es necesario.

3. **Sección: Tarea 2, test `test_consulta_ci_con_la_cuenta_personal`**  
   **Qué está mal:** el test solo comprueba que el token simulado no aparece en las líneas de aviso (`_avisos(log)`), pero no comprueba que no aparezca en la salida estándar, stderr ni en el log completo. Un script que haga `echo "$tok"` o active `set -x` podría filtrar el token y el test seguiría pasando, violando el requisito de seguridad «`tok` nunca se imprime».  
   **Corrección exacta:** añadir aserciones de que el token simulado (`token-falso-xyz`) no esté en el texto completo de `log`, ni en `r.stdout`, ni en `r.stderr`.

**Sugerencias:**

- Añadir un test para el fallo de `git fetch`: debe salir con 1 y no emitir aviso.
- Añadir un test que verifique que no hay `sleep` después del último intento de salud.
- Añadir un test para el fallo de `gh auth token` o de `gh api`: debe salir con 1 y no emitir aviso.
- Considerar validar, en `test_workflow_ci`, que la URL remota de `origin` coincide con `CD_GH_REPO` antes de desplegar, para evitar un origen mal configurado.
- Comprobar que `shellcheck` esté instalado en el entorno de verificación; si no, definir su instalación o usar una imagen que lo incluya.

CRITICA: OBJECIONES
