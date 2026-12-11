# Bloqueo — Tarea 3, verificación `tok4-unit`

## Estado

- Tarea 1: hecha y verificada (commits `c0f7bf4` prueba, `25b4111` modelo).
- Tarea 2: hecha y verificada (commit `048d4eb`).
- Tarea 3: prueba commiteada (`ebd2944`); rojo registrado (exit=1). Código hecho en el working tree **sin commitear**:
  `app/Models/HeadlessApiToken.php` (`allowsAbility()`), migración nueva
  `database/migrations/2026_12_03_120000_revocar_tokens_headless_con_comodin.php` y `CHANGELOG.md`.
  Verificaciones de la tarea 3: `tok4-t3` exit=0, `tok4-stan3` exit=0, grep de CHANGELOG exit=0,
  **`tok4-unit` exit=1** (líneas 98-108 de `verificacion.txt`). No se commitea el `fix(seguridad)` hasta que esta
  verificación pase.

## Comando que no puede pasar tal cual

```
~/bin/carga-segura tok4-unit -- bash -c 'o=$(vendor/bin/pest tests/Unit/HeadlessApiTokenAllowsAbilityTest.php --fail-on-incomplete --fail-on-skipped 2>&1); r=$?; printf "%s\n" "$o"; test $r -eq 0 && printf "%s\n" "$o" | command grep -qE "Tests:[[:space:]]+4 passed"'
```

## Error literal (`verificacion.txt`, vista con `cat -v`)

```
  ^[[90mTests:^[[39m    ^[[32;1m4 passed^[[39;22m^[[90m (10 assertions)^[[39m
### VERIFICAR fin tarea=3 rojo=0 exit=1
```

## Causa

Las 4 pruebas pasan (Pest sale con 0), pero `phpunit.xml:5` tiene `colors="true"`, así que Pest emite códigos ANSI
aunque la salida vaya a un `$(...)`. Entre `Tests:` y `4 passed` quedan `ESC[39m` y `ESC[32;1m`, que no son
`[[:space:]]`, y el `grep -qE "Tests:[[:space:]]+4 passed"` nunca coincide. Es determinista: el comando literal no
puede dar 0 en este repo.

## Corrección sugerida para el plan (la decide el arquitecto)

Agregar `--colors=never` a la llamada de Pest dentro del comando, o limpiar ANSI antes del grep
(`sed 's/\x1b\[[0-9;]*m//g'`). No modifiqué el comando ni `phpunit.xml` (fuera del plan).
