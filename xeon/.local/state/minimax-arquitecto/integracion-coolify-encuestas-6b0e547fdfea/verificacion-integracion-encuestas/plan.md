# Plan: cierre de los cinco puntos del Grupo A del kit `hefesto-encuestas-limesurvey-mariadb`

Repo: `/home/cesar/Dev/ai-worktrees/integracion-coolify-encuestas`
Rama: `feature/minimax-verificacion-integracion-encuestas` (base `origin/develop` 32094ed, que ya trae la
integracion del PR #9). El trabajo queda en commits locales; el push, el PR y el merge los hace el
coordinador.

## Diagnóstico (archivo:línea)

Lo que YA esta hecho y hay que conservar (no reescribir):

- Receta unica de despliegue: `deploy/compose.yaml` (copia byte a byte de `compose.yaml`, lo fija
  `tests/deploy.bats:44-53`), `deploy/.env.example` (solo nombres, `tests/deploy.bats:17-21`) y
  `deploy/README.md` (orden de instalacion).
- Contrato de respaldo: `scripts/backup.py`, `scripts/check_backup.py`, `scripts/restore.py` sobre el
  contrato comun `scripts/respaldo_contrato.py`; suite `tests/backup_restore.bats` con stub de Docker.
- Entrada de catalogo: `catalogo.yaml`, con bloque `despliegue` en `catalogo.yaml:45-55` y bloque
  `respaldo` en `catalogo.yaml:56-66`.
- La suite `bats tests/` esta verde (29 tests) y `gitleaks` no encuentra secretos (21 commits).

Lo que NO esta (los huecos que cierra este plan):

1. **El ensayo de restauracion no se ha ejecutado con el codigo actual.** El resultado que cita el
   catalogo (`catalogo.yaml:64`) es del 2026-12-06 y lo produjo otra sesion. Este plan lo ejecuta de
   verdad y deja la evidencia.
2. **El ensayo usa un `app` sustituto**: `tests/ensayo-restauracion.sh:65-66` sustituye el servicio
   `app` por `alpine:3.20`. El ciclo de la base y de los volumenes se prueba, pero la imagen real de
   LimeSurvey (fijada por digest en `Dockerfile:1`) nunca entra en el ensayo: sus rutas de volumen, sus
   binarios `tar`/`find` y su arranque quedan sin probar.
3. **El estado de despliegue es de hace dos dias**: `catalogo.yaml:51-54` dice "2026-12-06: proyecto
   hefesto en Coolify sin aplicaciones". En esta maquina no hay token de Coolify (no existe
   `~/.config/hefesto/coolify-token`, que es donde lo exige `hefesto-mvps-coolify/lib/coolify.sh:8`), y
   la API responde 401: hay que dejar el motivo real, no un dato arrastrado.
4. **El catalogo no esta atado a la evidencia**: nada impide que `catalogo.yaml` cite un resultado que
   el codigo ya no produce. Falta un test que lo ate.

## Patrones de diseño (Refactoring Guru)

No: la solución no amerita un patrón de diseño. Es la integración y la verificación de un kit que ya
existe. No hay jerarquía de clases, ni flujo de estados, ni frontera nueva: se ejecutan los scripts que ya
había (`backup.py`, `check_backup.py`, `restore.py`), se prueba el ciclo contra Docker de verdad, se atan
el catálogo y la evidencia con un test y se deja el estado de despliegue escrito con su motivo. Un arreglo
de causa (un ensayo que corre, un test que ata el catálogo) no es un patrón.

Razon: integracion-y-verificacion-de-un-kit-existente; no hay estructura nueva que un patron resuelva.

## Datos de cliente: no

Este repositorio no tiene datos de clientes: solo la receta de despliegue y los scripts del contrato de
respaldo. Los datos de LimeSurvey (encuestas y respuestas) son de runtime y no viven aqui. Los ensayos
trabajan con datos sinteticos y claves efimeras que se destruyen al salir.

## Docker permitido

Alcance EXACTO (nada fuera de esto):

- `docker compose` con el compose del kit: MariaDB `mariadb:11.4` y la imagen del kit
  `hefesto-encuestas:7.5.1-261007`, que se construye sobre `martialblog/limesurvey:7.5.1-261007-apache`
  fijada por digest (`Dockerfile:1`).
- Proyectos Docker **efimeros** con prefijo `ensayo-encuestas-`, red propia y volumenes propios
  (`ensayo-encuestas-*-db|-upload|-config`), que se destruyen al terminar el ensayo.
- `docker build` de la imagen del kit (para el ensayo con la imagen real).
- `docker pull` de `alpine:3.20` y de la imagen del upstream por digest.
- `docker compose config` para renderizar compose (no levanta nada).

Prohibido: cualquier volumen, red o proyecto que no sea efimero y del ensayo; tocar el host; redes o
proyectos de otro kit.

## Tarea 1 — ensayo de verdad del ciclo de respaldo y restauracion

Test de aceptacion (todo tiene que cumplirse):

- `bash tests/ensayo-restauracion.sh` termina con codigo 0 e imprime, en este orden y con estos
  valores, `seeded_rows=1`, `tables_after_drop=0`, `restored_rows=1`, `restored_files=2 (upload, config)`
  y `ENSAYO OK`.
- La restauracion ocurre sobre una base **vacia**: `restore.py` aborta si el destino tiene tablas
  (`scripts/restore.py:57-63`), asi que el ensayo tiene que demostrar que la base destino quedo con
  cero tablas antes de restaurar (`tables_after_drop=0`).
- Los volumenes destino quedan vacios antes de restaurar: `restore.py:64-70` aborta si no.
- Ninguna clave se imprime: el `.env` del ensayo se genera con `openssl rand` y nunca sale por stdout.

Comando de verificacion:

```
bash tests/ensayo-restauracion.sh
```

## Tarea 2 — el mismo ensayo con la imagen real de LimeSurvey

Test de aceptacion:

- Existe `tests/ensayo-imagen-real.sh`, que usa la imagen real del kit (construida sobre el upstream
  por digest) en vez del contenedor minimo, y termina con codigo 0 e imprime `restored_rows=1`,
  `restored_files=<n>` y `ENSAYO REAL OK`.
- El esquema de la base: si el instalador de linea de comandos del upstream
  (`application/commands/console.php install`) se puede ejecutar desatendido, el ensayo instala el
  esquema real de LimeSurvey y lo comprueba (`lime_` con sus tablas); si no se puede (el instalador web
  de LimeSurvey no es desatendido y `ops/configure.php` reescribe `config.php` en cada arranque), el
  ensayo imprime `esquema=sintetico` y deja escrito por que; en ese caso el requisito es el ciclo con
  la imagen real, y el limite queda escrito en `docs/validacion.md`.
- El proyecto, la red y los volumenes del ensayo son efimeros y se destruyen al salir.

Comando de verificacion:

```
bash tests/ensayo-imagen-real.sh
```

### Enmienda 1 (2026-12-08): el destino no puede estar "vacio" con la imagen real

El ensayo con la imagen real destapo un defecto del contrato, no del ensayo: **Docker vuelve a poblar un
volumen vacio con el contenido de la imagen en cada arranque de contenedor**. Con la imagen real de
LimeSurvey, `upload` y `application/config` traen archivos del propio upstream, de modo que el volumen
del destino NUNCA esta vacio y `scripts/restore.py:64-70` aborta siempre con "el volumen destino no esta
vacio". El kit no se puede restaurar en produccion con su propia imagen.

El arreglo: el destino valido es el que esta **en el estado inicial** (el contenido que trae la imagen),
no el que esta vacio a secas. `scripts/restore.py` pasa a comparar el contenido del destino con la
**linea base de la imagen** (lo que la imagen trae en esa ruta, leido con `docker run` sobre la imagen,
sin volumen montado) y solo rechaza cuando el destino tiene algo ADEMAS de esa linea base. Si la linea
base no se puede leer (imagen no disponible en local), se mantiene la exigencia estricta de antes: el
destino tiene que estar vacio.

Test de aceptacion del arreglo:

- `tests/backup_restore.bats` cubre los dos casos con el stub: un destino con la linea base (se restaura)
  y un destino con un archivo que no es de la imagen (aborta, codigo 5).
- El ensayo con la imagen real termina en verde.

Comando de verificacion:

```
bats tests/backup_restore.bats
```

## Tarea 3 — estado de despliegue verificado y catalogo atado a la evidencia

Test de aceptacion (nuevo `tests/catalogo.bats`):

- `catalogo.yaml` declara `software`, `licencia`, `receta`, `variables`, `despliegue` (con `estado` y
  `url`) y `respaldo` (con `ensayo` y `ensayo_resultado`).
- `catalogo.yaml` declara el resultado real del ensayo de la Tarea 2: los marcadores que imprime el
  ensayo (`restored_rows=1`, `restored_files=2`) aparecen en `ensayo_resultado` con la fecha de hoy.
- `catalogo.yaml` declara el estado del despliegue con `verificado_el` de hoy y `evidencia` con el
  motivo REAL: si la API de Coolify responde 401 por falta de token en esta maquina, la evidencia dice
  eso y dice que el ultimo dato verificable es el del 2026-12-06; no se inventa un estado.
- El bloque `despliegue` no afirma un despliegue que no existe: `estado` y `url` son coherentes con la
  evidencia.

Comando de verificacion:

```
bats tests/catalogo.bats
```

Ademas, como evidencia del punto 5, queda en el informe la respuesta HTTP real de la API de Coolify
(`http://10.77.0.1:8000/api/v1/projects`) y el motivo por el que no se pudo ir mas lejos.

## Tarea 4 — cierre: suite, compose, secretos y escaneres

Test de aceptacion:

- `bats tests/` en verde (incluye `tests/catalogo.bats` y `tests/deploy.bats`).
- `docker compose --project-directory . --env-file .env.example -f compose.yaml config --quiet` y
  `docker compose --project-directory . --env-file .env.example -f compose.bootstrap.yaml config --quiet`
  renderizan sin error; el render de `deploy/compose.yaml` lo cubre `tests/deploy.bats`.
- `gitleaks detect --source . --no-banner --redact` no encuentra secretos, ni en el arbol ni en el
  historial.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` salen con codigo 0.
- `docs/validacion.md` dice que se ensayo de verdad, con que resultado y que sigue sin probarse
  (esquema real de LimeSurvey, SMTP, HTTPS, rendimiento).

Comandos de verificacion:

```
bash -c 'set -o pipefail; bats tests/ && gitleaks detect --source . --no-banner --redact && docker compose --project-directory . --env-file .env.example -f compose.yaml config --quiet && docker compose --project-directory . --env-file .env.example -f compose.bootstrap.yaml config --quiet'
```

```
red-team-fuzzer .
```

```
universal-pattern-detector --with-semgrep .
```

## Por que este plan se sella sin critica externa

La cadena de criticos no tiene a nadie que responda en esta maquina: `deepseek` quedo sin saldo, y
`copilot` y `gemini` (agy) estan vetados por las reglas de esta sesion. La cadena de arquitectos tampoco
(`codex` y `minimax` sin cuota; `gemini` es agy). El plan lo escribe el propio constructor, con el
diagnostico verificado contra el arbol (`bats` verde, `gitleaks` sin fugas, 29 tests) y se sella con
`ARQ_CRITICA_PLAN=0`. El codigo de esta sesion no puede chamar a Claude ni Copilot; reintentar con cuota mas adelante lo hace el
coordinador.

## Fuera de alcance

- Push, PR y merge: los hace el coordinador.
- Mergear a la rama `coolify` (la que lee `hefesto-mvps-coolify`): es decision del coordinador. Se
  reporta que esa rama esta desfasada y no tiene la receta.
- Crear el recurso en Coolify o desplegar de verdad: el alta es manual.
- Cambiar el esquema, el instalador web o los plugins de LimeSurvey; tocar `ops/configure.php`.
- Meter valores de secretos en el repositorio, leer `.env` reales o imprimirlos.
- Cambiar versiones de imagenes o digests.
- Mezclar datos o credenciales entre entidades (Hefesto, Graneros, Codelco).

PLAN_LISTO
