Revisé el diff contra el plan sellado `mavis-gate-instalador-canonico-r2`, más los commits y la salida de verificación que dejó MiniMax. No encontré nada que haya que cambiar.

**Cumplimiento del plan**
- **Tarea 1:** los cambios coinciden línea a línea con el parche t1. Se crea `pin-flota.bash` con el pin `cf5ef520…`, `instalar-hooks.bats:18` y `hallazgos-rango.bats:19` lo cargan con `source`, y en las líneas 87 y 258 ya no se usa `git remote add` sino `git config remote.origin/foo.url`. También se actualizó el README.
- **Tarea 2:** se trajeron `pre-push.sha256` y `instalar-hook-canonico.bats` desde 8534748. El único cambio es t2a: `SHA_ESCANER="$PIN_FLOTA"`, tomado de `pin-flota.bash`. Los 7 tests de t2b y el `unset STRIX_GUARD_ESCANER` del `setup` quedaron tal cual.
- **Tarea 3:** el parche t3 en `salud-hooks.sh` está idéntico al del plan:
  - el instalador por defecto pasa a ser `$DIR/instalar-hooks`;
  - si el instalador está vacío o no existe, sale con 2;
  - si el escáner no existe o no se puede ejecutar, sale con 2;
  - `STRIX_GUARD_ESCANER` se pasa solo en la llamada al instalador, sin `export` global.
- Son exactamente 3 commits, uno por tarea, con los mensajes del plan y sin ninguna atribución a una IA. No se tocaron `strix-guard/strix-guard`, `hooks/pre-push` ni `CORRECCION-STRIX.md`. Lo que no está commiteado vive solo en `.superpowers/` y no se agregó a ningún commit.

**Evidencia en `verificacion.txt`**
Todo coincide con lo que el plan espera:
- **Rojo de la Tarea 1:** fallan los tests 1, 31, 32 y 39, por el pin viejo y por el error de git 2.53. Después de corregir, pasan los 39 y el «T2 (repro hallazgo 3)» corre sin skip.
- **Los 12 tests traídos:** antes de editarlos falla exactamente 1, el número 5; después pasan los 12. `sha256sum -c` responde `OK`.
- **Tests nuevos de la Tarea 2:** los 6 fallan con mensajes que tienen sentido. Por ejemplo, falta `canonico.log`, o el código de salida es 1 cuando se esperaba 2. Recuento: 6 en rojo y 15 en verde.
- **Tarea 3:** pasan los 21, y siguen pasando los 21 con `STRIX_GUARD_ESCANER=/no/existe`. `shellcheck` sale limpio.
- **Tarea final:** la suite completa da `1..288` sin ningún fallo. Los chequeos de `da34f9b8` y de los llamadores del subcomando viejo salen bien, igual que el conteo de commits y el working tree limpio.
- **Escáneres:** `red-team-fuzzer` analizó 17 archivos y no encontró nada. `universal-pattern-detector` analizó 0 archivos: eso significa que **no tuvo cobertura**, no que el código esté libre de hallazgos, porque esa herramienta no analiza shell.

**Seguridad**
- No hay secretos reales: el `ghp_` de los tests se arma por partes en tiempo de ejecución y el valor es sintético.
- Los comandos del instalador se ejecutan como arreglo, con sus argumentos entre comillas.
- `STRIX_GUARD_ESCANER` solo afecta al instalador. Las suites que corre `reparar()` no lo heredan, que era lo que pedía la objeción.

Como es zona sensible, la PR queda abierta y sin merge, como dice el plan.

VEREDICTO: APROBADO
