No encontré objeciones bloqueantes. Contrasté el plan con el código y todo lo que el constructor tiene que ejecutar se sostiene.

**Lo que comprobé:**
- **Referencias al código.** Las que el plan cita existen y dicen lo que el plan afirma:
  - Las constantes `PERMISO_ENVOLTURA` y `PERMISO_TEMPORAL` están en `scripts/respaldo_firma.py:51-52`.
  - Los `os.chmod` de los temporales están en `:132` y `:151-155`.
  - `os.open` con `PERMISO_ENVOLTURA` y el `os.fchmod` posterior están en `:225-230`.
  - El mensaje «no se pisa» está en `:232-233`.
- **La prueba nueva distingue de verdad el defecto.** En HEAD, sin `fchmod`, `os.open(..., 0o444)` con umask 077 deja el archivo en 0400. Por eso el caso 1 falla con «modo medido: 400» y los casos 2 (umask 000) y 3 (umask 022) pasan.
- **El caso 3.** La segunda escritura lanza `RespaldoError` (`scripts/respaldo_contrato.py:37-42`, que importa `respaldo_firma` en `:30`). Python imprime ese mensaje en la traza, `run` junta stdout y stderr, así que la comprobación de «no se pisa» funciona.
- **El comando rojo.** `verificar.sh` corre el comando con `bash -c` en la raíz y, con `--rojo`, sale 0 si el comando falló (`verificar.sh:175-185`). La lógica `[ $rc -eq 0 ] && exit 1 || exit 0` cuadra: un error de `git archive`, `tar`, `import` o `bats` no se puede hacer pasar por rojo. La guarda `! grep -q "os.fchmod"` confirma que HEAD todavía no trae el cambio.
- **El comando verde.** Pide `1..6`, seis `ok` y un solo `# skip`. Ese skip es real: `docs/CONTRATO-RESPALDO.md` no menciona `genpkey`, así que salta en `tests/firma_permisos.bats:75-76`.
- **El árbol queda limpio.** El `import` crea `scripts/__pycache__/`, pero está ignorado (`.gitignore:5`). `backup_restore.bats` trabaja en `$BATS_TEST_TMPDIR`. Ni el paso 0 ni la tarea final 5 se rompen por eso.
- **La comprobación del último commit (tarea final 6).** Lista los tres archivos ya ordenados y quita la línea en blanco inicial con `sed`, así que el `diff` coincide.

**Observaciones que no bloquean:**
1. **Paso 0, al reanudar.** Dice «comprobar que es idéntico al bloque del paso 1» pero no da el comando. Un constructor sin criterio puede dudar. Corrección: reescribir siempre `tests/envoltura_permisos.bats` con el bloque literal (da el mismo resultado si ya era idéntico) y quitar la comparación.
2. **Un fallo nuevo que entra en este mismo commit.** Antes de este cambio, `os.fchmod` no se llamaba, así que no podía fallar. Ahora, si `fchmod` falla (p. ej. en NFS/CIFS), queda un archivo vacío y el descriptor abierto, y todo reintento choca con «no se pisa». El plan lo deja fuera de alcance para no romper la igualdad byte a byte con los otros kits, y es defendible. Conviene que el coordinador lo apunte como pendiente del contrato común antes de propagar este commit a más kits.
3. **Lo que la prueba no cubre.** Los casos 1 y 2 miden el modo pero no comprueban que el contenido se escribió. No hace falta para este objetivo; solo marca el límite de lo que prueba.

No hay superficie nueva de inyección, SSRF ni IDOR, ni secretos. La prueba usa una firma ficticia (`b"firma"`) y no lee claves.

CRITICA: SIN_OBJECIONES
