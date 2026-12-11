# Reporte r4 — programas de efectos (carril 3c-1)

Las tareas 1 a 5 ya estaban commiteadas (98b570fe, 9cf2abe2, 1bb8cbc2, 85290cc4, 488b9688; fix 65f502aa).
Este r4 rehízo solo la evidencia en `verificacion.txt`, en serie y en primer plano. Sin commits nuevos de código.

- Rojos: se revirtió temporalmente el código de cada tarea (`git checkout <padre> --` o moviendo a un temporal
  los archivos nuevos; Tarea 5: el directorio de fixtures), se corrió el comando del plan con `--rojo` (exit 2 del
  comando = falló como se esperaba) y se restauró; árbol limpio tras cada uno.
  Tarea 4: el rojo usó el `Medidor.php` de 1bb8cbc2 (stub).
- Verdes: tareas 1–5, todos exit=0 (Expresiones, Operaciones, ContratoTest, pytest, suite Traductor, EjecutorTest,
  MedidorTest, Programas, ProgramaPosTest, JSON de fixtures).
- Cierre (tarea 6): pint, ruff check, ruff format, bandit, sin CARGA_*, sin atribución, dentro del alcance y
  `git status` vacío: todos exit=0.
- Bloques VERIFICAR: 26 inicio / 26 fin.
- `base-carril.txt` no se tocó.

## Correcciones a programas.json
Ninguna (no se tocaron fixtures).

## Desviaciones / pendiente
- Evidencia `final` (PHPStan completo, pytest/mypy, escáneres en el CI del PR): no corre aquí; la hace el arquitecto
  tras empujar el PR (el constructor no hace push).
- Un mensaje de dev-8a pidió «ningún constructor dentro de carga-segura»; el plan sellado lo exige, así que se
  siguió el plan.
- No se midió por_operacion/por_consulta de nuevo; el ProgramaPosTest pasó (36/36 exigidos por la prueba).
