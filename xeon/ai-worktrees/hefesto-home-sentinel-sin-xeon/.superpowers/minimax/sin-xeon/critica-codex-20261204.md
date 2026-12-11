# Crítica de Codex (gpt-5.6-luna, codex exec -s read-only), 2026-12-04, veredicto literal

1. **Dependencia no declarada: PyYAML.**  
   `plan.md:104,113-145` usa `python3 -I ... import yaml`, pero el job `scripts` solo instala `bats` y `shellcheck` (`.github/workflows/ci.yml:134-143`). La dependencia aparece en `deploy/pyproject.toml`, no en ese job. En un runner limpio puede fallar antes de probar el cambio.  
   **Corrección:** instalar/verificar `python3-yaml` en el job `scripts`, o reemplazar el parser por una herramienta ya garantizada.

2. **La verificación remota falla por `$S` no exportada.**  
   `plan.md:297` ejecuta dentro de `verificar.sh` `bash $S/ci-github.sh`. La asignación `S=...` solo existe en el shell padre; `verificar.sh` ejecuta el comando mediante `bash -c` (`verificar.sh:111-115,175`), donde `S` queda vacía. Intentará abrir `/ci-github.sh`.  
   **Corrección:** usar la ruta absoluta dentro del comando o exportar `S` explícitamente.

3. **El test de forks no prueba el comportamiento que afirma.**  
   `plan.md:125-127` solo comprueba que desaparezca una cadena concreta. Un constructor podría sustituirla por otra condición que siga saltando PRs de forks.  
   **Corrección:** parsear el YAML y exigir que los jobs `servicios`, `deploy`, `web` y `scripts` no tengan `if`; comprobar semánticamente el `if` de `gate`.

4. **El parser de jobs sigue omitiendo IDs válidos.**  
   `plan.md:241-242` cambia el patrón a `[a-z_-]+`, pero `scripts/tests/ci_workflow.bats:13-15` sigue excluyendo dígitos. Un job como `lint2` no entraría en el conteo ni en la lista esperada.  
   **Corrección:** usar `[a-z0-9_-]+` o, preferiblemente, parsear `jobs` con YAML.

5. **`CI listo` puede pasar con resultados vacíos.**  
   El bloque propuesto en `plan.md:204-213` hace `for r in $RESULTADOS`; si la expresión produce una cadena vacía, el bucle no ejecuta ninguna iteración y termina en éxito. Los casos de `plan.md:150-163` nunca prueban vacío ni cantidad incorrecta.  
   **Corrección:** rechazar `RESULTADOS` vacío y verificar exactamente cinco resultados; añadir casos de prueba para vacío y estados desconocidos.

6. **Hay referencias de diagnóstico que no coinciden con el código real.**  
   `plan.md:27` afirma que `deploy` ejecuta `docker compose config`, pero `.github/workflows/ci.yml:69-102` solo contiene el comentario y pasos de `uv`, shellcheck, mypy y pytest; no existe ese comando. Además, `plan.md:53` sitúa el comentario de VMs en `ci.yml:125-126`, cuando está en `ci.yml:123-124`, y `ci_workflow.bats:51-54` debería ser `:50-53`.  
   **Corrección:** corregir las afirmaciones y referencias, o añadir explícitamente el paso si `docker compose config` forma parte de la intención.

CRITICA: OBJECIONES
