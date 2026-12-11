# Anexo · desviaciones del plan sellado (carril boletines-cierre-contrato-7dic)

Este anexo no cambia el plan sellado: deja escrito lo que el plan pide de
forma contradictoria y como se resolvio, y lo que queda fuera de este carril
porque pertenece a otro.

## 1. El componente de Supabase no tiene imagen (el plan es contradictorio)

El plan pide, a la vez:

- un `catalogo.yaml` cuyo componente de Supabase declare solo `nombre` y
  `licencia` (sin `imagen`: Supabase es un PostgreSQL gestionado y no hay
  imagen que versionar);
- un validador que exija `nombre` **e** `imagen` en todo componente.

Las dos cosas no pueden cumplirse a la vez: con el contenido exacto del plan
el validador devuelve `software.componentes[1].imagen vacio` y sale con 1, y
el criterio de aceptacion de la Tarea 1 (`catalogo.yaml: OK`, exit 0) no se
puede alcanzar.

**Resolucion:** el `catalogo.yaml` queda con el contenido exacto del plan (sin
ningun campo inventado) y el validador exime de `imagen` solo al componente
cuyo `licencia.spdx` es `NOASSERTION`, que es como se declara un servicio
gestionado de un tercero. La regla esta escrita en el docstring de
`scripts/validar_catalogo.py` y la fija `tests/criterios_cierre.bats`.

## 2. Numero de casos de la suite: el plan pide 48 y su desglose da 40

El plan fija `bats tests/` en `1..48`, pero su propio desglose ("24 previos +
4 catalogo + 4 ensayo + 3 restore + 2 datos + 3 readme") llega a 40. Los ocho
que faltan son los criterios de aceptacion que el plan lista en sus tareas y
que solo se comprobaban con greps sueltos en la verificacion. Ahora son
pruebas en `tests/criterios_cierre.bats` (ocho casos: las rutas y claves del
catalogo, el workflow de la CI valido, el catalogo sin claves fuera del
esquema, el trap del ensayo que no cambia el codigo de salida, la suite con el
stub de Docker, el log de restauracion que dice el doc es el que escribe el
codigo, el README que dice que el kit no esta desplegado y por que, y el
restore sin `--confirmar`).

## 3. Fuera de este carril: el destino TLS y `DB_SSL_PARAMS`

`compose.yaml` (codigo de la base, `5252ed6`) deja que `DB_SSL_PARAMS` se
anada a `LISTMONK_db__params`, de modo que un `host`, `hostaddr`, `port`,
`sslmode` o `sslrootcert` pueden cambiar despues de que el preflight haya
validado el destino. El plan declara `compose.yaml`, `deploy/` y `ops/` fuera
de alcance, asi que aqui no se toca.

El hueco ya esta corregido en el carril canonico del guard de destino TLS
(`feature/minimax-guard-tls-canonico`): su `compose.yaml:30` fija
`sslrootcert=/run/supabase/ca.crt` sin variables de override y el guard valida
el destino en runtime. Ese carril, con su rama, es el que trae la correccion.

## 4. El destino de la restauracion: vacio, no linea base

El ensayo de este carril restaura sobre un destino vacio, que es el contrato
de `scripts/restore.py` en la base (`public` sin tablas y volumen `uploads`
vacio). La variante que valida el destino contra la linea base que deja el
instalador de la imagen (Docker repuebla el volumen) pertenece al carril del
guard de destino TLS, que tiene su propia rama; aqui no cabe porque el plan
declara `scripts/restore.py` fuera de alcance.
