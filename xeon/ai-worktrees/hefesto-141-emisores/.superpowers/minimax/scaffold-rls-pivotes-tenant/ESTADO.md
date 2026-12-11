# ESTADO scaffold-rls-pivotes-tenant (8-dic): plan escrito y sellado, construido con 3 commits

- Worktree `~/ai-worktrees/hefesto-141-emisores`, rama `fix/import-emisores-datos`, HEAD de partida `af9b1f7f` (base
  compuesta `6c4f763f` = RLS r5 + `i141-fix-credenciales-r2` por cherry-pick). Los 3 commits de
  `i141-fix-emisores-datos` no se tocaron.
- **El plan lo escribió el arquitecto de la cadena y lo selló la misma sesión que lo construyó.** En esta sesión la
  cadena cayó a MiniMax (Codex y Gemini sin cuota; Copilot no se usa aquí), así que el plan queda **PROVISIONAL**:
  lo confirma otra casa (Copilot cuenta 2 o Codex). Se selló con `ARQ_CRITICA_PLAN=0` y con el motivo escrito en el
  plan, como manda la skill. El proceso de `planificar` murió antes de sellar (el log quedó vacío; en el estado
  quedaron `borrador-1.md`, `borrador-2.md` y `critica-1.md`): su borrador se instaló como plan, se revisó entero
  y se selló a mano (`sellar`), y el plan no quedó pisado por el proceso muerto.
- **Commits** (3, en la rama, sin push):
  - `791c57eb` — Tarea 1: la migración del pivote lleva la clave de tenant (NOT NULL) y `PivoteDeTenant` la rellena.
  - `49cd2e1` — Tarea 2: FK compuestas y RLS del pivote por extremo aislado + los dos rechazos de la emisión.
  - `1c9ad3a5` — Tarea 3: la puerta del tenant cierra también la actualización en masa (hallazgo de seguridad).
- **Extensión por hallazgo de seguridad (8-dic).** El revisor automático marcó *fail-open* la guarda del pivote:
  cubría la creación (hook `creating`) y la modificación por evento (hook `updating`), pero una actualización en
  masa por query builder no dispara los eventos del modelo. La extensión (con su justificación) quedó escrita en el
  plan y el plan se volvió a sellar **antes** de la revisión, así que el revisor compara contra la versión final.
  La Tarea 3 añade la puerta única `PivoteDeTenant::exigirColumnaDeTenantIntacta()` (usada por el evento
  `updating` y por el constructor de consultas propio del pivote, `Scopes/PivoteDeTenantBuilder.php`, enganchado
  con el atributo `#[UseEloquentBuilder]` de Laravel 13) y `public $timestamps = false;` en el pivote (su tabla no
  tiene marcas de tiempo).
- **Lo que sigue abierto (limitación conocida, anotada en el plan).** Una actualización en masa puede cambiar la
  **columna de un extremo** del pivote sin pasar por el modelo: en PostgreSQL la FK compuesta lo rechaza; en MariaDB y
  SQLite quedaría abierto. Cerrarlo en los tres motores exigiría emitir la `UNIQUE (tenant, primaria)` de la tabla
  aislada de forma portable, lo que cambia los dorados de `veterinaria` (fuera de alcance).
- **Rojos medidos (reales, no supuestos)**: Tarea 1 → 6 tests nuevos en rojo (4 por `QueryException` y 2 por falta de
  excepción); Tarea 2 → 2 tests nuevos en rojo; Tarea 3 → 1 test nuevo en rojo (la actualización en masa movía el
  vínculo a `t-a` sin que nada lo impidiera).
- **Verde local**: suite amplia de emisores, PHPStan nivel 8 completo, Pint, los dos dorados (`diff -r` vacío y `cmp`
  sin diferencias) y los dos escáneres, todo con `exit=0`.
- **El bloque de PostgreSQL no se puede ejecutar en este host** (el PHP no tiene `pdo_pgsql`): la FK compuesta y la
  RLS del pivote se verifican por texto (tests unitarios sobre el SQL emitido) y su rojo de verdad lo mide el
  arquitecto en la CI. Hay MariaDB real en este host (`127.0.0.1:3306`), pero el plan no lo usa: la migración del
  pivote se ejecuta en sqlite, que es lo que usa el test del pivote.
- **Rebase futuro**: cuando RLS r5, credenciales-r2 e `i141-fix-emisores-datos` entren en `develop`, la rama entera
  se rebasa (`git rebase --onto <develop nuevo> 6c4f763f fix/import-emisores-datos`, los 8 cherry-picks se vuelven
  vacíos y se descartan) y **hay que repetir la verificación final completa** (los comandos del plan siguen valiendo
  porque usan `HEAD~3`). El check del carril hermano (`i141-fix-emisores-datos`, que exige 3 commits) hay que
  ajustarlo: con estos tres commits encima serán 6.
- **El PR es atómico**: el mismo PR lleva los 3 commits de `i141-fix-emisores-datos` y estos 3. No se fusiona sin las
  dos partes (la columna NOT NULL y el `WITH CHECK` del pivote rompen `attach()` si entran sin el relleno).
