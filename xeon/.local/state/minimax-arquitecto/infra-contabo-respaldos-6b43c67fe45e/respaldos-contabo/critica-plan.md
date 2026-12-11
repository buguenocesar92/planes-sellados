**Crítica del plan `respaldos-contabo` (revisión 2)**

Lo contrasté con `roles/respaldos/{files/respaldo,tasks/main.yml,tasks/validar.yml,vars/main.yml,defaults/main.yml,handlers/main.yml,templates/respaldo.timer.j2}`, `group_vars/contabo/vars.yml`, `tests/respaldos.bats`, `tests/respaldos-rol.bats`, `tests/multi-servidor.bats` y `tests/isla-calify.bats`. Las anclas de los reemplazos existen tal como el plan las cita: `respaldo:115-118`, `:257-279`, `validar.yml:165`, `tasks/main.yml:196` y `:348`, y `multi-servidor.bats:100`. El handler `Recargar systemd para los respaldos` también existe. El conteo de 7 opciones `--keep-*` del test del techo cuadra con el script resultante. Bash no estaba disponible en esta sesión, así que no corrí ningún test ni linter: la revisión es leyendo el código. Estas son las objeciones:

1. **El margen de 28 días está mal calculado: un solo forget fallido ya incumple los 30 días publicados.** Caso peor según `defaults/main.yml:84-88` y `respaldo.timer.j2:6-9`:
   - El snapshot del día D sale a las 02:30 (01:30 + 1 h de jitter) y el dato se borra justo después.
   - El snapshot D+28 puede salir a las 01:30. La diferencia con D es menor de 28 días, así que D se conserva.
   - D recién se poda en el forget D+29, que puede correr hasta las 04:30. Son unos 29 días y 2 h.
   - Con un forget fallido (el plan dice que la invariante lo cubre, en `plan.md:51-54`, en el comentario de `validar.yml` y en §6.2), son 30 días y 2 h: **se pasa**.

   **Corrección:** invariante `retencion_dias + bloqueo <= 27` y calify en `retencion_dias: 27`. Hay que actualizar los tests de T2 (pasan 27, 1 y 26+1; fallan 28, 29, 30 y 27+1), el de T3 (`[["calify",27]]`, `RESPALDOS_RETENCION_DIAS=27`), el test de T1 (`--keep-within 27d`), los textos de §6.2, el README y los comentarios del inventario. La alternativa es dejar 28 y borrar la afirmación de que tolera un forget fallido, declarando que un forget fallido sí incumple (no lo recomiendo: es lo publicado al titular).

2. **El plan dice `PLAN_LISTO` con una decisión abierta que cambia su contenido** (`plan.md:31-33`, `:115-116`, `:841-842`). El constructor no puede resolverla y ejecutará los 12 meses para `isla-hefestocotizador` tal cual. Ese cotizador es público, puede guardar datos personales de prospectos, y su retención pasa de ~4 meses a ~1 año sin base declarada (Ley 21.719, minimización).

   **Corrección:** no sellar hasta tener la confirmación de César, anotada en el plan con fecha. Si no llega, dejar el cotizador fuera del cambio. Una forma es declarar `retencion_dias` en el cotizador. La otra es dejar premium en 3 meses y crear un plan nuevo para `isla-control`, con su test.

3. **Los prerrequisitos subestiman el efecto del merge.** El plan dice que «el rol respaldos no se aplica» sin los secretos (`plan.md:86-88`). En realidad, `validar.yml:6-20` hace un `fail` del host en la play, y `respaldos` va antes de `tenants_host`, `borde` e `islas` en `site.yml` (lo confirma `tests/respaldos-rol.bats:62-69`). Con `respaldos_activo: true` en `main` y sin el PR de secretos, **todo `make apply` completo de Contabo aborta** y bloquea los despliegues de islas y borde.

   **Corrección:** fijar el orden de merge como criterio verificable en «Final remoto»: el PR de secretos va mergeado antes. Por ejemplo `git merge-base --is-ancestor <commit del PR de secretos> origin/main`, o una comprobación de que `tests/multi-servidor.bats:126-127` ya lista `"isla-hefestocotizador"` y `"servidor"`. Si no se cumple, el arquitecto no mergea (no basta con «avisar a César»).

4. **Las aserciones sobre mensajes de T2 y T3 pasan aunque el `msg` no nombre lo prometido.** `validar` devuelve toda la salida de `ansible-playbook`. `isla-calify` ya aparece antes en las etiquetas de bucle de tareas previas (por ejemplo `validar.yml:114-123`, `(item=isla-calify)`), y el resultado fallido del bucle incluye el dict `respaldos_repo`, que contiene `"retencion_dias"`. Por eso `*"isla-calify"*"retencion_dias"*` y `*"isla-calify"*"respaldos_hetzner_activo"*` se cumplen aunque el mensaje omita el repo.

   **Corrección:** asertar sobre el `msg`. Por ejemplo, `[[ "$output" == *'"msg": "Repositorio isla-calify: respaldo.retencion_dias'* ]]` para la retención, y `*'"msg": "respaldos_hetzner_activo=true con repos de retención legal (isla-calify)'*` para Hetzner (o `grep -F` de esas cadenas).

5. **`respaldos_bloqueo_dias | default(0) | int` convierte un valor mal formado en 0 sin avisar** (`plan.md:597`). Si el PR #71 lo define como `"7d"` o `"siete"`, el bloqueo cuenta como 0 y la invariante pasa con un bucket que en realidad retiene más.

   **Corrección:** agregar a la condición `or (respaldos_bloqueo_dias is defined and respaldos_bloqueo_dias is not integer)` y un caso de test con `{"respaldos_bloqueo_dias": "7d"}` que debe fallar.

6. **El drop-in no tiene prueba de que el timer ya activo adopte el calendario diario.** El plan lo deja como «NO VERIFICADO» y lo revisa a mano después del apply (`plan.md:67-68`, `:832`). El criterio no es verificable tal como está escrito («isla-calify diario 03:30»).

   **Corrección:** convertirlo en un comando con salida esperada. Por ejemplo `systemctl show respaldo-forget@isla-calify.timer -p TimersCalendar` debe contener `OnCalendar=*-*-* 03:30:00` y no `Sun`. Si no cambia tras el `daemon-reload`, el rol debe hacer `systemctl restart` de ese timer: hay que agregar `state: restarted` condicionado al `changed` del template, con su aserción en el test «tareas: …».

7. **Menor: falta un criterio de que el forget diario no se pisa con el backup.** El plan presenta 03:30 + 1 h como posterior al backup (01:30 + 1 h), pero `RETRY_LOCK=30m` (`respaldo:29`) hace fallar el forget si un backup de calify con dump grande dura más de 1 h 30. Eso suma un día de retención y, con la objeción 1, incumple.

   **Corrección:** declararlo en §6.2 y en el comentario de `defaults`, o subir `respaldos_calendario_forget_retencion` a una hora con margen medido (por ejemplo `*-*-* 05:00:00`) y fijarla en el test.

CRITICA: OBJECIONES
