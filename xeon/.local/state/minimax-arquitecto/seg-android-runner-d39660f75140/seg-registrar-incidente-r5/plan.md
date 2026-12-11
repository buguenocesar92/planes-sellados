# seg-registrar-incidente-r5 — purga del borrador al montar la sala y ajustes de la parada de diseño

Worktree `/home/cesar/ai-worktrees/seg-registrar-incidente`, rama `feature/registrar-incidente-sala`, base = HEAD actual. Sin push. Hallazgos de la segunda casa (Opus, `~/ai-worktrees/_logs/opus2-registrar-incidente-r4.md`) y de la parada de diseño en vivo (capturas del 30-nov).

## Diagnóstico

**Borrador (Opus):**
1. La caducidad y el cambio de cuenta solo se aplican al abrir el modal. Un borrador vencido o de otra cuenta queda en `localStorage` hasta entonces (`resources/js/consola/sala/borradorDeRegistro.ts:69`).
2. `ModalDeRegistro.tsx:332-343`: después de `guardarBorrador`, el *cleanup* (`:364`) vuelve a escribir y refresca `guardado_en` sin una edición nueva, lo que alarga la caducidad.
3. Un `guardado_en` con fecha futura nunca caduca (`borradorDeRegistro.ts:86`).

**Parada de diseño:**
4. Los errores 422 muestran nombres de campo crudos: «El campo tipo incidente id es obligatorio», «direccion … latitud / longitud».
5. El error de un campo sigue visible después de corregirlo, hasta el siguiente envío.
6. Tras registrar, la tarjeta nueva queda enfocada pero **fuera de la vista**: el foco no la desplaza.
7. Si el modal se abre con la tecla `I` desde el cuerpo de la página, al cerrarlo con Esc el foco cae a `BODY`. Debe volver al botón «Registrar incidente».

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: ajustes puntuales de UI, validación y almacenamiento local.

## Tarea 1 — Borrador: purga al montar, sin refrescos fantasma, sin fechas futuras

1. **Tests primero (rojo)**, con Vitest y reloj controlado:
   - **(p1)** Al montar `Sala` **sin abrir el modal**, un borrador vencido (más de 2 h) o de otra cuenta se elimina de `localStorage`.
   - **(p2)** Escribir en el modal, cerrarlo, avanzar 1 h y desmontar: `guardado_en` **no** cambió.
   - **(p3)** Un borrador con `guardado_en` en el futuro se descarta y se borra.

   Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-registrar-incidente-r5 1 --rojo '~/bin/carga-segura seg-regin-vitest -- npx vitest run resources/js/consola/sala resources/js/consola/pages/Sala.test.tsx resources/js/consola/components/sala/ModalDeRegistro.test.tsx resources/js/consola/components/sala/ModalDeRegistro.borrador.test.tsx resources/js/consola/lib/salir.test.ts'`
2. **Implementación:**
   - Exportar `purgarBorradorDeRegistro(usuarioId, ahora)` y llamarla en un efecto de `Sala.tsx` con `usuario.id`.
   - Poner `sucio.current = false` después de `guardarBorrador`.
   - Descartar el borrador si `guardadoEn > ahora`.
   - Corregir el residual en el spec (`docs/superpowers/specs/2026-11-30-registrar-incidente-en-sala-design.md:340`).

Verificación (verde): el mismo Vitest sin `--rojo`.

Commit: `fix(sala): el borrador vencido o ajeno se purga al abrir la sala y cerrar el modal no alarga su vida`.

## Tarea 2 — Errores legibles que se limpian al corregir

1. **Tests primero (rojo):**
   - **(e1, Pest, en `tests/Feature/Consola/RegistrarIncidenteEnSalaTest.php`)**: un POST sin tipo, sin dirección ni coordenadas, y sin descripción responde 422 con mensajes **legibles**: «Elige el tipo de incidente.», «Indica la dirección o marca el punto en el mapa.», «Describe qué pasa.» (o textos equivalentes, claros y en sentencia). Ningún mensaje contiene `tipo incidente id`, `direccion`, `latitud` ni `longitud` en crudo.
   - **(e2, Vitest)**: con un error en «Qué pasa», escribir en el campo hace que el error de ese campo desaparezca de inmediato. El de los otros campos se mantiene.
2. **Implementación:**
   - Agregar `attributes()` y `messages()` en `RegistrarIncidenteRequest`, siguiendo el estilo de los otros Form Requests del repo.
   - En el modal, borrar el error de un campo en su `onChange`.

Verificación:
- Pest: `verificar.sh seg-registrar-incidente-r5 2 [--rojo] '~/bin/carga-segura seg-reginc-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-registrar-incidente tests/Feature/Consola/RegistrarIncidenteEnSalaTest.php'`
- Más el Vitest de la Tarea 1.

Commit: `fix(sala): errores del registro en lenguaje claro que se limpian al corregir el campo`.

## Tarea 3 — Foco visible y de vuelta al botón

1. **Tests primero (rojo, Vitest):**
   - **(f1)** Tras registrar, la tarjeta nueva recibe el foco y se llama a `scrollIntoView` con `{ block: 'center' }`, o `'nearest'` si `prefers-reduced-motion`, sin animación. Mockear `scrollIntoView`.
   - **(f2)** Abrir el modal con la tecla `I` con el foco en `document.body` y cerrarlo con Esc: el foco queda en el botón «Registrar incidente».
2. **Implementación:** desplazar la tarjeta al enfocarla y, al cerrar, devolver el foco al botón cuando el elemento previo era `body` o no se puede enfocar.

Verificación: el Vitest de la Tarea 1 más `~/bin/carga-segura seg-regin-tsc -- npx tsc --noEmit`, registrados con `verificar.sh seg-registrar-incidente-r5 3 …`.

Commit: `fix(sala): la tarjeta nueva queda a la vista y el foco vuelve al botón al cerrar el registro`.

## Verificación final

- `verificar.sh seg-registrar-incidente-r5 final '<el Vitest de la Tarea 1>'`
- `verificar.sh seg-registrar-incidente-r5 final '<el Pest de la Tarea 2 con tests/Feature/Consola>'`
- `verificar.sh seg-registrar-incidente-r5 final '~/bin/carga-segura seg-regin-tsc -- npx tsc --noEmit'`
- `verificar.sh seg-registrar-incidente-r5 final '~/bin/carga-segura seg-regin-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-registrar-incidente-r5 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano. Repetir un comando fallido **idéntico**. Una corrida en rojo se registra **solo** con `--rojo`.

## Fuera de alcance

El color del botón en modo oscuro y la lista de Pendientes vacía en móvil (decide César), el backend fuera de los mensajes, push, PR y merge.

## Crítica del plan

Ronda acotada por hallazgos de revisión y de la parada de diseño; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
