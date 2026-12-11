# Rescate de Hefesto: dos fail-open en el respaldo y la restauracion (hefesto-cotizaciones-supabase-odoo)

Carril: MiniMax (constructor). Sin push, sin PR, sin merge, sin despliegue: solo commit local.

## Donde esta el commit

| | |
|---|---|
| Repo | `hefesto-cotizaciones-supabase-odoo` |
| Ruta | `/home/cesar/Dev/personal/mvp/hefesto-cotizaciones-supabase-odoo` |
| Rama | `feature/minimax-transformacion-grupo-b-cotizaciones-20261209` |
| Commit | `aa7ac2e` |

## Hallazgo 1 (MEDIO) - el barrido de contenido se desactiva y falla abierto

El escaner de secretos vivia duplicado dentro de los scripts y se apagaba solo:

- un fichero de mas de 1 MiB no se escaneaba (limite `MAX_BYTES_CONTENIDO`),
- un fichero con un byte NUL se daba por binario y se saltaba entero,
- el patron solo aceptaba el nombre de variable con separador delante, asi que
  `clientSecret=`, `accessToken=`, `apiKey=` y `dbPassword=` no casaban.

Ahora el barrido vive en **un modulo comun**, `scripts/reglas_credenciales.py`
(lineas 244), que es **byte a byte el mismo en los seis kits**:

- recorre el fichero **entero**, en bloques de 1 MiB, sin saltarse por tamano
  (el limite de 4 GiB, si se supera, es un **error**, no "sin secreto");
- busca el patron **en crudo, sobre los bytes**: un byte NUL ya no desactiva
  el barrido (los bytes de un secreto en ASCII se ven igual en un binario) y
  el NUL hace de separador de linea, como en una base de datos embebida;
- reconoce las tres formas reales: con separador (`PASSWORD=`,
  `AWS_SECRET_ACCESS_KEY=`), en camelCase (`clientSecret=`, `apiKey=`) y
  pegadas en minusculas (`clientsecret=`);
- **falla cerrado**: si un fichero no se puede inspeccionar entero, el
  escaner devuelve 2 y la puerta rechaza (un fichero que no se pudo mirar NO
  es "sin secreto").

La exclusion del respaldo y la verificacion de la restauracion usan **las
mismas reglas** (el modo `filtra-arbol` y el modo `escanea` del mismo
modulo), asi que las dos caras de la guarda cubren lo mismo por construccion.

## Hallazgo 2 (MEDIO) - el digest de fuera de banda era opcional

Sin `--sha256-esperado` la restauracion **avisaba y restauraba igual**: la
autenticidad no estaba establecida y aun asi se restauraba. Un aviso no es
una puerta.

Ahora la autenticidad es **obligatoria** y se establece por una de dos vias
independientes (`scripts/restaurar.sh`, bloque comun lineas 93):

1. el **digest de fuera de banda** (`--sha256-esperado`, 64 hex), que se
   compara con el sha256 de la **copia privada** del payload (y con el
   manifiesto), o
2. la **firma Ed25519 del manifiesto**, verificada con la clave publica
   **fijada** en el kit (`certs/respaldo-firma.pub`): si hay fichero de firma
   y **no valida**, no se restaura (`rechazado-firma`).

Sin ninguna de las dos: `rechazado-sin-digest-externo` y no se restaura.
**No existe ninguna bandera para saltarselo**: `--permitir-sin-digest-externo`
es un argumento desconocido y el script sale con codigo 2.

El camino de emergencia es **otro script**, `scripts/restaurar-emergencia.sh`
(lineas ?), con otra interfaz: exige el digest confirmado
por fuera de banda, `--autoriza`, `--motivo` y `--confirmar RESTAURAR`, y
deja todo escrito en la auditoria. Es un acto administrativo, no una puerta
con trampilla.

### Lo que NO existe (comprobado antes de codear)

El encargo daba por hecho que los kits ya tenian `scripts/respaldo_firma.py`
y `certs/respaldo-firma.pub` con la clave publica fijada. **No existian** en
ninguno de los seis repos (tampoco en `hefesto-respaldo-kopia` ni en
`hefesto-monitor-uptime-kuma`, ni en `origin/develop` de Appsmith), y el
contrato canonico `docs/CONTRATO-RESPALDO.md` no define ninguna firma ni el
"codigo 6". La cadena de firma se ha construido aqui:

- `scripts/respaldo_firma.py` (nuevo, comun): firmar, verificar y generar
  claves Ed25519 con `openssl pkeyutl -rawin`, sin dependencias de Python.
- `certs/respaldo-firma.pub` (nuevo, comun): la clave publica fijada.
- La clave **privada** NO esta en ningun repositorio: vive en
  `~/.claves/hefesto-respaldo-firma.key` (0600) y la genera el operador con
  `respaldo_firma.py generar-clave`. **La que esta fijada ahora es una clave
  de desarrollo: hay que rotarla antes de produccion.**

## Ficheros tocados

| Fichero | Que cambia |
|---|---|
| `scripts/reglas_credenciales.py` | nuevo: reglas unicas y barrido que no se desactiva ni por tamano ni por NUL, con camelCase y fallo cerrado |
| `scripts/lib-comun.sh` | nuevo: nucleo comun (salida, auditoria, reglas, digest, firma, extraccion segura) |
| `scripts/respaldo_firma.py` | nuevo: firma Ed25519 del manifiesto (openssl, sin dependencias) |
| `scripts/restaurar-emergencia.sh` | nuevo: camino de emergencia, con acto administrativo y auditoria propia |
| `certs/respaldo-firma.pub` | nuevo: clave publica fijada del kit |
| `scripts/restaurar.sh` | autenticidad obligatoria (digest externo o firma), sin override, comparacion directa con la copia privada |
| `scripts/respaldar.sh` | firma el manifiesto cuando hay clave privada (`--clave-firma` / `$HEFESTO_FIRMA_CLAVE`); la lista de ficheros la da el modulo comun |
| `tests/backup_restore.bats` | 17 -> 27 casos |

No se toco `respaldo_contrato.py`, `respaldo_firma.py` del guard ni los
ficheros del guard.

## Casos de test y resultado

Suite: `bats tests/backup_restore.bats` (kits de Odoo) o
`bats tests/respaldo_volumen.bats` (Appsmith).

| # | Caso | Resultado |
|---|---|---|
| 1 | un secreto en un fichero de **mas de 1 MiB** | **rechazado** (`rechazado-secretos`) |
| 2 | un secreto en **camelCase** (`clientSecret=`) | **rechazado** (`rechazado-secretos`) |
| 3 | un secreto en un fichero **con NUL** | **rechazado** (`rechazado-secretos`) |
| 4 | `restore` **sin** digest externo **ni** firma valida | **rechazado** (`rechazado-sin-digest-externo`), no restaura |
| 5 | el camino bueno: `restore` **con** digest externo correcto | **restaura** (`digest_externo=si`) |
| 6 | `restore` con **firma Ed25519 valida** | **restaura** (`digest_externo=firma`) |
| 7 | `restore` con la **firma alterada** | **rechazado** |
| 8 | `restore` con una **firma de otra clave** | **rechazado** |
| 9 | `--permitir-sin-digest-externo` | **rechazado como argumento desconocido** (codigo 2) |
| 10 | la **emergencia** sin digest, sin autorizacion, sin motivo o sin confirmacion | **rechazada**, no restaura |
| 11 | la **emergencia** con el digest confirmado | **restaura** y deja `emergencia ... autoriza=...` en la auditoria |
| 12 | la **emergencia** con un digest que no cuadra | **rechazada** |

**ROJO comprobado** (revirtiendo solo los scripts, con los tests nuevos
puestos): `bats` -> rc=1, 6 de 27 en rojo (13, 14, 18, 22, 24, 26). Los fallos eran por el motivo correcto: el
secreto en NUL y en camelCase pasaban de largo, el restore sin digest
restauraba, la firma de otra clave no servia para nada y la emergencia no
existia.

**Verde** con los scripts nuevos: `bats` rc=0 (27/27).
`shellcheck -S warning -x scripts/*.sh` rc=0 y `python3 -m py_compile
scripts/*.py` rc=0.

## Escáneres

- `red-team-fuzzer .` -> 0 ALTO, 0 MEDIO, rc=0.
- `universal-pattern-detector --with-semgrep .` -> 0 ALTO, 0 MEDIO, 1 BAJO (app/page.tsx, fichero de otro carril, ajeno a este cambio).
- `gitleaks detect --source . --no-banner --redact --exit-code 1` ->
  "no leaks found", rc=0.

## Pendiente

1. **La clave publica fijada es de desarrollo.** Antes de produccion hay que
   generar el par real (`scripts/respaldo_firma.py generar-clave`), guardar la
   privada en el gestor de secretos del servidor (nunca en el repositorio) y
   sustituir `certs/respaldo-firma.pub` por la suya.
2. **El respaldo solo se firma si hay clave privada.** Sin `--clave-firma` (o
   `$HEFESTO_FIRMA_CLAVE`) el paquete sale sin firma y solo se restaura con
   `--sha256-esperado`: es lo correcto, pero conviene que el servicio de
   respaldo de produccion tenga la clave.
3. **El escaneo completo puede dar falsos positivos** en volumenes con
   bundles de JavaScript: el patron exige que la asignacion empiece al
   principio de una linea (o tras un NUL), asi que `const API_KEY = ...` no
   casa, pero un bundle en varias lineas podria. Si aparece, el error dice el
   fichero; se puede narrow con `--excepcion`.
4. **La semantica de las reglas cambio**: ahora se mira **cualquier parte del
   camino**, no solo el nombre del fichero. Un fichero dentro de un
   directorio `secretos/` ya no viaja (antes si). Es mas seguro, pero cambia
   lo que se guarda.
5. **No se ejecuto nada contra datos reales**: todos los casos usan
   `mktemp -d` y el doble de docker de `tests/doble-docker.sh`.
6. **Sin push, PR ni merge**: commit local, en la rama que ya estaba.
