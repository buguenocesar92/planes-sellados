Revisé todo el diff desde 652e160 contra el plan sellado. La revisión 1 aprobó sin dejar ítems, así que no hay [REPETIDO].

**El código cumple el plan.** Las tareas 1 a 5 cumplen los contratos. Los tests de `tests/test_vigilancia.py` y `tests/test_panel.py` son copia exacta de los del plan. El cambio en `tests/test_robustez.py:83-85` es el autorizado. En seguridad no encontré nada que bloquee:
- No hay `innerHTML` y el panel solo usa `textContent`/`createElement`.
- El token de Telegram se reemplaza por `***` en `app/alerts.py:1052-1068` del diff.
- Los logs de `app/smart.py` solo registran el tipo de excepción.
- `/healthz` no expone datos.
- No hay SSRF ni rutas que decida el cliente.

Revisé a mano el refactor de `b66a175` (`app/collect.py:103-114`, `_margenes_por_nucleo`): calcula el margen contra el `tjmax` del paquete y deja `None` en los núcleos sin paquete. El código está bien. Lo que falla es la evidencia de verificación.

## CAMBIOS

1. **Los tests finales no corrieron sobre el código actual** (`verificacion.txt:651-664`). El `PYTEST tests` final (78 passed) se ejecutó antes del commit `b66a175`. Se nota porque el `universal-pattern-detector` de después (`verificacion.txt:673-688`) todavía marca `parse_coretemp` con 52 líneas, y el refactor llegó después. Después de ese cambio nadie volvió a correr `tests/test_vigilancia.py::test_parse_coretemp_margen_por_nucleo` ni `tests/test_collect.py`. La verificación en vivo solo comprueba que exista el campo `"margin"`, no que su valor sea correcto.
   **Corrección:** sobre HEAD, ejecutar `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh monitor-vigilancia final '<PYTEST tests>'`, con el comando docker completo de las reglas del plan, y registrar `78 passed` con `exit=0`.

2. **Faltan dos pasos de la tarea 6 en el último despliegue** (`verificacion.txt:705-784`). El último `docker compose up -d --build` se hizo con el código final, pero después solo se repitieron los pasos 1, 2, 4 y 5. Los pasos 3 (`/healthz` → `200`) y 6 (`ss` → `['100.88.136.51:8095']`) solo corrieron sobre el despliegue anterior (`verificacion.txt:639-650`).
   **Corrección:** repetir con `verificar.sh monitor-vigilancia 6` los comandos 3 y 6 del plan, tal cual, y que salgan `200` y `['100.88.136.51:8095']` con `exit=0`.

## Notas que no bloquean

- **Cambio fuera de alcance aceptado:** `docker-compose.yml:2397-2400` del diff monta `/sys/devices/system/cpu:/host/cpu:ro` en `web` y define `THROTTLE_SYS_PATH`. Es necesario para que la verificación `salud-ok` pase y está documentado en `reporte.md`. Pero anula una ocultación que Docker aplica a propósito, en un servicio expuesto por la red (Tailscale). El montaje es de solo lectura y `/sys` ya estaba montado, así que el riesgo es bajo. Conviene que César sepa que se tomó esa decisión.
- **Foco del panel:** en `dashboard.html`, `repintar` devuelve el foco con `foco.focus()` sin `{preventScroll: true}`. En pantallas pequeñas podría mover la página en cada repintado. No lo pide el plan.

VEREDICTO: CAMBIOS
