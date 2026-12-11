# Anexo del coordinador — req-github, plan v2

- El plan pasó a v2 por los dos bloqueos de la ronda 1 (`bloqueo-ronda1.md`): el test del 401 se partió en dos y
  `phpstan.neon` recibe una única exclusión (`presets/modulos/requerimientos/config`). Relee plan.md completo.
- Lo construido en la ronda 1 sigue en el árbol sin commitear (config, `src/GitHub/` con cuatro clases, `Soporte/`
  y `GitHubClienteTest.php`). Consérvalo: actualiza `GitHubClienteTest.php` al texto v2 del plan, aplica la exclusión
  de `phpstan.neon`, corre la Tarea 1 en verde, haz su commit y sigue con las Tareas 2 a 5.
- No dejes archivos auxiliares fuera de `.superpowers/minimax/req-github/` (en la ronda 1 apareció un `appkey`
  bajo `tests/.../Soporte/`; no debe existir ni commitearse).
- Al final, baja los contenedores `req-github-mariadb-test` y `req-github-pgsql-test`.
