# Plan: x197-integracion-chunk-r3, segunda casa sobre 2c9afcac..d351fcdc (#197)

## Diagnóstico

#197 (feature/req-portal) junta varios carriles. Este rango ya se aprobó, pero lo revisó una sola casa: el mapa está en `~/Dev/reports/personal/hefesto-scaffold-197-cobertura-carriles-20261204.txt`. dev-8e (4-dic) pidió una revisión de otra casa antes del merge. Este carril no cambia código: el HEAD queda en d351fcdc, la base sellada es 2c9afcac y solo se genera evidencia.

- Constructor según la evidencia: sin evidencia.
- Revisores de este carril: codex,claude. La regla de dev-8e es: si el constructor es desconocido, revisan Copilot y Opus; si construyó Claude, revisa Codex.
- Nota: troceo del anonimizador; humos con salto declarado en CI y corrida real en verde en req-humo-autonomo.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? No. Es una revisión sin código.

## Tarea 1: los tests del rango pasan en d351fcdc

- `bash $S/verificar.sh x197-integracion-chunk-r3 1 'ACEPTA_HUMO=1 bash /home/cesar/ai-worktrees/_x197-pest-remoto.sh e4326739 d351fcdc tests/Generador/Modulos/Requerimientos/AnonimizadorHumoTrozosTest.php tests/Generador/Modulos/Requerimientos/AnonimizadorTrozosTest.php tests/Generador/Modulos/Requerimientos/PuenteEspecificacionLargaTest.php'` → exit 0. Los tests del rango necesitan MariaDB (`phpunit.xml:31`, `sistema_test` en 127.0.0.1:3306), que no existe en local, y el constructor no tiene docker. Por eso la evidencia es remota: cada clase de test del rango sale `PASS` en el job «Pint + Pest» exitoso de #197 en e4326739, que contiene d351fcdc. Limitación declarada: los tests corren en la head del PR, no en d351fcdc. La r1 de este carril quedó en rojo por la conexión a MariaDB (Connection refused), no por los tests.
- r3 (4-dic): la r2 quedó en rojo porque las clases AnonimizadorHumo* salen WARN, saltadas por diseño en CI: necesitan el anonimizador real (`AnonimizadorHumoTest.php:12-16`). Con `ACEPTA_HUMO=1`, el helper acepta solo esas clases si están saltadas con «Sin anonimizador real» y sin FAIL ni ERROR. La corrida real de los humos en verde, con docker hefesto-anonimizador:local, queda en la evidencia del carril req-humo-autonomo, que reescribe los scripts.

## Verificación final

- `bash $S/verificar.sh x197-integracion-chunk-r3 final 'red-team-fuzzer --base 2c9afcac .'` → exit 0.
- `bash $S/verificar.sh x197-integracion-chunk-r3 final 'universal-pattern-detector --with-semgrep --base 2c9afcac .'` → exit 0.
- `bash $S/verificar.sh x197-integracion-chunk-r3 final 'test "$(git rev-parse HEAD)" = "$(git rev-parse d351fcdc)" && test -z "$(git status --short)"'` → exit 0.
- `bash $S/verificar.sh x197-integracion-chunk-r3 final 'bash /tmp/claude-1000/-home-cesar-Dev/5ab72ec0-9bff-41c5-bbfd-d6779d111bd1/scratchpad/final-estricto.sh 197 0b4d9cd72b03e2a135a1a4ee99bdf894eef8fd61'` → exit 0. Es el final estricto del PR, que contiene este rango: `git merge-base --is-ancestor d351fcdc e4326739`.

Si un resultado difiere, no se cambia nada: se escribe bloqueo.md con la salida y PARA.
Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
Sin docker. Prohibido subir CARGA_MAX_TRABAJOS o CARGA_MAX_HOLGADO. verificacion.txt es solo de anexar.

## Fuera de alcance

- Cambiar código: los hallazgos van a un carril nuevo.
- La crítica previa del plan. Es un plan de solo evidencia, sellado con `ARQ_CRITICA_PLAN=0`; agy no tiene cuota (429, vuelve hacia el 8-dic).

## Datos de cliente: no

PLAN_LISTO
