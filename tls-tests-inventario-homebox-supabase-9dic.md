# TLS destino — suites adaptadas al contrato vigente (inventario-homebox)

- Repo: `hefesto-inventario-homebox-supabase`
- Worktree: `/home/cesar/ai-worktrees/tls-inventario-homebox-supabase-8dic`
- Rama: `feature/minimax-tls-destino-8dic` · commit: `68fa31c` (local, sin push)
- Canónico: `~/Dev/personal/mvp/hefesto-boletines-listmonk-supabase` HEAD `869dc0d`

## Qué cambió

Aquí **el test no estaba desfasado**: `tests/tls_destino.bats:253` (la puerta)
ya fijaba el contrato vigente («salida distinta de cero cuando el verificador de
la base falla» **y sin mensaje de éxito**) y el código no lo cumplía.

- `scripts/coolify-check.sh:715` — el `echo "OK: contratos Coolify cumplidos"`
  estaba **dentro de `main` y antes** de la puerta del verificador canónico
  (que estaba fuera, después de `main "$@"`): una base que no cumplía la política
  se anunciaba como conforme. La puerta se mueve **dentro de `main`, antes** del
  mensaje de éxito, como en el comprobador canónico. El código de salida sigue
  siendo 1; lo que cambia es que ya no se imprime el mensaje de éxito.
- `scripts/tls_destino.sh`: la suite lo usa (`GUARD="$RAIZ/scripts/tls_destino.sh"`)
  y **no estaba en el repo**: se versiona el guard canónico byte a byte (sha
  `233cd37`, el mismo que el canónico).
- `tests/puerta_rota.py`: lo usa la suite y **no estaba en el repo**; se versiona
  (sha `f2e10b0a`, idéntico en los 18 kits).

## Rojo y verde

- Rojo: `bats tests/tls_destino.bats` → **1/28 not ok**, salida **1**
  (`[[ "$output" != *"cumplidos"* ]]` fallaba: «OK: contratos Coolify cumplidos»
  se imprimía con la puerta fallando)
- Verde: `bats tests/tls_destino.bats` → **28/28 ok**, salida **0**
- La puerta ahora falla **por la puerta**: al romper el verificador, el
  comprobador sale con «FAIL: el destino de la base de datos de compose.yaml no
  cumple la politica» y sin mensaje de éxito (antes el test pasaba en falso,
  porque el comprobador moría antes en otro sitio).

## Escáneres

`red-team-fuzzer .` 0 · `universal-pattern-detector --with-semgrep .` 0 ·
`gitleaks`: 2 hallazgos **preexistentes** en `scripts/coolify-ops-test.sh`
(constantes sintéticas de un test, commit `5a5ec4571f`); no los introduce este
cambio.

## Pendiente

- `scripts/verificar_base_de_datos.sh` es una copia **anterior** del bloque
  canónico (sha `1b1004ab`): rechaza `SMTP_*` como si fuera una DSN y acepta el
  tipo de base sin confirmar. No se tocó porque la suite de este kit no lo
  comprueba.
- `scripts/estado-coolify.sh` (cópia del canónico, sha `aef98d29`) y
  `scripts/tls_destino.sh.fail` (stub de 27 bytes) están sin versionar y nada los
  invoca. Pendiente de limpieza.
- El compose del kit **sí** cumple la política vigente (`--base-datos` → OK).
