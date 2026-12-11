# Constancia del arquitecto: el rojo de la Tarea 3 no puede existir sobre la base sellada

El arquitecto (carril mfa) lo comprobó el 2-dic.

**Por qué no hay rojo.** La base sellada `be70976` ya tiene el comportamiento que pide el test de aceptación de la
Tarea 3 (`tests/Feature/TopesTotpYPasskeyTest.php`). Lo trajo la T6 del slug mfa-canales. En
`git show be70976:src/Support/DesafioMfa.php`, línea 60, `$adivinable = ! $esRecuperacion && $id !== 'passkey';`:
TOTP entra en los topes de fallos de hora y de día, y la passkey queda fuera. Por eso el test pasa en la base.

**Evidencia en `verificacion.txt`:**
- `:1867-1877`: el test, en un worktree desechable en `be70976` con `vendor` copiado, arranca bien (sin errores de
  arranque) y da 3 passed, con `rojo=1 exit=0`. Es la prueba honesta de que el test no falla en la base.
- `:1351-1415`: el rojo anterior, con error de arranque (`Target class [config]`, 0 aserciones), queda descartado. La
  causa fue un `vendor` enlazado que el propio arquitecto había indicado.

**Lo único que cambió en la Tarea 3.** El id fijo `'passkey'` pasó a la lista configurable
`hefesto-mfa.metodos_no_adivinables` (`a30ef73`). Ese cambio sí tiene rojo auténtico: `MetodosNoAdivinablesPorConfigTest`,
bloque `tarea=3 rojo=1 exit=1` en `:925-968`, con su verde después.

**Conclusión.** El plan pedía un rojo para un comportamiento que la base ya cumplía, y no se puede fabricar un rojo sin
debilitar la base. No se toca el plan sellado (sin re-sellar entre rondas). Se deja esta constancia para la revisión y
para la confirmación de Opus.

## Ronda 3: rojo en la base que pidió el revisor (2-dic 07:47)

El arquitecto corrió el rojo en un worktree desechable en `9682992`, el padre de `a30ef73`, con `vendor` copiado
(`cp -a`), `TopesTotpYPasskeyTest.php` de HEAD encima y el slug enlazado. Resultado: 3 passed (4 aserciones),
`verificacion.txt:2166` y siguientes, con `rojo=1 exit=0`.

Conclusión: el test no detecta el cambio de `DesafioMfa`. El comportamiento («passkey fuera de los topes, TOTP
dentro») ya lo traía la base por el id fijo `'passkey'`, y la Tarea 3 solo lo movió a la configuración. Lo que sí
detecta ese cambio es `MetodosNoAdivinablesPorConfigTest` (rojo auténtico en `:925-968`). Corregir el test de
aceptación es cambiar el plan, y eso exige un slug nuevo, no re-sellar este.
