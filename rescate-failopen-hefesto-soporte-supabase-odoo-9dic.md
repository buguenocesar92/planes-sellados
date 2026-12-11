# Rescate de Hefesto: dos fail-open en el respaldo y la restauracion (hefesto-soporte-supabase-odoo)

Carril: MiniMax (constructor). Sin push, sin PR, sin merge, sin despliegue: solo commit local.

## ESTE REPO SE SALTO

El encargo pedia trabajar en los seis kits y a la vez skipping los que tuvieran
**un marcador de sesion ajeno y vivo**. `hefesto-soporte-supabase-odoo` lo
tiene:

```
quien=cesar@xeon-x99
rama=feature/minimax-transformacion-grupo-b-soporte-20261208
desde=2026-12-08T23:38:42-03:00
pid=2614811
tarea=minimax: transformacion total a Hefesto del kit soporte (grupo B)
```

El checkout principal **no** esta limpio de ese carril (commits a las 17:03
y 17:29 del 9-dic, mientras este carril corria) y ademas hay trabajo sin
commitear de otros carriles. Tocarlo habria metido en el commit cambios ajenos
o collided con el carril del Grupo B. **Se salta y se anota**, como pedia el
encargo.

Dato menor: el `pid` del marcador ya no existe (el proceso termino), pero el
marcador sigue puesto y el checkout principal seguia recibiendo commits, asi
que la prudencia se mantiene.

**Que queda pendiente en este repo**: aplicar los ficheros de este carril (son
identicos byte a byte a los de los otros kits, con los sha de mas abajo) y sus
27 casos de `tests/backup_restore.bats`. El carril del Grupo B es quien puede
hacerlo sin colisionar.

## Los dos hallazgos que quedan abiertos en este repo

### 1. El barrido de contenido se desactiva y falla abierto

El escaner de secretos (`escanear_secretos`, python embebido dentro de
`scripts/restaurar.sh` y `scripts/respaldar.sh`) se apaga solo:

- un byte NUL en el fichero hacia que se decodificara `ignore` y la linea del
  secreto se pegara a la anterior, con lo que el patron ya no casaba;
- el patron solo aceptaba el nombre de variable con separador delante, asi que
  `clientSecret=`, `accessToken=`, `apiKey=` y `dbPassword=` no casaban;
- el modulo de appsmith (que en este repo no existe todavia) ademas se saltaba
  los ficheros de mas de 1 MiB.

### 2. El digest de fuera de banda es opcional

Sin `--sha256-esperado` la restauracion avisaba y **restauraba igual**: la
autenticidad no estaba establecida y aun asi se restauraba. Un aviso no es
una puerta.

La correccion aplicada en los otros cinco kits (ficheros byte a byte
identicos) es:

- `scripts/reglas_credenciales.py` (nuevo): las reglas en un solo sitio, el
  barrido recorre el fichero entero en bloques y busca el patron **en crudo,
  sobre los bytes** (el NUL ya no desactiva el barrido), reconoce los nombres
  en camelCase y **falla cerrado** si un fichero no se puede inspeccionar.
- `scripts/lib-comun.sh` (nuevo): el nucleo comun (salida, auditoria, reglas,
  digest, firma y extraccion segura), identico en los seis kits.
- `scripts/restaurar.sh`: la autenticidad pasa a ser **obligatoria**, por el
  digest de fuera de banda (comparado con el sha256 de la **copia privada**) o
  por la **firma Ed25519 del manifiesto** verificada con la clave publica
  fijada en `certs/respaldo-firma.pub`. Sin ninguna: no se restaura. No
  existe ninguna bandera para saltarselo.
- `scripts/respaldo_firma.py` (nuevo), `scripts/restaurar-emergencia.sh`
  (nuevo, el camino de emergencia con acto administrativo) y
  `certs/respaldo-firma.pub` (nuevo).
- `scripts/respaldar.sh`: firma el manifiesto cuando hay clave privada.
- `tests/backup_restore.bats`: 17 -> 27 casos.

## Los sha que hay que propagar (byte a byte)

```
dbcd6cc74b82f22dc119088d4fe054914ed2b51b7d7791cd003fc3ffb2666207  scripts/reglas_credenciales.py
85a4961467159dd8d4d4b6520096834366e5260ab367606e5816a858062b6f6b  scripts/lib-comun.sh
65376dcc455269144f5683d2d1b7bd1fdb4ce0f3f56b937bd7edffbf91e53424  scripts/respaldo_firma.py
364a1604d3f806f9838b505e7d9ce0c1d87b1dac0bbed882c67dde72bf1cbde8  scripts/restaurar-emergencia.sh
9c5b956145ce58fb15b21c2e44720d8ff5f8b4f01de8023e205059b609d3b209  certs/respaldo-firma.pub
011c3189c21d1d948c50812c4ec052dc82f4ffb1f9d21c1675d65a587f897e52  scripts/restaurar.sh (los cuatro kits de Odoo)
2147dc2e8d38bc2de5cf073e43c940c4f2723d62aea2e6ce06dacd506f12a005  bloque de autenticidad de scripts/restaurar.sh (los seis)
```

## Pendiente

1. **Aplicar este carril en el repo**, cuando el carril del Grupo B termine.
2. **Rotar la clave de firma**: la clave publica fijada ahora
   (`certs/respaldo-firma.pub`) es de DESARROLLO. La privada esta en
   `~/.claves/hefesto-respaldo-firma.key` (0600, fuera de todo repositorio) y
   hay que generar el par real antes de produccion.
3. Revisar la semantica de las reglas: ahora se mira cualquier parte del
   camino, no solo el nombre del fichero, asi que un fichero dentro de un
   directorio `secretos/` deja de viajar.
4. Sin push, PR ni merge en ningun repo de este carril.
