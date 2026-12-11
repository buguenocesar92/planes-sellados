# Anexo — diagnóstico del carril `calidad-centinela` (2026-12-10)

Carril: `calidad-centinela` (repo `hefesto-laravel-centinela`, worktree
`~/ai-worktrees/calidad-hefesto-laravel-centinela`, rama `feature/claude-calidad-mundial`).
Este anexo NO edita el estado sellado (`~/.local/state/minimax-arquitecto/...`): solo deja
constancia de lo que un constructor no puede volver a descubrir a fuerza.

## 1. Por qué la ronda 1 de `calidad-centinela` quedó en CAMBIOS

Motivo exacto (ronda 1, 2026-12-02 02:42, `compuertas`):

> Verificación en rojo (tarea final, exit 1): `composer show laravel/framework livewire/livewire
> filament/filament orchestra/testbench pestphp/pest`

Causa, reproducida hoy en el worktree: **el comando está mal formado**, no el código.
`composer show` de Composer 2 acepta UN argumento de paquete; con varios responde
`Too many arguments to "show" command` y sale con código 1. Siempre.

Consecuencia: la regla 3 de la compuerta de entrega (`comprobar-entrega.sh`) mira el ÚLTIMO
bloque `rojo=0` de cada par (tarea, comando) y exige `exit=0`. Ese par queda rojo para siempre:
el comando no puede salir 0 mientras el plan sellado lo escriba así.

La evidencia de `calidad-centinela` es **inservible** y no se puede reparar: repararla exigiría
editar el plan sellado (prohibido) o fabricar una marca de verde que el comando no produce
(prohibido: maquillar la evidencia). El propio motivo de la compuerta dice el camino:
*"rehaz con un slug r2 y evidencia desde cero"*.

## 2. Ese camino ya está recorrido: `calidad-centinela-r2`

- Plan nuevo (sin `composer show` local: las versiones resueltas se leen del log del CI) y
  evidencia desde cero, en `.superpowers/minimax/calidad-centinela-r2/`.
- Revisado por Codex: ronda 1 (03:46) CAMBIOS, ronda 2 (03:53) CAMBIOS, 03:58 **APROBADO**
  (`metricas.tsv`: `calidad-centinela-r2 1 codex APROBADO`).
- Compuerta de entrega del slug r2 con la base real (`245b380`): **salida 0**, sin motivos
  (incluye el contraste byte a byte con el espejo `verificacion.espejo`).
- La compuerta del slug r1 con la misma base: **solo** el motivo del `composer show`; nada más.

## 3. Estado real del trabajo (verificado hoy, 2026-12-10)

- Tests focales del plan, en verde (34 tests): `CaptacionNoRompeTest` 4, `RecorteDeColumnasTest` 3,
  `AlcanceDelCaptadorLivewireTest` 6, `TopeDeSenalesTest` 18, `AgendaEnUnSoloServidorTest` 3.
- `red-team-fuzzer .` → 0 ALTO, 0 MEDIO (exit 0). `universal-pattern-detector --with-semgrep .`
  → 0 ALTO, 0 MEDIO, 0 BAJO (exit 0).
- PR #7 **MERGED**; CI verde en PHP 8.3, 8.4 y 8.5 (Pest + PHPStan nivel 8 + Pint + audit).
- `3ae56b5` está en `origin/develop` y en `origin/main`; el cambio se publicó en **0.2.0**
  (CHANGELOG de main). La rama está 11 commits detrás de `origin/develop`.

## 4. Estado rancio que hay que saber (no es defecto del trabajo)

`base.txt` de los dos slugs apunta a `3ae56b5` —la punta del trabajo ya fusionado— en vez de a
la base real `245b380`. Por eso `revisar` responde hoy *"No hay cambios desde la base …: nada que
revisar"* (exit 2) en los dos slugs: el diff contra la base está vacío porque el trabajo ya está
fusionado y revisado. Re-sellar el slug con la base correcta (o registrar `base.txt` = `245b380`)
es lo que dejaría el carril en estado revisable otra vez.

## 5. Decisión

**No hay cambios que aplicar.** El CAMBIOS de la ronda 1 era de evidencia y de plan, no de
código: ya está resuelto en `calidad-centinela-r2` (APROBADO). No se crea commit nuevo porque
no hay tarea pendiente, la rama ya está fusionada y publicada, y el encargo prohíbe push/PR/merge.
