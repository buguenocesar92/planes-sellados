**Revisión ronda 1 — estado-entidad**

Contrasté el diff con el plan sellado sin ejecutar nada. Hay un defecto de corrección; el resto cumple.

## Cambios requeridos

1. **`estado-entidad/estado-entidad:85-91` (`ee_local`, bucle de `sin_publicar`) — una rama sin publicar puede desaparecer en silencio.**
   - **Qué está mal:** el bucle lista con `for-each-ref --format='%(refname:short)'` y luego reconstruye `refs/heads/$b`. Si la rama comparte nombre con un tag (rama `v1.2` y tag `v1.2`, típico en ramas de release) o choca con `refs/remotes/<b>/HEAD`, git devuelve `heads/v1.2`. El script consulta entonces `refs/heads/heads/v1.2`, `rev-list` falla y el `|| continue` descarta la rama.
   - **Consecuencia:** el repo sale `limpio`/`AL_DIA` con commits sin publicar. El contrato de la Tarea 2 pide «cada `refs/heads/*`» medido con `rev-list --count refs/heads/<b>`.
   - **Corrección exacta:** iterar el ref completo y derivar el nombre por prefijo. Añadir `ref` a los `local` de la función.
     ```bash
     while IFS= read -r ref; do
       [[ "$ref" == refs/heads/* ]] || continue
       b="${ref#refs/heads/}"
       n="$(git -C "$c" rev-list --count "$ref" --not --remotes=origin 2>/dev/null)" || continue
       [[ "$n" =~ ^[0-9]+$ ]] || continue
       (( n > 0 )) || continue
       sp="$(jq -c --arg b "$b" --argjson n "$n" '. + [{rama:$b,adelante:$n}]' <<<"$sp")"
     done < <(git -C "$c" for-each-ref --format='%(refname)' refs/heads)
     ```
   - **Restricciones:** no tocar los tests sellados; la suite sigue en 31 y el orden de `for-each-ref` no cambia.
   - **Verificación a registrar de nuevo con `verificar.sh`:** tarea 2 (`test-local.bats`, 5 `ok`) y los finales 1 (31 `ok`), 2 (shellcheck), 5 (alcance) y 6 (bits). Commit local solo de `estado-entidad/estado-entidad` más `verificacion.txt`.

## Lo que sí cumple

- **Tests y stubs:** los cinco `.bats`, `ayudante.bash` y los stubs `gh`/`curl` son idénticos a los del plan.
- **Contratos:** cabecera en el orden exigido, con la neutralización de fsmonitor como primer `export`. `ee_api`, `ee_ci`, `ee_prs`, `ee_release`, `ee_despliegue`, `ee_salud`, los tokens de `falta` y las salidas 0/1/2/3 siguen el contrato; un 403, vacío, cancelado o sin token nunca da verde.
- **Seguridad:**
  - Entidades: el token sale siempre de `gh auth token --user <cuenta>`, nunca de `auth switch` ni del entorno, y la caché va separada por entidad.
  - SSRF: la URL de salud solo viene de la configuración validada, con `--proto =https` y sin seguir redirecciones.
  - Secretos: el token no llega a caché, logs ni Telegram, y no hay secretos en el código.
  - Telegram: el resumen solo lleva nombres, conteos y estados.
- **`verificacion.txt`:** coincide con lo esperado. Línea base 143/143 igual al final, verdes 7/5/8/7/4, final 31/31, shellcheck, alcance de 9 archivos y bits con exit 0. `universal-pattern-detector` analizó 0 archivos porque no cubre shell: no es evidencia a favor ni en contra.

## Observaciones no bloqueantes (para el arquitecto, no para MiniMax)

- **Orden TDD roto en tareas 1 y 3:** hay un rojo inválido (`tarea=1 rojo=1 exit=0`) y un rojo parcial en la 3, porque el código se escribió antes. MiniMax lo declaró y registró después los rojos válidos (7/7 y 8/8 fallando).
- **Hueco del plan en `ee_prs`:** «Fuera de alcance» dice que más de `EE_MAX_PRS` PR «se reporta NO_VERIFICADO», pero el contrato de la Tarea 3 no lo pide y la API de `pulls` no trae total. Hoy se listan los primeros 20 con `estado:"OK"`. No produce falso verde (cada PR listado ya genera un token), pero el conteo queda truncado sin aviso; cerrarlo exige replan con test.
- **Hueco de cobertura:** la corrección del ítem 1 queda sin test de regresión porque el plan fija la suite; conviene añadir en un replan el caso rama + tag homónimo.
- **Dato menor:** el log de construcción dice 380 líneas y el script commiteado tiene 411; no afecta la verificación.

VEREDICTO: CAMBIOS
