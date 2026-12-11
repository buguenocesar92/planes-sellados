# Rescate de Hefesto: cuatro fallos de seguridad en el respaldo y la restauracion (9-dic-2026)

Carril: MiniMax (constructor). Sin push, sin PR, sin merge, sin despliegue: solo commit local.

## Donde estaba el codigo

El patron vulnerable (`data.tar.gz` + `SHA256SUMS` + `manifest.json` con `env_included`)
aparece en **cinco kits** de `~/Dev/personal/mvp/`. Todos tenían el mismo script con el
nombre del kit cambiado, asi que el arreglo se aplico a los cinco:

| Repo | Rama del commit | Commit |
|---|---|---|
| `hefesto-soporte-supabase-odoo` | `feature/minimax-transformacion-grupo-b-soporte-20261208` | `ece4339` |
| `hefesto-arriendos-supabase-odoo` | `feature/minimax-transformacion-grupo-b-arriendos-20261207` | `d7ad034` |
| `hefesto-cotizaciones-supabase-odoo` | `feature/minimax-transformacion-grupo-b-cotizaciones-20261209` | `1ba98c2` |
| `hefesto-reservas-supabase-odoo` | `feature/minimax-transformacion-grupo-b-reservas-20261208` | `1adf009` |
| `hefesto-taller-v2.1-supabase-odoo` | `plan/w3-kits-odoo-a-hefesto-taller-v2.1-supabase-odoo` | `f177af8` |

`hefesto-soporte-supabase-odoo` es el canonico: es el unico con bloque `respaldo:` en
`catalogo.yaml` y el unico con los tests al dia (los otros cuatro tenian una version
anterior de la suite, sin el caso de rutas prohibidas ni el de la familia `.env*`).

**No tocados por ser otro patron:** `hefesto-respaldo-kopia` (Kopia, sin `data.tar.gz`),
`hefesto-documentos-nextcloud-supabase` (respaldo con Docker, `env.age`), `hefesto-apps-internas-appsmith`
(volumen Docker; ya extraia con `--no-same-owner --no-same-permissions`),
`hefesto-bundle/scripts/reubicar` y los `restaurar.sh` de `ordenia*` (sin `data.tar.gz`).

## Los cuatro hallazgos

### 1. TOCTOU (MEDIO) — se verificaba un fichero y se extraia otro

Antes: `sha256sum -c SHA256SUMS` -> listado -> `tar -xzf "${respaldo}/data.tar.gz"`, tres
lecturas de la misma ruta en tres momentos distintos.

Ahora (`scripts/restaurar.sh`): el payload se copia a un temporal privado `0700`
(`mktemp -d`, linea 166-170), **todas** las guardas se aplican sobre esa copia (linea
172-191) y el digest de la copia se recalcula **inmediatamente antes de extraer**
(linea 199-203). La ruta verificada y la ruta extraida son la misma. Si el fichero
cambia en la ventana, la copia no cuadra con el manifiesto y se rechaza
(`resultado=rechazado-checksum`).

### 2. Extraccion insegura (MEDIO) — propietario, permisos y bits setuid

Antes: `tar -xzf ... -C "${destino}"` (como root, restaura el setuid y el dueno del tar).

Ahora (`scripts/restaurar.sh`): `--no-same-owner --no-same-permissions --no-overwrite-dir`
(linea 218-219), mas un `find ... -perm -4000 -o -perm -2000 -exec chmod u-s,g-s` que
limpia setuid/setgid aunque el tar los traiga (linea 222). El dueno previsto se reaplica
**explicitamente despues** de extraer con `--propietario USUARIO[:GRUPO]` (linea 205-213
valida que el cambio sea posible **antes** de extraer, para no dejar el destino a medias;
linea 224-230 hace el `chown -R`). Sin `--propietario` y corriendo como root, avisa por stderr.

### 3. Guarda asimetrica (MEDIO) — la exclusion y su verificacion no cubrian lo mismo

Antes: `tar --exclude='.env' --exclude='.env.*'` excluido, pero la verificacion solo
miraba un nombre literal (`(^|/)\.env$`): `.env.production`, `.envrc`, `secrets.yml`,
`*.pem`, `*.key`, `credentials.json` se colaban. Y `env_included: false` se escribia
**antes** de comprobar nada.

Ahora:
- La lista de exclusion (`scripts/respaldar.sh` linea 52-110, funcion `listar_datos`) cubre
  la familia `.env` entera, `*.secret*`, `*secreto*`, `*credencial*`, `*credential*`,
  `*.pem`, `*.key`, `*.p12/.pfx/.jks`, `credentials*.json`.
- La verificacion (`escanear_secretos`, `respaldar.sh` linea 112-190 y `restaurar.sh`
  linea 36-113) **mira el contenido**, no solo el nombre: ademas del nombre de cada
  fichero regular, barre el flujo descomprimido buscando asignaciones
  `PASSWORD|SECRET|TOKEN|KEY|CREDENTIAL =` al principio de linea.
- `env_included: false` se escribe **solo** si la comprobacion se ejecuto y paso: el
  manifiesto se escribe al final (`respaldar.sh` linea 260), despues de las comprobaciones.
  En modo `rapido` vale `null` (no se afirma nada).

**Trampa encontrada por el camino (importante):** la lista de exclusion que proponia el
hallazgo, tal cual con `tar --exclude`, es perigosa. Las exclusiones de tar casan con
**cualquier parte del camino**, asi que `--exclude='*secret*'` se lleva el directorio
entero: un `datos/secretos/` con sus ficheros salia del respaldo **en silencio** y el kit
quedaba sin datos (verificado: el tar salia con 0 ficheros). Por eso la lista se arma con
`find` y se le pasa a `tar --no-recursion -T` (`respaldar.sh` linea 226-227): solo se quitan
**ficheros**, los directorios siempre viajan, y lo excluido queda escrito en el log de
auditoria (`backup-excluye ... nombre=...`, linea 285).

### 4. Integridad no autentica (MEDIO) — hash auto-referencial

Antes: el digest esperado estaba dentro del mismo respaldo (`manifest.json` y `SHA256SUMS`),
asi que quien puede escribir el backup cambia a la vez el payload y su hash. Eso detecta
corrupcion, no manipulacion.

Ahora:
- `scripts/respaldar.sh` escribe el digest del payload en el log de auditoria, que vive
  **fuera** del repositorio (linea 280-283): es la copia de confianza.
- `scripts/restaurar.sh` acepta `--sha256-esperado HEX` (linea 103, validado en 117-121) y
  lo compara con el manifiesto **antes** de tocar nada (linea 144-151). Si no coincide:
  `resultado=rechazado-digest-externo`. Sin ese argumento, el aviso dice en stderr que el
  checksum **solo detecta corrupcion, no manipulacion** (linea 152-154) y la auditoria
  registra `digest_externo=no`.
- `catalogo.yaml` (kit soporte) reescribe el bloque `respaldo`: `integridad` dice que el
  checksum de dentro solo detecta corrupcion, `extraccion` documenta la copia privada y las
  negativas de restaurar, `credenciales` documenta la exclusion y la verificacion por
  contenido. La suite de catalogo (16 casos) sigue verde y el YAML es valido.

## Ficheros tocados (5 repos)

- `scripts/respaldar.sh` — exclusion por lista de ficheros, escaner de secretos, manifiesto
  al final, digest en la auditoria, exclusiones anotadas.
- `scripts/restaurar.sh` — digest de fuera de banda, copia privada 0700, guardas sobre la
  copia, recalculo del digest antes de extraer, extraccion sin confiar en el tar,
  `--propietario`.
- `tests/backup_restore.bats` — 7 -> 17 casos.
- `tests/respaldo.test.mjs` — 5 -> 7 tests; la asercion estatica del patron `.env` se
  sustituyo por las reglas de exclusion y por la comprobacion en la restauracion.
- `catalogo.yaml` — solo en el kit soporte (los otros cuatro no tienen bloque `respaldo`).

No se toco `tls_destino.sh`, `verificar_base_de_datos.sh`, `coolify-check.sh`,
`estado-coolify.sh` ni `respaldo_contrato.py` (los editan otros carriles).

## Casos de test y resultado

Suite: `bats tests/backup_restore.bats` (kit soporte; identica en los otros cuatro).

| # | Caso | Resultado |
|---|---|---|
| 1-7 | los siete casos previos (ficheros del kit, manifiesto, `.env` fuera, restauracion ok, manifiesto invalido, destino ocupado, rutas prohibidas) | ok |
| 8 | el payload que cambia entre la verificacion y la extraccion se rechaza | ok |
| 9 | un fichero con bit setuid no sale setuid ni con propietario ajeno | ok |
| 10 | un tar con un fichero de credenciales se rechaza | ok |
| 11 | un tar con una asignacion de secreto dentro se rechaza | ok |
| 12 | el respaldo con credenciales dentro no escribe manifiesto | ok |
| 13 | el digest de fuera de banda manda: un payload manipulado se rechaza | ok |
| 14 | con el digest de fuera de banda correcto el respaldo se restaura | ok |
| 15 | sin digest de fuera de banda el aviso dice que solo se detecta corrupcion | ok |
| 16 | un directorio con nombre de credenciales no se pierde: sus ficheros si viajan | ok |
| 17 | lo que se excluye por nombre de credencial queda escrito en la auditoria | ok |

El caso 8 usa un stub de `tar` en `PATH` que sustituye el fichero que se va a leer por
otro payload: simula a quien tiene permiso de escritura en el fichero recien verificado.
El caso 9 ademas registra los argumentos con los que se llama al tar de verdad, para
comprobar que llegan las tres negativas.

**ROJO comprobado** (revirtiendo solo los dos scripts, con los tests nuevos puestos):
`bats` -> rc=1, 9 de 17 en rojo; `node --test tests/respaldo.test.mjs` -> rc=1, 3 de 7 en
rojo. Los fallos eran por la razon correcta: "el script.restore el payload que cambio bajo
sus pies", "se.restore un tar con credenciales", "el respaldo acepto un fichero con
credenciales", "el tar recibio el payload manipulado".

**Verde** con los scripts nuevos: `bats` rc=0 (17/17) y `node --test` rc=0 (7/7) en los
cinco kits. Suite completa del kit soporte: `node --test "tests/**/*.test.mjs"` -> 108/108.
`shellcheck -S warning scripts/*.sh` -> rc=0 en los cinco.

## Escáneres (los cinco repos)

- `red-team-fuzzer .` -> 0 ALTO, 0 MEDIO, rc=0.
- `universal-pattern-detector --with-semgrep .` -> 0 ALTO, 0 MEDIO. Un BAJO en
  `hefesto-soporte/app/page.tsx:10` ("Metodo Extenso"), fichero de otro carril, ajeno a este
  cambio. `hefesto-cotizaciones` tiene 1 BAJO similar. rc=0 en todos.
- `gitleaks detect --source . --log-opts="--all" --redact --no-banner --exit-code 1` ->
  "no leaks found", rc=0 en los cinco.

## Pendiente

1. **Firma asimetrica del manifiesto**: no implementada (era opcional en el encargo).
   Sin ella, el digest de fuera de banda depende de que el operador lo conserve y lo pase
   bien; una firma con clave publica fuera del directorio del respaldo daria una garantia
   mas fuerte. Es lo que haria falta para que "el respaldo es autentico" no dependa de la
   disciplina del operador.
2. **Los otros cuatro `catalogo.yaml` no tienen bloque `respaldo`**: no se toco porque su
   `tests/catalogo.test.mjs` es anterior y no lo exige. Conviene copiar el bloque del kit
   soporte cuando se sincronicen los catalogos.
3. **`hefesto-apps-internas-appsmith/scripts/restaurar.sh`** verifica y extrae en dos
   momentos distintos (mismo patron TOCTOU) aunque ya usa `--no-same-owner
   --no-same-permissions`. Es otra familia de script (volumen Docker) y queda fuera del
   alcance de este encargo.
4. **La restauracion exige credenciales en claro en el `manifest.json`**: el manifiesto no
   lleva firma, asi que un atacante con escritura en el directorio del respaldo puede
   cambiarlo. Cubierto por el digest de fuera de banda (pendiente 1).
5. **No se ejecuto nada contra datos reales**: todos los casos usan `mktemp -d`. La
   restauracion en produccion sigue sin probarse con un kit real; el camino bueno (casos
   1, 4, 14) esta probado con datos sinteticos.
6. **Sin push, PR ni merge**: los cinco commits son locales, en las ramas que ya estaban.
   Cada kit tiene cambios de otros carriles en el working tree, intactos.
