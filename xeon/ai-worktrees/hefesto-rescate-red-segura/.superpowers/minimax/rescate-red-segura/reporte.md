# Reporte rescate-red-segura

- Tareas 1 (49735fcd), 2 (70bf8da2), 3 (d52bcff) y 4: hechas, verde.
- **Desvío autorizado (arquitecto, 29-nov 23:00), Tarea 3:** en `tests/ClienteHttpSeguroTest.php`, los tests «un DNS
  lento que se come el plazo total corta antes de conectar» y «si el plazo se acaba entre saltos no se sigue la
  redirección» usaban `Rechazo::de(fn () => …)`, que captura `$reloj` por valor. Se cambió a
  `Rechazo::de(function () use (&$reloj, …) { return …; })`. Rojo previo registrado (2 fallos); verde: suite del
  paquete, 210 pasan, 0 fallidos.
- Tarea 3: `pint` reformateó `tests/Ritmo/RitmoPorHostTest.php` y `tests/Soporte/ResolvedorFalso.php`.
- **Desvío autorizado (arquitecto, 30-nov 01:40), Tarea 4:** en `tests/Psl/ListaDeSufijosTest.php`, el regex del
  `preg_match_all` capturaba las líneas comentadas (`//checkPublicSuffix(...)`) de `test_psl.txt`. Se ancló al inicio
  de línea (`/^checkPublicSuffix\(...\);/m`) y se agregó la aserción de ≥ 70 vectores probados. Sin cambiar datos ni
  fixture. Verde de la 4: 56 pasan.
- Commit extra 01b00a63: fix de PHPStan nivel 8 en `src/Psl/ListaDeSufijos.php` (preg_split puede dar false).
- **Desvíos autorizados (arquitecto, 30-nov 02:30 y 02:45), verificación final:**
  1. `tests/Soporte/ServidorLocal.php` y `ServidorTls.php` lanzan sus servidores con `Symfony\Component\Process\Process`
     (comando como arreglo, sin shell) en vez de `proc_open`, porque `red-team-fuzzer` marcaba `EXEC_VARIABLE`. Se declaró
     `symfony/process ^8.2` en `require-dev` (versión ya instalada: v8.2.0); `composer.lock` está ignorado. Commit d9248102.
  2. gitleaks: se escanean solo `src tests resources` del paquete (los 6 hallazgos previos estaban en `vendor/`).
  3. `~/bin/carga-segura` fuera de los comandos de `verificar.sh`.
  4. En `verificacion.txt` queda un bloque extra `tarea=final … -- true` (exit 0) de una corrida por error; no se editó.
- Verificación sobre d9248102 (N=4 y `final`, en serie): pest (266 pasan, 0 fallidos, 0 omitidos; 2 warnings de
  `fsockopen` ya presentes antes), PHPStan nivel 8, Pint, gitleaks, red-team-fuzzer y universal-pattern-detector, todas con exit 0.
- Pendiente para el arquitecto: `/security-review` (zona sensible), según el plan.

## Ronda de corrección (revision-2.md)
- Desvío de la precondición de la Tarea 1 (ítem 3): el plan pedía `test "$(git rev-parse --abbrev-ref HEAD)" = feature/rescate-contrato`.
  El worktree está en `feature/rescate-red-segura` por decisión del coordinador (fast-forward a `feature/rescate-contrato` 7887cec1),
  así que se usó `git merge-base --is-ancestor feature/rescate-contrato HEAD && test -f … && grep -qF … && test -f …`
  (mismos archivos y firma comprobados). Salida: `exit=0` (`verificacion.txt`, marca `tarea=1 rojo=0`, primer bloque).
  Confirmado por el arquitecto en `anexo-arquitecto.md` (30-nov 05:10).
- Ítem 1: `ClienteHttpSeguro` aplica `min(tope de la petición, tope del tipo según LimitesDeRed)`; test nuevo
  «conTopeDeCuerpo nunca supera el tope configurado…» (rojo: 5000 en vez de 1000; verde después).
- Ítem 2: `Secreto::borrar()` saca la entrada del `WeakMap` antes de `sodium_memzero($copia)` (refcount 1).
- Ítem 4: README corregido: el paquete es la primera capa y nftables de la isla `rescate` la segunda (spec §9.1.9).
- Verificación tras la corrección: tareas 3 y 1 y `final` completa (pest 267 pasan, PHPStan 8, Pint, gitleaks, red-team-fuzzer,
  universal-pattern-detector), todas con exit 0.
