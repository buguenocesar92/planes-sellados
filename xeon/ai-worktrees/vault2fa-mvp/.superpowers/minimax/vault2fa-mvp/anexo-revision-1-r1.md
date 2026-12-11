# Revisión de vault2fa-mvp, ronda 1

Las tareas 1 a 6 están implementadas y casi todas cumplen el plan. Pero la verificación final no cubre el último commit, faltan evidencias que el plan exige y hay un fallo de seguridad en el script de Coolify. Por eso pido cambios.

**Lo que está bien:**
- **Privacidad:** `comoSeBusca()` es público, no hay interfaz de contrato y la búsqueda no acepta RUT. Exige mínimo 3 caracteres y tope de 20, y una base que exige norma habilitante no se construye sin citarla. El endpoint va detrás de `authorize()`.
- **CI:** las acciones están fijadas por sha de 40, con bats, shellcheck y gitleaks fijados, y `contents: read`.
- **Puerta TLS:** bloquea con código distinto de cero y sus casos bats son reales.
- **Interfaz:** el contraste se calcula de verdad en los tests y el JS no mete HTML (solo usa `textContent`).
- **Scopes:** quedan en el mínimo que pide el plan.

## Cambios

1. **La verificación final no cubre el commit `e4dee81`.** `verificacion.txt:159-242` es de las 11:01, pero `e4dee81` (`scripts/coolify-despliegue.sh` y `tests/test_workflow_coolify.py`) se commiteó a las 17:02. La suite final da «Ran 70 tests». Eso es exactamente 14+10+5+9+6+15+11 y no incluye los 13 tests de `tests/test_workflow_coolify.py`. Por lo mismo, `npm run lint:shell` nunca pasó por `scripts/coolify-despliegue.sh`.
   - **Corrección:** volver a correr `verificar.sh vault2fa-mvp final '<comando final del plan>'` sobre HEAD. La salida debe mostrar unos 83 tests en verde y shellcheck sin salida sobre ese script.

2. **No hay ninguna evidencia en rojo.** Todas las entradas de `verificacion.txt` dicen `rojo=0`, y la Tarea 4 del plan (línea 171) exige «los casos de bloqueo en rojo antes del código».
   - **Corrección:** registrar con `verificar.sh vault2fa-mvp 4 --rojo '…'` la corrida de `tests/tls_destino.bats` contra el árbol de `aebf02d`, que es anterior a la puerta. Puede ser un worktree temporal con el `.bats` copiado. Las pruebas 11, 12 y 14 tienen que fallar.

3. **Seguridad: la comprobación del túnel SSH acepta otro puerto.** En `scripts/coolify-despliegue.sh:155`, el patrón `*"$host:$puerto"*` es una subcadena: un túnel declarado en el puerto `80` pasa si hay un listener ssh en `127.0.0.1:8080` o `:8000`, y el token se mandaría a `127.0.0.1:80`, un servicio que no es el túnel. Además, en la línea 159 `*ssh*` calza con cualquier texto de la línea (por ejemplo un proceso `notssh`).
   - **Corrección:** comparar el campo de dirección local exacto. Por ejemplo, con `awk '$4==h":"p'` sobre `ss -ltnpH` y exigir `users:(("ssh",` en la misma línea.
   - Agregar un test en `tests/test_workflow_coolify.py` con un `ss` falso que liste `ssh` en `127.0.0.1:8080` y un túnel declarado en `127.0.0.1:80`. Debe salir con código ≠ 0 y sin invocar curl.

4. **El nombre de la cuenta personal sigue en el workflow.** `.github/workflows/desplegar.yml:21` dice en un comentario `(buguenocesar92/...)`. El plan (Tarea 2, línea 126, y Tarea 3, línea 146) exige que no aparezca en los workflows. Los tests `tests/test_ci.py:2079-2087` y `tests/test_despliegue.py:2125-2127` lo eximen quitando los comentarios.
   - **Corrección:** reescribir el comentario sin el literal (por ejemplo «la cuenta personal») y hacer que ambos tests revisen el texto completo, sin filtrar comentarios.

5. **Tarea 6: el archivo del catálogo no es el del plan.** El plan (línea 200) pide `CATALOGO.md` y se entregó `catalogo.yaml`. Tampoco se tocó `.env.rclone.example`, que el plan lista en la línea 202.
   - **Corrección:** crear `CATALOGO.md` con código, nombre, propósito, stack, estado real sin URL y recipe, ajustando `tests/test_documentacion.py:2181`. Si `.env.rclone.example` no necesita cambios, decirlo por escrito en `docs/transformacion-hefesto.md`.

6. **Tarea 1: la salida no coincide con la que pide el plan.** El plan (línea 104) espera «7 OK» con los nombres `test_no_existe_interfaz_describe_como_se_busca`, `test_minimo_de_caracteres_y_tope_de_resultados` y `test_el_endpoint_exige_token_y_devuelve_el_registro`. `verificacion.txt:1-23` muestra 14 tests con otros nombres (divididos o renombrados).
   - **Corrección:** que esos tres nombres del plan existan en `tests/test_privacidad.py` (se pueden conservar los extra) y volver a registrar la Tarea 1.

7. **Tarea 5: falta la evidencia de la verificación visual.** El plan (línea 196) pide «verde + capturas revisadas» con Playwright en claro y oscuro, escritorio y móvil. `verificacion.txt:118-139` solo muestra la suite unitaria. Las capturas que cita el commit `7cab89f` están fuera del repo y no se pueden contrastar.
   - **Corrección:** registrar con `verificar.sh vault2fa-mvp 5 '…'` el comando de Playwright que genera las cuatro capturas, con su salida y las rutas.

VEREDICTO: CAMBIOS
