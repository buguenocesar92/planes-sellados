# Bloqueo parcial — tenant-volcado-prueba-r2, Tarea 3 (3-dic)

Tareas 1 y 2: hechas, verdes y commiteadas (2aef3c1, 59801b0). Tarea 3: README hecho; el test de aislamiento, transcrito
literal del plan, **no puede pasar** en su prueba 1. No lo edité (es el test de aceptación del plan sellado).

## Motivo exacto

`tests/retiro-prueba-aislamiento.bats`, prueba 1, revisa con `grep -nF` cada archivo de `carril()`, y `carril()` incluye
el propio `tests/retiro-prueba-aislamiento.bats` («el último, el propio test, también se revisa»). Los fragmentos se arman
por partes en `fragmentos()` para que el archivo no se contenga a sí mismo, pero el **título** de la prueba 1 (plan.md:698)
los trae enteros:

```
@test "aislamiento: ningún archivo del carril ni la sección del README referencia systemd de usuario, %h/, /home/cesar, ~/.config/hefesto ni carga-segura" {
```

Salida real (registrada en verificacion.txt, tarea=3 rojo=0 exit=1):

```
not ok 1 aislamiento: ningún archivo del carril ni la sección del README referencia systemd de usuario, %h/, /home/cesar, ~/.config/hefesto ni carga-segura
# (in test file tests/retiro-prueba-aislamiento.bats, line 30)
#   `[ "$status" -eq 1 ] || { echo "$f referencia algo prohibido:"; echo "$output"; return 1; }' failed
# tests/retiro-prueba-aislamiento.bats referencia algo prohibido:
# 23:@test "aislamiento: ningún archivo del carril ni la sección del README referencia systemd de usuario, %h/, /home/cesar, ~/.config/hefesto ni carga-segura" {
ok 2 …
ok 3 …
ok 4 README: prueba de descifrado en el VPS desechable, ya no en el Xeon
```

Comprobado a mano con los mismos cinco fragmentos: ningún otro archivo del carril (script, los dos bats de las
tareas 1-2, el ayudante, el stub) ni la sección nueva del README tiene coincidencias; la única es esa línea 23.

## Qué haría falta (decisión del arquitecto)

Reescribir el título de la prueba 1 sin los fragmentos literales, por ejemplo:
`@test "aislamiento: ningún archivo del carril ni la sección del README referencia systemd de usuario, el home, la config de hefesto ni el limitador de carga" {`
Con ese único cambio las 4 pruebas deberían pasar (las 2-4 ya pasan y el cuerpo de la 1 no encuentra nada más).

## Estado dejado

- README.md y tests/retiro-prueba-aislamiento.bats (literal del plan) commiteados juntos, con el bloqueo en el mensaje.
- Final: los dos escáneres locales registrados; el final remoto (`gh pr checks`) no se corre (CI pausado, regla (e)).
