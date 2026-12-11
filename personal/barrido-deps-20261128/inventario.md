# Barrido de dependencias Hefesto (28-nov) — inventario

Alertas de Dependabot deshabilitadas en los repos (silenciadas a propósito): la auditoría se hizo local con
`composer audit --locked` y `npm audit --package-lock-only` sobre `origin/develop` (o `main`) de 22 repos con lockfile.
Detalle crudo: `audit/` y `resumen.tsv`.

| Repo | Base | Avisos | PR dependabot | Carril |
|---|---|---|---|---|
| calify-fit-api | develop ef8de5f | composer 7: symfony html-sanitizer/http-kernel/mailer/routing (CVE-2026-1337xx), league/csv | #41 playwright, #42 grupo menores, #43 marked | deps-calify-fit-api |
| hefesto-cotizador | develop c854948 | composer 7 (mismos) + npm astro moderate | — | deps-hefesto-cotizador (+ port de SecretosDeArchivo) |
| hefesto-portal | develop 3b062ed | composer 7 (mismos) | — | deps-hefesto-portal |
| recordatorios | develop 5173f99 | composer 7 (mismos) | — | deps-recordatorios |
| hefesto-scaffold | develop 7ce2117 | npm astro moderate (preset astro-react) | #135 setup-go, #136 marked, #137 setup-uv, #138 playwright; #134 back-merge hotfix | deps-hefesto-scaffold |
| hefesto-laravel-shared | develop 9681df1 | (sin lock; se audita al resolver) | #8 checkout 4→7, #9 activitylog ^5, #10 permission ^8 | deps-hefesto-laravel-shared |
| hefesto-arcop-open-gen-auditor | develop 5a592b7 | — | #6 checkout 4→7 | deps-hefesto-arcop-open-gen-auditor |
| hefesto-signudoc | develop 4719e6e | npm 7 moderate (typescript-eslint, minimatch; dev) | — | deps-hefesto-signudoc |
| ordenia-docker-coolify-supabase | main 8dd1810 | npm next moderate | — | deps-ordenia-docker-coolify-supabase |

Limpios: arcop-open-gen-auditor-sistema-completo, calify-fit, hefesto-laravel-ui, hefesto-studio-docker, portafolio,
recordatorios-mvp. Sin lock versionado (paquetes): hefesto-laravel-{acceso,arcop-panel,candados,centinela,mfa,
onboarding,panel-base}: pendiente auditarlos resolviendo dependencias.

Rama de cada carril: `chore/deps-20261128` en `~/ai-worktrees/deps-<repo>`, sin push.

## Paquetes hefesto-laravel-* (sin lock; resolución del 28-nov)
Sin avisos de seguridad en los 7. Suites: candados 161, centinela 191, mfa 307, onboarding 48 y arcop-panel (1 skip)
en verde. **Rojos previos (no de deps, sin diagnosticar):** hefesto-laravel-acceso — 3 tests de CandadosDeAccesoTest
dan 404 en vez de 200; hefesto-laravel-panel-base — PluginTest lanza TypeError (string donde Laravel espera Closure).
PR abiertos: acceso #10, arcop-panel #7. Detalle: paquetes-laravel.md. Pendiente borrar ~/.cache/deps-audit-paquetes
(permiso denegado al rm).

## Clasificación (en curso)
- hefesto-scaffold: #135, #136, #137, #138 aplicables; #134 (back-merge hotfix CVE-2026-126714) sigue necesario, va
  aparte. astro preset 7.4.1 → 7.4.13. Constructor haiku.
- hefesto-cotizador: symfony 8.1.12/13 + league/csv 9.30.0; astro 7.4.13; port SecretosDeArchivo (rojo 6/19 → 19/19).
  Constructor sonnet (suite con Postgres en Docker).
- ordenia-docker-coolify-supabase: next 16.4.3 → 16.4.5 (7 GHSA moderate). Constructor haiku.
- hefesto-arcop-open-gen-auditor: #6 checkout 4→7 aplicable (fija por tag `@v7`; SHA 3d3c42e5… si se quiere fijar).
  Base verde (Pest 86/1 skip, PHPStan, Pint, audit 0). Constructor haiku.
- hefesto-signudoc: typescript-eslint 8.74.0 (minimatch 11.0.9), lock-only; 589/589 tests, build OK, audit 0. Ojo PR
  #2 (feature/puente-hefesto) toca el lock: si entra antes, regenerar. Constructor haiku.
- hefesto-laravel-shared: #8 checkout 4→7 aplicable (Tarea única). **Majors para César:** #9 activitylog ^5 ROMPE
  (10 fallos: la tabla activity_log ya no se crea sola; AuditoriaEsObligatoriaTest, LimpiarDatosOperativosCommandTest,
  TestbenchDescribeElSistemaTest); #10 permission ^8 (dev) pasa igual que la base (617/14 skip). Consumidores de
  activitylog ^4.12: calify-fit-api, hefesto-cotizador, hefesto-laravel-mfa, hefesto-scaffold (y cas-graneros, que vive
  en ~/Dev/personal pese al nombre: revisar entidad). `--prefer-lowest` cae entero (156) por un problema previo con
  Laravel 12.8/testbench 10.2/pest 4.0.0. Constructor haiku.
- recordatorios: league/csv 9.30.0, symfony html-sanitizer/http-kernel 8.1.13, mailer/routing 8.1.12 (+http-foundation
  8.1.13), lock-only; audit limpio, PHPStan OK. Pest: 8 rojos de entorno (DB/WAITLIST_HASH_SALT) que pasan con MariaDB
  propio. Constructor haiku.
- hefesto-portal: league/csv 9.30.0, symfony 8.1.12/13 (lock-only, 10 paquetes); audit limpio, PHPStan 8 OK. Pest
  2628 ok / 74 skip / 86 rojos idénticos con el lock viejo (sin pdo_pgsql ni registro Postgres en el host; el CI sí lo
  levanta). Criterio: sin fallos nuevos vs base. Constructor haiku.

## Ojo al publicar (28-nov, dato de dev-74)
strix-guard elige la allowlist del operador por el basename del worktree: los `deps-<repo>` no usan la del repo y
pueden bloquear pushes legítimos. Al publicar: si bloquea, empujar desde un worktree con el nombre exacto del repo
(`git worktree add ~/ai-worktrees/<repo> chore/deps-20261128`). gitleaks no admite mezclar [allowlist] con [[allowlists]].
