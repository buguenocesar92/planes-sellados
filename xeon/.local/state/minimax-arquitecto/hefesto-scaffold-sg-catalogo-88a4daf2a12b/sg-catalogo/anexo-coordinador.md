# Anexo del coordinador (1-dic noche)

- El worktree trae archivos sin commitear de una corrida anterior de MiniMax que se cortó por cuota (429) sin llegar
  a ningún commit: `.env.example` modificado, `app/Console/Commands/SincronizarServiciosCommand.php`,
  `app/Models/ServicioCatalogo.php`, `database/factories/ServicioCatalogoFactory.php`, la migración
  `2026_12_01_000001_create_servicios_catalogo_table.php`, `resources/servicios/`, `tests/Feature/Servicios/` y
  `tests/Unit/Servicios/`.
- No confíes en ellos: revísalos contra el plan sellado tarea por tarea. Lo que calce se conserva; lo que no, se
  corrige o se rehace. Los tests de aceptación son los del plan, literales: si un archivo de test difiere, manda el plan.
- Sigue el orden TDD: para cada tarea, el test en rojo registrado con `verificar.sh … --rojo` antes del código. Si el
  código ya existe y el test pasa de entrada, apártalo temporalmente (git stash de esas rutas) para ver el rojo y
  luego restáuralo.
- La regla de seguridad del plan manda: nada de docker directo, ni leer credenciales, ni editar `verificacion.txt`.
