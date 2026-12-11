# seg-tel-f3 — telefonía 1511 F3: la llamada en la Sala (barra, tarjeta, prellenado y vínculo con el incidente)

Worktree `/home/cesar/ai-worktrees/seg-telefonia`, rama `feature/telefonia-1511`. Base = HEAD actual, que ya trae F1 y F2 y el modal «Registrar incidente». Sin push. Consola Inertia + React + TypeScript: manda la skill `inertia-react-design`. Los tipos TS salen de las Data classes (ya regeneradas en `cbe2fcc0`), nunca escritos a mano. Lleva **parada de diseño con César** antes de integrar. Orden completa: `~/Dev/reports/muni/orden-telefonia-1511-20261130.md`.

## Diagnóstico

- F2 emite en el canal privado `central.telefonia`, autorizado en `routes/channels.php:91` (`view_any_incidente` y no solo emergencias), tres eventos que heredan de `app/Events/Telefonia/EventoDeLlamada1511.php`:
  - `Llamada1511Recibida`;
  - `Llamada1511Contestada`;
  - `Llamada1511Finalizada`.

  El payload es `App\Data\Telefonia\Llamada1511Data` (`id`, `estado`, `estado_label`, `destino_enrutado`, `modo_enrutamiento`, `telefono_enmascarado`, tiempos, `duracion_segundos`, `segundos_hablados` e `historial`). El número completo **no** viaja por el canal.
- **Historial:** `App\Services\Telefonia\HistorialDelNumero` y `App\Data\Telefonia\HistorialDeNumeroData`.
- **La Sala:**
  - `resources/js/consola/pages/Sala.tsx`;
  - el modal `resources/js/consola/components/sala/ModalDeRegistro.tsx` («Registrar incidente», canal por defecto «Llamada»);
  - la conexión en vivo en `resources/js/consola/sala/useSalaEnVivo.ts`, con `echo.private`;
  - el store en `resources/js/consola/sala/store.ts`.
- **Prellenado:** el modal necesita el **número completo** para prellenar el teléfono del informante, pero el canal lo trae enmascarado. Hace falta un endpoint autenticado de la consola que entregue el número de **una** llamada a quien opera la sala, con bitácora del acceso.
- **Pedir ubicación:** ya existe en Filament (`IncidentesTable.php:1375-1398`, `GestorEnlacesUbicacion`). En esta fase el botón solo aparece una vez creado el incidente, y abre el flujo existente si hay ruta en la consola. Si no la hay, se muestra deshabilitado con «próximamente» y queda anotado (carril C).

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: se reutilizan el hook de conexión en vivo, el store y el modal que ya existen.

## Tarea 1 — Backend de la consola: número completo con permiso y vínculo con el incidente

1. **`GET /consola/sala/llamadas/{llamada}`:**
   - policy: el mismo permiso que el canal (`view_any_incidente` y no solo emergencias);
   - throttle `consola`;
   - devuelve `Llamada1511Data` más `telefono_origen` completo y el historial;
   - deja **bitácora** sin el número: `activity('telefonia')->log('numero_consultado')` con el id de la llamada y el usuario;
   - nombre de ruta en la lista blanca de `config/ziggy.php`.
2. **Vínculo:** el alta de «Registrar incidente» acepta un `llamada_id` opcional, que es un ULID existente. Al crear el incidente se fija `llamadas_1511.incidente_id` en la misma transacción y se deja una entrada en la bitácora del incidente («registrado desde la llamada 1511»).
   - Si la llamada ya tiene incidente → 409 legible.
   - Si no existe → 422.
3. **Tests (Pest, `tests/Feature/Telefonia/`):**
   - quien no tiene permiso recibe 403, y se prueba el IDOR del endpoint;
   - el número completo solo llega con permiso, y la bitácora queda sin el número;
   - registrar con `llamada_id` vincula y deja la entrada;
   - una segunda vinculación da 409;
   - un id inexistente da 422;
   - el endpoint está en Ziggy y tiene policy, por lo que pasa `ConsolaExigeAutorizacionTest`.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-tel-f3 1 [--rojo] '~/bin/carga-segura seg-tel-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-telefonia tests/Feature/Telefonia tests/Feature/Consola'`

Commit: `feat(telefonia): la consola obtiene el número completo con permiso y vincula la llamada al incidente`.

## Tarea 2 — UI: barra de llamada entrante y tarjeta de la llamada

1. **Hook `useLlamadas1511`:** escucha `central.telefonia` (los tres eventos, con los nombres de `broadcastAs` si existen o la clase) y mantiene la lista de llamadas activas y recientes en el store.
2. **`BarraLlamadaEntrante`:**
   - aparece arriba con la llamada que está timbrando: número enmascarado, «Sala 101» o «Guardia 102» y un contador de segundos;
   - **no interrumpe** un modal abierto: si hay un modal, se muestra igual pero no roba el foco;
   - región `aria-live="polite"`;
   - acción «Registrar desde esta llamada».
3. **`TarjetaLlamada1511`** en la lista de la sala:
   - estado (timbrando, contestada o finalizada) con texto, nunca solo color;
   - duración y segundos hablados;
   - **avisos previos del mismo número** (historial);
   - «Copiar dirección anterior», si el historial la trae;
   - «Registrar incidente», que abre el modal **prellenado**;
   - «Pedir ubicación», según el diagnóstico.
4. **Prellenado del modal** con canal «Llamada», teléfono del informante (pedido al endpoint de la Tarea 1 **solo** al abrir el modal) y `llamada_id`.
   - El borrador local sigue **sin** guardar teléfono ni nombre (decisión de César).
   - Al guardar, el incidente queda vinculado.
5. **Accesibilidad (WCAG 2.2 AA) y temas:** claro y oscuro, foco visible, objetivos táctiles de 44 px y teclado completo.
6. **Tests (Vitest):**
   - el hook agrega, actualiza y finaliza por id, y un evento atrasado no hace retroceder el estado;
   - la barra aparece al timbrar y se va al contestar o finalizar, y no roba el foco con un modal abierto;
   - la tarjeta muestra el estado en texto y el historial;
   - «Registrar desde esta llamada» abre el modal con canal Llamada y pide el número **solo** entonces;
   - el borrador no guarda el teléfono;
   - el envío lleva `llamada_id`.

Verificación:
- `verificar.sh seg-tel-f3 2 [--rojo] '~/bin/carga-segura seg-tel-vitest -- npx vitest run resources/js/consola'`
- `verificar.sh seg-tel-f3 2 '~/bin/carga-segura seg-tel-tsc -- npx tsc --noEmit'`

Commit: `feat(sala): llamada entrante del 1511 en la sala, con historial del número y registro prellenado`.

## Tarea 3 — Docs y CHANGELOG

- `CHANGELOG.md` en «Sin publicar → Agregado».
- Guía corta para operadores en la ayuda de la sala, si existe: `grep -rln "Ayuda" resources/js/consola/components/sala`.

Verificación: `verificar.sh seg-tel-f3 3 '~/bin/carga-segura seg-tel-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-telefonia tests/Feature/DocumentacionAlDiaTest.php'`

Commit: `docs(telefonia): la llamada del 1511 en la sala (F3)`.

## Verificación final

- `verificar.sh seg-tel-f3 final '<Pest de la Tarea 1>'`
- `verificar.sh seg-tel-f3 final '<Vitest de la Tarea 2>'`
- `verificar.sh seg-tel-f3 final '~/bin/carga-segura seg-tel-tsc -- npx tsc --noEmit'`
- `verificar.sh seg-tel-f3 final '~/bin/carga-segura seg-tel-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-tel-f3 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano. Repetir un comando fallido **idéntico**. Una corrida en rojo se registra **solo** con `--rojo`. Citar solo archivos que existan. Sin vendor o sin node_modules, usar `composer install` y `npm ci` por `carga-segura`.

## Fuera de alcance

Transcripción (F5), grabación, «Pedir ubicación» en la consola si no hay ruta (carril C), el troncal GTD, push, PR y merge.

## Crítica del plan

Feature de UI de operador con dato personal: el número completo se entrega con permiso y queda en la bitácora. Lo critica Opus mientras Antigravity no esté autenticado.

PLAN_LISTO
