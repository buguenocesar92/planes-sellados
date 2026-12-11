# Plan zonas-sensibles: hooks de git, MFA, SSO y strix son zona sensible

Worktree: `/home/cesar/ai-worktrees/config-claude-zonas-sensibles`, rama `feature/zonas-sensibles`, sacada de
`feature/gemini-modelos` en `c658d36` (trae las tres compuertas y los modelos de Gemini).

Hallazgo de dev-8a (2-dic): `zonas-sensibles.txt` no cubre `.githooks/`, porque `(^|/)(\.claude|hooks)/` exige que el
directorio se llame exactamente `hooks`. Por eso `revisar` dejó como finales, sin `confirmar`, aprobaciones que tocaban
hooks de seguridad (mfa #13, acceso #16, portal #46), y `confirmar` respondió «nada que confirmar» en un cambio de MFA.

## Datos de cliente: no

## Diagnóstico

- `skills/minimax-con-arquitecto-claude/scripts/zonas-sensibles.txt:19`: `(^|/)(\.claude|hooks)/` no casa con
  `.githooks/pre-push`.
- El archivo tampoco cubre por ruta: MFA, segundo factor, TOTP, WebAuthn/passkeys, SSO, autenticación fuera de un
  directorio `Auth/` (por ejemplo `AuthenticatorService.php`) ni `strix` (el escáner previo al push).
- `scripts/comun.sh:93-97` (`archivos_sensibles`) aplica las ERE del archivo sobre las rutas del diff. Solo mira
  rutas, no contenido: eso no cambia en este plan.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: agregar líneas a una lista de expresiones.

## Reglas para el constructor

- Solo este worktree. Archivos: `skills/minimax-con-arquitecto-claude/scripts/zonas-sensibles.txt`,
  `skills/minimax-con-arquitecto-claude/tests/zonas-sensibles.bats` (nuevo, contenido exacto, no se modifica) y
  `skills/minimax-con-arquitecto-claude/SKILL.md` (una línea, si menciona la lista).
- **Prohibido:** correr `claude-arquitecto.sh revisar`, `confirmar`, `sellar` o `criticar`; `gh`; push; commitear algo
  bajo `.superpowers/`; editar `verificacion.txt` a mano o con `tee`/`>>`; docker; la suite completa de `tests/`; subir
  `CARGA_MAX_*`; `pkill -f`; `.env`; tocar `~/.config-claude` o sus hooks; inspeccionar procesos ajenos. Si una
  verificación se corta, no se corre encima: `bloqueo.md` y se termina.
- Toda verificación con `bash $S/verificar.sh zonas-sensibles <N|final> [--rojo] '<comando exacto de este plan>'`.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.

## Tarea 1: nuevas zonas

**Criterios de aceptación:**
1. En `zonas-sensibles.txt` se cambia la línea 19 por `(^|/)(\.claude|\.?githooks|hooks)/` y se agregan, con un
   comentario que diga por qué:
   - `[Mm]fa|MFA|[Ss]egundo[Ff]actor|[Tt]wo[Ff]actor|[Tt]otp|[Ww]eb[Aa]uthn|[Pp]asskey`
   - `[Aa]uth`
   - `(^|[/_.-])(sso|Sso|SSO)`
   - `[Ss]trix`
2. Ninguna línea existente se borra.
3. `tests/zonas-sensibles.bats`, contenido exacto:

```bash
#!/usr/bin/env bats
# zonas-sensibles.txt: lo que toca hooks de git, MFA, autenticación, SSO o strix es zona sensible
# (la aprobación de Codex/Gemini queda provisional hasta `confirmar`).

bats_require_minimum_version 1.5.0

COMUN="$BATS_TEST_DIRNAME/../scripts/comun.sh"

sensibles() {
  # shellcheck disable=SC1090
  ( unset ARQ_ZONAS_FILE; export XDG_STATE_HOME="$BATS_TEST_TMPDIR/state"; source "$COMUN"; printf '%s\n' "$@" | archivos_sensibles )
}

@test "zs1: los hooks de git versionados (.githooks/) son zona sensible, igual que hooks/ y .claude/" {
  run sensibles .githooks/pre-push githooks/pre-commit hooks/post-merge .claude/settings.json
  [ "$status" -eq 0 ]
  [ "${#lines[@]}" -eq 4 ]
}

@test "zs2: MFA, segundo factor, TOTP, WebAuthn y passkeys son zona sensible" {
  run sensibles app/Mfa/Verificador.php src/MFAController.php app/SegundoFactor/Canal.php \
    resources/js/TwoFactorForm.tsx app/Services/TotpService.php src/WebAuthnRegistro.php app/Passkey.php
  [ "${#lines[@]}" -eq 7 ]
}

@test "zs3: autenticación fuera de Auth/, SSO y strix son zona sensible" {
  run sensibles app/Services/AuthenticatorService.php app/Http/Controllers/SsoController.php \
    config/sso.php .config/strix-guard.toml bin/strix
  [ "${#lines[@]}" -eq 5 ]
}

@test "zs4: rutas comunes sin relación no se marcan (sin falsos positivos obvios)" {
  run sensibles README.md src/output.ts app/Models/Lasso.php resources/views/inicio.blade.php docs/guia.md
  [ "${#lines[@]}" -eq 0 ]
}
```

**Verificación:**
- Rojo: `bash $S/verificar.sh zonas-sensibles 1 --rojo 'bats skills/minimax-con-arquitecto-claude/tests/zonas-sensibles.bats'` ≠ 0
  (test commiteado antes del cambio de la lista).
- Verde: `bash $S/verificar.sh zonas-sensibles 1 'bats skills/minimax-con-arquitecto-claude/tests/zonas-sensibles.bats skills/minimax-con-arquitecto-claude/tests/respaldo.bats'` sale 0.

## Verificación final

- `bash $S/verificar.sh zonas-sensibles final 'red-team-fuzzer .'`
- `bash $S/verificar.sh zonas-sensibles final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh zonas-sensibles final 'test -z "$(git diff --name-only c658d36..HEAD | grep -vxE "skills/minimax-con-arquitecto-claude/(scripts/zonas-sensibles\.txt|tests/zonas-sensibles\.bats|SKILL\.md)")"'`

## Fuera de alcance

- Zonas por contenido del diff (hoy solo rutas).
- Volver a revisar los carriles ya aprobados sin confirmación (mfa #13, acceso #16, portal #46): eso lo coordina dev-8a.
- Instalar en `~/.config-claude` (Brain, con aprobación de César).

PLAN_LISTO
