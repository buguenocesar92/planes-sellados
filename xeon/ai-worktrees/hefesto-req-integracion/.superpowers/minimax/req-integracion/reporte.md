# Reporte del constructor: `req-integracion`

Las cinco tareas del plan están implementadas y commiteadas en `feature/req-integracion`. Sin push ni PR.

| Tarea | Commit | Resultado |
|---|---|---|
| 1. Integrar R4 y R5 | `0e2bff3` (merge R4) y `8bf0c2e` (merge R5) | 125 tests |
| 2. Anonimizar antes de GitHub | `e28e362` | 136 tests |
| 3. Desplegar solo contra la rama base | `6602c60` | 139 tests |
| 4. `--lote` tras el despliegue | `a9b18a2` | 144 tests |
| 5. `RamaOcupada` sin reintentos | `33c55df` | 146 tests |

Verificación final (todas con `exit=0` en `verificacion.txt`): suite del módulo 146 passed, `EscritorioTest` 4 passed,
PHPStan del módulo `[OK] No errors`, Pint `passed`, `red-team-fuzzer` 0 ALTO / 0 MEDIO,
`universal-pattern-detector` solo hallazgos BAJO, y los dos contenedores de base detenidos.

## Desviaciones y cosas a mirar

- **Tarea 1, `git merge` local.** La consigna general dice «no hagas merge» y el plan ordena fusionar
  `feature/req-github` y `feature/req-filament` en esta rama. Se siguió el plan: son merges locales dentro de la
  rama de trabajo. El primero quedó con el mensaje automático de git (`--no-edit`, como pide el plan); el segundo
  lleva el mensaje del plan. Los commits de merge no admiten `git commit --only`: se hizo `git add` de los dos
  archivos en conflicto y `git commit`.
- **Pint tocó un test de aceptación.** En `AnonimizacionGitHubTest.php` Pint cambió
  `new Hefesto\Modulos\Requerimientos\Anonimizacion\AnonimizadorNoConfigurado` por un `use` más el nombre corto.
  En `EscenarioGitHub::configurar()` hizo lo mismo con la línea del plan (`use ...\Anonimizador`). Es solo formato;
  sin eso `pint --test` no pasa. Los otros cuatro tests de aceptación quedaron idénticos al plan.
- **`SincronizarLoteTest.php`**: el `beforeEach` y el `afterEach` se copiaron de `SincronizarBaseTest.php` en el
  lugar del comentario que los pedía.
- **Tarea 4, una marca roja intermedia.** La primera corrida de PHPStan de la tarea 4 salió con `exit=1`
  (catches muertos por un `@throws` incompleto y una comparación redundante). Se corrigió y el mismo comando
  se repitió en verde después.
- **Tarea 4, detalles no escritos en el plan:**
  - `sincronizar()` declara `@throws` de `LoteYaFijado`, `GitHubNoDisponible` y `TransicionRechazada`; con solo el
    primero PHPStan daba por muertos los `catch` del comando.
  - La actualización del lote y su evento van en una `DB::transaction`.
  - Si el requerimiento de la traza no existe, el lote no se aplica (no hay estado para el evento).
  - Con `--motivo-lote` y la traza sin lote previo, se fija el lote con `lote_fijado` y el motivo no se usa.
- **Eventos del sistema.** El bloque que crea el `RequerimientoEvento` del sistema está repetido en tres clases
  (`GitHubBridgeService`, `SincronizadorDeTrazas`, `AbrirRamaRequerimiento`). El plan no pide un ayudante común y
  no se agregó.

## Sin probar

- El adaptador `AnonimizadorHttp` solo se probó contra `Http::fake`, nunca contra un `hefesto-anonimizador` real.
- La guardia de PII residual usa las tres expresiones del plan; no cubre nombres de personas.
