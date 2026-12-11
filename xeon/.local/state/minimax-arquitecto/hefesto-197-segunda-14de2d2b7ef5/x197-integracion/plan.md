# Plan: x197-integracion, segunda casa sobre fd6a820e..33c55df4 (#197)

## Diagnóstico

#197 (feature/req-portal) junta varios carriles. Este rango ya se aprobó, pero lo revisó una sola casa: el mapa está en `~/Dev/reports/personal/hefesto-scaffold-197-cobertura-carriles-20261204.txt`. dev-8e (4-dic) pidió una revisión de otra casa antes del merge. Este carril no cambia código: el HEAD queda en 33c55df4, la base sellada es fd6a820e y solo se genera evidencia.

- Constructor según la evidencia: fable (Claude).
- Revisores de este carril: codex. La regla de dev-8e es: si el constructor es desconocido, revisan Copilot y Opus; si construyó Claude, revisa Codex.
- Nota: anonimización; el rango trae los merges de filament y github.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? No. Es una revisión sin código.

## Tarea 1: los tests del rango pasan en 33c55df4

- `bash $S/verificar.sh x197-integracion 1 '~/bin/carga-segura x197 -- ./vendor/bin/pest tests/Generador/Modulos/Requerimientos/AnonimizacionGitHubTest.php tests/Generador/Modulos/Requerimientos/AnonimizadorHttpTest.php tests/Generador/Modulos/Requerimientos/Filament/PanelAccesoTest.php tests/Generador/Modulos/Requerimientos/Filament/PanelEmergenciasTest.php tests/Generador/Modulos/Requerimientos/Filament/PanelTransicionesTest.php tests/Generador/Modulos/Requerimientos/Filament/PanelTriageTest.php tests/Generador/Modulos/Requerimientos/Filament/PanelVistaTest.php tests/Generador/Modulos/Requerimientos/Filament/PresentacionTest.php tests/Generador/Modulos/Requerimientos/GitHubBridgeTest.php tests/Generador/Modulos/Requerimientos/GitHubClienteTest.php tests/Generador/Modulos/Requerimientos/RamaOcupadaJobTest.php tests/Generador/Modulos/Requerimientos/SincronizarBaseTest.php tests/Generador/Modulos/Requerimientos/SincronizarLoteTest.php tests/Generador/Modulos/Requerimientos/SincronizarTrazasTest.php tests/Generador/Modulos/Requerimientos/WebhookGitHubTest.php tests/Generador/Modulos/Requerimientos/WorkflowRequerimientoEnPrTest.php'` → exit 0.

## Verificación final

- `bash $S/verificar.sh x197-integracion final 'red-team-fuzzer --base fd6a820e .'` → exit 0.
- `bash $S/verificar.sh x197-integracion final 'universal-pattern-detector --with-semgrep --base fd6a820e .'` → exit 0.
- `bash $S/verificar.sh x197-integracion final 'test "$(git rev-parse HEAD)" = "$(git rev-parse 33c55df4)" && test -z "$(git status --short)"'` → exit 0.
- `bash $S/verificar.sh x197-integracion final 'bash /tmp/claude-1000/-home-cesar-Dev/5ab72ec0-9bff-41c5-bbfd-d6779d111bd1/scratchpad/final-estricto.sh 197 e4326739d9d87c2b655574387f5770b73926ac40'` → exit 0. Es el final estricto del PR, que contiene este rango: `git merge-base --is-ancestor 33c55df4 e4326739`.

Si un resultado difiere, no se cambia nada: se escribe bloqueo.md con la salida y PARA.
Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
Sin docker. Prohibido subir CARGA_MAX_TRABAJOS o CARGA_MAX_HOLGADO. verificacion.txt es solo de anexar.

## Fuera de alcance

- Cambiar código: los hallazgos van a un carril nuevo.
- La crítica previa del plan. Es un plan de solo evidencia, sellado con `ARQ_CRITICA_PLAN=0`; agy no tiene cuota (429, vuelve hacia el 8-dic).

## Datos de cliente: no

PLAN_LISTO
