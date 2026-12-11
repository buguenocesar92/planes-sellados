# Bloqueo en `req-datapy-chunk`, tarea 2 (prueba de humo)

## Estado

- Tarea 1: hecha y en verde, commit local `05dc938` (224 passed, 3 skipped; ruff, format y mypy limpios).
- Tarea 2: `bash .superpowers/minimax/req-datapy-chunk/humo.sh` da `1 failed, 5 deselected` (exit 1), no el
  `1 passed, 5 deselected` que exige el plan. Registrado en `verificacion.txt` (tarea=2).
- Verificación `final`: **no se corrió**, porque incluye el mismo `humo.sh` y quedaría en rojo.
- El contenedor `req-datapy-chunk-humo` no quedó vivo tras la corrida.

## Qué se observó

El servicio real respondió 200 a todos los trozos (ninguno superó el tope) y el troceo funcionó. De las cuatro
aserciones del test de humo:

1. El RUT no aparece en la salida: **pasa**.
2. El nombre no aparece en la salida: **pasa**.
3. `entidades["RUT"]` coincide con las apariciones del RUT en la entrada (6): **pasa**.
4. La cuenta del prefijo de 60 caracteres de la oración de relleno se conserva: **falla, 0 contra 30**.

Causa de la 4: el servicio real clasifica como `DIRECCION` una palabra de la oración de relleno (el punto cardinal
que sigue a «sector») y la reemplaza por un marcador `<DIRECCION_n>`. Esa palabra cae dentro de los primeros 60
caracteres del relleno, así que el prefijo nunca reaparece literal en la salida. Entidades devueltas en total:
`DIRECCION: 7, PERSONA: 6, RUT: 6`.

No es un fallo del cliente ni del troceo: es una premisa del test (que el relleno no contiene nada que el servicio
considere PII) que el servicio real no cumple. El `servicio_falso` de los tests unitarios solo reemplaza RUT y nombre,
por eso ahí no se ve.

## Por qué me detengo

El plan prohíbe cambiar el test si el servicio real responde distinto, y cambiar el servicio está fuera de alcance.
No hay forma de dejar el humo en verde sin tocar una de las dos cosas.

## Opciones para el re-plan (decide el arquitecto)

- Cambiar el relleno del test por una oración sin términos que el servicio etiquete (habría que comprobarla contra
  el servicio real antes de sellar), o
- acortar el prefijo comparado para que termine antes de la palabra etiquetada, o
- reemplazar la aserción 4 por una que no dependa del texto literal del relleno.

## Observación aparte (no bloquea, pero conviene mirarla)

Los 30 rellenos reparten 7 entidades `DIRECCION`, una por trozo: el servicio numera los marcadores **por pedido**.
Al concatenar trozos, `<TIPO_1>` de un trozo y `<TIPO_1>` de otro pueden referirse a entidades distintas (en este
texto coinciden porque la PII se repite). Si algo aguas abajo usa el número del marcador para distinguir personas,
el troceo lo vuelve ambiguo. El plan no lo cubre.
