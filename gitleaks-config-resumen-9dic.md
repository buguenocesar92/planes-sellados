# gitleaks: configuracion con las dos formas de allowlist (recuento final)

Barrido del 9 de diciembre de 2026 sobre los kits del traspaso de MVP.

## Recuento final

| | |
|---|---|
| `.gitleaks.toml` revisados en `personal/mvp/` + `ai-worktrees/` | **143** |
| Declaraban `[allowlist]` **y** `[[allowlists]]` a la vez (al inicio) | **8** |
| **Corregidos por este carril** (forma de mapa, allowlist de valor, test nuevo) | **6** |
| **Saltados** (kit en curso, ver abajo) | **2** |
| Quedan declarando las dos formas | **0**: los 2 saltados los esta corrigiendo en paralelo otro carril, con cambios sin commitear en su arbol |

## Repos corregidos

| repo | commit | rama |
|---|---|---|
| `hefesto-observabilidad-signoz` | `bd787d5` | `coolify` |
| `hefesto-radar-freshrss-supabase` | `599869a` | `coolify` |
| `hefesto-secretos-privatebin-supabase` | `186b07f` | `plan/w3-secretos-privatebin-supabase-2026-10-20` |
| `hefesto-suscripciones-wallos-sqlite` | `bc3cf00` | `plan/w3-suscripciones-wallos-sqlite-2026-10-20` |
| `hefesto-transferencias-gokapi-sqlite` | `5cfa640` | `plan/w3-transferencias-gokapi-sqlite-2026-10-20` |
| `hefesto-utilidades-it-tools` | `e26648f` | `coolify` |

Commits locales. **Sin push, sin PR y sin merge.**

Al cierre de este carril, `umami` y `vikunja` ya tenian la config en forma de
mapa en su arbol de trabajo (cambios **sin commitear**, de otro carril, con una
version del test distinta de esta: 6 casos en vez de 5). Por eso el recuento de
`.gitleaks.toml` que declaran las dos formas da **0** en la foto final: este
carril no los toco, pero el otro ya los tiene Localmente.

Informe por repo: `gitleaks-config-<repo>-9dic.md` en este mismo directorio.

## Repos saltados

| repo | motivo |
|---|---|
| `hefesto-metricas-umami-supabase` | kit en curso (lista de no-tocar). Su worktree de integracion ya tiene la config canonica; el checkout principal conserva la copia vieja. |
| `hefesto-tareas-vikunja-supabase` | kit en curso (lista de no-tocar), con carril vivo de gitleaks en `~/ai-worktrees/hefesto-tareas-vikunja-supabase` (rama `feature/fix-gitleaks-cargable-vikunja`) y cambios sin commitear en `/tmp/hefesto-integracion-worktrees/hefesto-tareas-vikunja-supabase`. |

## La forma canonica

Forma de **mapa `[allowlist]`**, allowlist **de valor** (nunca de ruta),
regexes **anclados** al valor exacto (`^...$`) y comparados contra el **valor**
del secreto (`regexTarget = "secret"`).

Por que la de mapa: es la unica que leen **todas** las versiones con el mismo
significado.

| forma declarada | 8.18.4 (CI) | 8.30.1 (host) |
|---|---|---|
| `[allowlist]` + `[[allowlists]]` (la que habia) | carga | **rechaza el fichero**: `Failed to load config`, rc=1 sin escanear |
| solo `[[allowlists]]` | **la ignora en silencio** | perdona el valor |
| solo `[allowlist]` | perdona el valor | perdona el valor |

Por que de valor y no de ruta: la allowlist por ruta excludia `.env.example` y
`*.example.*` **enteros**, de modo que un secreto real versionado en una
plantilla pasaba inadvertido. Ademas, con `regexTarget = "match"` (la forma
que usaban algunos kits) el regex anclado se compara contra el match completo
de la regla (`SECRET_KEY='...'`) y no perdona el valor; con `"secret"` perdona
el valor exacto y solo ese, y un valor que **empieza** por el marcador sigue
vietado.

## La version del escaner

La CI instalaba **8.18.4** con `curl | tar` sin verificar integridad; el host
tiene **8.30.1**. Con esa diferencia el mismo fichero se comportaba de dos
maneras distintas, que es justo la causa del hallazgo.

Los 6 repos instalan ahora **8.30.1** (la del repositorio) con el **sha256
fijado** (`551f6fc8...`), igual que `hefesto-boveda-vaultwarden-sqlite`.

> **Cambio de version de CI, por decision del dueno del repo.** Los 6 workflows
> pasaban de 8.18.4 a 8.30.1. Si el dueno prefiere mantener 8.18.4 en CI, la
> config sigue siendo valida en esa version (verificado: 0 fugas en ambas), pero
> se pierde la deteccion temprana de una config rota, porque 8.18.4 no rechaza
> el fichero: lo acepta y escanea. Revertir es cambiar de nuevo el bloque de
> instalacion de `gitleaks` en cada `.github/workflows/ci.yml`.

## Verificacion

En los 6 repos, con las configs nuevas:

| comprobacion | 8.18.4 | 8.30.1 |
|---|---|---|
| la config carga (no `Failed to load config`) | si | si |
| historial (`--source .`): 0 fugas, rc=0 | si | si |
| arbol (`--no-git`): 0 fugas, rc=0 | si | si |
| un secreto **sintetico** plantado se detecta | si | si |
| suite bats completa del repo | verde | verde |

Escaneres finales en los 6: `red-team-fuzzer .` rc=0,
`universal-pattern-detector --with-semgrep .` rc=0, `gitleaks` rc=0.

## Salvedad

En `hefesto-suscripciones-wallos-sqlite`, el modo arbol con 8.18.4 marca un
artefacto local no versionado (`.superpowers/.../verificacion.txt`). Es
preexistente (aparece igual con la config de antes) y no afecta al modo
historial, que es el que usa la CI. Detalle en el informe de ese repo.

## Alcance adicional: el guard versionado

Comprobado en los 6 repos:

| repo | guard | versionado |
|---|---|---|
| `hefesto-observabilidad-signoz` | `scripts/coolify-check.sh` | si |
| `hefesto-radar-freshrss-supabase` | `scripts/coolify-check.sh` | si |
| `hefesto-secretos-privatebin-supabase` | `scripts/coolify-check.sh` | si |
| `hefesto-suscripciones-wallos-sqlite` | `scripts/coolify-check.sh` | si |
| `hefesto-transferencias-gokapi-sqlite` | no tiene guard en el arbol | n/a |
| `hefesto-utilidades-it-tools` | no tiene guard en el arbol | n/a |

- **Ningun guard queda sin versionar en la flota**: 16 guards
  `estado-coolify.sh` / `tls_destino.sh` versionados, 0 sin versionar. El
  aviso de "11 kits con el guard sin versionar" no se reproduce en
  `personal/mvp/` con la foto actual.
- `tests/puerta_rota.py` **si existe** en los worktrees del carril TLS
  (`tls-*-8dic`), ahi versionado, pero **no** en los checkout principales: es
  de la rama `feature/minimax-tls-destino-8dic`, un carril vivo y separado.
- El guard de cada repo es la **version vigente de su kit**: su sha256
  coincide con el del worktree mas reciente del mismo kit (signoz
  `77cc68b5...`, wallos `2b6d3a91...`; privatebin tiene un worktree con
  `4d34855b...`, que es posterior y corresponde al canónico que se esta
  rehaciendo, segun el aviso del coordinador).
- Los 6 repos quedan con el **arbol limpio**: nada modificado ni sin
  versionar tras los commits.

### El carril TLS es un carril aparte

Los ficheros `scripts/estado-coolify.sh`, `scripts/tls_destino.sh`,
`tests/puerta_rota.py` y `tests/tls_destino.bats` de 3 de estos kits
(signoz, radar, privatebin) **existen y estan versionados en la rama
`feature/minimax-tls-destino-8dic`** (worktrees `tls-*-8dic`), **que no esta
mergeada** a las ramas de los checkout principales. Ese es el carril del
destino de la base: vivo, con su propio commit y con el sha de sus ficheros
(`scripts/tls_destino.sh` sha `07a15f5c...`, canonico ya completo ahi).

**No se copia nada de ahi**: el guard canonico se esta rehaciendo (el sha
cambiara) y es trabajo de otro carril. Ademas, el guard que si pertenece a
estos kits (`scripts/coolify-check.sh`) **ya esta versionado** en los 4 que lo
tienen, y es la version vigente de cada kit (mismo sha que su worktree mas
reciente).

Lo que si queda sin versionar en la flota, y **no es de estos kits**:
`hefesto-taller-odoo` invoca en su CI `cf-crear-taller-hefesto.sh`, que no
existe en el repo. Ahi el kit no es reproducible: es el unico caso real de
"la CI invoca algo que no esta en el repo".
