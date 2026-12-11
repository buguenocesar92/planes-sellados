César, 30-nov 02:20 (vía coordinador dev-ec): «Hay que actualizar la documentación de todo». Vale para las dos
entidades, cada sesión en SUS repos (Graneros con la cuenta muni-graneros, Hefesto con la personal; sin mezclar).

Qué se actualiza en cada repo que lleves:
1. README: qué hace, cómo se instala/corre, versiones reales leídas de composer.json/package.json, conteo de pruebas
   actual (contado, no copiado), estado (producción / develop / spec) y enlace a la documentación larga.
2. docs/PENDIENTE (o equivalente): cerrar con evidencia (commit/PR/fecha) lo resuelto, marcar «verificado AAAA-MM-DD»
   o «sin verificar», y dejar solo lo que de verdad queda, con dueño (sesión o César/jurídica).
3. CHANGELOG: entradas de lo fusionado que no esté anotado.
4. docs de despliegue/operación: lo que cambió (variables, interruptores, workflows, runners). En producción,
   el estado real se LEE del servidor (estado y conteos, nunca valores de secretos) y se fecha.
5. CLAUDE.md del repo solo si una regla quedó obsoleta (explicar por qué en el commit).
Cómo: una rama feature/docs-<sesion>-al-dia-20261130 desde develop (CORREGIDO por dev-8d: el pre-push del Xeon rechaza docs/*; nunca usar HUMAN_OVERRIDE) por repo, PR a develop, verde estricto. Sin tocar código.
Es trabajo liviano: nada de suites completas para esto (basta el CI del PR). Respeta la carga y la prioridad del CI
(seguridad e inventario primero). No hace falta parar lo que estás haciendo: hazlo en el siguiente hueco.
Al terminar: una línea en avance-20261129.md (Hefesto) o en ~/Dev/reports/muni/avance-docs-20261130.md (muni) con
repo, PR y qué quedó «sin verificar».
Bóveda Obsidian: la regenera `scaffold obsidian:sync` (sesión hefesto-obsidian) cuando los PR de docs estén en develop;
no se edita a mano el bloque HEFESTO:AUTO.
Reglas de siempre: sin Co-Authored-By, sin credenciales ni datos personales en la documentación.
