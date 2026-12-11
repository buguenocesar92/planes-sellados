# Bloqueo en `req-integracion-chunk` (plan v2), tarea 2

**El test de humo `AnonimizadorHumoTrozosTest.php` no puede pasar contra el servicio real.** Su última afirmación
supone que el relleno sale intacto, y el servicio real lo modifica. El plan manda no cambiar el test
(«el test no se cambia: se escribe `bloqueo.md`»), así que me detuve.

## Qué pasa

- Comando: `bash .superpowers/minimax/req-integracion-chunk/humo.sh` → `Tests: 1 failed (4 assertions)`, exit 1.
  Queda registrado en `verificacion.txt` (`tarea=2 rojo=0 exit=1`).
- Afirmación que falla (`AnonimizadorHumoTrozosTest.php:33-34`): cuenta en la salida la frase de relleno que termina
  en «…del sector norte» y espera las mismas 30 apariciones que en la entrada. Obtiene **0**.
- Las tres afirmaciones anteriores **sí pasan**: la salida no trae el RUT ni el nombre crudos y la cantidad de
  marcadores `<RUT_n>` coincide con la de RUT de la entrada. El troceo y el reemplazo de PII funcionan.

## Causa (observada contra el servicio real, con token efímero ya destruido)

El servicio clasifica la palabra «norte» de la oración de relleno como entidad `DIRECCION` y la reemplaza por
`<DIRECCION_1>`. La respuesta declara `entidades: {"DIRECCION": 1}` para un pedido que solo lleva relleno. Ocurre
en todas las apariciones (1 oración sola, 5 oraciones juntas, y mezclada con la oración de PII), de modo que la
frase que el test busca nunca aparece completa en la salida. El resto de cada oración de relleno sale sin cambios.

No es un fallo del adaptador ni del troceo: es el comportamiento del servicio, que el plan pone fuera de alcance.

## Por qué no improvisé

1. Cambiar el test de humo (por ejemplo, contar la frase hasta «…en la feria del sector», o un relleno sin puntos
   cardinales) está prohibido por el plan.
2. Cambiar el servicio `hefesto-anonimizador` está fuera de alcance.

## Estado en que queda el repo

- **Tarea 1: hecha y commiteada** (`817a01c`). Rojo previo registrado (falla solo el test del tabulador, como
  anticipa el plan); después suite del módulo 157 pasan / 3 saltados, PHPStan `[OK] No errors`, Pint `passed`.
  `AnonimizadorTrozosTest.php` es idéntico al bloque de la v2 del plan (comprobado con `diff`).
- **Tarea 2: sin commit.** Los dos archivos están creados como copia literal del plan y sin rastrear:
  - `tests/Generador/Modulos/Requerimientos/PuenteEspecificacionLargaTest.php` → pasa (1 test, 21 afirmaciones).
    Pasó a la primera, sin fase roja: no exige código nuevo, es cobertura sobre lo que hizo la tarea 1.
  - `tests/Generador/Modulos/Requerimientos/AnonimizadorHumoTrozosTest.php` → falla contra el servicio real; se
    salta sin las variables de humo.
  - Suite del módulo con ambos: 158 pasan / 4 saltados (registrado, `tarea=2 exit=0`).
  - PHPStan `[OK] No errors` y Pint `passed` con los dos archivos presentes (corridos a mano, sin `verificar.sh`).
- Verificación `final`: **no iniciada** (ni `red-team-fuzzer` ni `universal-pattern-detector`).
- Al terminar `humo.sh` no quedó el contenedor `req-integracion-chunk-humo` ni `humo.env`. El contenedor de
  diagnóstico que levanté (`req-integracion-chunk-diag`, puerto 18090) también está detenido y su token borrado.
- Siguen levantados `req-integracion-mariadb-test` y `req-integracion-pgsql-test` (los detiene el paso `final`).

## Sugerencia para el re-plan (decisión del arquitecto)

Mantener el relleno y medir la fidelidad con un fragmento que el servicio no toca, por ejemplo contar
«Se revisa el conteo de puestos en la feria del sector» (sin la última palabra); o cambiar el relleno del test de
humo por una oración sin referencias geográficas y comprobar antes contra el servicio que sale intacta. Aparte del
test: que un punto cardinal suelto se marque como `DIRECCION` es un falso positivo del servicio que conviene anotar
para su propio plan, porque degrada el texto que llega a GitHub.
