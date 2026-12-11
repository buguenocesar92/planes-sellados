# hefesto-scaffold — nucleo-comun-r9 (r9, r9b, r9c), cierre de la revisión de Codex sobre #212 (4-dic)

Rama `feature/nucleo-comun-r2` (PR #212). Zona sensible: tenant y PII.

## Origen
Codex revisó en solo lectura todo el código propio de #212 hasta 31e5cb19 (carriles r2 a r7). Respondió `REVISION: CAMBIOS` a las 10:58, con 6 hallazgos, todos confirmados contra el código:
1. Una transición sobre una fila de otro tenant la modificaba y dejaba su historial en el tenant equivocado.
2. El outbox no ejecutaba los handlers con el tenant del mensaje.
3. Un mensaje sin handler se marcaba como entregado.
4. Las excepciones del índice ciego llevaban el RUT o el teléfono.
5. El correo normalizado conservaba los espacios internos.
6. El fixture de búsqueda guardaba la PII sin cifrar.

## Corrección (4 commits)
- `bde7e04a` outbox:
  - cada handler corre con `TenantDelMensaje` y el resolutor anterior vuelve en un `finally`;
  - un mensaje sin handler cuenta como intento fallido.
- `e0a5d5de` índice ciego:
  - mensajes de error fijos;
  - el error de RUT ya no encadena la excepción previa;
  - el correo se normaliza sin ningún espacio;
  - UTF-8 inválido se rechaza.
- `986ff605` fixture: el RUT y el correo van con `CifradoCast`, y el test descifra la fila cruda.
- `db0d6677` `PerteneceATenant`:
  - `updating` y `deleting` lanzan `TenantAjeno` si la fila es de otro tenant, si no hay tenant resuelto o si la fila se trajo sin `tenant_id`;
  - la transición sobre una fila ajena se revierte sin historial y sin despachar `StateTransitioned`.

## Proceso
- Crítica de Codex de cada plan (excepción de Brain, agy sin sesión, 4-dic). Las objeciones se incorporaron o se declararon fuera de alcance con su motivo.
- Construyó Codex por la opción B: escribe solo código en `workspace-write`, y el script corre los `verificar.sh` y commitea.
- **r9:** el PHPStan del pre-commit rechazó `?string` en `TenantDelMensaje`, que pedía el plan (error del plan). El trabajo quedó apartado en `_planes/apartado-comun-r9-t1.diff`.
- **r9b:** T1 a T3 en verde y commiteadas. El rojo de T4 lo rechazó su propio comando, porque fallaba por `blind_index_key_missing`: el plan no configuraba la clave del índice en `TenantTest` (error del plan). Apartado en `_planes/apartado-comun-r9b-t4.diff`.
- **r9c:** T4 en verde.
- **Incidentes del driver (no del plan):**
  - el índice del mensaje de commit era por número de tarea;
  - el paso 0 solo se buscaba en la tarea 1, así que el de r9c no corrió antes de construir.

  Los dos están corregidos. A pedido del revisor (ronda 2), el bloque del paso 0 de r9c se anexó después; lo que respalda el commit es el CI de GitHub.

## Auditoría (a–e)
- a) Los `verificacion.txt` de r9, r9b y r9c son idénticos a sus espejos y no hay bloques abiertos.
- b) Cada rojo falla por su motivo: comprueba los nombres de los casos y las aserciones, y descarta fallos de infraestructura. El verde final de comun da 98 casos y 0 fallos.
- c) PHPStan `[OK]` y Pint en 0. Los escáneres no tienen hallazgos altos.
- d) El diff `aed9a113..db0d6677` toca 10 archivos, todos dentro de las rutas del plan.
- e) No hay `CARGA_MAX`, Docker, `--no-verify` ni atribución a IA.

## Revisiones (construyó Codex, así que revisa Claude)
- T1 a T3 (r9b): **Opus**, en solo lectura, con `REVISION: APROBADO` (`revision-opus-r9b/revision-opus.txt`). No bloquea: `alRecibir` perdió su `@param callable(MensajeOutbox): void` (`Outbox.php:59`).
- T4 (r9c): arnés con `ARQUITECTO_CADENA=claude,claude-api` y `ARQ_REPLAN_AUTO=0`, que usó **Sonnet**. Ronda 1: CAMBIOS (CI interrumpido, porque la revisión se lanzó antes de que terminara). Ronda 2: CAMBIOS (faltaba el bloque del paso 0). Ronda 3: **APROBADO**.
- Cierre de Codex sobre #212 (`revision-codex-212b`): **APROBADO**. Codex comprobó cada uno de los 6 hallazgos; corrió 51 tests con 120 aserciones.
- CI de `db0d6677`: 16 checks en verde.

## Fuera de alcance (declarado en el plan)
- El paquete `hefesto-php` (`newModelQuery`).
- Escrituras masivas con `withoutGlobalScopes`, y `saveQuietly`, `updateQuietly` y `deleteQuietly`. Van al carril `comun-tenant-update-masivo`.
- Eventos after-commit de una transacción externa a la entrega del outbox.
- El texto de `ultimo_error` del outbox.

## Pendiente
- Un rN para el `@param` de `alRecibir`.
