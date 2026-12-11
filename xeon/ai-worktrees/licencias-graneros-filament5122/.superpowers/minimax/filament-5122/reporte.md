# Reporte filament-5122 (ronda 4)

Commits (conservados, sin cambios de código en esta ronda):
- f7de8c9 fix(deps): sube Filament a 5.12.3 y su piso a ^5.12.2 ...
- 327d3d5 chore(deps): republica los assets de Filament 5.12.3 en public/

Re-registrado con verificar.sh sobre HEAD 327d3d5: Tarea 1 (1,1b,2,3,4,5,7,8,9,10, humo snapshots, paso 8),
Tarea 2 (1,2,3, cmp, alcance), Final 1-7. Todo en 0.
Tests: BASE y final idénticos: 1142 warnings, 21 skipped, 200 passed (5649 assertions). PHPStan sin errores.
audit-cero: 0 avisos. Escáneres: red-team-fuzzer 0 ALTO/MEDIO; universal-pattern-detector exit 0.
Desviaciones: Typesense no corre en suite local (StemmingEspanolTest se salta, igual en BASE y final);
7 tests de CdEsperaAlCiTest saltados por "sin bash en este entorno" (literal del plan, rc=0).
