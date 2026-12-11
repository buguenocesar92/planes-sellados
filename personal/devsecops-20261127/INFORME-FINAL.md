# DevSecOps xeon-x99 — informe final (2026-11-27)

Cambio de modelo: Fable se agotó a las 17:43 (vuelve el 4-dic). Desde entonces el arquitecto es Opus 5.5 y los
constructores son haiku/sonnet. La revisión va primero a Antigravity y queda Opus de respaldo. Gemini y DeepSeek
siguen vetados en muni.

## Métricas antes / después

| Métrica | Antes (12:14) | Después (~21:30) |
|---|---|---|
| Contenedores healthy | 22 de 46 | 39 de 50 |
| Contenedores sin healthcheck | 24 | 10 (detalle abajo) |
| RAM disponible del host | 31,8 GB | 28,7 GB (detalle abajo) |
| Repos auditados por CVE_Watcher (muni) | 51 | 32 |
| Repos auditados por CVE_Watcher (personal) | 31 | 27 |
| Severidad `DESCONOCIDA` (muni) | 645 | 62 (enriquecidas desde NVD) |
| Worker de seguridad, contenedor de prueba | 946 MiB stock | 221 MiB con prefork (−77 %) |

**Los 10 sin healthcheck:**
- 7 son contenedores de test efímeros (pest, seg-mfa, seg-int11r45).
- 3 son db, redis y osrm de seguridad-graneros. Siguen sin recrear por orden de dev-49; su YAML ya está commiteado.

**La RAM disponible bajó** porque se agregaron SignuDoc y corren contenedores de test y suites de otras sesiones.
No es una regresión de los `mem_limit`.

## Por fase

1. **Herramientas.**
   - Instaladas: rtk 1.2.1, sloppy 1.8.3 (modo reporte), safe-anything 1.1.0 (`--offline` en muni) y graphify
     0.9.121 (sin red).
   - codebase-memory indexó laravel-muni-shared y hefesto-portal.
   - No se instaló OXR ni xtool.
   - Detalle: `herramientas.md`.
2. **CVE_Watcher.**
   - Se excluyeron worktrees, backups y tmp, y se encadenó safe-anything.
   - Está en ai-core PR #3, sin merge: el cron de las 06:00 sigue corriendo el código viejo.
   - Se archivaron 2 clones residuales en `~/Dev/_archivo-20261127/`.
   - Detalle: `cve-watcher.md`.
3. **Healthchecks, `restart` y `mem_limit`.**
   - Hefesto: PR #36 (hefesto-portal), #34 (recordatorios), #1 (vigilancia-ia) y #1 (xeon-monitor).
   - muni: 9 ramas locales `feature/healthchecks-20261127`, todas APROBADAS, con 15 contenedores recreados y healthy.
   - No se interrumpió ferias, seguridad ni paginaweb.
   - Detalle: `healthchecks-*.md`.
4. **queue-prefork.**
   - Solo seguridad-graneros: `feature/queue-prefork`, 6 commits, APROBADA por Opus en la ronda 2.
   - `QUEUE_PREFORK` queda apagado por defecto. Paquete fijado al commit auditado `9178f846`.
   - ferias y hefesto-portal no lo integran: con `queue:work` sobre PHP ZTS el paquete no logra forkear.
   - Auditoría: `~/Dev/reports/muni/queue-prefork-auditoria-20261127.md`.
5. **SignuDoc.**
   - Espejo privado en hefesto-signudoc #2 (se corrigió un IDOR en webhook-deliveries).
   - Cliente en hefesto-portal #37, con API key, webhooks HMAC y Postgres propio en Contabo.
   - Detalle: `signudoc.md`.

## Pendiente (con causa)

- **Push y PR** de las 9 ramas muni de healthchecks y de `feature/queue-prefork`. Esperan que dev-49 libere el CI.
  En seguridad-graneros falta además traer develop por merge y resolver `CHANGELOG.md`.
- **Recrear db, redis y osrm de seguridad-graneros:** solo cuando dev-49 lo autorice.
- **Para César:**
  - Encender `QUEUE_PREFORK` en producción.
  - Abrir el issue upstream del arreglo ZTS.
  - Mergear ai-core #3 (activa el watcher nuevo en el cron).
  - Merge de vigilancia-ia #1: va a main y su timer despliega.
- **Observaciones abiertas en SignuDoc:**
  - Una key filtrada puede rotarse a sí misma.
  - 2 rutas admin no se filtran por tenant.
  - Las plantillas no fuerzan OTP.
- **Limpieza que el entorno no permitió** (se denegó el permiso; nadie lo monta y no hay trabajo sin commitear):
  - Worktrees `~/ai-worktrees/{ferias-api-graneros,hefesto-portal}-queue-prefork` y `seguridad-graneros-qp-base`.
  - Copia `~/ai-worktrees/seg-prefork-test-app`.
  - Contenedores `pest-qp-db` y `pest-qp-redis`, y la red `qp-test-net`.
  - En `/tmp/claude-1000`: `sl.json`, `sl.err` y `rtk-home/`.
  - Tras el merge: `~/ai-worktrees/hefesto-portal-signudoc` (tiene vendor y un `.env` de test).
- **Ofrecido y sin respuesta:** segunda ronda de ruido en los secretos de CVE_Watcher (plantillas `.claude/skills`,
  claves web de Firebase y comentarios).

## Publicación (2026-11-27, cierre por orden de dev-49: despachador muni solo para seguridad-graneros hasta ~05:30)

Todas las ramas se publicaron con `git merge origin/develop` (sin rebase). Nada a main, sin tags ni deploy. Ningún fallo de CI se corrigió, así
que no hubo constructor que registrar (haiku/sonnet/MiniMax: no usados).

| repo | PR | CI | develop | nota |
|---|---|---|---|---|
| seguridad-graneros (healthchecks) | #375 | en cola (0 pass, 6 pend) | abierto | develop traído por merge sin conflictos; `compose config -q` válido (base y base+prod). Puede avanzar (es seguridad). |
| seguridad-graneros (queue-prefork) | #374 | en cola (1 pass, 5 pend) | abierto, no fusionar | Orden de dev-49/César: la coordina R7. PR abierto antes de la orden; se deja así. Merge con conflicto de CHANGELOG resuelto dejando ambas entradas; PHPStan OK; 14 tests de queue-prefork OK. |
| cas-graneros | #7 | en cola (7 pend) | abierto | Remoto https: push con pushurl SSH. |
| dispositivos-graneros | #142 | en cola (4 pend) | abierto | develop traído (composer.lock y un test), sin conflictos. |
| ferias-api-graneros | #131 | 1 fail, 1 pass, 3 pend; run aún en curso | abierto | Falla «Pint + Pest»; causa sin diagnosticar: el log no está disponible hasta que termine el run (develop no tiene un run verde reciente comparable). Sin relanzar por la orden. |
| plataforma-graneros | #128 | causa diagnosticada (ver ci-plataforma-128.md): composer audit preexistente en develop | abierto | No es la rama. Arreglo en PR #129 (bugfix/ci-composer-audit-symfony-20261127, push hecho 28-nov, 12 checks pending >1 h porque CI_REPOS=seguridad-graneros en el despachador). Tras fusionar #129: merge de develop en #128 (sin rebase), push, verde estricto y merge. |
| plataforma-graneros (audit) | #129 | en cola (12 pend, sin run iniciado) | abierto | Locks symfony/league-csv; revisado APROBADO por Opus. Bloqueado por CI_REPOS. |
| scaffold-laravel-filament-pwa | #195 | en cola (5 pend) | abierto | Remoto https: pushurl SSH. |
| dahua-reports | #26 | en cola (2 pend) | abierto | `config -q` no corrió (pide `../.env`); solo YAML validado. |
| network_discovery | #47 | verde estricto (2 pass) | **fusionado** (68e214ac) | headRefOid = HEAD local. La rama local traía un commit ajeno sin publicar (`requirements.lock`); se rehízo sobre develop con solo el commit de smokeping. La rama original queda local como `feature/healthchecks-20261127-conlock-local`. |
| inventario-graneros | sin PR | n/a | n/a | El remoto existe pero está vacío (sin ramas, ni develop) y el worktree no tiene `origin`. No se creó nada. Pendiente: decisión de César sobre la rama base. |

Pendiente al retomar: leer `--log-failed` de ferias-api #131 y plataforma #128 y compararlos con develop; esperar el CI de los demás y fusionar solo con
`gh pr checks` en rc 0, buckets pass/skipping y headRefOid igual al HEAD empujado. Nunca `--delete-branch`.
