# dev-8c carril mfa (hefesto-laravel-mfa 0.3.0)

Worktree `~/ai-worktrees/hefesto-laravel-mfa-0-3-0`, rama `feature/mfa-0-3-0`, repo `buguenocesar92/hefesto-laravel-mfa`.
Zona sensible: aprobaciones provisionales hasta `confirmar` (Opus). Tag v0.3.0: lo crea César. Merge: PROHIBIDO para el carril (solo dev-86); el carril termina en PR verde + APROBADO confirmado por Opus.

## Orden
mfa-canales → mfa-recuperacion-64bits → mfa-totp-passkeys → mfa-dueno-polimorfico → mfa-valores-cesar →
mfa-canales-debiles → mfa-ui-metodos → mfa-aal2-olvido-correo.
(`filament-5-12-2` es de otro worktree; no es de este carril.)

## Notas de arranque (2-dic 02:40)
- Marcador de sesión huérfano (pid 417894 muerto) retomado con `sesion tomar --forzar`.
- Los slugs 2–8 se sellaron con base e63dca4: antes de construir cada uno se re-sella con el mismo plan
  (`ARQ_CRITICA_PLAN=0`, ya criticados) para que la base sea el HEAD tras el slug anterior y la revisión no mezcle diffs.
- `mfa-dueno-polimorfico`: el plan del worktree cambió tras sellarlo (acceso 0.2.2 → 0.3.0 y `conflict` en
  composer.json). Copilot criticó 4 rondas (conflict `<0.3 || >=0.4` fijado con test Semver, «un solo MFA por panel», publicación de la migración en `hefesto-mfa-new-migrations`) → SIN_OBJECIONES. Plan corregido sin commitear: se commitea y re-sella cuando le toque.
- mfa-canales arrancó con MiniMax a las 02:39 (antes del candado de cupo de dev-8c; no lo tiene tomado).

## Estado por slug
| slug | construido | revisado | nota |
|---|---|---|---|
| mfa-canales → r2 → r3 → **mfa-canales-r4** | T1–T9 + ae4028d + 59ba37c | r3 ronda 1 CAMBIOS solo por suite/PHPStan locales; r4 = mismo plan con verificación final del régimen 2-dic (CI job `pruebas`, ci.yml:28-69; remoto con comando literal sobre PR #14), sellado base e865693; verdes locales registrándose | **PR #14 (draft) abierto**; final remoto espera Actions; luego revisar opus/opus y confirmar Opus (MfaSettingsPageTest y 5 min) |

## Reglas aplicadas (2-dic)
- Zona sensible: construye solo Claude (sonnet/opus), sin carga-segura, con BASH_*_TIMEOUT_MS=3600000.
- Revisión (2-dic, Codex y Copilot sin cuota): `ARQ_REPLAN_AUTO=0 ARQUITECTO_CADENA=gemini,claude GEMINI_ARQUITECTO_MODELOS=gemini-4-neon-high,gemini-4-carbon-high`; si `confirmar` dice «nada que confirmar», confirmación con revisor Opus solo lectura; Copilot sin créditos → crítica de planes con Opus solo lectura.
- Evidencia remota con `$SP/evidencia-pr.sh <repo> <PR>` vía verificar.sh; control manual de verificacion.txt antes de revisar.

## Antes del PR
- `git rm -r --cached .superpowers` en commit propio (los planes están forzados en la rama; 2 ya en develop). Nunca `git add -f` de planes.
- Merge prohibido para el carril; nunca he fusionado nada.
- 2-dic 05:17: BLOQUEO GENERAL DE CI (Actions personal sin jobs por pago/límite; decide César). Sin finales remotos ni CI en el Xeon hasta aviso de dev-86. Al volver: `gh run rerun <id> --failed` y final nuevo anexado.
- Revisar y confirmar siempre con `CLAUDE_ARQUITECTO_MODEL=opus CLAUDE_REVISOR_MODEL=opus` delante.
| mfa-recuperacion-64bits | construido (088be7b, 455d4c8, ec1e74e fix Octane; sonnet), sellado base 7ecc793 | revisión pendiente | riesgo a revisar: huella de relleno bcrypt fija + `hashing.verify` con driver argon podría lanzar excepción |
- 2-dic: rama empujada y PR #14 (draft, a develop). `.superpowers` sacado del control de versiones en 5b1be65.

## 2-dic 07:10 — estado
- **mfa-canales-r4 ronda 1 (claude-opus; Gemini en enfriamiento): CAMBIOS** solo por el bloque `final` remoto del PR #14 (Actions bloqueado desde 05:17). Código, T9, ae4028d, pint, audit y escáneres OK. Observación no bloqueante: `intentos_por_dia.maximo` usa `enteroConCeroComoUno` (MFA_TOPE_DIARIO=0 → tope 1, más estricto que plan:834). Espera Actions → final remoto → revisar → confirmación Opus (MfaSettingsPageTest y 5 min).
- **mfa-recuperacion-64bits**: T2 y finales livianos (pint, audit, red-team, upd) en verde; gate 0; revisión opus/opus en curso.
- **mfa-totp-passkeys**: plan enmendado (línea literal VERIFICAR, sin suite completa en el Xeon, Tarea 5 con régimen 2-dic y PR #14) y re-sellado sin rondas con base ec1e74e. Construcción (sonnet) tras la revisión de recuperación.

## 2-dic 07:20
- **mfa-recuperacion-64bits: APROBADO ronda 2 (claude-opus) + CONFIRMADO por Opus solo lectura** (`confirmar` dijo «nada que confirmar»; informe en `.superpowers/minimax/mfa-recuperacion-64bits/confirmacion-opus-20261202.md`). R1 pidió: relleno argon (bf60aad: `Hash::make` por instancia, `RellenoSigueAlHasherTest`, rojo RuntimeException Argon2id auténtico) y 5b1be65 (constancia, sin revert). Pendiente: final remoto en el CI del PR #14 (Actions bloqueado).
- PR #14 empujado a be70976. be70976 repone dos planes que develop ya versionaba (filament-5-12-2, mfa-sin-canales) para que el PR no toque `.superpowers` (diff contra develop: 0 archivos).
- **mfa-totp-passkeys:** sin la tarea de argon (la resolvió la ronda 2 de recuperación), con la línea `MFA_TOPE_DIARIO=0 → 1` en el CHANGELOG (Tarea 5), re-sellado con base be70976 y en construcción con sonnet.

## Final remoto nuevo (dev-86, 2-dic; brief §197)
Los planes que se sellen desde ahora usan el comando con `b="$(gh pr checks … bucket)" && test -n "$b"`, que falla cerrado si no hay checks. Se aplica a mfa-valores-cesar, mfa-canales-debiles, mfa-ui-metodos, mfa-aal2-olvido-correo y a cualquier rN. Los planes ya sellados (canales-r4, recuperación, totp-passkeys-r2 y dueno-polimorfico, sellado a las 07:5x) no se tocan. Al avisar «listo» hay que confirmar que el log del final muestra la lista de checks.

## 2-dic 07:52
- **mfa-totp-passkeys: rondas 1–3 con CAMBIOS** (rojo de T3 imposible, step-up TOTP+passkey, cast `encrypt*` por substring → FQCN con EncryptedSeguro/CifradoCast). **mfa-totp-passkeys-r2** (base be70976): **APROBADO ronda 1 (claude-opus) + CONFIRMADO por Opus de solo lectura** (`confirmacion-opus-20261202.md`). Los rojos de T1/T2 (exit 2) fallan por aserción, no por arranque. Nota no bloqueante: `CHANGELOG.md:22-24` sigue diciendo «encrypted obligatorio». Final remoto pendiente de Actions. Empujado al PR #14 (b2591b7).
- **mfa-dueno-polimorfico:** sellado con base b2591b7 (con la línea VERIFICAR, sin suite completa en el Xeon, final del régimen 2-dic); construye sonnet.

## 3-dic
- **mfa-dueno-polimorfico: construcción cortada.** El sonnet headless salió con rc=1, «You've hit your weekly limit · resets Dec 6, 1pm». T1 quedó a medias y sin commit: 23 archivos modificados y 9 nuevos (DuenoDeCredencial, Concerns, Models, migración stub y tests). El rojo de T1 quedó registrado (exit 2) y no hay ningún verde. verificacion.txt está balanceado (1 inicio, 1 fin). El trabajo a medias no se toca.
- Planes enmendados, sin sellar (se sellan con el HEAD de ese momento, justo antes de construir cada uno): mfa-valores-cesar (con la corrección del CHANGELOG de casts), mfa-canales-debiles, mfa-ui-metodos y mfa-aal2-olvido-correo. Todos llevan:
  - la línea literal VERIFICAR;
  - ni suite completa ni PHPStan completo en el Xeon;
  - el veto a MiniMax;
  - `--fail-on-incomplete --fail-on-skipped` en todo comando Pest;
  - el final remoto nuevo, que falla cerrado;
  - el test de documentación para la tarea de docs.
- Riesgo en mfa-ui-metodos T2: pide `testbench serve` y 16 capturas en el navegador, lo que choca con la regla de no correr E2E/Playwright en el Xeon. Hay que decidir dónde se toman.
