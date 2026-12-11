# Anexo: re-sellado del carril `rescate-extract-ir-red-interna-r3` (11-dic-2026)

Este anexo explica por qué el plan se volvió a sellar. **El texto del plan no
cambió**: es el mismo r3 del 4-dic. Lo que se corrigió fue la **base** del
carril (y, con ella, el contador de rondas).

## 1 · Qué estaba mal

La purga del estado (10-dic) dejó el `base.txt` de este slug en
`3f3bf5572ce989fe62ddbaa6eb7007d17e58a6ce`, que es la fusión del PR #64
(`bugfix/token-tunel-calify`): un punto viejo de la rama base, no la base del
carril.

Con esa base, `git diff <base>..HEAD` da **249 archivos, +22.942/−602**: el
carril arrastraba el trabajo de otros carriles que entra por las fusiones de
`origin/feature/hefesto-desplegar` (`549f090`, `2c0c033`, `6eff16d`,
`fbcc9f0`).

Por eso la ronda 3 (`revision-3.md`, 4-dic 07:02) dio **VEREDICTO: CAMBIOS**
acusando de «fuera de alcance» cosas que no son de este carril: el Makefile
de `hefesto desplegar`, los scripts de Cloudflare, la purga humana de
respaldos, `pg_portal_panel_reader`, `tests/ayudante.bash`. Ninguna de esas
cosas las escribió este carril: entraron por la fusión de la rama base.

La ronda 1 (`revision-1.md`) sí lo detectó y lo dijo bien: «los cambios
adicionales presentes en diff.patch provienen del merge 549f0908 con la rama
base origin/feature/hefesto-desplegar».

## 2 · Base correcta

`34b4040e5a94d1b3aaa9fee26adb8c31bd22317e` es la punta de
`origin/feature/hefesto-desplegar` contra la que se abrió el PR #85
(`e92440b` = `Merge pull request #85 ... feature/rescate-extract-ir-red-interna`,
primer padre `34b4040`, segundo padre `de7b949` = la punta de este carril).

Con esa base:

```
git diff --shortstat 34b4040..de7b949
 29 files changed, 1784 insertions(+), 10 deletions(-)
```

Son exactamente los 29 archivos del candado `red_interna`, sin un solo archivo
ajeno:

- código: `roles/islas/files/isla-desplegar`, `roles/islas/files/islas-vigia`,
  `roles/islas/tasks/validar.yml`, `roles/islas/tasks/secretos-archivo.yml`,
  `roles/islas/templates/desplegar.json.j2`, `roles/islas/defaults/main.yml`,
  `schemas/isla-v1.schema.json`
- pruebas: `tests/islas-red-interna-validar.bats`,
  `tests/isla-red-interna-abc.bats`, `tests/isla-red-interna-def.bats`,
  `tests/islas-red-interna-infra.bats`, `tests/red-interna.bash`,
  `tests/extract-ir-plantilla.bats` y los 10 fixtures de
  `tests/fixtures/extract-ir/`
- documentación: `docs/plantillas/isla/extract-ir.compose.yml`,
  `docs/rotacion-secretos.md`, `docs/runbook-isla-calify.md`, `README.md`
  (una fila y la sección de rotación) y los dos `.*lint`

Es el mismo diff que GitHub muestra en el PR #85: el diff de un PR se calcula
contra la base común, no contra un SHA arbitrario.

## 3 · Crítica del plan: ninguna casa respondió

| Casa | Resultado |
|---|---|
| Copilot | sin créditos (cuota) |
| DeepSeek | 402, sin saldo |
| Opus | no se llama desde una sesión MiniMax |
| Antigravity cuenta 1 (`agy`, `gemini-4-neon-high`) | 429 «Individual quota reached» (reinicia en ~52 h) |
| Antigravity cuenta 2 (`agy2`, `gemini-4-neon-high`) | 429 «Individual quota reached» (reinicia en ~52 h) |

Las dos cuentas de Antigravity se probaron **directas**, bajo
`flock ~/.cache/agy1.turno`, y las dos devolvieron 429. Se sella entonces con
`ARQ_CRITICA_PLAN=0` y el motivo escrito en el propio plan (autorizado por
César para esta tarea).

## 4 · Qué se conserva

- El plan, literal, con una nota de re-sellado al principio que explica lo de
  la base y lo de la crítica.
- Las revisiones 1, 2 y 3 como anexos `anexo-revision-N-previa.md`.
- `verificacion.txt` intacto (es de solo anexar) y `verificacion.espejo` en el
  estado.
