La implementación coincide con el plan, pero falta la evidencia del Paso 0 en `verificacion.txt`, así que no lo apruebo.

**Lo que está bien:**
- **Código:** el diff de `db0d6677` coincide con lo que pide el plan.
  - `presets/modulos/comun/src/Tenancy/PerteneceATenant.php:57-71`: la guarda va después de la de `TenantInmutable`. Usa `getRawOriginal`, el mensaje es fijo y no lleva tenant ni id, y falla cerrado ante tenant nulo o vacío y ante un `tenant_id` original que no se cargó.
  - `TenantAjeno.php` es `final`, hereda de `ViolacionDeTenant` y tiene su docblock.
  - `packages/hefesto-php` y `RegistrarTransicion.php` no se tocaron. No hay cambios fuera de alcance.
- **Tests:** los 5 casos son los del plan, palabra por palabra, y cada uno configura la clave del índice ciego.
- **Rojo:** 5 fallos, todos por `… not thrown.`, sin `blind_index_key_missing` ni errores de infraestructura. Sale con 1.
- **Verde:** 98 tests sin `failed`, `skipped` ni `incomplete`. Los warnings son el `.env` que no existe en el worktree, como en las rondas anteriores.
- **PHPStan y Pint:** salen con 0.
- **Escáneres:** sin hallazgos altos. El hallazgo medio está en un test y usa bindings.
- **Árbol:** limpio.
- **Revisión anterior:** su único ítem era la verificación de CI interrumpida. Ahora está completa: 16 checks verdes, y solo se saltaron los dos de firma y provenance, que no corren en los PR. Ese ítem queda cerrado.
- **Seguridad:** no hay inyección, IDOR, SSRF ni secretos en el código.

**Cambios:**

1. `.superpowers/minimax/nucleo-comun-r9c/verificacion.txt`: falta el bloque del Paso 0 (plan, líneas 69-76). El plan exige que salga con 0, y el archivo empieza directo con el rojo de la Tarea 4. Sin ese bloque no hay evidencia de que el `core.hooksPath` apuntara a `.githooks` (es decir, de que el commit pasó por el pre-commit) ni de que hubiera una `APP_KEY` exportada. Corrección: anexar el bloque, sin editar lo que ya está, corriendo exactamente:
   `bash $S/verificar.sh nucleo-comun-r9c 4 'test "$(git config --get core.hooksPath)" = .githooks && test -x .githooks/pre-commit && test -n "${APP_KEY:-}" && test -z "$(git status --short)" && git merge-base --is-ancestor 986ff605 HEAD'`
   Tiene que quedar `exit=0`. Si sale otra cosa, escribir `bloqueo.md` con la salida y parar.

VEREDICTO: CAMBIOS
