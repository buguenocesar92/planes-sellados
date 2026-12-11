# Clave de firma del respaldo: la ventana de permisos inseguros (10-dic-2026)

## 1. Que era el hallazgo

`scripts/respaldo_firma.py` generaba la clave privada de la firma del manifiesto
con:

```python
if _correr([openssl, "genpkey", "-algorithm", "ED25519", "-out", str(privada)]).returncode != 0:
    ...
os.chmod(privada, 0o600)
```

`openssl genpkey -out RUTA` **crea el fichero con los permisos del umask del
proceso** (0644 con el umask habitual): la clave privada queda legible por
cualquiera entre que se escribe y el `chmod` que viene despues. En una clave
privada **no hay ventana aceptable**: el fichero tiene que ser 0600 desde
antes de que exista el primer byte.

Medido en esta maquina (OpenSSL 3.5.5): con umask 022 el fichero nacía 0644,
y un fichero ya existente conservaba su modo anterior (0644) tras la escritura
— es decir, la clave privada residedia en un 0644 **durante** la generación.

La misma instruccion se repetia en el contrato de cada kit
(`docs/CONTRATO-RESPALDO.md`), que le dice al operador generar la clave
privada con `openssl genpkey -out ...` seguido de `chmod 600 ...`: la misma
ventana, documentada.

## 2. Que se hizo

La correccion se aplico a **las dos variantes** del fichero, segun la copia:

### Variante A — el script genera la clave (`generar-clave`)

`scripts/respaldo_firma.py` ahora:

1. **Temporal privado**: la clave se genera con `tempfile.mkstemp` en el
   directorio del destino, asi que nace en **0600 desde el primer byte**.
2. **Instalacion atomica**: `os.replace` (mismo sistema de ficheros) la deja
   en su destino sin estado intermedio legible.
3. **Umask cerrado**: `os.umask(0o077)` alrededor de la invocacion de
   OpenSSL, restaurado en un `finally`, para que ninguna version de OpenSSL
   pueda dejar el temporal en un modo mas abierto.
4. **Sin temporal si algo falla**: `try/finally` borra el temporal; un fallo
   no deja la clave a medias en disco.
5. **La clave publica en 0644 explicito** y la **firma** (`.firma`) tambien
   en 0644 explicito: nunca el modo que herede el umask del proceso.
6. **`generar-clave` no pisa una clave que ya existe** sin `--forzar`: avisa
   y sale con codigo 2.

### Variante B — el script no genera la clave (la recibe del operador)

El script de esta variante **no** genera claves privadas (la clave vive
offline, fuera del repo). Lo que se corrigio fue el **contrato**, que le
indicaba al operador el procedimiento con la ventana:

```bash
# antes (ventana: el fichero nace con el umask del proceso)
openssl genpkey -algorithm ed25519 -out ~/.config/hefesto/firma_ed25519.pem
chmod 600 ~/.config/hefesto/firma_ed25519.pem

# ahora (nace en 0600 y no hay ventana)
( umask 077; openssl genpkey -algorithm ed25519 -out ~/.config/hefesto/firma_ed25519.pem )
chmod 600 ~/.config/hefesto/firma_ed25519.pem
```

Ademas, el test comprueba que **el script no genera claves privadas**: si
alguien reintrodujera la generacion dentro del script, la ventana volveria
sin que nadie lo note.

## 3. El alcance real (contado, no supuesto)

El encargo hablaba de 30 repos de 17 kits con el fichero byte a byte
identico. Al buscarlo, el resultado real es otro:

| | que es | donde | vulnerable |
|---|---|---|---|
| **Variante A** | `scripts/respaldo_firma.py` con `generar_clave` (sha256 `65376dcc…`) | 9 copias vivas (5 repos) | **si** |
| **Variante B** | `scripts/respaldo_firma.py` sin generacion de clave (sha256 `a6a838ab…`) | 42 copias vivas (22 repos) | el script no; **el contrato si** |
| Otras | `libredte` (`15edee68…`) y `langfuse` (`e7188955…`) | 3 copias | no: no generan claves ni doc con el procedimiento |

Copias totales de `scripts/respaldo_firma.py` en el ecosistema: **54**, en
**28 repos**. Ninguna otra variante genera claves: no tienen el problema.

**Correcciones: 37 repos.** Copies de la variante A: 5 repos (4 kits Odoo +
1 worktree de appsmith). Copies de la variante B con el contrato corregido: 32
(14 repos + 12 worktrees de la integracion del 5-dic + 2 worktrees sueltos +
1 worktree `.worktrees` + 1 kit rclone).

**El sha de la version corregida**, para que la propagacion sea byte a byte:

```
scripts/respaldo_firma.py   sha256 64de0834c8b4ebb1a5dbf2db35f92164d0c50d8c1f66591445df0958784488d4
tests/respaldo_firma_permisos.test.mjs   sha256 b55d96e5e81110a7f405a16b5d7db56d2b73eddf1fffdce30e102198b67c9743
tests/firma_permisos.bats    sha256 78e80c7cc723…  (el que se propaga a los 30 de la variante B)
```

Los 5 repos de la variante A tienen **el mismo** `scripts/respaldo_firma.py`
byte a byte (verificado con `git show HEAD:scripts/respaldo_firma.py | sha256sum`
en cada repo: los cinco devuelven `64de0834c8b4…`).

## 4. Los casos del test y su resultado

Dos ficheros de test, segun el arnes de cada kit: `*.test.mjs` (node --test)
en los kits Odoo, `*.bats` en los de contrato.

### Variante A — `tests/respaldo_firma_permisos.test.mjs`

| caso | que comprueba | antes | ahora |
|---|---|---|---|
| **la clave privada nunca es legible por otros mientras se genera** | intercepta la invocacion de `openssl` con un stub y comprueba, **en el instante de la escritura**, el modo del fichero de destino: el grupo y otros no pueden tener nada | **ROJO** (la clave existia en disco con modo 644) | **VERDE** |
| la clave privada queda en 0600 y la publica en 0644 | modo final explicito de los dos ficheros | VERDE | VERDE |
| si la generacion falla no queda el temporal ni una clave a medias | `openssl` falla: no debe quedar ni la clave ni el temporal | **ROJO** (dejaba la clave) | **VERDE** |
| una clave existente no se sobrescribe en silencio | sin `--forzar` la clave previa no cambia; con `--forzar` se regenera en 0600 | **ROJO** (la sobrescribia) | **VERDE** |

El caso clave se valido en ambos sentidos: con el fichero viejo el test da
**ROJO** (3 de 4 casos fallan) y con el corregido **VERDE** (4 de 4).

### Variante B — `tests/firma_permisos.bats`

| caso | que comprueba | antes | ahora |
|---|---|---|---|
| **el procedimiento del contrato deja la clave privada en 0600 desde el primer byte** | ejecuta el procedimiento que dice el contrato (con un HOME temporal) interceptando `openssl`, y comprueba que en el instante de la escritura la clave no era legible por grupo ni otros | **ROJO** (modo 664) | **VERDE** |
| el script del kit no genera ninguna clave privada | el script no debe generar claves: si lo hiciera, la ventana volveria sola | VERDE | VERDE |

Igual que en la variante A, el RED se comprobó revirtiendo el arreglo: con el
contrato viejo el caso falla con «la clave existia en disco con modo 664,
legible por otros».

**Las claves de los tests se generan en runtime**, en directorios
temporales, y **ninguna se imprime ni se commitea**. En el repo solo va la
**publica** (`certs/respaldo-firma.pub`).

## 5. Los tres escaneres

| escaner | resultado |
|---|---|
| `red-team-fuzzer .` | 0 ALTO, 0 MEDIO en los 35 repos |
| `universal-pattern-detector --with-semgrep .` | 0 ALTO, 0 MEDIO (un BAJO preexistente en `app/page.tsx`, no tocado) |
| `gitleaks detect --source . --no-banner --redact` | «no leaks found» en los 35 repos |

## 6. Estado de cada repo

Suites: en los 4 kits Odoo, `npm test` (node --test) y `bats`; en los de
contrato, `bats tests/`. Los fallos **preexistentes** que quedan son los
mismos que ya estaban antes de este cambio (5 en cada kit Odoo: los cinco
`restauracion …` que fallan porque el contrato nuevo exige digest externo;
20 en `hefesto-publicaciones-ghost-mysql-integracion-5dic`, tambien
preexistentes: se comprobo revirtiendo el doc, que suben a 21).

### Variante A — script corregido (5)

| repo | HEAD | suite | escaneres |
|---|---|---|---|
| hefesto-arriendos-supabase-odoo | `57db3cd` | 78 tests: 73 ok, 5 preexistentes | 0/0/0 |
| hefesto-cotizaciones-supabase-odoo | `ba6abfe` | 98 tests: 93 ok, 5 preexistentes | 0/0/0 |
| hefesto-reservas-supabase-odoo | `ddb4c0c` | 60 tests: 55 ok, 5 preexistentes | 0/0/0 |
| hefesto-taller-v2.1-supabase-odoo | `6c251bb` | 44 tests: 39 ok, 5 preexistentes | 0/0/0 |
| hefesto-apps-internas-appsmith (worktree, rama `feature/minimax-rescate-toctou-appsmith-20261209`) | `bbfa309` | `bats tests/`: 34 ok, 0 fallos | 0/0/0 |

### Variante B — contrato corregido (30)

| repo / worktree | HEAD | suite |
|---|---|---|
| hefesto-actas-hedgedoc-supabase | `0da0693` | 31 ok, 0 fallos |
| hefesto-crm-dolibarr-mariadb | `9f9a817` | 36 ok, 0 fallos |
| hefesto-finanzas-actual-budget | `257d555` | 21 ok, 0 fallos |
| hefesto-firmas-docuseal-supabase | `fabea28` | 33 ok, 0 fallos |
| hefesto-observabilidad-signoz | `342be7c` | 26 ok, 0 fallos |
| hefesto-publicaciones-ghost-mysql | `6b3a3eb` | 30 ok, 0 fallos |
| hefesto-radar-freshrss-supabase | `544a867` | 38 ok, 0 fallos |
| hefesto-secretos-privatebin-supabase | `e7132d3` | 37 ok, 0 fallos |
| hefesto-suscripciones-wallos-sqlite | `758a287` | 26 ok, 0 fallos |
| hefesto-tiempo-kimai-mariadb | `a3c9c62` | 30 ok, 0 fallos |
| hefesto-transferencias-gokapi-sqlite | `df23790` | 26 ok, 0 fallos |
| hefesto-utilidades-it-tools | `d3d01f1` | 31 ok, 0 fallos |
| hefesto-vigilancia-changedetection | `a320a77` | 23 ok, 0 fallos |
| hefesto-wiki-bookstack-mariadb | `2daf687` | 21 ok, 0 fallos |
| hefesto-actas-hedgedoc-supabase (.worktrees) | `6a0019e` | 22 ok, 0 fallos |
| ci-boletines | `d269e42` | 32 ok, 0 fallos |
| hefesto-proyectos-openproject-postgresql-supabase | `a866f13` | 39 ok, 0 fallos |
| hefesto-observabilidad-signoz-integracion-5dic | `36191b1` | 30 ok, 0 fallos |
| hefesto-publicaciones-ghost-mysql-integracion-5dic | `3f17993` | 71 ok, **20 preexistentes** |
| hefesto-radar-freshrss-supabase-integracion-5dic | `93f8180` | 30 ok, 0 fallos |
| hefesto-secretos-privatebin-supabase-integracion-5dic | `eb2eebe` | 29 ok, 0 fallos |
| hefesto-suscripciones-wallos-sqlite-integracion-5dic | `0035338` | 28 ok, 0 fallos |
| hefesto-tiempo-kimai-mariadb-integracion-5dic | `b880984` | 27 ok, 0 fallos |
| hefesto-transferencias-gokapi-sqlite-integracion-5dic | `a476ff9` | 25 ok, 0 fallos |
| hefesto-utilidades-it-tools-integracion-5dic | `8c2d8ea` | 30 ok, 0 fallos |
| hefesto-vigilancia-changedetection-integracion-5dic | `b8ed259` | 27 ok, 0 fallos |
| hefesto-wiki-bookstack-mariadb-integracion-5dic | `ab373a4` | 25 ok, 0 fallos |
| integ-hefesto-finanzas-actual-budget | `57a0828` | 29 ok, 0 fallos |
| integ-hefesto-firmas-docuseal-supabase | `c7f2360` | 33 ok, 0 fallos |
| hefesto-s3-gateway-rclone-gdrive | `76e73e3` | 12 ok, 0 fallos |

En `hefesto-s3-gateway-rclone-gdrive` el commit toca **solo**
`certs/README.md` y `tests/firma_permisos.bats`: el trabajo sin commitear de
la otra carril (`ci.yml`, `backup.py`, `restore.py`, `certs/respaldo-firma.pub`,
`scripts/respaldo_firma.py`…) se dejo intacto.

## 7. Lo que no se toco

- `scripts/respaldo_contrato.py` (lo edita el carril del destino vacio).
- Los ficheros del guard: `tls_destino.sh`, `verificar_base_de_datos.sh`,
  `coolify-check.sh`, `estado-coolify.sh`.
- Ninguna clave privada: nunca se commiteo, nunca se imprimio.
- Nada de push, PR ni merge: todo son commits locales en la rama de cada repo.

## 8. El directorio temporal

`/home/cesar/Dev/.tmp-clave-firma-9dic/` era **una copia de trabajo mia**, no
un repo (no tiene `.git` y `git rev-parse` lo rechaza). Sirvio para escribir
el fichero corregido, hacer el ciclo RED/GREEN y medir el comportamiento de
`openssl` con distintos umasks.

**Todo el arreglo esta en los repos reales**: los 35 tienen su commit con el
fichero corregido, verificado con `git show HEAD:<ruta> | sha256sum` (script
`64de0834c8b4…` en los 5 de la variante A; doc y test propagados en los 30 de
la variante B). El temporal **se puede borrar sin perder nada**.
