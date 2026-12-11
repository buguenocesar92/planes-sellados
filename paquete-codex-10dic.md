# Paquete de revisión externa para Codex (10-dic)

## A. Planes muni pendientes (dev-9e), sin sellar

1. **control-acceso volcado-previo-cifrado (r5)**
   - **Plan:** `~/ai-worktrees/control-acceso-graneros-volcado-cifrado/.superpowers/minimax/volcado-previo-cifrado/plan.md`
   - **Depende de:** la clave pública age de respaldo-graneros. Tiene que ser el mismo patrón que ya está sellado en plataforma, seguridad y dispositivos.
   - **Riesgo:** datos de vecinos en volcados (Ley 21.719); que la reversa quede sin poder restaurar sin la clave de César.
   - **Preguntas para Codex:**
     - ¿el volcado nunca toca el disco en claro (pipe dump|gzip|age)?
     - ¿el test falla si queda algún .sql en claro?
     - ¿la reversa documenta el age -d?
2. **notebook-todas-las-islas (r5), en plataforma**
   - **Plan:** `~/ai-worktrees/plat-notebook-islas/.superpowers/minimax/notebook-todas-las-islas/plan.md`
   - **Depende de:** las ACL de respaldo-notebook aplicadas el 6-dic.
   - **Riesgo:** la llave del notebook llegaba a código y al runner; mínimo privilegio; reaplicar la ACL cada noche.
   - **Preguntas para Codex:**
     - ¿la ACL solo da lectura sobre `*/respaldos/` y respaldos-assets?
     - ¿hay un test que demuestre que no llega a `repo/`, al runner ni a los secretos?
     - ¿el marcador de pull se escribe aunque rsync termine con 23?
3. **ferias rotar-credenciales-h1**
   - **Plan:** `~/ai-worktrees/ferias-api-graneros-respaldo-cifrado/.superpowers/minimax/rotar-credenciales-h1/plan.md`
   - **Depende de:** que terminen las ferias (lo autoriza César); `ferias/produccion.enc.env` en la rama `fix/claude-ferias-clave-respaldo-en-main-20261206`.
   - **Riesgo:** APP_KEY con recifrado de columnas ARCOP (perder datos), corte de servicio y la clave QR anterior.
   - **Preguntas para Codex:**
     - ¿el recifrado usa APP_PREVIOUS_KEYS y un test lee datos viejos?
     - ¿la caducidad de FERIAS_QR_CLAVE_ANTERIOR está en el código?
     - ¿el .env y bootstrap/cache quedan fuera del respaldo?
     - ¿la reversa está probada en seco?

**Regla común a los 3:** son de muni, así que DeepSeek no participa. Codex revisa; si Codex construye, revisa otra casa.

## B. Checklist de otra casa para hefesto-determinismo-100 (Codex, junto con el diff)

- **Repo:** `~/.config-claude`.
- **Rama:** `feature/determinismo-100`.
- **Base:** `7f7b9b1`.
- **Plan sellado:** `.superpowers/minimax/hefesto-determinismo-100/plan.md`, con las correcciones r2 y r3 de opus.

**Comprobaciones:**
1. **Locks:**
   - `SET NX EX` con el dueño tomado de ESTADO_DUENO o PPID;
   - `unlock` solo si el dueño coincide (Lua);
   - en disco: `.meta` con la expiración y flock solo en la sección crítica;
   - un recurso con `..` o `/` sale con 64.
2. **Redis:**
   - se usa solo si REDIS_URL está definida y responde PING;
   - la contraseña va en REDISCLI_AUTH y nunca en argv ni en logs (revisar `ps`);
   - si Redis cae, sigue con disco;
   - los tests levantan su propio redis-server temporal en 127.0.0.1 y no tocan el del sistema.
3. **Cuota:**
   - claves `hefesto:tokens:claude:{personal|muni}:FECHA` en America/Santiago;
   - `set` idempotente;
   - `cuota_por_cwd.py` no lee `message.content` ni escribe caché;
   - `perfil` por `realpath -m` con prefijo exacto (`Dev/munix` da desconocido).
4. **Semáforo:**
   - `ARQ_SEMAFORO_DOMINIO=1` usa el color del dominio;
   - si la cuota falla, verde (falla abierto);
   - la cadena de revisores no cambia en lo demás.
5. **Freno:**
   - salida 75 al tercer fallo de la misma tarea;
   - no vuelve a ejecutar;
   - `reset` queda en `resets.log` y en el paquete.
6. **Recorte:** ~35 líneas por bloque con `recortar.sh`; `verificacion.txt` intacto (sha256 igual).
7. **Mantenimiento:**
   - `worktree prune` sin `branch -d` ni `worktree remove`;
   - las unidades systemd NO quedan instaladas ni activadas (`instalar-timers.sh` solo imprime).
8. **Invariantes:**
   - sin cambios en CLAUDE.md, settings.json, sesion, verificar.sh, carga-segura, strix-guard, pre-push, ci-github.sh, fusionar.sh, ~/.gitconfig*, el shell ni .git/hooks;
   - archivos modificados: solo `SKILL.md`, `tests/aislar.bash` y `scripts/contexto/semaforo-lib.sh`;
   - un grep sin asignaciones de REDIS_URL, MINIMAX_API_KEY ni GH_TOKEN.
9. **Evidencia:** `bash tests/run-all.sh` en verde, con los skip informados aparte; shellcheck y red-team-fuzzer limpios.
10. **Diff acotado:** se adjunta `git diff --stat 7f7b9b1..<cabeza>` (35 líneas o menos) cuando la construcción termine; hoy sigue en curso.

## C. Nota para Codex: MFA mínimo -a y -b (planes sellados por dev-9e)

- **Rutas:** `~/.local/state/minimax-arquitecto/mfa-passkey-admin-5bfeca65cdd1/mfa-minimo-por-rol-{a,b}/plan.md`.
- **WhatsApp:** aparece solo por compatibilidad con `laravel-muni-mfa`. En -a figura en la tabla de fuerzas (`whatsapp` = 1, línea 52) y en -b en la condición del botón de reenvío (línea 847). No se agrega como canal de atención ciudadana ni como factor nuevo.
- **Validar:**
  1. que los roles administrativos exijan un factor fuerte (TOTP o passkey; durante la gracia, el factor más fuerte que la cuenta ya tenga) y que WhatsApp/Telegram/email (fuerza 1) nunca basten como factor principal de un rol admin;
  2. que ni logs, ni configuración, ni mensajes, ni excepciones expongan códigos OTP, secretos TOTP, números de teléfono completos ni tokens;
  3. que el plan no habilite WhatsApp para un rol que hoy no lo tiene.

## D. Preguntas exactas de auditoría: los 3 planes muni sin sellar

**1. volcado-previo-cifrado (r5, control-acceso)**
- ¿El volcado va en pipe `mariadb-dump | gzip | age -r <pública de respaldo-graneros>` sin escribir nunca un `.sql` en claro, ni siquiera temporal?
- ¿Hay un test que falle si queda algún `.sql` o `.sql.gz` en claro en `respaldos/`, y otro que confirme que la clave es la PÚBLICA, sin ninguna privada en el VPS ni en el repo?
- ¿El despliegue falla si falta la clave pública, en lugar de seguir sin cifrar?
- ¿La reversa documenta `age -d` con la clave de César y está probada con un volcado de prueba sin datos reales?

**2. notebook-todas-las-islas (r5, plataforma)**
- ¿La ACL de `respaldo-notebook` da solo lectura sobre `/srv/*/respaldos/` y `/srv/respaldos-assets`?
- ¿Hay un test que demuestre que no lee `repo/`, `actions-runner/`, `secretos*` ni `.env`?
- ¿La ACL se vuelve a aplicar cada noche y es idempotente?
- ¿El marcador de «último pull» se escribe aunque rsync termine con 23, y el 23 se reporta como advertencia y no como éxito silencioso?
- ¿Se retiran los grupos de isla que daban acceso de más a la llave?

**3. rotar-credenciales-h1 (ferias)**
- ¿APP_KEY se rota con APP_PREVIOUS_KEYS, y hay un test que lee las columnas ARCOP cifradas con la llave vieja después de rotar y recifrar?
- ¿La caducidad de FERIAS_QR_CLAVE_ANTERIOR está fijada en el CÓDIGO, con fecha y test, y no depende de borrarla a mano?
- ¿El runbook exige el OK explícito de César y una ventana después de las ferias (no se ejecuta solo)?
- ¿La reversa está probada en seco, con respaldo age previo verificado y los valores viejos en sops como `*_ANTERIOR`?
- ¿El respaldo ya no incluye `.env` ni `bootstrap/cache`?

## E. Diff de hefesto-determinismo-100 (cabeza d216d87, aprobado por Claude en revision-6; falta la revisión de otra casa: Codex)
```
 skills/minimax-con-arquitecto-claude/SKILL.md      |  60 +++
 .../scripts/contexto/semaforo-lib.sh               |  18 +-
 .../scripts/determinista/cuota.sh                  | 138 +++++++
 .../scripts/determinista/cuota_por_cwd.py          |  70 ++++
 .../scripts/determinista/estado.sh                 | 429 +++++++++++++++++++++
 .../scripts/determinista/mant/cuota-rollover.sh    |  34 ++
 .../scripts/determinista/mant/instalar-timers.sh   |  41 ++
 .../scripts/determinista/mant/locks-vencidos.sh    |  24 ++
 .../scripts/determinista/mant/repos.sh             |  40 ++
 .../scripts/determinista/mant/simbolos-drift.sh    | 124 ++++++
 .../scripts/determinista/mant/worktrees-prune.sh   |  22 ++
 .../scripts/determinista/ronda.sh                  | 253 ++++++++++++
 .../systemd/cuota-rollover.service                 |   7 +
 .../systemd/cuota-rollover.timer                   |   9 +
 .../systemd/locks-vencidos.service                 |   7 +
 .../systemd/locks-vencidos.timer                   |   9 +
 .../systemd/simbolos-drift.service                 |   7 +
 .../systemd/simbolos-drift.timer                   |   9 +
 .../systemd/worktrees-prune.service                |   7 +
 .../systemd/worktrees-prune.timer                  |   9 +
 .../tests/aislar.bash                              |   4 +-
 .../tests/det-cuota.bats                           | 130 +++++++
 .../tests/det-estado-aviso.bats                    |  42 ++
 .../tests/det-estado.bats                          | 297 ++++++++++++++
 .../tests/det-invariantes.bats                     | 104 +++++
 .../tests/det-mant.bats                            | 125 ++++++
 .../tests/det-ronda.bats                           | 163 ++++++++
 .../tests/det-run-all.bats                         |  84 ++++
 .../tests/det-skill-doc.bats                       |  46 +++
 .../minimax-con-arquitecto-claude/tests/run-all.sh |  58 +++
 30 files changed, 2367 insertions(+), 3 deletions(-)
```

Actualización: la cabeza pasa a 647919b (con la Tarea 7). Diff total:  31 files changed, 2768 insertions(+), 3 deletions(-)

## D-bis. Versión corregida de los 3 planes muni (dev-9e, 7-dic, tras la auditoría de MiniMax). Codex audita ESTA versión
- **control-acceso volcado-previo-cifrado, r6.** Reversa con `age -d` y una identidad de prueba, más controles negativos (otra identidad, archivo corrupto o truncado, sin marca de cierre). Test contra claves privadas versionadas. Ojo: en GitHub esos tests se saltan si el runner no tiene `age`, así que el verde válido es el local con `--fail-on-skipped`.
- **notebook-todas-las-islas, r6.** Tarea 5: con rsync rc=23 escribe la marca y el estado «parcial», sin purgar nada. No hay prueba en seco porque el notebook nunca descifra, y hay un test que lo prohíbe. Para sellarlo falta que César decida el dueño de `respaldos/`: `root:<isla>` o la alternativa (b).
- **ferias rotar-credenciales-h1, r4 (corresponde a esta ronda).**
  - Tarea 5: ensayo de la reversa age sobre `ferias-h1-db`, con control negativo, y el paso R3-bis antes de rotar.
  - El rollback toma `*_ANTERIOR` desde sops, y R4 exige `FECHA_QR` futura.
  - El bloqueante se resuelve por ORDEN: primero se construye `respaldo-cifrado-obligatorio-a`, que está sellado, en la misma rama.

## F. Construidos por MiniMax con «salida 5»: tocan `.github/workflows` (zona sensible) y les falta la revisión de otra casa
Los construyó minimax-cerebro el 7-dic. `revisar` salió con 5 porque la cadena de la sesión MiniMax (Codex) no tenía cuota. Codex los revisa como otra casa:
1. **shared-ci-listo**: Hefesto-spa/hefesto-laravel-shared, cabeza 947a573. Agrega el job «CI listo» a shared, para incluirlo en el ruleset de la org.
2. **generar-artefactos-qa**: Hefesto-spa/hefesto-scaffold, cabeza 340cec45.
3. **soporte-odoo-ci**: Hefesto-spa/hefesto-soporte-odoo, cabeza 81cea00.

Qué revisar en los workflows:
- permisos mínimos (`permissions:` explícito);
- sin `pull_request_target` con checkout de código ajeno;
- secretos solo donde hacen falta, nunca en `run:` impresos;
- acciones fijadas por SHA;
- que el job «CI listo» dependa de todos los demás (needs) y falle si alguno falla.

Detalle en `~/Dev/reports/avance-minimax-7dic.md`.
