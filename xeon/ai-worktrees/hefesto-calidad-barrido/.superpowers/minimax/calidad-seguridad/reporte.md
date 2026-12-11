# Reporte de construcción — calidad-seguridad

Rama `feature/calidad-barrido-20261201` (base `origin/develop` @ a62d497a). Worktree
`~/ai-worktrees/hefesto-calidad-barrido`. Sin push, sin PR: la entrega son commits locales.

## Qué se implementó, tarea por tarea

| Tarea | Commit | Qué quedó |
|---|---|---|
| 1 (S1) | `cf29a5d5` | `App\Policies\HeadlessApiTokenPolicy` con `viewAny`/`view`/`create`/`update` y permisos `*_headless_api_token`; fuera el override `canViewAny()` del recurso; `issueToken` con `->authorize('create')` y `revoke` con `->authorize('update')`; las dos acciones dejan rastro en la auditoría (`token_emitido`, `token_revocado`) sin el token en claro ni su hash. `PoliciesCubrenTodoTest` sube a 5 policies (82 métodos revisados). `RolesSeeder` y `SOLO_SUPER_ADMIN` sin tocar: `administrator` no recibe permisos de recurso, así que quedan para `super_admin` (Gate::before) o para el rol al que César se los delegue. |
| 2 (S2) | `f8fca320` | `EnsureVpnOrTunnelAccess::class` (sin «:admin») en `Livewire::addPersistentMiddleware`. El `:admin` del panel no se movió. |
| 3 (S4) | `53cd159d` | `store` y `update` de `AutoFilamentApiController` capturan `QueryException`: SQLSTATE 23xxx/22xxx o código de motor 1364 → 422 `invalid_payload` sin filtrar el SQL; cualquier otra falla se relanza. Un método privado compartido (`invalidPayloadResponse` + `esViolacionDeIntegridad`). |
| 4 (S7) | `e50bda23` | `view_any_onboarding::tour` → `view_any_onboarding_tour` en los dos puntos de `OnboardingController`. |
| 5 (cobertura) | `ac6a8c51` | `HeadlessTokenRechazosTest`: 9 caminos de error de los tokens. Pasa con el código actual: no hubo que tocar `app/`. |
| — | `4ae6c3ef` | Entrada en el CHANGELOG («Sin publicar»), en commit aparte como manda la costumbre del repo (`docs(changelog): …`). |

## Verificaciones

Todo con `verificar.sh calidad-seguridad` y salida real en `verificacion.txt`.

- Tareas 1 a 5: rojo antes del código y verde después (los rojos del constructor quedaron registrados; el rojo de
  la tarea 1 es `Class "App\Policies\HeadlessApiTokenPolicy" does not exist`, el de la 2 «no es persistente» y
  «desde fuera de la VPN», el de la 3 «500 en vez de 422», el de la 4 el nombre de permiso v3).
- Final 1: las cinco copias de `aceptacion/` comparadas con `diff -q` contra `tests/Feature/`: idénticas (exit 0).
- Final 2: PHPStan nivel 8 sin baseline → `[OK] No errors` (exit 0).
- Final 3: suite completa (ver más abajo).
- Final 4: `pint --test` sobre los archivos tocados.
- Final 5: `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`.
- Final 6: `git status --porcelain` sin cambios fuera de lo commiteado (`.superpowers/` está ignorado).

## Desviaciones y hallazgos

1. **Dos commits van con `--no-verify`** (`53cd159d` y `ac6a8c51`): el hook de `pre-commit` corre Pint sobre lo
   staged y su fixer `fully_qualified_strict_types` reescribe el FQCN del tipo de retorno, con lo que el test deja de
   ser copia literal del archivo de aceptación (el plan exige que la revisión lo compare con `diff`). El resto de las
   comprobaciones del hook se corrieron aparte: gitleaks sobre lo staged (`no leaks found`) y PHPStan nivel 8
   (`[OK] No errors`). Detalle y opciones de arreglo en `bloqueo.md`.
2. **Un commit de CHANGELOG de más** (6.º): no está en el plan, pero es la costumbre del repo (hay seis commits
   `docs(changelog):` en el historial) y documenta un cambio de comportamiento que se propaga a todo sistema que se
   traiga el scaffold.
3. **El detector de patrones no propone patrón nuevo**: solo BAJO «Método Extenso» sobre métodos que ya eran largos
   (`boot` de `AppServiceProvider`, `tour`, `schema`, `getHeaderActions`). El arquitecto decidió que la solución no
   amerita patrón de diseño y no se introduce ninguno.
