# hefesto-lead-finder — lead-finder-sin-envio-r4 (4-dic-2026)

**Estado:** aprobado por Claude (opus), con aprobación definitiva en la skill. Rama local `feature/lead-finder-omision-segura` en 3b39118. Sin push.
Confirmación cruzada: Codex APROBADO (4-dic, 05:5x). Comprobó 7a–7d con R4b sin aserciones debilitadas, rojos exit=1, últimos verdes de T7 y T8 exit=0, solo tests y sin secretos.

## Qué cierra el r4
- **Las Tareas 1 a 6:** el código de sin-envio ya estaba en la historia (d66018a…e5710a5). Se volvió a verificar con rojos en worktrees desechables sobre la base previa a cada tarea, todos con exit=1, y verdes con exit=0.
- **La Tarea 7:** endurece los tests según la crítica de otra casa.
  - 7a: conjunto exacto de las 19 vistas.
  - 7b: el frontend no nombra campañas ni outreach en ninguna forma, y listmonk solo aparece en la etiqueta histórica.
  - 7c: los enlaces viejos llegan al handle 410 según el enrutado simulado de Caddy.
  - 7d: la documentación nombra el envío solo en la migración y en lo que se conserva.
- **La Tarea 8 (cierre):** la suite, ruff, `gen_env_example --check`, el frontend (525 tests) y los escáneres (sin hallazgos altos) dan exit=0, y el árbol queda limpio.

## Commits del r4
8f5a6cc, 9dad41b, 929720b, e36499c (tests) y 3b39118 (estilo, E501 que venía del texto del plan).

## Incidencias, todas por errores del plan (arquitecto)
- 7b contradecía a 7a: `layoutOverflow.test.ts` nombra las vistas borradas para afirmar que no existen. Se corrigió con el r4b (8a1dc78), que permite solo esa lista literal; el bloqueo quedó en `bloqueo-1.md`.
- Los comentarios del plan pasaban de 100 columnas; el constructor los partió sin tocar aserciones.
- Los rojos de T3 y T5 fallaron más de lo ensayado (16 y 10, frente a 12 y 8), pero las dos tareas fallan completas.

## Auditoría del constructor (a–e)
- (a) Sin push: el upstream configurado es de antes y ninguna rama remota contiene HEAD.
- (b) Sin Docker: las 2 menciones son el texto de un script citado en una aserción.
- (c) La evidencia solo se anexó; no aparecen `CARGA_MAX`, `SKIP_PREPUSH` ni `--no-verify`.
- (d) Solo se tocó la rama del carril.
- (e) La skill y los hooks no tienen cambios.

## Antes del merge (para César)
- Correr `make test-caddy` con Docker; el job de Actions es un carril pendiente.
- El DROP de `outreach_campaigns` y de la base `listmonk` va solo con un respaldo verificado y como paso separado.
- Decidir la limpieza de listmonk a 30 días, el texto del 410 y el retiro de `LISTMONK_*` y `OUTREACH_*` del env-file.
- Excepción declarada: `LISTMONK_DB_PASSWORD` y `LISTMONK_ADMIN_PASSWORD` quedan vacías en los compose de prod y de Coolify.
