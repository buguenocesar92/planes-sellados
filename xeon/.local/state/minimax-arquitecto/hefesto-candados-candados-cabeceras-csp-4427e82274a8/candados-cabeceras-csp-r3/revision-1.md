1. `src/Candados/CabecerasDeSeguridad.php:310`: la expresión acepta valores HSTS malformados como `not-max-age=31536000`, `max-age=31536000x` o comillas desbalanceadas. Debe reconocer solo una directiva `max-age` independiente, con valor numérico y comillas opcionales correctamente balanceadas; añadir una prueba regresiva.

2. `src/Candados/CabecerasDeSeguridad.php:347`: las excepciones se comparan respetando mayúsculas, aunque el plan exige comparar palabras clave CSP sin distinguirlas. Una excepción para `'unsafe-eval'` no acepta `'UNSAFE-EVAL'`. Normalizar/comparar las palabras clave sin distinguir mayúsculas y conservar el token original solo para el mensaje; añadir prueba.

VEREDICTO: CAMBIOS
1. `src/Candados/CabecerasDeSeguridad.php:310`: la expresión acepta valores HSTS malformados como `not-max-age=31536000`, `max-age=31536000x` o comillas desbalanceadas. Debe reconocer solo una directiva `max-age` independiente, con valor numérico y comillas opcionales correctamente balanceadas; añadir una prueba regresiva.

2. `src/Candados/CabecerasDeSeguridad.php:347`: las excepciones se comparan respetando mayúsculas, aunque el plan exige comparar palabras clave CSP sin distinguirlas. Una excepción para `'unsafe-eval'` no acepta `'UNSAFE-EVAL'`. Normalizar/comparar las palabras clave sin distinguir mayúsculas y conservar el token original solo para el mensaje; añadir prueba.

VEREDICTO: CAMBIOS
