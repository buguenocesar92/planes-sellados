# calify-fit-api — integ-21nov-conflictos

Rama `feature/claude-integracion-20261121` (worktree
`/tmp/ai-worktrees/calify-fit-api-integracion-20261121`). Plan sellado en
`.superpowers/minimax/integ-21nov-conflictos/plan.md`; implementación, pruebas y
evidencia en la misma carpeta (`verificacion.txt`, `reporte.md`).

## Qué se hizo

Las tres fusiones que quedaban pendientes en la integración del 21-nov, cada
una aprobada por separado antes. Aquí solo se resolvió el choque, sin
rediseñar nada.

- **`bugfix/minimax-cuenta-traza-puerta` (`ab33377`)**: el único conflicto
  estaba en el bloque de `use` de `AccountPrivacyTest.php`; se conservaron los
  cuatro imports de ambos lados. `SesionDelGateway.php` se auto-fusionó
  coherente y los tests de sesión del gateway quedan en verde.
- **dependabot `@types/node` 26.6.6, PR #17 (`cdc62f0`)**: `e2e/package.json`
  queda con `@playwright/test ^1.65.0`, `@types/node ^26.6.6` y `marked
  ^18.2.0`; el lockfile se **regeneró** con npm (`--package-lock-only`), no se
  editó a mano.
- **`bugfix/claude-imagen-gojose`, PR #16 (`0fb6693`)**: conviven los dos
  parches. La imagen base sube a FrankenPHP 1.13.6 / PHP 8.5.13 (que cierra
  CVE-2026-126714, con su mitigación cargada) y, encima, el binario se
  recompila en una etapa aparte con go-jose v3 parcheado (CVE-2026-116587). La
  builder y la base son la misma versión de FrankenPHP **y** de PHP, porque el
  binario enlaza libphp; ambas van fijadas por digest.
- **Enmienda 1 (`20fb8a7`)**: la lectura de capacidades del binario en la
  prueba de humo ahora **falla cerrado**. Antes se tragaba el error con
  `|| true`, de modo que un binario que no se podía leer pasaba por limpio.
  Ahora el binario tiene que existir y ser un archivo regular, y un error de
  lectura es un fallo, no «sin capacidad».

## Verificación

- Tarea 1: 144 tests de aceptación en verde.
- Tarea 2: `npm ci` + comprobación del lock (`LOCK_OK`).
- Tarea 3: 41 tests; build de la imagen + `humo-imagen.sh` (`HUMO_IMAGEN_OK`);
  `go version -m` sobre el binario (`GOJOSE_PARCHEADO_OK`); Trivy HIGH/CRITICAL
  con `--exit-code 1` y sin `--ignore-unfixed`: **0 hallazgos**.
- Final: suite completa `1821 passed, 27 skipped, 1 risky` (los 6 `failed` son
  los ambientales conocidos de `LosGitkeepDeStorageNoSeIgnoranTest`, que en un
  worktree no resuelven el `.git` externo dentro del contenedor; el guard se
  comprueba en el host, `GITKEEP_OK`); PHPStan nivel 8 sin errores; Pint PASS
  (501 archivos); `red-team-fuzzer` y `universal-pattern-detector
  --with-semgrep` con 0 hallazgos altos.

## Revisión

Codex (ronda 2) aprobó sin observaciones sobre el plan: «la revisión anterior
quedó corregida: capacidades con fail-closed y PHPStan con el comando
actualizado y exit=0». Gemini confirmó (segunda opinión, casa distinta del
constructor y del primer revisor). Veredicto final **APROBADO**.

## Estado

Todo commiteado en la rama, **sin push**: el plan saca el push, el PR y los
despliegues del alcance. El remoto queda en `0fb6693` (las tres fusiones) y el
endurecimiento de la Enmienda 1 (`20fb8a7`) está local, a la espera de que el
arquitecto decida subirlo.
