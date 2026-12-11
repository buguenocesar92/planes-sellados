No tengo objeciones que bloqueen el plan: puede sellarse tal como está. Lo contrasté con el código del worktree, sin ejecutar nada.

**Comprobado contra el código:**
- **Parche t1:** los contextos coinciden con el código. El pin viejo está en `strix-guard/README.md:69`, `strix-guard/tests/instalar-hooks.bats:18` y `strix-guard/tests/hallazgos-rango.bats:19`. Los `remote add origin/foo` están en `hallazgos-rango.bats:87` y `:258`. El test 71 tiene `skip` si falta gitleaks (`:253`), y la verificación ya exige que no quede en skip.
- **Parche t2b:** el bloque del stub legacy (`strix-guard/tests/salud-hooks.bats:41-44`) y el `export STRIX_GUARD_INSTALLER` (`:72`) coinciden. Hay 14 tests previos (`:157`–`:265`), así que el total de 21 cuadra.
- **Los tests nuevos sí fallan hoy, y por la razón correcta:**
  - Con el instalador en blanco, `strix-guard/verificacion/salud-hooks.sh:354` ejecuta `"$repo"` y el script sale 1, no 2.
  - Sin instalador, se usa el legacy (`:48`): imprime `  post-commit -> ` y sale 0.
  - En el test de fallo cerrado, el stub legacy sobrescribe `.xeon-strix-original`. Eso hace saltar «CAMBIO» (`:369`), sin el texto «fallo la reinstalacion».
  - Ninguno es tautológico.
- **Parche t3:**
  - El `exit 2` dentro de `reparar()` termina el script con 2, aunque `main` lo llame como `reparar || exit 1` (`:254`), porque `reparar` no corre en un subshell.
  - Los tests previos de `--reparar` siguen en verde: el `setup` deja `$GATE/strix-guard` ejecutable (`salud-hooks.bats:62-63`), y eso satisface la guarda del escáner.
  - Pasar `STRIX_GUARD_ESCANER` solo en la llamada es coherente con cómo lo lee `strix-guard/instalar-hooks:539-543`.
- **Test de integración:** copiar `instalar-hooks`, `lib` y `hooks/pre-push` a `$GATE` funciona, porque el instalador resuelve todo desde su propio directorio (`instalar-hooks:44-47`, `:59`).
- **Tarea final:** el punto 6 excluye `.superpowers/`, así que los `.diff` extraídos ahí no la ensucian. El grep del punto 5 no confunde `instalar-hooks` con el subcomando `instalar-hook`.

**Dos riesgos que no pude comprobar y que el plan ya controla:**
- Que el commit `8534748` exista en el clon local (Tarea 2, paso 1). Si no existe, `git checkout` falla y el constructor se detiene.
- Los recuentos exactos (39, 21 y `1..288`) dependen de tener gitleaks instalado y de que nadie mueva el HEAD. Si fallan, reportan rojo; no dan un falso verde.

**Para que César lo tenga presente:** este plan da por bueno el pin `cf5ef520…`. Desde aquí, `salud-hooks --reparar` escribirá ese sha en `strix-guard.sha256` de los repos que repare, mientras la flota sigue pineada a `da34f9b8…` hasta que se republique. Eso está declarado fuera de alcance y no corresponde a este plan corregirlo.

CRITICA: SIN_OBJECIONES
