# seg-tel-lab-r1 — Modo laboratorio de la telefonía 1511 (release 3b)

Worktree `/home/cesar/ai-worktrees/seg-tel-lab`, rama `feature/telefonia-modo-laboratorio`, base = HEAD actual: `feature/telefonia-1511` con F1-F3, F5a y el laboratorio WebRTC. Sin push: lo hace el arquitecto.

## Objetivo (decisión de César, vía dev-ec, 1-dic)

La Sala de producción recibe llamadas del Asterisk de laboratorio del Xeon por Tailscale, solo para la prueba:
- las llamadas vienen únicamente de los anexos de laboratorio (`999`, `999-cesar`, `101web`);
- las llamadas y los incidentes que nacen de ellas quedan marcados como prueba y se purgan;
- la transcripción solo se acepta para llamadas de prueba;
- grabar queda siempre en false.

Nada se enciende con este plan: el interruptor nace apagado.

## Diagnóstico (archivo:línea sobre la base)

- **Origen.**
  - `infra/asterisk/templates/extensions.conf.tpl` arma `ORIGEN=${FILTER(0-9+,${CALLERID(num)})}` y `scripts/asterisk-hook.sh:21` vuelve a filtrar dígitos. Así, `999-cesar` y `101web` se pierden (quedan como `999` y `101`).
  - Además, una llamada del troncal (`[from-gtd]`) puede traer un CALLERID `999` falso. El único identificador fiable es el **endpoint PJSIP** del contexto `[from-lab]`: `${CHANNEL(endpoint)}`.
- **Hook.**
  - `app/Http/Controllers/Telefonia1511Controller.php:104-116` valida `call_id`, `telefono_origen`, `destino`, `duracion`, `estado_marcacion` y `segundos_hablados`. No hay campo de anexo.
  - `app/Services/Telefonia/RegistrarEventoDeLlamada.php:47`: `evento()` hace `firstOrCreate` por `call_id`; `contestada()` y `finalizar()` pasan por `evento()` (`:85`, `:130`).
  - `Llamada1511::booted` (`:107`) normaliza `telefono_origen` y anula lo que no es un número real. Por eso la decisión de prueba se toma **antes** de guardar, con el anexo.
- **Tablas.**
  - `llamadas_1511`: migración `2026_11_30_160000_crear_llamadas_1511.php:33-68`.
  - `transcripciones_1511.llamada_1511_id` tiene `cascadeOnDelete`.
  - `incidentes` no tiene ninguna marca de prueba. Usa SoftDeletes (`Incidente.php:87`).
- **Alta desde la llamada.** `app/Services/Despacho/RegistroDeIncidenteEnSala.php`:
  - `:125`: comprobación previa de la llamada;
  - `:142`: `Incidente::create`;
  - `:175-184`: vincula `llamadas_1511.incidente_id` en la misma transacción.
- **Transcripción.** `TranscripcionDeLlamadaController.php:39` busca la llamada por `call_id` y responde un 404 único.
- **Grabar.** `AjustesDeTelefonia.php:462` fija `'grabar_llamadas' => false` en el saneo.
- **Purgas existentes.**
  - `PurgarLlamadas1511.php:26` y `PurgarTranscripcionesDeLlamadas.php:20`;
  - horarios en `routes/console.php:215` y `:260`.
- **Conteos de incidentes**, de donde hay que excluir los de prueba:
  - `app/Services/Reportes/`: `ReporteDiarioJefatura.php`, `TableroDeGestion.php`, `ResumenOperacion.php`, `Tendencias.php`, `TiemposDeReaccion.php`, `ExportarHistorico.php`;
  - `app/Filament/Widgets/`: `ResumenDeHoy.php`, `ResumenOperativo.php`, `AlertasDeLaSala.php`;
  - `app/Support/Mapa/`: `CeldasDeCalor.php`, `DatosDelMapa.php`;
  - `app/Services/Telefonia/HistorialDelNumero.php:104`.
- **Configuración.** `config/telefonia.php:38-42` define `hmac_secreto` y `redes_permitidas` (`TELEFONIA_REDES`). Los helpers disponibles son `VariableDeEntorno::interruptor` y `VariableDeEntorno::lista` (`app/Support/VariableDeEntorno.php:28`, `:94`).

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No, porque basta un scope local y una clase de política pequeña; un patrón agregaría indirección sin variantes que intercambiar.
- La exclusión de pruebas es un **scope local de Eloquent** (`reales()`), que se aplica explícitamente en cada consulta. Un global scope escondería los incidentes de prueba también a la Sala, que sí debe verlos durante la prueba.
- La decisión de aceptar un evento queda en **una** clase pequeña (`PoliticaDeOrigenDeLlamada`), que la usan los tres endpoints. Es extraer una función, no un patrón.

## Tarea 1 — Asterisk manda el anexo de origen, que no se puede falsificar desde el troncal

1. **Dialplan.**
   - En `[from-lab]`, antes de la lógica común, `Set(ANEXO=${FILTER(A-Za-z0-9-,${CHANNEL(endpoint)})})`.
   - En `[from-gtd]`, `Set(ANEXO=)`, vacío explícito. El CALLERID **nunca** alimenta `ANEXO`.
2. **Hook.**
   - `asterisk-hook.sh` recibe `ANEXO` en sus tres usos (evento, contestada y finalizar). Como **último** argumento opcional, para no romper las firmas existentes.
   - Lo vuelve a filtrar con `tr -cd 'A-Za-z0-9-'`, lo corta a 32 caracteres y lo agrega al JSON como `anexo_origen`. Si queda vacío, manda `null` con `jq`, no la cadena vacía.
   - La firma (`lib-firma.sh`) no cambia: el campo viaja dentro del cuerpo firmado.

**Tests bats:**
- `dialplan.bats`: el contexto `from-lab` toma `ANEXO` de `CHANNEL(endpoint)`, y `from-gtd` lo deja vacío y no lo deriva de `CALLERID`.
- `hook.bats`, con un envoltorio de `curl` que guarda el cuerpo:
  - `anexo_origen` es `"999-cesar"` cuando se pasa `999-cesar`;
  - `"101web"` con `101web`;
  - un valor con `;rm -rf` queda filtrado;
  - vacío da `null`.

Rojo primero: `verificar.sh seg-tel-lab-r1 1 --rojo 'bats infra/asterisk/tests'`.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-tel-lab-r1 1 [--rojo] 'bats infra/asterisk/tests'`

Commit: `feat(asterisk): el hook manda el anexo de origen tomado del endpoint del laboratorio, nunca del callerid`.

## Tarea 2 — Interruptor del modo laboratorio y llamadas de prueba

1. **Configuración** (`config/telefonia.php`):
   - `'modo_laboratorio' => VariableDeEntorno::interruptor(env('TELEFONIA_MODO_LABORATORIO'), false)`;
   - `'anexos_laboratorio' => VariableDeEntorno::lista(env('TELEFONIA_ANEXOS_LAB'), [])`;
   - un docblock que diga qué hace cada uno y que encenderlo en producción es una decisión de César.
2. **Migración aditiva:** `llamadas_1511.es_prueba` boolean, default false, indexada. Agregarla al cast y a `$fillable` del modelo.
3. **Validación del controlador:** `anexo_origen` es `nullable|string|max:32|regex:/^[A-Za-z0-9-]+$/`.
4. **Nueva clase `App\Support\Telefonia\PoliticaDeOrigenDeLlamada`**, con `decidir(?string $anexo): ?bool`. Devuelve:
   - `false` si el modo está apagado: la llamada es real, como hoy;
   - `true` si el modo está encendido y el anexo está en `anexos_laboratorio`, con comparación exacta y sensible a mayúsculas;
   - `null`, que significa rechazar, si el modo está encendido y el anexo falta o no está en la lista. Con la lista vacía y el modo encendido rechaza todo: falla cerrada.
5. **En los tres endpoints** (`evento`, `contestada`, `finalizar`), antes de tocar la base:
   - con `null`, responder **403** con el mismo cuerpo y formato que los demás 403 de `VerifyTelefoniaHmac` y `Log::warning('telefonia.origen_rechazado', ['call_id_hash' => hash('sha256', $callId)])`, sin el número ni el anexo;
   - con `true`, la llamada se crea con `es_prueba = true`;
   - en `contestada` y `finalizar` en modo encendido, si la llamada ya existe con `es_prueba = false`, también 403. Una llamada real nunca se convierte en prueba, ni al revés.
   - `es_prueba` nunca se cambia después de crear la llamada.

**Tests:** en un archivo nuevo, `tests/Feature/Telefonia/ModoLaboratorioTest.php`, usando el helper de firma de `ApiFirmadaDeTelefoniaTest.php:62-72` (copiado o extraído a un helper compartido sin cambiar su comportamiento):
- modo apagado: el evento sin `anexo_origen` crea una llamada real (como hoy) y el evento con `anexo_origen=999` también la crea real;
- modo encendido con lista `999,999-cesar,101web`:
  - `999-cesar` crea una llamada con `es_prueba=true`;
  - `101web` también;
  - `102` da 403 y no crea nada;
  - sin anexo da 403;
  - `999-CESAR` da 403;
- modo encendido con lista vacía: 403;
- `contestada` en modo encendido sobre una llamada real ya existente da 403 y no cambia nada;
- el log del rechazo no contiene el teléfono ni el anexo;
- firma inválida con un anexo válido sigue dando el 403 del HMAC: la política no reemplaza a la firma.

Verificación: `verificar.sh seg-tel-lab-r1 2 [--rojo] '~/bin/carga-segura seg-tel-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-tel-lab tests/Feature/Telefonia tests/Unit/MigracionesAditivasTest.php'`

Commit: `feat(telefonia): modo laboratorio que solo acepta anexos de prueba y marca sus llamadas`.

## Tarea 3 — Incidentes de prueba fuera de los conteos

1. **Migración aditiva:** `incidentes.es_prueba` boolean, default false, indexada. Agregarla al cast del modelo, pero **no** a `$fillable`: se asigna explícitamente.
2. **`RegistroDeIncidenteEnSala`:** si la llamada vinculada (la que se lee en `:125`) tiene `es_prueba=true`, el incidente se crea con `es_prueba=true` dentro de la misma transacción. Sin llamada, o con llamada real, queda en false. El cliente **no** puede mandar `es_prueba`: no está en `RegistroDeIncidenteData`.
3. **Scope `Incidente::scopeReales($q)`:** `where('incidentes.es_prueba', false)`. Aplicarlo en cada consulta de conteo, listado o exportación de los archivos de Reportes, Widgets, Mapa y `HistorialDelNumero` del diagnóstico. **No** aplicarlo en la Sala, la ficha ni `IncidenteResource`: durante la prueba César tiene que ver su incidente.

**Tests:**
- alta desde una llamada de prueba deja `es_prueba=true`, y alta desde una llamada real o sin llamada deja false;
- un `es_prueba` enviado en la petición del alta se ignora;
- **por cada servicio o clase de la lista**, un test que siembre un incidente real y uno de prueba en el mismo rango y compruebe que solo se cuenta el real. Basta un test por clase y se pueden agrupar en un dataset.

Verificación: `verificar.sh seg-tel-lab-r1 3 [--rojo] '~/bin/carga-segura seg-tel-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-tel-lab tests/Feature/Telefonia tests/Feature/Reportes tests/Feature/Despacho tests/Unit/MigracionesAditivasTest.php'`

Commit: `feat(incidentes): los incidentes nacidos de una llamada de prueba se marcan y quedan fuera de reportes, mapa y estadísticas`.

## Tarea 4 — Transcripción solo para pruebas, grabar siempre apagado

1. **`TranscripcionDeLlamadaController`:** si la llamada encontrada tiene `es_prueba=false`, responde el **mismo 404 único** que ya usa y no guarda nada. Esto vale aunque `transcribir_llamadas` esté encendido.
2. **Grabar:** un test que deja crudo `grabar_llamadas=true` en el ajuste `telefonia.1511`, enciende el modo laboratorio y comprueba que `AjustesDeTelefonia::grabarLlamadas()` sigue en false y que el horario del laboratorio no publica grabar en true.

**Tests:**
- transcripción para una llamada real con `transcribir_llamadas` encendido da 404 y no deja filas;
- para una llamada de prueba da el comportamiento actual: guarda y emite el evento;
- el caso de grabar descrito arriba.

Verificación: la misma de la Tarea 2 con el número 4.

Commit: `fix(telefonia): la transcripción solo se acepta para llamadas de prueba y grabar sigue forzado a false`.

## Tarea 5 — Purga de las pruebas

1. **Nuevo comando `telefonia:purgar-pruebas {--antes-de-horas=0}`:**
   - borra (`delete`) las llamadas con `es_prueba=true` terminadas, es decir con `finalizada_en` no nulo y anterior a ahora menos las horas indicadas. Sus transcripciones caen por la cascada;
   - **antes**, en la misma transacción, hace `forceDelete` de los incidentes que cumplan **las dos** condiciones: `es_prueba=true` **y** vinculados a una de esas llamadas de prueba;
   - si el `forceDelete` choca con una FK sin cascada, el comando falla entero (rollback) y lo informa. No deja la mitad;
   - imprime solo los conteos.
2. **Horario:** `routes/console.php`, `dailyAt('01:35')` con `--antes-de-horas=24`, `withoutOverlapping(60)`, `monitorName` y `graceTimeInMinutes(60)`, como los vecinos de `:215` y `:260`.

**Tests:**
- borra la llamada de prueba terminada, su transcripción y su incidente de prueba, incluso si el incidente tiene notas;
- **un incidente real (`es_prueba=false`) vinculado a una llamada de prueba nunca se borra**: queda, y su vínculo pasa a null por el `nullOnDelete`;
- un incidente con `es_prueba=true` que no está vinculado a ninguna llamada de prueba no se borra;
- una llamada real nunca se borra;
- una llamada de prueba sin terminar no se borra;
- `--antes-de-horas=24` respeta el corte;
- el horario existe en `Schedule`.

Verificación: la misma de la Tarea 3 con el número 5.

Commit: `feat(telefonia): purga de llamadas e incidentes de prueba, manual y diaria`.

## Tarea 6 — Documentación

1. En `docs/DESPLIEGUE.md`, una sección «Modo laboratorio de la telefonía (prueba en producción)». Debe incluir:
   - las variables `TELEFONIA_MODO_LABORATORIO`, `TELEFONIA_ANEXOS_LAB=999,999-cesar,101web`, `TELEFONIA_REDES=100.88.136.51/32` y `TELEFONIA_HMAC_SECRETO`, esta última sin valor;
   - que encenderlo es decisión de César;
   - el comando de purga para el final de la prueba;
   - que grabar sigue apagado y que la transcripción solo actúa sobre llamadas de prueba.
2. Una entrada en `CHANGELOG.md`.
3. Si el README trae un conteo «(N+ pruebas)», actualizarlo al conteo real con el comando de `DocumentacionAlDiaTest`.

Verificación: `verificar.sh seg-tel-lab-r1 6 '~/bin/carga-segura seg-tel-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-tel-lab tests/Feature/DocumentacionAlDiaTest.php'`

Commit: `docs(telefonia): cómo encender, probar y purgar el modo laboratorio`.

## Verificación final

- `verificar.sh seg-tel-lab-r1 final 'bats infra/asterisk/tests'`
- `verificar.sh seg-tel-lab-r1 final '~/bin/carga-segura seg-tel-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-tel-lab tests/Feature/Telefonia tests/Feature/Reportes tests/Feature/Despacho tests/Feature/DocumentacionAlDiaTest.php tests/Unit'`
- `verificar.sh seg-tel-lab-r1 final '~/bin/carga-segura seg-tel-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-tel-lab-r1 final 'red-team-fuzzer .'`
- `verificar.sh seg-tel-lab-r1 final 'universal-pattern-detector --with-semgrep .'`

Reglas:
- Comandos en primer plano.
- Repetir un comando fallido **idéntico**.
- **Nunca** editar `verificacion.txt` a mano.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Nada sin commitear fuera de `.superpowers/`.
- Las migraciones son **solo aditivas**: sin `dropIndex`, `dropColumn` ni `change`.
- **Nunca** levantar ni tocar `asterisk-1511`, `asterisk-f5` ni ningún contenedor.
- No leer `.env`, `infra/asterisk/.env` ni `local/pjsip_local.conf`.

## Fuera de alcance

F5b (la vista de la transcripción en la Sala), la UI del panel, encender el modo, `sops`, push, PR y merge.

## Crítica del plan

Diseño acordado con dev-ec (por César). Se sella con ARQ_CRITICA_PLAN=0; revisa Opus y Codex confirma (zona sensible: hook firmado, borrado de datos).

PLAN_LISTO
