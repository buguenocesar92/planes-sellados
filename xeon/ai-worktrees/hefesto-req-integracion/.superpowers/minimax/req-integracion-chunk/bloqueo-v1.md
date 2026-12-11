# Bloqueo en `req-integracion-chunk`, tarea 1

**Dos tests de aceptación de la tarea 1 no pueden pasar con el cambio que el plan autoriza.** Chocan con el
control `pii_residual` del propio adaptador, que el plan manda no tocar («Lo demás no cambia»).

## Qué pasa

`AnonimizadorHttp::anonimizar()` (`presets/modulos/requerimientos/src/Anonimizacion/AnonimizadorHttp.php:70-74`)
revisa el texto reensamblado y lanza `AnonimizacionFallida('pii_residual')` si queda un RUT, un correo o un teléfono.

En `tests/Generador/Modulos/Requerimientos/AnonimizadorTrozosTest.php` hay dos tests cuyo servicio falso
**devuelve el texto sin cambios**, y cuyo texto de entrada lleva el RUT `12.345.678-5`:

| Test | Línea del archivo | Resultado |
|---|---|---|
| `reensambla fiel: con un servicio que no cambia nada…` | 69 (`anonimizar($this->texto)`) | `pii_residual` |
| `solo corta en salto de línea o en ". ", "? ", "! "…` | 102 (`anonimizar("El RUT 12.345.678-5 vale…")`) | `pii_residual` |

La excepción sale antes de llegar a cualquier `expect`, así que el separador no influye en ellos.

## Evidencia

- Rojo registrado con `verificar.sh` (tarea 1, `--rojo`, exit del comando ≠ 0): 3 fallan, 2 pasan. Está en
  `verificacion.txt`.
- Experimento, fuera de `verificacion.txt` y ya revertido: con el separador del plan
  (`'/(?<=[.!?] )|(?<=\n)/u'`) el resultado es **2 fallan, 3 pasan**. El test del tabulador pasa a verde; los dos
  de la tabla siguen en `pii_residual`.
- Cálculo a mano del test «solo corta…» con tope 45: los trozos que produciría el separador nuevo son exactamente
  los dos que el test espera (44 y 29 caracteres). El único obstáculo es el control de residuo.

## Por qué no improvisé

Las dos salidas posibles están fuera de lo que el plan permite:

1. **Quitar o relajar `pii_residual`.** Es la última barrera de fallo cerrado antes de subir texto a GitHub, y la
   cubren `AnonimizadorHttpTest.php:79-81` y el README del módulo (`README.md:120`). No es un cambio mínimo ni lo
   pide el plan.
2. **Cambiar los tests de aceptación** (por ejemplo, un texto sin RUT/correo/teléfono para los dos casos de eco, o
   un falso que sí reemplace el RUT). El plan prohíbe tocarlos.

## Estado en que queda el repo

- `tests/Generador/Modulos/Requerimientos/AnonimizadorTrozosTest.php`: creado, copia literal del plan, **sin commit**.
- `AnonimizadorHttp.php`: sin cambios (el experimento se revirtió con `git checkout --`).
- Ningún commit nuevo. Tarea 2 no iniciada: su suite completa exige 0 fallos y depende de la tarea 1.
- Contenedores `req-integracion-mariadb-test` y `req-integracion-pgsql-test` siguen levantados (los arranca `pest.sh`).

## Sugerencia para el re-plan (decisión del arquitecto)

Mantener `pii_residual` y cambiar solo los dos tests de eco: en «reensambla fiel», construir el texto sin el RUT
(el nombre no dispara el control) o usar un falso que sustituya el RUT por un marcador del mismo largo no es
«byte a byte»; lo más simple es un texto de relleno sin RUT. En «solo corta…», reemplazar `12.345.678-5` por algo
con puntos que no sea RUT (p. ej. `v1.2.3` o `3.141.592`) conserva lo que el test quiere probar: que no se corta
dentro de una cifra con puntos.
