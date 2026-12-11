# Plan: x197-filament-r2, segunda casa sobre 640f42c4..8d2f947c (#197)

## Diagnóstico

#197 (feature/req-portal) junta varios carriles. Este rango ya se aprobó, pero lo revisó una sola casa: el mapa está en `~/Dev/reports/personal/hefesto-scaffold-197-cobertura-carriles-20261204.txt`. dev-8e (4-dic) pidió una revisión de otra casa antes del merge. Este carril no cambia código: el HEAD queda en 8d2f947c, la base sellada es 640f42c4 y solo se genera evidencia.

- Constructor según la evidencia: fable (Claude).
- Revisores de este carril: codex. La regla de dev-8e es: si el constructor es desconocido, revisan Copilot y Opus; si construyó Claude, revisa Codex.
- Nota: panel Filament.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? No. Es una revisión sin código.

## Tarea 1: los tests del rango pasan en 8d2f947c

- `bash $S/verificar.sh x197-filament-r2 1 'bash /home/cesar/ai-worktrees/_x197-pest-remoto.sh e4326739 8d2f947c tests/Generador/Modulos/Requerimientos/Filament/PanelAccesoTest.php tests/Generador/Modulos/Requerimientos/Filament/PanelEmergenciasTest.php tests/Generador/Modulos/Requerimientos/Filament/PanelTransicionesTest.php tests/Generador/Modulos/Requerimientos/Filament/PanelTriageTest.php tests/Generador/Modulos/Requerimientos/Filament/PanelVistaTest.php tests/Generador/Modulos/Requerimientos/Filament/PresentacionTest.php'` → exit 0. Los tests del rango necesitan MariaDB (`phpunit.xml:31`, `sistema_test` en 127.0.0.1:3306), que no existe en local, y el constructor no tiene docker. Por eso la evidencia es remota: cada clase de test del rango sale `PASS` en el job «Pint + Pest» exitoso de #197 en e4326739, que contiene 8d2f947c. Limitación declarada: los tests corren en la head del PR, no en 8d2f947c. La r1 de este carril quedó en rojo por la conexión a MariaDB (Connection refused), no por los tests.

## Verificación final

- `bash $S/verificar.sh x197-filament-r2 final 'red-team-fuzzer --base 640f42c4 .'` → exit 0.
- `bash $S/verificar.sh x197-filament-r2 final 'universal-pattern-detector --with-semgrep --base 640f42c4 .'` → exit 0.
- `bash $S/verificar.sh x197-filament-r2 final 'test "$(git rev-parse HEAD)" = "$(git rev-parse 8d2f947c)" && test -z "$(git status --short)"'` → exit 0.
- `bash $S/verificar.sh x197-filament-r2 final 'bash /tmp/claude-1000/-home-cesar-Dev/5ab72ec0-9bff-41c5-bbfd-d6779d111bd1/scratchpad/final-estricto.sh 197 e4326739d9d87c2b655574387f5770b73926ac40'` → exit 0. Es el final estricto del PR, que contiene este rango: `git merge-base --is-ancestor 8d2f947c e4326739`.

Si un resultado difiere, no se cambia nada: se escribe bloqueo.md con la salida y PARA.
Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
Sin docker. Prohibido subir CARGA_MAX_TRABAJOS o CARGA_MAX_HOLGADO. verificacion.txt es solo de anexar.

## Fuera de alcance

- Cambiar código: los hallazgos van a un carril nuevo.
- La crítica previa del plan. Es un plan de solo evidencia, sellado con `ARQ_CRITICA_PLAN=0`; agy no tiene cuota (429, vuelve hacia el 8-dic).

## Datos de cliente: no

PLAN_LISTO
