# MiniMax: subagentes comprobables y aceptación

Anexo documental para el plan maestro, 2026-10-27. No altera planes sellados, el launcher global, cuotas ni protecciones. Describe cómo comprobar la delegación solicitada, en lugar de inferirla de un mensaje. El arquitecto puede utilizar la cadena de respaldo establecida; **el constructor y sus subagentes de implementación deben usar MiniMax**. Si MiniMax falla, no sustituirlo silenciosamente por Claude, Codex o Copilot.

## Proveedor y modelo efectivos

Se leyó `/home/cesar/.local/bin/claude-switch` y se ejecutó su diagnóstico seguro `claude-switch env minimax`. La implementación local (`:11-13,20-21,34-46`) fija la base `https://api.minimax.io/anthropic` y el modelo `${MINIMAX_MODEL:-MiniMax-M3}`. Al momento de consultar, el diagnóstico informó:

```text
ANTHROPIC_MODEL=MiniMax-M3
ANTHROPIC_DEFAULT_OPUS_MODEL=MiniMax-M3
ANTHROPIC_DEFAULT_SONNET_MODEL=MiniMax-M3
ANTHROPIC_DEFAULT_HAIKU_MODEL=MiniMax-M3
CLAUDE_CODE_SUBAGENT_MODEL=MiniMax-M3
CLAUDE_CODE_MAX_CONTEXT_TOKENS=1000000
CLAUDE_CODE_MAX_OUTPUT_TOKENS=128000
ANTHROPIC_BASE_URL=https://api.minimax.io/anthropic
API_TIMEOUT_MS=3000000
CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1
```

El script también confirma que hay autenticación configurada mediante `<set>` y muestra la ruta de su archivo; no se leyó ni se copió la clave. No registrar `env`, `set`, `/proc/*/environ` íntegros ni comandos de autenticación. El diagnóstico de modelo no requiere una llamada facturable al proveedor.

Las etiquetas `opus`, `sonnet` o `haiku` del agente de Claude Code no bastan para atribuir proveedor: el wrapper redirige las tres a MiniMax mediante esas variables. A la inversa, la línea «Iniciando Claude Code con MiniMax» por sí sola tampoco prueba qué modelo contestó. Para cada construcción conservar: invocación del wrapper, base/modelos no secretos del diagnóstico, hora/PID/sesión, modelo efectivo que registren las respuestas de la sesión y resultado de los subagentes. Si una instrucción de agente fija un ID explícito de Claude u otro proveedor, no usarla como constructor MiniMax hasta resolver esa discrepancia.

`MINIMAX_MAX_TURNOS` limita turnos del constructor; las variables de contexto/salida limitan tokens. Ninguna de ellas declara cuántos subagentes o CPUs están disponibles. No convertir `200` turnos o `1000000` tokens en un número de slots.

El aviso `[claude-code:unrecognized_model]` puede ser telemetría de una CLI que desconoce el nombre MiniMax. No diagnosticar agotamiento o rechazo del proveedor solamente por esa línea: comprobar exit code y respuesta API real. Un rechazo real de modelo, autenticación, presupuesto, cuota o transporte sí bloquea la construcción; registrar tipo de error y código, sin valores sensibles ni reintentos infinitos.

## Evidencia de Agent/Task real

Cada ola debe tener una tabla de tareas, con dueño y archivos exclusivos, ANTES de lanzar agentes. Después debe adjuntar evidencia de la herramienta `Agent` o `Task` que realmente se haya utilizado en la versión instalada. Una lista escrita por el modelo diciendo «agente A/B/C» no cuenta.

Campos mínimos por agente:

- ID de sesión principal y del subagente, tool-use ID o vínculo equivalente de la CLI.
- Herramienta real invocada (`Agent`, `Task` o mecanismo equivalente confirmado), tipo de agente y alias/modelo efectivo.
- Inicio/fin, tarea delegada, archivos autorizados, archivos entregados y resultado/error/cancelación.
- Referencia al registro local concreto; el resumen enlaza el registro, no copia prompts completos ni salidas con datos de usuarios.
- SHA/base del worktree y commit que incorporó sus cambios. Si el agente no escribió código, identificar su informe y la decisión del coordinador.

La ubicación usual de las sesiones de esta CLI es `~/.claude/projects/<proyecto>/<sesion>.jsonl`, con subagentes en el árbol `subagents/agent-*.jsonl`. Confirmar la ruta real antes de citarla; no inventar nombres. Leer solo las sesiones de esta tarea. Los logs de texto de `.superpowers/minimax/<slug>/` son útiles para comandos/verificación, pero pueden omitir los eventos de herramientas; si no muestran delegación, contrastar las sesiones JSONL. La ausencia de prueba se registra como «delegación no demostrada», aunque el trabajo producido sea correcto.

Extractor opcional de metadatos de UN registro JSONL conocido, sin imprimir prompts ni contenido de herramientas. Es una ayuda de inspección, no sustituye correlacionar el resultado con la sesión hija:

```python
import json, sys
for linea in open(sys.argv[1]):
    try:
        evento = json.loads(linea)
    except json.JSONDecodeError:
        continue
    mensaje = evento.get('message', {})
    if mensaje.get('role') == 'assistant' and mensaje.get('model'):
        print(json.dumps({'tipo': 'modelo', 'modelo': mensaje['model'],
                          'sesion': evento.get('sessionId')}, ensure_ascii=False))
    bloques = mensaje.get('content', [])
    if not isinstance(bloques, list):
        continue
    for bloque in bloques:
        if not isinstance(bloque, dict):
            continue
        if bloque.get('type') == 'tool_use' and bloque.get('name') in ('Agent', 'Task'):
            entrada = bloque.get('input', {})
            print(json.dumps({'tipo': 'delegacion', 'herramienta': bloque['name'],
                              'id': bloque.get('id'), 'sesion': evento.get('sessionId'),
                              'subtipo': entrada.get('subagent_type'),
                              'modelo_solicitado': entrada.get('model')}, ensure_ascii=False))
        if bloque.get('type') == 'tool_result' and bloque.get('tool_use_id'):
            print(json.dumps({'tipo': 'resultado', 'tool_use_id': bloque['tool_use_id'],
                              'error': bloque.get('is_error', False)}, ensure_ascii=False))
```

Para evitar conclusiones falsas, correlacionar tool-use y resultado, revisar la sesión hija y comprobar si terminó o fue cancelada. No atribuir todos los `tool_result` del extractor a agentes: también aparecerán otras herramientas. La tabla final debe apuntar únicamente a IDs de delegación comprobados.

## Máximo seguro y adaptación a capacidad real

«Máximo de subagentes» significa ocupar la capacidad útil y verificada para tareas independientes. No supone una cifra fija. La sesión de Codex y la CLI MiniMax tienen límites distintos; los cuatro slots del orquestador no prueban que la CLI tenga otros cuatro libres. No inventar una variable de configuración de slots ni una cantidad que la herramienta no exponga.

1. Comprobar procesos existentes y memoria desde el host real. Si `/proc/1/comm` muestra el namespace aislado de Codex, no concluir que el host carece de workers. El launcher de continuación ya exige ejecutarse en el host para su medición.
2. Respetar el umbral de memoria y exclusión de colas que ya tiene el launcher. Ese umbral de inicio no autoriza a multiplicar procesos pesados sin medir memoria durante la ola.
3. Enumerar tareas verdaderamente independientes; si se desconoce la capacidad, empezar con un hijo y medir RSS/MemAvailable/latencia. Aumentar de uno en uno solo mientras haya slots reales y margen. No crear trabajo ficticio para llenar cupos.
4. Serializar `npm ci`, resolución de Composer, builds grandes, escáneres costosos y suites con recursos compartidos cuando su consumo o aislamiento lo requiera. Pueden avanzar en paralelo agentes de lectura y redacción de pruebas con archivos disjuntos.
5. Ante presión de memoria, 429/5xx o saturación, no lanzar más hijos; conservar avances, esperar capacidad y registrar el máximo simultáneo realmente observado. Un hijo cancelado por OOM requiere inspeccionar archivos parciales antes de reintentar.

Roles útiles: investigador de contratos/avisos, autor de pruebas, implementador por módulo de archivos exclusivos y verificador del resultado. El coordinador integra, resuelve conflictos, ejecuta instalaciones y solicita la revisión independiente del arquitecto. Una revisión propia del constructor no equivale a aprobación arquitectónica.

## Archivos, lockfiles y Git

- Un único escritor por `package.json/package-lock.json`, un único escritor por `composer.json/composer.lock` y un único escritor del índice Git de cada worktree. El reparto por archivos se publica en el plan; no basta con pedir «no se pisen».
- Subagentes no cambian de rama, no crean commits, no ejecutan `git add .`, stash, reset ni acciones sobre otros worktrees. El coordinador inspecciona el diff y hace commits de rutas explícitas por tarea.
- Un repo tiene recursos compartidos entre worktrees, como refs/configuración. No suponer que un índice separado vuelve inocuo `git config` o una operación en una rama usada por otro checkout.
- No correr dos gestores de dependencias simultáneamente en el mismo árbol. Los agentes lectores pueden consultar versiones; el coordinador incorpora los resultados y resuelve el lock una sola vez por cambio coherente.
- Si otro proceso cambió HEAD o una ruta asignada, detener esa tarea y diagnosticar, conservando el trabajo. No «limpiar» para volver al estado esperado.

## Pruebas y base de datos aislada

Las pruebas que migran, truncan o siembran datos requieren una conexión creada expresamente para esa ejecución. `APP_ENV=testing` por sí solo no prueba aislamiento.

- Preferir el script aislado existente del repo cuando su contrato ya verifica base/puertos propios; en seguridad-graneros es `tools/dev/test-aislado.sh`. Leerlo antes de invocarlo y conservar el nombre de la base/contenedor que crea.
- Testbench de los paquetes puede usar SQLite `:memory:` cuando sus TestCase lo configuran. Comprobar esa configuración antes de ejecutar; no heredar una conexión de producción desde el shell.
- Cuando el contrato exige MariaDB, usar un contenedor/base exclusivos, nombre no ambiguo de prueba y puerto libre. Verificar host, base y usuario contra los creados antes de permitir `migrate:fresh`, truncados o teardown. No reutilizar una base compartida por otra suite ni un servicio municipal.
- Redis de pruebas requiere instancia propia o prefijo y base estrictamente aislados según el contrato. Nunca `FLUSHALL` contra un Redis compartido. Filesystem, colas y almacenamiento deben apuntar a temporales de la prueba; correo/HTTP externos se aíslan según los tests existentes.
- Credenciales sintéticas no van en argv ni en logs. No leer `.env` originales para «copiar el entorno». Cada suite conoce sus recursos creados y elimina solo esos recursos.

## Aceptación y errores que requieren replan

Cada resultado debe incluir comando exacto, directorio/SHA, exit code real y evidencia. Si hay pipe a tee, conservar `PIPESTATUS[0]` inmediatamente; registrar una suite roja como roja aunque el fallo sea heredado. Comparar casos nominales del baseline cuando corresponda. No añadir tests decorativos que comprueben el texto del cambio en lugar de un contrato útil; reutilizar las suites que ejercen la conducta afectada.

Para auditorías de «cerrar todos los CVE», el gate es consulta válida, exit 0 y total de advisories/paquetes afectados igual a 0 en el inventario completo y el de producción. `--audit-level=high` no demuestra eso cuando quedan moderados. Guardar errores de red/autorización separadamente: una herramienta que no pudo consultar no auditó limpio.

Replan obligatorio: APIs/archivos distintos de la especificación, nueva dependencia que exige engines incompatibles, parche inexistente, una prueba de aceptación imposible, cambios fuera de alcance necesarios o el mismo ítem fallado repetidamente. Escribir `bloqueo.md` con paquete/versión/error/comando y avances conservados; no desactivar tests, auditoría, hooks ni subir el major sin nueva especificación.

Una construcción terminada, commits existentes o salida 0 de la CLI no equivalen a aprobación. Pedir revisión por la skill, resolver CAMBIOS y conservar el veredicto efectivo. Aprobación provisional se mantiene provisional; no publicar ni desplegar por ella. El reporte final debe distinguir arquitectura de construcción y enumerar qué agentes MiniMax reales participaron, cuál fue su máximo simultáneo comprobado y qué validaciones siguen pendientes.
