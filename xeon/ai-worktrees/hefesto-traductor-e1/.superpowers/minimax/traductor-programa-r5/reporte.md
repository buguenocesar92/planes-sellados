# Reporte r5: programas de efectos (carril 3c-1)

## Qué quedó
Las tareas 1 a 5 ya estaban commiteadas (98b570fe, 9cf2abe2, 1bb8cbc2, 85290cc4, 488b9688, 65f502aa). Este r5 solo
rehízo la evidencia en `verificacion.txt`, desde cero y en serie (26 bloques inicio/fin, todos cerrados). No se
cambió código ni se creó ningún commit. `base-carril.txt` no se tocó (vale `a8af8753`).

## Rojos reproducidos al final
Como el código ya estaba en HEAD, cada `--rojo` se registró reproduciendo el estado previo sin `git stash`:
`git checkout a858ebed -- <rutas>` (T1: `Expresiones/`; T2: Semántica, `schemas/traductor`, `contracts.py`),
moviendo a un lado los archivos nuevos (T2: `AnalizadorDePrograma.php`, `programa.py`; T3: `Programas/Runtime` y
`ProgramasEmitter.php`; T4: `Medidor.php` vuelto a su versión de 1bb8cbc2; T5: `fixtures/.../programa`), y se
restauró todo después (`git status` limpio tras cada rojo). Son rojos genuinos por la ausencia del código, pero
registrados después del verde, no antes.

## Resultados
- T1: Expresiones 1121 warnings / 1993 aserciones sin fallos; Operaciones sin fallos (precondiciones intactas).
- T2: ContratoTest, pytest (149 passed), suite Traductor (3430 aserciones), JSON ok.
- T3 EjecutorTest 118 aserciones; T4 MedidorTest y Programas (172); T5 ProgramaPosTest (17) y suite Traductor completa.
- T6: pint passed, ruff check y format ok, bandit exit 0 (solo avisos nosec preexistentes), sin CARGA_*, sin
  atribución, dentro del alcance, `git status` vacío.
- Los «warnings» de Pest son los del dotenv del worktree (sin fallos).

## Correcciones a programas.json
Ninguna.

## Límites
- Evidencia `final` (CI del PR) no registrada: la registra el arquitecto; además hay bloqueo general de CI de GitHub
  Actions informado por la coordinación. PHPStan completo, pytest/mypy completos y escáneres corren en ese CI.
