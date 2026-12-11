## Crítica del plan `shlink-kit-r4`

Comparé el plan con el código y el diagnóstico se sostiene:

- **Causa A, confirmada.** `tests/env_example.bats:7,23,28` todavía lee `$RAIZ/.env.example`. El test 2 (`:11`) pasa sin probar nada, porque `2>/dev/null` oculta que la raíz ya no tiene compose. Las líneas 13 y 17 de `tests/deploy.bats` exigen `deploy/.env.example` y que no quede copia en la raíz. En la raíz no hay `.env.example`; solo existe `deploy/.env.example`.
- **Causa B, confirmada.** `.github/workflows/ci.yml:16` instala solo `bats shellcheck`. Sin `age-keygen`, `tests/ayudante.bash:61-62` devuelve 1.
- **El rojo de la tarea 1 es correcto.** Con el archivo actual fallan el 1, el 4 y el 5: `grep` sobre un archivo que no existe deja la salida no vacía. El 2, el 3 y el 6 pasan, así que el comando sale con 1.
- **El verde de la tarea 1 se sostiene.** Todas las variables `${…}` de `deploy/compose.yaml` y `deploy/compose.bootstrap.yaml` están declaradas en `deploy/.env.example`: `POSTGRES_HOST`, `DB_NAME`, `POSTGRES_USERNAME`, `POSTGRES_PASSWORD`, `DB_SSLMODE`, `DB_SSLROOTCERT`, `SUPABASE_*`, `LINKS_HOST`, `PANEL_HOST`, `TRUSTED_PROXIES` e `INITIAL_API_KEY`. Todas van sin valor, así que los tests 4, 5 y 6 terminan con `grep` en estado 1, que es lo esperado. `scripts/check-env.py:96` ya lee `deploy/.env.example`.
- **No hay problemas con `set -uo pipefail`.** Lo activa `ayudante.bash:5`. `vars=$(grep … | sed | sort -u)` falla cerrado si no hay coincidencias, y no hay variables sin definir.
- **El test de la tarea 2 es correcto.** Hoy falla porque `inst` queda vacío. Con el cambio, la línea 16 cumple la regex `…[[:space:]]age$`, la línea 32 cumple `run: bats tests/`, y 16 es menor que 32.
- **`verificar.sh` acepta lo que pide el plan.** Admite `final` varias veces (solo anexa), `--rojo` va en la posición correcta y se puede llamar con `env -C $W`.
- **Seguridad:** no veo vectores nuevos. El workflow mantiene `permissions: contents: read` y no se agregan secretos ni pasos con entrada externa.

### Observaciones (no bloquean)

1. **En la tarea final, la verificación de `shellcheck` no comprueba nada.** El plan no toca `tests/ayudante.bash`. Conviene reemplazarla por la misma verificación que corre la CI (`ci.yml:19-20`):
   `env -C $W bash $S/verificar.sh shlink-kit-r4 final 'shellcheck -S style -x $(find scripts ops tests -type f \( -name "*.sh" -o -name "*.bash" \))'`
2. **El test de `tests/ci_workflow.bats` solo comprueba el texto del YAML.** No garantiza que `age-keygen` quede disponible en el runner. El plan ya lo reconoce: lo que cierra el plan es la CI de GitHub en verde. Si se quiere que una falla de instalación se vea al tiro, se puede agregar `&& command -v age-keygen` al final de la línea `run:` del paso de instalación. El test seguiría pasando, porque la regex permite texto después de `age ` (`[[:space:]]`).

CRITICA: SIN_OBJECIONES
