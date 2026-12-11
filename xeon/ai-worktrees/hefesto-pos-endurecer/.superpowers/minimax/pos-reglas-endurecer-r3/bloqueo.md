Tarea 3 imposible: el test sellado construye `$estado['customers'][0]['limit'] = 50000.0`, pero `json_encode($estado, JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE)` lo serializa como `50000` y `json_decode(..., true)` entrega `int(50000)`. `CuadraturaDeOrigen` recibe exactamente el mismo valor que un límite entero válido y no puede distinguir ni rechazar solo el decimal esperado. El test no se puede modificar según el plan y el código no puede introducir esa distinción sin rechazar enteros válidos.

PARA
