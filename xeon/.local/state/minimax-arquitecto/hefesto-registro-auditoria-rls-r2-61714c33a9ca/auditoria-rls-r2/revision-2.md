Revisé la ronda 2 de `auditoria-rls-r2` contra el plan sellado. El código cumple; lo que falta es evidencia de la verificación final. Faltan dos comandos de `verificacion.txt`, así que el veredicto es CAMBIOS.

**Lo que está bien:**
- **Migración 0020** (`migraciones/0020_aislamiento_portal_por_tenant.sql`):
  - Cumple 1.c punto por punto: las nueve vistas usan `WITH (security_barrier = true)`, las columnas son idénticas a 0001/0002, el `WHERE` es exactamente el del plan, y abre con `SET ROLE`/`search_path` y cierra con `RESET ROLE`.
  - No trae `DROP`, `GRANT`, `REVOKE`, funciones, políticas ni RLS.
  - El catálogo y `v_ops_tenants_host` no se tocan.
- **Tests de la Tarea 1:** `tests/99_aislamiento_por_tenant.bats` y el helper `sql_portal` en `tests/helpers.bash` están copiados tal cual del plan 1.a/1.b. Las aserciones se conservan, incluido el `-eq 0` que el carril anterior había cambiado.
- **Tests de la Tarea 2:** 2.a–2.d calzan con el plan en `tests/50_roles.bats`, `tests/94_roles_endurecidos.bats`, `tests/97_minimizacion_y_congelamiento.bats` y los cinco tests de `tests/60_portal_estudio.bats`. Ninguna aserción se debilitó.
- **README:** cumple los cuatro puntos de la Tarea 3. Aparece la fila de 0020, la suite dice 299 tests (coincide con la verificación registrada), y la sección «Aislamiento por tenant en la base (0020)» trae el contrato del portal, el límite honesto y el orden de despliegue. La observación abierta quedó como cerrada.
- **CI:** el rojo registrado (run 46834712191, fail) y el verde con cabeza = `HEAD` (run 46835789014, pass) cumplen la forma del plan para las Tareas 1, 2 y `final`. Los commits van por tarea, en el orden que pide el plan y sin atribución a IA.
- **Revisión 1:** sus dos ítems (los escáneres `red-team-fuzzer` y `universal-pattern-detector`) ya están corregidos, con salida 0.
- **Seguridad y alcance:** no hay credenciales en el diff y no aparecen `docker`, `CARGA_`, `environ`, `git push` ni `gh pr`. El diff solo toca `README.md`, la migración 0020 y los tests nombrados en el plan.

**CAMBIOS:**

1. `.superpowers/minimax/auditoria-rls-r2/verificacion.txt` (después de la línea 100): falta la entrada `final` de `make lint` que exige la «Verificación final» del plan (`plan.md:845`). Las entradas de `make lint` que hay son de las tareas 1, 2 y 3, no de `final`. Corrección: correr `bash $S/verificar.sh auditoria-rls-r2 final 'make lint'` y que quede registrado `exit=0`.

2. `.superpowers/minimax/auditoria-rls-r2/verificacion.txt` (después de la línea 100): falta la entrada `final` del `git diff --quiet` (`plan.md:846`). Esa comprobación demuestra que no se tocaron migraciones ya aplicadas, `isla-control`, `bin`, `.github` ni `tests/isla`. Corrección: correr literalmente `bash $S/verificar.sh auditoria-rls-r2 final 'git diff --quiet 8b69ea3 -- migraciones/0001_esquema.sql migraciones/0002_portal_estudio.sql migraciones/0004_vista_catalogo_complementos.sql migraciones/0011_endurecer_roles.sql isla-control bin .github tests/isla'` y que quede registrado `exit=0`. En el `diff.patch` no hay cambios en esas rutas, así que debería pasar.

VEREDICTO: CAMBIOS
