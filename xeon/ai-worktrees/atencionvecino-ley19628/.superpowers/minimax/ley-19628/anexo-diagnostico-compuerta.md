# Anexo: diagnóstico de la compuerta de entrega (slug ley-19628)

Fecha: 2026-12-10. Carril: rama `docs/claude-ley-19628-vigencia-20261201` en
`/home/cesar/ai-worktrees/atencionvecino-ley19628`. Tareas 1 y 2 ya construidas y commiteadas
(`7ed91ce`, `5bda4c6`); plan sellado en
`~/.local/state/minimax-arquitecto/atencionvecino-ley19628-a53b85fbb215/ley-19628/plan.md`.
Nada de push, PR ni merge. No se tocó el estado sellado, `verificacion.txt` ni el espejo.

## Qué devuelve `revisar` y por qué

`revisar ley-19628` sale 2 (CAMBIOS) con una sola razón: «No hay cambios desde la base
5bda4c65cb222a23ca044f52432a6fa1376a6dad: nada que revisar».

Causa: el `base.txt` del estado restaurado apunta al HEAD (5bda4c6, el commit del constructor),
pero la base que declara el plan es `origin/develop` = 545ad26. Con el árbol limpio el diff
contra esa base es vacío, así que la compuerta se detiene antes de mirar la evidencia. No es un
defecto del trabajo: el diff contra 545ad26 son los 4 archivos previstos.

Con la base del plan, la misma compuerta (`comprobar-entrega.sh`, de solo lectura) devuelve los
tres motivos de `revision-1.md`:

1. **exit 2 — comando malformado.** El `cmd=` de esa marca termina en una comilla simple sin
   cerrar (`...nuevo-requerimiento.blade.php'`). `bash -c` lo rechaza con «EOF inesperado
   mientras se buscaba un '» coincidente» → 2, siempre. Ese par no puede quedar en verde: la
   evidencia es de solo anexar y la llave del par es el texto exacto del comando.
2. **exit 127 — PHPStan inexistente.** `carga-segura av-ley-phpstan -- ./vendor/bin/phpstan
   analyse`: este repo no tiene PHPStan (no está en `composer.json`, no hay `phpstan.neon`, y el
   checkout principal tampoco lo tiene). El plan sellado lo sacó de su lista de verificaciones
   porque instalarlo está fuera de alcance; la línea roja es un resto del plan anterior a la
   corrección.
3. **exit 1 — barrido que incluye `CHANGELOG.md`.** Falla porque la entrada del CHANGELOG que el
   plan manda insertar cita a propósito la frase reemplazada (`CHANGELOG.md:8`). El plan lo
   anticipa: «el barrido no mira CHANGELOG.md, porque su entrada cita a propósito la frase vieja».

Motivos 1 y 2 no se pueden limpiar dentro de este slug. El motivo 3 se puede (basta con que el
CHANGELOG no cite la frase), pero el plan sellado —re-sellado por el arquitecto, y con la entrada
del CHANGELOG literal— manda lo contrario, y la entrada literal ya fue revisada y aprobada por un
modelo en el slug `ley-19628b` (`revision-1.md`, «CHANGELOG.md:5-11 tiene la sección `### Cambiado`
exacta»). Cambiarla ahora invalidaría esa aprobación sin cerrar este carril.

## Verificaciones corridas (vivas, con `verificar.sh`)

- Barrido final del plan sellado (sin `CHANGELOG.md`): **exit 0**.
- Barrido con `CHANGELOG.md` (motivo 3): **exit 1**, salida `CHANGELOG.md:8`.
- Comando malformado (motivo 1): **exit 2**, «EOF inesperado ... '» coincidente».
- PHPStan (motivo 2): **exit 127**, `./vendor/bin/phpstan` no existe.

## Cómo se cierra

El trabajo ya está aprobado: el arquitecto creó el slug `ley-19628b` (mismo plan corregido:
barrido sin `CHANGELOG.md` y `php -l` en vez de PHPStan), con evidencia limpia de solo verdes y
`revision-1.md` = **VEREDICTO: APROBADO** (revisión de modelo). Ese slug es el que cierra el
carril; `ley-19628` no puede pasar la compuerta porque su evidencia es de solo anexar y arrastra
tres rojos que ya no están en el plan, uno de ellos con un comando imposible de dejar en verde.

Para poder re-revisar `ley-19628b` (o `ley-19628`) hace falta que el arquitecto devuelva
`base.txt` a `545ad26` (la base que declara el plan) en el estado del slug: el restaurado trae
`5bda4c6` (HEAD) y con el árbol limpio `revisar` responde «nada que revisar» antes de mirar la
evidencia. Con la base correcta, `ley-19628b` vuelve a revisarse con el diff completo de los
4 archivos.
