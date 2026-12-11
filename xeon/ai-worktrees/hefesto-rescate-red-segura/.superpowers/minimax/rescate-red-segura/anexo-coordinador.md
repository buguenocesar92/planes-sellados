# Anexo del coordinador
- Registra cada verificación con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-red-segura <N|final> [--rojo] '<comando>'`, siempre con el número de tarea (la de escáneres también con su N además de `final`).
- uv: `export UV_PROJECT_ENVIRONMENT=/home/cesar/ai-worktrees/_venvs/rescate-red-segura`. Nunca `data-py/.venv` ni symlinks fuera del repo.
- Docker solo con contenedores desechables con nombre propio del carril; bájalos al terminar aunque algo falle.
- Una suite pesada a la vez: usa los tests acotados del plan; la suite completa solo al cierre.
- Antes de terminar, vuelve a correr TODAS las verificaciones sobre el último commit.
- Solo código y commits locales: nunca push, merge, PR, stash ni cambio de rama. Nada de CI remoto.

# Decisión del arquitecto (29-nov 23:00) sobre bloqueo.md de la Tarea 3
- Diagnóstico aceptado: los dos tests «un DNS lento que se come el plazo total corta antes de conectar» y «si el plazo
  se acaba entre saltos no se sigue la redirección» capturan `$reloj` por valor dentro de `fn () =>`, así que no pueden
  ver el reloj adelantado. Es un defecto del plan, no del código.
- AUTORIZADO, solo en esos dos tests de `packages/hefesto-red-segura/tests/ClienteHttpSeguroTest.php`: reemplazar
  `Rechazo::de(fn () => ...)` por `Rechazo::de(function () use (&$reloj, <las demás variables que use>) { return ...; })`.
  No cambiar aserciones, datos, nombres ni ningún otro test. Registrar el rojo previo si lo hay, y el verde.
- Anotar el cambio en `reporte.md` como desvío autorizado. Borrar `bloqueo.md` al reanudar.
- Seguir con el resto de la Tarea 3 (README, párrafo de §9.1.6), la Tarea 4 y la verificación final.

# Decisión del arquitecto (30-nov 01:40) sobre bloqueo.md de la Tarea 4
- Diagnóstico aceptado: el regex del test captura las líneas comentadas (`//checkPublicSuffix(...)`) de test_psl.txt,
  que el upstream desactivó. Es un defecto del plan.
- AUTORIZADO, solo en `packages/hefesto-red-segura/tests/Psl/ListaDeSufijosTest.php`: anclar el patrón del
  `preg_match_all` al inicio de línea con la bandera `m` (`/^checkPublicSuffix\(...\);/m`). Sin cambiar aserciones,
  datos ni el fixture. Agrega una aserción de que se probaron ≥ 70 vectores, para que el ancla no deje el test vacío.
- Anotarlo en reporte.md como desvío autorizado, borrar bloqueo.md, commitear la Tarea 4 y correr la verificación final
  completa (con su número 4 y como final).

# Decisión del arquitecto (30-nov 02:30) sobre bloqueo.md de la verificación final
1. red-team-fuzzer EXEC_VARIABLE en `tests/Soporte/ServidorLocal.php:68`: NO mover el archivo a `tests/fixtures/` (sería
   esquivar el escáner). AUTORIZADO: pasar a `proc_open` un arreglo literal construido en la misma llamada
   (`proc_open([PHP_BINARY, '-S', '127.0.0.1:'.$puerto, ...], ...)`), sin variable intermedia ni shell. Mismo
   comportamiento; los tests no cambian. Si el escáner sigue marcándolo, detente y escribe bloqueo.md con su salida.
2. gitleaks: los 6 hallazgos están en `vendor/` (no versionado, de terceros). AUTORIZADO reemplazar el comando de
   gitleaks de la Tarea 4 y de `final` por el que solo escanea el código del paquete:
   `for d in src tests resources; do gitleaks dir --redact --no-banner packages/hefesto-red-segura/$d || exit 1; done`
   (igual que rescate-contrato). No crear `.gitleaks.toml` nuevo.
3. Anotar ambos desvíos en reporte.md, borrar bloqueo.md, commitear y repetir la verificación final completa con su
   número 4 y como `final`.

# Decisión del arquitecto (30-nov 02:45) sobre el segundo bloqueo de la verificación final
1. red-team-fuzzer sobre `tests/Soporte/ServidorLocal.php`: NO usar `\proc_open(` ni mover el soporte (sería esquivar).
   AUTORIZADO: reemplazar `proc_open` por `Symfony\Component\Process\Process` con el comando como arreglo
   (`new Process([PHP_BINARY, '-S', ...])`, sin shell), que ya está en `vendor/` como transitiva. Declararla en
   `require-dev` del paquete con la restricción de la versión ya instalada (`composer show symfony/process` para leerla;
   no subir ninguna otra dependencia; `composer.lock` del paquete solo si cambia por esto). Mismo comportamiento, tests
   sin cambios. Si el escáner aún lo marca, detente y pega su salida en bloqueo.md.
2. gitleaks: aplicar el comando autorizado antes (solo `src tests resources` del paquete).
3. Quitar `~/bin/carga-segura` de dentro de los comandos de `verificar.sh` (el constructor ya corre dentro): comando directo.
4. El bloque extra `-- true` de verificacion.txt se deja (no se edita a mano); anótalo en reporte.md.
5. Borrar bloqueo.md, commitear y repetir la verificación final completa (N=4 y `final`).

# Decisión del arquitecto (30-nov 04:10) sobre la revisión 1 (compuertas mecánicas)
La compuerta toma el último resultado de cada comando registrado; los dos comandos originales del plan quedaron en rojo.
1. AUTORIZADO crear `packages/hefesto-red-segura/.gitleaks.toml` con `[extend] useDefault = true` y un
   `[allowlist]` de `paths = ['''(^|/)vendor/''']` (solo `vendor/`, que no se versiona; nada más). Commit propio.
2. Volver a correr, con el texto EXACTO del plan (sin cambiar ni una letra, aunque traiga carga-segura), en serie:
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rescate-red-segura final '~/bin/carga-segura rrs-gl -- gitleaks dir --no-banner --redact packages/hefesto-red-segura'`
   y el de `~/bin/carga-segura rrs-fuzz -- red-team-fuzzer .`. Si alguno vuelve a salir con 1, detente y pega la salida en bloqueo.md.
3. Luego repite N=4 de esos dos. No edites verificacion.txt a mano.

# Confirmación del arquitecto (30-nov 05:10) — revisión 2, ítem 3
- Confirmo el desvío de la precondición de la Tarea 1: el worktree está en `feature/rescate-red-segura` por decisión del
  coordinador (fast-forward a `feature/rescate-contrato` 7887cec1), así que `git merge-base --is-ancestor
  feature/rescate-contrato HEAD` es la comprobación correcta. Anótalo en reporte.md con el comando y su exit=0.
- Corrige los ítems 1, 2 y 4 de revision-2.md tal como están escritos, con sus tests (rojo antes, verde después) y la
  verificación de tareas afectadas y `final`.
