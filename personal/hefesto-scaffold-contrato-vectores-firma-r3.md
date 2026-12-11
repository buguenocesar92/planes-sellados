# hefesto-scaffold — contrato-vectores-firma-r3 (cierre)

## Qué es

Una sola fuente de vectores de firma en `core-rs/vectores/v1`: `firma_upstream`, `firma_cms_webhook` y
`hmac_sha256` (los casos oficiales del RFC 4231), que ejecuta el gateway Go, la app Laravel y el paquete
`hefesto-php`. Los vectores los produce `generar.py` (implementación independiente en Python) y `--check`
detecta cualquier cambio de entradas frente a los JSON canónicos.

## Estado

- **Veredicto**: APROBADO (Codex, ronda 3) y **APROBADO final** con la segunda casa (Antigravity directo,
  `agy2`, `gemini-4-neon-high`), que confirma el APROBADO-PROVISIONAL: el diff toca
  `.github/workflows/`, zona sensible de la lista de César.
- **Rondas**: 1 (Codex, CAMBIOS), 2 (Codex, CAMBIOS), 3 (Codex, APROBADO) + confirmación con Antigravity.
- **Trabajo**: el grueso ya está mergeado en `develop` por el PR #194 (head `8479393b`); los dos commits de
  esta sesión (`58f577e`, `0a19ad1`) son **locales** y no se publican (no hay push/PR/merge en este carril).

## Qué corrigió cada ronda

| Ronda | Ítem | Corrección |
|---|---|---|
| 1 | El README decía que todo caso manipulado cambia un solo dato | Salvedad de los casos de precedencia del webhook CMS + test que la vigila (`58f577e`) |
| 2 | Faltaba la frase obligatoria del README sobre `verify_v1`/`verify_v2` | Frase añadida + test (`0a19ad1`) |
| 2 | Faltaban `CONTEOS_EXACTOS`/`test_conteo_exacto_por_funcion` y `test_cms_verify_ancla_el_valido_y_la_precedencia_por_id` | Los dos tests del plan, tal cual (`0a19ad1`) |
| 2 | Sin evidencia de la suite completa de `packages/hefesto-php` ni de los dos PHPStan | Registrados con los comandos exactos del plan, por `carga-segura` |

## Evidencia (códigos de salida reales)

| Verificación | Salida |
|---|---|
| `python3 -m unittest discover -s core-rs/vectores/v1 -p "test_*.py"` | 34 tests, `OK` (exit 0) |
| `python3 core-rs/vectores/v1/generar.py --check` | `VECTORES_OK sin cambios` (exit 0) |
| `carga-segura cvf-pest-paquete -- … vendor/bin/pest` (paquete) | `Tests: 1057 passed (28520 assertions)` (exit 0) |
| `carga-segura cvf-phpstan -- … phpstan analyse` (raíz) | `[OK] No errors` (exit 0) |
| `carga-segura cvf-phpstan-paquete -- … phpstan analyse -c phpstan.neon` (paquete) | `[OK] No errors` (exit 0) |
| `red-team-fuzzer --base 672190e6 …` | 14 archivos, 0 ALTO, 43 MEDIO (los secretos públicos de los vectores) (exit 0) |
| `universal-pattern-detector --with-semgrep --base 672190e6 …` | 3 archivos, 0 ALTO, 0 MEDIO, 8 BAJO (exit 0) |
| CI del PR #194 (`gh pr checks`, `headRefOid == HEAD`) | todos los checks en `pass`/`skipping` (exit 0) |

## Lo que queda

- Publicar los dos commits locales (`58f577e`, `0a19ad1`): no hay push/PR/merge en este carril.
- El CI del PR #194 se registró en verde **antes** de esos dos commits (el PR ya está mergeado: su
  `headRefOid` no cambia sin push). Lo que cubren es un `.md` y un test de Python, cuyo comando exacto
  (`python3 -m unittest discover -s core-rs/vectores/v1 -p 'test_*.py'`) se corrió en local y está en verde.
- El riesgo de la ambigüedad del `.` en la firma del webhook CMS sigue en su propio carril
  (`cms-webhook-firma-inequivoca`); aquí queda fijado por vector, no corregido.

## Detalle de la reconstrucción del estado

El estado sellado del slug se restauró el 11-dic con `base.txt` en la punta del trabajo (diff vacío). El plan
se re-selló **sin cambiar su contenido** (misma crítica ya registrada: Gemini/Antigravity con 9 objeciones,
Opus y Copilot ronda 5 sin objeciones) con base `672190e6` (`8479393b^2`, el `develop` sobre el que se
fusionó la rama): así el diff que revisa el arquitecto son los 14 archivos del carril, sin las 717 pantallas
de `develop` que entraron después. Detalle en
`.superpowers/minimax/contrato-vectores-firma-r3/anexo-revision-1-mecanica.md`.
