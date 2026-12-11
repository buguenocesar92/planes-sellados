# Bloqueo: falta la evidencia de CI (Tarea 2 del plan v2)

Salida literal del intento de obtener la evidencia exigida:

```
$ gh api repos/Graneros-Municipalidad/control-acceso-graneros/commits/7fe5c388c926d781235d44caa93aca5fcd00a62c
{"message":"No commit found for SHA: 7fe5c388c926d781235d44caa93aca5fcd00a62c", ...} (HTTP 422)

$ gh api repos/Graneros-Municipalidad/control-acceso-graneros/commits/7fe5c388c926d781235d44caa93aca5fcd00a62c/check-runs
{"message":"No commit found for SHA: 7fe5c388c926d781235d44caa93aca5fcd00a62c", ...} (HTTP 422)
```

## Causa

El commit `7fe5c38` **nunca se publicó**: la rama `chore/claude-deps-menores-20261206`
no existe en el remoto (`git ls-remote --heads origin` no la lista) y el commit no
existe en GitHub. Sin el commit en GitHub no hay checks, y `ci-github.sh` no puede
cerrar en verde para el SHA `7fe5c38`.

El push es del arquitecto: el plan v1 lo dejó en «Fuera de alcance» («Sin push, PR,
merge ni tag (los hace el arquitecto)») y el plan v2 lo repite («el push requerido
para que exista el commit en GitHub es una precondición del arquitecto»). Esta
sesión tiene prohibido hacer push, PR ni merge, así que la Tarea 2 no se puede
ejecutar.

## Estado del resto del carril

- Tarea 1: cumplida sin cambios nuevos. `HEAD` = `7fe5c38`, árbol limpio, `composer.json`
  intacto (Shield `~4.2.0`, MFA `^1.26`, Muni UI `^0.22`), lock con `laravel-muni-mfa`
  `v1.26.3` y `laravel-muni-ui` `v0.22.4`, `CLAUDE.md:278-280` con la tabla al día.
- Tarea 3: cerrada. Se anexó la verificación del diff y del árbol (`exit=0`) más los dos
  escáneres (`red-team-fuzzer --base c5ed81f .` → 0 ALTO / 0 MEDIO, `exit=0`;
  `universal-pattern-detector --with-semgrep --base c5ed81f .` → sin hallazgos ALTO,
  `exit=0`). Ver `verificacion.txt`, últimos bloques.

## Qué hay que hacer para desbloquear

1. Rebase/rehacer el carril sobre la rama de Dependabot vigente: el base actual
   (`c5ed81f`, PR #199) está cerrado y `develop` yaadvanced con `laravel/framework`
   `v13.46.0` (PR #206) y con el PR #207 abierto (`8862815`), que además sube
   `livewire/livewire` a `v4.4.12`. Ver `anexo-bloqueo-ci.md`.
2. Publicar la rama (push del arquitecto) para que el commit exista en GitHub.
3. Anexar la evidencia: `bash $S/verificar.sh deps-menores final 'bash .../ci-github.sh --repo Graneros-Municipalidad/control-acceso-graneros --sha "$(git -c core.fsmonitor= rev-parse HEAD)" --intervalo 120'`
   y dejar el bloque en `exit=0`.
4. Volver a `revisar deps-menores`.
