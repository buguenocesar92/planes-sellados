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

