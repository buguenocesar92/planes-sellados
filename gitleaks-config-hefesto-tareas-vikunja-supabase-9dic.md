# gitleaks: la configuracion declaraba las dos formas y el escaner la rechazaba

- **Repo:** `/home/cesar/Dev/personal/mvp/hefesto-tareas-vikunja-supabase`
- **Rama:** `coolify`
- **HEAD antes:** `19d040a` — **HEAD despues:** `882c11e` (commit local, sin push, sin PR y sin merge).
- **Mensaje:** fix(seguridad): el .gitleaks.toml declaraba [allowlist] y [[allowlists]] a la vez y gitleaks lo rechazaba

## 1. Que habia

El `.gitleaks.toml` del repo declaraba a la vez las dos formas de la allowlist:

```toml
[allowlist]
description = "Plantillas de ejemplo y marcadores de posicion"
paths = [
  '''(?i)(^|/)\.env\.example$''',
  '''(?i)(^|/)[^/]+\.example\.(ya?ml|json|env|txt|conf)$''',
]
regexTarget = "match"
regexes = [
  '''BASIC_AUTH_HASH=x[0-9a-f]{16}''',
  '''\\\$\\\$2a\\\$\\\$12''',
]

[[allowlists]]
... (lo mismo, en forma de array)
```

El `.gitleaks.toml` es un TOML: `[allowlist]` y `[[allowlists]]` son dos claves
distintas, asi que el fichero era TOML valido. El problema no era la sintaxis
sino que gitleaks trata las dos formas como excluyentes entre si. Ademas la
allowlist era **por ruta**: eximia el archivo entero, de modo que un secreto real
versionado en una plantilla pasaba inadvertido.

Los dos regexes de valor (`BASIC_AUTH_HASH` y el hash bcrypt) se retiran: se
comprobo que **no corresponden a ningun valor del repositorio**, ni en el arbol
ni en ninguna revision del historial (`git grep` sobre `git rev-list --all` solo
los encuentra dentro del propio `.gitleaks.toml`).

## 2. El rojo, medido

Con la version local **8.30.1** el escaner no arranca:

```
$ gitleaks detect --source . --no-banner --redact
FTL Failed to load config error="[allowlist] is deprecated, it cannot be used alongside [[allowlists]]"
```

Sale con codigo **1 sin escanear nada**: un verde que no es verde.

Con la version de CI **8.18.4** el fichero se carga (rc=0), pero el resultado
depende de la version: la forma de array `[[allowlists]]` se ignora en silencio
y la que manda es la de mapa. Medido sobre un token sintetico plantado en un
`.env.example` (la ruta que la allowlist eximia):

| forma declarada | 8.18.4 (CI) | 8.30.1 (host) |
|---|---|---|
| `[allowlist]` + `[[allowlists]]` (la que habia) | carga (rc=0), pero **exime la ruta**: el secreto en `.env.example` NO se detecta | **rechaza el fichero** (rc=1, sin escanear) |
| solo `[[allowlists]]` | **la ignora en silencio**: el secreto SI se detecta (rc=1) | perdona el valor (rc=0) |
| solo `[allowlist]` (la canonica) | perdona el valor (rc=0) | perdona el valor (rc=0) |

La forma de mapa es la unica que leen todas las versiones con el mismo
significado. Por eso la declaracion queda solo en forma de mapa.

## 3. Que forma se uso, y por que

Forma de **mapa `[allowlist]`**, con la allowlist **de valor** y **anclada**.

- **De valor, nunca de ruta.** Ya no hay excepciones por ruta: las plantillas
  `.env.example` se escanean igual que cualquier otro archivo, y un secreto real
  versionado en una plantilla se sigue detectando.
- **Anclada al valor exacto** (`^...$`) y comparada contra el **valor** del
  secreto (`regexTarget = "secret"`), no contra la linea entera. Medido con las
  dos versiones:

  | `regexTarget` | regex | resultado sobre un token `ghp_` sintetico |
  |---|---|---|
  | `"secret"` | `^ghp_[0-9a-f]{36}$` | **perdonado** (rc=0) |
  | `"match"` | `^ghp_[0-9a-f]{36}$` | **detectado** (rc=1): se compara contra la linea entera |
  | `"secret"` | `ghp_[0-9a-f]{36}` (sin anclar) | perdonado (rc=0) — perdona una **familia** de valores |

  El ultimo caso es el que justifica el anclaje: un regex sin `^...$` perdona
  cualquier secreto que contenga la cadena del marcador.
- **Marcadores de este repo:** `GENERAR_CON_SCRIPT` y `db.REEMPLAZAR.supabase.co`
  (los dos que documenta el `.env.example`).

```toml
[allowlist]
description = "Marcadores de posicion de las plantillas de ejemplo"
regexTarget = "secret"
regexes = [
  '''^GENERAR_CON_SCRIPT$''',
  '''^db\.REEMPLAZAR\.supabase\.co$''',
]
```

## 4. La salida del escaner

Con la configuracion nueva, en los dos modos y con las dos versiones:

```
$ gitleaks detect --source . --no-banner --redact
INF 33 commits scanned.
INF no leaks found            # rc=0
```

| modo | 8.18.4 (CI) | 8.30.1 (host) |
|---|---|---|
| historial (`--source .`) | rc=0, 0 fugas (33 commits) | rc=0, 0 fugas (33 commits) |
| arbol (`--no-git`) | rc=0, 0 fugas | rc=0, 0 fugas |

## 5. El secreto de prueba: SINTETICO, y se sigue detectando

El test `tests/gitleaks_allowlist.bats` planta un token sintetico con la forma
que el escaner reconoce (`ghp_` + 36 caracteres hexadecimales generados en el
momento), en un directorio temporal **fuera del repositorio**, que el test
borra al terminar. Ni el valor ni el fichero se versionan nunca.

```
$ gitleaks detect --no-git --source <tmp> --config .gitleaks.toml --no-banner --redact
INF scanned ~54 bytes (54 bytes) in 318ms
WRN leaks found: 1           # rc=1, el secreto SI se detecta
```

Verificado con 8.18.4 y con 8.30.1: se detecta en las dos.

## 6. El test que queda en el repo

`tests/gitleaks_allowlist.bats` (6 casos, todos en verde):

1. gitleaks carga la configuracion y no la rechaza
2. la allowlist es de valor y no de ruta
3. los regexes van anclados al valor completo
4. un secreto sintetico plantado se detecta
5. la forma de array `[[allowlists]]` no se usa
6. los marcadores de posicion del repo no son una fuga

Verificado en **rojo** contra la configuracion rota antes de arreglar nada:
**los 6 casos fallan** (el 1 y el 6 con `Failed to load config`, el 4 con "el
escaner no reporto ninguna fuga"). El caso 4 exige ademas que la salida diga
`leaks found:` y no `no leaks found`: con la configuracion rota el escaneo
aborta con codigo 1 sin revisar nada, y un codigo distinto de cero no basta
para darlo por detectado.

Suite completa del repo en verde: **27 de 27** (`bats tests/`).

## 7. Las versiones comprobadas

| version | de donde | integridad |
|---|---|---|
| **8.18.4** (la de CI) | `/tmp/gl8184-extract/gitleaks`, extraido de `/tmp/gitleaks-8.18.4.tgz` | sha256 del tarball `ba6dbb656933921c775ee5a2d1c13a91046e7952e9d919f9bac4cec61d628e7d`, **igual** que el publicado por gitleaks para `gitleaks_8.18.4_linux_x64.tar.gz` |
| **8.30.1** (la del host) | `/home/cesar/.local/bin/gitleaks` | el tarball de `/tmp` casa con el sha256 publicado `551f6fc83ea457d62a0d98237cbad105af8d557003051f41f3e7ca7b3f2470eb` |

Con las dos versiones se comprueban: la carga de la config, el escaneo del
arbol y del historial, y la suite bats completa.

## 8. Escáneres finales

```
$ red-team-fuzzer .
Hallazgos: 0 ALTO, 0 MEDIO        # rc=0
$ universal-pattern-detector --with-semgrep .
Hallazgos: 0 ALTO, 0 MEDIO, 5 BAJO # rc=0 (olores de codigo preexistentes en scripts/, fuera del diff)
$ gitleaks detect --source . --no-banner --redact
INF no leaks found                  # rc=0
```

## 9. Que queda pendiente

- **La CI sigue instalando gitleaks 8.18.4**, con `curl | tar` y **sin sha256
  fijado**. No se toca: es decision del dueño. El otro carril ya alineo a
  **8.30.1 con sha256 fijado** (precedente de `hefesto-boveda-vaultwarden-sqlite`,
  sha `551f6fc8...`); este repo sigue con 8.18.4 y queda anotado aqui para esa
  decision. Con la config nueva **las dos versiones se comportan igual**, asi que
  la urgencia es menor que en los kits que aun tenian la forma rota.
- **La rama `feature/minimax-integracion-vikunja-8dic`** (worktree de otro
  carril, viva) lleva ya una version de este `.gitleaks.toml` con
  `regexTarget = "match"` y los mismos regexes anclados (commit `2caea45`).
  Medido, esa forma **no perdona el valor** (rc=1): el anclado se compara
  contra la linea entera. Quien fusione esa rama debe quedarse con la forma
  `"secret"`.
- El hook `strix-guard` dejo aviso de "ya hay otro escaneo de strix-guard
  corriendo" y no genero informe: es un candado global que ya venia saltos en
  commits de otros carriles, no bloquea el commit.

## 10. Que queda fuera

- **Sin push, sin PR y sin merge.** El commit es local.
- La rama se deja como estaba (`coolify`).
- Solo se tocaron `.gitleaks.toml` y el test nuevo. Los commits ajenos del
  carril de destino (`19d040a`, con cambios en `scripts/restore.py`) no se
  mezclaron: el commit se hizo con `git commit --only`.
