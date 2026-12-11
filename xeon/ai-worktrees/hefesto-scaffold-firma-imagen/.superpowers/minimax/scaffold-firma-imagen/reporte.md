# Reporte de construcción — `scaffold-firma-imagen`

Repo: hefesto-scaffold · worktree `/home/cesar/ai-worktrees/hefesto-scaffold-firma-imagen` · rama
`feature/scaffold-firma-imagen` (base `a62d497`).

Plan: `.superpowers/minimax/scaffold-firma-imagen/plan.md` (4 tareas). Toda la evidencia con su código de salida
real está en `verificacion.txt`.

## Qué quedó hecho

| Tarea | Commit | Qué |
|---|---|---|
| 1 | `4fa6bda` | `.github/workflows/imagen.yml` (publica en ghcr.io por SHA y por canal, SBOM CycloneDX, firma por digest, atesta y verifica) + `tests/Feature/WorkflowDeImagenFirmadaTest.php` (11 tests) + `'imagen'` en `WORKFLOWS_HOSPEDADOS` |
| 2 | `478865d` | El preset `completo` pone `<cuenta>/<slug>` en la guarda de `imagen.yml` + `tests/Generador/ImagenFirmadaDelProyectoTest.php` (4 tests) + el arreglo de `PresetsRealesTest` |
| 3 | `0fd4a2d` | Sección «Imagen firmada del proyecto» en `docs/CI-CD-SUPPLY-CHAIN.md` + entrada en `CHANGELOG.md` + el test de la guía (5 tests) |
| 4 | — | Lint, PHPStan y escáneres (sin commits: nada cambió) |

## Verificación (códigos de salida reales en `verificacion.txt`)

| Tarea | Comando | exit |
|---|---|---|
| 1 | pest `WorkflowDeImagenFirmadaTest` (rojo, workflow inexistente) | 2 (falló: es lo que se pedía) |
| 1 | pest `WorkflowDeImagenFirmadaTest` + `CiDelNucleoTest` + `WorkflowDeDespliegueTest` + `LosTestsDelGeneradorNoViajanTest` | 0 |
| 1 | `actionlint .github/workflows/imagen.yml` | 0 |
| 1 | `tools/security/check-workflow-policy.sh` | 0 |
| 2 | pest `ImagenFirmadaDelProyectoTest` (rojo, preset sin `imagen.yml`) | 1 (falló solo el test de la guarda) |
| 2 | pest `ImagenFirmadaDelProyectoTest` + `PresetsRealesTest` + `WorkflowDeImagenFirmadaTest` | 0 |
| 2 | phpstan `presets/completo/Preset.php` | 0 (`[OK] No errors`) |
| 3 | pest `ImagenFirmadaDelProyectoTest` (rojo, sin la guía) | 1 (falló) |
| 3 | pest `ImagenFirmadaDelProyectoTest` | 0 (5 tests) |
| 4 | `pint --test` de los cinco archivos | 0 (`{"tool":"pint","result":"passed"}`) |
| 4 | `phpstan analyse` (proyecto entero) | 0 (`[OK] No errors`) |
| 4 | pest de los ocho archivos del plan | 0 (sin `failed`) |
| 4 | `actionlint .github/workflows/imagen.yml` | 0 |
| 4 | `tools/security/check-workflow-policy.sh` | 0 |
| final | `gitleaks git --log-opts="origin/develop..HEAD" .` | 0 (`no leaks found`) |
| final | `red-team-fuzzer .` | 0 (0 ALTO, 0 MEDIO) |
| final | `universal-pattern-detector --with-semgrep .` | 0 (0 ALTO, 0 MEDIO, 1 BAJO preexistente) |

## Lo que quedó fuera, y por qué

- **El `BAJO` del detector de patrones** (`presets/completo/Preset.php:38`, método `operaciones` con 92 líneas) es
  **preexistente**: el mismo archivo en `a62d497` ya tiene 90 líneas y el detector lo marca igual (comprobado
  corriendo el detector sobre esa versión). No lo introduce este carril y no lo arregla: la Tarea 2 del plan exige
  explícitamente que la cantidad y el orden de las operaciones del preset no cambien, y partir el método es otra cosa.
- **Dos tests de `tests/Feature/HigieneDeDespliegueTest.php` fallan en este worktree** («la contraseña de plantilla…»
  y «la contraseña de cifrado de los respaldos…»): el worktree no tiene `.env`, así que `config('app.key')` está vacío y
  `CredencialesDePlantilla::comprobar()` sale antes de revisar nada (`packages/hefesto/laravel-shared`). Es del
  entorno, no del cambio: ninguno de los archivos del carril participa en esa comprobación.
- **Lo que el plan deja fuera de alcance** sigue fuera: que la isla baje la imagen de GHCR y la verifique
  (`isla-desplegar`), el timer de canales, tocar los `docker-compose*.yml` o el `Dockerfile`, escanear con Trivy antes
  de publicar y atar la publicación de `develop` al CI verde.

## Revisión del arquitecto

- **La compuerta de entrega pasó**: `claude-arquitecto.sh revisar` llegó al modelo sin quejarse de la evidencia
  (el `verificacion.txt` tiene el comando de cada tarea del plan con su código de salida real, y no queda nada sin
  commitear).
- **Codex (revisor independiente, solo lectura)**: `VEREDICTO: APROBADO` — «el diff cumple el plan, los tests
  cubren los criterios previstos, no detecté problemas de seguridad ni cambios fuera de alcance» (`revision-2.md`).
  Queda **provisional** porque el diff toca `.github/workflows/imagen.yml`, que es zona sensible (CI): la aprueba
  Codex, no MiniMax, y hace falta una segunda opinión para confirmar.
- **La confirmación no se pudo hacer en esta corrida**: `claude-arquitecto.sh confirmar` salió con 6 (nadie en la
  cadena tiene cuota): Gemini está en enfriamiento de 30 min y Copilot también. No bloquea nada de esta tarea
  (push, PR y publicación están fuera de alcance), pero la aprobación queda pendiente de otro arquitecto.
- **Dos intentos fallidos por el entorno, no por el trabajo** (quedan registrados en `revision-1.md` y en el log):
  - Codex y Gemini corren aislados con `bwrap`, y este host no permite namespaces de usuario sin privilegios
    (`bwrap: No permissions to create a new namespace`): el revisor no podía ni leer el repo. Con
    `CODEX_SIN_AISLAR=1` (el codex conserva su propio sandbox de solo lectura y este worktree no tiene ningún
    `.env`, llave ni credencial sin versionar) Codex sí revisó de verdad.
  - La primera ronda de Codex devolvió `CAMBIOS` con el motivo «no pude leer el plan, diff ni tests»: era ese
    bloqueo del sandbox, no un defecto del diff.

## Notas de ejecución

- El commit del plan venía como `git commit --only -- <rutas> -m "…"`: con git, el `-m` después de `--` se toma por
  una ruta. Se usó `git commit --only -m "…" -- <rutas>`, que es lo mismo.
- Los *warnings* de Pest (81 en el conjunto de la Tarea 1, 597 en toda la suite `tests/Generador`) ya estaban en la
  línea base; el `1 risky` de `CiDelNucleoTest` también (comprobado con el archivo en su versión de `a62d497`).
- No se tocó `supply-chain.yml`, `desplegar.yml`, `migrar.yml`, los `docker-compose*.yml` ni el `Dockerfile`, y no
  se ejecutó `cosign`, `docker push` ni nada contra GitHub.
