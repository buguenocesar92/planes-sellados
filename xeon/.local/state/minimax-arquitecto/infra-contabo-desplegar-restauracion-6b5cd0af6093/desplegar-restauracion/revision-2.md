**Revisión ronda 2 — `desplegar-restauracion`**

Sin ítems de cambio: el diff coincide con el plan sellado y las verificaciones exigidas están todas en verde. No tuve a la vista la revisión de la ronda 1, así que no puedo marcar nada como [REPETIDO]; no hay ítems abiertos en cualquier caso.

**Cumplimiento por tarea (diff contra plan)**
- **Tarea 1:** `roles/respaldos/files/hefesto-restauracion`, `tests/stubs/restauracion-docker` y `tests/restauracion-isla.bats` son los del plan, sin tests debilitados ni omitidos. `roles/respaldos/files/respaldo` no aparece en el diff.
- **Tarea 2:** defaults, `respaldos_restauracion_islas`, las tres plantillas y `restauracion-validar.yml` coinciden con el plan. `respaldos_activo: false` no se toca.
- **Tarea 3:** `restauracion.yml` coincide, y el include queda al final de `tasks/main.yml`, en la raíz y sin `when`.
- **Tarea 4:** la sección del README es el texto exacto y `Makefile:75` incluye el script nuevo.
- **Commits:** cuatro, con los mensajes y rutas del plan, sin atribución a IA.

**Verificaciones (`verificacion.txt` contrastado con el diff)**
- **Rojos:** los tres coinciden con lo esperado: 16 `not ok` en la tarea 1 (código 127, el script no existía), 8 en la tarea 2 y 3 en la tarea 3 («comodines» y «contrato» pasan, como anticipaba el plan). El de la tarea 4 falla por el README.
- **Verdes:** 16/16, `respaldos.bats` 48/48, rol 13/13, `respaldos-rol.bats` 45/45, shellcheck, yamllint, ansible-lint, `make secretos` y la suite combinada 137/137. Los siete comandos de la tarea 5 están registrados con `tarea=5` y con `final`, todos con salida 0.
- **Rojos intermedios ya corregidos:** el `grep` de `OnCalendar` en la tarea 2 y una línea en blanco de yamllint en la tarea 3; el último registro de cada comando es verde.

**Seguridad**
- **Inyección:** cada texto de la configuración se valida con regex anclada antes de usarse. El SQL viaja como un solo argumento de `docker exec` y el dump entra por stdin. La imagen y la memoria no pueden empezar por `-`, y `limpiar` solo borra ids hexadecimales.
- **Secretos:** la configuración en `/etc/hefesto-restauracion` no lleva contenedor, usuario ni variable de clave de producción (el test lo comprueba). No hay secretos en el código; los de los tests son ficticios.
- **Aislamiento:** contenedor con `--network none` y `no-new-privileges`, limpieza por `trap` y por `ExecStopPost`. No hay superficie de SSRF ni IDOR.
- **Alcance:** nada fuera de él; no se tocan `group_vars/`, `docs/`, `roles/alertas*` ni el drill del portal.

**Observaciones no bloqueantes (son del código del plan, no desvíos de MiniMax)**
1. `universal-pattern-detector` reporta «0 archivos analizados»: su verde cumple el plan pero no prueba nada sobre este diff.
2. `roles/respaldos/files/hefesto-restauracion:201` y `:280`: una `consulta` con tabulador o salto de línea pasa la regex, pero `@tsv` la escapa y el SQL llegaría con `\t` o `\n` literales. El efecto sería un `RESTAURACION_FALLO etapa=conteo` espurio, no un riesgo de seguridad. Conviene documentar «consulta en una sola línea» o rechazar `[[:cntrl:]]` en un carril posterior.

VEREDICTO: APROBADO
