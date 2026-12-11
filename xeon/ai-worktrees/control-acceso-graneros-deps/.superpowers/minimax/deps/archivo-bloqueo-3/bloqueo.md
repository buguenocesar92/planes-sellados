# Bloqueo: la Tarea 1 choca con tests de contrato del repo (sin commits)

El paso 1 al 4 se ejecutaron tal como dice el plan. La verificación 3 sale con 1.

## Verificaciones de la Tarea 1 (en verificacion.txt)
- 1 audit: verde. 2 validate: verde. 4 sin-mayores: verde (59 cambios, 0 saltos mayores).
- 3 comparar-unit: ROJA. 6 failed, 16 skipped, 191 passed (base: 1 failed, 196 passed).

## Causa: 5 fallos nuevos
1. `tests/Unit/PinDeFilamentShieldTest.php` (4 fallos): exige `~4.2.0` en composer.json y la 4.2.0 en el lock.
   El plan (#175) pide shield 4.3.1 / `~4.3.1`. El comentario del test dice que la 4.3.1, con `separator` '_' y
   `case` 'snake', lanza InvalidArgumentException (500 en roles) y cambia las claves de permisos sin migración
   automática: con la BD poblada se pierden permisos. Nombra el PR #88 de dependabot, que subía el mismo pin, como
   lo que debe bloquear. Toca autorización. No reproduje el fallo de la 4.3.1; es lo que declara el repo.
2. `tests/Unit/MfaVersion1262Test.php` (1 fallo): "el composer.lock fija laravel-muni-mfa en la 1.26.2 publicada"
   exige exactamente v1.26.2 y referencia ccd1cd3. El plan pide >= 1.26.3.

El sexto fallo (RedisEndurecidoTest) es el de la base. La salida lo muestra entre los "nuevos" (línea FAILED) porque
`comm` avisa que las listas no están en orden; probable diferencia de locale entre `sort` y la línea base (no
comprobado). El script está en dev26, fuera del worktree: no lo toqué.

No se puede cumplir a la vez: versiones >= las del PR, sin fallos nuevos y sin tocar tests ("Fuera de alcance").

## Decisión que falta (arquitecto)
- Shield (propuesta): excluirlo. Dejar `~4.2.0` en composer.json, sacarlo del `update` y agregar
  `--with=bezhansalleh/filament-shield:~4.2.0`. La 4.3 va en una tarea propia con migración de claves.
  No probé que Filament 5.12.0 resuelva ni funcione con shield 4.2.0.
- MFA: excluirlo (queda 1.26.2) o autorizar en el plan que se actualice MfaVersion1262Test a 1.26.3 con su referencia.
- Con shield en 4.2.0, composer.json quedaría sin cambios.

## Estado
- Sin commits. `composer.json` y `composer.lock` quedan modificados sin commitear (con shield 4.3.1: NO commitear
  así). `vendor/` corresponde a ese lock; tras cambiar el lock hay que volver a correr `composer install`.
- Tareas 2, 3 y Final no ejecutadas, por la instrucción de detenerse.
