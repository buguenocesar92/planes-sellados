Revisé el diff completo desde `2739894` contra el plan sellado. No tengo correcciones que pedir. La ronda 1 tampoco dejó ítems pendientes, así que no hay nada marcado como repetido.

**Tarea 1 (base de datos):**
- La migración `supabase/migrations/20261005001200_telegram_vinculo_confirmado.sql` reproduce la lógica exigida, línea por línea:
  - columnas nuevas con sus CHECK;
  - `consume` devuelve un código de 8 caracteres y ya no toca `telegram_links`;
  - `confirm_telegram_link` usa `for update`, cuenta los intentos (al quinto anula el token), devuelve `chat_vinculado_a_otra_cuenta` sin consumir el token y solo borra el vínculo de otra cuenta si estaba detenido;
  - `unlink_telegram` existe y exige aal2;
  - se retiran `tl_delete` y el `delete` directo;
  - los permisos `revoke`/`grant` coinciden con el plan.
- `062_telegram_vinculo.test.sql` es copia literal (25 aserciones).
- `060_funciones.test.sql` tiene solo el ajuste exacto: `plan(29)`, el bloque de `:31-35` y la línea `:39`.
- `database.ts` tiene solo las dos entradas permitidas, y el `gen-types --check` del CI pasó.
- `docs/graduacion.md` tiene las filas pedidas y la enmienda de `tl_delete`, con su commit aparte y `graduacion-al-dia: ok`.

**Tarea 2 (webhook):**
- `handler.ts` usa la regex `CODIGO` y el texto exacto del plan. Si `consume` devuelve otra cosa, el bot responde el mensaje genérico; `TEXTOS.listo` desapareció.
- `index.ts` devuelve `codigo` o `null`.
- El test Deno quedó tal como lo pide el plan.

**Tarea 3 (capa de datos de la app):**
- `confirmarTelegram` normaliza el código y rechaza los inválidos antes de llamar al servidor.
- Cada respuesta del servidor se traduce según la tabla del plan.
- `desvincularTelegram` va por la RPC, sin el parámetro `userId`.
- `enlaceTelegram` traduce `requiere_aal2` al aviso de segundo factor.
- Los textos de `es-CL` son literales y `docs/v0-pendiente.md:31` está actualizado.

**Tarea 4 (alias):** las dos regex van en el orden pedido y los tests de aceptación son literales.

**Evidencia en `verificacion.txt`:**
- Rojos locales de las tareas 4 y 3 con salida 1 real: fallan los tests nuevos, por la razón esperada.
- Rojo remoto de la Tarea 1, con `candados` y `unitarias` en verde.
- El rojo de la Tarea 2 del push 2 falló en «Probidad», así que no valía. Se repitió tras la enmienda (run `46822956700`): `integracion` en rojo y los demás jobs en verde.
- Verde final de las tareas 1 y 2 y global en el run `46824012158`, con la comprobación `headRefOid == HEAD` incluida en el comando, y salida 0.
- Los cinco comandos locales de la verificación final dieron salida 0.
- Los escáneres no encontraron nada alto ni medio, y el árbol quedó limpio.

**Lo que quedó sin comprobar:** `verificacion.txt` no muestra en qué paso del job `integracion` cayó cada rojo remoto (pgTAP para la Tarea 1, Deno para la 2). Eso lo valida el orquestador con `--log-failed`. No lo marco como cambio porque el verde final del mismo PR cubre pgTAP, `gen-types --check` y Deno.

**Seguridad:**
- El código del bot solo se guarda como sha256 y no se puede usar desde otra cuenta.
- El SQL está parametrizado con `search_path=''`, no hay SSRF y el bot nunca repite texto libre que venga de la base.
- No hay secretos ni chat_id reales en el diff.
- No aparecen `docker`, `environ`, `CARGA_` ni los scripts prohibidos.
- No hay cambios fuera de alcance.

VEREDICTO: APROBADO
