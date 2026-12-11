## Revisión de `mfa-canales-r4`, ronda 1

**Veredicto: CAMBIOS.** El código está bien y las comprobaciones locales pasan. Falta un solo requisito: la evidencia del CI remoto que pide la verificación final.

### Lo que cumple

- **El código es el mismo que aprobó la revisión de r3.** Siguen valiendo T1, T2a, T2b (MFA-02, alias y rutas con prefijo, `habilitado()`), T3 a T7 y el inventario con solo líneas `slug2`. Los commits posteriores a `59ba37c` son de otros slugs, como dice `plan.md:1432-1433`, y no los evalué aquí.
- **T9.** El test usa `-e` y exige `exitCode() === 1` (`tests/Feature/RegeneraSesionDestruyeLaAnteriorTest.php:50-53`), así que ya no puede pasar en vacío. Pasa en los bloques 1 y 15.
- **Cambio autorizado `ae4028d`.** El `git diff 2ee1bd4 ae4028d` registrado muestra que solo cambió `shell_exec` por `Process::run([...])` y el `use`. Las aserciones son idénticas.
- **El grep de T2b** da 9 líneas, todas en `MetodosDeVerificacion.php` y todas detrás de `habilitado()`. No hay ninguna en `VerificarMfa.php`.
- **T6** se corrió con el comando exacto del plan y terminó verde (23 passed).
- **Comprobaciones locales de la verificación final:**
  - `pint --test` pasa.
  - `composer audit` no encuentra avisos.
  - `red-team-fuzzer` da 0 ALTO y 0 MEDIO.
  - `universal-pattern-detector` da 0 ALTO y 0 MEDIO (26 BAJO, todos de estilo).
- **T1.** El verde se hizo con los archivos que siguen existiendo, como autoriza `plan.md:1439-1440`.
- **Tests omitidos.** Los 5 o 6 skipped son de las rutas HTTP de passkey (slug 2) y de canales débiles (slug 3), que el plan difiere a esos slugs.

### CAMBIOS

1. **`.superpowers/minimax/mfa-canales-r4/verificacion.txt`: falta el bloque `final` del CI remoto** que exige `plan.md:1411-1414`. No hay ningún `gh pr checks` ni comprobación de `headRefOid`.
   - Por el régimen del 2-dic, ese CI es la única evidencia de la suite Pest completa y de PHPStan nivel 8. Las tareas T2b, T3, T4, T5 y T6 delegan en él su «suite completa» (`plan.md:1408-1409`). Sin ese bloque no hay prueba de PHPStan ni de la suite entera en `HEAD`.
   - Además, `MfaOctaneSinEstadoResidualTest` falló (exit 1) en los bloques 3 y 10. Solo pasa en los bloques 23 y 24, que son posteriores a `ec1e74e`. El CI sobre el `HEAD` actual es lo que confirma que no queda roto.
   - **Corrección:** subir la rama al PR #14 y registrar, con `exit=0`, el comando literal del plan:
     `bash $S/verificar.sh mfa-canales-r4 final 'gh pr checks 14 -R buguenocesar92/hefesto-laravel-mfa --watch --interval 300 && test "$(gh pr view 14 -R buguenocesar92/hefesto-laravel-mfa --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 14 -R buguenocesar92/hefesto-laravel-mfa --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'`
   - En ese bloque deben verse el job `pruebas` (Pest + PHPStan + Pint + audit) en `pass` y el `headRefOid` igual a `HEAD`.

### Observación que no bloquea (sigue de r3)

`intentos_por_dia.maximo` usa `enteroConCeroComoUno(…, 100)` y el plan pide `entero(…, 100)` (`plan.md:834`). Con `MFA_TOPE_DIARIO=0` el código aplica un tope de 1, más estricto que el plan. Si se mantiene, conviene anotarlo como desvío.

VEREDICTO: CAMBIOS
