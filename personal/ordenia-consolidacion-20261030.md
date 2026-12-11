# Ordenia: consolidación no destructiva (2026-10-30)

PR: https://github.com/buguenocesar92/ordenia-docker-coolify-supabase/pull/2 (`feature/consolidacion-ordenia-20261030` → `endurecimiento-seguridad`, 8 commits, HEAD `3455107`). **Sin mergear.**

`origin/main` (8dd1810), `origin/coolify` (559eb02) y `origin/endurecimiento-seguridad` (2066530) no se movieron. Los checkouts originales siguen con 42 y 28 entradas sin commitear.

## Respaldo

`/home/cesar/Respaldos/ordenia-consolidacion-20261030/` (permisos 700): `ordenia.bundle`, `ordenia-docker.bundle` (verificados), `arbol-ordenia/`, `arbol-ordenia-docker-coolify-supabase/` (coinciden con el original sin `node_modules` ni `.next`), `status-*.txt`, `worktrees-ordenia.txt`.

Worktree: `/home/cesar/Dev/worktrees/ordenia-consolidacion-20261030`.

## Qué rama despliega Coolify

**`coolify`, según el repo, sin confirmar en Coolify.** Fuente: `.superpowers/minimax/coolify/plan.md:3-4` del checkout docker. Ese plan nunca se construyó (3 rondas sin cambios). `docs/DESPLIEGUE-COOLIFY-SUPABASE.md` no nombra rama y dice que Coolify aún no estaba instalado. Desde aquí no hay acceso a Coolify. `ordenia.hefesto-studio.cl` y `ordenia-docker-coolify-supabase.hefesto-studio.cl` responden 404, lo que no descarta otro host.

**Riesgo:** `origin/coolify` sigue con next 16.3.4, vulnerable al CVE crítico. Si algún recurso de Coolify apunta ahí, corre código vulnerable.

## Qué difería del estado conocido

- El checkout docker está en `plan/ordenia-docker-coolify-supabase-w4-2026-10-20` (559eb02), no en `main`. Su `main` local va 2 commits detrás de origin, así que su árbol **no** tenía next 16.4.3.
- Los «15 extra» (rate-limit, headers, limits, http, auth-messages, classify, vault, layout, actions) ya estaban en la base con blob idéntico. Solo eran propios de docker `docs/DIVERGENCIA.md`, `tests/divergencia.test.mjs`, y cambios en `tests/app.test.mjs` y `VALIDACION.md`.
- El repo es **público**.

## Qué se portó

- Nuevos: `002_ordenia_rls.sql`, `lib/log.ts`, `lib/version.ts`, CI, `.gitleaks.toml`, `eslint.config.mjs`, `scripts/{respaldo,restaurar}.sh`, `docs/CONTRATO-RESPALDO.md` y los archivos de prueba.
- Reemplazados (superconjunto de la base, comprobado por diff): rutas `connections`, `entries`, `health`, `ingest`, `rules`, `folders`, `organizer`, `reset-password`, `db/index.ts`, `proxy.ts`, `package.json`, `tests/app.test.mjs`, `docs/ROL-DE-APLICACION.md`.
- next 16.4.3 con el lockfile de `3a19b1a`.
- No portados: `docs/DIVERGENCIA.md` y su test (obsoletos tras la consolidación; siguen en el respaldo).

## Defectos encontrados y corregidos

1. `/api/ingest` fallaba con **todo** mensaje de WhatsApp: `column "usuario_id" does not exist`. Reproducido en Postgres, con rojo registrado.
2. `ci.yml` era YAML inválido: GitHub no ejecutaba ningún job. Solo se vio al publicar; ahora hay test.
3. `x-request-id` del cliente se aceptaba sin validar.
4. La prueba "real" de RLS usaba una tabla inventada; se reemplazó por `tests/rls-real.test.mjs`.
5. Hallado por el revisor: `scripts/migrate.mjs` **solo aplica 001**. La guía ahora indica aplicar 002 con `psql`; el script no se tocó.

## Resultados

| Comprobación | Resultado |
|---|---|
| `npm ci`, `tsc`, build | OK |
| `npm audit` | 0 vulnerabilidades |
| `npm test` (sobre `2a031fa`) | 56: 48 pasan, 0 fallan, 8 omitidos (RLS real sin Postgres) |
| RLS real, Postgres 16 desechable, rol sin privilegios | 8/8 |
| bats / shellcheck | 12/12 / limpio |
| gitleaks con historia | sin hallazgos |
| red-team-fuzzer / universal-pattern-detector | salida 0 según `verificacion.txt` del constructor |
| CI GitHub en `3455107` (push y pull_request) | verde |
| App standalone con `ordenia_app` y stub de Auth | login genérico, límite de login, 429 con `Retry-After`, guardado por WhatsApp con titular correcto, duplicados, VINCULAR, CSP, 401/403 |

Revisión de arquitecto (Claude, zona sensible): plan principal APROBADO en la ronda 2 sobre `2a031fa`; plan del arreglo de CI con salida 0.

## Salvedades del proceso

- El sistema mató `minimax-construye.sh` por falta de memoria después de la aprobación. El veredicto y `revisado-head.txt` coinciden con `2a031fa`, y el constructor llegó a escribir su informe de cierre, pero **no vi directamente la salida 0 de ese plan**. El swap estaba lleno (8 GiB) durante la sesión.
- Por ese aviso no relancé MiniMax: el arreglo de `ci.yml` lo construyó `ARQUITECTO_ESTRICTO=0 claude -p` (sonnet) con plan sellado propio, `ordenia-ci-yaml-20261030`.
- Falló mi primera prueba de 429 por un error mío (límite 25 con 15 peticiones); repetida con límite 10, pasa.
- Tras `3455107` no repetí localmente `npm test` completo; lo cubre el CI.
- **No probado:** Supabase real, login exitoso, flujo autenticado en navegador, Coolify, activación real del rol, y `FORCE RLS` con funciones `SECURITY DEFINER` cuyo dueño no sea superusuario. Las pruebas de RLS no corren en CI (no hay Postgres allí).

## Decisiones pendientes de César

### 1. Mergear el PR #2

No conviene apuntarlo a `main`: las historias no se conectan. Tras mergear, seguir en la decisión 2.

### 2. Destino de `origin/main`

Recomendado, sin reescribir nada: fusión con `--allow-unrelated-histories` por PR. Ensayada en clon desechable: sin conflictos y con 0 diferencias contra la rama consolidada.

```bash
cd ~/Dev/personal/ordenia
git fetch origin
git worktree add -b feature/unificar-main /home/cesar/Dev/worktrees/ordenia-unificar-main origin/main
cd /home/cesar/Dev/worktrees/ordenia-unificar-main
git merge --no-commit --no-ff --allow-unrelated-histories -X theirs origin/endurecimiento-seguridad
git diff --stat origin/endurecimiento-seguridad   # debe salir vacío
git commit -m "chore: unifica main con la historia real de desarrollo"
git push -u origin feature/unificar-main
GH_TOKEN="$(gh auth token --user buguenocesar92)" gh pr create -R buguenocesar92/ordenia-docker-coolify-supabase --base main --title "chore: unifica main con la historia real de desarrollo" --body "Une historias sin reescribir main."
```

Alternativa: dejar `main` como está y declarar otra rama como troncal. Exige cambiar la rama por defecto y deja dos historias vivas; no la recomiendo.

### 3. Rama de despliegue y orden

Antes: confirmar en Coolify qué rama usa. Si es `coolify`, tras el paso 2 avanza por fast-forward (`main` desciende de 559eb02):

```bash
git push origin origin/main:refs/heads/coolify
```

Pero **este push despliega** si Coolify tiene autodeploy. Orden obligatorio: respaldo de base → aplicar `002` con `psql` → comprobar funciones con `\df` → push/despliegue. Al revés, WhatsApp responde 500.

Si Ordenia ya está corriendo desde `coolify`, hay un arreglo rápido del CVE, independiente de todo esto: `git push origin 3a19b1a:refs/heads/coolify` (fast-forward, solo next). Requiere el mismo cuidado con autodeploy.

### 4. Activar RLS real

Mientras `DATABASE_URL` use el rol administrador, las políticas no protegen. Pasos en `docs/ROL-DE-APLICACION.md`. Probar primero en Supabase self-hosted.

### 5. Retirar los checkouts (después de 1 y 2)

Comprobar que no hay nada único y **mover**, no borrar:

```bash
cd ~/Dev/personal/ordenia-docker-coolify-supabase
git fetch origin
for f in $( { git diff --name-only HEAD; git ls-files --others --exclude-standard; } | sort -u); do
  [ "$(git hash-object "$f")" = "$(git ls-tree origin/main -- "$f" | awk '{print $3}')" ] || echo "DIFIERE $f"
done
```

Diferencias esperadas (verificadas contra `3455107`):

- Más nuevas en la rama: `app/api/ingest/route.ts`, `proxy.ts`, `docs/ROL-DE-APLICACION.md`, `supabase/migrations/002_ordenia_rls.sql`, `package.json`, `.github/workflows/ci.yml`, `tests/app.test.mjs`, `tests/ci.test.mjs`, `tests/rls.test.mjs`, `VALIDACION.md`.
- Solo en el respaldo: `docs/DIVERGENCIA.md`, `tests/divergencia.test.mjs`.

Cualquier otra se revisa. Luego:

```bash
mv ~/Dev/personal/ordenia-docker-coolify-supabase ~/Respaldos/ordenia-consolidacion-20261030/checkout-docker-retirado
```

`~/Dev/personal/ordenia` puede quedar como checkout de trabajo, cambiando a la troncal cuando sus 28 entradas estén revisadas. Su worktree `fix/cve-20261029` (0679d9c) es equivalente en `package.json` y lockfile a `bugfix/cve-20261029` y queda redundante.

### 6. Otros

- Repo público: confirmar que debe seguir así.
- Añadir devDep `eslint`: hoy el paso de lint del CI no hace nada real.
- Añadir Postgres al CI para `tests/rls-real.test.mjs`.
- `.superpowers/` aparece como no rastreado en este worktree: no commitear.
