He leído el plan contra el código y contra `verificar.sh` y `comprobar-entrega.sh`. Lo que se puede comprobar en el worktree coincide con lo que dice el plan:

- `PanelCatalogoEstaticoTest.php:52-54` busca `toHaveCount(5`.
- `PoliciesCubrenTodoTest.php:106` dice `toHaveCount(5,…)` en `8d07390f`.
- `RolesSeeder.php:65-80` tiene los dos bloques descritos.
- `.superpowers/` está ignorado (`.gitignore:54`).
- `vendor/` existe en el worktree.
- La compuerta descarta los bloques `rojo=1` (`comprobar-entrega.sh:126`), así que la Tarea 1 no deja un par en rojo.

No pude leer `2f72f30a` ni `origin/develop`: no tengo git y las referencias están empaquetadas. Por eso las líneas que el plan atribuye a develop las tomo como medidas.

Objeciones:

1. **El candado de la Tarea 3 es débil.** `->toContain('toHaveCount(6')` también pasa con `toHaveCount(60…)` o `toHaveCount(64…)`, así que no fija la cuenta. Además, el `grep -q "toHaveCount(6"` de la Tarea 2 (línea 136 del plan) tiene el mismo hueco.
   **Corrección:** en la Tarea 3, la aserción debe ser `->toMatch('/toHaveCount\(6,/')`, y el test de aceptación debe decir eso. En la línea 136, usar `grep -qE "toHaveCount\(6," tests/Feature/PoliciesCubrenTodoTest.php`.

2. **La segunda mitad del comando de la línea 135 sobra y puede bloquear sin motivo.** El comando revisa con grep todos los archivos que develop toca en `database app tests config`. Esos archivos se fusionaron sin conflicto, así que no pueden traer marcadores de esta fusión. En cambio, cualquier archivo de prueba de `tests/` con una línea que sea exactamente `=======` (un encabezado Markdown subrayado, por ejemplo) da salida distinta de 0. Como la regla dice «código de develop → parar», eso acaba en un `bloqueo.md` falso. Tampoco aguanta rutas con espacios, porque `xargs` las parte.
   **Corrección:** dejar solo `! grep -nE "^(<<<<<<<|\|\|\|\|\|\|\||=======|>>>>>>>)( |$)" database/seeders/RolesSeeder.php && php -l database/seeders/RolesSeeder.php`. Basta con que el primer comando de la Tarea 2 ya exija `--diff-filter=U` vacío.

3. **Los escáneres de la Tarea final pueden caer por código que ya estaba, y no hay regla para ese caso.** `RolesSeeder.php:101` y `:118` tienen la contraseña de demostración literal (`Hash::make('password')`). No es código de develop ni de este plan. Si `red-team-fuzzer` la marca como hallazgo alto y sale con 1, la compuerta exige 0 (`comprobar-entrega.sh:179-183`). El constructor no tiene instrucción: puede «arreglar» la guardia de cuentas demo, que está fuera de alcance, o detenerse sin criterio.
   **Corrección:** añadir a las reglas: «Si un escáner sale distinto de 0 por líneas que ya existían en `8d07390f` o que vienen de develop, no se corrigen: `bloqueo.md` con archivo:línea y el hallazgo, y parar». En «Fuera de alcance», añadir: «No se toca el bloque de cuentas de demostración de `RolesSeeder`».

4. **No se dice qué hacer si Pint reformatea el seeder más allá de los dos trozos resueltos.** En la Tarea 2, paso 4, Pint se corre sobre todo `RolesSeeder.php`. Si reformatea líneas de develop, el commit de fusión mezcla la resolución con cambios de estilo, y la Tarea final (`pint --test`) no lo distingue.
   **Corrección:** añadir al paso 4: «Tras Pint, `git diff -- database/seeders/RolesSeeder.php` (contra el índice) solo puede mostrar cambios dentro de los dos trozos; si toca otras líneas, `bloqueo.md` y parar».

5. **El objetivo de la PR (Pest en verde) no se puede comprobar con lo que entrega el constructor.** El «Pest en verde» depende de la CI de los Feature (`NingunPermisoHuerfanoTest`, `Asistente/AmbitoTest`, `PoliciesCubrenTodoTest`, entre otros). Esos tests solo los ve el coordinador después del push, pero en el plan figuran como criterio de aceptación de la Tarea 2. Si develop trae un test que exige al administrador exactamente `Permisos::TODOS` más los de páginas y widgets, la suma del catálogo lo rompe y nadie lo detecta antes de `revisar`.
   **Corrección:** quitar los Feature de los «Tests de aceptación» de la Tarea 2 y moverlos a un criterio explícito de cierre del coordinador. El criterio sería: `ci-github.sh --repo Hefesto-spa/hefesto-scaffold --sha <commit de la Tarea 3>` sale con 0, el job «Pint + Pest» tiene 0 failed, y `gh pr view 203` muestra `mergeable=MERGEABLE`. Si falla, el arquitecto vuelve a planificar; la aprobación no se da antes de eso.

CRITICA: OBJECIONES
