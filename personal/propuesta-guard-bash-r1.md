# Propuesta R-1: vectores que `guard-bash.sh` no bloquea (para decisión de César)

Fecha: 2026-12-02. Origen: confirmación a posteriori con Opus de mfa #13, acceso #16 y portal #46 (vía dev-8a).
Severidad estimada: **baja**. Es un riesgo que ya existía; estos PR no lo introdujeron. **No se tocó nada:** la copia
viva `~/.config-claude/hooks/guard-bash.sh` (75 líneas, leída en solo lectura) cambia el comportamiento de todas las
sesiones y es decisión tuya.

## Qué cubre hoy

- `git push` con `--force`, `-f`, `--force-with-lease`, `--delete`, `--mirror` o `--prune` (`:29-38`). El coordinador
  puede usar `--delete`.
- `gh repo delete` (`:42-44`).
- La lectura de `.env` por shell o por código y el volcado del entorno (`:46-63`).
- `fuser -m` (`:71-73`).

## Qué no cubre (los cuatro vectores)

| # | Vector | Efecto | Por qué pasa |
|---|---|---|---|
| 1 | `git push --no-verify` / `git commit --no-verify` | Salta el pre-push (strix-guard, gitleaks, tests) y el pre-commit | `:30` solo mira las banderas destructivas |
| 2 | `git -c core.hooksPath=/dev/null push …` (o `git config core.hooksPath …`) | Lo mismo que el 1, pero sin la palabra `--no-verify` | No se mira `-c` ni `core.hooksPath` |
| 3 | `HUMAN_OVERRIDE=1 <cmd>` | Activa el opt-out pensado para una persona en hooks y scripts que lo respetan | No se mira el prefijo de entorno |
| 4 | `gh api …/git/refs…` (crear o mover refs) y `gh release create` | Publica sin pasar por un push: un ref nuevo, o un tag más una release | Solo se bloquea `gh repo delete`; `:40` permite releases a propósito (decisión tuya, «puede formar parte de la tarea») |

## Opciones

**A (recomendada): bloquear 1–3 para todas las sesiones y dejar el 4 como está.**
- Para 1 a 3, agregar `deny` cuando el comando contenga:
  - `--no-verify` como argumento de `git commit` o `git push`;
  - `core.hooksPath` en `git -c …` o en `git config`;
  - `HUMAN_OVERRIDE=` al principio del comando o tras `;`, `&&`, `|`.
- Esto ya es una regla escrita («Nunca `--no-verify` ni HUMAN_OVERRIDE»); el guardia solo la volvería mecánica.
- Ninguna tarea normal de agente lo necesita: si una persona lo necesita, lo corre ella con `!`.
- El 4 sigue permitido, como decidiste. Se puede agregar un aviso, sin bloquear, cuando `gh api` lleve `git/refs` con
  `-X POST`/`PATCH`/`DELETE`.

**B: A más bloquear `gh api …git/refs` con un método que escriba, salvo para el coordinador.** Queda permitido
`gh release create`, porque es parte del flujo de release.

**C: no tocar.** La protección real sigue en el servidor: ramas protegidas, CI obligatorio y `mavis-main-gate`.

## Límite (de cualquier opción)

El guardia mira el texto del comando con expresiones regulares. Un script que arme el comando (`bash -c "$(…)"`, un
alias o un archivo `.sh`) lo esquiva. Sirve contra el atajo involuntario, no contra un agente que quiera saltárselo a
propósito. Para eso están las protecciones del servidor y la compuerta de revisión.

## Si eliges A o B

Se hace como carril normal en `config-claude`, con tests bats que alimentan `guard-bash.sh` con el JSON de PreToolUse.
Brain lo instala con tu aprobación. No lo construyo sin esa aprobación.
