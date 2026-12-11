# scripts#11 — revisión externa independiente (fuera de la compuerta)

- Rama `feature/strix-hooks-rango-nuevo-20261031`, tope `00c1264`, diff `700734c..00c1264` (sin `.superpowers/`).
- Fecha: 2026-11-04. Solo lectura: no se editó, commiteó ni empujó nada. Reproducciones en el scratchpad.
- Revisores: **Copilot** (`copilot-worker`, cuenta `buguenocesar92`, `--model auto`, contexto = copia del diff + árbol final,
  sin conclusiones previas) **y Claude**, que verificó los hallazgos de Copilot y revisó por su cuenta.

## Comprobaciones de base

- `strix-guard/strix-guard` en `00c1264` == `origin/main`: sha256 `da34f9b86161b4341eb07b15b16a46dff928bbc4fa6158e37ec1630db600d41c` (los dos).
- Bats (`instalar-hooks`, `propagar-hooks-rango`, `propagar-instalador-real`, `hooks-regression`): 79/79 ok, rc=0.

## Veredicto: CAMBIOS (menores, ninguno afecta a la flota instalada hoy)

### Confirmados

1. **Media — un hook propio se pierde si solo menciona el marcador.** `strix-guard/instalar-hooks:316` busca
   `STRIX_GUARD_HOOK_V[0-9]+` en cualquier parte del archivo (sin anclar), mientras que el propagador
   (`propagar-hooks-rango.sh:284`) exige `^# STRIX_GUARD_HOOK_V[0-9]+$`. Un pre-push del repo sin MAIN_GUARD que
   contenga ese texto en un comentario se toma como "V2 puro" y se sustituye por la plantilla (`:392-397`) **sin
   guardarlo en `.xeon-strix-original`**. Como la política no casa con `RE_POLITICA`, tampoco salta POLITICA-PERDIDA.
   Reproducción: `repro-marcador.sh` (hook con `./vendor/bin/pest || exit 1` y la cadena en un comentario): rc=0,
   la política desaparece y no hay original. Corrección: anclar el marcador igual que el propagador o, mejor,
   exigir que el archivo sea una versión conocida de la plantilla antes de tratarlo como "puro".
   Flota: 136 hooks con marcador y sin política revisados; todos son plantillas anteriores (las diferencias son solo
   la línea `printf` del heredoc viejo, el rango y la búsqueda del pin). **Hoy no hay ningún caso real.**
2. **Baja — fail-open con un destino de push hecho a medida.** `hooks/pre-push:115` mete `$1` (nombre del remoto **o la URL**)
   en el rango, y el escáner lo pasa sin comillas en `--log-opts "$rango"` (`strix-guard:1182`), que gitleaks parte
   por espacios. Con `git push "/ruta con espacio --max-count=0" rama`, gitleaks (8.30.1) informa "0 commits scanned"
   y sale 0 (probado con `gitleaks git --log-opts "<sha> --not --remotes=/tmp/x --max-count=0"`). Antes de este cambio
   el rango no llevaba nada que controlara el usuario. Solo lo dispara quien empuja (equivale a `--no-verify`), pero es
   una entrada nueva. Corrección: si `$1` no es un remoto de `git remote`, o no pasa
   `git check-ref-format "refs/remotes/$1/x"`, escanear sin `--not` o bloquear.
3. **Baja — los remotos con `/` reabren el caso multi-remoto.** `--remotes=origin` se expande a `refs/remotes/origin/*`,
   y el `*` también abarca `refs/remotes/origin/foo/*`. Git acepta un remoto llamado `origin/foo`. Un commit que solo
   está en `origin/foo` queda fuera del escaneo al empujar a `origin`. Reproducción: `repro-rango.sh`
   (`rev-list HEAD --not --remotes=origin` = 0 commits, cuando debería ser 1). Es un caso raro. Corrección: excluir con
   `--exclude` o enumerar las refs del remoto exacto (`git for-each-ref refs/remotes/$1/`).

### Hallazgos de Copilot descartados

- "CRÍTICO: `STRIX_GUARD_HOOK_ACTIVADO=0` + `MOTIVO`, `STRIX_GUARD_BIN`/`STRIX_GUARD_PIN` desactivan el gate": **no es
  una regresión**. El mismo código ya está en la plantilla de `origin/main` (`strix-guard:1366-1418`). Es un opt-out
  deliberado y registrado, que solo puede usar quien empuja, y quien empuja ya puede usar `--no-verify` (CLAUDE.md del
  repo: los hooks no son una frontera de seguridad).
- "MEDIA: TOCTOU entre `sha256sum` y la ejecución": para explotarlo hace falta controlar PATH/`STRIX_GUARD_BIN` o tener
  escritura sobre el escáner con el mismo uid. Es el mismo auto-bypass y ya existía en `main`.

### Otras notas (sin bloqueo)

- El escáner sin cambios conserva `strix-guard instalar-hook` (`strix-guard:1440-1451`): sigue escribiendo el rango
  `--not --remotes` sin atomicidad y reescribe entero un hook combinado (pierde MAIN_GUARD). Si alguien lo usa,
  deshace este cambio. Habría que retirarlo en un cambio futuro que republique el pin, o avisar en el README.
- `certificar_dir` certifica "nuevo" con un `grep -F` del texto: no comprueba que esa sea la línea que se ejecuta.

## Flota

Ningún hallazgo rompe ni abre los hooks ya instalados. Los combinados corregidos (p. ej. `muni/dahua-bridge/.git/hooks`,
`muni/network_discovery/.githooks`) tienen la línea de rango en el ámbito principal, así que `${1:?}` recibe el
remoto. El hallazgo 1 solo afectaría a instalaciones futuras sobre hooks propios con esa cadena. Los hallazgos 2 y 3
están en la plantilla ya desplegada: se corrigen con una nueva propagación.
