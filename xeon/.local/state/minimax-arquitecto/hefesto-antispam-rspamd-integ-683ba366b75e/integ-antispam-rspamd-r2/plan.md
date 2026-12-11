# Plan integ-antispam-rspamd-r2 — cierre de la integración del kit antispam-rspamd (evidencia nueva y revisión-3)

## Datos de cliente: no

Repo `Hefesto-spa/hefesto-antispam-rspamd`, worktree `/home/cesar/ai-worktrees/hefesto-antispam-rspamd-integ`, rama
`feature/integracion-ensayo-6dic`, HEAD `8673fe7` (6-dic), al día con `origin/develop` (`git rev-list --count
HEAD..origin/develop` = 0, medido hoy). Arquitecto y crítico: Claude Opus. Constructor: subagente `implementador-tdd`
(Sonnet). Revisión: Claude. El plan anterior `integ-antispam-rspamd` (sellado) no se toca; este r2 existe porque su
`verificacion.txt` quedó con un bloque abierto.

## Diagnóstico (medido el 2026-12-10)

- `.superpowers/minimax/integ-antispam-rspamd/verificacion.txt`: la última marca es
  `### VERIFICAR inicio tarea=2 … cmd=/home/cesar/bin/carga-segura ensayo-hefesto-antispam-rspamd -- bash tests/ensayo-restauracion.sh`
  sin su `fin` (corte por la pausa del 6-dic). `bloqueo.md` del slug lo registra: `verificar.sh` ya no anexa nada ahí.
  Por eso toda la evidencia se rehace en este slug, desde cero.
- Ensayos previos en verde en el slug anterior (`verificacion.txt:14-25` y `:39-48`, según revisión-3): el código del
  ensayo funciona; falta evidencia completa y limpia.
- `revision-3.md` (Copilot, 6-dic), objeciones y cómo se resuelven:
  1. «Falta evidencia verde separada para tareas 3, 4 y la final» → Tareas 2 y final de este plan.
  2. «`catalogo.yaml:3-4,13-16` — Estado contradictorio: `estado: pendiente_despliegue` en la raíz y `estado:
     no-desplegado` bajo `despliegue`» → Tarea 1: se elimina el estado legado de la raíz (y su gemelo `coolify:`,
     `catalogo.yaml:6-8`, que repite lo mismo que `despliegue.verificado`), y se actualiza `deploy/README.md:45`, que
     cita `pendiente_despliegue`.
  3. «No figuran salida 0 de gitleaks, verificación final, red-team-fuzzer ni universal-pattern-detector» → Tarea final.
- `catalogo.yaml` hoy (líneas 1-21): raíz con `id`, `nombre`, `estado: pendiente_despliegue`, `url: null`, `recipe`,
  `coolify: {verificado: false, motivo: …}`, `software`, `licencia`, `receta`, `respaldo`, y `despliegue: {estado:
  no-desplegado, url: null, verificado: "2026-12-06: …"}`.
- `tests/receta.bats:20-30`: el test del catálogo comprueba `despliegue` pero no prohíbe el estado legado.
- Ningún otro archivo del repo lee la raíz `estado`/`coolify` (`grep -rn "pendiente_despliegue"` solo encuentra
  `catalogo.yaml:3` y `deploy/README.md:45`); en los otros kits integrados (p. ej. alertas) la raíz no tiene `estado`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es quitar dos claves duplicadas de un YAML, un test y rehacer
  evidencia; no hay código nuevo.

## Docker permitido

Solo para `tests/ensayo-restauracion.sh` (Tarea 2), exactamente igual que el plan sellado anterior:
- únicamente con `/home/cesar/bin/carga-segura ensayo-hefesto-antispam-rspamd -- bash tests/ensayo-restauracion.sh`;
- contenedores, redes y volúmenes propios y efímeros (nombre con `ensayo-` y `$$`), borrados en el `trap` del script;
  nunca `docker ps -a`/`rm`/`stop`/`prune` sobre recursos ajenos;
- `.env` sintético y clave age desechable que genera el propio script; nunca se lee ni se imprime un `.env` real;
- además, `docker compose --env-file deploy/.env.example -f deploy/compose.yaml config --quiet` (solo render, sin `up`);
- nada de `CARGA_MAX*`, `SKIP_PREPUSH*`, `--no-verify` ni subir el cupo de carga-segura. Si carga-segura deja el
  trabajo en cola, esperar; no rodearlo.

## Reglas para el constructor

- `V=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh`. Todo comando de verificación con
  `bash $V integ-antispam-rspamd-r2 <N|final> [--rojo] '<cmd>'`, desde la raíz del worktree (verificar.sh lo hace
  solo). `verificacion.txt` es de solo anexar y solo lo escribe verificar.sh. Si un `verificar.sh` sale 65 (bloque
  abierto), parar y reportar: no se edita ni se archiva el archivo.
- TDD: el test nuevo de la Tarea 1 se registra primero en rojo (`--rojo`), luego el cambio, luego verde.
- Usar `git -C /home/cesar/ai-worktrees/hefesto-antispam-rspamd-integ` y `env -C` (no `cd`). Commit por tarea con
  `git -C <worktree> commit --only -m "<mensaje literal>" -- <rutas>`. Sin atribución a IA, sin `--no-verify`, sin
  `*_OMITIR`, sin push, sin `gh`. Nunca `git reset --hard`, `stash`, ni borrar ramas o worktrees.
- No tocar `scripts/*.py`, `compose.yaml`, `deploy/compose.yaml`, `.github/` ni el ensayo salvo que la Tarea 2 falle
  por un defecto real del kit: en ese caso parar y escribir `bloqueo.md` (no se arregla en este plan).
- Si un test de aceptación resulta contradictorio, parar y escribir el motivo en
  `.superpowers/minimax/integ-antispam-rspamd-r2/bloqueo.md`.

## Tarea 1 — Un solo estado de despliegue en el catálogo

**Pasos**

1. `tests/receta.bats`: agregar, al final del archivo, el test literal de abajo.
2. `catalogo.yaml`: eliminar las líneas de la raíz `estado: pendiente_despliegue` (línea 3) y el bloque `coolify:` con
   sus dos hijos (líneas 6-8). No tocar `url: null` de la raíz ni ninguna otra clave. El estado queda solo en
   `despliegue.estado: no-desplegado`, y la explicación de Coolify en `despliegue.verificado`.
3. `deploy/README.md:44-46`: reemplazar esas tres líneas completas por estas tres, literales:
   ```
   Este worktree no tiene acceso a la instancia Coolify ni a su API; el catálogo
   lo declara en `catalogo.yaml` como `despliegue.estado: no-desplegado`. No se
   afirma que el servicio esté desplegado.
   ```

**Test de aceptación** (rojo hoy: la raíz tiene `estado` y `coolify`):

```bash
@test "catalogo.yaml tiene un solo estado de despliegue, bajo despliegue" {
  python3 - "$RAIZ/catalogo.yaml" <<'PY'
import sys, yaml
c = yaml.safe_load(open(sys.argv[1]))
assert "estado" not in c, "estado legado en la raiz"
assert "coolify" not in c, "bloque coolify legado en la raiz"
assert c["despliegue"]["estado"] == "no-desplegado"
assert c["id"] == "hefesto-antispam-rspamd" and c["nombre"] == "Antispam Rspamd"
assert "url" in c and c["url"] is None
assert set(c) == {"id","nombre","url","recipe","software","licencia","receta","respaldo","despliegue"}, sorted(c)
PY
  run grep -rn "pendiente_despliegue" "$RAIZ/catalogo.yaml" "$RAIZ/deploy/README.md" "$RAIZ/README.md"
  [ "$status" -eq 1 ]
  grep -q 'despliegue.estado: no-desplegado' "$RAIZ/deploy/README.md"
}
```

Regresión: el test existente «catalogo.yaml declara software, licencia, receta, respaldo con ensayo y despliegue»
sigue en verde.

**Verificación**

```bash
bash $V integ-antispam-rspamd-r2 1 --rojo 'bats -f "un solo estado de despliegue" tests/receta.bats'
bash $V integ-antispam-rspamd-r2 1 'bats tests/receta.bats'
```

Esperado: el primero registra `rojo=1` con el test fallando; el segundo `exit=0`, todos `ok`.

**Commit**

`git -C /home/cesar/ai-worktrees/hefesto-antispam-rspamd-integ commit --only -m "Catalogo: un solo estado de despliegue; se quita el estado legado de la raiz que contradecia a despliegue.estado" -- catalogo.yaml tests/receta.bats deploy/README.md`

## Tarea 2 — Evidencia nueva del ensayo de restauración

Sin cambios de código. Rehace la evidencia que quedó cortada.

Antes, `command -v docker age age-keygen openssl shellcheck python3`; si alguna falta, registrar ese comando igual
con `verificar.sh … 2`, anotarla en `bloqueo.md` y parar.

**Verificación** (tres comandos, en este orden: ensayo, estático, comprobación de las líneas del último ensayo):

```bash
bash $V integ-antispam-rspamd-r2 2 '/home/cesar/bin/carga-segura ensayo-hefesto-antispam-rspamd -- bash tests/ensayo-restauracion.sh'
bash $V integ-antispam-rspamd-r2 2 'bash -n tests/ensayo-restauracion.sh && shellcheck -S warning tests/ensayo-restauracion.sh && test "$(grep -cE "scripts/(backup|check_backup|restore)\.py" tests/ensayo-restauracion.sh)" -ge 3 && python3 -m py_compile scripts/*.py'
```

Esperado: ambos `exit=0`; la salida del primero contiene las líneas `seeded_keys=1`, `keys_after_flush=0`,
`restored_keys=1` y `restored_files=` (el formato que declara `catalogo.yaml:respaldo.ensayo_resultado`). Si el
ensayo sale ≠ 0, no reintentar más de una vez: escribir `bloqueo.md` con las últimas 40 líneas de su salida.

Tercer comando: comprobar que el **último** bloque del ensayo terminó en `exit=0` y trae las cuatro líneas esperadas
(el código de salida del ensayo solo depende de las dos últimas; un intento fallido anterior no cuenta):

```bash
bash $V integ-antispam-rspamd-r2 2 'F=.superpowers/minimax/integ-antispam-rspamd-r2/verificacion.txt; b="$(sed -n "/^### VERIFICAR inicio tarea=2 rojo=0 cmd=\/home\/cesar\/bin\/carga-segura /,/^### VERIFICAR fin /p" "$F" | tac | sed -n "1,/^### VERIFICAR inicio /p")"; printf "%s\n" "$b" | head -1 | grep -q "exit=0$" || { echo "ultimo ensayo sin exit=0"; exit 1; }; for l in seeded_keys=1 keys_after_flush=0 restored_keys=1 "restored_files=2 (rspamd-data redis-data)"; do printf "%s\n" "$b" | grep -qxF "$l" || { echo "falta $l"; exit 1; }; done'
```

Sin commit. `tests/ensayo-restauracion.sh` no escribe `VALIDACION.txt` (trabaja en `$TRABAJO`, que borra su `trap`,
`:34-39`): `VALIDACION.txt` y `catalogo.yaml:18` conservan la fecha 2026-12-06 y la evidencia del 10-dic queda en
`verificacion.txt` de este slug. No se editan.

## Tarea final — Suite, secretos y escáneres

Cada uno por separado:

```bash
bash $V integ-antispam-rspamd-r2 final 'bats tests/receta.bats tests/backup_restore.bats'
bash $V integ-antispam-rspamd-r2 final 'python3 -m py_compile scripts/*.py'
bash $V integ-antispam-rspamd-r2 final 'docker compose --env-file deploy/.env.example -f deploy/compose.yaml config --quiet'
bash $V integ-antispam-rspamd-r2 final 'gitleaks detect --source . --no-banner --redact'
bash $V integ-antispam-rspamd-r2 final 'red-team-fuzzer .'
bash $V integ-antispam-rspamd-r2 final 'universal-pattern-detector --with-semgrep .'
```

Todos `exit=0`. Antes, `command -v bats gitleaks red-team-fuzzer universal-pattern-detector docker age`; si alguna
falta, registrar el comando igual con `verificar.sh` y anotar la herramienta en `bloqueo.md` (no instalar nada global).
Si gitleaks o un escáner sale ≠ 0: **no** reintentar con exclusiones, **no** crear ni editar `.gitleaks.toml` ni
allowlists, **no** tocar los archivos señalados; escribir `bloqueo.md` con la herramienta, la regla y la ruta:línea
(nunca el valor) y parar. Si al terminar `git status --short` muestra algo fuera de `.superpowers/`, **no**
commitearlo: listarlo en `bloqueo.md` y parar. El único commit permitido de este plan es el de la Tarea 1.

## Respuesta a la crítica (ronda 1, Opus)

Se aceptan e incorporan la 1 (reemplazo literal de `deploy/README.md:44-46`), la 2 (el test exige el texto nuevo),
la 3 (opción A: no se toca `VALIDACION.txt`), la 4 (`docker compose … config --quiet` en la final y en `## Docker
permitido`), la 5 (qué hacer ante hallazgos o herramientas faltantes), la 7 (comprobación de las cuatro líneas del
ensayo sobre la evidencia) y la 8 (nada fuera de `.superpowers/` se commitea fuera de la Tarea 1).

La 6 **no se acepta**: para esta tanda César fijó el 10-dic «solo Claude Opus + modelos baratos»: crítica
`ARQ_CRITICOS=opus`, revisión `ARQUITECTO_CADENA=claude` y constructor subagente Sonnet. No es una desviación por
cuota sino la regla vigente del carril; la objeción de Copilot de la revisión-3 se cierra igual (Tarea 1 y final).

## Respuesta a la crítica (ronda 2, Opus)

Se aceptan las tres: (1) la comprobación de líneas mira solo el último bloque del ensayo y exige que termine en
`exit=0`; (2) el test de la Tarea 1 fija el conjunto exacto de claves de la raíz, `id`, `nombre` y `url`; (3) la
Tarea 2 declara sus tres comandos en orden y comprueba antes `docker age age-keygen openssl shellcheck python3`.

## Fuera de alcance

- Cambios a los scripts de respaldo, al compose, a la CI y a la licencia de Redis (la nota «NO VERIFICADO» del
  catálogo se queda tal cual; corregir `LICENCIAS.md` es otro plan).
- Alta del servicio en Coolify (no hay acceso API desde este entorno).
- Push, PR y merge (los hace el arquitecto tras `revisar`).

PLAN_LISTO
