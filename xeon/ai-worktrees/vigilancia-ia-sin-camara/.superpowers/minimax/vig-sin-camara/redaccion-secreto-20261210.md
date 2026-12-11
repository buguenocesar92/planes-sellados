# Redacción de secreto en la evidencia de vig-sin-camara (2026-12-10)

**Autorizó:** César, 10-dic-2026 (instrucción explícita al arquitecto Opus).
**Ejecutó:** arquitecto Opus, script `redactar.py` (scratchpad de la sesión), sin imprimir valores.

## Por qué
`tests/test_infra.py:431,478` arma el ambiente del subproceso con `dict(os.environ, ...)`. Al fallar una aserción,
pytest volcó ese dict completo en la salida y `verificar.sh` lo guardó en la evidencia. Así quedó en texto plano el
valor de `ANTHROPIC_AUTH_TOKEN` del entorno de la sesión. El re-plan `vig-sin-camara-r2` corrige la causa (entorno
mínimo explícito y test candado).

## Qué se redactó
Valor de `ANTHROPIC_AUTH_TOKEN` (forma `'CLAVE': 'valor'` del repr de dict) reemplazado por `[REDACTADO-20261210]`.
Se buscaron también `*_TOKEN`, `*_KEY`, `*_SECRET`, `*PASSWORD*` en formas `'K': '…'`, `"K": "…"`, `K=…`, `K="…"`:
no había otras con valor.

| Archivo | Ocurrencias antes | Después | Líneas modificadas |
|---|---|---|---|
| `.superpowers/minimax/vig-sin-camara/verificacion.txt` (worktree) | 7 | 0 | 7 |
| `~/.local/state/minimax-arquitecto/vigilancia-ia-sin-camara-41d87d7caf67/vig-sin-camara/verificacion.espejo` | 7 | 0 | 7 |
| `respuesta.tmp` (estado) | 0 (solo nombra la clave) | 0 | 0 |
| `revision-2.md` (estado y worktree) | 0 (solo nombra la clave) | 0 | 0 |

Ninguna otra línea se tocó (diff: 7 líneas cambiadas por archivo, mismo número de líneas). Búsqueda del valor en el
worktree, en `~/vigilancia-ia`, en el estado del arquitecto y en el scratchpad: 0 coincidencias tras redactar.
`.superpowers/` está en `.gitignore` y el valor no aparece en ningún commit: no salió por git.

## Pendiente (César)
- **Rotar `ANTHROPIC_AUTH_TOKEN`**: estuvo en texto plano en disco y fue leído por el revisor (prompt del modelo).
  Redactar no lo invalida.
- `verificacion.txt` es de solo anexar; esta edición es la excepción autorizada para este incidente.
