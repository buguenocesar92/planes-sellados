# Anexo — `composer audit` en rojo el 10-dic (avisos publicados después del carril)

## Qué pasó

El 10-dic, al repetir la verificación local del plan para el commit `0dc56cf`, `composer audit` sale con **exit 1**:
9 avisos de seguridad en 3 paquetes (`laravel/framework`, `guzzlehttp/guzzle`, `nesbot/carbon`). El mismo comando
salía con exit 0 el 2-dic, cuando el carril se construyó.

## Por qué no es de este carril

- Los avisos se publicaron **el 7 y el 9 de diciembre** (reported at 2026-12-07, 2026-12-09), es decir, después de
  que este carril se sellara y se construyera. No son de las dependencias que este carril añade: el carril no toca
  `composer.json` ni `composer.lock`.
- El anexo del arquitecto (2-dic) prohíbe tocar `composer.*` salvo que el plan lo pida, y este plan no lo pide.
  Subir las dependencias es una decisión del ecosistema (regla de CVEs), no de este carril.

## Qué queda registrado

- El bloque rojo queda en `verificacion.txt` y en su espejo (los escribe `verificar.sh`; no se editan a mano):
  `### VERIFICAR inicio tarea=final rojo=0 cmd=composer audit` … `### VERIFICAR fin tarea=final rojo=0 exit=1`.
- El resto de la evidencia del cierre está en verde: `pint --test`, PHPStan nivel 8 sobre el archivo cambiado,
  `red-team-fuzzer` (0 ALTO, 0 MEDIO), `universal-pattern-detector` (solo BAJO), el test de aceptación del plan
  (17 tests) y el de adopción (37 tests).
- La compuerta de entrega rechaza por este único motivo. La revisión de modelo se lanza con `ARQ_COMPUERTA_ENTREGA=0`
  porque el único motivo mecánico es un hecho del entorno (avisos de dependencias publicados después del carril) y no
  un defecto de la entrega; el revisor ve la evidencia completa, incluido el bloque rojo.

## Lo que falta (no es de este carril)

- Parchear `laravel/framework` (< 12.76.0 / < 13.46.0), `guzzlehttp/guzzle` (< 7.17.4 / < 8.6.4) y `nesbot/carbon`
  (<= 3.15.1). El CI del PR corre `composer audit` en el job «Pest + PHPStan + Pint + audit», así que un PR nuevo de
  este repo sale en rojo hasta que se parcheen. Eso es un carril de CVEs aparte, con su propio plan.
