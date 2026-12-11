# Plan: x197-final-cruzada-r3, ronda 2 sobre 098282d4..0b4d9cd72b03e2a135a1a4ee99bdf894eef8fd61 (#197)

## Diagnóstico

#197 (feature/req-portal) junta varios carriles. El rango 098282d4..0b4d9cd72b03e2a135a1a4ee99bdf894eef8fd61 ya se aprobó, pero lo
revisó una sola casa: el mapa está en `~/Dev/reports/personal/hefesto-scaffold-197-cobertura-carriles-20261204.txt`.
dev-8e (4-dic) pidió una revisión de otra casa antes del merge.

- Constructor según la evidencia: sin evidencia.
- Revisores de este carril: opus y codex (una casa para cada tramo). La regla de dev-8e es: si el constructor es desconocido, revisan Copilot y Opus; si construyó Claude, revisa Codex.
- Nota: Hefesto, zona sensible. Es la revisión final cruzada del diff completo de #197..

**Ronda 2 (esta).** La revisión r1 dejó hallazgos y esta ronda los aplica con TDD (rojo → mínimo →
verde). La base sellada de la ronda es `5bb5be72a7cc9f33a106ca17c13431db7621253d` —la punta del PR cuando se prepararon los seis
carriles— y el diff que se revisa es el de la ronda: los commits que aplican los hallazgos. Por eso
esta ronda NO deja el HEAD en `0b4d9cd72b03e2a135a1a4ee99bdf894eef8fd61`: el HEAD es el commit de la ronda, sobre la base.

Los seis carriles de esta tanda comparten la base y el mismo worktree: el diff que se revisa es el
de la ronda completa (los hallazgos de la r1 de los seis carriles), no solo el de este carril. Lo
que la revisión tiene que juzgar es que esos cambios apliquen lo que la r1 pidió y no se van de
alcance.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? No. Son arreglos de pruebas y de foco en la UI: no
  cambia la forma del sistema.

## Tarea 1: los tests del carril pasan

- `bash $S/verificar.sh x197-final-cruzada-r3 1 'touch sistema_test && DB_CONNECTION=sqlite ./vendor/bin/pest tests/Generador/ScriptsHumoAnonimizadorTest.php; rc=$?; rm -f sistema_test; exit $rc && cd presets/modulos/requerimientos/portal && npx tsc --noEmit && cd presets/modulos/requerimientos/portal && npx vitest run tests/asistente.test.tsx tests/paso-clarificar.test.tsx'` → exit 0. Los tests del módulo necesitan MariaDB
  (`phpunit.xml:31`, `sistema_test` en 127.0.0.1:3306) y en esta máquina no hay MariaDB ni docker: se
  corren en local con SQLite, que es lo que el propio `Arranque::preparar()` soporta ("En SQLite
  (sin docker)..."). Limitación declarada: el bloqueo de fila de `BloqueoAprobarTest` se salta en
  SQLite (no hay `FOR UPDATE`); ese test se prueba en la CI con MariaDB.
- `bash $S/verificar.sh x197-final-cruzada-r3 1 'ACEPTA_HUMO=1 bash /home/cesar/ai-worktrees/_x197-pest-remoto.sh 0b4d9cd72b03e2a135a1a4ee99bdf894eef8fd61 0b4d9cd72b03e2a135a1a4ee99bdf894eef8fd61 tests/Generador/Modulos/Requerimientos/AnonimizacionGitHubTest.php tests/Generador/Modulos/Requerimientos/AnonimizadorContratoTest.php tests/Generador/Modulos/Requerimientos/AnonimizadorHttpTest.php tests/Generador/Modulos/Requerimientos/AnonimizadorHumoTest.php tests/Generador/Modulos/Requerimientos/AnonimizadorHumoTrozosTest.php tests/Generador/Modulos/Requerimientos/AnonimizadorTrozosTest.php tests/Generador/Modulos/Requerimientos/BloqueoAprobarTest.php tests/Generador/Modulos/Requerimientos/EventoDeSistemaTest.php tests/Generador/Modulos/Requerimientos/Filament/PanelAccesoTest.php tests/Generador/Modulos/Requerimientos/Filament/PanelEmergenciasTest.php tests/Generador/Modulos/Requerimientos/Filament/PanelTransicionesTest.php tests/Generador/Modulos/Requerimientos/Filament/PanelTriageTest.php tests/Generador/Modulos/Requerimientos/Filament/PanelVistaTest.php tests/Generador/Modulos/Requerimientos/Filament/PresentacionTest.php tests/Generador/Modulos/Requerimientos/GatekeeperHttpTest.php tests/Generador/Modulos/Requerimientos/GatekeeperUrlTest.php tests/Generador/Modulos/Requerimientos/GitHubBridgeTest.php tests/Generador/Modulos/Requerimientos/GitHubClienteTest.php tests/Generador/Modulos/Requerimientos/Portal/CifrarRespuestasTest.php tests/Generador/Modulos/Requerimientos/Portal/ClarificacionCifradaTest.php tests/Generador/Modulos/Requerimientos/Portal/ComprobanteFirmaTest.php tests/Generador/Modulos/Requerimientos/Portal/ContratoOpenApiTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalAnalisisTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalCsrfTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalListadoTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalPaginacionTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalRequerimientosTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalSistemasTest.php tests/Generador/Modulos/Requerimientos/Portal/PortalTransicionesTest.php tests/Generador/Modulos/Requerimientos/PuenteEspecificacionLargaTest.php tests/Generador/Modulos/Requerimientos/RamaOcupadaJobTest.php tests/Generador/Modulos/Requerimientos/ReadmeModuloTest.php tests/Generador/Modulos/Requerimientos/ReposPorTenantTest.php tests/Generador/Modulos/Requerimientos/SincronizarBaseTest.php tests/Generador/Modulos/Requerimientos/SincronizarLoteTest.php tests/Generador/Modulos/Requerimientos/SincronizarTrazasTest.php tests/Generador/Modulos/Requerimientos/WebhookGitHubTest.php tests/Generador/Modulos/Requerimientos/WorkflowRequerimientoEnPrTest.php tests/Generador/ScriptsHumoAnonimizadorTest.php'` → exit 0. Evidencia remota: el job «Pint + Pest» del
  PR #197 sale en verde con estas clases de test en PASS. Limitación declarada: esa CI corre la
  cabeza del PR, no el commit de la ronda.

## Verificación final

- `bash $S/verificar.sh x197-final-cruzada-r3 final 'red-team-fuzzer --base 5bb5be72a7cc9f33a106ca17c13431db7621253d .'` → exit 0.
- `bash $S/verificar.sh x197-final-cruzada-r3 final 'universal-pattern-detector --with-semgrep --base 5bb5be72a7cc9f33a106ca17c13431db7621253d .'` → exit 0.
- `bash $S/verificar.sh x197-final-cruzada-r3 final 'test "$(git rev-parse HEAD)" != "$(git rev-parse 5bb5be72a7cc9f33a106ca17c13431db7621253d)" && test -z "$(git status --short)"'` → exit 0. La ronda dejó commits sobre la base y el árbol quedó limpio.
- `bash $S/verificar.sh x197-final-cruzada-r3 final 'git merge-base --is-ancestor e4326739d9d87c2b655574387f5770b73926ac40 0b4d9cd72b03e2a135a1a4ee99bdf894eef8fd61'` → exit 0. Es el final estricto del PR: la cabeza del PR de este carril (0b4d9cd7) contiene el rango anterior (e4326739).

Si un resultado difiere, no se cambia nada: se escribe bloqueo.md con la salida y PARA.
Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
Sin docker. Prohibido subir CARGA_MAX_TRABAJOS o CARGA_MAX_HOLGADO. verificacion.txt es de solo anexar.

## Fuera de alcance

- Cambios que no sean los hallazgos de la revisión r1 de este carril.
- La crítica previa del plan. Es un plan de solo evidencia, sellado con `ARQ_CRITICA_PLAN=0`; agy no tiene cuota (429, vuelve hacia el 8-dic).

## Datos de cliente: no

PLAN_LISTO
