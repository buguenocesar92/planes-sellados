# Importadores y rescate: estado al pausar Hefesto (3-dic, dev-cf, sesión dev-5e)

Pausa por orden de César: la cuota de Claude queda para seguridad e inventario. Se retoma cuando avise Brain.

## #141 (scaffold import)
- El r2 está APROBADO: Codex provisional, confirmado por Opus. La post hoc de Gemini dio 9 objeciones, ninguna real; no va rN (ver el informe hefesto-scaffold-import-fixture-veterinaria.md).
- Falta: el merge de #184 (dev-da), luego merge de develop, push, el final remoto (con los jobs obligatorios por nombre y ModulosPortablesTest ejecutado y en pass en el log de «Pint + Pest») y pedirle el merge a dev-8e. Actions sigue bloqueado por facturación.

## Rescate (worktree ~/ai-worktrees/hefesto-rescate-extraccion), todo BORRADOR y sin sellar
- Último commit: WIP con las correcciones a medias del compose y del 4B. Un subagente se cortó mientras corregía.
- Pendiente en compose, 4B e import-token (~/ai-worktrees/hefesto-import, d1655440):
  - aplicar las objeciones de la crítica de opus (scratchpad critica-*.txt de la sesión, copiadas abajo por ruta);
  - agregar `## Datos de cliente: no`;
  - quitar `core.hooksPath=/dev/null` (el 4A ya está corregido en dba77e7d);
  - el final remoto con los jobs obligatorios por nombre;
  - en import-token, la máscara `0o7137`.
- Contrato con infra (dev-78), acordado y pendiente de escribir en el compose (le prometí un commit único con los sha256, que no deberían cambiar):
  1. grupo_token: uid 10001 o gid 10010 en `user` de un tercero;
  2. token_otro_servicio: rutas con //, /./ o /..; volumes_from (también en el par); secrets, configs o volúmenes de nivel superior que apunten al token; pid/ipc en host, service: o container: (también en el par);
  3. network_mode: service:/container: o cualquier network_mode ≠ none en un tercero;
  4. renderizado: se acepta `external: false`;
  5. motivo nuevo `nombre_proyecto` AL FINAL (en fuente empieza con `${ISLA_SLUG`; en renderizado es igual a proyecto; solo para el compose completo).
- Después: criticar con flock (copilot,deepseek, o gemini cuando vuelva) → sellar después de que se apruebe el carril 3 de dev-78 → constructor Codex (zona sensible) → revisa Gemini.
- Decisiones ya tomadas: 7 días de datos_inconsistentes (César, 3-dic, en el plan 32850971); red_interna activa; token rotable.

## Críticas de opus guardadas
Las copias de /tmp/claude-1000/.../scratchpad/critica-{rescate-compose-extract-ir,rescate-plan-mapeo,import-token-archivo}.txt están en criticas-opus-20261203/, junto a este archivo.

## Sin cerrar
- nucleo-importador espera el comun de dev-a3.
- Sesiones marcadas: hefesto-importador, hefesto-rescate-extraccion, hefesto-import-r2 (soltarlas al cerrar).
