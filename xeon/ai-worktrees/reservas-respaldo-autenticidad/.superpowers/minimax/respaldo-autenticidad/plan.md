# Plan — respaldo-autenticidad · `hefesto-reservas-supabase-odoo`

**Worktree:** `/home/cesar/ai-worktrees/reservas-respaldo-autenticidad` · **Rama:**
`bugfix/claude-respaldo-autenticidad-reservas-20261210` · **Base:** `origin/develop` @ `440b8ce`
(árbol idéntico a `origin/main` @ `4b7e862`: `git diff --stat 440b8ce 4b7e862` vacío).
`S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. Slug: `respaldo-autenticidad`.

## Datos de cliente: no

## Diagnóstico (medido el 10-dic-2026)

1. **Tres commits de seguridad huérfanos.** En el checkout principal
   (`/home/cesar/Dev/personal/mvp/hefesto-reservas-supabase-odoo`, rama
   `feature/minimax-transformacion-grupo-b-reservas-20261208`) hay tres commits locales sin plan, sin
   revisión y sin PR, que vienen de la propagación de flota descrita en
   `/home/cesar/Dev/reports/clave-firma-permisos-10dic.md` (§6, fila «hefesto-reservas-supabase-odoo | ddb4c0c»):
   - `1adf009` security(respaldo): el respaldo y la restauracion ya no confian en el archivo (TOCTOU, extracción
     sin `--same-owner`, guarda simétrica).
   - `41c17b9` security(respaldo): el respaldo y la restauracion ya no fallan abiertos (módulo común
     `scripts/reglas_credenciales.py`, `scripts/lib-comun.sh`, autenticidad obligatoria por digest externo o
     firma Ed25519, `scripts/restaurar-emergencia.sh`, `certs/respaldo-firma.pub`).
   - `ddb4c0c` security(respaldo): la clave de firma nace en 0600 y se instala atomica
     (`scripts/respaldo_firma.py`, `tests/respaldo_firma_permisos.test.mjs`).
   `git cherry -v origin/develop ddb4c0c` → los tres con `+` (no integrados). `gh pr list --state all` no tiene
   ninguna PR con ellos. El plan `reservas-mvp` de esa rama (6 tareas: privacidad, UI, CI, despliegue, marca,
   catálogo) **no** los menciona y está sin construir: queda fuera de este plan.
2. **Los commits dejan la CI en rojo.** La CI corre `npm test` = `node --test "tests/**/*.test.mjs"`
   (`package.json:15`, `.github/workflows/ci.yml` paso «Suite de pruebas»). Sobre `ddb4c0c`:
   `node --test tests/respaldo.test.mjs tests/respaldo_firma_permisos.test.mjs tests/scripts.test.mjs` (tres
   archivos: 7 + 4 + 3 casos) → `# tests 14 / # pass 9 / # fail 5`. Fallan en `tests/respaldo.test.mjs`:
   - `la restauracion valida manifiesto, checksum, rutas y destino vacio`,
   - `la restauracion no restaura un tar con credenciales en claro`,
   - `un tar con rutas prohibidas se rechaza y queda auditado`,
   - `un respaldo ilegible se rechaza con exit 1 y queda auditado`:
     los cuatro llaman a `scripts/restaurar.sh` **sin** `--sha256-esperado` y sin firma; el script nuevo corta
     antes con `resultado=rechazado-sin-digest-externo` (`scripts/restaurar.sh:145-147`), así que la aserción
     del motivo (`rechazado-manifiesto`, `rechazado-secretos`, `rechazado-rutas`, `rechazado-lectura`) o la
     restauración feliz fallan. Salida literal del último: `actual: ... resultado=rechazado-sin-digest-externo digest_externo=no`.
   - `ningun fichero .env* viaja en el respaldo y la guarda los detecta`: `error: "la exclusion debe
     cubrir n == '.env'"`. Las reglas se mudaron de `scripts/respaldar.sh` a
     `scripts/reglas_credenciales.py:101` (`if n == ".env" or n.startswith(".env.") or n.endswith(".env") or n == ".envrc":`,
     comillas **dobles**), y `scripts/restaurar.sh` ya no contiene el literal `^\.envrc$` (usa el módulo común,
     `scripts/restaurar.sh:183`).
   La suite bats (`bats tests/backup_restore.bats`) está verde con los tres commits (no corre en la CI).
3. **Ayuda desactualizada.** `scripts/restaurar.sh:35` todavía anuncia `[--permitir-sin-digest-externo]` en
   `usage()`, pero el `case` de argumentos (`scripts/restaurar.sh:47-57`) ya no lo reconoce y la bats
   `la override --permitir-sin-digest-externo ya no existe` (`tests/backup_restore.bats:395`) exige
   «argumento desconocido». La ayuda miente al operador.
4. **README desactualizado.** `README.md:42` documenta
   `scripts/restaurar.sh --respaldo /var/backups/hefesto-reservas/<timestamp> --destino /data-restaurado`, que con
   el contrato nuevo **siempre** se rechaza (no lleva digest ni hay firma). El operador que siga el README no
   puede restaurar.

5. **Riesgo de la clave fijada.** `certs/respaldo-firma.pub` llega en `41c17b9`, y la bats la usa con la
   privada de desarrollo de este host (`tests/backup_restore.bats:82`, `CLAVE_FIRMA=${HEFESTO_FIRMA_CLAVE:-$HOME/.claves/hefesto-respaldo-firma.key}`).
   La clave pública fijada en el kit es **de desarrollo**: antes de producción se rota a una clave cuya privada
   esté solo en el gestor de secretos del servidor. Mientras tanto el README no presenta la firma como lista
   para producción (Tarea 3).
6. **Invariante de flota.** `scripts/restaurar.sh:16` y `scripts/lib-comun.sh` declaran ser idénticos byte a byte
   en los cinco kits Odoo (arriendos, cotizaciones, reservas, taller-v2.1, appsmith). Este plan **no** edita
   ningún archivo de `scripts/`: la ayuda de `restaurar.sh:35`, que todavía anuncia `[--permitir-sin-digest-externo]`
   (eliminada; la bats `tests/backup_restore.bats:395` exige «argumento desconocido»), se corrige en los cinco
   kits a la vez en otra tarea (fuera de alcance).
7. **Saltos de bats medidos.** `bats --tap tests/backup_restore.bats | grep -c '# skip'` → `0` en este host (la
   privada de desarrollo existe en `~/.claves`). La CI no corre bats; por eso el camino de la firma se prueba
   además en `node --test` con una clave desechable (Tarea 2).

## Respuesta a la crítica de opus (ronda 4, comprobada el 10-dic)

1. Orden del rojo de contrato: A.1 (solo `sha256De`) va primero; el rojo exige que la salida **no** contenga
   `ReferenceError` (Tarea 2, «Rojo de contrato»).
2. Regla de `env -u` y lista de prohibidos separadas en dos viñetas (Reglas, líneas 90-91).
3. Verificación de la Tarea 1 con `env -u HEFESTO_FIRMA_CLAVE` y `tests/scripts.test.mjs` incluido.
4. `raiz` literal desde `import.meta.url` (B.0); `process.cwd()` prohibido.
5. Toda llamada a `restaurar.sh` en B con los argumentos completos y `--audit-log` (B.0 y el `spawnSync` de B.4
   escritos sin puntos suspensivos).
6. Limpieza con `t.after(...)` y claves desechables dentro de `base` (B.0 y B.4).
7. `mutar-a.sh` del arquitecto: en una copia audita `ok` el rechazo sin digest y desactiva las comparaciones de
   `restaurar.sh:126` y `:212` (contrastado contra `ddb4c0c:scripts/restaurar.sh`, cada parche aparece una vez);
   sale 1 solo si los dos tests de A.5 salen `not ok`.
8. El párrafo del README dice cómo se firma (`--clave-firma RUTA` o `HEFESTO_FIRMA_CLAVE`) y el test lo exige.
9. Paso 4 de la Tarea final: `command -v shellcheck` con salida 3 = límite del entorno a `bloqueo.md`.

## Sellado forzado (César, 10-dic)

Quinta ronda de crítica de opus (las rondas previas: logs `sellar-reservas-2..4` y la ronda 5 de hoy). Las tres
objeciones de la ronda 5 quedaron **resueltas en el plan antes de sellar**; ninguna queda abierta. Se sella con
`ARQ_CRITICA_PLAN=0` por el tope de rondas. Lo que el revisor debe comprobar en el código:
1. Línea base de las mutaciones: `mutar.sh` y `mutar-a.sh` corren primero la copia **sin** mutar con
   `--test-reporter=tap` y salen 0 con `LINEA BASE ROJA` si alguno de los dos casos no da `ok`; el plan exige
   repetir el rojo por mutación si B o A.5 cambian después. Era menor: el verde de la Tarea 2 ya exige que esos
   casos pasen, así que un test siempre roto nunca llegaba a commit.
2. Raíz fija: regla `env -C <worktree>` para cada `verificar.sh`, y `raiz=` literal en los dos `mutar*.sh`.
3. Rutas de los cherry-picks: la verificación de la Tarea 1 exige `rutas_ajenas=[]` contra la lista medida de 10
   rutas (`git diff --name-only 440b8ce ddb4c0c`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es incorporar commits ya escritos, adaptar cuatro tests al
  contrato nuevo y corregir dos textos. Un arreglo de causa no es un patrón.

## Reglas para el constructor (obligatorias)

- Trabaja **solo** en `/home/cesar/ai-worktrees/reservas-respaldo-autenticidad`. Usa `git -C <worktree>` o
  `env -C <worktree>`; no uses `cd`. No toques el checkout principal
  `/home/cesar/Dev/personal/mvp/hefesto-reservas-supabase-odoo` (tiene cambios ajenos sin commitear).
- TDD: en cada tarea, primero `bash $S/verificar.sh respaldo-autenticidad <N> --rojo '<comando>'` (debe fallar),
  luego el cambio mínimo, luego `bash $S/verificar.sh respaldo-autenticidad <N> '<comando>'` con el **mismo
  comando literal**. El rojo se corre **después** de escribir el test (nunca un rojo por archivo inexistente).
  La Tarea 1 no tiene rojo (incorpora commits ya probados): solo verde.
- Commits: mensaje en español dado en cada tarea, `git -C <wt> add -- <rutas exactas>` para archivos nuevos y
  `git -C <wt> commit -m "<mensaje>" --only -- <rutas>` (el `-m` siempre **antes** de `--`). Sin `Co-Authored-By` ni ninguna atribución a IA. Nunca `-A`, nunca
  `git stash`, nunca push.
- Prohibido: `--no-verify`, `SKIP_*`, `*_OMITIR`, `HUSKY=0`, tocar `core.hooksPath`, Docker/podman,
  exportar o modificar `CARGA_MAX*`, editar `verificacion.txt` a mano, `git reset --hard`, force-push, borrar
  ramas o worktrees, leer o imprimir `.env` o claves privadas. Correr `bats` (que pasa la ruta de `~/.claves` a
  `respaldo_firma.py`) está permitido; prohibido abrir, copiar, `cat` o exportar `HEFESTO_FIRMA_CLAVE` o algo de
  `~/.claves`.
- **Toda** invocación de `verificar.sh` (Tareas 1, 2, 3 y final) se lanza exactamente como
  `env -C /home/cesar/ai-worktrees/reservas-respaldo-autenticidad bash $S/verificar.sh respaldo-autenticidad …`:
  `verificar.sh` saca la raíz con `git rev-parse --show-toplevel` del directorio actual, y el checkout principal
  tiene la misma historia y cambios ajenos. Abajo los comandos se escriben abreviados como `bash $S/verificar.sh …`;
  el prefijo `env -C <worktree>` es obligatorio igual. `mutar.sh` y `mutar-a.sh` ya fijan la raíz al worktree.
- `bats` y `node --test` se corren siempre con `env -u HEFESTO_FIRMA_CLAVE` (`respaldar.sh:31`).
- Prohibido editar `.github/`, `package.json`, `pnpm-lock.yaml` y `pnpm-workspace.yaml`.
- **No** se modifica ningún archivo de `scripts/` **salvo lo que traen los tres cherry-picks de la Tarea 1**
  (invariante de flota, diagnóstico 6).
- Si un test es contradictorio o un comando no puede correr, **parar** y escribir
  `.superpowers/minimax/respaldo-autenticidad/bloqueo.md` con la salida literal. No reinterpretar.

## Tarea 1: incorporar los tres commits de la propagación

**Pasos**
1. `git -C /home/cesar/ai-worktrees/reservas-respaldo-autenticidad cherry-pick -x 1adf009 41c17b9 ddb4c0c`
   (en ese orden; `-x` deja «cherry picked from commit …»). La base tiene el mismo árbol que el padre de
   `1adf009` (`4b7e862`): no debe haber conflictos. **Si hay conflicto:** `git cherry-pick --abort` y
   `bloqueo.md` con la salida; no resolver a mano.
2. No se edita nada más.

**Tests de aceptación** (llegan con los commits; regresión, verdes tras el cherry-pick; no hay rojo porque no
se escribe código)
- `tests/respaldo_firma_permisos.test.mjs`, 4 casos `ok`: `la clave privada nunca es legible por otros mientras se
  genera`, `la clave privada queda en 0600 y la publica en 0644`, `si la generacion falla no queda el temporal ni
  una clave a medias`, `una clave existente no se sobrescribe en silencio`.
- `tests/backup_restore.bats` completa sin `not ok` y con **0** `# skip` (si aparece algún skip: `bloqueo.md`).
- Tras el cherry-pick `tests/respaldo.test.mjs` tiene exactamente estos 7 casos (comprobar con
  `grep -c "^test('" tests/respaldo.test.mjs` → `7`): `el respaldo produce data.tar.gz, SHA256SUMS y manifest.json
  con las cinco claves`, `la restauracion valida manifiesto, checksum, rutas y destino vacio`, `ningun fichero .env*
  viaja en el respaldo y la guarda los detecta`, `el manifiesto no declara env_included si la comprobacion no paso`,
  `la restauracion no restaura un tar con credenciales en claro`, `un tar con rutas prohibidas se rechaza y queda
  auditado`, `un respaldo ilegible se rechaza con exit 1 y queda auditado`. Si el número o los nombres no
  coinciden: `bloqueo.md`.

**Paso previo (registrado):** `bash $S/verificar.sh respaldo-autenticidad 1 '! git log --format=%B -3 | grep -iE "co-authored|claude|generated"'`
→ exit 0. Si sale 1, `bloqueo.md`; no reescribir mensajes por cuenta propia.

**Verificación**
`bash $S/verificar.sh respaldo-autenticidad 1 't=$(mktemp); env -u HEFESTO_FIRMA_CLAVE node --test tests/respaldo_firma_permisos.test.mjs tests/scripts.test.mjs || exit 1; env -u HEFESTO_FIRMA_CLAVE bats --tap tests/backup_restore.bats > "$t"; r=$?; cat "$t"; echo "skips=$(grep -c "# skip" "$t")"; test $r -eq 0 && ! grep -q "# skip" "$t" && test "$(grep -c "^test(" tests/respaldo.test.mjs)" -eq 7 && x="$(git diff --name-only 440b8ce HEAD | grep -vxE "certs/respaldo-firma\.pub|scripts/(lib-comun\.sh|reglas_credenciales\.py|respaldar\.sh|respaldo_firma\.py|restaurar-emergencia\.sh|restaurar\.sh)|tests/(backup_restore\.bats|respaldo\.test\.mjs|respaldo_firma_permisos\.test\.mjs)")"; echo "rutas_ajenas=[$x]"; test -z "$x"'`
Salida esperada: `# fail 0`, ninguna línea `not ok`, `skips=0`, `rutas_ajenas=[]`; exit 0. Las 10 rutas permitidas
son exactamente las de `git diff --name-only 440b8ce ddb4c0c` medido por el arquitecto el 10-dic
(`certs/respaldo-firma.pub`, 6 de `scripts/`, 3 de `tests/`): ningún cherry-pick toca `.github/`, `package.json`,
`pnpm-*` ni `README.md`. Si `rutas_ajenas` no sale vacío: `bloqueo.md`.

**Commit:** los tres del cherry-pick (no hay commit adicional).

## Tarea 2: las pruebas de node cubren el contrato de autenticidad (digest externo y firma)

**Pasos A** (solo `tests/respaldo.test.mjs`)
1. Añadir, junto a `correr`, el helper
   `const sha256De=(ruta)=>createHash('sha256').update(readFileSync(ruta)).digest('hex');`
   (`createHash` ya se importa en la línea 4).
2. `la restauracion valida manifiesto, checksum, rutas y destino vacio`: tras obtener `run_dir`,
   `const sha=sha256De(join(run_dir,'data.tar.gz'));` y añadir `'--sha256-esperado',sha` a **las cuatro**
   llamadas a `restaurar.sh` del test. Aserciones existentes literales (incluida `/resultado=rechazado-manifiesto/`).
3. `la restauracion no restaura un tar con credenciales en claro`, `un tar con rutas prohibidas se rechaza y
   queda auditado`, `un respaldo ilegible se rechaza con exit 1 y queda auditado`: en cada uno
   `const sha=sha256De(join(run_dir,'data.tar.gz'));` después de `respaldoCompleto(...)` y
   `'--sha256-esperado',sha` en la llamada a `restaurar.sh`. Aserciones de motivo y de destino vacío literales.
4. `ningun fichero .env* viaja en el respaldo y la guarda los detecta`: se sustituye **exactamente** desde la línea que empieza por
   `const script=readFileSync(join(raiz,'scripts/respaldar.sh')` hasta la línea `assert.ok(restaurar.includes('^\\.envrc$')…`
   inclusive (hoy `tests/respaldo.test.mjs:74-79` tras el cherry-pick). Las líneas `const contenido=…` y el `for` de
   los tres valores (`valor-secreto`, `otra-clave`, `tercera-clave`) se conservan intactas. El bloque se sustituye por
   comprobaciones de **comportamiento**: para cada nombre de `['.envrc','.env.local','config.env']`, crear con
   `python3 -c` (como en los otros tests) un tar con `datos/estado.json` (`{}`) y `datos/<nombre>` con contenido
   inocuo `comentario sin asignaciones\n` (sin `=`), `respaldoCompleto(base,tar)`, destino vacío propio y
   `restaurar.sh` con `'--sha256-esperado',sha256De(join(run_dir,'data.tar.gz'))` → `assert.throws`,
   `assert.match(<audit de ese caso>,/resultado=rechazado-secretos/)` y `assert.deepEqual(readdirSync(destino),[])`.
   Cada nombre usa su propio `base` temporal (mkdtemp), su `audit.log` y su `rmSync` final. Como complemento
   (no en lugar de lo anterior) queda:
   `assert.match(readFileSync(join(raiz,'scripts/lib-comun.sh'),'utf8'),/reglas_credenciales\.py/,'lib-comun.sh debe delegar en reglas_credenciales.py');`
   **Si** alguno de los tres nombres no se rechaza con `rechazado-secretos`, eso es un hallazgo de seguridad del
   código de la Tarea 1: no se toca `scripts/`, se para y se escribe `bloqueo.md` con la salida.
5. Añadir al final del archivo dos tests:
   - `la restauracion sin digest externo ni firma no restaura y queda auditada`: tar válido con
     `datos/estado.json` (`{}`), `respaldoCompleto`, destino vacío, `restaurar.sh` **sin** `--sha256-esperado` →
     `assert.throws`; `assert.match(audit,/resultado=rechazado-sin-digest-externo/)`;
     `assert.deepEqual(readdirSync(destino),[])`.
   - `un digest externo que no cuadra no restaura y queda auditado`: igual con `'--sha256-esperado','0'.repeat(64)`
     → `assert.throws`; `assert.match(audit,/resultado=rechazado-digest-externo/)`; destino vacío.

**Pasos B** (archivo nuevo `tests/respaldo-firma-restauracion.test.mjs`; nunca se usa la clave de desarrollo real
ni `~/.claves`)
0. Cabecera literal: `const raiz=fileURLToPath(new URL('..',import.meta.url));` (igual que
   `tests/respaldo.test.mjs:9`); prohibido `process.cwd()` (los rojos por mutación corren una copia de `tests/`).
   Toda llamada a `restaurar.sh` en B lleva los argumentos completos
   `['<kit>/scripts/restaurar.sh','--respaldo',run_dir,'--destino',destino,'--audit-log',audit]` con `audit`
   dentro de `base`. Cada test limpia con `t.after(()=>rmSync(base,{recursive:true,force:true}))` (no un `rmSync`
   final), y `<tmp>`/`<tmp2>` de las claves se crean **dentro** de `base`.
1. Helper `kitTemporal()`: `mkdtemp`, `cpSync(join(raiz,'scripts'),join(kit,'scripts'),{recursive:true})`,
   `mkdirSync(join(kit,'certs'))`. `RAIZ_KIT` sale de la ubicación del script (`scripts/lib-comun.sh:26`), así que
   el kit copiado verifica contra **su** `certs/respaldo-firma.pub` (`lib-comun.sh:202-203`).
2. Generar un par desechable:
   `python3 <kit>/scripts/respaldo_firma.py generar-clave --privada <tmp>/privada.pem --publica <kit>/certs/respaldo-firma.pub`
   (la privada en un directorio temporal **fuera** del kit; nunca se imprime).
3. Respaldo de prueba: tar válido con `datos/estado.json` (`{}`), `data.tar.gz`, `SHA256SUMS` y `manifest.json`
   con `sha256` (misma forma que `respaldoCompleto` de `tests/respaldo.test.mjs`; copiar el helper, no importarlo).
   Firmar con `python3 <kit>/scripts/respaldo_firma.py firmar --manifiesto <run_dir>/manifest.json --privada <tmp>/privada.pem`
   (deja `<run_dir>/manifest.json.firma`, `respaldo_firma.py:161`).
4. Cinco tests, cada uno con su propio `base` (mkdtemp) limpiado con `t.after(()=>rmSync(base,{recursive:true,force:true}))`
   (regla B.0; ningún `rmSync` final):
   - `con el manifiesto firmado por la clave del kit se restaura sin digest externo`: `bash <kit>/scripts/restaurar.sh
     --respaldo <run_dir> --destino <vacio> --audit-log <audit>` (sin `--sha256-esperado`) → no lanza;
     `existsSync(join(destino,'datos','estado.json'))`;
     `assert.match(audit,/resultado=ok digest_externo=firma/)` (formato medido: `lib-comun.sh:284` escribe
     `... resultado=%s digest_externo=%s` y el éxito es `audit "ok"`, `restaurar.sh:242`).
   - `un manifiesto firmado que declara el sha256 vacio no se restaura aunque SHA256SUMS si lo declare`: el
     manifiesto conserva la clave con valor vacío (`sha256:''`) y se firma así (pasa la comprobación de claves de
     `restaurar.sh:80-90`, `digest_esperado_del_manifiesto` devuelve 1, `lib-comun.sh:252-262`, y se entra en
     `restaurar.sh:139-141`); `SHA256SUMS` correcto. Se corre con
     `spawnSync('bash',[join(kit,'scripts/restaurar.sh'),'--respaldo',run_dir,'--destino',destino,'--audit-log',audit],{encoding:'utf8'})`
     (argumentos completos, sin `--sha256-esperado`) y se comprueba: `status!==0`; `stderr`
     contiene `el manifiesto firmado no declara el sha256 del artefacto`; auditoría `/resultado=rechazado-manifiesto/`;
     destino vacío. (Prueba que la rama de la firma nunca toma el digest de `SHA256SUMS`.)
   - `un manifiesto alterado despues de firmar no se restaura`: firmar y luego reescribir `manifest.json` con
     `version:'9.9.9'` → `assert.throws`, `/resultado=rechazado-firma/`, destino vacío.
   - `un manifiesto firmado con una clave ajena no se restaura`: segundo par con
     `generar-clave --privada <tmp2>/privada.pem --publica <tmp2>/publica.pem` (nunca bajo `<kit>`, nunca
     `--forzar`); leer `<kit>/certs/respaldo-firma.pub` antes, firmar con la privada ajena y comprobar al final que
     `<kit>/certs/respaldo-firma.pub` no cambió (`assert.deepEqual` de los bytes antes y después) → `assert.throws`,
     `/resultado=rechazado-firma/`, destino vacío.
   - `un payload reemplazado bajo un manifiesto firmado no se restaura`: firmar el manifiesto del tar A; copiar
     encima un tar B válido (`datos/otro.json` = `{}`) como `data.tar.gz` y reescribir `SHA256SUMS` con el sha de B;
     `manifest.json` y `.firma` intactos → `assert.throws`, `/resultado=rechazado-checksum/`, destino vacío
     (lo frena `restaurar.sh:207-208`).

**Rojo por mutación** (los tests de B caracterizan código que ya existe; se prueba que detectan las defensas
rotas). Después de escribir B: `bash $S/verificar.sh respaldo-autenticidad 2 --rojo 'bash .superpowers/minimax/respaldo-autenticidad/mutar.sh'`.
`mutar.sh` lo escribió el arquitecto (no se edita): copia `scripts/` y `tests/` a un temporal, en la copia hace
que la rama de la firma tome el digest de `SHA256SUMS` y desactiva `restaurar.sh:208`, y sale 1 solo si
`un payload reemplazado bajo un manifiesto firmado no se restaura` y
`un manifiesto firmado que declara el sha256 vacio no se restaura aunque SHA256SUMS si lo declare` salen `not ok`.
Si imprime `LINEA BASE ROJA` (los dos casos no pasan en la copia **sin** mutar), `LOS TESTS NO DETECTAN LA
MUTACION` o `MUTACION NO APLICADA`, el rojo falla: corregir el test (no `scripts/`) o `bloqueo.md`. Si B o A.5
cambian después de un rojo por mutación registrado, ese rojo se **repite** (mismo comando) antes del verde: la
evidencia de mutación tiene que corresponder al test que se commitea.

**Rojo por mutación, parte A:** después de escribir A.5:
`bash $S/verificar.sh respaldo-autenticidad 2 --rojo 'bash .superpowers/minimax/respaldo-autenticidad/mutar-a.sh'`
(en una copia: el rechazo sin digest se audita como `ok` y se desactivan `restaurar.sh:126` y `:212`; sale 1 solo
si los dos tests de A.5 salen `not ok`). Mismas reglas que `mutar.sh`.

**Rojo de contrato** (después de escribir los tests de A y B, antes de nada más):
`bash $S/verificar.sh respaldo-autenticidad 2 --rojo 'env -u HEFESTO_FIRMA_CLAVE node --test tests/respaldo.test.mjs tests/respaldo-firma-restauracion.test.mjs'`
Hoy es rojo por los casos de A que siguen sin el digest **solo si** se escriben los tests de B y los nuevos de A
antes de añadir `--sha256-esperado` a los cuatro tests existentes. Orden obligatorio: (1) A.1 (solo el helper
`sha256De`), A.5, A.4 y B; (2) los dos rojos por mutación (`mutar.sh` y `mutar-a.sh`) y el rojo de contrato
(fallan al menos los 4 casos existentes sin digest; la salida debe contener `rechazado-sin-digest-externo` y **no**
debe contener `ReferenceError`); (3) A.2-A.3; (4) el verde.

**Tests de aceptación**
- `tests/respaldo.test.mjs`: los 7 casos de la Tarea 1 + 2 nuevos → `# tests 9`, `# fail 0`.
- `tests/respaldo-firma-restauracion.test.mjs`: 5 casos → `# fail 0`. En total el comando informa `# tests 14`, `# pass 14`.
- Ninguna aserción de motivo existente se debilita (`rechazado-manifiesto`, `rechazado-secretos`,
  `rechazado-rutas`, `rechazado-lectura` y los `deepEqual(readdirSync(destino),[])` siguen).
- `git -C <wt> status --short` no muestra ninguna `.pem` ni clave privada.

**Verificación**
`bash $S/verificar.sh respaldo-autenticidad 2 'env -u HEFESTO_FIRMA_CLAVE node --test tests/respaldo.test.mjs tests/respaldo-firma-restauracion.test.mjs'`
→ `# tests 14`, `# fail 0`, exit 0.

**Commit:** `git -C <wt> add -- tests/respaldo-firma-restauracion.test.mjs` y
`git -C <wt> commit -m "test(respaldo): las pruebas de node cubren el digest de fuera de banda y la firma del manifiesto" --only -- tests/respaldo.test.mjs tests/respaldo-firma-restauracion.test.mjs`

## Tarea 3: el README dice cómo se restaura de verdad

**Pasos**
1. Crear `tests/respaldo-documentacion.test.mjs`:
   ```js
   import test from 'node:test';
   import assert from 'node:assert/strict';
   import {readFileSync} from 'node:fs';
   import {join} from 'node:path';
   import {fileURLToPath} from 'node:url';
   const raiz=fileURLToPath(new URL('..',import.meta.url));
   const readme=()=>readFileSync(join(raiz,'README.md'),'utf8');
   const plano=()=>readme().replace(/\s+/g,' ');
   test('el README restaura con un digest conservado fuera del servidor',()=>{
     const lineas=readme().split('\n').filter(l=>l.includes('scripts/restaurar.sh '));
     assert.ok(lineas.length>0,'el README debe mostrar como restaurar');
     for(const l of lineas) assert.ok(l.includes('--sha256-esperado <sha256-conservado-fuera-del-servidor>'),`ejemplo sin digest: ${l}`);
     assert.ok(plano().includes('fuera del servidor en el momento del respaldo'),'el README debe decir donde se conserva el digest');
   });
   test('el README nombra la emergencia y no vende la firma como lista para produccion',()=>{
     const t=plano();
     assert.ok(t.includes('scripts/restaurar-emergencia.sh'),'el README debe nombrar el camino de emergencia');
     assert.ok(t.includes('--clave-firma'),'el README debe decir como se firma');
     assert.ok(t.includes('clave de desarrollo'),'el README debe avisar que la clave fijada es de desarrollo');
     assert.ok(t.includes('Sin ningun digest confiable no hay restauracion'),'el README no debe prometer una restauracion sin digest');
   });
   ```
2. **Rojo:** `bash $S/verificar.sh respaldo-autenticidad 3 --rojo 'node --test tests/respaldo-documentacion.test.mjs'`.
   La salida debe contener `ejemplo sin digest` y `el README debe nombrar el camino de emergencia` (fallos por
   aserción, no por archivo inexistente).
3. `README.md`, sección `## Respaldos`: la línea 42 pasa a
   `scripts/restaurar.sh --respaldo /var/backups/hefesto-reservas/<timestamp> --destino /data-restaurado --sha256-esperado <sha256-conservado-fuera-del-servidor>`
   y debajo del bloque de código se añade **literal** este párrafo (sin ninguna otra línea con
   `scripts/restaurar.sh ` seguido de espacio):

   > La restauracion exige autenticidad y no hay bandera para saltarsela. Al terminar cada respaldo, el
   > `sha256=` de la linea `backup … resultado=completed` del log de auditoria se copia fuera del servidor en el
   > momento del respaldo (gestor de secretos o registro aparte) y se usa esa copia al restaurar: el log local
   > vive en el mismo host que el respaldo y no sirve como prueba. La otra via es el manifiesto firmado con la
   > clave del kit (`certs/respaldo-firma.pub`; se firma con `--clave-firma RUTA` o `HEFESTO_FIRMA_CLAVE` al
   > respaldar); hoy esa es una clave de desarrollo y se rota antes de
   > produccion, con la privada solo en el gestor de secretos del servidor. Si no se conservo el digest ni hay
   > firma, pero una persona puede confirmar el digest por otro canal (no el directorio del respaldo), el camino
   > es `scripts/restaurar-emergencia.sh`, que exige ese digest confirmado, quien autoriza, el motivo y una
   > confirmacion literal, y lo deja en la auditoria (`--autoriza` y `--motivo` van en una sola linea, sin saltos).
   > Sin ningun digest confiable no hay restauracion.

   (Sin el `>` de cita: es un párrafo normal, cortado libremente a ~110 columnas; el test normaliza espacios y
   saltos con `plano()`. Ninguna línea del párrafo empieza por `scripts/restaurar.sh `.)

**Tests de aceptación**
- Los 2 casos de `tests/respaldo-documentacion.test.mjs`: rojos antes del paso 3, verdes después.
- Regresión: `bats --tap tests/backup_restore.bats` sin `not ok`.

**Verificación**
`bash $S/verificar.sh respaldo-autenticidad 3 'node --test tests/respaldo-documentacion.test.mjs && env -u HEFESTO_FIRMA_CLAVE bats --tap tests/backup_restore.bats'` → `# fail 0`, sin `not ok`, exit 0.

**Commit:** `git -C <wt> add -- tests/respaldo-documentacion.test.mjs` y
`git -C <wt> commit -m "docs(respaldo): el README restaura con un digest conservado fuera del servidor y avisa de la clave de desarrollo" --only -- tests/respaldo-documentacion.test.mjs README.md`

## Tarea final

1. `bash $S/verificar.sh respaldo-autenticidad final '"$HOME/bin/carga-segura" reservas-instalar -- npm run install:ci'`.
   **Antes**, probarlo sin registrar (`env -C <wt> "$HOME/bin/carga-segura" reservas-instalar -- npm run install:ci`);
   si falla (red o política de suministro), **no** se registra: se escribe la salida en `bloqueo.md` y se omiten
   los pasos 1 y 3 (typecheck/lint quedan para la CI de GitHub). Si funciona, se registra el paso 1.
2. Con instalación: `bash $S/verificar.sh respaldo-autenticidad final 'env -u HEFESTO_FIRMA_CLAVE npm test'` → `# fail 0`.
   Sin instalación: `bash $S/verificar.sh respaldo-autenticidad final 'env -u HEFESTO_FIRMA_CLAVE node --test tests/respaldo.test.mjs tests/respaldo-firma-restauracion.test.mjs tests/respaldo-documentacion.test.mjs tests/respaldo_firma_permisos.test.mjs tests/scripts.test.mjs'`
   y `npm test` completo queda para la CI de GitHub.
3. (solo si 1 pasó) `bash $S/verificar.sh respaldo-autenticidad final 'npm run typecheck && npm run lint'` → exit 0.
4. `bash $S/verificar.sh respaldo-autenticidad final 'command -v shellcheck >/dev/null || { echo "falta shellcheck"; exit 3; }; env -u HEFESTO_FIRMA_CLAVE bats --tap tests/backup_restore.bats && shellcheck -S warning scripts/respaldar.sh scripts/restaurar.sh scripts/restaurar-emergencia.sh scripts/lib-comun.sh'` → exit 0.
5. `bash $S/verificar.sh respaldo-autenticidad final 'red-team-fuzzer .'` → exit 0 (exit 1 = hallazgo alto: parar y `bloqueo.md`).
6. `bash $S/verificar.sh respaldo-autenticidad final 'universal-pattern-detector --with-semgrep .'` → exit 0.
Si el paso 4 sale 3 (falta shellcheck) es un límite del entorno: `bloqueo.md`, no hallazgo.
Si los pasos 4, 5 o 6 fallan por algo en `scripts/`, **no** se edita `scripts/`: `bloqueo.md` con la salida literal.
No commitear `node_modules`, `.pnpm-store`, `tsconfig.tsbuildinfo` ni ninguna clave.

## Fuera de alcance

- El plan `reservas-mvp` (privacidad, UI, CI con bats, despliegue, marca, catálogo) de la rama
  `feature/minimax-transformacion-grupo-b-reservas-20261208`: sigue pendiente, con su crítica abierta.
- Cambiar el comportamiento de `respaldar.sh`, `restaurar.sh`, `restaurar-emergencia.sh`, `lib-comun.sh`,
  `reglas_credenciales.py` o `respaldo_firma.py`.
- Añadir bats a la CI (es la Tarea 3 de `reservas-mvp`).
- La ayuda de `scripts/restaurar.sh:35` (anuncia `--permitir-sin-digest-externo`, ya eliminada): se corrige en los
  cinco kits Odoo a la vez, para no romper la identidad byte a byte (`restaurar.sh:16`).
- Rotar la clave pública fijada (`certs/respaldo-firma.pub`), que es de desarrollo: antes de producción se rota a
  una clave cuya privada esté solo en el gestor de secretos del servidor (decisión de César).
- Escapar o rechazar `\n`/`\r` en `--autoriza`/`--motivo` de `scripts/restaurar-emergencia.sh:93-95` (un motivo
  con salto de línea puede fabricar una línea falsa `… resultado=ok` en la auditoría): hallazgo de la crítica, a
  corregir en los cinco kits a la vez.
- **Condición de la PR:** no se mergea a `main` hasta rotar `certs/respaldo-firma.pub` (y, por ser zona sensible,
  la PR a `develop` queda abierta sin merge, pendiente de confirmación de otra casa).
- Los cambios sin commitear del checkout principal (`pnpm-workspace.yaml`, `tsconfig.tsbuildinfo`).
- Push, PR y merge (los hace el arquitecto tras la revisión; zona sensible: PR sin merge).

PLAN_LISTO
