Terminé de leer el diff completo y los archivos tocados; va el veredicto.

## Revisión ronda 3 — `github-app-sin-muni`

No encontré ítems de CAMBIOS. La revisión anterior (ronda 2) no dejó ítems pendientes, así que no hay nada [REPETIDO].

**Cumplimiento del plan**

- **Tarea 1.** `github-app/lib.sh:140-174` es la función del plan, con los tres orígenes en el orden pedido y `gha_seguro "$f" f` solo en la lista local. Los mensajes usan `$nombre`. `ayudante.bash:31-34` y los tests 35–37 de `token.bats:315-338` son literales al plan. `paquetes-muni-graneros.txt` está borrado.
- **Tarea 2.** Las fixtures de `token.bats` e `instalar.bats` quedaron neutras (`paquete-*`, `app-uno`, `app-dos`) y el test 25 es el del plan. `piloto.bats` ya no tiene `M` ni los tests «muni 1–7», y el test «entidades» es el nuevo. `pasos.bats` 3 y 4 y `entidades.bats` (modo 644) coinciden con el plan.
- **Tarea 3.** Los seis cambios de `PASOS-CESAR.md` están aplicados y los once títulos se conservan. La línea 2 de `paquetes-buguenocesar92.txt` es la pedida. `docs/github-app/piloto-muni-graneros/` está borrado entero.

**Seguridad**

- La lista local se valida igual que la clave (no enlace, archivo regular, dueño, sin bits de grupo ni otros) antes de leerla.
- En `gh-app-token:99-103` el directorio de la entidad se valida antes de `gha_paquetes`, y esta corre antes de cualquier llamada a la API. Los tests 36 y 37 lo prueban con `[ ! -s "$STUB_LOG" ]`.
- Los nombres de paquete siguen filtrados por la expresión regular y el rechazo de `.` y `..`.
- No hay secretos en el diff ni inyección nueva. Leí los archivos que quedan en `github-app/` y `docs/github-app/` y lo municipal que aparece es solo el nombre de la entidad.

**Verificación (`verificacion.txt`, contrastada con el diff)**

- El rojo de la tarea 1 sale 1 y falla por la causa esperada (lista no encontrada).
- Los verdes salen 0: tarea 1, tarea 2 (68 tests = 37+25+6), tarea 3 (79 = 3+25+8+6+37) y final.
- Los comandos son los del plan y los nombres de los tests coinciden con el código.
- `red-team-fuzzer` sale 0. `universal-pattern-detector` analizó 0 archivos (es shell): no es fallo ni aprobación.

**Alcance**

El diff solo toca los archivos del plan más la evidencia en `.superpowers/minimax/github-app-sin-muni/`. `gh-app-token`, `instalar-gh-app-secretos`, los stubs, `pasos_workflow.py` y el piloto personal no cambiaron.

**Observaciones (no bloquean)**

1. **Archivos sin versionar del carril anterior.** En `.superpowers/minimax/github-app-tokens/` hay `reporte.md`, `verificacion.txt`, `revision-*.md` y logs sin versionar. No los leí, pero es probable que traigan nombres municipales. No deben entrar al repo: nada de `git add -A` antes del push.
2. **Residuo en `piloto.bats`.** `github-app/tests/piloto.bats:69-70` conserva un comentario que cita `imagen.yml:140-141`, y las expresiones de las líneas 73 y 101 solo servían al workflow municipal borrado. El plan no pedía tocar esos ayudantes y no nombran repos ni paquetes; es limpieza opcional.
3. **Historia de la rama.** El material municipal sigue en commits anteriores. El plan lo deja fuera de alcance; si se limpia antes de fusionar el PR #25 lo decide César.

VEREDICTO: APROBADO
