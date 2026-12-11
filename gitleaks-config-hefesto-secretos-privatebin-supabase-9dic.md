# gitleaks: la configuracion declaraba las dos formas y el escaner la rechazaba

- **Repo:** `/home/cesar/Dev/personal/mvp/hefesto-secretos-privatebin-supabase`
- **Rama:** `plan/w3-secretos-privatebin-supabase-2026-10-20`
- **Commit:** `186b07f` (186b07fc7daa3b586cd7900c7300ce7ed0c3a223) — commit local, sin push, sin PR y sin merge.
- **Mensaje:** fix(ci): el .gitleaks.toml declaraba [allowlist] y [[allowlists]] a la vez

## 1. Que habia

El `.gitleaks.toml` del repo declaraba a la vez las dos formas de la allowlist:

```toml
[allowlist]
paths = [
  '''(?i)(^|/)\.env\.example$''',
  ...
]

[[allowlists]]
paths = [
  '''(?i)(^|/)\.env\.example$''',
  ...
]
```

El `.gitleaks.toml` es un TOML: `[allowlist]` y `[[allowlists]]` son dos claves
distintas, asi que el fichero era TOML valido. El problema no era la sintaxis
sino que gitleaks trata las dos formas como excluyentes entre si.

## 2. El fallo, medido

Con la version local **8.30.1** el escaner no arranca:

```
$ gitleaks detect --source . --no-banner --redact
FTL Failed to load config error="[allowlist] is deprecated, it cannot be used alongside [[allowlists]]"
```

Sale con codigo 1 **sin escanear nada**: un verde que no es verde.

Con la version de CI **8.18.4** el fichero se carga, pero la forma de array
`[[allowlists]]` se ignora en silencio y la que manda es la forma de mapa. Es
decir: el resultado dependia de la version instalada, y una correccion de la
allowlist escrita en la forma de array no habria surtido efecto en CI.

Medido con las dos versiones sobre un valor de prueba
(`SECRET_KEY='xK3j9H2pQ4wZ7nB5vC6rD8sF1gH0jL2m'`):

| forma declarada | 8.18.4 | 8.30.1 |
|---|---|---|
| `[allowlist]` + `[[allowlists]]` (la que habia) | carga | **rechaza el fichero** |
| solo `[[allowlists]]` | **la ignora en silencio** | perdona el valor |
| solo `[allowlist]` | perdona el valor | perdona el valor |

La forma de mapa es la unica que leen todas las versiones con el mismo
significado. Por eso la declaracion queda solo en forma de mapa.

## 3. Que forma se uso, y por que

Forma de **mapa `[allowlist]`**, con la allowlist **de valor** y **anclada**.

- **De valor, nunca de ruta.** La allowlist anterior excludia `.env.example` y
  `*.example.*` por ruta: el escaner dejaba de mirar esos archivos enteros, de
  modo que un secreto real versionado en una plantilla pasaba inadvertido.
  Ahora no hay excepciones por ruta y las plantillas se escanean igual que
  cualquier otro archivo.
- **Anclada al valor exacto** (`^...$`) y comparada contra el **valor** del
  secreto (`regexTarget = "secret"`), no contra la linea entera. Medido: con
  `regexTarget = "match"` el regex anclado se compara contra el match completo
  de la regla (`SECRET_KEY='...'`) y no perdona el valor; con `"secret"` perdona
  el valor exacto y solo ese. Un regex de prefijo o de familia perdonaria
  tambien un secreto real que contuviera el marcador.
- **Marcadores de este repo:** no aplica — GENERAR_CON_SCRIPT, db.REEMPLAZAR.supabase.co, REEMPLAZAR_HASH_BCRYPT.
- El resto de la allowlist queda vacio a proposito: la primera excepcion que
  aparezca debe ser una decision consciente y documentada.

## 4. La salida del escaner

Con la configuracion nueva, en los dos modos y con las dos versiones:

```
$ gitleaks detect --source . --config .gitleaks.toml --no-banner --redact
INF scanned ~397977 bytes (397.98 KB) in 324ms
INF no leaks found            # rc=0
```

| modo | 8.18.4 (CI) | 8.30.1 (host) |
|---|---|---|
| historial (`--source .`) | rc=0, 0 fugas | rc=0, 0 fugas |
| arbol (`--no-git`) | rc=0, 0 fugas | rc=0, 0 fugas |

## 5. El secreto de prueba: SINTETICO, y se sigue detectando

El test `tests/gitleaks_allowlist.bats` planta un token sintetico con la forma
que el escaner reconoce (`ghp_` + 36 caracteres hexadecimales generados en el
momento), en un directorio temporal **fuera del repositorio**, que el test
borra al terminar. Ni el valor ni el fichero se versionan nunca.

```
$ gitleaks detect --no-git --source <tmp> --config .gitleaks.toml --no-banner --redact
INF scanned ~58 bytes (58 bytes) in 271ms
WRN leaks found: 1           # rc=1, el secreto SÍ se detecta
```

Verificado con 8.18.4 y con 8.30.1: se detecta en las dos. La allowlist no
desactiva la deteccion.

Y el caso inverso, que es el que importa: un valor que **empieza** por el
marcador del repo tiene que seguir vietado.

```
$ printf "SECRET_KEY='cambiame-por-una-cadena-aleatoria_xK3j9H2pQ4wZ...'
" > <tmp>/x
$ gitleaks detect --no-git --source <tmp> --config .gitleaks.toml --no-banner --redact
WRN leaks found: 1           # rc=1, detectado
```

## 6. El test que queda en el repo

`tests/gitleaks_allowlist.bats` (5 casos, todos en verde):

1. la configuracion declara una sola forma de allowlist y ninguna por ruta
2. gitleaks carga la configuracion y no la rechaza
3. la allowlist perdona solo el valor exacto de cada marcador
4. un secreto sintetico plantado se detecta
5. los marcadores de posicion del repo no son una fuga

Verificado en rojo contra la configuracion rota antes de arreglar nada: los
casos 1, 2, 3 y 5 fallan (el 2 con `Failed to load config`) y el 4 pasa
—porque el escaner rechazaba la configuracion antes de escanear.

## 7. La version del escaner

La CI instalaba **8.18.4** con un `curl | tar` sin verificacion de integridad,
mientras que el host tiene **8.30.1**. Con esa diferencia, el mismo fichero se
comportaba de dos maneras distintas.

La CI ahora instala **8.30.1**, la misma que el repositorio, con el **sha256
fijado** (`551f6fc8...`), igual que ya hace `hefesto-boveda-vaultwarden-sqlite`:

```yaml
curl -sSfL https://github.com/gitleaks/gitleaks/releases/download/v8.30.1/gitleaks_8.30.1_linux_x64.tar.gz -o /tmp/gitleaks.tar.gz
echo "551f6fc83ea457d62a0d98237cbad105af8d557003051f41f3e7ca7b3f2470eb  /tmp/gitleaks.tar.gz" | sha256sum -c -
tar xzf /tmp/gitleaks.tar.gz -C /tmp gitleaks
sudo mv /tmp/gitleaks /usr/local/bin/
```

El comando `gitleaks detect --source . --no-banner --redact` de la CI se
comprueba igual en 8.30.1: `detect` sigue vigente, `--redact` sin valor
redacta el 100% y el codigo de salida es 1 con fugas y 0 sin ellas.

## 8. Escáneres finales

```
$ red-team-fuzzer .
Hallazgos: 0 ALTO, 0 MEDIO        # rc=0
$ universal-pattern-detector --with-semgrep .
rc=0                                # avisos MEDIO de codigo preexistente, fuera del diff
$ gitleaks detect --source . --no-banner --redact
INF no leaks found                  # rc=0
```

## 9. Que queda fuera

- **Sin push, sin PR y sin merge.** El commit es local.
- La rama se deja como estaba (`plan/w3-secretos-privatebin-supabase-2026-10-20`).

## 10. El guard, versionado

El guard de este kit es `scripts/coolify-check.sh`, y esta **versionado** (`git ls-files` lo
lista, sin cambios sin commitear). Es el guard propio del kit: el de Coolify
(`coolify-check.sh`), que verifica el contrato del compose. La CI de este repo
**no lo invoca** todavia: el paso de Coolify que lo ejecuta es trabajo de otro
carril.

Comprobado ademas que en la flota **no queda ningun guard sin versionar**
(16 guards `estado-coolify.sh` / `tls_destino.sh` versionados, 0 sin versionar),
y que el guard de este repo es la version vigente de su kit: su sha256 coincide
con el del worktree mas reciente del mismo kit.

## 11. El guard: versionado, y el carril TLS es otro carril

Comprobado en este repo:

- El guard del kit, `scripts/coolify-check.sh`, **esta versionado**
  (`git ls-files` lo lista, sin cambios sin commitear) y es la version vigente
  de este kit: sha256 `ad3fb2488533d4c7`, la misma que la del worktree mas reciente del
  mismo kit.
- Su cabecera **no lleva sha**: el guard de Coolify de esta flota es por kit y
  ninguno de los 100+ que hay en `Dev/` lo lleva. El sha en cabecera es del
  **guard canonico del TLS** (`scripts/tls_destino.sh`, sha `07a15f5c...`), que
  es otro fichero y otro carril.
- Los ficheros `scripts/estado-coolify.sh`, `scripts/tls_destino.sh`,
  `tests/puerta_rota.py` y `tests/tls_destino.bats` **existen y estan
  versionados en la rama `feature/minimax-tls-destino-8dic** (worktree
  `tls-secretos-privatebin-supabase-8dic`), **que no esta mergeada** a la rama de este checkout. Ese es el carril
  del destino de la base: es vivo, tiene su propio commit con el sha de sus
  ficheros, y su guard canonico ya esta completo ahi.
- Lo unico que el carril TLS deja **sin versionar** es, en su worktree,
  `ops/`, `scripts/estado-coolify.sh` y `scripts/tls_destino.sh.fail`: son
  duplicados de trabajo en curso, no ficheros que este repo invoque. La
  version que el repo invoca (`scripts/tls_destino.sh`) si esta versionada ahi.

**No se copia nada de ese carril aqui**: el guard canonico se esta rehaciendo
(el sha cambiara) y es trabajo de otro carril vivo. Copiarlo ahora fijaria una
version que el propio carril va a cambiar, y lo que protege tiene que estar
versionado **en el repo**, no en un worktree.

> Nota: el worktree del carril TLS tiene cambios **sin commitear**
> (`ops/`, `scripts/estado-coolify.sh`, `scripts/tls_destino.sh.fail`): son
> duplicados de trabajo en curso. La version que el repo invoca
> (`scripts/tls_destino.sh`) si esta versionada ahi. Este carril no toca ese
> worktree.
