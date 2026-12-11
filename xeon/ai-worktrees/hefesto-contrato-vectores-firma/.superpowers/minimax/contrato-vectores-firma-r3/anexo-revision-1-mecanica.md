# Anexo: revisión 1 (rechazo mecánico) y su diagnóstico

Se conserva la revisión 1 antes de re-sellar el plan, porque `sellar` borra `revision-*.md` del
estado y del worktree (el estado sellado no se edita a mano: se re-sella con el script).

## Lo que dijo la revisión 1 (2026-12-02, arquitecto dev-8c)

```
# Revisión 1 — compuertas mecánicas
1. Verificación en rojo (tarea final, exit 1): gh pr checks 194 -R buguenocesar92/hefesto-scaffold --watch --interval 300 && test "$(gh pr view 194 -R buguenocesar92/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 194 -R buguenocesar92/hefesto-scaffold --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"
VEREDICTO: CAMBIOS
```

## Diagnóstico (hoy, 2026-12-11)

Era un rechazo **mecánico**, no de fondo: la última verificación del plan (la evidencia del CI del
PR #194) salió con código 1. Los 33 bloques anteriores de `verificacion.txt` están en verde o en
rojo esperado (los TDD), y los dos escáneres (`red-team-fuzzer`, `universal-pattern-detector`)
salieron con 0.

Las dos causas del `exit 1` eran:

1. **El CI del PR estaba rojo por dos jobs previos a la rama**, no por este carril: «Pint + Pest»
   caía en `composer audit` (18 avisos del lock de `develop`) y «Secretos (gitleaks)» encontraba 3
   leaks en la historia antigua del repo. Fallaban igual en todos los PR del scaffold (#193, u3, u5).
2. **`headRefOid != HEAD`**: al abrir el PR se le había metido un merge de `develop`
   (`8479393b`, "Merge develop en feature/contrato-vectores-firma"), así que el PR pointer ya no
   era el commit local que se estaba revisando.

Hoy (2026-12-11) las dos causas están resueltas **por el propio repo**, no por este carril:

- `origin/feature/contrato-vectores-firma` está en `8479393b` (el PR #194 ya está MERGED y su CI
  está en verde: todos los checks en `pass`/`skipping`).
- La rama local quedó atrasada; se resume con un fast-forward a `8479393b` (nada se reescribe:
  `a9798931` es ancestro de `8479393b` y ambos están en `origin/develop`).

## Qué se hace en esta ronda

- La rama local pasa a `8479393b` (igual que su remoto) para que la evidencia del CI sea
  exactamente sobre el HEAD local.
- Se re-sella el plan **sin cambiar su contenido** (mismo texto, misma crítica ya registrada en el
  plan: Gemini/Antigravity 9 objeciones, Opus y Copilot ronda 5 sin objeciones). El re-sellado
  existe solo para fijar una base de revisión útil: la base anterior (`a9798931`) era el propio
  tip del trabajo, así que el diff a revisar salía vacío.
- Base de revisión elegida: `8479393b^2` (`672190e6`), el `develop` sobre el que se fusionó la
  rama. Con esa base el diff que ve el revisor son **14 archivos, 2189 inserciones**: exactamente
  lo que este carril construyó (12 archivos de producto y 2 del propio `.superpowers/`), sin el
  ruido de las 717 pantallas de `develop` que entraron después.

## Comprobaciones de que el código ya está en `develop`

- `git merge-base --is-ancestor a9798931 8479393b` → 0 (el trabajo es ancestro del PR mergeado).
- `git merge-base --is-ancestor 8479393b origin/develop` → 0 (el PR está mergeado en `develop`).

## Ronda 1 de la revisión (Codex): un ítem, de documentación

Codex revisó el diff (14 archivos) contra el plan y pidió una sola corrección:

> `core-rs/vectores/README.md:32-33`: contradice el plan al afirmar que todos los casos `verify`
> cambian un solo dato; los últimos casos CMS combinan entradas inválidas para probar precedencia.

El plan ya lo decía (§1.3 del plan: «…cada uno con un solo dato cambiado respecto del válido de su
grupo, salvo los últimos casos de `firma_cms_webhook` `verify`, que combinan a propósito dos entradas
inválidas para fijar el orden de precedencia de los errores»); el README se había quedado sin la
salvedad. Corrección aplicada con TDD:

1. Test primero: `core-rs/vectores/v1/test_generar.py`, clase `Documentacion`, test nuevo
   `test_el_readme_avisa_de_los_casos_que_combinan_dos_entradas_invalidas` (rojo: 31 tests, 1 fallo).
2. Cambio mínimo: la salvedad en `core-rs/vectores/README.md`.
3. Verde: `python3 -m unittest discover -s core-rs/vectores/v1 -p "test_*.py"` → 31 tests OK, y
   `python3 core-rs/vectores/v1/generar.py --check` → `VECTORES_OK sin cambios` (los vectores
   canónicos no se tocaron).
4. Commit local `58f577e` (mensaje en español, sin atribución a IA), con
   `git commit --only -- core-rs/vectores/README.md core-rs/vectores/v1/test_generar.py`.

## Nota sobre la evidencia del CI y el commit `58f577e`

La verificación «CI del PR #194» se registró en verde **antes** del commit `58f577e`, cuando el HEAD
era `8479393b` (el head del PR mergeado): el PR quedó MERGED y su CI está en verde (todos los checks
en `pass`/`skipping`). Ese bloque no se vuelve a correr después de `58f577e` porque su comando
compara el `headRefOid` del PR con el `HEAD` local, y un commit nuevo sobre una rama ya mergeada
haría que ese comparación diera falsa (el PR está mergeado: no hay a quién volver a empujar, y esta
tarea no publica).

Qué cubren los commits `58f577e` y `0a19ad1`: un `.md` y un test de Python. El paso del CI que los
ejecutaría es exactamente el mismo que se corrió en local —`core-rs.yml`, paso «Vectores canónicos
al día»: `python3 -m unittest discover -s core-rs/vectores/v1 -p 'test_*.py'`— y su salida local
está en verde. Los demás jobs del CI (`Pint + Pest`, `gitleaks`) no los tocan: no hay `.php` ni
secretos en el cambio. Queda pendiente publicarlos (push/PR) cuando lo autorice César.

## Ronda 2 de la revisión (Codex): tres ítems del plan que faltaban

Codex confirmó que el ítem de la ronda 1 quedó corregido (`README.md:33-34`, protegido por
`test_generar.py:331-336`) y pidió tres cosas:

1. **La frase obligatoria del README** (`verify_v1`/`verify_v2` de `firma_upstream` son especificación
   para el backend que verifique la firma; en Go solo prueban `UpstreamSignature`, el gateway no tiene
   verificador de upstream). Añadida, con test de TDD que la vigila
   (`test_el_readme_dice_que_los_verify_de_upstream_son_especificacion_del_backend`, rojo antes).
2. **Dos tests del plan que el constructor no dejó**: `CONTEOS_EXACTOS` + `test_conteo_exacto_por_funcion`
   (3/22/16/2/6/6 en `firma_upstream`, 10/41 en `firma_cms_webhook`, 6 en `hmac_sha256`) y
   `test_cms_verify_ancla_el_valido_y_la_precedencia_por_id` (ancla `verify-0001`, `0038`, `0039`,
   `0040` y `0041` con su salida completa). Añadidos tal cual los escribió el plan.
3. **La evidencia de la suite completa de `packages/hefesto-php` y de los dos PHPStan**, que el plan
   exige en verde y que la ronda anterior no había registrado (el constructor los había omitido por
   el anexo de carga). Registrados con los comandos EXACTOS del plan, por `carga-segura`:
   `Tests: 1057 passed (28520 assertions)` en el paquete y `[OK] No errors` en los dos PHPStan.

Commits: `58f577e` (ronda 1) y `0a19ad1` (ronda 2), ambos locales, con `git commit --only`.

