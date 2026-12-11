Revisé el plan contra el código real: `bin/configsync`, `lib/manifest.sh`, `lib/preflight.sh`, `lib/transfer.sh`, `lib/snapshot.sh`, `tests/helpers.sh`, `tests/test_cli.sh`, `tests/test_manifest_validar.sh`, `.github/workflows/ci.yml`, `.gitleaks.toml` y `verificar.sh`. Hay una objeción; el resto del plan está bien.

**Lo que comprobé y está bien:**
- **Referencias del plan:** todas existen. `bin/configsync:58-65` llama a `cs_manifest_validar || exit 7` (`:63`). Además, en el código citado:
  - `CS_MANIFEST` se puede cambiar por variable de entorno (`lib/manifest.sh:8`).
  - `CONFIGSYNC_FAKE_PEER_EPOCH` evita el `ssh` (`lib/preflight.sh:7-10`).
  - `CONFIGSYNC_PEER_ROOT` evita el `ssh` en `cs_peer_reachable` (`lib/transfer.sh:55-57`).
  - La trampa EXIT está en `tests/helpers.sh:56`, y `fake_home >/dev/null` corre en el shell actual.
- **La mutación de la Tarea 2:**
  - El `sed` encaja con `bin/configsync:63`, y la cláusula queda con solo `;;`, que es bash válido.
  - Con la mutación, `status`, `push`, `pull` y `sync` salen con un código distinto de 7.
  - `push` escribe `.bashrc` en el peer, porque `.bashrc` no está en `denylist.conf`.
  - Así salen las 5 líneas `FALLA con el manifiesto roto…`. `verificar.sh --rojo` sale 0 si el comando falló (`verificar.sh:181-184`), así que el `[[ $n -ne 5 ]]` es correcto.
- **El test de la Tarea 3:**
  - Contra el `ci.yml:51` actual fallan las tres aserciones: no hay sha, no hay `sha256sum -c` y está `curl … | tar`.
  - Con el YAML del plan pasan las tres. `\|` en ERE es una barra literal, así que el patrón está bien.
  - El paso `run:` sin `shell:` corre con `bash -e`, así que un sha256 que no coincide corta el paso antes de `tar` y de `sudo mv`.
  - El hash de 64 hex no cae en ninguna regla por defecto de gitleaks, porque no lleva una palabra clave como key, token o secret.

**Objeción**

1. **La Tarea 2 no prueba lo que dice el comentario del bloque ni el diagnóstico, que la CLI sale con 7 «antes de mirar el peer».** En las cuatro aserciones el peer existe (`CONFIGSYNC_PEER_ROOT="$peer"`). Entonces, si alguien moviera `cs_manifest_validar` después del bloque `cs_peer_reachable` (`bin/configsync:67-74`), las cinco aserciones seguirían en verde. Pero el orden importa: lo normal es que el notebook esté apagado (`tests/test_cli.sh:10`). Con la validación puesta después, un manifiesto roto saldría 0 con el aviso «no responde» y el error no se vería nunca, que es justo lo que el comentario de `bin/configsync:58-60` quiere evitar.
   **Corrección exacta:**
   - En el bloque de la Tarea 2, justo antes de `assert_eq 1 "$([[ -f "$peer/.bashrc" ]]; echo $?)"`, agregar:
     ```bash
     assert_exit 7 "con el manifiesto roto y el peer apagado, sync sale 7" -- \
         env CS_MANIFEST="$roto" CONFIGSYNC_HOSTNAME=xeon-x99 CONFIGSYNC_PEER_ROOT=/no/existe "$CLI" sync
     ```
   - Con la mutación, esta aserción sale 0 y suma una `FALLA con el manifiesto roto…` más.
   - Cambiar «debe producir las **cinco** `FALLA`» por «las **seis** `FALLA` (status, push, pull, sync, sync con el peer apagado y el archivo en el peer)».
   - En el comando rojo, cambiar `[[ $n -ne 5 ]]` por `[[ $n -ne 6 ]]` y la explicación «exige `fallas_bloque=5`» por «`fallas_bloque=6`».

**Notas que no bloquean (fuera del alcance que el propio plan declara):**
- `actions/checkout@v7` (`ci.yml:20`) clona sin `fetch-depth: 0`, así que el paso «Buscar secretos en el historico» en CI solo revisa el último commit, no el historial. `.gitleaks.toml:14-15` cuenta con escanear el historial (por `tests/test_free.sh`). Esto queda para el plan de endurecimiento del workflow.
- No pude comprobar sin `git`/red que la rama destino del PR sea `develop`. El contexto del repo marca `main` como rama principal. No afecta la ejecución del plan.

CRITICA: OBJECIONES
