# CI de plataforma-graneros PR #128

## Causa
- Job «personas — Pint + PHPStan + Pest» (run 46093239949, headSha 9a76c7b) falla en el paso «Auditoría de dependencias»,
  `.github/workflows/ci.yml:184-185` (`composer audit --no-dev --format=plain`). Pint y PHPStan pasan; Migraciones y Pest se saltan.
- Avisos publicados 22-25 nov contra los `composer.lock` de develop: personas 7 (league/csv 9.28.0, symfony html-sanitizer 7.4.23,
  http-kernel 7.4.23, mailer 7.4.22 x2, routing 7.4.23 x2); registro-accesos, escaneo-archivos, mensajeria y firma 5 cada uno
  (http-kernel, mailer x2, routing x2). Sus jobs (el bloque de `ci.yml:287-288`) fallarán igual al terminar.
- Los runs programados de develop del 26 y 27-nov ya salen en failure (el 25-nov fue success); el último verde con cambios es 9a07e98e (23-nov).

## Clasificación
(a) deriva de dependencias / composer audit. Preexistente: el diff de la rama es 17 líneas de `docker-compose.yml`, ningún lock;
origin/develop (9a07e98) tiene los mismos locks. No es el YAML ni el merge.

## Evidencia local
- `composer audit --locked --no-dev --format=plain` (ojo: sin `--locked` y sin vendor dice «No packages») sobre los locks de develop: exit 1, avisos arriba.
- Tras el arreglo: los cinco dan «No security vulnerability advisories found» y `composer validate` válido.
- personas: `composer install`, `pint --test`, `phpstan analyse` en 0 (No errors). Pest NO corrido (necesita MariaDB/Redis; queda al CI).

## Rama de arreglo
`bugfix/ci-composer-audit-symfony-20261127` desde origin/develop, worktree `/home/cesar/ai-worktrees/ci-fix-plataforma-audit`.
Commits locales: ca806d3 (plan), 090af30 (locks: symfony 7.4.24/25, mailer 7.4.24, league/csv 9.30.0 solo en personas).
Plan sellado: `.superpowers/minimax/ci-composer-audit/plan.md`.

## Constructor y revisión
Constructor MiniMax (minimax-construye.sh, sin salida 6). Verificación con verificar.sh tareas 1 y 2.
Revisión: cadena gemini,claude,claude-api; respondió claude (opus): APROBADO (revision-2.md). Gemini no dio veredicto (la revisión 1 falló por bwrap sin namespaces).
Observación: league/csv 9.30.0 exige PHP ^8.3 y `personas-graneros/composer.json:15` declara ^8.2; Dockerfile y CI usan 8.4, sin impacto real.

## Pendiente
- Sin push, sin PR, sin CI (dev-49 reserva CI muni hasta ~05:30).
- Cuando se libere: push de la rama y PR a develop; fusionado en develop, el PR #128 se actualiza con develop (o se rebasea) para quedar verde.
- Pest de los cinco servicios solo se verá en CI.

## Publicación (actualización 28-nov 00:15)
- Push de `bugfix/ci-composer-audit-symfony-20261127` hecho (alias git@github-graneros) y PR #129 a develop (head 090af30).
- Los 12 checks del PR #129 siguen `pending` desde las 23:15 (>1 h), sin run iniciado. No hay merge ni paso 3 (merge de develop en #128).
- Causa de la cola: `CI_REPOS=seguridad-graneros` en el entorno de systemd --user y en ci-xeon-despachador.service. El despachador solo atiende
  seguridad-graneros (su log muestra «14 job(s) esperan slot» de seguridad y nada de plataforma-graneros), aunque admin-slots.sh haya
  asignado los slots 1-3 a Graneros. Esa variable es una reserva puesta por otra sesión; no la toqué ni relancé CI.
- Para seguir: incluir plataforma-graneros en CI_REPOS (o restaurar la lista muni) y reiniciar el despachador; entonces verde estricto en #129,
  merge --merge sin --delete-branch, y luego merge de origin/develop en #128 (sin rebase), push, verde estricto y merge.
